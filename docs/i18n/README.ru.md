<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 27fff4d22f8f -->
<div dir="ltr" lang="ru-RU" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ai-npc-engine" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ai-npc-engine" />
  <meta itemprop="programmingLanguage" content="Python, C#, YAML, Shell" />
  <meta itemprop="license" content="https://spdx.org/licenses/AGPL-3.0-only.html" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ru-RU" />

[![Версия аудита](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)
[![Стабильность экосистемы](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)
[![Операционные потоки](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)

**Языки:** [English](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/README.md) | [فارسی](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.fa.md) | [العربية](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ar.md) | [Русский](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ru.md) | [中文](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.zh.md) | [Türkçe](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.tr.md) | [日本語](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ja.md)
<!-- METARANG-7LANG-HEADER-END -->

# Метавселенная Метаранг / `ai-npc-engine` (`REPO-039`)

`WORLD-OF-METARANG/ai-npc-engine` — это двухконтурный бэкенд голосовых ИИ-аватаров (AI NPC) реального времени для 3D-граждан экосистемы **Метавселенная Метаранг** (целевой масштаб — более `100M+` одновременных пользователей). Движок оркестрирует полный голосовой конвейер (**Whisper STT -> Ollama/FAISS RAG LLM -> Coqui VITS TTS -> опциональное преобразование голоса FreeVC/WavLM**) поверх собственного **LiveKit WebRTC**, объединяя плоскость управления на Django 5.2, внутренние FastAPI-адаптеры инференса, телеметрию OpenTelemetry/Prometheus/Grafana и унаследованные приложения Django HTTP/WebSocket (`LLM/`, `STT/`, `TTS/`, `VC/`, `UnityWebSocketClient.cs`). Все факты, символы, ссылки на строки, уязвимости и задачи ниже верифицированы по коммиту `origin/main` (`d65cf3925e49a8708623a0b87eb704a528ff9e1d`, базовый срез **`AUDIT-v2026.12.19-R3`**).

---

## 1. Архитектурная роль и 4D-таксономия управления

`ai-npc-engine` разделяет управление сессиями и передачу медиапотоков. Django (`MetaRangNPC` + `AgentAPI`) работает исключительно как HTTP-плоскость управления: валидирует запросы создания сессий, выделяет изолированные комнаты LiveKit на двух участников, выпускает краткоживущие JWT-токены уровня комнаты (только публикация микрофона и подписка) и явно назначает воркер `metarang-agent` (`realtime_agent/worker.py`). Аудиопоток реального времени никогда не проходит через Django REST. Внутри закрытой сети Docker Compose воркер `realtime_agent/worker.py` соединяет WebRTC-фреймы с `stt:5001`, `llm:5004`, `tts:5002` и CUDA-сервисом `vc:5003`, публикуя события диалога в топик `metarang.events.v1`.

| Измерение управления | Верифицированное значение | Источник данных |
|:---|:---|:---|
| **ID и слаг репозитория** | `REPO-039` · `WORLD-OF-METARANG/ai-npc-engine` | `audit-engine/catalog/index-40-repos.json` |
| **Научная ветка и этап** | `ai-mcp-graph` (`stage3-ai-mcp`) | Контур управления Этапа 3 |
| **Плоскость выполнения и деплоя** | `Backend-Go-Laravel` · `docker-compose-gpu-microservices` | Аудит кода и `docker-compose.yml` |
| **Уровень критичности и готовность** | `Tier-2-Core-Domain` · **`77%`** | `AUDIT-v2026.12.19-R3` |
| **Базовый SHA коммита (`main`)** | `d65cf3925e49a8708623a0b87eb704a528ff9e1d` | `git rev-parse origin/main` |
| **Лицензия и владение кодом** | `AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`, `.github/CODEOWNERS` |
| **Основной стек** | Python 3.11/3.12 (`.py:91`), JS (`.js:20`), YAML (`.yaml:9`, `.yml:4`), MD (`.md:8`), Shell (`.sh:4`), JSON (`.json:3`), C# | Детерминированный скан Git-дерева |
| **Масштаб кодовой базы** | `298` отслеживаемых файлов (`16` закоммиченных бинарников `.pyc`), `10,777` строк кода/воркфлоу (`11,402` строк всего) | Скан Git-дерева + AST-анализ |
| **Символы и тесты** | `163` индексированных символа первой стороны · `18` автотестов в `5` активных файлах (`13` тестовых файлов, `625` строк тестов) | `code-graph/snapshots/repos/ai-npc-engine.symbols.json` |
| **Атомарно связанные репозитории** | `world-3d-client`, `world-3d-server`, `sso-core`, `shared-contracts`, `ai-mcp-server` | Межрепозиторный аудит RPC и конфигов |
| **Потребляемые домены** | `accounts.irpsc.com`, `api.metarang.com` | Конфигурация Единого входа «Туннель времени» (SSO) и API |

---

## 2. Межрепозиторная архитектура и потоки реального времени

Движок связывает **3D-клиенты Unity** (`world-3d-client`, `world-3d-server`) с **Единым входом «Туннель времени» (SSO)** (`sso-core`, задача `MR-NPC-02`), **`shared-contracts`** (`MR-NPC-05`) и **`ai-mcp-server`**.

### Схема компонентов и сетевой топологии

```mermaid
flowchart LR
    Unity["Unity-клиент (world-3d-client)\nLiveKit SDK: микрофон + события"]
    AgentAPI["Django AgentAPI\n/api/v1/agent/sessions/"]
    DB[("БД SQLite")]
    LiveKit["LiveKit v1.13.5\nWS :7880 и WebRTC"]
    Redis[("Redis 7.4")]
    Worker["realtime_agent/worker.py\nVAD + SentenceBuffer"]
    STT["stt:5001\nWhisper"]
    LLM["llm:5004\nOllama/FAISS"]
    TTS["tts:5002\nCoqui VITS"]
    VC["vc:5003 (GPU)\nFreeVC/WavLM"]
    OTel["OTel :4317\nLoki/Tempo/Prom/Grafana"]

    Unity -->|"1. HTTPS-управление"| AgentAPI
    AgentAPI --> DB
    AgentAPI -->|"2. Комната + диспетчеризация"| LiveKit
    LiveKit <--> Redis
    Unity <-->|"3. WebRTC + metarang.events.v1"| LiveKit
    LiveKit <-->|"4. 16кГц/48кГц PCM"| Worker
    Worker -->|"POST /v1/transcriptions"| STT
    Worker -->|"POST /v1/chat/stream"| LLM
    Worker -->|"POST /synthesize"| TTS
    TTS -->|"Опц. WAV"| VC
    VC -->|"WAV"| Worker
    AgentAPI -.->|"OTLP + /metrics"| OTel
    Worker -.->|"OTLP + :9090"| OTel
```

### Пошаговая диаграмма голосового хода (`metarang.events.v1`)

Unity вызывает `POST /api/v1/agent/sessions/`, подключается к LiveKit по 10-минутному JWT и публикует одну дорожку `Microphone`. `realtime_agent/worker.py` буферизует моно-фреймы PCM16 16 кГц (20 мс, кольцевой буфер 500 фреймов), определяет границы фразы в памяти через `EnergyEndpointDetector` (в v1 перебивание barge-in намеренно отключено), распознаёт речь в Whisper, передаёт поток токенов FAISS/Ollama через двухпредложенный `SentenceBuffer` в Coqui VITS и опциональный FreeVC/WavLM, передискретизирует WAV в моно 48 кГц и публикует `agent-audio`.

```mermaid
sequenceDiagram
    autonumber
    participant U as Unity-клиент
    participant D as AgentAPI
    participant LK as LiveKit WebRTC
    participant W as realtime_agent/worker.py
    participant STT as Whisper STT
    participant LLM as Ollama/FAISS RAG
    participant TTS as Coqui VITS TTS
    participant VC as FreeVC/WavLM VC

    U->>D: POST /api/v1/agent/sessions/
    D->>LK: Создание комнаты (max=2) + запуск metarang-agent
    D-->>U: 201 Created (session_id, room_name, livekit_url, access_token)
    U->>LK: Подключение WebRTC + публикация микрофона
    LK->>W: JobRequest -> accept_request
    W-->>U: metarang.events.v1: pipeline_state ("listening")
    U->>LK: Речь пользователя (Opus -> 16kHz PCM16)
    LK->>W: EnergyEndpointDetector -> буфер фразы
    W-->>U: metarang.events.v1: pipeline_state ("transcribing")
    W->>STT: POST stt:5001/v1/transcriptions
    STT-->>W: Финальный транскрипт
    W-->>U: metarang.events.v1: transcription (user, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("thinking")
    W->>LLM: POST llm:5004/v1/chat/stream
    loop Поток токенов -> SentenceBuffer (queue=2)
        LLM-->>W: Токены
        W-->>U: metarang.events.v1: transcription (agent, final=false)
        W->>TTS: POST tts:5002/synthesize
        TTS-->>W: WAV предложения
        opt enable_voice_conversion == true
            W->>VC: POST vc:5003/convert
            VC-->>W: Преобразованный WAV
        end
        W-->>U: metarang.events.v1: pipeline_state ("speaking")
        W->>LK: Публикация agent-audio (48kHz PCM16)
        LK->>U: Воспроизведение WebRTC
    end
    W-->>U: metarang.events.v1: transcription (agent, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("listening")
```

---

## 3. Анатомия кодовой базы и ключевые символы первой стороны

`ai-npc-engine` содержит `298` отслеживаемых файлов (`16` закоммиченных `.pyc`), `10,777` строк кода/воркфлоу (`11,402` строк всего) и **`163` индексированных символа первой стороны** (полная карта AST: [`code-graph/snapshots/repos/ai-npc-engine.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/ai-npc-engine.symbols.json)).

| Модуль / Файл | Роль и архитектурный слой | LOC | Ключевые символы первой стороны |
|:---|:---|:---:|:---|
| **`MetaRangNPC/`** | Конфигурация Django 5.2, ASGI Channels, Celery | `262` | `env_bool`, `env_list`, `debug_task` |
| **`AgentAPI/`** | API сессий LiveKit, выпуск JWT, OpenAPI, Prometheus | `439` | `AgentSession`, `AgentSessionAdmin`, `AgentApiConfig`, `create_participant_token`, `provision_room_and_agent`, `delete_room`, `AgentSessionCreateSerializer`, `AgentSessionResponseSerializer`, `ErrorSerializer`, `HealthSerializer`, `AgentSessionCreateView`, `AgentSessionDeleteView`, `LiveHealthView`, `ReadyHealthView`, `MetricsView` |
| **`pipeline_core/`** | Типизированный конфиг среды, контракты `metarang.events.v1`, OTel-логи | `390` | `ConfigurationError`, `env_bool`, `env_int`, `env_float`, `require_env`, `validate_url`, `safe_identifier`, `AgentSettings`, `data_root`, `TranscriptionEvent`, `PipelineStateEvent`, `PipelineErrorEvent`, `JsonFormatter`, `configure_observability`, `get_tracer`, `inject_trace_headers`, `extract_trace_context` |
| **`realtime_agent/`** | Воркер LiveKit, энергетический VAD, ресемплинг, HTTP-клиент | `760` | `SentenceBuffer`, `accept_request`, `send_event`, `play_wav`, `handle_turn`, `realtime_session`, `EndpointConfig`, `EnergyEndpointDetector`, `wav_to_pcm16_mono`, `pcm_frames`, `PipelineServiceError`, `PipelineClient` |
| **`services/`** | FastAPI-адаптеры Whisper STT и потокового FAISS/Ollama | `418` | `ChatRequest`, `Runtime`, `lifespan`, `live`, `ready`, `metrics`, `_resolve_store`, `_user_memory_path`, `chat_stream`, `TranscriptionJob`, `WhisperRuntime`, `transcribe` |
| **`LLM/`** | Унаследованный RAG, менеджер FAISS, RSS-загрузчик, представления | `1,978` | `RAGService`, `VectorStoreManager`, `MemoryManager`, `RSSUpdater`, `RAGSession`, `RSSIngestor`, `RSSIngestResult`, `VoiceSample`, `RAGChatConsumer`, `extract_text_from_file`, `schedule_rag_warmup`, `rag_chat_api`, `tts_api`, `upload_rss_feed`, `vector_store_rebuild_api`, `vc_convert_api` |
| **`STT/`** | Унаследованные HTTP/WS-представления Whisper, записи, дообучение | `1,397` | `AudioTranscriptionConsumer`, `AudioRecording`, `FineTuningJob`, `WhisperTrainingForm`, `WhisperTrainingView`, `run_training_sequence`, `training_sequence`, `get_whisper_model`, `record_audio`, `create_sample_dataset` |
| **`TTS/`** | Синтезатор Coqui VITS (`:5002`) | `201` | `clean_text`, `synthesize_wav_bytes`, `Handler` |
| **`VC/`** | CUDA-сервер FreeVC + WavLM-Large + SpeakerEncoder (`:5003`) | `3,463` | `SynthesizerTrn`, `Generator`, `Encoder`, `SpeakerEncoder`, `ResidualCouplingBlock`, `MultiPeriodDiscriminator`, `WavLM`, `WavLMConfig`, `HParams`, `load_checkpoint`, `convert`, `Handler` |
| **`UnityWebSocketClient.cs`** | Устаревший raw-PCM WebSocket-клиент для Unity | `368` | `UnityWebSocketClient` |
| **`scripts/` и `.github/`** | Проверки здоровья, smoke-тест LiveKit WAV, CI-воркфлоу | `283` | `http_check`, `tcp_check`, `run`, `main`, `MetaRang Unified Governance & CI` |

---

## 4. Контракты, Session API, матрица верификации `metarang.events.v1` и микросервисов

| Плоскость | Эндпоинт / Топик | Схема и транспорт | Статус и расхождения |
|:---|:---|:---|:---|
| **Session API** | `POST /api/v1/agent/sessions/` | `AgentSessionCreateSerializer` -> `201 AgentSessionResponseSerializer` | Активен (`AllowAny`; внедрить JWT `sso-core` — `MR-NPC-02`) |
| **Завершение сессии** | `DELETE /api/v1/agent/sessions/<uuid>/` | HTTP `204` / `404` / `503` | Активен (`AllowAny`; риск IDOR — `SEC-NPC-03`) |
| **Здоровье и доки** | `GET /api/v1/health/live/`, `/ready/`, `/metrics/`, `/api/schema/`, `/api/docs/` | DRF + `drf-spectacular` + Prometheus | Активны (закрыть `/metrics/` и `/docs/` в Nginx — `MR-NPC-02`) |
| **События LiveKit** | `metarang.events.v1` (`EVENT_VERSION=1`) | JSON (`TranscriptionEvent`, `PipelineStateEvent`, `PipelineErrorEvent`) | `docs/UNITY_LIVEKIT_CONTRACT.md`; экспорт в `shared-contracts` (`MR-NPC-05`) |
| **Внутренний STT** | `POST http://stt:5001/v1/transcriptions` | 16 кГц моно PCM16 -> JSON | Закрытая сеть; ограниченная `asyncio.Queue` |
| **Внутренний LLM** | `POST http://llm:5004/v1/chat/stream` | `ChatRequest` JSON -> поток токенов | Закрытая сеть; ограниченный `asyncio.Semaphore` |
| **Внутренние TTS/VC** | `POST http://tts:5002/synthesize` · `POST http://vc:5003/convert` | JSON/WAV -> байты PCM16 WAV | Закрытая сеть (блокировки `ThreadingHTTPServer` — `PERF-NPC-01`) |
| **Унаследованный слой** | 10 `@csrf_exempt` маршрутов `LLM`, 6 представлений `STT`, `ws/audio-transcription/`, `ws/rag-chat/` | Django HTTP и Channels WS | Устарел; вывод из эксплуатации/усиление в `MR-NPC-01` |

> **Расхождение контрактов:** В `WORLD-OF-METARANG/shared-contracts` пока не зарегистрировано ни одной спецификации OpenAPI/AsyncAPI/Protobuf, а `UnityWebSocketClient.cs` использует устаревшие raw-PCM WebSocket (`MR-NPC-05`).

### Пример вызова `POST /api/v1/agent/sessions/` и событий `metarang.events.v1`

```bash
curl -X POST http://localhost:8000/api/v1/agent/sessions/ \
  -H "Content-Type: application/json" \
  -d '{"user_id":"citizen-hm-2000001","vector_store":"main_store","enable_voice_conversion":false}'
```

Ответ (`201 Created`):

```json
{
  "session_id": "2e24ec36-1000-4bd1-88e7-5ab66a216cc0",
  "room_name": "agent-session-2e24ec3610004bd188e7",
  "livekit_url": "ws://localhost:7880",
  "access_token": "<short-lived-room-scoped-jwt>",
  "expires_at": "2026-12-19T20:40:00Z"
}
```

События текстового потока LiveKit в топике **`metarang.events.v1`** (`version: 1`; состояния: `listening`, `transcribing`, `thinking`, `speaking`, `ready`):

```json
{"type":"transcription","version":1,"session_id":"...","turn_id":"t-1","speaker":"user","text":"سلام متارنگ","final":true,"timestamp":1788264000.123}
{"type":"pipeline_state","version":1,"session_id":"...","turn_id":"t-1","state":"thinking","timestamp":1788264000.200}
{"type":"pipeline_error","version":1,"session_id":"...","turn_id":"t-1","stage":"tts","code":"tts_failed","message":"The AI pipeline could not complete this turn.","recoverable":true,"timestamp":1788264000.350}
```

---

## 5. Точные команды установки, Docker Compose, сборки и тестирования

Требуются Docker Engine (**Compose v2**), чекпоинты моделей в режиме чтения (`EMBEDDING_MODEL_PATH_HOST`, `TTS_MODEL_PATH_HOST`, модель Ollama `dorna2`) и **NVIDIA Container Toolkit** для `--profile voice-conversion`.

```bash
# Инициализация .env и генерация случайного секрета LiveKit >=32 символов (не коммитьте .env)
cp .env.example .env && openssl rand -hex 32

# Сборка и запуск стека (Redis, LiveKit, Django, STT, Ollama, LLM, TTS, agent-worker, OTel/Grafana)
docker compose up --build
# В фоне: make up | С CUDA FreeVC: make up-with-vc | Прод TLS: make production-up

# Валидация конфигурации Compose, миграции и проверка эндпоинтов здоровья
make config && make migrate && make health
```

### Автоматические тесты (`18` тестов в `5` активных файлах)

Активные файлы: `tests/test_config.py`, `tests/test_contracts.py`, `tests/test_audio.py`, `tests/test_service_health.py`, `AgentAPI/tests/test_sessions.py` (`LLM/tests.py` и `STT/tests.py` — пустые заглушки, `DEBT-NPC-01`). Всегда задавайте `PYTHONDONTWRITEBYTECODE=1`.

```bash
# Локальная проверка на стандартной библиотеке (без внешних зависимостей)
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest tests/test_config.py tests/test_contracts.py -v

# Полный запуск unittest (требует numpy, prometheus_client, fastapi, django в venv/Docker)
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests

# Набор тестов Django AgentAPI
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test AgentAPI --settings=tests.django_settings

# Тесты внутри контейнера и сквозной голосовой smoke-тест LiveKit WAV
make test && make smoke WAV=path/to/spoken-test.wav
```

---

## 6. Матрица переменных среды и конфигурации выполнения

| Группа | Переменные | Значения по умолчанию | Назначение и усиление безопасности |
|:---|:---|:---|:---|
| **LiveKit (`LIVEKIT_*`)** | `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, `LIVEKIT_AGENT_NAME`, `LIVEKIT_PUBLIC_URL`, `LIVEKIT_TOKEN_TTL_SECONDS`, `LIVEKIT_EVENT_TOPIC` | `devkey`, *ротировать `>=32` симв.*, `metarang-agent`, `ws://localhost:7880`, `600`, `metarang.events.v1` | Подпись JWT, диспетчеризация, WS-URL для Unity, TTL, топик; очистить `.env.example:5` (`SEC-NPC-03`). |
| **Django (`DJANGO_*`, `CORS_*`)** | `DJANGO_DEBUG`, `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, `DJANGO_CSRF_TRUSTED_ORIGINS`, `DJANGO_PORT`, `CORS_ALLOW_ALL_ORIGINS` | `true`, `development-only-change-me`, `localhost,127.0.0.1,npc.metarang.com`, `8000`, `true` | В продакшене задать `DJANGO_DEBUG=false`, `CORS_ALLOW_ALL_ORIGINS=false` и стойкий ключ (`MR-NPC-02`). |
| **Whisper (`WHISPER_*`, `STT_*`)** | `WHISPER_MODEL`, `WHISPER_DEVICE`, `STT_QUEUE_SIZE`, `STT_INFERENCE_WORKERS` | `turbo`, `auto`, `8`, `1` | Чекпоинт, выбор CUDA/CPU, ограниченная `asyncio.Queue`, число воркеров. |
| **LLM/RAG (`LLM_*`, `OLLAMA_*`)** | `LLM_MODEL`, `LLM_USE_GPU`, `EMBEDDING_MODEL_PATH_HOST`, `LLM_MAX_CONCURRENT_REQUESTS`, `LLM_STREAM_QUEUE_SIZE`, `OLLAMA_REQUEST_TIMEOUT_SECONDS` | `dorna2`, `true`, путь хоста, `2`, `32`, `180` | Модель Ollama, флаг GPU, путь эмбеддингов, семафор параллелизма, таймаут. |
| **TTS и VC (`TTS_*`, `VC_*`)** | `TTS_MODEL_PATH_HOST`, `VC_MODEL_PATH_HOST`, `VC_WAVLM_PATH_HOST`, `VC_SPEAKER_ENCODER_PATH_HOST`, `VC_FAILURE_FALLBACK` | `./TTS/best_model_91323.pth`, `./VC/freevc.pth`, веса WavLM/спикера, `true` | Неизменяемые нейросетевые веса; откат к базовому Coqui TTS при сбое VC. |
| **VAD и эксплуатация** | `SPEECH_THRESHOLD_DBFS`, `SPEECH_END_SILENCE_MS`, `SENTENCE_QUEUE_SIZE`, `PARTICIPANT_WAIT_TIMEOUT_SECONDS`, `LOG_LEVEL`, `GRAFANA_PORT`, `PROMETHEUS_PORT` | `38` (`-38 dBFS`), `900`, `2`, `45`, `INFO`, `3000`, `9091` | Энергетический VAD, очередь предложений, таймаут входа, логирование OTLP, порты метрик. |

---

## 7. Четыре обязательных шлюза `ci-actions@v2` и активные находки аудита

`.github/workflows/metarang-core.yml` применяет **Четыре обязательных шлюза `ci-actions@v2`**:
1. **`governance`:** Conventional Commits, подпись DCO (`git commit -s`), `Citizen-ID`, привязка к `task-hub`.
2. **`auto-ci` и `domain-pr-gates`:** Синтаксис, окончания строк LF, схемы и юнит-тесты.
3. **`security-gate`:** Gitleaks, Semgrep SAST, Trivy, фиксация 40-символьных SHA для Actions, запрет любых строчных обходов сканеров.
4. **`ai-spec-gate`:** Проверка соответствия спецификации задачи (должен идти после `needs: [governance, security-gate]` — `SEC-NPC-06`).

### Активные находки криминалистического аудита (`AUDIT-v2026.12.19-R3` · `d65cf3925e49`)

| ID | Критичность | Точное расположение | Верифицированные доказательства |
|:---|:---:|:---|:---|
| **`SEC-NPC-01`** | **CRITICAL** | `LLM/views.py:134-168`, `LLM/rag_system.py:77`, `STT/views.py:105-119`, `VC/utils.py:23,57`, `VC/wavlm/WavLM.py:229` | Неаутентифицированное RCE через небезопасную десериализацию: `@csrf_exempt` `rag_chat_api` передаёт недоверенный `vector_store_path` в `FAISS.load_local(..., allow_dangerous_deserialization=True)`; `STT/views.py` загружает произвольный путь `model` через `whisper.load_model()`; `VC/` вызывает `torch.load` без `weights_only=True` и `eval(cfg.conv_feature_layers)` на устаревшем `pytorch:1.13.1`, а `requirements.txt:172` фиксирует `torch==2.4.0` (CVE-2025-32434). |
| **`SEC-NPC-02`** | **CRITICAL** | `LLM/views.py:56,62,488-538`, `LLM/rag_system.py:53-54`, `STT/views.py:356-393` | Неаутентифицированное удаление произвольных каталогов (`shutil.rmtree(vs_path)`) через `POST /api/vector-store/rebuild/` и обход пути через `user_id` в `LLM/views.py`, `LLM/rss_ingestor.py:65` и `WhisperTrainingView`. |
| **`SEC-NPC-03`** | **CRITICAL** | `MetaRangNPC/settings.py:23-26,64,152-155`, `AgentAPI/views.py:42-43,150-151`, `MetaRangNPC/asgi.py:21` | Полное отсутствие аутентификации/CSRF/лимитов: `AgentAPI` жестко задаёт `AllowAny` (неконтролируемое создание комнат LiveKit/GPU + IDOR-удаление), 10 маршрутов `LLM` помечены `@csrf_exempt`, по умолчанию `DEBUG=True`/`CORS_ALLOW_ALL_ORIGINS=True`, ASGI без `AllowedHostsOriginValidator` (CSWSH), Redis и сервисы без аутентификации/mTLS, в `.env.example:5` зашит реальный 64-hex `LIVEKIT_API_SECRET`. |
| **`SEC-NPC-04`** | **HIGH** | `LLM/views.py:295-408`, `LLM/rag_system.py:210,234,314-412`, `LLM/templates/rag_chat.html:959` | Неограниченный SSRF через `feedparser`/`trafilatura`, косвенная инъекция промптов и отравление памяти сырыми RSS-фрагментами в `PromptTemplate`, а также OWASP LLM05 Stored/DOM XSS через неочищенный `marked.parse()` -> `.innerHTML`. |
| **`SEC-NPC-05`** | **HIGH** | `LLM/models.py:13`, `STT/views.py:168-178,427-530`, `VC/utils.py:241` | Загрузка произвольных расширений в `/media/`, состояние гонки `temp_optimized.wav`, инъекция заголовка `Content-Disposition`, ZIP path traversal и DoS по `num_samples`, вызов `subprocess.getoutput` (`VC/utils.py:241`), пропущенный импорт `traceback` (`LLM/views.py:454,480`). |
| **`SEC-NPC-06`** | **HIGH** | `.github/workflows/metarang-core.yml:16-20,37`, `.github/add-to-project.yml:15-17`, дерево Git | В `ai-spec-gate` пропущен `security-gate` в `needs`; заброшенный `.github/add-to-project.yml` ссылается на незафиксированный `@v1.0.2` и старый проект `iranpsc`; закоммичены `16` файлов `.pyc`, `celerybeat-schedule`, `TTS/tts_serverlog` и `127` файлов `staticfiles/`; отсутствуют `metarang.dna.json` и `AGENTS.md`. |
| **`PERF-NPC-01`** | **HIGH** | `TTS/tts_server.py:63,170`, `VC/vc_server.py:103,267`, `STT/consumers.py:32,53-77` | Неограниченные потоки `ThreadingHTTPServer` за глобальными блокировками `SYNTH_LOCK`/`INFER_LOCK` (без сброса `429`); `AudioTranscriptionConsumer` загружает полную модель Whisper в VRAM на каждое WS-подключение (GPU OOM при ~5–10 клиентах). |
| **`PERF-NPC-02`** | **HIGH** | `MetaRangNPC/settings.py:88`, `LLM/rag_system.py:82-103,353`, `services/llm_server.py:106` | Локальный SQLite и дисковые FAISS/медиа блокируют горизонтальное масштабирование; `RAGSession` десериализует FAISS на каждом ходе; `llm_server.py:106` вызывает `rglob('index.faiss')` на каждый запрос; `append_documents` без `FileLock`. |
| **`DEBT-NPC-01`** | **MEDIUM** | `realtime_agent/audio.py:26-113`, `worker.py:423-425`, `UnityWebSocketClient.cs`, `tests/` | Энергетический VAD теряет barge-in и использует нефильтрованную `np.interp`; `UnityWebSocketClient.cs` вызывает удалённый `WWW` вне главного потока; раздутый `requirements.txt` на 202 пакета + расхождение версий OTel; пустые `LLM/tests.py` и `STT/tests.py`. |

---

## 8. Процесс Issue-First в `task-hub`, Реестр опыта XP и 5 хранилищ управления

Каждый вклад требует утверждённого `Task-UID` в **`WORLD-OF-METARANG/task-hub`** со связанной подзадачей репозитория **до** отправки ветки, подписи DCO (`git commit -s`), валидного `Citizen-ID` для учёта в **Реестре опыта XP и международного резюме**, двуязычного отчёта `docs/tasks/<TASK-UID>/README.md` и синхронного 7-язычного `README.md`.

### Приоритетная дорожная карта (`WORLD-OF-METARANG/task-hub`)

| Task UID | Приоритет | Инициатива и ключевой объём |
|:---|:---:|:---|
| **`MR-NPC-01`** | **P0** | Вывод из эксплуатации/усиление унаследованных `LLM/` и `STT/` против RCE, `rmtree`, SSRF и XSS (ограничение корня, изоляция SHA-256, блокировка частных IP, валидация загрузок, DOMPurify). |
| **`MR-NPC-02`** | **P0** | Внедрение JWT Единого входа «Туннель времени» (`sso-core`), проверок владения, лимитов DRF, `DEBUG=False`, `AllowedHostsOriginValidator`, защиты Nginx, Redis ACL + mTLS, очистка `.env.example`. |
| **`MR-NPC-03`** | **P1** | Обновление PyTorch (`>=2.6.0`, CVE-2025-32434), отказ от `pytorch:1.13.1`, `weights_only=True`, замена `eval()` (`WavLM.py:229`), удаление `subprocess.getoutput`, выравнивание OTel, `git rm` артефактов `.pyc`/логов/`staticfiles/`. |
| **`MR-NPC-04`** | **P1** | Защита от инъекций промптов через разделение ролей `ChatOllama`, очистка/ограничение RSS-фрагментов, валидация вывода, изоляция памяти с TTL. |
| **`MR-NPC-05`** | **P1** | Исправление `metarang-core.yml:37` (`needs: [governance, security-gate]`), очистка `.github/add-to-project.yml`, добавление `metarang.dna.json`/`AGENTS.md`, экспорт OpenAPI/AsyncAPI в `shared-contracts`, миграция Unity на LiveKit SDK, покрытие тестами `>=80%`. |
| **`MR-NPC-06`** | **P2** | Горизонтальное хранилище без состояния (PostgreSQL, S3/MinIO, Qdrant/pgvector), перевод TTS/VC на FastAPI с очередями и `429`, Whisper CUDA FP16, Silero VAD + barge-in, полифазный ресемплинг. |

### 5 хранилищ управления (Governance Vaults)

| Хранилище | Репозиторий | Авторитетный артефакт |
|:---:|:---|:---|
| **Хранилище 1** | [`WORLD-OF-METARANG/audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) | `catalog/ai-mcp-graph/ai-npc-engine/FORENSIC_DOSSIER.md` и `technical-analysis.json` |
| **Хранилище 2** | [`WORLD-OF-METARANG/code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) | `snapshots/repos/ai-npc-engine.symbols.json` (все `163` индексированных символа) |
| **Хранилище 3** | [`WORLD-OF-METARANG/repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) | `topology/agents-guides/ai-npc-engine.GEMINI.md` |
| **Хранилище 4** | [`WORLD-OF-METARANG/executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) | `architecture/dossiers/ai-mcp-graph/ai-npc-engine-charter.md` |
| **Хранилище 5** | [`WORLD-OF-METARANG/metarang-media`](https://github.com/WORLD-OF-METARANG/metarang-media) | `geo-dossiers/ai-npc-engine.md` |

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## Живой граф управления, межрепозиторной топологии и Master Sheet

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **Каноническая роль и слой:** `ai-npc-engine` · `ai` / `ai-agents-mcp` (`ci_profile: python-ai`) — Python autonomous AI NPC dialogue, memory & spatial behavior engine | موتور هوش مصنوعی تعامل، حافظه و رفتار شهروندان هوشمند (NPC) متارنگ
- **Маршрут доставки GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **Репозитории плоскости управления:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Живая Конституция `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Поставщики вверх по потоку (Upstream):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Потребители вниз по потоку (`LOCKSTEP`):** Нет (независимый узел)
- **Каталогизированные алгоритмы ядра (`GOV-ALGO-10`):** [`ALG-AI-06`](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/LLM/rag_service.py#L124-L143) (get_answer_for_user) · [Центральный реестр](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Единая таблица Master Google Sheet (10 вкладок, публичные ссылки):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
