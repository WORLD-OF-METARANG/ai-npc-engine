<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 27fff4d22f8f -->
<div itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ai-npc-engine" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ai-npc-engine" />
  <meta itemprop="programmingLanguage" content="Python, C#, YAML, Shell" />
  <meta itemprop="license" content="https://spdx.org/licenses/AGPL-3.0-only.html" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="en-US" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Official Languages (7/7):** [English](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ja.md)

> **Architectural Role (`ai-agents-mcp` · `REPO-039`):** Backend infrastructure for semi-intelligent NPCs in the MetaRang Metaverse, combining LLM-powered conversation, RAG, speech-to-text, text-to-speech, background task processing, and real-time WebSocket communication wi...
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `ai-npc-engine` (`REPO-039`)

`WORLD-OF-METARANG/ai-npc-engine` is the dual-architecture real-time conversational AI NPC voice-avatar backend serving 3D citizens across **WORLD-OF-METARANG** (`100M+` concurrent ecosystem target). It orchestrates **Whisper STT -> Ollama/FAISS RAG LLM -> Coqui VITS TTS -> optional FreeVC/WavLM Voice Conversion** over self-hosted **LiveKit WebRTC**, combining a Django 5.2 control plane, internal FastAPI adapters, OpenTelemetry/Prometheus/Grafana observability, and legacy Django HTTP/WebSocket apps (`LLM/`, `STT/`, `TTS/`, `VC/`, `UnityWebSocketClient.cs`). All facts below are verified against `origin/main` (`d65cf3925e49a8708623a0b87eb704a528ff9e1d`, baseline **`AUDIT-v2026.12.19-R3`**).

---

## 1. Architectural Role & 4D Governance Taxonomy

`ai-npc-engine` decouples session control from media transport. Django (`MetaRangNPC` + `AgentAPI`) operates strictly as the HTTP control plane: validating session requests, creating two-participant LiveKit rooms, issuing short-lived room-scoped JWTs (microphone publish + subscribe only), and explicitly dispatching `metarang-agent` (`realtime_agent/worker.py`). Audio never transits Django REST. Inside the private Compose network, `realtime_agent/worker.py` bridges WebRTC frames with `stt:5001`, `llm:5004`, `tts:5002`, and CUDA-only `vc:5003`, emitting dialogue telemetry on `metarang.events.v1`.

| Governance Dimension | Verified Ground-Truth Value | Evidence Source |
|:---|:---|:---|
| **Repository ID & Slug** | `REPO-039` · `WORLD-OF-METARANG/ai-npc-engine` | `audit-engine/catalog/index-40-repos.json` |
| **Science Branch & Stage** | `ai-mcp-graph` (`stage3-ai-mcp`) | Stage-3 Governance Scope |
| **Execution / Deployment Plane** | `Backend-Go-Laravel` · `docker-compose-gpu-microservices` | Source & `docker-compose.yml` |
| **Criticality Tier & Readiness** | `Tier-2-Core-Domain` · **`77%`** | `AUDIT-v2026.12.19-R3` |
| **Baseline Commit SHA (`main`)** | `d65cf3925e49a8708623a0b87eb704a528ff9e1d` | `git rev-parse origin/main` |
| **License & Ownership** | `AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`, `.github/CODEOWNERS` |
| **Primary Stack** | Python 3.11/3.12 (`.py:91`), JS (`.js:20`), YAML (`.yaml:9`, `.yml:4`), MD (`.md:8`), Shell (`.sh:4`), JSON (`.json:3`), C# | Git tree scan |
| **Codebase Footprint** | `298` tracked files (`16` committed `.pyc` binaries), `10,777` source/workflow LOC (`11,402` total LOC) | Git tree + AST scan |
| **Symbols & Tests** | `163` indexed first-party symbols · `18` automated tests across `5` active test files (`13` test files, `625` test LOC) | `code-graph/snapshots/repos/ai-npc-engine.symbols.json` |
| **Atomic-Lock Peers** | `world-3d-client`, `world-3d-server`, `sso-core`, `shared-contracts`, `ai-mcp-server` | Cross-repo RPC & config audit |
| **Consumed Domains** | `accounts.irpsc.com`, `api.metarang.com` | Time-Tunnel SSO & API config |

---

## 2. Cross-Repository Architecture & Real-Time Pipeline Flows

The engine integrates **Unity 3D clients** (`world-3d-client`, `world-3d-server`) with **Time-Tunnel SSO** (`sso-core`, `MR-NPC-02`), **`shared-contracts`** (`MR-NPC-05`), and **`ai-mcp-server`**.

### Component & Network Topology

```mermaid
flowchart LR
    Unity["Unity Client (world-3d-client)\nLiveKit SDK: Mic + Events"]
    AgentAPI["Django AgentAPI\n/api/v1/agent/sessions/"]
    DB[("SQLite DB")]
    LiveKit["LiveKit v1.13.5\nWS :7880 & WebRTC"]
    Redis[("Redis 7.4")]
    Worker["realtime_agent/worker.py\nVAD + SentenceBuffer"]
    STT["stt:5001\nWhisper"]
    LLM["llm:5004\nOllama/FAISS"]
    TTS["tts:5002\nCoqui VITS"]
    VC["vc:5003 (GPU)\nFreeVC/WavLM"]
    OTel["OTel :4317\nLoki/Tempo/Prom/Grafana"]

    Unity -->|"1. HTTPS"| AgentAPI
    AgentAPI --> DB
    AgentAPI -->|"2. Room + Dispatch"| LiveKit
    LiveKit <--> Redis
    Unity <-->|"3. WebRTC + metarang.events.v1"| LiveKit
    LiveKit <-->|"4. 16kHz/48kHz PCM"| Worker
    Worker -->|"POST /v1/transcriptions"| STT
    Worker -->|"POST /v1/chat/stream"| LLM
    Worker -->|"POST /synthesize"| TTS
    TTS -->|"Optional WAV"| VC
    VC -->|"WAV"| Worker
    AgentAPI -.->|"OTLP + /metrics"| OTel
    Worker -.->|"OTLP + :9090"| OTel
```

### Turn-by-Turn Real-Time Voice Sequence (`metarang.events.v1`)

Unity calls `POST /api/v1/agent/sessions/`, joins LiveKit with a 10-minute JWT, and publishes one `Microphone` track. `realtime_agent/worker.py` buffers 16 kHz mono PCM16 frames (20 ms, 500-frame ring), endpoints utterances in memory via `EnergyEndpointDetector` (v1 omits barge-in), transcribes via Whisper, streams FAISS/Ollama tokens through a 2-sentence `SentenceBuffer` to Coqui VITS and optional FreeVC/WavLM, resamples WAV to 48 kHz mono, and publishes `agent-audio`.

```mermaid
sequenceDiagram
    autonumber
    participant U as Unity Client
    participant D as AgentAPI
    participant LK as LiveKit WebRTC
    participant W as realtime_agent/worker.py
    participant STT as Whisper STT
    participant LLM as Ollama/FAISS RAG
    participant TTS as Coqui VITS TTS
    participant VC as FreeVC/WavLM VC

    U->>D: POST /api/v1/agent/sessions/
    D->>LK: Create Room (max=2) + Dispatch metarang-agent
    D-->>U: 201 Created (session_id, room_name, livekit_url, access_token)
    U->>LK: Connect WebRTC + Publish Microphone
    LK->>W: JobRequest -> accept_request
    W-->>U: metarang.events.v1: pipeline_state ("listening")
    U->>LK: Spoken Audio (Opus -> 16kHz PCM16)
    LK->>W: EnergyEndpointDetector -> Utterance
    W-->>U: metarang.events.v1: pipeline_state ("transcribing")
    W->>STT: POST stt:5001/v1/transcriptions
    STT-->>W: Final Transcript
    W-->>U: metarang.events.v1: transcription (user, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("thinking")
    W->>LLM: POST llm:5004/v1/chat/stream
    loop Token Stream -> SentenceBuffer (queue=2)
        LLM-->>W: Tokens
        W-->>U: metarang.events.v1: transcription (agent, final=false)
        W->>TTS: POST tts:5002/synthesize
        TTS-->>W: Sentence WAV
        opt enable_voice_conversion == true
            W->>VC: POST vc:5003/convert
            VC-->>W: Converted WAV
        end
        W-->>U: metarang.events.v1: pipeline_state ("speaking")
        W->>LK: Publish agent-audio (48kHz PCM16)
        LK->>U: WebRTC Playback
    end
    W-->>U: metarang.events.v1: transcription (agent, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("listening")
```

---

## 3. Codebase Anatomy & Core First-Party Symbols

`ai-npc-engine` holds `298` tracked files (`16` committed `.pyc`), `10,777` source/workflow LOC (`11,402` total LOC), and **`163` indexed first-party symbols** (full AST map: [`code-graph/snapshots/repos/ai-npc-engine.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/ai-npc-engine.symbols.json)).

| Module / File | Role & Layer | LOC | Core First-Party Symbols |
|:---|:---|:---:|:---|
| **`MetaRangNPC/`** | Django 5.2 config, ASGI Channels, Celery | `262` | `env_bool`, `env_list`, `debug_task` |
| **`AgentAPI/`** | LiveKit session API, JWTs, OpenAPI, Prometheus | `439` | `AgentSession`, `AgentSessionAdmin`, `AgentApiConfig`, `create_participant_token`, `provision_room_and_agent`, `delete_room`, `AgentSessionCreateSerializer`, `AgentSessionResponseSerializer`, `ErrorSerializer`, `HealthSerializer`, `AgentSessionCreateView`, `AgentSessionDeleteView`, `LiveHealthView`, `ReadyHealthView`, `MetricsView` |
| **`pipeline_core/`** | Typed env config, `metarang.events.v1`, OTel logging | `390` | `ConfigurationError`, `env_bool`, `env_int`, `env_float`, `require_env`, `validate_url`, `safe_identifier`, `AgentSettings`, `data_root`, `TranscriptionEvent`, `PipelineStateEvent`, `PipelineErrorEvent`, `JsonFormatter`, `configure_observability`, `get_tracer`, `inject_trace_headers`, `extract_trace_context` |
| **`realtime_agent/`** | LiveKit worker, energy VAD, resampling, client | `760` | `SentenceBuffer`, `accept_request`, `send_event`, `play_wav`, `handle_turn`, `realtime_session`, `EndpointConfig`, `EnergyEndpointDetector`, `wav_to_pcm16_mono`, `pcm_frames`, `PipelineServiceError`, `PipelineClient` |
| **`services/`** | FastAPI Whisper STT & streaming FAISS/Ollama | `418` | `ChatRequest`, `Runtime`, `lifespan`, `live`, `ready`, `metrics`, `_resolve_store`, `_user_memory_path`, `chat_stream`, `TranscriptionJob`, `WhisperRuntime`, `transcribe` |
| **`LLM/`** | Legacy RAG, FAISS manager, RSS ingestor, views | `1,978` | `RAGService`, `VectorStoreManager`, `MemoryManager`, `RSSUpdater`, `RAGSession`, `RSSIngestor`, `RSSIngestResult`, `VoiceSample`, `RAGChatConsumer`, `extract_text_from_file`, `schedule_rag_warmup`, `rag_chat_api`, `tts_api`, `upload_rss_feed`, `vector_store_rebuild_api`, `vc_convert_api` |
| **`STT/`** | Legacy Whisper HTTP/WS, recordings, fine-tuning | `1,397` | `AudioTranscriptionConsumer`, `AudioRecording`, `FineTuningJob`, `WhisperTrainingForm`, `WhisperTrainingView`, `run_training_sequence`, `training_sequence`, `get_whisper_model`, `record_audio`, `create_sample_dataset` |
| **`TTS/`** | Coqui VITS synthesizer (`:5002`) | `201` | `clean_text`, `synthesize_wav_bytes`, `Handler` |
| **`VC/`** | FreeVC + WavLM-Large + SpeakerEncoder (`:5003`) | `3,463` | `SynthesizerTrn`, `Generator`, `Encoder`, `SpeakerEncoder`, `ResidualCouplingBlock`, `MultiPeriodDiscriminator`, `WavLM`, `WavLMConfig`, `HParams`, `load_checkpoint`, `convert`, `Handler` |
| **`UnityWebSocketClient.cs`** | Deprecated raw-PCM Unity WebSocket client | `368` | `UnityWebSocketClient` |
| **`scripts/` & `.github/`** | Healthcheck, LiveKit WAV smoke, CI workflow | `283` | `http_check`, `tcp_check`, `run`, `main`, `MetaRang Unified Governance & CI` |

---

## 4. Contracts, Session API, `metarang.events.v1` & Microservices Verification Matrix

| Plane | Endpoint / Topic | Schema & Transport | Status & Drift |
|:---|:---|:---|:---|
| **Session API** | `POST /api/v1/agent/sessions/` | `AgentSessionCreateSerializer` -> `201 AgentSessionResponseSerializer` | Active (`AllowAny`; enforce `sso-core` JWT — `MR-NPC-02`) |
| **Teardown** | `DELETE /api/v1/agent/sessions/<uuid>/` | HTTP `204` / `404` / `503` | Active (`AllowAny`; IDOR — `SEC-NPC-03`) |
| **Health & Docs** | `GET /api/v1/health/live/`, `/ready/`, `/metrics/`, `/api/schema/`, `/api/docs/` | DRF + `drf-spectacular` + Prometheus | Active (guard `/metrics/` & `/docs/` in Nginx — `MR-NPC-02`) |
| **LiveKit Events** | `metarang.events.v1` (`EVENT_VERSION=1`) | JSON (`TranscriptionEvent`, `PipelineStateEvent`, `PipelineErrorEvent`) | `docs/UNITY_LIVEKIT_CONTRACT.md`; export to `shared-contracts` (`MR-NPC-05`) |
| **Internal STT** | `POST http://stt:5001/v1/transcriptions` | 16 kHz mono PCM16 -> JSON | Private network; bounded `asyncio.Queue` |
| **Internal LLM** | `POST http://llm:5004/v1/chat/stream` | `ChatRequest` JSON -> token stream | Private network; bounded `asyncio.Semaphore` |
| **Internal TTS/VC** | `POST http://tts:5002/synthesize` · `POST http://vc:5003/convert` | JSON/WAV -> PCM16 WAV | Private network (`ThreadingHTTPServer` locks — `PERF-NPC-01`) |
| **Legacy Surface** | 10 `@csrf_exempt` `LLM` routes, 6 `STT` views, `ws/audio-transcription/`, `ws/rag-chat/` | Django HTTP & Channels WS | Deprecated; harden/decommission in `MR-NPC-01` |

> **Contract Drift:** Zero OpenAPI/AsyncAPI/Protobuf specs exist in `WORLD-OF-METARANG/shared-contracts`, and `UnityWebSocketClient.cs` uses deprecated raw-PCM WebSockets (`MR-NPC-05`).

### `POST /api/v1/agent/sessions/` & `metarang.events.v1` Usage Snippet

```bash
curl -X POST http://localhost:8000/api/v1/agent/sessions/ \
  -H "Content-Type: application/json" \
  -d '{"user_id":"citizen-hm-2000001","vector_store":"main_store","enable_voice_conversion":false}'
```

Response (`201 Created`):

```json
{
  "session_id": "2e24ec36-1000-4bd1-88e7-5ab66a216cc0",
  "room_name": "agent-session-2e24ec3610004bd188e7",
  "livekit_url": "ws://localhost:7880",
  "access_token": "<short-lived-room-scoped-jwt>",
  "expires_at": "2026-12-19T20:40:00Z"
}
```

LiveKit text-stream payloads on **`metarang.events.v1`** (`version: 1`; states: `listening`, `transcribing`, `thinking`, `speaking`, `ready`):

```json
{"type":"transcription","version":1,"session_id":"...","turn_id":"t-1","speaker":"user","text":"سلام متارنگ","final":true,"timestamp":1788264000.123}
{"type":"pipeline_state","version":1,"session_id":"...","turn_id":"t-1","state":"thinking","timestamp":1788264000.200}
{"type":"pipeline_error","version":1,"session_id":"...","turn_id":"t-1","stage":"tts","code":"tts_failed","message":"The AI pipeline could not complete this turn.","recoverable":true,"timestamp":1788264000.350}
```

---

## 5. Exact Install, Docker Compose, Build & Test Commands

Requires Docker Engine (**Compose v2**), read-only checkpoints (`EMBEDDING_MODEL_PATH_HOST`, `TTS_MODEL_PATH_HOST`, Ollama `dorna2`), and **NVIDIA Container Toolkit** for `--profile voice-conversion`.

```bash
# Initialize .env and generate a >=32-char random LiveKit secret (never commit .env)
cp .env.example .env && openssl rand -hex 32

# Build and start stack (Redis, LiveKit, Django, STT, Ollama, LLM, TTS, agent-worker, OTel/Grafana)
docker compose up --build
# Detached: make up | CUDA FreeVC: make up-with-vc | Production TLS: make production-up

# Validate Compose topology, run migrations, and probe service health
make config && make migrate && make health
```

### Automated Tests (`18` Tests Across `5` Active Files)

Active files: `tests/test_config.py`, `tests/test_contracts.py`, `tests/test_audio.py`, `tests/test_service_health.py`, `AgentAPI/tests/test_sessions.py` (`LLM/tests.py`, `STT/tests.py` are empty stubs — `DEBT-NPC-01`). Always set `PYTHONDONTWRITEBYTECODE=1`.

```bash
# Stdlib-only verification (no third-party packages)
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest tests/test_config.py tests/test_contracts.py -v

# Full unittest discovery (requires numpy, prometheus_client, fastapi, django in venv/Docker)
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests

# Django AgentAPI suite
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test AgentAPI --settings=tests.django_settings

# Containerized test suite & LiveKit WAV smoke test
make test && make smoke WAV=path/to/spoken-test.wav
```

---

## 6. Environment & Runtime Configuration Matrix

| Group | Variables | Defaults | Purpose & Hardening |
|:---|:---|:---|:---|
| **LiveKit (`LIVEKIT_*`)** | `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, `LIVEKIT_AGENT_NAME`, `LIVEKIT_PUBLIC_URL`, `LIVEKIT_TOKEN_TTL_SECONDS`, `LIVEKIT_EVENT_TOPIC` | `devkey`, *rotate `>=32` chars*, `metarang-agent`, `ws://localhost:7880`, `600`, `metarang.events.v1` | JWT signing, dispatch, Unity WS URL, TTL, event topic; scrub `.env.example:5` (`SEC-NPC-03`). |
| **Django (`DJANGO_*`, `CORS_*`)** | `DJANGO_DEBUG`, `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, `DJANGO_CSRF_TRUSTED_ORIGINS`, `DJANGO_PORT`, `CORS_ALLOW_ALL_ORIGINS` | `true`, `development-only-change-me`, `localhost,127.0.0.1,npc.metarang.com`, `8000`, `true` | Set `DJANGO_DEBUG=false`, `CORS_ALLOW_ALL_ORIGINS=false`, strong secret in prod (`MR-NPC-02`). |
| **Whisper (`WHISPER_*`, `STT_*`)** | `WHISPER_MODEL`, `WHISPER_DEVICE`, `STT_QUEUE_SIZE`, `STT_INFERENCE_WORKERS` | `turbo`, `auto`, `8`, `1` | Checkpoint, CUDA/CPU routing, bounded `asyncio.Queue`, workers. |
| **LLM/RAG (`LLM_*`, `OLLAMA_*`)** | `LLM_MODEL`, `LLM_USE_GPU`, `EMBEDDING_MODEL_PATH_HOST`, `LLM_MAX_CONCURRENT_REQUESTS`, `LLM_STREAM_QUEUE_SIZE`, `OLLAMA_REQUEST_TIMEOUT_SECONDS` | `dorna2`, `true`, host mount, `2`, `32`, `180` | Ollama model, GPU flag, embeddings mount, concurrency semaphore, timeout. |
| **TTS & VC (`TTS_*`, `VC_*`)** | `TTS_MODEL_PATH_HOST`, `VC_MODEL_PATH_HOST`, `VC_WAVLM_PATH_HOST`, `VC_SPEAKER_ENCODER_PATH_HOST`, `VC_FAILURE_FALLBACK` | `./TTS/best_model_91323.pth`, `./VC/freevc.pth`, WavLM/speaker ckpts, `true` | Read-only neural weights; falls back to dry Coqui TTS on VC failure. |
| **VAD & Ops** | `SPEECH_THRESHOLD_DBFS`, `SPEECH_END_SILENCE_MS`, `SENTENCE_QUEUE_SIZE`, `PARTICIPANT_WAIT_TIMEOUT_SECONDS`, `LOG_LEVEL`, `GRAFANA_PORT`, `PROMETHEUS_PORT` | `38` (`-38 dBFS`), `900`, `2`, `45`, `INFO`, `3000`, `9091` | Energy VAD, sentence queue, join timeout, OTLP logging, telemetry ports. |

---

## 7. Zero-Override 4-Gate `ci-actions@v2` Governance & Active Forensic Findings

`.github/workflows/metarang-core.yml` enforces **`WORLD-OF-METARANG/ci-actions@v2`**:
1. **`governance`:** Conventional Commits, DCO (`git commit -s`), `Citizen-ID`, `task-hub` linkage.
2. **`auto-ci` & `domain-pr-gates`:** Syntax, LF endings, schema & unit checks.
3. **`security-gate`:** Gitleaks, Semgrep SAST, Trivy, 40-char Action SHA pinning, zero inline bypasses.
4. **`ai-spec-gate`:** Issue spec check (must queue via `needs: [governance, security-gate]` — `SEC-NPC-06`).

### Active Forensic Findings (`AUDIT-v2026.12.19-R3` · `d65cf3925e49`)

| ID | Severity | Exact Location | Verified Forensic Evidence |
|:---|:---:|:---|:---|
| **`SEC-NPC-01`** | **CRITICAL** | `LLM/views.py:134-168`, `LLM/rag_system.py:77`, `STT/views.py:105-119`, `VC/utils.py:23,57`, `VC/wavlm/WavLM.py:229` | Unauthenticated RCE via unsafe deserialization: `@csrf_exempt` `rag_chat_api` passes untrusted `vector_store_path` to `FAISS.load_local(..., allow_dangerous_deserialization=True)`; `STT/views.py` loads arbitrary `model` paths via `whisper.load_model()`; `VC/` calls `torch.load` without `weights_only=True` and `eval(cfg.conv_feature_layers)` on EOL `pytorch:1.13.1`, while `requirements.txt:172` pins `torch==2.4.0` (CVE-2025-32434). |
| **`SEC-NPC-02`** | **CRITICAL** | `LLM/views.py:56,62,488-538`, `LLM/rag_system.py:53-54`, `STT/views.py:356-393` | Unauthenticated arbitrary directory deletion (`shutil.rmtree(vs_path)`) via `POST /api/vector-store/rebuild/`, plus `user_id` path traversal across `LLM/views.py`, `LLM/rss_ingestor.py:65`, and `WhisperTrainingView`. |
| **`SEC-NPC-03`** | **CRITICAL** | `MetaRangNPC/settings.py:23-26,64,152-155`, `AgentAPI/views.py:42-43,150-151`, `MetaRangNPC/asgi.py:21` | Zero auth/CSRF/throttling: `AgentAPI` hardcodes `AllowAny` (unbounded LiveKit/GPU minting + IDOR delete), 10 `LLM` routes are `@csrf_exempt`, `DEBUG=True`/`CORS_ALLOW_ALL_ORIGINS=True` by default, ASGI lacks `AllowedHostsOriginValidator` (CSWSH), Redis/services lack auth/mTLS, and `.env.example:5` ships a concrete 64-hex `LIVEKIT_API_SECRET`. |
| **`SEC-NPC-04`** | **HIGH** | `LLM/views.py:295-408`, `LLM/rag_system.py:210,234,314-412`, `LLM/templates/rag_chat.html:959` | Unrestricted SSRF via `feedparser`/`trafilatura`, indirect prompt injection & memory poisoning via raw RSS chunks in `PromptTemplate`, and OWASP LLM05 Stored/DOM XSS via unsanitized `marked.parse()` -> `.innerHTML`. |
| **`SEC-NPC-05`** | **HIGH** | `LLM/models.py:13`, `STT/views.py:168-178,427-530`, `VC/utils.py:241` | Unrestricted `/media/` uploads, `temp_optimized.wav` race, `Content-Disposition` injection, ZIP traversal & `num_samples` DoS, `subprocess.getoutput` (`VC/utils.py:241`), and missing `traceback` import (`LLM/views.py:454,480`). |
| **`SEC-NPC-06`** | **HIGH** | `.github/workflows/metarang-core.yml:16-20,37`, `.github/add-to-project.yml:15-17`, git tree | `ai-spec-gate` omits `security-gate` from `needs`; orphaned `.github/add-to-project.yml` uses unpinned `@v1.0.2` targeting `iranpsc`; `16` `.pyc` binaries, `celerybeat-schedule`, `TTS/tts_serverlog`, and `127` `staticfiles/` are committed; `metarang.dna.json` & `AGENTS.md` missing. |
| **`PERF-NPC-01`** | **HIGH** | `TTS/tts_server.py:63,170`, `VC/vc_server.py:103,267`, `STT/consumers.py:32,53-77` | Unbounded `ThreadingHTTPServer` threads behind `SYNTH_LOCK`/`INFER_LOCK` (no `429` shedding); legacy `AudioTranscriptionConsumer` loads full Whisper per WS (GPU OOM at ~5-10 clients). |
| **`PERF-NPC-02`** | **HIGH** | `MetaRangNPC/settings.py:88`, `LLM/rag_system.py:82-103,353`, `services/llm_server.py:106` | Single-host SQLite & local-disk FAISS/media block horizontal scaling; `RAGSession` unpickles FAISS every turn; `llm_server.py:106` runs `rglob('index.faiss')` per request; `append_documents` lacks `FileLock`. |
| **`DEBT-NPC-01`** | **MEDIUM** | `realtime_agent/audio.py:26-113`, `worker.py:423-425`, `UnityWebSocketClient.cs`, `tests/` | Energy-only VAD drops barge-in & uses unfiltered `np.interp`; `UnityWebSocketClient.cs` uses removed `WWW` off main thread; 202-pkg `requirements.txt` + 3-way OTel drift; empty `LLM/tests.py` & `STT/tests.py`. |

---

## 8. `task-hub` Issue-First Workflow, XP Attribution & 5 Governance Vaults

Every contribution requires an approved `Task-UID` in **`WORLD-OF-METARANG/task-hub`** linked to a repository sub-issue **before** pushing, DCO sign-off (`git commit -s`), valid `Citizen-ID` for **XP Equity Ledger** attribution, bilingual handoff in `docs/tasks/<TASK-UID>/README.md`, and synchronized 7-language `README.md` parity.

### Prioritized Roadmap (`WORLD-OF-METARANG/task-hub`)

| Task UID | Priority | Initiative & Key Scope |
|:---|:---:|:---|
| **`MR-NPC-01`** | **P0** | Decommission/harden legacy `LLM/` & `STT/` RCE, `rmtree`, SSRF & XSS (root containment, SHA-256 isolation, private-IP blocking, upload validation, DOMPurify). |
| **`MR-NPC-02`** | **P0** | Enforce Time-Tunnel `sso-core` JWT auth, ownership checks, DRF throttling, `DEBUG=False`, `AllowedHostsOriginValidator`, Nginx guards, Redis ACLs + mTLS, scrub `.env.example`. |
| **`MR-NPC-03`** | **P1** | Upgrade PyTorch (`>=2.6.0`, CVE-2025-32434), retire `pytorch:1.13.1`, enforce `weights_only=True`, replace `eval()` (`WavLM.py:229`), remove `subprocess.getoutput`, align OTel, `git rm` committed `.pyc`/logs/`staticfiles/`. |
| **`MR-NPC-04`** | **P1** | Prompt-injection guardrails via `ChatOllama` role separation, sanitized/bounded RSS chunks, output validation, TTL-isolated memory. |
| **`MR-NPC-05`** | **P1** | Fix `metarang-core.yml:37` (`needs: [governance, security-gate]`), clean `.github/add-to-project.yml`, add `metarang.dna.json`/`AGENTS.md`, export OpenAPI/AsyncAPI to `shared-contracts`, migrate Unity to LiveKit SDK, `>=80%` tests. |
| **`MR-NPC-06`** | **P2** | Stateless persistence (PostgreSQL, S3/MinIO, Qdrant/pgvector), bounded-queue FastAPI TTS/VC (`429` shedding), CUDA FP16 Whisper, Silero VAD + barge-in, polyphase resampling. |

### 5 Governance Vaults

| Vault | Repository | Authoritative Artifact |
|:---:|:---|:---|
| **Vault 1** | [`WORLD-OF-METARANG/audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) | `catalog/ai-mcp-graph/ai-npc-engine/FORENSIC_DOSSIER.md` & `technical-analysis.json` |
| **Vault 2** | [`WORLD-OF-METARANG/code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) | `snapshots/repos/ai-npc-engine.symbols.json` (`163` indexed symbols) |
| **Vault 3** | [`WORLD-OF-METARANG/repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) | `topology/agents-guides/ai-npc-engine.GEMINI.md` |
| **Vault 4** | [`WORLD-OF-METARANG/executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) | `architecture/dossiers/ai-mcp-graph/ai-npc-engine-charter.md` |
| **Vault 5** | [`WORLD-OF-METARANG/metarang-media`](https://github.com/WORLD-OF-METARANG/metarang-media) | `geo-dossiers/ai-npc-engine.md` |

---

<!-- METARANG-GOV-GRAPH:START -->
## Live Governance, Cross-Repo Topology & Master Sheet Graph

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **Canonical Role & Layer:** `ai-npc-engine` · `ai` / `ai-agents-mcp` (`ci_profile: python-ai`) — Python autonomous AI NPC dialogue, memory & spatial behavior engine | موتور هوش مصنوعی تعامل، حافظه و رفتار شهروندان هوشمند (NPC) متارنگ
- **GOV-STAGE-11 Delivery Route:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **Governance Control Plane:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Living Constitution `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Upstream Providers:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Downstream Consumers (`LOCKSTEP` Peers):** None (independent leaf/control-plane node)
- **Cataloged Core Algorithms (`GOV-ALGO-10`):** [`ALG-AI-06`](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/LLM/rag_service.py#L124-L143) (get_answer_for_user) · [Central Registry](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Live 10-Tab Master Google Sheet (Public Commenter Deep-Links):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
