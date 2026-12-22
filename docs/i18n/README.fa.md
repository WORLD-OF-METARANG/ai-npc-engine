<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 27fff4d22f8f -->
<div dir="rtl" lang="fa-IR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ai-npc-engine" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ai-npc-engine" />
  <meta itemprop="programmingLanguage" content="Python, C#, YAML, Shell" />
  <meta itemprop="license" content="https://spdx.org/licenses/AGPL-3.0-only.html" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="fa-IR" />

[![نسخه ممیزی](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)
[![پایداری اکوسیستم](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)
[![جریان‌های عملیاتی](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)

**زبان‌ها:** [English](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/README.md) | [فارسی](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.fa.md) | [العربية](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ar.md) | [Русский](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ru.md) | [中文](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.zh.md) | [Türkçe](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.tr.md) | [日本語](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ja.md)
<!-- METARANG-7LANG-HEADER-END -->

# متاورس رنگ (متارنگ) / `ai-npc-engine` (`REPO-039`)

مخزن `WORLD-OF-METARANG/ai-npc-engine` بک‌اند مکالمه صوتی بلادرنگ آواتارهای هوش مصنوعی با معماری دوگانه برای خدمت‌رسانی به شهروندان سه‌بعدی در **متاورس رنگ (متارنگ)** (با هدف مقیاس هم‌زمان بیش از ۱۰۰ میلیون کاربر در اکوسیستم) است. این سامانه خط لوله کامل گفت‌وگوی صوتی (**تبدیل گفتار به متن Whisper STT -> مدل زبانی RAG مبتنی بر Ollama/FAISS -> تبدیل متن به گفتار Coqui VITS TTS -> تبدیل صدای اختیاری FreeVC/WavLM**) را بر بستر **LiveKit WebRTC** خودمیزبان ارکستراسیون می‌کند و در کنار آن یک صفحه کنترل Django 5.2، آداپتورهای استنتاج داخلی FastAPI، مشاهده‌پذیری OpenTelemetry/Prometheus/Grafana و اپلیکیشن‌های موروثی Django HTTP/WebSocket (`LLM/`، `STT/`، `TTS/`، `VC/` و `UnityWebSocketClient.cs`) را در بر می‌گیرد. تمامی داده‌ها، ارجاعات خطی، نمادهای AST، یافته‌های امنیتی و نقشه راه زیر بر مبنای کامیت `d65cf3925e49a8708623a0b87eb704a528ff9e1d` در شاخه `origin/main` و خط پایه ممیزی **`AUDIT-v2026.12.19-R3`** راستی‌آزمایی شده‌اند.

---

## ۱. نقش معماری و طبقه‌بندی حاکمیتی چهاربعدی (4D Taxonomy)

مخزن `ai-npc-engine` کنترل نشست را از انتقال رسانه بلادرنگ جدا می‌کند. جنگو (`MetaRangNPC` + `AgentAPI`) منحصراً به عنوان صفحه کنترل HTTP عمل می‌کند: اعتبارسنجی درخواست‌های ایجاد نشست، تأمین اتاق‌های ایزوله دوشرکت‌کننده‌ای LiveKit، صدور توکن‌های JWT کوتاه‌مدت محدود به اتاق (تنها با مجوز انتشار میکروفون و اشتراک صدا) و اعزام صریح کارگر `metarang-agent` (`realtime_agent/worker.py`). جریان صوتی بلادرنگ هرگز از مسیر Django REST عبور نمی‌کند. در داخل شبکه خصوصی Docker Compose، کارگر `realtime_agent/worker.py` فریم‌های WebRTC را به سرویس‌های `stt:5001`، `llm:5004`، `tts:5002` و سرویس مبتنی بر CUDA یعنی `vc:5003` متصل کرده و تله‌متری مکالمه را روی موضوع `metarang.events.v1` منتشر می‌کند.

| بُعد حاکمیتی | مقدار راستی‌آزمایی‌شده | منبع شواهد |
|:---|:---|:---|
| **شناسه و اسلاگ مخزن** | `REPO-039` · `WORLD-OF-METARANG/ai-npc-engine` | `audit-engine/catalog/index-40-repos.json` |
| **شاخه علمی و مرحله** | `ai-mcp-graph` (`stage3-ai-mcp`) | محدوده حاکمیتی مرحله ۳ |
| **صفحه اجرا و استقرار** | `Backend-Go-Laravel` · `docker-compose-gpu-microservices` | ممیزی مستقیم سورس و `docker-compose.yml` |
| **سطح بحرانیت و آمادگی** | `Tier-2-Core-Domain` · **`77%`** | `AUDIT-v2026.12.19-R3` |
| **هش کامیت پایه (`main`)** | `d65cf3925e49a8708623a0b87eb704a528ff9e1d` | `git rev-parse origin/main` |
| **مجوز و مالکیت کد** | `AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`، `.github/CODEOWNERS` |
| **پشته زبان‌های اصلی** | Python 3.11/3.12 (`.py:91`)، JS (`.js:20`)، YAML (`.yaml:9`، `.yml:4`)، MD (`.md:8`)، Shell (`.sh:4`)، JSON (`.json:3`)، C# | اسکن قطعی درخت گیت |
| **ابعاد کدبیس** | `298` فایل ردیابی‌شده (`16` فایل باینری `.pyc` کامیت‌شده)، `10,777` خط کد منبع/ورک‌فلو (`11,402` خط کل کد) | اسکن درخت گیت + تحلیل AST |
| **نمادها و مجموعه آزمون** | `163` نماد نمایه‌شده دست‌اول · `18` آزمون خودکار در `5` فایل تست فعال (`13` فایل تست، `625` خط کد تست) | `code-graph/snapshots/repos/ai-npc-engine.symbols.json` |
| **همتایان قفل اتمی** | `world-3d-client`، `world-3d-server`، `sso-core`، `shared-contracts`، `ai-mcp-server` | بازرسی RPC و پیکربندی بین‌مخزنی |
| **دامنه‌های مصرفی** | `accounts.irpsc.com`، `api.metarang.com` | پیکربندی احراز هویت یکپارچه تونل زمان (SSO) و API |

---

## ۲. معماری بین‌مخزنی و جریان‌های خط لوله بلادرنگ

این موتور کلاینت‌های سه‌بعدی **یونیتی** (`world-3d-client`، `world-3d-server`) را به **احراز هویت یکپارچه تونل زمان (SSO)** (`sso-core`، تسک `MR-NPC-02`)، مخزن قراردادهای مشترک **`shared-contracts`** (`MR-NPC-05`) و **`ai-mcp-server`** متصل می‌کند.

### فلوچارت اجزا و توپولوژی شبکه

```mermaid
flowchart LR
    Unity["کلاینت یونیتی (world-3d-client)\nLiveKit SDK: میکروفون + رویدادها"]
    AgentAPI["Django AgentAPI\n/api/v1/agent/sessions/"]
    DB[("پایگاه داده SQLite")]
    LiveKit["LiveKit v1.13.5\nWS :7880 و WebRTC"]
    Redis[("Redis 7.4")]
    Worker["realtime_agent/worker.py\nتشخیص صدا + SentenceBuffer"]
    STT["stt:5001\nWhisper"]
    LLM["llm:5004\nOllama/FAISS"]
    TTS["tts:5002\nCoqui VITS"]
    VC["vc:5003 (GPU)\nFreeVC/WavLM"]
    OTel["OTel :4317\nLoki/Tempo/Prom/Grafana"]

    Unity -->|"1. کنترل HTTPS"| AgentAPI
    AgentAPI --> DB
    AgentAPI -->|"2. ایجاد اتاق + اعزام کارگر"| LiveKit
    LiveKit <--> Redis
    Unity <-->|"3. WebRTC + metarang.events.v1"| LiveKit
    LiveKit <-->|"4. فریم PCM 16kHz/48kHz"| Worker
    Worker -->|"POST /v1/transcriptions"| STT
    Worker -->|"POST /v1/chat/stream"| LLM
    Worker -->|"POST /synthesize"| TTS
    TTS -->|"WAV اختیاری"| VC
    VC -->|"WAV تبدیل‌شده"| Worker
    AgentAPI -.->|"OTLP + /metrics"| OTel
    Worker -.->|"OTLP + :9090"| OTel
```

### نمودار توالی مکالمه صوتی بلادرنگ نوبت‌به‌نوبت (`metarang.events.v1`)

کلاینت یونیتی نقطه پایانی `POST /api/v1/agent/sessions/` را فراخوانی می‌کند، با یک توکن JWT ده‌دقیقه‌ای به LiveKit متصل می‌شود و یک تراک `Microphone` منتشر می‌کند. کارگر `realtime_agent/worker.py` فریم‌های PCM16 مونو با نرخ ۱۶ کیلوهرتز (۲۰ میلی‌ثانیه، بافر حلقوی ۵۰۰ فریمی) را دریافت کرده، پایان گفتار را در حافظه توسط `EnergyEndpointDetector` تشخیص می‌دهد (در نسخه اول قطع کلام یا barge-in عمداً غیرفعال است)، متن را از طریق Whisper استخراج می‌کند، توکن‌های FAISS/Ollama را از طریق بافر دوجمله‌ای `SentenceBuffer` به Coqui VITS و در صورت فعال‌بودن به FreeVC/WavLM می‌فرستد، خروجی WAV را به ۴۸ کیلوهرتز مونو بازنمونه‌برداری کرده و روی تراک `agent-audio` پخش می‌کند.

```mermaid
sequenceDiagram
    autonumber
    participant U as کلاینت یونیتی
    participant D as AgentAPI
    participant LK as LiveKit WebRTC
    participant W as realtime_agent/worker.py
    participant STT as Whisper STT
    participant LLM as Ollama/FAISS RAG
    participant TTS as Coqui VITS TTS
    participant VC as FreeVC/WavLM VC

    U->>D: POST /api/v1/agent/sessions/
    D->>LK: ایجاد اتاق (max=2) + اعزام metarang-agent
    D-->>U: 201 Created (session_id, room_name, livekit_url, access_token)
    U->>LK: اتصال WebRTC + انتشار میکروفون
    LK->>W: JobRequest -> accept_request
    W-->>U: metarang.events.v1: pipeline_state ("listening")
    U->>LK: گفتار کاربر (Opus -> 16kHz PCM16)
    LK->>W: EnergyEndpointDetector -> بافر گفتار
    W-->>U: metarang.events.v1: pipeline_state ("transcribing")
    W->>STT: POST stt:5001/v1/transcriptions
    STT-->>W: رونوشت نهایی
    W-->>U: metarang.events.v1: transcription (user, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("thinking")
    W->>LLM: POST llm:5004/v1/chat/stream
    loop جریان توکن‌ها -> SentenceBuffer (queue=2)
        LLM-->>W: توکن‌ها
        W-->>U: metarang.events.v1: transcription (agent, final=false)
        W->>TTS: POST tts:5002/synthesize
        TTS-->>W: فایل WAV جمله
        opt enable_voice_conversion == true
            W->>VC: POST vc:5003/convert
            VC-->>W: فایل WAV تبدیل‌شده
        end
        W-->>U: metarang.events.v1: pipeline_state ("speaking")
        W->>LK: انتشار agent-audio (48kHz PCM16)
        LK->>U: پخش WebRTC
    end
    W-->>U: metarang.events.v1: transcription (agent, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("listening")
```

---

## ۳. کالبدشکافی کدبیس و جدول نمادهای کلیدی دست‌اول

مخزن `ai-npc-engine` شامل `298` فایل ردیابی‌شده (`16` فایل `.pyc` کامیت‌شده)، `10,777` خط کد منبع/ورک‌فلو (`11,402` خط کل کد) و **`163` نماد دست‌اول نمایه‌شده** است (نقشه کامل AST: [`code-graph/snapshots/repos/ai-npc-engine.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/ai-npc-engine.symbols.json)).

| ماژول / فایل | نقش و لایه معماری | خطوط کد | نمادهای کلیدی دست‌اول |
|:---|:---|:---:|:---|
| **`MetaRangNPC/`** | پیکربندی Django 5.2، مسیریابی ASGI Channels، Celery | `262` | `env_bool`, `env_list`, `debug_task` |
| **`AgentAPI/`** | صفحه کنترل نشست LiveKit، صدور JWT، OpenAPI، Prometheus | `439` | `AgentSession`, `AgentSessionAdmin`, `AgentApiConfig`, `create_participant_token`, `provision_room_and_agent`, `delete_room`, `AgentSessionCreateSerializer`, `AgentSessionResponseSerializer`, `ErrorSerializer`, `HealthSerializer`, `AgentSessionCreateView`, `AgentSessionDeleteView`, `LiveHealthView`, `ReadyHealthView`, `MetricsView` |
| **`pipeline_core/`** | پیکربندی تایپ‌شده محیط، قرارداد `metarang.events.v1`، لاگ OTel | `390` | `ConfigurationError`, `env_bool`, `env_int`, `env_float`, `require_env`, `validate_url`, `safe_identifier`, `AgentSettings`, `data_root`, `TranscriptionEvent`, `PipelineStateEvent`, `PipelineErrorEvent`, `JsonFormatter`, `configure_observability`, `get_tracer`, `inject_trace_headers`, `extract_trace_context` |
| **`realtime_agent/`** | کارگر LiveKit، تشخیص گفتار مبتنی بر انرژی، بازنمونه‌برداری، کلاینت | `760` | `SentenceBuffer`, `accept_request`, `send_event`, `play_wav`, `handle_turn`, `realtime_session`, `EndpointConfig`, `EnergyEndpointDetector`, `wav_to_pcm16_mono`, `pcm_frames`, `PipelineServiceError`, `PipelineClient` |
| **`services/`** | آداپتورهای FastAPI برای Whisper STT و جریان FAISS/Ollama | `418` | `ChatRequest`, `Runtime`, `lifespan`, `live`, `ready`, `metrics`, `_resolve_store`, `_user_memory_path`, `chat_stream`, `TranscriptionJob`, `WhisperRuntime`, `transcribe` |
| **`LLM/`** | موتور موروثی RAG، مدیر FAISS، دریافت‌کننده RSS، ویوها | `1,978` | `RAGService`, `VectorStoreManager`, `MemoryManager`, `RSSUpdater`, `RAGSession`, `RSSIngestor`, `RSSIngestResult`, `VoiceSample`, `RAGChatConsumer`, `extract_text_from_file`, `schedule_rag_warmup`, `rag_chat_api`, `tts_api`, `upload_rss_feed`, `vector_store_rebuild_api`, `vc_convert_api` |
| **`STT/`** | ویوهای موروثی HTTP/WS ویسپر، ضبط صدا، آموزش با Celery | `1,397` | `AudioTranscriptionConsumer`, `AudioRecording`, `FineTuningJob`, `WhisperTrainingForm`, `WhisperTrainingView`, `run_training_sequence`, `training_sequence`, `get_whisper_model`, `record_audio`, `create_sample_dataset` |
| **`TTS/`** | سنتزکننده عصبی Coqui VITS (پورت `:5002`) | `201` | `clean_text`, `synthesize_wav_bytes`, `Handler` |
| **`VC/`** | سرور تبدیل صدای CUDA با FreeVC + WavLM-Large + SpeakerEncoder (`:5003`) | `3,463` | `SynthesizerTrn`, `Generator`, `Encoder`, `SpeakerEncoder`, `ResidualCouplingBlock`, `MultiPeriodDiscriminator`, `WavLM`, `WavLMConfig`, `HParams`, `load_checkpoint`, `convert`, `Handler` |
| **`UnityWebSocketClient.cs`** | کلاینت منسوخ‌شده WebSocket با PCM خام برای یونیتی | `368` | `UnityWebSocketClient` |
| **`scripts/` و `.github/`** | اسکریپت سلامت، آزمون دود LiveKit WAV، ورک‌فلو CI | `283` | `http_check`, `tcp_check`, `run`, `main`, `MetaRang Unified Governance & CI` |

---

## ۴. قراردادها، API نشست، ماتریس راستی‌آزمایی `metarang.events.v1` و میکروسرویس‌ها

| صفحه / لایه | نقطه پایانی / موضوع | اسکیما و پروتکل انتقال | وضعیت و انحراف قراردادی |
|:---|:---|:---|:---|
| **API نشست** | `POST /api/v1/agent/sessions/` | `AgentSessionCreateSerializer` -> `201 AgentSessionResponseSerializer` | فعال (`AllowAny`؛ اعمال JWT `sso-core` در `MR-NPC-02`) |
| **بستن نشست** | `DELETE /api/v1/agent/sessions/<uuid>/` | HTTP `204` / `404` / `503` | فعال (`AllowAny`؛ آسیب‌پذیری IDOR در `SEC-NPC-03`) |
| **سلامت و مستندات** | `GET /api/v1/health/live/`، `/ready/`، `/metrics/`، `/api/schema/`، `/api/docs/` | DRF + `drf-spectacular` + Prometheus | فعال (محافظت `/metrics/` و `/docs/` در Nginx در `MR-NPC-02`) |
| **رویدادهای LiveKit** | `metarang.events.v1` (`EVENT_VERSION=1`) | JSON (`TranscriptionEvent`، `PipelineStateEvent`، `PipelineErrorEvent`) | مستند در `docs/UNITY_LIVEKIT_CONTRACT.md`؛ ثبت در `shared-contracts` (`MR-NPC-05`) |
| **سرویس داخلی STT** | `POST http://stt:5001/v1/transcriptions` | PCM16 مونو 16 kHz -> JSON | شبکه خصوصی Compose؛ صف محدود `asyncio.Queue` |
| **سرویس داخلی LLM** | `POST http://llm:5004/v1/chat/stream` | `ChatRequest` JSON -> جریان توکن | شبکه خصوصی Compose؛ سمافور محدود `asyncio.Semaphore` |
| **سرویس داخلی TTS/VC** | `POST http://tts:5002/synthesize` · `POST http://vc:5003/convert` | JSON/WAV -> بایت‌های PCM16 WAV | شبکه خصوصی (قفل‌های `ThreadingHTTPServer` — `PERF-NPC-01`) |
| **سطح موروثی** | ۱۰ مسیر `@csrf_exempt` در `LLM`، ۶ ویو در `STT`، `ws/audio-transcription/`، `ws/rag-chat/` | Django HTTP و Channels WS | منسوخ؛ امن‌سازی یا حذف کامل در `MR-NPC-01` |

> **انحراف قراردادی:** هیچ مشخصه OpenAPI، AsyncAPI یا Protobuf از `ai-npc-engine` هنوز در `WORLD-OF-METARANG/shared-contracts` ثبت نشده و فایل `UnityWebSocketClient.cs` همچنان از WebSocket منسوخ PCM خام استفاده می‌کند (`MR-NPC-05`).

### نمونه کاربرد `POST /api/v1/agent/sessions/` و رویدادهای `metarang.events.v1`

```bash
curl -X POST http://localhost:8000/api/v1/agent/sessions/ \
  -H "Content-Type: application/json" \
  -d '{"user_id":"citizen-hm-2000001","vector_store":"main_store","enable_voice_conversion":false}'
```

پاسخ (`201 Created`):

```json
{
  "session_id": "2e24ec36-1000-4bd1-88e7-5ab66a216cc0",
  "room_name": "agent-session-2e24ec3610004bd188e7",
  "livekit_url": "ws://localhost:7880",
  "access_token": "<short-lived-room-scoped-jwt>",
  "expires_at": "2026-12-19T20:40:00Z"
}
```

بسته‌های جریان متنی LiveKit روی موضوع **`metarang.events.v1`** (`version: 1`؛ وضعیت‌ها: `listening`، `transcribing`، `thinking`، `speaking`، `ready`):

```json
{"type":"transcription","version":1,"session_id":"...","turn_id":"t-1","speaker":"user","text":"سلام متارنگ","final":true,"timestamp":1788264000.123}
{"type":"pipeline_state","version":1,"session_id":"...","turn_id":"t-1","state":"thinking","timestamp":1788264000.200}
{"type":"pipeline_error","version":1,"session_id":"...","turn_id":"t-1","stage":"tts","code":"tts_failed","message":"The AI pipeline could not complete this turn.","recoverable":true,"timestamp":1788264000.350}
```

---

## ۵. دستورات دقیق نصب، Docker Compose، ساخت و آزمون

پیش‌نیازها شامل Docker Engine با **Compose v2**، فایل‌های وزن مدل فقط‌خواندنی (`EMBEDDING_MODEL_PATH_HOST`، `TTS_MODEL_PATH_HOST`، مدل `dorna2` در Ollama) و **NVIDIA Container Toolkit** برای پروفایل `--profile voice-conversion` است.

```bash
# ایجاد .env و تولید کلید تصادفی حداقل ۳۲ کاراکتری LiveKit (هرگز .env را کامیت نکنید)
cp .env.example .env && openssl rand -hex 32

# ساخت و اجرای پشته اصلی (Redis، LiveKit، Django، STT، Ollama، LLM، TTS، agent-worker، OTel/Grafana)
docker compose up --build
# اجرای پس‌زمینه: make up | همراه با CUDA FreeVC: make up-with-vc | محیط تولید TLS: make production-up

# اعتبارسنجی پیکربندی Compose، اجرای مایگریشن‌ها و بررسی پروب‌های سلامت
make config && make migrate && make health
```

### آزمون‌های خودکار (`18` آزمون در `5` فایل فعال)

فایل‌های فعال: `tests/test_config.py`، `tests/test_contracts.py`، `tests/test_audio.py`، `tests/test_service_health.py` و `AgentAPI/tests/test_sessions.py` (فایل‌های `LLM/tests.py` و `STT/tests.py` پوسته خالی هستند — `DEBT-NPC-01`). همواره متغیر `PYTHONDONTWRITEBYTECODE=1` را تنظیم کنید.

```bash
# راستی‌آزمایی محلی بدون وابستگی بیرونی (فقط کتابخانه استاندارد پایتون)
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest tests/test_config.py tests/test_contracts.py -v

# کشف کامل تست‌های unittest (نیازمند numpy، prometheus_client، fastapi و django در venv یا Docker)
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests

# مجموعه آزمون AgentAPI جنگو
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test AgentAPI --settings=tests.django_settings

# اجرای کامل تست‌ها داخل کانتینر و تست دود صوتی LiveKit WAV
make test && make smoke WAV=path/to/spoken-test.wav
```

---

## ۶. ماتریس متغیرهای محیطی و پیکربندی زمان اجرا

| گروه | متغیرها | مقادیر پیش‌فرض | کاربرد و نکات امن‌سازی |
|:---|:---|:---|:---|
| **LiveKit (`LIVEKIT_*`)** | `LIVEKIT_API_KEY`، `LIVEKIT_API_SECRET`، `LIVEKIT_AGENT_NAME`، `LIVEKIT_PUBLIC_URL`، `LIVEKIT_TOKEN_TTL_SECONDS`، `LIVEKIT_EVENT_TOPIC` | `devkey`، *چرخش با `>=32` کاراکتر*، `metarang-agent`، `ws://localhost:7880`، `600`، `metarang.events.v1` | امضای JWT، اعزام کارگر، نشانی WS یونیتی، مدت اعتبار و موضوع رویداد؛ پاک‌سازی `.env.example:5` (`SEC-NPC-03`). |
| **Django (`DJANGO_*`, `CORS_*`)** | `DJANGO_DEBUG`، `DJANGO_SECRET_KEY`، `DJANGO_ALLOWED_HOSTS`، `DJANGO_CSRF_TRUSTED_ORIGINS`، `DJANGO_PORT`، `CORS_ALLOW_ALL_ORIGINS` | `true`، `development-only-change-me`، `localhost,127.0.0.1,npc.metarang.com`، `8000`، `true` | در محیط تولید حتماً `DJANGO_DEBUG=false`، `CORS_ALLOW_ALL_ORIGINS=false` و کلید قوی تنظیم شود (`MR-NPC-02`). |
| **Whisper (`WHISPER_*`, `STT_*`)** | `WHISPER_MODEL`، `WHISPER_DEVICE`، `STT_QUEUE_SIZE`، `STT_INFERENCE_WORKERS` | `turbo`، `auto`، `8`، `1` | چک‌پوینت مدل، انتخاب CUDA/CPU، عمق صف محدود `asyncio.Queue` و تعداد کارگرها. |
| **LLM/RAG (`LLM_*`, `OLLAMA_*`)** | `LLM_MODEL`، `LLM_USE_GPU`، `EMBEDDING_MODEL_PATH_HOST`، `LLM_MAX_CONCURRENT_REQUESTS`، `LLM_STREAM_QUEUE_SIZE`، `OLLAMA_REQUEST_TIMEOUT_SECONDS` | `dorna2`، `true`، مسیر میزبان، `2`، `32`، `180` | برچسب مدل Ollama، فعال‌سازی GPU، مسیر embedding، سمافور هم‌زمانی و مهلت پاسخ. |
| **TTS و VC (`TTS_*`, `VC_*`)** | `TTS_MODEL_PATH_HOST`، `VC_MODEL_PATH_HOST`، `VC_WAVLM_PATH_HOST`، `VC_SPEAKER_ENCODER_PATH_HOST`، `VC_FAILURE_FALLBACK` | `./TTS/best_model_91323.pth`، `./VC/freevc.pth`، چک‌پوینت WavLM/اسپیکر، `true` | وزن‌های عصبی فقط‌خواندنی؛ در صورت خطای FreeVC به صدای مستقیم Coqui TTS بازمی‌گردد. |
| **تشخیص گفتار و عملیات** | `SPEECH_THRESHOLD_DBFS`، `SPEECH_END_SILENCE_MS`، `SENTENCE_QUEUE_SIZE`، `PARTICIPANT_WAIT_TIMEOUT_SECONDS`، `LOG_LEVEL`، `GRAFANA_PORT`، `PROMETHEUS_PORT` | `38` (`-38 dBFS`)، `900`، `2`، `45`، `INFO`، `3000`، `9091` | آستانه VAD انرژی، صف جملات TTS، مهلت اتصال شرکت‌کننده، لاگ OTLP و پورت‌های تله‌متری. |

---

## ۷. دروازه‌های چهارگانه بدون استثنای `ci-actions@v2` و یافته‌های فعال ممیزی جرم‌شناختی

فایل `.github/workflows/metarang-core.yml` **دروازه‌های چهارگانه بدون استثنای `ci-actions@v2`** را اعمال می‌کند:
۱. **`governance`:** پایبندی به Conventional Commits، امضای DCO (`git commit -s`)، `Citizen-ID` معتبر و پیوند به `task-hub`.
۲. **`auto-ci` و `domain-pr-gates`:** بررسی نحو، پایان خط LF، اسکیما و آزمون‌های واحد.
۳. **`security-gate`:** پویش‌های قطعی Gitleaks، Semgrep SAST، Trivy، سنجاق‌کردن هش ۴۰ کاراکتری اکشن‌ها و ممنوعیت کامل حاشیه‌نویسی‌های دورزدن اسکنر.
۴. **`ai-spec-gate`:** تطبیق تحویلی با مشخصات ایشو (باید با `needs: [governance, security-gate]` صف‌بندی شود — نقص ثبت‌شده در `SEC-NPC-06`).

### یافته‌های فعال ممیزی (`AUDIT-v2026.12.19-R3` · `d65cf3925e49`)

| شناسه | شدت | محل دقیق | شواهد راستی‌آزمایی‌شده ممیزی |
|:---|:---:|:---|:---|
| **`SEC-NPC-01`** | **بحرانی (CRITICAL)** | `LLM/views.py:134-168`، `LLM/rag_system.py:77`، `STT/views.py:105-119`، `VC/utils.py:23,57`، `VC/wavlm/WavLM.py:229` | اجرای کد از راه دور بدون احراز هویت (RCE) از طریق سری‌زدایی ناامن: مسیر `@csrf_exempt` `rag_chat_api` ورودی کنترل‌نشده `vector_store_path` را به `FAISS.load_local(..., allow_dangerous_deserialization=True)` می‌دهد؛ `STT/views.py` مسیر دلخواه `model` را به `whisper.load_model()` می‌سپارد؛ `VC/` تابع `torch.load` را بدون `weights_only=True` و `eval(cfg.conv_feature_layers)` را روی `pytorch:1.13.1` منقضی فراخوانی می‌کند و `requirements.txt:172` نسخه `torch==2.4.0` (CVE-2025-32434) را قفل کرده است. |
| **`SEC-NPC-02`** | **بحرانی (CRITICAL)** | `LLM/views.py:56,62,488-538`، `LLM/rag_system.py:53-54`، `STT/views.py:356-393` | حذف دلخواه پوشه‌ها بدون احراز هویت (`shutil.rmtree(vs_path)`) از طریق `POST /api/vector-store/rebuild/` به همراه پیمایش مسیر `user_id` در `LLM/views.py`، `LLM/rss_ingestor.py:65` و `WhisperTrainingView`. |
| **`SEC-NPC-03`** | **بحرانی (CRITICAL)** | `MetaRangNPC/settings.py:23-26,64,152-155`، `AgentAPI/views.py:42-43,150-151`، `MetaRangNPC/asgi.py:21` | نبود کامل احراز هویت، CSRF و محدودیت نرخ: `AgentAPI` از `AllowAny` استفاده می‌کند (ایجاد نامحدود اتاق LiveKit/GPU + حذف IDOR)، ۱۰ مسیر `LLM` دارای `@csrf_exempt` هستند، `DEBUG=True` و `CORS_ALLOW_ALL_ORIGINS=True` پیش‌فرض‌اند، ASGI فاقد `AllowedHostsOriginValidator` (CSWSH) است، سرویس‌های داخلی/Redis فاقد احراز هویت/mTLS هستند و `.env.example:5` یک کلید واقعی ۶۴ هگزی `LIVEKIT_API_SECRET` دارد. |
| **`SEC-NPC-04`** | **بالا (HIGH)** | `LLM/views.py:295-408`، `LLM/rag_system.py:210,234,314-412`، `LLM/templates/rag_chat.html:959` | آسیب‌پذیری SSRF بدون محدودیت از طریق `feedparser`/`trafilatura`، تزریق غیرمستقیم پرامپت و مسمومیت حافظه چندنوبتی توسط تکه‌های خام RSS در `PromptTemplate` و XSS ذخیره‌شده/DOM (OWASP LLM05) از طریق `marked.parse()` پالایش‌نشده در `.innerHTML`. |
| **`SEC-NPC-05`** | **بالا (HIGH)** | `LLM/models.py:13`، `STT/views.py:168-178,427-530`، `VC/utils.py:241` | آپلود بدون محدودیت پسوند زیر `/media/`، شرایط مسابقه در فایل ثابت `temp_optimized.wav`، تزریق سرآیند `Content-Disposition`، پیمایش مسیر ZIP و DoS نامحدود `num_samples`، استفاده از `subprocess.getoutput` در `VC/utils.py:241` و نبود import برای `traceback` (`LLM/views.py:454,480`). |
| **`SEC-NPC-06`** | **بالا (HIGH)** | `.github/workflows/metarang-core.yml:16-20,37`، `.github/add-to-project.yml:15-17`، درخت گیت | حذف `security-gate` از `needs` در `ai-spec-gate`؛ استفاده `.github/add-to-project.yml` یتیم از `@v1.0.2` سنجاق‌نشده با هدف `iranpsc`؛ کامیت‌شدن `16` فایل `.pyc`، `celerybeat-schedule`، `TTS/tts_serverlog` و `127` فایل `staticfiles/`؛ نبود `metarang.dna.json` و `AGENTS.md`. |
| **`PERF-NPC-01`** | **بالا (HIGH)** | `TTS/tts_server.py:63,170`، `VC/vc_server.py:103,267`، `STT/consumers.py:32,53-77` | نخ‌های نامحدود `ThreadingHTTPServer` پشت قفل‌های سراسری `SYNTH_LOCK`/`INFER_LOCK` (بدون رد بار `429`)؛ بارگذاری یک مدل کامل Whisper در VRAM به ازای هر اتصال WebSocket در `AudioTranscriptionConsumer` (خطای OOM در ۵ تا ۱۰ کلاینت). |
| **`PERF-NPC-02`** | **بالا (HIGH)** | `MetaRangNPC/settings.py:88`، `LLM/rag_system.py:82-103,353`، `services/llm_server.py:106` | SQLite تک‌میزبان و فایل‌های محلی FAISS/رسانه مانع مقیاس‌پذیری افقی هستند؛ `RAGSession` در هر نوبت FAISS را از دیسک بازخوانی می‌کند؛ `llm_server.py:106` در هر درخواست `rglob('index.faiss')` اجرا می‌کند؛ `append_documents` فاقد `FileLock` است. |
| **`DEBT-NPC-01`** | **متوسط (MEDIUM)** | `realtime_agent/audio.py:26-113`، `worker.py:423-425`، `UnityWebSocketClient.cs`، `tests/` | تشخیص گفتار صرفاً مبتنی بر انرژی باعث حذف barge-in و بازنمونه‌برداری فیلترنشده `np.interp` می‌شود؛ `UnityWebSocketClient.cs` از API حذف‌شده `WWW` خارج از نخ اصلی استفاده می‌کند؛ `requirements.txt` حجیم ۲۰۲ بسته‌ای + ناهمگونی سه‌گانه OTel؛ پوسته خالی `LLM/tests.py` و `STT/tests.py`. |

---

## ۸. گردش‌کار Issue-First در `task-hub`، دفترکل منصفانه امتیاز XP و ۵ خزانه حاکمیتی

هر مشارکت مهندسی نیازمند یک `Task-UID` مصوب در **`WORLD-OF-METARANG/task-hub`** با زیر-ایشوی پیوندخورده **پیش از** ارسال شاخه (push)، امضای DCO (`git commit -s`)، شناسه معتبر `Citizen-ID` برای ثبت در **دفترکل منصفانه امتیاز XP و رزومه بین‌المللی**، سند تحویل دوزبانه در `docs/tasks/<TASK-UID>/README.md` و حفظ هم‌ترازی کامل ۷ زبانه `README.md` است.

### نقشه راه اولویت‌بندی‌شده (`WORLD-OF-METARANG/task-hub`)

| شناسه تسک | اولویت | عنوان ابتکار و محدوده کلیدی |
|:---|:---:|:---|
| **`MR-NPC-01`** | **P0** | امن‌سازی یا حذف کامل RCE، `rmtree`، SSRF و XSS در `LLM/` و `STT/` (مهار ریشه مسیر، ایزوله‌سازی SHA-256، مسدودسازی IP خصوصی، اعتبارسنجی آپلود و DOMPurify). |
| **`MR-NPC-02`** | **P0** | اعمال احراز هویت یکپارچه تونل زمان (SSO) با JWT `sso-core`، بررسی مالکیت، محدودیت نرخ DRF، `DEBUG=False`، `AllowedHostsOriginValidator`، محافظت Nginx، ACLهای Redis + mTLS و پاک‌سازی `.env.example`. |
| **`MR-NPC-03`** | **P1** | ارتقای PyTorch (`>=2.6.0`، CVE-2025-32434)، حذف `pytorch:1.13.1`، اجبار `weights_only=True`، جایگزینی `eval()` در `WavLM.py:229`، حذف `subprocess.getoutput`، همگام‌سازی OTel و حذف `.pyc`/لاگ/`staticfiles/` با `git rm`. |
| **`MR-NPC-04`** | **P1** | حفاظ‌های ضد تزریق پرامپت با جداسازی نقش‌ها در `ChatOllama`، پالایش و محدودسازی تکه‌های RSS، اعتبارسنجی خروجی و حافظه نشست با TTL. |
| **`MR-NPC-05`** | **P1** | اصلاح `metarang-core.yml:37` (`needs: [governance, security-gate]`)، پاک‌سازی `.github/add-to-project.yml`، افزودن `metarang.dna.json`/`AGENTS.md`، ثبت OpenAPI/AsyncAPI در `shared-contracts`، مهاجرت یونیتی به LiveKit SDK و پوشش تست `>=80%`. |
| **`MR-NPC-06`** | **P2** | ذخیره‌سازی بدون حالت فرامقیاس (PostgreSQL، S3/MinIO، Qdrant/pgvector)، FastAPI صف‌دار برای TTS/VC با پاسخ `429`، ویسپر CUDA FP16، Silero VAD + barge-in و بازنمونه‌برداری چندفازی. |

### ۵ خزانه حاکمیتی (منابع مرجع اکوسیستم)

| خزانه | مخزن | سند مرجع |
|:---:|:---|:---|
| **خزانه ۱** | [`WORLD-OF-METARANG/audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) | `catalog/ai-mcp-graph/ai-npc-engine/FORENSIC_DOSSIER.md` و `technical-analysis.json` |
| **خزانه ۲** | [`WORLD-OF-METARANG/code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) | `snapshots/repos/ai-npc-engine.symbols.json` (تمام `163` نماد نمایه‌شده) |
| **خزانه ۳** | [`WORLD-OF-METARANG/repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) | `topology/agents-guides/ai-npc-engine.GEMINI.md` |
| **خزانه ۴** | [`WORLD-OF-METARANG/executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) | `architecture/dossiers/ai-mcp-graph/ai-npc-engine-charter.md` |
| **خزانه ۵** | [`WORLD-OF-METARANG/metarang-media`](https://github.com/WORLD-OF-METARANG/metarang-media) | `geo-dossiers/ai-npc-engine.md` |

---

<!-- METARANG-GOV-GRAPH:START -->
## گراف زندهٔ حاکمیت، توپولوژی میان‌مخزنی و گوگل‌شیت مرکزی

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **نقش رسمی و لایهٔ معماری:** `ai-npc-engine` · `ai` / `ai-agents-mcp` (`ci_profile: python-ai`) — Python autonomous AI NPC dialogue, memory & spatial behavior engine | موتور هوش مصنوعی تعامل، حافظه و رفتار شهروندان هوشمند (NPC) متارنگ
- **مسیر تحویل GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **مخزن‌های صفحهٔ کنترل حاکمیت:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [قانون اساسی زنده `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **تأمین‌کنندگان بالادستی:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **مصرف‌کنندگان پایین‌دستی (همتایان `LOCKSTEP`):** ندارد (گره مستقل یا صفحهٔ کنترل)
- **الگوریتم‌های ثبت‌شدهٔ هسته (`GOV-ALGO-10`):** [`ALG-AI-06`](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/LLM/rag_service.py#L124-L143) (get_answer_for_user) · [رجیستری مرکزی](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **گوگل‌شیت مرکزی ۱۰ تبه (لینک‌های مستقیم عمومی با سطح Commenter):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
