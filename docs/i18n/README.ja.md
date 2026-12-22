<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 27fff4d22f8f -->
<div dir="ltr" lang="ja-JP" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ai-npc-engine" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ai-npc-engine" />
  <meta itemprop="programmingLanguage" content="Python, C#, YAML, Shell" />
  <meta itemprop="license" content="https://spdx.org/licenses/AGPL-3.0-only.html" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ja-JP" />

[![監査バージョン](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)
[![エコシステム安定性](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)
[![運用フロー](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)

**言語:** [English](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/README.md) | [فارسی](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.fa.md) | [العربية](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ar.md) | [Русский](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ru.md) | [中文](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.zh.md) | [Türkçe](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.tr.md) | [日本語](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ja.md)
<!-- METARANG-7LANG-HEADER-END -->

# Metarang オープンソースメタバース / `ai-npc-engine` (`REPO-039`)

`WORLD-OF-METARANG/ai-npc-engine` は、**Metarang オープンソースメタバース** の 3D 市民向け（`100M+` 同時接続エコシステム目標）に設計されたデュアルアーキテクチャ型リアルタイム会話 AI NPC 音声アバターバックエンドです。セルフホスト版 **LiveKit WebRTC** 上でエンドツーエンドの音声対話パイプライン（**Whisper STT -> Ollama/FAISS RAG LLM -> Coqui VITS TTS -> 任意の FreeVC/WavLM 音声変換**）をオーケストレーションし、Django 5.2 コントロールプレーン、内部 FastAPI 推論アダプター、OpenTelemetry/Prometheus/Grafana 可観測性スタック、およびレガシー Django HTTP/WebSocket アプリ群（`LLM/`、`STT/`、`TTS/`、`VC/`、`UnityWebSocketClient.cs`）を統合しています。本書の全指標、AST シンボル、行番号、監査所見およびロードマップ項目は、`origin/main` コミット `d65cf3925e49a8708623a0b87eb704a528ff9e1d`（監査ベースライン **`AUDIT-v2026.12.19-R3`**）に基づき検証済みです。

---

## 1. アーキテクチャ上の役割と 4D ガバナンス分類表

`ai-npc-engine` はセッション制御とリアルタイムメディア転送を厳密に分離します。Django（`MetaRangNPC` + `AgentAPI`）は純粋な HTTP コントロールプレーンとして動作し、セッション作成リクエストの検証、2 者専用の隔離 LiveKit ルーム生成、短命ルーム限定 JWT（マイク配信と購読のみ許可）の発行、および `metarang-agent` ワーカー（`realtime_agent/worker.py`）の明示的ディスパッチを担います。リアルタイム音声が Django REST を通過することはありません。プライベート Docker Compose ネットワーク内で `realtime_agent/worker.py` は WebRTC フレームを `stt:5001`、`llm:5004`、`tts:5002`、CUDA 専用 `vc:5003` に橋渡しし、対話イベントを LiveKit トピック `metarang.events.v1` に配信します。

| ガバナンス軸 | 検証済みベースライン値 | 根拠ソース |
|:---|:---|:---|
| **リポジトリ ID とスラッグ** | `REPO-039` · `WORLD-OF-METARANG/ai-npc-engine` | `audit-engine/catalog/index-40-repos.json` |
| **科学ブランチとステージ** | `ai-mcp-graph` (`stage3-ai-mcp`) | ステージ 3 ガバナンス範囲 |
| **実行・デプロイプレーン** | `Backend-Go-Laravel` · `docker-compose-gpu-microservices` | ソースおよび `docker-compose.yml` 監査 |
| **重要度ティアと準備度** | `Tier-2-Core-Domain` · **`77%`** | `AUDIT-v2026.12.19-R3` |
| **ベースライン Commit SHA (`main`)** | `d65cf3925e49a8708623a0b87eb704a528ff9e1d` | `git rev-parse origin/main` |
| **ライセンスとコード所有者** | `AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`, `.github/CODEOWNERS` |
| **主要言語スタック** | Python 3.11/3.12 (`.py:91`), JS (`.js:20`), YAML (`.yaml:9`, `.yml:4`), MD (`.md:8`), Shell (`.sh:4`), JSON (`.json:3`), C# | 決定論的 Git ツリー走査 |
| **コードベース規模** | 追跡ファイル `298` 件（コミット済み `.pyc` バイナリ `16` 件含む）、ソース/ワークフロー `10,777` LOC（総コード `11,402` LOC） | Git ツリー + AST スキャン |
| **シンボル数とテストスイート** | 索引済みファーストパーティシンボル `163` 件 · アクティブテスト `5` ファイル中 `18` 自動テスト（全テストファイル `13` 件、`625` テスト LOC） | `code-graph/snapshots/repos/ai-npc-engine.symbols.json` |
| **アトミックロック連携先** | `world-3d-client`, `world-3d-server`, `sso-core`, `shared-contracts`, `ai-mcp-server` | リポジトリ横断 RPC・設定監査 |
| **利用エコシステムドメイン** | `accounts.irpsc.com`, `api.metarang.com` | タイムトンネル統合認証 (Time-Tunnel SSO) および API 設定 |

---

## 2. リポジトリ横断アーキテクチャとリアルタイムパイプラインフロー

本エンジンは **Unity 3D クライアント**（`world-3d-client`, `world-3d-server`）を **タイムトンネル統合認証 (Time-Tunnel SSO)**（`sso-core`、`MR-NPC-02`）、**`shared-contracts`**（`MR-NPC-05`）、および **`ai-mcp-server`** と連携させます。

### コンポーネントおよびネットワークトポロジー

```mermaid
flowchart LR
    Unity["Unity クライアント (world-3d-client)\nLiveKit SDK: マイク + イベント"]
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

    Unity -->|"1. HTTPS 制御"| AgentAPI
    AgentAPI --> DB
    AgentAPI -->|"2. ルーム作成 + ディスパッチ"| LiveKit
    LiveKit <--> Redis
    Unity <-->|"3. WebRTC + metarang.events.v1"| LiveKit
    LiveKit <-->|"4. 16kHz/48kHz PCM"| Worker
    Worker -->|"POST /v1/transcriptions"| STT
    Worker -->|"POST /v1/chat/stream"| LLM
    Worker -->|"POST /synthesize"| TTS
    TTS -->|"任意 WAV"| VC
    VC -->|"変換済み WAV"| Worker
    AgentAPI -.->|"OTLP + /metrics"| OTel
    Worker -.->|"OTLP + :9090"| OTel
```

### ターン単位リアルタイム音声シーケンス（`metarang.events.v1`）

Unity は `POST /api/v1/agent/sessions/` を呼び出し、有効期限 10 分の JWT で LiveKit に参加して単一の `Microphone` トラックを配信します。`realtime_agent/worker.py` は 16 kHz モノラル PCM16 フレーム（20 ms、500 フレームリングバッファ）を取り込み、`EnergyEndpointDetector` によりメモリ上で発話区間を検出します（v1 では割り込み発話 barge-in を意図的に無効化）。その後 Whisper で文字起こしを行い、FAISS/Ollama のトークンストリームを 2 文キューの `SentenceBuffer` 経由で Coqui VITS および任意の FreeVC/WavLM に送り、WAV を 48 kHz モノラルへリサンプリングして `agent-audio` を配信します。

```mermaid
sequenceDiagram
    autonumber
    participant U as Unity クライアント
    participant D as AgentAPI
    participant LK as LiveKit WebRTC
    participant W as realtime_agent/worker.py
    participant STT as Whisper STT
    participant LLM as Ollama/FAISS RAG
    participant TTS as Coqui VITS TTS
    participant VC as FreeVC/WavLM VC

    U->>D: POST /api/v1/agent/sessions/
    D->>LK: ルーム作成 (max=2) + metarang-agent ディスパッチ
    D-->>U: 201 Created (session_id, room_name, livekit_url, access_token)
    U->>LK: WebRTC 接続 + マイク配信
    LK->>W: JobRequest -> accept_request
    W-->>U: metarang.events.v1: pipeline_state ("listening")
    U->>LK: 発話音声 (Opus -> 16kHz PCM16)
    LK->>W: EnergyEndpointDetector -> 発話バッファ
    W-->>U: metarang.events.v1: pipeline_state ("transcribing")
    W->>STT: POST stt:5001/v1/transcriptions
    STT-->>W: 確定トランスクリプト
    W-->>U: metarang.events.v1: transcription (user, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("thinking")
    W->>LLM: POST llm:5004/v1/chat/stream
    loop トークンストリーム -> SentenceBuffer (queue=2)
        LLM-->>W: トークン
        W-->>U: metarang.events.v1: transcription (agent, final=false)
        W->>TTS: POST tts:5002/synthesize
        TTS-->>W: 文単位 WAV
        opt enable_voice_conversion == true
            W->>VC: POST vc:5003/convert
            VC-->>W: 変換後 WAV
        end
        W-->>U: metarang.events.v1: pipeline_state ("speaking")
        W->>LK: agent-audio 配信 (48kHz PCM16)
        LK->>U: WebRTC 再生
    end
    W-->>U: metarang.events.v1: transcription (agent, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("listening")
```

---

## 3. コードベース構造と主要ファーストパーティシンボル一覧

`ai-npc-engine` は `298` ファイル（コミット済み `.pyc` `16` 件含む）、ソース/ワークフロー `10,777` LOC（総計 `11,402` LOC）、および **`163` 件のファーストパーティ AST/ワークフローシンボル** で構成されます（全シンボル一覧: [`code-graph/snapshots/repos/ai-npc-engine.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/ai-npc-engine.symbols.json)）。

| モジュール / ファイル | 役割・レイヤー | LOC | 主要ファーストパーティシンボル |
|:---|:---|:---:|:---|
| **`MetaRangNPC/`** | Django 5.2 設定、ASGI Channels、Celery | `262` | `env_bool`, `env_list`, `debug_task` |
| **`AgentAPI/`** | LiveKit セッション API、JWT 発行、OpenAPI、Prometheus | `439` | `AgentSession`, `AgentSessionAdmin`, `AgentApiConfig`, `create_participant_token`, `provision_room_and_agent`, `delete_room`, `AgentSessionCreateSerializer`, `AgentSessionResponseSerializer`, `ErrorSerializer`, `HealthSerializer`, `AgentSessionCreateView`, `AgentSessionDeleteView`, `LiveHealthView`, `ReadyHealthView`, `MetricsView` |
| **`pipeline_core/`** | 型付き環境設定、`metarang.events.v1` 契約、OTel ログ | `390` | `ConfigurationError`, `env_bool`, `env_int`, `env_float`, `require_env`, `validate_url`, `safe_identifier`, `AgentSettings`, `data_root`, `TranscriptionEvent`, `PipelineStateEvent`, `PipelineErrorEvent`, `JsonFormatter`, `configure_observability`, `get_tracer`, `inject_trace_headers`, `extract_trace_context` |
| **`realtime_agent/`** | LiveKit ワーカー、エネルギー VAD、リサンプリング、クライアント | `760` | `SentenceBuffer`, `accept_request`, `send_event`, `play_wav`, `handle_turn`, `realtime_session`, `EndpointConfig`, `EnergyEndpointDetector`, `wav_to_pcm16_mono`, `pcm_frames`, `PipelineServiceError`, `PipelineClient` |
| **`services/`** | FastAPI Whisper STT およびストリーミング FAISS/Ollama アダプター | `418` | `ChatRequest`, `Runtime`, `lifespan`, `live`, `ready`, `metrics`, `_resolve_store`, `_user_memory_path`, `chat_stream`, `TranscriptionJob`, `WhisperRuntime`, `transcribe` |
| **`LLM/`** | レガシー RAG、FAISS 管理、RSS 取り込み、ビュー | `1,978` | `RAGService`, `VectorStoreManager`, `MemoryManager`, `RSSUpdater`, `RAGSession`, `RSSIngestor`, `RSSIngestResult`, `VoiceSample`, `RAGChatConsumer`, `extract_text_from_file`, `schedule_rag_warmup`, `rag_chat_api`, `tts_api`, `upload_rss_feed`, `vector_store_rebuild_api`, `vc_convert_api` |
| **`STT/`** | レガシー Whisper HTTP/WS、録音保存、Celery ファインチューニング | `1,397` | `AudioTranscriptionConsumer`, `AudioRecording`, `FineTuningJob`, `WhisperTrainingForm`, `WhisperTrainingView`, `run_training_sequence`, `training_sequence`, `get_whisper_model`, `record_audio`, `create_sample_dataset` |
| **`TTS/`** | Coqui VITS 音声合成サーバー (`:5002`) | `201` | `clean_text`, `synthesize_wav_bytes`, `Handler` |
| **`VC/`** | FreeVC + WavLM-Large + SpeakerEncoder CUDA サーバー (`:5003`) | `3,463` | `SynthesizerTrn`, `Generator`, `Encoder`, `SpeakerEncoder`, `ResidualCouplingBlock`, `MultiPeriodDiscriminator`, `WavLM`, `WavLMConfig`, `HParams`, `load_checkpoint`, `convert`, `Handler` |
| **`UnityWebSocketClient.cs`** | 非推奨の raw-PCM Unity WebSocket クライアント | `368` | `UnityWebSocketClient` |
| **`scripts/` & `.github/`** | ヘルスチェック、LiveKit WAV スモーク試験、CI ワークフロー | `283` | `http_check`, `tcp_check`, `run`, `main`, `MetaRang Unified Governance & CI` |

---

## 4. 契約・セッション API・`metarang.events.v1`・マイクロサービス検証マトリクス

| プレーン | エンドポイント / トピック | スキーマと転送方式 | 状態とドリフト |
|:---|:---|:---|:---|
| **セッション API** | `POST /api/v1/agent/sessions/` | `AgentSessionCreateSerializer` -> `201 AgentSessionResponseSerializer` | 稼働中（`AllowAny`、`MR-NPC-02` で `sso-core` JWT 必須化） |
| **セッション終了** | `DELETE /api/v1/agent/sessions/<uuid>/` | HTTP `204` / `404` / `503` | 稼働中（`AllowAny`、IDOR リスクは `SEC-NPC-03`） |
| **ヘルス・仕様** | `GET /api/v1/health/live/`, `/ready/`, `/metrics/`, `/api/schema/`, `/api/docs/` | DRF + `drf-spectacular` + Prometheus | 稼働中（`MR-NPC-02` で Nginx 側制限を追加） |
| **LiveKit イベント** | `metarang.events.v1` (`EVENT_VERSION=1`) | JSON（`TranscriptionEvent`, `PipelineStateEvent`, `PipelineErrorEvent`） | `docs/UNITY_LIVEKIT_CONTRACT.md`、`shared-contracts` 出力予定 (`MR-NPC-05`) |
| **内部 STT** | `POST http://stt:5001/v1/transcriptions` | 16 kHz モノラル PCM16 -> JSON | プライベート網、有界 `asyncio.Queue` |
| **内部 LLM** | `POST http://llm:5004/v1/chat/stream` | `ChatRequest` JSON -> トークンストリーム | プライベート網、有界 `asyncio.Semaphore` |
| **内部 TTS/VC** | `POST http://tts:5002/synthesize` · `POST http://vc:5003/convert` | JSON/WAV -> PCM16 WAV バイト列 | プライベート網（`ThreadingHTTPServer` ロック — `PERF-NPC-01`） |
| **レガシー面** | `@csrf_exempt` `LLM` 10 ルート、`STT` 6 ビュー、`ws/audio-transcription/`, `ws/rag-chat/` | Django HTTP & Channels WS | 非推奨、`MR-NPC-01` で廃止または堅牢化 |

> **契約ドリフト:** 現時点で `WORLD-OF-METARANG/shared-contracts` に登録された OpenAPI/AsyncAPI/Protobuf 仕様はゼロであり、`UnityWebSocketClient.cs` も非推奨の raw-PCM WebSocket に留まっています（`MR-NPC-05`）。

### `POST /api/v1/agent/sessions/` および `metarang.events.v1` 利用例

```bash
curl -X POST http://localhost:8000/api/v1/agent/sessions/ \
  -H "Content-Type: application/json" \
  -d '{"user_id":"citizen-hm-2000001","vector_store":"main_store","enable_voice_conversion":false}'
```

レスポンス（`201 Created`）:

```json
{
  "session_id": "2e24ec36-1000-4bd1-88e7-5ab66a216cc0",
  "room_name": "agent-session-2e24ec3610004bd188e7",
  "livekit_url": "ws://localhost:7880",
  "access_token": "<short-lived-room-scoped-jwt>",
  "expires_at": "2026-12-19T20:40:00Z"
}
```

**`metarang.events.v1`** 上の LiveKit テキストストリームペイロード（`version: 1`、状態: `listening`, `transcribing`, `thinking`, `speaking`, `ready`）:

```json
{"type":"transcription","version":1,"session_id":"...","turn_id":"t-1","speaker":"user","text":"سلام متارنگ","final":true,"timestamp":1788264000.123}
{"type":"pipeline_state","version":1,"session_id":"...","turn_id":"t-1","state":"thinking","timestamp":1788264000.200}
{"type":"pipeline_error","version":1,"session_id":"...","turn_id":"t-1","stage":"tts","code":"tts_failed","message":"The AI pipeline could not complete this turn.","recoverable":true,"timestamp":1788264000.350}
```

---

## 5. 正確なインストール・Docker Compose・ビルド・テストコマンド

Docker Engine（**Compose v2**）、読み取り専用モデル重み（`EMBEDDING_MODEL_PATH_HOST`, `TTS_MODEL_PATH_HOST`, Ollama `dorna2`）、および `--profile voice-conversion` 有効化時の **NVIDIA Container Toolkit** が必要です。

```bash
# .env を初期化し、32 文字以上のランダムな LiveKit シークレットを生成（.env は絶対にコミットしない）
cp .env.example .env && openssl rand -hex 32

# コアスタックのビルドと起動（Redis, LiveKit, Django, STT, Ollama, LLM, TTS, agent-worker, OTel/Grafana）
docker compose up --build
# バックグラウンド: make up | CUDA FreeVC 付き: make up-with-vc | 本番 TLS: make production-up

# Compose 検証、マイグレーション実行、ヘルスプローブ確認
make config && make migrate && make health
```

### 自動テストスイート（アクティブ `5` ファイル中 `18` テスト）

アクティブファイル: `tests/test_config.py`, `tests/test_contracts.py`, `tests/test_audio.py`, `tests/test_service_health.py`, `AgentAPI/tests/test_sessions.py`（`LLM/tests.py` と `STT/tests.py` は空スタブ — `DEBT-NPC-01`）。常に `PYTHONDONTWRITEBYTECODE=1` を指定してください。

```bash
# 標準ライブラリのみによるローカル検証（外部パッケージ不要）
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest tests/test_config.py tests/test_contracts.py -v

# 全 unittest 検出実行（venv/Docker 内の numpy, prometheus_client, fastapi, django が必要）
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests

# Django AgentAPI テストスイート
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test AgentAPI --settings=tests.django_settings

# コンテナ内全テスト実行および LiveKit WAV スモークテスト
make test && make smoke WAV=path/to/spoken-test.wav
```

---

## 6. 環境変数・ランタイム設定マトリクス

| グループ | 環境変数 | デフォルト値 | 用途とセキュリティ強化 |
|:---|:---|:---|:---|
| **LiveKit (`LIVEKIT_*`)** | `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, `LIVEKIT_AGENT_NAME`, `LIVEKIT_PUBLIC_URL`, `LIVEKIT_TOKEN_TTL_SECONDS`, `LIVEKIT_EVENT_TOPIC` | `devkey`, *32文字以上へローテート*, `metarang-agent`, `ws://localhost:7880`, `600`, `metarang.events.v1` | JWT 署名、ディスパッチ、Unity WS URL、TTL、イベントトピック。`.env.example:5` を浄化（`SEC-NPC-03`）。 |
| **Django (`DJANGO_*`, `CORS_*`)** | `DJANGO_DEBUG`, `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, `DJANGO_CSRF_TRUSTED_ORIGINS`, `DJANGO_PORT`, `CORS_ALLOW_ALL_ORIGINS` | `true`, `development-only-change-me`, `localhost,127.0.0.1,npc.metarang.com`, `8000`, `true` | 本番では `DJANGO_DEBUG=false`、`CORS_ALLOW_ALL_ORIGINS=false`、強固な鍵を設定（`MR-NPC-02`）。 |
| **Whisper (`WHISPER_*`, `STT_*`)** | `WHISPER_MODEL`, `WHISPER_DEVICE`, `STT_QUEUE_SIZE`, `STT_INFERENCE_WORKERS` | `turbo`, `auto`, `8`, `1` | モデル指定、CUDA/CPU ルーティング、有界 `asyncio.Queue` 深さ、ワーカー数。 |
| **LLM/RAG (`LLM_*`, `OLLAMA_*`)** | `LLM_MODEL`, `LLM_USE_GPU`, `EMBEDDING_MODEL_PATH_HOST`, `LLM_MAX_CONCURRENT_REQUESTS`, `LLM_STREAM_QUEUE_SIZE`, `OLLAMA_REQUEST_TIMEOUT_SECONDS` | `dorna2`, `true`, ホストマウント, `2`, `32`, `180` | Ollama モデル、GPU 切替、埋め込みパス、同時実行セマフォ、タイムアウト。 |
| **TTS・VC (`TTS_*`, `VC_*`)** | `TTS_MODEL_PATH_HOST`, `VC_MODEL_PATH_HOST`, `VC_WAVLM_PATH_HOST`, `VC_SPEAKER_ENCODER_PATH_HOST`, `VC_FAILURE_FALLBACK` | `./TTS/best_model_91323.pth`, `./VC/freevc.pth`, WavLM/話者チェックポイント, `true` | 読み取り専用モデル重み。FreeVC 失敗時は Coqui TTS 音声へ自動フォールバック。 |
| **VAD・運用** | `SPEECH_THRESHOLD_DBFS`, `SPEECH_END_SILENCE_MS`, `SENTENCE_QUEUE_SIZE`, `PARTICIPANT_WAIT_TIMEOUT_SECONDS`, `LOG_LEVEL`, `GRAFANA_PORT`, `PROMETHEUS_PORT` | `38` (`-38 dBFS`), `900`, `2`, `45`, `INFO`, `3000`, `9091` | エネルギー VAD、文キュー、参加タイムアウト、OTLP ログ、監視ポート。 |

---

## 7. `ci-actions@v2` 4段階ゼロオーバーライド品質ゲートとアクティブ監査所見

`.github/workflows/metarang-core.yml` は **`ci-actions@v2` 4段階ゼロオーバーライド品質ゲート** を適用します:
1. **`governance`:** Conventional Commits、DCO 署名（`git commit -s`）、`Citizen-ID`、`task-hub` 連携。
2. **`auto-ci` および `domain-pr-gates`:** 構文、LF 改行、スキーマ、単体テスト検証。
3. **`security-gate`:** Gitleaks、Semgrep SAST、Trivy、40 文字 Action SHA 固定、インラインスキャナー回避注釈の全面禁止。
4. **`ai-spec-gate`:** 関連 Issue 仕様との整合性検証（`needs: [governance, security-gate]` での直列実行が必要 — `SEC-NPC-06`）。

### アクティブフォレンジック監査所見（`AUDIT-v2026.12.19-R3` · `d65cf3925e49`）

| ID | 重大度 | 正確な箇所 | 検証済みフォレンジック根拠 |
|:---|:---:|:---|:---|
| **`SEC-NPC-01`** | **緊急 (CRITICAL)** | `LLM/views.py:134-168`, `LLM/rag_system.py:77`, `STT/views.py:105-119`, `VC/utils.py:23,57`, `VC/wavlm/WavLM.py:229` | 安全でないデシリアライズによる未認証 RCE: `@csrf_exempt` の `rag_chat_api` が未検証の `vector_store_path` を `FAISS.load_local(..., allow_dangerous_deserialization=True)` に渡すほか、`STT/views.py` が任意の `model` パスを `whisper.load_model()` に渡す。さらに `VC/` がサポート終了済みの `pytorch:1.13.1` 上で `weights_only=True` なしの `torch.load` と `eval(cfg.conv_feature_layers)` を実行し、`requirements.txt:172` は `torch==2.4.0` (CVE-2025-32434) を固定している。 |
| **`SEC-NPC-02`** | **緊急 (CRITICAL)** | `LLM/views.py:56,62,488-538`, `LLM/rag_system.py:53-54`, `STT/views.py:356-393` | `POST /api/vector-store/rebuild/` 経由の未認証任意ディレクトリ削除（`shutil.rmtree(vs_path)`）、および `LLM/views.py`、`LLM/rss_ingestor.py:65`、`WhisperTrainingView` に跨る `user_id` パストラバーサル。 |
| **`SEC-NPC-03`** | **緊急 (CRITICAL)** | `MetaRangNPC/settings.py:23-26,64,152-155`, `AgentAPI/views.py:42-43,150-151`, `MetaRangNPC/asgi.py:21` | 認証・CSRF・レート制限が皆無: `AgentAPI` が `AllowAny` をハードコード（無制限な LiveKit/GPU 生成と IDOR 削除）、`LLM` の 10 ルートが `@csrf_exempt`、デフォルトで `DEBUG=True`/`CORS_ALLOW_ALL_ORIGINS=True`、ASGI に `AllowedHostsOriginValidator` が欠落（CSWSH）、Redis/内部サービスが無認証・非 mTLS、`.env.example:5` に実値の 64 桁 16 進 `LIVEKIT_API_SECRET` が含まれる。 |
| **`SEC-NPC-04`** | **高 (HIGH)** | `LLM/views.py:295-408`, `LLM/rag_system.py:210,234,314-412`, `LLM/templates/rag_chat.html:959` | `feedparser`/`trafilatura` による無制限 SSRF、`PromptTemplate` への生 RSS 挿入による間接プロンプトインジェクションおよびマルチターンメモリ汚染、未サニタイズ `marked.parse()` -> `.innerHTML` による OWASP LLM05 格納型/DOM XSS。 |
| **`SEC-NPC-05`** | **高 (HIGH)** | `LLM/models.py:13`, `STT/views.py:168-178,427-530`, `VC/utils.py:241` | `/media/` 配下への拡張子無制限アップロード、`temp_optimized.wav` 競合、`Content-Disposition` ヘッダーインジェクション、ZIP パストラバーサルおよび無制限 `num_samples` DoS、`VC/utils.py:241` の `subprocess.getoutput`、`traceback` インポート欠落（`LLM/views.py:454,480`）。 |
| **`SEC-NPC-06`** | **高 (HIGH)** | `.github/workflows/metarang-core.yml:16-20,37`, `.github/add-to-project.yml:15-17`, Git ツリー | `ai-spec-gate` の `needs` から `security-gate` が欠落。孤立した `.github/add-to-project.yml` が未固定の `@v1.0.2` で旧 `iranpsc` を参照。`.pyc` `16` 件、`celerybeat-schedule`、`TTS/tts_serverlog`、`staticfiles/` `127` 件がコミット済み。`metarang.dna.json` と `AGENTS.md` が未配備。 |
| **`PERF-NPC-01`** | **高 (HIGH)** | `TTS/tts_server.py:63,170`, `VC/vc_server.py:103,267`, `STT/consumers.py:32,53-77` | `SYNTH_LOCK`/`INFER_LOCK` で直列化された無制限 `ThreadingHTTPServer` スレッド（`429` 負荷制限なし）。レガシー `AudioTranscriptionConsumer` は WebSocket 接続ごとに Whisper モデル全体を VRAM へロード（約 5〜10 クライアントで GPU OOM）。 |
| **`PERF-NPC-02`** | **高 (HIGH)** | `MetaRangNPC/settings.py:88`, `LLM/rag_system.py:82-103,353`, `services/llm_server.py:106` | 単一ホスト SQLite とローカルディスク FAISS/メディアが水平スケールを阻害。`RAGSession` が毎ターン FAISS を再ロード。`llm_server.py:106` がリクエスト毎に `rglob('index.faiss')` を実行。`append_documents` に `FileLock` が欠落。 |
| **`DEBT-NPC-01`** | **中 (MEDIUM)** | `realtime_agent/audio.py:26-113`, `worker.py:423-425`, `UnityWebSocketClient.cs`, `tests/` | エネルギーのみ VAD が割り込み音声を破棄し無フィルタ `np.interp` を使用。`UnityWebSocketClient.cs` がメインスレッド外で廃止済み `WWW` を呼出。202 パッケージに肥大化した `requirements.txt` と OTel 3 系統ドリフト。空の `LLM/tests.py` と `STT/tests.py`。 |

---

## 8. `task-hub` Issue-First ワークフロー・XP 貢献台帳・5 ガバナンス保管庫

すべてのコントリビューションは、ブランチのプッシュ**前**に **`WORLD-OF-METARANG/task-hub`** で承認された `Task-UID` とリポジトリサブ Issue を紐づけ、DCO 署名（`git commit -s`）、**XP貢献台帳および国際エンジニア実績** への記録用 `Citizen-ID`、バイリンガル引継書 `docs/tasks/<TASK-UID>/README.md`、および 7 言語 `README.md` の完全同期を満たす必要があります。

### 優先度付き改修ロードマップ（`WORLD-OF-METARANG/task-hub`）

| タスク UID | 優先度 | 施策と主要スコープ |
|:---|:---:|:---|
| **`MR-NPC-01`** | **P0** | レガシー `LLM/`・`STT/` の RCE、`rmtree`、SSRF、XSS を廃止・堅牢化（ルート閉じ込め、SHA-256 ユーザー隔離、プライベート IP 遮断、アップロード検証、DOMPurify）。 |
| **`MR-NPC-02`** | **P0** | タイムトンネル `sso-core` JWT 認証、所有者検証、DRF スロットリング、`DEBUG=False`、`AllowedHostsOriginValidator`、Nginx 保護、Redis ACL + mTLS、`.env.example` 浄化。 |
| **`MR-NPC-03`** | **P1** | PyTorch アップグレード（`>=2.6.0`, CVE-2025-32434）、`pytorch:1.13.1` 廃止、`weights_only=True` 強制、`WavLM.py:229` の `eval()` 置換、`subprocess.getoutput` 撤去、OTel 統一、`.pyc`/ログ/`staticfiles/` の `git rm`。 |
| **`MR-NPC-04`** | **P1** | `ChatOllama` ロール分離によるプロンプトインジェクション対策、RSS チャンクのサニタイズと上限設定、出力検証、TTL 付きセッションメモリ隔離。 |
| **`MR-NPC-05`** | **P1** | `metarang-core.yml:37` 修正（`needs: [governance, security-gate]`）、`.github/add-to-project.yml` 整理、`metarang.dna.json`/`AGENTS.md` 追加、`shared-contracts` への OpenAPI/AsyncAPI 出力、Unity の LiveKit SDK 移行、テストカバレッジ `>=80%`。 |
| **`MR-NPC-06`** | **P2** | ステートレス永続化（PostgreSQL, S3/MinIO, Qdrant/pgvector）、有界キュー FastAPI 化（`429` 制御）、CUDA FP16 Whisper、Silero VAD + barge-in、ポリフェーズリサンプリング。 |

### 5 ガバナンス保管庫（Governance Vaults）

| 保管庫 | リポジトリ | 公式アーティファクト |
|:---:|:---|:---|
| **保管庫 1** | [`WORLD-OF-METARANG/audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) | `catalog/ai-mcp-graph/ai-npc-engine/FORENSIC_DOSSIER.md` および `technical-analysis.json` |
| **保管庫 2** | [`WORLD-OF-METARANG/code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) | `snapshots/repos/ai-npc-engine.symbols.json`（全 `163` 索引済みシンボル） |
| **保管庫 3** | [`WORLD-OF-METARANG/repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) | `topology/agents-guides/ai-npc-engine.GEMINI.md` |
| **保管庫 4** | [`WORLD-OF-METARANG/executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) | `architecture/dossiers/ai-mcp-graph/ai-npc-engine-charter.md` |
| **保管庫 5** | [`WORLD-OF-METARANG/metarang-media`](https://github.com/WORLD-OF-METARANG/metarang-media) | `geo-dossiers/ai-npc-engine.md` |

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## ライブ・ガバナンス、リポジトリ間トポロジー＆マスターシート・グラフ

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **標準ロールとアーキテクチャ層:** `ai-npc-engine` · `ai` / `ai-agents-mcp` (`ci_profile: python-ai`) — Python autonomous AI NPC dialogue, memory & spatial behavior engine | موتور هوش مصنوعی تعامل، حافظه و رفتار شهروندان هوشمند (NPC) متارنگ
- **GOV-STAGE-11 デリバリー経路:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **ガバナンス制御プレーン:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [リビング憲法 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上流プロバイダー:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **下流コンシューマー（`LOCKSTEP` ピア）:** なし（独立ノード）
- **登録済みコアアルゴリズム（`GOV-ALGO-10`）:** [`ALG-AI-06`](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/LLM/rag_service.py#L124-L143) (get_answer_for_user) · [中央レジストリ](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **ライブ 10 タブ Master Google Sheet（公開コメント権限ディープリンク）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
