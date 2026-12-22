<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 27fff4d22f8f -->
<div dir="rtl" lang="ar-SA" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ai-npc-engine" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ai-npc-engine" />
  <meta itemprop="programmingLanguage" content="Python, C#, YAML, Shell" />
  <meta itemprop="license" content="https://spdx.org/licenses/AGPL-3.0-only.html" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ar-SA" />

[![إصدار التدقيق](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)
[![استقرار المنظومة](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)
[![التدفقات التشغيلية](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)

**اللغات:** [English](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/README.md) | [فارسی](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.fa.md) | [العربية](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ar.md) | [Русский](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ru.md) | [中文](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.zh.md) | [Türkçe](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.tr.md) | [日本語](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ja.md)
<!-- METARANG-7LANG-HEADER-END -->

# عالم متارنغ (ميتافيرس الألوان) / `ai-npc-engine` (`REPO-039`)

يمثل المستودع `WORLD-OF-METARANG/ai-npc-engine` الواجهة الخلفية مزدوجة البنية للمحادثة الصوتية الفورية لأفاتارات الشخصيات غير القابلة للعب بالذكاء الاصطناعي (AI NPC) لخدمة المواطنين ثلاثيي الأبعاد في **عالم متارنغ (ميتافيرس الألوان)** (بهدف استيعاب أكثر من ۱۰۰ مليون مستخدم متزامن في المنظومة). ينسق المحرك خط معالجة صوتي متكامل (**تحويل الكلام إلى نص Whisper STT -> نموذج لغوي Ollama/FAISS RAG -> تحويل النص إلى كلام Coqui VITS TTS -> تحويل صوتي اختياري FreeVC/WavLM**) عبر **LiveKit WebRTC** مستضاف ذاتياً، إلى جانب مستوى تحكم Django 5.2، ومحولات استدلال داخلية بـ FastAPI، ومنظومة مراقبة OpenTelemetry/Prometheus/Grafana، وتطبيقات Django HTTP/WebSocket الموروثة (`LLM/`، `STT/`، `TTS/`، `VC/`، `UnityWebSocketClient.cs`). تم التحقق من جميع الحقائق والأرقام والرموز والملاحظات الأمنية وخارطة الطريق أدناه مقابل الالتزام `d65cf3925e49a8708623a0b87eb704a528ff9e1d` على فرع `origin/main` ضمن خط أساس التدقيق **`AUDIT-v2026.12.19-R3`**.

---

## ١. الدور المعماري وتصنيف الحوكمة رباعي الأبعاد (4D Taxonomy)

يفصل `ai-npc-engine` التحكم بالجلسات عن نقل الوسائط الفوري. يعمل Django (`MetaRangNPC` + `AgentAPI`) حصرياً كمستوى تحكم HTTP: يتحقق من طلبات الجلسة، وينشئ غرف LiveKit معزولة لمشاركين اثنين، ويصدر رموز JWT قصيرة الأجل مخصصة للغرفة (تسمح بنشر الميكروفون والاشتراك فقط)، ويرسل العامل `metarang-agent` (`realtime_agent/worker.py`) بشكل صريح. لا تمر البيانات الصوتية الفورية عبر Django REST مطلقاً. داخل شبكة Docker Compose الخاصة، يربط `realtime_agent/worker.py` إطارات WebRTC بالخدمات الداخلية `stt:5001` و`llm:5004` و`tts:5002` وخدمة CUDA `vc:5003`، مع بث أحداث الحوار المهيكلة عبر موضوع LiveKit `metarang.events.v1`.

| بُعد الحوكمة | القيمة الموثقة | مصدر الدليل |
|:---|:---|:---|
| **معرف المستودع واسمه** | `REPO-039` · `WORLD-OF-METARANG/ai-npc-engine` | `audit-engine/catalog/index-40-repos.json` |
| **الفرع العلمي والمرحلة** | `ai-mcp-graph` (`stage3-ai-mcp`) | نطاق حوكمة المرحلة الثالثة |
| **مستوى التنفيذ والنشر** | `Backend-Go-Laravel` · `docker-compose-gpu-microservices` | تدقيق الشيفرة و`docker-compose.yml` |
| **مستوى الأهمية والجاهزية** | `Tier-2-Core-Domain` · **`77%`** | `AUDIT-v2026.12.19-R3` |
| **بصمة الالتزام الأساسي (`main`)** | `d65cf3925e49a8708623a0b87eb704a528ff9e1d` | `git rev-parse origin/main` |
| **الترخيص وملكية الشيفرة** | `AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`، `.github/CODEOWNERS` |
| **المكدس التقني الرئيسي** | Python 3.11/3.12 (`.py:91`)، JS (`.js:20`)، YAML (`.yaml:9`، `.yml:4`)، MD (`.md:8`)، Shell (`.sh:4`)، JSON (`.json:3`)، C# | فحص شجرة Git الحتمي |
| **حجم الشيفرة المصدرية** | `298` ملفاً متتبعاً (`16` ملف `.pyc` ثنائي مُلتزَم به)، `10,777` سطراً مصدرياً/سير عمل (`11,402` سطراً إجمالياً) | فحص شجرة Git + تحليل AST |
| **الرموز والاختبارات** | `163` رمزاً مفهرساً من الطرف الأول · `18` اختباراً آلياً عبر `5` ملفات اختبار نشطة (`13` ملف اختبار، `625` سطر اختبار) | `code-graph/snapshots/repos/ai-npc-engine.symbols.json` |
| **نظراء القفل الذري** | `world-3d-client`، `world-3d-server`، `sso-core`، `shared-contracts`، `ai-mcp-server` | تدقيق RPC والتكوين العابر للمستودعات |
| **النطاقات المستهلكة** | `accounts.irpsc.com`، `api.metarang.com` | تكوين بوابة الدخول الموحد نفق الزمن (SSO) وAPI |

---

## ٢. المعمارية العابرة للمستودعات وتدفقات خط المعالجة الفوري

يتكامل المحرك مع **عملاء Unity ثلاثيي الأبعاد** (`world-3d-client`، `world-3d-server`) و**بوابة الدخول الموحد نفق الزمن (SSO)** (`sso-core`، ضمن `MR-NPC-02`)، ومستودع العقود المشتركة **`shared-contracts`** (`MR-NPC-05`)، و**`ai-mcp-server`**.

### مخطط المكونات وطوبولوجيا الشبكة

```mermaid
flowchart LR
    Unity["عميل Unity (world-3d-client)\nLiveKit SDK: ميكروفون + أحداث"]
    AgentAPI["Django AgentAPI\n/api/v1/agent/sessions/"]
    DB[("قاعدة بيانات SQLite")]
    LiveKit["LiveKit v1.13.5\nWS :7880 و WebRTC"]
    Redis[("Redis 7.4")]
    Worker["realtime_agent/worker.py\nكشف الصوت + SentenceBuffer"]
    STT["stt:5001\nWhisper"]
    LLM["llm:5004\nOllama/FAISS"]
    TTS["tts:5002\nCoqui VITS"]
    VC["vc:5003 (GPU)\nFreeVC/WavLM"]
    OTel["OTel :4317\nLoki/Tempo/Prom/Grafana"]

    Unity -->|"1. تحكم HTTPS"| AgentAPI
    AgentAPI --> DB
    AgentAPI -->|"2. إنشاء غرفة + إرسال وكيل"| LiveKit
    LiveKit <--> Redis
    Unity <-->|"3. WebRTC + metarang.events.v1"| LiveKit
    LiveKit <-->|"4. إطارات PCM 16kHz/48kHz"| Worker
    Worker -->|"POST /v1/transcriptions"| STT
    Worker -->|"POST /v1/chat/stream"| LLM
    Worker -->|"POST /synthesize"| TTS
    TTS -->|"WAV اختياري"| VC
    VC -->|"WAV محوّل"| Worker
    AgentAPI -.->|"OTLP + /metrics"| OTel
    Worker -.->|"OTLP + :9090"| OTel
```

### تسلسل الصوت الفوري لكل جولة حوار (`metarang.events.v1`)

يستدعي عميل Unity نقطة `POST /api/v1/agent/sessions/`، وينضم إلى LiveKit برمز JWT مدته عشر دقائق، وينشر مسار `Microphone` واحداً. يخزّن `realtime_agent/worker.py` إطارات PCM16 أحادية بتردد 16 كيلوهرتز (20 مللي ثانية، حلقة من 500 إطار)، ويحدد نهاية الكلام في الذاكرة عبر `EnergyEndpointDetector` (الإصدار الأول يستبعد المقاطعة الصوتية barge-in)، ثم ينسخ الكلام عبر Whisper، ويبث رموز FAISS/Ollama عبر `SentenceBuffer` بسعة جملتين إلى Coqui VITS ثم اختيارياً إلى FreeVC/WavLM، ويعيد أخذ عينات WAV إلى 48 كيلوهرتز أحادي وينشر مسار `agent-audio`.

```mermaid
sequenceDiagram
    autonumber
    participant U as عميل Unity
    participant D as AgentAPI
    participant LK as LiveKit WebRTC
    participant W as realtime_agent/worker.py
    participant STT as Whisper STT
    participant LLM as Ollama/FAISS RAG
    participant TTS as Coqui VITS TTS
    participant VC as FreeVC/WavLM VC

    U->>D: POST /api/v1/agent/sessions/
    D->>LK: إنشاء غرفة (max=2) + إرسال metarang-agent
    D-->>U: 201 Created (session_id, room_name, livekit_url, access_token)
    U->>LK: اتصال WebRTC + نشر الميكروفون
    LK->>W: JobRequest -> accept_request
    W-->>U: metarang.events.v1: pipeline_state ("listening")
    U->>LK: صوت منطوق (Opus -> 16kHz PCM16)
    LK->>W: EnergyEndpointDetector -> مخزن العبارة
    W-->>U: metarang.events.v1: pipeline_state ("transcribing")
    W->>STT: POST stt:5001/v1/transcriptions
    STT-->>W: النص النهائي
    W-->>U: metarang.events.v1: transcription (user, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("thinking")
    W->>LLM: POST llm:5004/v1/chat/stream
    loop تدفق الرموز -> SentenceBuffer (queue=2)
        LLM-->>W: رموز نصية
        W-->>U: metarang.events.v1: transcription (agent, final=false)
        W->>TTS: POST tts:5002/synthesize
        TTS-->>W: ملف WAV للجملة
        opt enable_voice_conversion == true
            W->>VC: POST vc:5003/convert
            VC-->>W: ملف WAV محوّل
        end
        W-->>U: metarang.events.v1: pipeline_state ("speaking")
        W->>LK: نشر agent-audio (48kHz PCM16)
        LK->>U: تشغيل WebRTC
    end
    W-->>U: metarang.events.v1: transcription (agent, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("listening")
```

---

## ٣. تشريح الشيفرة المصدرية وجدول الرموز الأساسية من الطرف الأول

يضم `ai-npc-engine` عدد `298` ملفاً متتبعاً (`16` ملف `.pyc` مُلتزَم به)، و`10,777` سطراً مصدرياً/سير عمل (`11,402` سطراً إجمالياً)، و**`163` رمزاً مفهرساً من الطرف الأول** (خريطة AST الكاملة: [`code-graph/snapshots/repos/ai-npc-engine.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/ai-npc-engine.symbols.json)).

| الوحدة / الملف | الدور والطبقة | عدد الأسطر | الرموز الأساسية من الطرف الأول |
|:---|:---|:---:|:---|
| **`MetaRangNPC/`** | إعدادات Django 5.2، قنوات ASGI، Celery | `262` | `env_bool`, `env_list`, `debug_task` |
| **`AgentAPI/`** | واجهة جلسات LiveKit، إصدار JWT، OpenAPI، Prometheus | `439` | `AgentSession`, `AgentSessionAdmin`, `AgentApiConfig`, `create_participant_token`, `provision_room_and_agent`, `delete_room`, `AgentSessionCreateSerializer`, `AgentSessionResponseSerializer`, `ErrorSerializer`, `HealthSerializer`, `AgentSessionCreateView`, `AgentSessionDeleteView`, `LiveHealthView`, `ReadyHealthView`, `MetricsView` |
| **`pipeline_core/`** | تكوين بيئي محدد الأنواع، عقود `metarang.events.v1`، سجلات OTel | `390` | `ConfigurationError`, `env_bool`, `env_int`, `env_float`, `require_env`, `validate_url`, `safe_identifier`, `AgentSettings`, `data_root`, `TranscriptionEvent`, `PipelineStateEvent`, `PipelineErrorEvent`, `JsonFormatter`, `configure_observability`, `get_tracer`, `inject_trace_headers`, `extract_trace_context` |
| **`realtime_agent/`** | عامل LiveKit، كشف الصوت بالطاقة، إعادة أخذ العينات، عميل HTTP | `760` | `SentenceBuffer`, `accept_request`, `send_event`, `play_wav`, `handle_turn`, `realtime_session`, `EndpointConfig`, `EnergyEndpointDetector`, `wav_to_pcm16_mono`, `pcm_frames`, `PipelineServiceError`, `PipelineClient` |
| **`services/`** | محولات FastAPI لـ Whisper STT وبث FAISS/Ollama | `418` | `ChatRequest`, `Runtime`, `lifespan`, `live`, `ready`, `metrics`, `_resolve_store`, `_user_memory_path`, `chat_stream`, `TranscriptionJob`, `WhisperRuntime`, `transcribe` |
| **`LLM/`** | محرك RAG الموروث، مدير FAISS، ملتقط RSS، العروض | `1,978` | `RAGService`, `VectorStoreManager`, `MemoryManager`, `RSSUpdater`, `RAGSession`, `RSSIngestor`, `RSSIngestResult`, `VoiceSample`, `RAGChatConsumer`, `extract_text_from_file`, `schedule_rag_warmup`, `rag_chat_api`, `tts_api`, `upload_rss_feed`, `vector_store_rebuild_api`, `vc_convert_api` |
| **`STT/`** | عروض HTTP/WS الموروثة لـ Whisper، التسجيلات، التدريب الدقيق | `1,397` | `AudioTranscriptionConsumer`, `AudioRecording`, `FineTuningJob`, `WhisperTrainingForm`, `WhisperTrainingView`, `run_training_sequence`, `training_sequence`, `get_whisper_model`, `record_audio`, `create_sample_dataset` |
| **`TTS/`** | مولد الصوت العصبي Coqui VITS (المنفذ `:5002`) | `201` | `clean_text`, `synthesize_wav_bytes`, `Handler` |
| **`VC/`** | خادم تحويل الصوت عبر CUDA بـ FreeVC + WavLM-Large + SpeakerEncoder (`:5003`) | `3,463` | `SynthesizerTrn`, `Generator`, `Encoder`, `SpeakerEncoder`, `ResidualCouplingBlock`, `MultiPeriodDiscriminator`, `WavLM`, `WavLMConfig`, `HParams`, `load_checkpoint`, `convert`, `Handler` |
| **`UnityWebSocketClient.cs`** | عميل Unity WebSocket قديم يعتمد PCM الخام | `368` | `UnityWebSocketClient` |
| **`scripts/` و `.github/`** | فحص الجاهزية، اختبار الدخان LiveKit WAV، سير عمل CI | `283` | `http_check`, `tcp_check`, `run`, `main`, `MetaRang Unified Governance & CI` |

---

## ٤. العقود وواجهة الجلسات ومصفوفة التحقق لـ `metarang.events.v1` والخدمات المصغرة

| المستوى | نقطة النهاية / الموضوع | المخطط والنقل | الحالة والانحراف |
|:---|:---|:---|:---|
| **واجهة الجلسات** | `POST /api/v1/agent/sessions/` | `AgentSessionCreateSerializer` -> `201 AgentSessionResponseSerializer` | نشطة (`AllowAny`؛ فرض JWT من `sso-core` في `MR-NPC-02`) |
| **إنهاء الجلسة** | `DELETE /api/v1/agent/sessions/<uuid>/` | HTTP `204` / `404` / `503` | نشطة (`AllowAny`؛ ثغرة IDOR في `SEC-NPC-03`) |
| **الصحة والوثائق** | `GET /api/v1/health/live/`، `/ready/`، `/metrics/`، `/api/schema/`، `/api/docs/` | DRF + `drf-spectacular` + Prometheus | نشطة (تقييد `/metrics/` و`/docs/` في Nginx ضمن `MR-NPC-02`) |
| **أحداث LiveKit** | `metarang.events.v1` (`EVENT_VERSION=1`) | JSON (`TranscriptionEvent`، `PipelineStateEvent`، `PipelineErrorEvent`) | `docs/UNITY_LIVEKIT_CONTRACT.md`؛ التصدير إلى `shared-contracts` (`MR-NPC-05`) |
| **STT الداخلي** | `POST http://stt:5001/v1/transcriptions` | PCM16 أحادي 16 kHz -> JSON | شبكة خاصة؛ صف محدود `asyncio.Queue` |
| **LLM الداخلي** | `POST http://llm:5004/v1/chat/stream` | `ChatRequest` JSON -> بث رموز | شبكة خاصة؛ إشارة تزامن محدودة `asyncio.Semaphore` |
| **TTS/VC الداخلي** | `POST http://tts:5002/synthesize` · `POST http://vc:5003/convert` | JSON/WAV -> بايتات PCM16 WAV | شبكة خاصة (أقفال `ThreadingHTTPServer` — `PERF-NPC-01`) |
| **السطح الموروث** | ١٠ مسارات `@csrf_exempt` في `LLM`، ٦ عروض في `STT`، `ws/audio-transcription/`، `ws/rag-chat/` | Django HTTP و Channels WS | متقادم؛ التحصين أو الإزالة في `MR-NPC-01` |

> **انحراف العقود:** لا توجد مواصفات OpenAPI أو AsyncAPI أو Protobuf مسجلة بعد في `WORLD-OF-METARANG/shared-contracts`، ولا يزال `UnityWebSocketClient.cs` يعتمد WebSocket متقادماً لـ PCM الخام (`MR-NPC-05`).

### مثال استخدام `POST /api/v1/agent/sessions/` و`metarang.events.v1`

```bash
curl -X POST http://localhost:8000/api/v1/agent/sessions/ \
  -H "Content-Type: application/json" \
  -d '{"user_id":"citizen-hm-2000001","vector_store":"main_store","enable_voice_conversion":false}'
```

الاستجابة (`201 Created`):

```json
{
  "session_id": "2e24ec36-1000-4bd1-88e7-5ab66a216cc0",
  "room_name": "agent-session-2e24ec3610004bd188e7",
  "livekit_url": "ws://localhost:7880",
  "access_token": "<short-lived-room-scoped-jwt>",
  "expires_at": "2026-12-19T20:40:00Z"
}
```

حمولات التدفق النصي لـ LiveKit على الموضوع **`metarang.events.v1`** (`version: 1`؛ الحالات: `listening`، `transcribing`، `thinking`، `speaking`، `ready`):

```json
{"type":"transcription","version":1,"session_id":"...","turn_id":"t-1","speaker":"user","text":"سلام متارنگ","final":true,"timestamp":1788264000.123}
{"type":"pipeline_state","version":1,"session_id":"...","turn_id":"t-1","state":"thinking","timestamp":1788264000.200}
{"type":"pipeline_error","version":1,"session_id":"...","turn_id":"t-1","stage":"tts","code":"tts_failed","message":"The AI pipeline could not complete this turn.","recoverable":true,"timestamp":1788264000.350}
```

---

## ٥. أوامر التثبيت وDocker Compose والبناء والاختبار الدقيقة

يتطلب محرك Docker مع **Compose v2**، ونقاط فحص النماذج للقراءة فقط (`EMBEDDING_MODEL_PATH_HOST`، `TTS_MODEL_PATH_HOST`، نموذج Ollama `dorna2`)، وحزمة **NVIDIA Container Toolkit** عند تفعيل `--profile voice-conversion`.

```bash
# تهيئة ملف .env وتوليد سر LiveKit عشوائي لا يقل عن 32 محرفاً (لا تلتزم بـ .env مطلقاً)
cp .env.example .env && openssl rand -hex 32

# بناء وتشغيل المكدس الأساسي (Redis وLiveKit وDjango وSTT وOllama وLLM وTTS وagent-worker وOTel/Grafana)
docker compose up --build
# في الخلفية: make up | مع CUDA FreeVC: make up-with-vc | الإنتاج مع TLS: make production-up

# التحقق من طوبولوجيا Compose وتشغيل الترحيلات وفحوصات الجاهزية
make config && make migrate && make health
```

### الاختبارات الآلية (`18` اختباراً عبر `5` ملفات نشطة)

الملفات النشطة: `tests/test_config.py`، `tests/test_contracts.py`، `tests/test_audio.py`، `tests/test_service_health.py`، `AgentAPI/tests/test_sessions.py` (بينما `LLM/tests.py` و`STT/tests.py` ملفات فارغة — `DEBT-NPC-01`). اضبط `PYTHONDONTWRITEBYTECODE=1` دائماً.

```bash
# تحقق محلي بالمكتبة القياسية فقط (دون حزم خارجية)
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest tests/test_config.py tests/test_contracts.py -v

# اكتشاف اختبارات unittest الكامل (يتطلب numpy وprometheus_client وfastapi وdjango داخل venv/Docker)
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests

# مجموعة اختبارات Django AgentAPI
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test AgentAPI --settings=tests.django_settings

# مجموعة الاختبارات داخل الحاوية واختبار الدخان الصوتي LiveKit WAV
make test && make smoke WAV=path/to/spoken-test.wav
```

---

## ٦. مصفوفة متغيرات البيئة وتكوين وقت التشغيل

| المجموعة | المتغيرات | القيم الافتراضية | الغرض وملاحظات التحصين |
|:---|:---|:---|:---|
| **LiveKit (`LIVEKIT_*`)** | `LIVEKIT_API_KEY`، `LIVEKIT_API_SECRET`، `LIVEKIT_AGENT_NAME`، `LIVEKIT_PUBLIC_URL`، `LIVEKIT_TOKEN_TTL_SECONDS`، `LIVEKIT_EVENT_TOPIC` | `devkey`، *تدوير `>=32` محرفاً*، `metarang-agent`، `ws://localhost:7880`، `600`، `metarang.events.v1` | توقيع JWT، الإرسال، عنوان WS لـ Unity، مدة الصلاحية، موضوع الأحداث؛ تنظيف `.env.example:5` (`SEC-NPC-03`). |
| **Django (`DJANGO_*`, `CORS_*`)** | `DJANGO_DEBUG`، `DJANGO_SECRET_KEY`، `DJANGO_ALLOWED_HOSTS`، `DJANGO_CSRF_TRUSTED_ORIGINS`، `DJANGO_PORT`، `CORS_ALLOW_ALL_ORIGINS` | `true`، `development-only-change-me`، `localhost,127.0.0.1,npc.metarang.com`، `8000`، `true` | ضبط `DJANGO_DEBUG=false` و`CORS_ALLOW_ALL_ORIGINS=false` وسر قوي في الإنتاج (`MR-NPC-02`). |
| **Whisper (`WHISPER_*`, `STT_*`)** | `WHISPER_MODEL`، `WHISPER_DEVICE`، `STT_QUEUE_SIZE`، `STT_INFERENCE_WORKERS` | `turbo`، `auto`، `8`، `1` | نقطة فحص النموذج، توجيه CUDA/CPU، صف `asyncio.Queue` محدود وعدد العمال. |
| **LLM/RAG (`LLM_*`, `OLLAMA_*`)** | `LLM_MODEL`، `LLM_USE_GPU`، `EMBEDDING_MODEL_PATH_HOST`، `LLM_MAX_CONCURRENT_REQUESTS`، `LLM_STREAM_QUEUE_SIZE`، `OLLAMA_REQUEST_TIMEOUT_SECONDS` | `dorna2`، `true`، مسار المضيف، `2`، `32`، `180` | نموذج Ollama، خيار GPU، مسار التضمينات، سمافور التزامن، ومهلة الانتظار. |
| **TTS و VC (`TTS_*`, `VC_*`)** | `TTS_MODEL_PATH_HOST`، `VC_MODEL_PATH_HOST`، `VC_WAVLM_PATH_HOST`، `VC_SPEAKER_ENCODER_PATH_HOST`، `VC_FAILURE_FALLBACK` | `./TTS/best_model_91323.pth`، `./VC/freevc.pth`، نقاط WavLM والمتحدث، `true` | أوزان عصبية للقراءة فقط؛ العودة التلقائية لصوت Coqui TTS المباشر عند فشل VC. |
| **كشف الكلام والعمليات** | `SPEECH_THRESHOLD_DBFS`، `SPEECH_END_SILENCE_MS`، `SENTENCE_QUEUE_SIZE`، `PARTICIPANT_WAIT_TIMEOUT_SECONDS`، `LOG_LEVEL`، `GRAFANA_PORT`، `PROMETHEUS_PORT` | `38` (`-38 dBFS`)، `900`، `2`، `45`، `INFO`، `3000`، `9091` | كشف الصوت بالطاقة، صف الجمل، مهلة الانضمام، سجلات OTLP ومنافذ القياس. |

---

## ٧. بوابات الجودة والأمان الأربع `ci-actions@v2` والنتائج الجنائية النشطة

يفرض `.github/workflows/metarang-core.yml` **بوابات الجودة والأمان الأربع `ci-actions@v2`**:
١. **`governance`:** الالتزامات التقليدية، توقيع DCO (`git commit -s`)، معرف `Citizen-ID`، والربط بـ `task-hub`.
٢. **`auto-ci` و `domain-pr-gates`:** فحص الصياغة، نهايات الأسطر LF، التحقق من المخططات والاختبارات.
٣. **`security-gate`:** فحوصات Gitleaks وSemgrep SAST وTrivy وتثبيت SHA من 40 محرفاً للإجراءات ومنع أي تجاوزات مضمّنة للماسحات.
٤. **`ai-spec-gate`:** مطابقة المخرجات مع مواصفات القضية (يجب ترتيبه عبر `needs: [governance, security-gate]` — `SEC-NPC-06`).

### نتائج التدقيق الجنائي النشطة (`AUDIT-v2026.12.19-R3` · `d65cf3925e49`)

| المعرف | الخطورة | الموقع الدقيق | الأدلة الجنائية الموثقة |
|:---|:---:|:---|:---|
| **`SEC-NPC-01`** | **حرج (CRITICAL)** | `LLM/views.py:134-168`، `LLM/rag_system.py:77`، `STT/views.py:105-119`، `VC/utils.py:23,57`، `VC/wavlm/WavLM.py:229` | تنفيذ شيفرة عن بُعد دون مصادقة (RCE) عبر إلغاء تسلسل غير آمن: يمرر `rag_chat_api` (`@csrf_exempt`) مسار `vector_store_path` غير موثوق إلى `FAISS.load_local(..., allow_dangerous_deserialization=True)`؛ ويمرر `STT/views.py` مسارات `model` عشوائية إلى `whisper.load_model()`؛ ويستدعي `VC/` دالة `torch.load` دون `weights_only=True` و`eval(cfg.conv_feature_layers)` على `pytorch:1.13.1` المنتهي الدعم بينما يثبت `requirements.txt:172` الإصدار `torch==2.4.0` (CVE-2025-32434). |
| **`SEC-NPC-02`** | **حرج (CRITICAL)** | `LLM/views.py:56,62,488-538`، `LLM/rag_system.py:53-54`، `STT/views.py:356-393` | حذف عشوائي للمجلدات دون مصادقة (`shutil.rmtree(vs_path)`) عبر `POST /api/vector-store/rebuild/` إضافةً إلى اجتياز المسار عبر `user_id` في `LLM/views.py` و`LLM/rss_ingestor.py:65` و`WhisperTrainingView`. |
| **`SEC-NPC-03`** | **حرج (CRITICAL)** | `MetaRangNPC/settings.py:23-26,64,152-155`، `AgentAPI/views.py:42-43,150-151`، `MetaRangNPC/asgi.py:21` | غياب كامل للمصادقة وCSRF وتحديد المعدل: يثبت `AgentAPI` صلاحية `AllowAny` (إنشاء غير محدود لغرف LiveKit/GPU + حذف IDOR)، و١٠ مسارات `LLM` معفاة بـ `@csrf_exempt`، و`DEBUG=True`/`CORS_ALLOW_ALL_ORIGINS=True` افتراضياً، وASGI يفتقر لـ `AllowedHostsOriginValidator` (CSWSH)، والخدمات الداخلية/Redis بلا مصادقة/mTLS، و`.env.example:5` يتضمن سراً فعلياً من 64 محرفاً سداسياً لـ `LIVEKIT_API_SECRET`. |
| **`SEC-NPC-04`** | **عالٍ (HIGH)** | `LLM/views.py:295-408`، `LLM/rag_system.py:210,234,314-412`، `LLM/templates/rag_chat.html:959` | ثغرة SSRF غير مقيدة عبر `feedparser`/`trafilatura`، وحقن غير مباشر للموجهات وتسميم الذاكرة عبر مقاطع RSS الخام داخل `PromptTemplate`، وثغرة XSS مخزنة/DOM (OWASP LLM05) عبر إسناد `marked.parse()` غير المعقّم إلى `.innerHTML`. |
| **`SEC-NPC-05`** | **عالٍ (HIGH)** | `LLM/models.py:13`، `STT/views.py:168-178,427-530`، `VC/utils.py:241` | رفع ملفات بامتدادات غير مقيدة تحت `/media/`، حالة سباق في `temp_optimized.wav`، حقن ترويسة `Content-Disposition`، اجتياز مسار ZIP وحجب خدمة عبر `num_samples`، استدعاء `subprocess.getoutput` (`VC/utils.py:241`)، ونقص استيراد `traceback` (`LLM/views.py:454,480`). |
| **`SEC-NPC-06`** | **عالٍ (HIGH)** | `.github/workflows/metarang-core.yml:16-20,37`، `.github/add-to-project.yml:15-17`، شجرة Git | إغفال `security-gate` من `needs` في `ai-spec-gate`؛ ملف `.github/add-to-project.yml` مهجور يستخدم `@v1.0.2` غير المثبت لمشروع `iranpsc` القديم؛ التزام `16` ملف `.pyc` و`celerybeat-schedule` و`TTS/tts_serverlog` و`127` ملف `staticfiles/`؛ غياب `metarang.dna.json` و`AGENTS.md`. |
| **`PERF-NPC-01`** | **عالٍ (HIGH)** | `TTS/tts_server.py:63,170`، `VC/vc_server.py:103,267`، `STT/consumers.py:32,53-77` | خيوط `ThreadingHTTPServer` غير محدودة ومتسلسلة خلف `SYNTH_LOCK`/`INFER_LOCK` (دون رفض `429`)؛ يقوم `AudioTranscriptionConsumer` بتحميل نموذج Whisper كامل لكل اتصال WebSocket (نفاد ذاكرة GPU عند 5-10 عملاء). |
| **`PERF-NPC-02`** | **عالٍ (HIGH)** | `MetaRangNPC/settings.py:88`، `LLM/rag_system.py:82-103,353`، `services/llm_server.py:106` | يمنع SQLite أحادي المضيف وملفات FAISS/الوسائط المحلية التوسع الأفقي؛ يعيد `RAGSession` تحميل FAISS في كل جولة؛ ينفذ `llm_server.py:106` عملية `rglob('index.faiss')` لكل طلب؛ يفتقر `append_documents` إلى `FileLock`. |
| **`DEBT-NPC-01`** | **متوسط (MEDIUM)** | `realtime_agent/audio.py:26-113`، `worker.py:423-425`، `UnityWebSocketClient.cs`، `tests/` | كشف الصوت بالطاقة فقط يسقط المقاطعة الصوتية ويستخدم `np.interp` دون ترشيح؛ يستدعي `UnityWebSocketClient.cs` واجهة `WWW` المحذوفة خارج الخيط الرئيسي؛ تضخم `requirements.txt` بـ 202 حزمة وتباين إصدارات OTel؛ ملفا `LLM/tests.py` و`STT/tests.py` فارغان. |

---

## ٨. سير عمل القضايا أولاً في `task-hub` وسجل نقاط الخبرة XP والخزائن الخمس

تتطلب كل مساهمة معرف `Task-UID` معتمداً في **`WORLD-OF-METARANG/task-hub`** مرتبطاً بقضية فرعية **قبل** الدفع، وتوقيع DCO (`git commit -s`)، ومعرف `Citizen-ID` صالحاً للتسجيل في **سجل نقاط الخبرة XP والسيرة الدولية**، ووثيقة تسليم ثنائية اللغة في `docs/tasks/<TASK-UID>/README.md`، ومزامنة التطابق الكامل لملفات `README.md` باللغات السبع.

### خارطة الطريق ذات الأولوية (`WORLD-OF-METARANG/task-hub`)

| معرف المهمة | الأولوية | المبادرة والنطاق الرئيسي |
|:---|:---:|:---|
| **`MR-NPC-01`** | **P0** | تفكيك/تحصين ثغرات RCE و`rmtree` وSSRF وXSS في `LLM/` و`STT/` (حصر الجذر، عزل SHA-256، حظر عناوين IP الخاصة، التحقق من الملفات المرفوعة، DOMPurify). |
| **`MR-NPC-02`** | **P0** | فرض مصادقة JWT عبر بوابة الدخول الموحد نفق الزمن (`sso-core`)، والتحقق من الملكية، وتحديد المعدل DRF، و`DEBUG=False`، و`AllowedHostsOriginValidator`، وحماية Nginx، وقوائم تحكم Redis + mTLS وتنظيف `.env.example`. |
| **`MR-NPC-03`** | **P1** | ترقية PyTorch (`>=2.6.0`، CVE-2025-32434)، إيقاف `pytorch:1.13.1`، فرض `weights_only=True`، استبدال `eval()` (`WavLM.py:229`)، إزالة `subprocess.getoutput`، توحيد OTel وحذف `.pyc`/السجلات/`staticfiles/` عبر `git rm`. |
| **`MR-NPC-04`** | **P1** | ضوابط منع حقن الموجهات بفصل الأدوار عبر `ChatOllama`، وتنقية/تحديد مقاطع RSS، والتحقق من المخرجات وعزل الذاكرة بمدة انتهاء TTL. |
| **`MR-NPC-05`** | **P1** | إصلاح `metarang-core.yml:37` (`needs: [governance, security-gate]`)، تنظيف `.github/add-to-project.yml`، إضافة `metarang.dna.json`/`AGENTS.md`، تصدير OpenAPI/AsyncAPI إلى `shared-contracts`، ترحيل Unity إلى LiveKit SDK وبلوغ `>=80%` للاختبارات. |
| **`MR-NPC-06`** | **P2** | تخزين عديم الحالة فائق التوسع (PostgreSQL، S3/MinIO، Qdrant/pgvector)، نقل TTS/VC إلى FastAPI بصف محدود (`429`)، Whisper CUDA FP16، Silero VAD مع المقاطعة وإعادة أخذ العينات متعدد الأطوار. |

### الخزائن الحوكومية الخمس

| الخزينة | المستودع | الوثيقة المرجعية المعتمدة |
|:---:|:---|:---|
| **الخزينة ١** | [`WORLD-OF-METARANG/audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) | `catalog/ai-mcp-graph/ai-npc-engine/FORENSIC_DOSSIER.md` و`technical-analysis.json` |
| **الخزينة ٢** | [`WORLD-OF-METARANG/code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) | `snapshots/repos/ai-npc-engine.symbols.json` (كافة `163` رمزاً مفهرساً) |
| **الخزينة ٣** | [`WORLD-OF-METARANG/repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) | `topology/agents-guides/ai-npc-engine.GEMINI.md` |
| **الخزينة ٤** | [`WORLD-OF-METARANG/executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) | `architecture/dossiers/ai-mcp-graph/ai-npc-engine-charter.md` |
| **الخزينة ٥** | [`WORLD-OF-METARANG/metarang-media`](https://github.com/WORLD-OF-METARANG/metarang-media) | `geo-dossiers/ai-npc-engine.md` |

---

<!-- METARANG-GOV-GRAPH:START -->
## مخطط الحوكمة الحي وطوبولوجيا المستودعات وجدول البيانات المركزي

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **الدور المعماري والطبقة:** `ai-npc-engine` · `ai` / `ai-agents-mcp` (`ci_profile: python-ai`) — Python autonomous AI NPC dialogue, memory & spatial behavior engine | موتور هوش مصنوعی تعامل، حافظه و رفتار شهروندان هوشمند (NPC) متارنگ
- **مسار التسليم GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **مستودعات مستوى التحكم الحوكمي:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [الدستور الحي `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **المزودون الأعلى (Upstream):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **المستهلكون الأدنى (أقران `LOCKSTEP`):** لا يوجد (عقدة مستقلة أو مستوى تحكم)
- **الخوارزميات الأساسية المسجلة (`GOV-ALGO-10`):** [`ALG-AI-06`](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/LLM/rag_service.py#L124-L143) (get_answer_for_user) · [السجل المركزي](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **جدول Google المركزي ذو 10 علامات تبويب (روابط مباشرة للتعليق):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
