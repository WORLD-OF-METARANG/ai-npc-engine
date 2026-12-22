<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 27fff4d22f8f -->
<div dir="ltr" lang="tr-TR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ai-npc-engine" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ai-npc-engine" />
  <meta itemprop="programmingLanguage" content="Python, C#, YAML, Shell" />
  <meta itemprop="license" content="https://spdx.org/licenses/AGPL-3.0-only.html" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="tr-TR" />

[![Denetim Sürümü](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)
[![Ekosistem Kararlılığı](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)
[![Operasyonel Akışlar](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)

**Diller:** [English](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/README.md) | [فارسی](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.fa.md) | [العربية](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ar.md) | [Русский](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ru.md) | [中文](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.zh.md) | [Türkçe](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.tr.md) | [日本語](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ja.md)
<!-- METARANG-7LANG-HEADER-END -->

# Metarang Açık Kaynak Metaverse / `ai-npc-engine` (`REPO-039`)

`WORLD-OF-METARANG/ai-npc-engine`, **Metarang Açık Kaynak Metaverse** 3B vatandaşlarına hizmet veren (`100M+` eşzamanlı kullanıcı ekosistem hedefi) çift mimarili gerçek zamanlı konuşmalı yapay zekâ NPC sesli avatar arka ucudur. Kendi kendine barındırılan **LiveKit WebRTC** üzerinde uçtan uca sesli diyalog hattını (**Whisper STT -> Ollama/FAISS RAG LLM -> Coqui VITS TTS -> isteğe bağlı FreeVC/WavLM Ses Dönüştürme**) orkestre eder; bunu Django 5.2 kontrol düzlemi, dahili FastAPI çıkarım adaptörleri, OpenTelemetry/Prometheus/Grafana gözlemlenebilirliği ve eski Django HTTP/WebSocket uygulamalarıyla (`LLM/`, `STT/`, `TTS/`, `VC/`, `UnityWebSocketClient.cs`) birleştirir. Aşağıdaki tüm metrikler, AST sembolleri, satır referansları, güvenlik bulguları ve yol haritası maddeleri `origin/main` (`d65cf3925e49a8708623a0b87eb704a528ff9e1d`, **`AUDIT-v2026.12.19-R3`** denetim tabanı) üzerinden doğrulanmıştır.

---

## 1. Mimari Rol ve 4B Yönetişim Taksonomisi (4D Taxonomy)

`ai-npc-engine`, oturum orkestrasyonunu gerçek zamanlı medya aktarımından ayırır. Django (`MetaRangNPC` + `AgentAPI`) yalnızca HTTP kontrol düzlemi olarak çalışır: oturum oluşturma isteklerini doğrular, iki katılımcılı yalıtılmış LiveKit odaları açar, kısa ömürlü oda kapsamlı JWT belirteçleri üretir (yalnızca mikrofon yayınlama ve abone olma yetkisi) ve `metarang-agent` işçisini (`realtime_agent/worker.py`) açıkça görevlendirir. Gerçek zamanlı ses asla Django REST üzerinden geçmez. Özel Docker Compose ağı içinde `realtime_agent/worker.py`, WebRTC karelerini `stt:5001`, `llm:5004`, `tts:5002` ve yalnızca CUDA destekli `vc:5003` servislerine köprüler ve yapılandırılmış diyalog olaylarını `metarang.events.v1` konusunda yayınlar.

| Yönetişim Boyutu | Doğrulanmış Temel Değer | Kanıt Kaynağı |
|:---|:---|:---|
| **Depo Kimliği ve Adı** | `REPO-039` · `WORLD-OF-METARANG/ai-npc-engine` | `audit-engine/catalog/index-40-repos.json` |
| **Bilim Dalı ve Aşama** | `ai-mcp-graph` (`stage3-ai-mcp`) | 3. Aşama Yönetişim Kapsamı |
| **Yürütme ve Dağıtım Düzlemi** | `Backend-Go-Laravel` · `docker-compose-gpu-microservices` | Kaynak ve `docker-compose.yml` denetimi |
| **Kritiklik Seviyesi ve Hazırlık** | `Tier-2-Core-Domain` · **`77%`** | `AUDIT-v2026.12.19-R3` |
| **Temel Commit SHA (`main`)** | `d65cf3925e49a8708623a0b87eb704a528ff9e1d` | `git rev-parse origin/main` |
| **Lisans ve Kod Sahipliği** | `AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`, `.github/CODEOWNERS` |
| **Birincil Dil Yığını** | Python 3.11/3.12 (`.py:91`), JS (`.js:20`), YAML (`.yaml:9`, `.yml:4`), MD (`.md:8`), Shell (`.sh:4`), JSON (`.json:3`), C# | Deterministik Git ağacı taraması |
| **Kod Tabanı Ölçeği** | `298` izlenen dosya (`16` commit edilmiş `.pyc` ikili dosyası), `10,777` kaynak/iş akışı LOC (`11,402` toplam LOC) | Git ağacı + AST taraması |
| **Dizinlenmiş Semboller ve Testler** | `163` birinci taraf AST/iş akışı sembolü · `5` aktif test dosyasında `18` otomatik test (`13` test dosyası, `625` test LOC) | `code-graph/snapshots/repos/ai-npc-engine.symbols.json` |
| **Atomik Kilit Eşleri** | `world-3d-client`, `world-3d-server`, `sso-core`, `shared-contracts`, `ai-mcp-server` | Depolar arası RPC ve yapılandırma incelemesi |
| **Tüketilen Alan Adları** | `accounts.irpsc.com`, `api.metarang.com` | Zaman Tüneli Tekli Oturum Açma (SSO) ve API yapılandırması |

---

## 2. Depolar Arası Mimari ve Gerçek Zamanlı İş Hattı Akışları

Motor, **Unity 3B istemcilerini** (`world-3d-client`, `world-3d-server`), **Zaman Tüneli Tekli Oturum Açma (SSO)** (`sso-core`, `MR-NPC-02`), **`shared-contracts`** (`MR-NPC-05`) ve **`ai-mcp-server`** ile bütünleştirir.

### Bileşen ve Ağ Topolojisi Akış Şeması

```mermaid
flowchart LR
    Unity["Unity İstemcisi (world-3d-client)\nLiveKit SDK: Mikrofon + Olaylar"]
    AgentAPI["Django AgentAPI\n/api/v1/agent/sessions/"]
    DB[("SQLite DB")]
    LiveKit["LiveKit v1.13.5\nWS :7880 ve WebRTC"]
    Redis[("Redis 7.4")]
    Worker["realtime_agent/worker.py\nVAD + SentenceBuffer"]
    STT["stt:5001\nWhisper"]
    LLM["llm:5004\nOllama/FAISS"]
    TTS["tts:5002\nCoqui VITS"]
    VC["vc:5003 (GPU)\nFreeVC/WavLM"]
    OTel["OTel :4317\nLoki/Tempo/Prom/Grafana"]

    Unity -->|"1. HTTPS Kontrol"| AgentAPI
    AgentAPI --> DB
    AgentAPI -->|"2. Oda + Görevlendirme"| LiveKit
    LiveKit <--> Redis
    Unity <-->|"3. WebRTC + metarang.events.v1"| LiveKit
    LiveKit <-->|"4. 16kHz/48kHz PCM"| Worker
    Worker -->|"POST /v1/transcriptions"| STT
    Worker -->|"POST /v1/chat/stream"| LLM
    Worker -->|"POST /synthesize"| TTS
    TTS -->|"İsteğe Bağlı WAV"| VC
    VC -->|"WAV"| Worker
    AgentAPI -.->|"OTLP + /metrics"| OTel
    Worker -.->|"OTLP + :9090"| OTel
```

### Tur Bazlı Gerçek Zamanlı Ses Sıra Diyagramı (`metarang.events.v1`)

Unity `POST /api/v1/agent/sessions/` uç noktasını çağırır, 10 dakikalık JWT ile LiveKit'e bağlanır ve tek bir `Microphone` ses kanalı yayınlar. `realtime_agent/worker.py`, 16 kHz mono PCM16 karelerini (20 ms, 500 karelik halka tampon) toplar, `EnergyEndpointDetector` ile bellekte konuşma sonunu saptar (v1 sürümünde söz kesme / barge-in kasıtlı olarak devre dışıdır), Whisper ile metne çevirir, FAISS/Ollama akış belirteçlerini 2 cümlelik `SentenceBuffer` üzerinden Coqui VITS ve isteğe bağlı FreeVC/WavLM servisine iletir, WAV çıktısını 48 kHz mono olarak yeniden örnekler ve `agent-audio` kanalını yayınlar.

```mermaid
sequenceDiagram
    autonumber
    participant U as Unity İstemcisi
    participant D as AgentAPI
    participant LK as LiveKit WebRTC
    participant W as realtime_agent/worker.py
    participant STT as Whisper STT
    participant LLM as Ollama/FAISS RAG
    participant TTS as Coqui VITS TTS
    participant VC as FreeVC/WavLM VC

    U->>D: POST /api/v1/agent/sessions/
    D->>LK: Oda Oluştur (max=2) + metarang-agent Görevlendir
    D-->>U: 201 Created (session_id, room_name, livekit_url, access_token)
    U->>LK: WebRTC Bağlan + Mikrofon Yayınla
    LK->>W: JobRequest -> accept_request
    W-->>U: metarang.events.v1: pipeline_state ("listening")
    U->>LK: Konuşma Sesi (Opus -> 16kHz PCM16)
    LK->>W: EnergyEndpointDetector -> İfade Tamponu
    W-->>U: metarang.events.v1: pipeline_state ("transcribing")
    W->>STT: POST stt:5001/v1/transcriptions
    STT-->>W: Kesin Metin Dökümü
    W-->>U: metarang.events.v1: transcription (user, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("thinking")
    W->>LLM: POST llm:5004/v1/chat/stream
    loop Belirteç Akışı -> SentenceBuffer (queue=2)
        LLM-->>W: Belirteçler
        W-->>U: metarang.events.v1: transcription (agent, final=false)
        W->>TTS: POST tts:5002/synthesize
        TTS-->>W: Cümle WAV Çıktısı
        opt enable_voice_conversion == true
            W->>VC: POST vc:5003/convert
            VC-->>W: Dönüştürülmüş WAV
        end
        W-->>U: metarang.events.v1: pipeline_state ("speaking")
        W->>LK: agent-audio Yayınla (48kHz PCM16)
        LK->>U: WebRTC Oynatma
    end
    W-->>U: metarang.events.v1: transcription (agent, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("listening")
```

---

## 3. Kod Tabanı Anatomisi ve Temel Birinci Taraf Semboller

`ai-npc-engine`, `298` izlenen dosya (`16` commit edilmiş `.pyc`), `10,777` kaynak/iş akışı LOC (`11,402` toplam LOC) ve **`163` dizinlenmiş birinci taraf sembolü** içerir (tam AST haritası: [`code-graph/snapshots/repos/ai-npc-engine.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/ai-npc-engine.symbols.json)).

| Modül / Dosya | Rol ve Mimari Katman | LOC | Temel Birinci Taraf Semboller |
|:---|:---|:---:|:---|
| **`MetaRangNPC/`** | Django 5.2 yapılandırması, ASGI Channels, Celery | `262` | `env_bool`, `env_list`, `debug_task` |
| **`AgentAPI/`** | LiveKit oturum API'si, JWT üretimi, OpenAPI, Prometheus | `439` | `AgentSession`, `AgentSessionAdmin`, `AgentApiConfig`, `create_participant_token`, `provision_room_and_agent`, `delete_room`, `AgentSessionCreateSerializer`, `AgentSessionResponseSerializer`, `ErrorSerializer`, `HealthSerializer`, `AgentSessionCreateView`, `AgentSessionDeleteView`, `LiveHealthView`, `ReadyHealthView`, `MetricsView` |
| **`pipeline_core/`** | Tür güvenli ortam yapılandırması, `metarang.events.v1`, OTel günlükleme | `390` | `ConfigurationError`, `env_bool`, `env_int`, `env_float`, `require_env`, `validate_url`, `safe_identifier`, `AgentSettings`, `data_root`, `TranscriptionEvent`, `PipelineStateEvent`, `PipelineErrorEvent`, `JsonFormatter`, `configure_observability`, `get_tracer`, `inject_trace_headers`, `extract_trace_context` |
| **`realtime_agent/`** | LiveKit işçisi, enerji VAD, yeniden örnekleme, HTTP istemcisi | `760` | `SentenceBuffer`, `accept_request`, `send_event`, `play_wav`, `handle_turn`, `realtime_session`, `EndpointConfig`, `EnergyEndpointDetector`, `wav_to_pcm16_mono`, `pcm_frames`, `PipelineServiceError`, `PipelineClient` |
| **`services/`** | FastAPI Whisper STT ve akışlı FAISS/Ollama adaptörleri | `418` | `ChatRequest`, `Runtime`, `lifespan`, `live`, `ready`, `metrics`, `_resolve_store`, `_user_memory_path`, `chat_stream`, `TranscriptionJob`, `WhisperRuntime`, `transcribe` |
| **`LLM/`** | Eski RAG motoru, FAISS yöneticisi, RSS alıcı, görünümler | `1,978` | `RAGService`, `VectorStoreManager`, `MemoryManager`, `RSSUpdater`, `RAGSession`, `RSSIngestor`, `RSSIngestResult`, `VoiceSample`, `RAGChatConsumer`, `extract_text_from_file`, `schedule_rag_warmup`, `rag_chat_api`, `tts_api`, `upload_rss_feed`, `vector_store_rebuild_api`, `vc_convert_api` |
| **`STT/`** | Eski Whisper HTTP/WS görünümleri, kayıtlar, Celery ince ayar | `1,397` | `AudioTranscriptionConsumer`, `AudioRecording`, `FineTuningJob`, `WhisperTrainingForm`, `WhisperTrainingView`, `run_training_sequence`, `training_sequence`, `get_whisper_model`, `record_audio`, `create_sample_dataset` |
| **`TTS/`** | Coqui VITS sentezleyici (`:5002`) | `201` | `clean_text`, `synthesize_wav_bytes`, `Handler` |
| **`VC/`** | FreeVC + WavLM-Large + SpeakerEncoder CUDA sunucusu (`:5003`) | `3,463` | `SynthesizerTrn`, `Generator`, `Encoder`, `SpeakerEncoder`, `ResidualCouplingBlock`, `MultiPeriodDiscriminator`, `WavLM`, `WavLMConfig`, `HParams`, `load_checkpoint`, `convert`, `Handler` |
| **`UnityWebSocketClient.cs`** | Kullanımdan kaldırılmış ham-PCM Unity WebSocket istemcisi | `368` | `UnityWebSocketClient` |
| **`scripts/` ve `.github/`** | Sağlık kontrolü, LiveKit WAV duman testi, CI iş akışı | `283` | `http_check`, `tcp_check`, `run`, `main`, `MetaRang Unified Governance & CI` |

---

## 4. Sözleşmeler, Oturum API'si, `metarang.events.v1` ve Mikroservis Doğrulama Matrisi

| Düzlem | Uç Nokta / Konu | Şema ve İletim | Durum ve Sapma |
|:---|:---|:---|:---|
| **Oturum API'si** | `POST /api/v1/agent/sessions/` | `AgentSessionCreateSerializer` -> `201 AgentSessionResponseSerializer` | Aktif (`AllowAny`; `MR-NPC-02` ile `sso-core` JWT zorunlu kılınacak) |
| **Oturum Sonlandırma** | `DELETE /api/v1/agent/sessions/<uuid>/` | HTTP `204` / `404` / `503` | Aktif (`AllowAny`; IDOR riski `SEC-NPC-03` içinde) |
| **Sağlık ve Belgeler** | `GET /api/v1/health/live/`, `/ready/`, `/metrics/`, `/api/schema/`, `/api/docs/` | DRF + `drf-spectacular` + Prometheus | Aktif (`MR-NPC-02` ile Nginx üzerinde `/metrics/` ve `/docs/` kısıtlanacak) |
| **LiveKit Olayları** | `metarang.events.v1` (`EVENT_VERSION=1`) | JSON (`TranscriptionEvent`, `PipelineStateEvent`, `PipelineErrorEvent`) | `docs/UNITY_LIVEKIT_CONTRACT.md`; `shared-contracts` dışa aktarımı (`MR-NPC-05`) |
| **Dahili STT** | `POST http://stt:5001/v1/transcriptions` | 16 kHz mono PCM16 -> JSON | Özel ağ; sınırlı `asyncio.Queue` |
| **Dahili LLM** | `POST http://llm:5004/v1/chat/stream` | `ChatRequest` JSON -> belirteç akışı | Özel ağ; sınırlı `asyncio.Semaphore` |
| **Dahili TTS/VC** | `POST http://tts:5002/synthesize` · `POST http://vc:5003/convert` | JSON/WAV -> PCM16 WAV baytları | Özel ağ (`ThreadingHTTPServer` kilitleri — `PERF-NPC-01`) |
| **Eski Yüzey** | 10 `@csrf_exempt` `LLM` rotası, 6 `STT` görünümü, `ws/audio-transcription/`, `ws/rag-chat/` | Django HTTP ve Channels WS | Kullanımdan kaldırıldı; `MR-NPC-01` ile sıkılaştırma/kaldırma |

> **Sözleşme Sapması:** `WORLD-OF-METARANG/shared-contracts` deposunda henüz hiçbir OpenAPI/AsyncAPI/Protobuf tanımı kayıtlı değildir ve `UnityWebSocketClient.cs` hâlâ eski ham-PCM WebSocket protokolünü kullanmaktadır (`MR-NPC-05`).

### `POST /api/v1/agent/sessions/` ve `metarang.events.v1` Kullanım Örneği

```bash
curl -X POST http://localhost:8000/api/v1/agent/sessions/ \
  -H "Content-Type: application/json" \
  -d '{"user_id":"citizen-hm-2000001","vector_store":"main_store","enable_voice_conversion":false}'
```

Yanıt (`201 Created`):

```json
{
  "session_id": "2e24ec36-1000-4bd1-88e7-5ab66a216cc0",
  "room_name": "agent-session-2e24ec3610004bd188e7",
  "livekit_url": "ws://localhost:7880",
  "access_token": "<short-lived-room-scoped-jwt>",
  "expires_at": "2026-12-19T20:40:00Z"
}
```

**`metarang.events.v1`** konusu üzerindeki LiveKit metin akışı yükleri (`version: 1`; durumlar: `listening`, `transcribing`, `thinking`, `speaking`, `ready`):

```json
{"type":"transcription","version":1,"session_id":"...","turn_id":"t-1","speaker":"user","text":"سلام متارنگ","final":true,"timestamp":1788264000.123}
{"type":"pipeline_state","version":1,"session_id":"...","turn_id":"t-1","state":"thinking","timestamp":1788264000.200}
{"type":"pipeline_error","version":1,"session_id":"...","turn_id":"t-1","stage":"tts","code":"tts_failed","message":"The AI pipeline could not complete this turn.","recoverable":true,"timestamp":1788264000.350}
```

---

## 5. Kesin Kurulum, Docker Compose, Derleme ve Test Komutları

**Compose v2** destekli Docker Engine, salt okunur model ağırlıkları (`EMBEDDING_MODEL_PATH_HOST`, `TTS_MODEL_PATH_HOST`, Ollama `dorna2`) ve `--profile voice-conversion` için **NVIDIA Container Toolkit** gerektirir.

```bash
# .env dosyasını oluşturun ve en az 32 karakterli rastgele LiveKit gizli anahtarı üretin (.env asla commit edilmez)
cp .env.example .env && openssl rand -hex 32

# Temel yığını derleyin ve başlatın (Redis, LiveKit, Django, STT, Ollama, LLM, TTS, agent-worker, OTel/Grafana)
docker compose up --build
# Arka planda: make up | CUDA FreeVC ile: make up-with-vc | Üretim TLS: make production-up

# Compose topolojisini doğrulayın, veritabanı geçişlerini uygulayın ve sağlık kontrollerini çalıştırın
make config && make migrate && make health
```

### Otomatik Testler (`5` Aktif Dosyada `18` Test)

Aktif dosyalar: `tests/test_config.py`, `tests/test_contracts.py`, `tests/test_audio.py`, `tests/test_service_health.py`, `AgentAPI/tests/test_sessions.py` (`LLM/tests.py` ve `STT/tests.py` boş taslaklardır — `DEBT-NPC-01`). Her zaman `PYTHONDONTWRITEBYTECODE=1` tanımlayın.

```bash
# Yalnızca standart kütüphane ile yerel doğrulama (üçüncü parti paket gerekmez)
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest tests/test_config.py tests/test_contracts.py -v

# Tam unittest keşfi (venv/Docker içinde numpy, prometheus_client, fastapi, django gerektirir)
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests

# Django AgentAPI test paketi
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test AgentAPI --settings=tests.django_settings

# Konteyner içi tam test paketi ve uçtan uca LiveKit WAV duman testi
make test && make smoke WAV=path/to/spoken-test.wav
```

---

## 6. Ortam ve Çalışma Zamanı Yapılandırma Matrisi

| Grup | Değişkenler | Varsayılanlar | Amaç ve Sıkılaştırma |
|:---|:---|:---|:---|
| **LiveKit (`LIVEKIT_*`)** | `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, `LIVEKIT_AGENT_NAME`, `LIVEKIT_PUBLIC_URL`, `LIVEKIT_TOKEN_TTL_SECONDS`, `LIVEKIT_EVENT_TOPIC` | `devkey`, *`>=32` karakter ile yenileyin*, `metarang-agent`, `ws://localhost:7880`, `600`, `metarang.events.v1` | JWT imzalama, işçi yönlendirme, Unity WS URL, TTL, olay konusu; `.env.example:5` temizlenmeli (`SEC-NPC-03`). |
| **Django (`DJANGO_*`, `CORS_*`)** | `DJANGO_DEBUG`, `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, `DJANGO_CSRF_TRUSTED_ORIGINS`, `DJANGO_PORT`, `CORS_ALLOW_ALL_ORIGINS` | `true`, `development-only-change-me`, `localhost,127.0.0.1,npc.metarang.com`, `8000`, `true` | Üretimde `DJANGO_DEBUG=false`, `CORS_ALLOW_ALL_ORIGINS=false` ve güçlü gizli anahtar kullanın (`MR-NPC-02`). |
| **Whisper (`WHISPER_*`, `STT_*`)** | `WHISPER_MODEL`, `WHISPER_DEVICE`, `STT_QUEUE_SIZE`, `STT_INFERENCE_WORKERS` | `turbo`, `auto`, `8`, `1` | Model kontrol noktası, CUDA/CPU yönlendirme, sınırlı `asyncio.Queue` derinliği ve işçiler. |
| **LLM/RAG (`LLM_*`, `OLLAMA_*`)** | `LLM_MODEL`, `LLM_USE_GPU`, `EMBEDDING_MODEL_PATH_HOST`, `LLM_MAX_CONCURRENT_REQUESTS`, `LLM_STREAM_QUEUE_SIZE`, `OLLAMA_REQUEST_TIMEOUT_SECONDS` | `dorna2`, `true`, ana makine yolu, `2`, `32`, `180` | Ollama modeli, GPU anahtarı, gömme dizini, eşzamanlılık semaforu ve zaman aşımı. |
| **TTS ve VC (`TTS_*`, `VC_*`)** | `TTS_MODEL_PATH_HOST`, `VC_MODEL_PATH_HOST`, `VC_WAVLM_PATH_HOST`, `VC_SPEAKER_ENCODER_PATH_HOST`, `VC_FAILURE_FALLBACK` | `./TTS/best_model_91323.pth`, `./VC/freevc.pth`, WavLM/konuşmacı ağırlıkları, `true` | Salt okunur yapay sinir ağırlıkları; VC hatasında doğrudan Coqui TTS sesine geri döner. |
| **VAD ve Operasyon** | `SPEECH_THRESHOLD_DBFS`, `SPEECH_END_SILENCE_MS`, `SENTENCE_QUEUE_SIZE`, `PARTICIPANT_WAIT_TIMEOUT_SECONDS`, `LOG_LEVEL`, `GRAFANA_PORT`, `PROMETHEUS_PORT` | `38` (`-38 dBFS`), `900`, `2`, `45`, `INFO`, `3000`, `9091` | Enerji VAD, cümle kuyruğu, katılım zaman aşımı, OTLP günlükleme ve telemetri portları. |

---

## 7. `ci-actions@v2` Dörtlü Zorunlu Kalite Kapısı ve Aktif Adli Denetim Bulguları

`.github/workflows/metarang-core.yml`, **`ci-actions@v2` Dörtlü Zorunlu Kalite Kapısı** kurallarını uygular:
1. **`governance`:** Conventional Commits, DCO imzası (`git commit -s`), `Citizen-ID` ve `task-hub` bağlantısı.
2. **`auto-ci` ve `domain-pr-gates`:** Sözdizimi, LF satır sonları, şema ve birim test kontrolleri.
3. **`security-gate`:** Gitleaks, Semgrep SAST, Trivy, 40 karakterlik Action SHA sabitlemesi ve sıfır satır içi tarayıcı atlama izni.
4. **`ai-spec-gate`:** Bağlı iş tanımına uyumluluk doğrulaması (`needs: [governance, security-gate]` sıralaması zorunludur — `SEC-NPC-06`).

### Aktif Adli Denetim Bulguları (`AUDIT-v2026.12.19-R3` · `d65cf3925e49`)

| Kimlik | Önem | Kesin Konum | Doğrulanmış Adli Kanıt |
|:---|:---:|:---|:---|
| **`SEC-NPC-01`** | **KRİTİK (CRITICAL)** | `LLM/views.py:134-168`, `LLM/rag_system.py:77`, `STT/views.py:105-119`, `VC/utils.py:23,57`, `VC/wavlm/WavLM.py:229` | Güvenli olmayan seri durumdan çıkarma kaynaklı kimlik doğrulamasız RCE: `@csrf_exempt` `rag_chat_api`, güvenilmeyen `vector_store_path` girdisini `FAISS.load_local(..., allow_dangerous_deserialization=True)` çağrısına aktarır; `STT/views.py` rastgele `model` yollarını `whisper.load_model()` ile yükler; `VC/` destek dışı `pytorch:1.13.1` üzerinde `weights_only=True` olmadan `torch.load` ve `eval(cfg.conv_feature_layers)` çağırır, `requirements.txt:172` ise `torch==2.4.0` (CVE-2025-32434) sabitler. |
| **`SEC-NPC-02`** | **KRİTİK (CRITICAL)** | `LLM/views.py:56,62,488-538`, `LLM/rag_system.py:53-54`, `STT/views.py:356-393` | `POST /api/vector-store/rebuild/` üzerinden kimlik doğrulamasız rastgele dizin silme (`shutil.rmtree(vs_path)`) ve `LLM/views.py`, `LLM/rss_ingestor.py:65` ile `WhisperTrainingView` genelinde `user_id` yol geçişi (path traversal). |
| **`SEC-NPC-03`** | **KRİTİK (CRITICAL)** | `MetaRangNPC/settings.py:23-26,64,152-155`, `AgentAPI/views.py:42-43,150-151`, `MetaRangNPC/asgi.py:21` | Kimlik doğrulama, CSRF ve hız sınırlaması yok: `AgentAPI` doğrudan `AllowAny` kullanır (sınırsız LiveKit/GPU tüketimi + IDOR silme), 10 `LLM` rotası `@csrf_exempt`, varsayılan olarak `DEBUG=True`/`CORS_ALLOW_ALL_ORIGINS=True`, ASGI `AllowedHostsOriginValidator` içermiyor (CSWSH), Redis ve dahili servislerde kimlik doğrulama/mTLS yok, `.env.example:5` somut 64-hex `LIVEKIT_API_SECRET` içeriyor. |
| **`SEC-NPC-04`** | **YÜKSEK (HIGH)** | `LLM/views.py:295-408`, `LLM/rag_system.py:210,234,314-412`, `LLM/templates/rag_chat.html:959` | `feedparser`/`trafilatura` üzerinden kısıtlanmamış SSRF, `PromptTemplate` içine ham RSS parçaları eklenmesiyle dolaylı istem enjeksiyonu ve bellek zehirlenmesi, temizlenmemiş `marked.parse()` -> `.innerHTML` atamasıyla OWASP LLM05 Kalıcı/DOM XSS. |
| **`SEC-NPC-05`** | **YÜKSEK (HIGH)** | `LLM/models.py:13`, `STT/views.py:168-178,427-530`, `VC/utils.py:241` | `/media/` altında kısıtlanmamış dosya yüklemeleri, `temp_optimized.wav` yarış durumu, `Content-Disposition` başlık enjeksiyonu, ZIP yol geçişi ve sınırsız `num_samples` DoS, `VC/utils.py:241` içinde `subprocess.getoutput` ve eksik `traceback` içe aktarması (`LLM/views.py:454,480`). |
| **`SEC-NPC-06`** | **YÜKSEK (HIGH)** | `.github/workflows/metarang-core.yml:16-20,37`, `.github/add-to-project.yml:15-17`, Git ağacı | `ai-spec-gate`, `needs` listesinde `security-gate` adımını atlıyor; yetim `.github/add-to-project.yml` sabitlenmemiş `@v1.0.2` ile eski `iranpsc` projesini hedefliyor; `16` `.pyc`, `celerybeat-schedule`, `TTS/tts_serverlog` ve `127` `staticfiles/` dosyası commit edilmiş; `metarang.dna.json` ve `AGENTS.md` eksik. |
| **`PERF-NPC-01`** | **YÜKSEK (HIGH)** | `TTS/tts_server.py:63,170`, `VC/vc_server.py:103,267`, `STT/consumers.py:32,53-77` | `SYNTH_LOCK`/`INFER_LOCK` arkasında serileşen sınırsız `ThreadingHTTPServer` iş parçacıkları (`429` yük atma yok); eski `AudioTranscriptionConsumer` her WebSocket bağlantısı için VRAM'e tam Whisper yükler (~5-10 istemcide GPU OOM). |
| **`PERF-NPC-02`** | **YÜKSEK (HIGH)** | `MetaRangNPC/settings.py:88`, `LLM/rag_system.py:82-103,353`, `services/llm_server.py:106` | Tek sunuculu SQLite ve yerel disk FAISS/medya yatay ölçeklemeyi engeller; `RAGSession` her turda FAISS'i yeniden yükler; `llm_server.py:106` her istekte `rglob('index.faiss')` çalıştırır; `append_documents` `FileLock` içermez. |
| **`DEBT-NPC-01`** | **ORTA (MEDIUM)** | `realtime_agent/audio.py:26-113`, `worker.py:423-425`, `UnityWebSocketClient.cs`, `tests/` | Yalnızca enerji tabanlı VAD söz kesmeyi düşürür ve filtresiz `np.interp` kullanır; `UnityWebSocketClient.cs` ana iş parçacığı dışında kaldırılmış `WWW` çağırır; 202 paketlik şişkin `requirements.txt` + 3 yönlü OTel sapması; boş `LLM/tests.py` ve `STT/tests.py`. |

---

## 8. `task-hub` Önce-İş-Kaydı Akışı, XP Katkı Defteri ve 5 Yönetişim Kasası

Her katkı, dal gönderilmeden **önce** **`WORLD-OF-METARANG/task-hub`** içinde onaylı bir `Task-UID` ve bağlı alt iş kaydı, DCO imzası (`git commit -s`), **XP Katkı Defteri ve Uluslararası Özgeçmiş** kredilendirmesi için geçerli `Citizen-ID`, `docs/tasks/<TASK-UID>/README.md` iki dilli devir belgesi ve senkronize 7 dilli `README.md` bütünlüğü gerektirir.

### Önceliklendirilmiş Yol Haritası (`WORLD-OF-METARANG/task-hub`)

| Görev UID | Öncelik | Girişim ve Temel Kapsam |
|:---|:---:|:---|
| **`MR-NPC-01`** | **P0** | Eski `LLM/` ve `STT/` RCE, `rmtree`, SSRF ve XSS açıklarının kaldırılması/sıkılaştırılması (kök sınırlama, SHA-256 yalıtımı, özel IP engelleme, yükleme doğrulama, DOMPurify). |
| **`MR-NPC-02`** | **P0** | Zaman Tüneli `sso-core` JWT doğrulama, sahiplik kontrolleri, DRF hız sınırı, `DEBUG=False`, `AllowedHostsOriginValidator`, Nginx korumaları, Redis ACL + mTLS ve `.env.example` temizliği. |
| **`MR-NPC-03`** | **P1** | PyTorch yükseltmesi (`>=2.6.0`, CVE-2025-32434), `pytorch:1.13.1` emekliliği, `weights_only=True`, `WavLM.py:229` `eval()` değişimi, `subprocess.getoutput` kaldırılması, OTel uyumu ve `.pyc`/günlük/`staticfiles/` için `git rm`. |
| **`MR-NPC-04`** | **P1** | `ChatOllama` rol ayrımıyla istem enjeksiyonu kalkanı, temizlenmiş/sınırlı RSS parçaları, çıktı doğrulama ve TTL yalıtımlı oturum belleği. |
| **`MR-NPC-05`** | **P1** | `metarang-core.yml:37` düzeltmesi (`needs: [governance, security-gate]`), `.github/add-to-project.yml` temizliği, `metarang.dna.json`/`AGENTS.md` eklenmesi, `shared-contracts` OpenAPI/AsyncAPI aktarımı, Unity LiveKit SDK geçişi ve `>=80%` test. |
| **`MR-NPC-06`** | **P2** | Durumsuz ölçeklenebilir depolama (PostgreSQL, S3/MinIO, Qdrant/pgvector), sınırlı kuyruklu FastAPI TTS/VC (`429`), CUDA FP16 Whisper, Silero VAD + barge-in ve çok fazlı yeniden örnekleme. |

### 5 Yönetişim Kasası (Governance Vaults)

| Kasa | Depo | Yetkili Belge |
|:---:|:---|:---|
| **Kasa 1** | [`WORLD-OF-METARANG/audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) | `catalog/ai-mcp-graph/ai-npc-engine/FORENSIC_DOSSIER.md` ve `technical-analysis.json` |
| **Kasa 2** | [`WORLD-OF-METARANG/code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) | `snapshots/repos/ai-npc-engine.symbols.json` (`163` dizinlenmiş sembol) |
| **Kasa 3** | [`WORLD-OF-METARANG/repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) | `topology/agents-guides/ai-npc-engine.GEMINI.md` |
| **Kasa 4** | [`WORLD-OF-METARANG/executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) | `architecture/dossiers/ai-mcp-graph/ai-npc-engine-charter.md` |
| **Kasa 5** | [`WORLD-OF-METARANG/metarang-media`](https://github.com/WORLD-OF-METARANG/metarang-media) | `geo-dossiers/ai-npc-engine.md` |

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## Canlı Yönetişim, Çapraz Depo Topolojisi ve Master Sheet Grafiği

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **Resmî Rol ve Mimari Katman:** `ai-npc-engine` · `ai` / `ai-agents-mcp` (`ci_profile: python-ai`) — Python autonomous AI NPC dialogue, memory & spatial behavior engine | موتور هوش مصنوعی تعامل، حافظه و رفتار شهروندان هوشمند (NPC) متارنگ
- **GOV-STAGE-11 Teslimat Hattı:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **Yönetişim Kontrol Düzlemi Depoları:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Yaşayan Anayasa `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Üst Akış Sağlayıcılar:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Alt Akış Tüketiciler (`LOCKSTEP` Eşleri):** Yok (bağımsız düğüm)
- **Kataloglanmış Çekirdek Algoritmalar (`GOV-ALGO-10`):** [`ALG-AI-06`](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/LLM/rag_service.py#L124-L143) (get_answer_for_user) · [Merkezî Kayıt Defteri](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Canlı 10 Sekmeli Master Google Sheet (Herkese Açık Yorumcu Bağlantıları):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
