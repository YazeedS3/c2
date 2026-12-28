# c2

A custom Command & Control framework built for authorized security research and education: a low-level Windows C++ agent paired with a Python server, designed around a shared protocol contract and a clean separation between domain logic, transport, and execution.

> **Disclaimer:** This project is intended strictly for authorized security research, penetration testing engagements, and educational purposes. Unauthorized use against systems you do not own or have explicit permission to test is illegal. The author assumes no liability for misuse.

---

## Architecture

```
┌──────────────────────────────┐    HTTP / HTTPS / mTLS / TCP   ┌──────────────────────────────┐
│        Windows Agent         │  ◄──────────────────────────►  │        Python Server         │
│  C++20 · x64 · zero-CRT      │                                │  FastAPI · DDD · async       │
│  template + patched .agcfg   │    TLV + encrypted envelopes   │  CLI · profiles · PKI        │
└──────────────────────────────┘                                └──────────────────────────────┘
```

The agent is a small standalone Windows executable that connects to a server listener, negotiates a session, polls for tasks, executes them, and returns results. The server exposes the listeners and an operator CLI, manages sessions and tasks, handles chunked file transfers, and isolates campaign state through profiles and PKI.

Both sides speak one protocol defined in `protocol.json`. The server loads it directly; the agent consumes it through a generated C++ header, so wire opcodes, TLV fields, outcomes, chunk size, and framing stay aligned from one source of truth.

---

## Design Highlights

- **Zero-CRT agent** — built without the C runtime: no `VCRUNTIME140.dll`, no `ucrtbase.dll` or `api-ms-win-crt-*`. Only Windows OS DLLs are imported (`kernel32`, `bcrypt`, `crypt32`, `winhttp`). Custom byte buffers, status codes, and RAII Win32 wrappers replace the STL and CRT; exceptions, RTTI, and static CRT linking are disabled.
- **Compile-time transport variants** — one project produces four templates (`HTTP`, `HTTPS`, `MTLS`, `TCP`) selected by `AGENT_VARIANT_*`. The sync client depends on a `SyncTransport` interface, so transports are chosen at compile time without touching protocol or handler code.
- **Template and patched configuration** — each template carries a fixed-size `.agcfg` section containing host, port, server public key, and variant. A post-build tool patches that blob with CRC32 validation, so one built template can be configured repeatedly without recompiling and without embedding symmetric secrets.
- **Layered session security** — handshake requests use RSA-OAEP-SHA256 and a single-use server nonce; after handshake, action payloads are protected with AES-256-GCM using a per-session key and carried as base64url.
- **Clean server architecture** — domain entities and value objects, application use cases and ports, infrastructure adapters (repositories, crypto, listeners, PKI), and a presentation CLI. Listeners and repositories sit behind ports and can be swapped.
- **Campaign profiles and PKI** — each profile isolates sessions, listeners, tasks, command results, and certificate material. Storage runs in memory or per-profile SQLite, and each profile can carry its own CA and certificates.
- **End-to-end verification** — protocol golden vectors, cross-language crypto tests (C++ BCrypt against Python `cryptography`), C++ unit tests over a fake transport, and integration tests that drive a patched agent against the real server.

---

## How It Fits Together

1. The server starts, loads the active profile and its PKI material, and the operator starts a listener (`http`, `https`, `mtls`, or `tcp`).
2. A template is built for the chosen transport variant and patched with the server host, port, and public key.
3. The agent runs the handshake: it requests a nonce, encrypts the handshake with the server public key, and receives a session ID plus an AES session key.
4. The agent polls for tasks. The operator issues tasks from the CLI; the agent executes them and reports results.
5. Shell results are returned through `OP_SEND`; file transfers are finalized by the chunk responders on the server. An explicit exit or a deactivate response ends the session cleanly.

---

## Components

### Agent (C++)

- Handshake and action loop with polling backoff, periodic keepalive, sleep/error handling, and clean deactivation.
- Task dispatcher with a graceful fallback (`unsupported command`) for unregistered opcodes.
- Implemented task handlers:
  - `shell` — one-shot `cmd.exe` execution with combined stdout/stderr capture, capped at the TLV value limit.
  - `upload` — pulls a server-held file in chunks and writes it to a local destination.
  - `download` — reads a local file and pushes it to the server in chunks.
  - `exit` — closes the session with the server and exits cleanly.
- File handlers validate paths, chunk sizes, metadata, and byte counts, flush completed files, and remove partial destinations on failure.
- Builds a single x64 PE with entry point `AgentEntry` and `/NODEFAULTLIB`, using no standard library in active code.
- Protocol opcodes for crypto operations are represented in the shared contract for future extension.

### Server (Python)

- **Operator CLI** — interactive framework and session modes (`c2>`, `meter(...)>`, `shell>`) with async watchers for sessions, listener jobs, and task results.
- **Listeners** — HTTP, HTTPS, and mTLS through uvicorn/FastAPI, plus a length-prefixed TCP listener, all feeding the same dispatch pipeline.
- **Protocol pipeline** — request decoding, nonce and replay checks, handshake rate limiting, per-session key handling, and responder dispatch by opcode.
- **Task lifecycle** — tasks move through pending, sent, completed, and failed states, with TTL tracking and result delivery to the CLI.
- **File transfers** — upload and download exchange 65,535-byte chunks. Upload sources live on the server, download destinations live on the server, and chunk responders finalize file tasks directly.
- **Profiles and PKI** — profile-scoped repositories and runtime state; CA and certificate generation, inspection, and rotation stored per profile.
- **CLI surface** — `listen` (http/https/mtls/tcp), `jobs`, `sessions`, `pki` (init/show/rotate), `profile` (create/list/show/use/delete), and in-session `shell`, `upload`, `download`, `background`, and `exit`.

### Protocol (`protocol.json`)

- TLV payloads with a 1-byte tag, 2-byte big-endian length, and big-endian typed values; no compression.
- **Handshake phase** (no session cookie): `OP_ISSUE_NONCE` returns a server nonce; `OP_HANDSHAKE` carries an RSA-OAEP envelope and yields a session ID and AES-256 session key.
- **Action phase** (session cookie plus AES-GCM envelope): `OP_ANY` polls for work; responses use the semantic outcomes `OK`, `HIT`, `DEACTIVATE`, `NO_CMD`, `SLEEPING`, and `ERROR` (HTTP 200/201/404/204/202/400). `OP_SEND`, `OP_ALIVE`, `OP_EXIT`, and chunk primitives for `OP_UPLOAD` and `OP_DOWNLOAD` complete the loop.
- The TCP transport adds its own framed edge: magic `C2TP`, version, session ID, and length-prefixed encrypted body.
- A generator converts `protocol.json` into `agent/include/protocol/contract.hpp`; a `--check` mode detects drift between the contract and the generated header.

---

## Security Model

- **No secrets in agent artifacts** — templates embed only deployment settings and the server RSA public key. Session keys are generated at runtime.
- **mTLS key handling** — private keys and passwords are never embedded in templates or configuration; they are expected to come from the Windows certificate store or a DPAPI-protected sidecar, not from `.agcfg`.
- **Handshake hardening** — nonces are single-use, handshake attempts are rate limited per source, and the handshake envelope is RSA-OAEP-SHA256.
- **Per-session confidentiality and integrity** — action envelopes use AES-256-GCM with fresh IVs and strict response validation on the agent side.
- **Profile isolation** — sessions, tasks, listeners, results, and certificates are scoped per profile to keep separate engagements separate.

---

## Build & Run

### Requirements

- Windows 10/11 x64, Visual Studio Build Tools (MSVC v143, C++20), Windows SDK, PowerShell.
- Python 3.10+ with FastAPI, uvicorn, cryptography, pydantic, prompt_toolkit, SQLAlchemy, and aiosqlite.

### Agent

From `agent/`:

```powershell
.\tools\build.ps1 -Variant HTTP -Configuration Release -Rebuild

python tools\patch_template.py `
  --template build\http\agent_http_template.exe `
  --output build\http\agent_http.exe `
  --host 127.0.0.1 --port 8080 `
  --public-key-file build\http\server_public.pem `
  --variant HTTP
```

The build script accepts `HTTP`, `HTTPS`, `MTLS`, or `TCP` as the variant.

### Server

From `server/`:

```bash
pip install fastapi uvicorn cryptography pydantic prompt_toolkit sqlalchemy aiosqlite
python main.py
```

---

## Tests

Test runners live in `agent/tests/` and run from `agent/`:

```powershell
python tests\run_protocol_tests.py
python tests\run_crypto_tests.py
python tests\run_sync_tests.py
python tests\run_integration_tests.py
```

- **Protocol tests** — contract and code-generation checks plus TLV and base64url golden vectors.
- **Crypto tests** — cross-language agreement between C++ BCrypt and Python `cryptography` for RSA-OAEP and AES-GCM.
- **Sync and handler tests** — handshake, session-key capture, chunk APIs, dispatcher flags, and shell/upload/download handlers over a fake transport.
- **Integration tests** — scripted HTTP stub scenarios and real server/uvicorn end-to-end runs covering handshake, polling, shell output, chunked upload/download in both directions, upload failure recovery, sleep recovery, deactivation, and transport-variant behavior.

---

## Project Structure

```
c2_root/
├── protocol.json
├── agent/
│   ├── include/
│   ├── src/
│   ├── tests/
│   ├── tools/
│   └── agent.vcxproj
└── server/
    ├── domain/
    ├── application/
    ├── infrastructure/
    ├── presentation/
    ├── main.py
    ├── container.py
    └── profiles/
```

- `agent/include` and `agent/src` hold the base utilities, crypto, encoding, protocol codec, transports, sync client, task dispatcher, handlers, and configuration.
- `agent/tests` holds the C++ unit tests and Python runners, including the integration harness.
- `agent/tools` holds the build script, protocol header generator, and template patcher.
- `server/domain` holds entities and value objects; `server/application` holds ports, use cases, responders, and services; `server/infrastructure` holds crypto, listeners, repositories, file service, PKI, and profiles; `server/presentation` holds the CLI engine, commands, and watchers.
- `server/main.py` and `server/container.py` form the entry point and composition root.
