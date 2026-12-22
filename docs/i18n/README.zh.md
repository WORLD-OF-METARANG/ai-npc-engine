<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 27fff4d22f8f -->
<div dir="ltr" lang="zh-CN" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ai-npc-engine" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ai-npc-engine" />
  <meta itemprop="programmingLanguage" content="Python, C#, YAML, Shell" />
  <meta itemprop="license" content="https://spdx.org/licenses/AGPL-3.0-only.html" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="zh-CN" />

[![审计版本](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)
[![生态稳定性](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)
[![运行工作流](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)](https://github.com/WORLD-OF-METARANG/audit-engine)

**语言:** [English](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/README.md) | [فارسی](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.fa.md) | [العربية](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ar.md) | [Русский](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ru.md) | [中文](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.zh.md) | [Türkçe](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.tr.md) | [日本語](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/docs/i18n/README.ja.md)
<!-- METARANG-7LANG-HEADER-END -->

# Metarang 国际开源元宇宙 / `ai-npc-engine` (`REPO-039`)

`WORLD-OF-METARANG/ai-npc-engine` 是面向 **Metarang 国际开源元宇宙** 3D 公民（目标承载 `100M+` 并发用户生态）的双架构实时对话式 AI NPC 语音虚拟化身后端。该引擎在自托管 **LiveKit WebRTC** 上编排完整的端到端语音对话管线（**Whisper STT -> Ollama/FAISS RAG LLM -> Coqui VITS TTS -> 可选 FreeVC/WavLM 音色转换**），同时整合 Django 5.2 控制平面、内部 FastAPI 推理适配器、OpenTelemetry/Prometheus/Grafana 可观测性体系，以及遗留 Django HTTP/WebSocket 模块（`LLM/`、`STT/`、`TTS/`、`VC/`、`UnityWebSocketClient.cs`）。本文档中的所有指标、AST 符号、代码行引用、安全审计发现与路线图条目均基于 `origin/main` 提交 `d65cf3925e49a8708623a0b87eb704a528ff9e1d` 与审计基线 **`AUDIT-v2026.12.19-R3`** 核验。

---

## 1. 架构角色与四维治理分类表（4D Taxonomy）

`ai-npc-engine` 将会话编排与实时媒体传输严格解耦。Django（`MetaRangNPC` + `AgentAPI`）仅作为 HTTP 控制平面运行：校验会话创建负载、分配隔离的双参与者 LiveKit 房间、签发短期房间级 JWT 令牌（仅限麦克风发布与订阅权限）并显式调度 `metarang-agent` 工作进程（`realtime_agent/worker.py`）。实时音频从不经过 Django REST。在私有 Docker Compose 网络内，`realtime_agent/worker.py` 将 WebRTC 音频帧桥接至 `stt:5001`、`llm:5004`、`tts:5002` 与仅限 CUDA 的 `vc:5003`，并通过 LiveKit 主题 `metarang.events.v1` 发布结构化对话遥测事件。

| 治理维度 | 已核验基准值 | 证据来源 |
|:---|:---|:---|
| **仓库 ID 与标识** | `REPO-039` · `WORLD-OF-METARANG/ai-npc-engine` | `audit-engine/catalog/index-40-repos.json` |
| **科学分支与阶段** | `ai-mcp-graph` (`stage3-ai-mcp`) | 第 3 阶段治理范围 |
| **执行与部署平面** | `Backend-Go-Laravel` · `docker-compose-gpu-microservices` | 源码与 `docker-compose.yml` 审计 |
| **关键性等级与就绪度** | `Tier-2-Core-Domain` · **`77%`** | `AUDIT-v2026.12.19-R3` |
| **基线提交 SHA (`main`)** | `d65cf3925e49a8708623a0b87eb704a528ff9e1d` | `git rev-parse origin/main` |
| **许可证与代码归属** | `AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`、`.github/CODEOWNERS` |
| **主语言技术栈** | Python 3.11/3.12 (`.py:91`)、JS (`.js:20`)、YAML (`.yaml:9`, `.yml:4`)、MD (`.md:8`)、Shell (`.sh:4`)、JSON (`.json:3`)、C# | 确定性 Git 树扫描 |
| **代码库规模** | `298` 个受控文件（含 `16` 个已提交 `.pyc` 二进制文件）、`10,777` 行源码/工作流代码（总计 `11,402` 行） | Git 树与 AST 扫描 |
| **索引符号与测试套件** | `163` 个已索引第一方符号 · `5` 个活跃测试文件中的 `18` 个自动化测试（共 `13` 个测试文件，`625` 行测试代码） | `code-graph/snapshots/repos/ai-npc-engine.symbols.json` |
| **原子锁对等仓库** | `world-3d-client`、`world-3d-server`、`sso-core`、`shared-contracts`、`ai-mcp-server` | 跨仓库 RPC 与配置核验 |
| **消费生态域名** | `accounts.irpsc.com`、`api.metarang.com` | 时间隧道统一身份认证 (Time-Tunnel SSO) 与 API 配置 |

---

## 2. 跨仓库架构与实时语音管线流程

该引擎连接 **Unity 3D 客户端**（`world-3d-client`、`world-3d-server`）、**时间隧道统一身份认证 (Time-Tunnel SSO)**（`sso-core`，`MR-NPC-02` 目标认证平面）、**`shared-contracts`**（`MR-NPC-05`）以及 **`ai-mcp-server`**。

### 组件与网络拓扑流程图

```mermaid
flowchart LR
    Unity["Unity 客户端 (world-3d-client)\nLiveKit SDK: 麦克风 + 事件监听"]
    AgentAPI["Django AgentAPI\n/api/v1/agent/sessions/"]
    DB[("SQLite 数据库")]
    LiveKit["LiveKit v1.13.5\nWS :7880 与 WebRTC"]
    Redis[("Redis 7.4")]
    Worker["realtime_agent/worker.py\n能量 VAD + SentenceBuffer"]
    STT["stt:5001\nWhisper"]
    LLM["llm:5004\nOllama/FAISS"]
    TTS["tts:5002\nCoqui VITS"]
    VC["vc:5003 (GPU)\nFreeVC/WavLM"]
    OTel["OTel :4317\nLoki/Tempo/Prom/Grafana"]

    Unity -->|"1. HTTPS 控制面"| AgentAPI
    AgentAPI --> DB
    AgentAPI -->|"2. 创建房间 + 显式调度"| LiveKit
    LiveKit <--> Redis
    Unity <-->|"3. WebRTC + metarang.events.v1"| LiveKit
    LiveKit <-->|"4. 16kHz/48kHz PCM"| Worker
    Worker -->|"POST /v1/transcriptions"| STT
    Worker -->|"POST /v1/chat/stream"| LLM
    Worker -->|"POST /synthesize"| TTS
    TTS -->|"可选 WAV"| VC
    VC -->|"转换后 WAV"| Worker
    AgentAPI -.->|"OTLP + /metrics"| OTel
    Worker -.->|"OTLP + :9090"| OTel
```

### 逐轮实时语音交互时序图（`metarang.events.v1`）

Unity 调用 `POST /api/v1/agent/sessions/`，使用 10 分钟有效期 JWT 加入 LiveKit 并发布单一 `Microphone` 音轨。`realtime_agent/worker.py` 在 500 帧环形缓冲中缓存 16 kHz 单声道 PCM16 帧（20 ms），通过 `EnergyEndpointDetector` 在内存中完成语音端点检测（v1 刻意禁用打断 barge-in），经 Whisper 转写后将 FAISS/Ollama 流式令牌经双句缓冲 `SentenceBuffer` 送入 Coqui VITS 及可选 FreeVC/WavLM，再将 WAV 重采样为 48 kHz 单声道并发布 `agent-audio` 音轨。

```mermaid
sequenceDiagram
    autonumber
    participant U as Unity 客户端
    participant D as AgentAPI
    participant LK as LiveKit WebRTC
    participant W as realtime_agent/worker.py
    participant STT as Whisper STT
    participant LLM as Ollama/FAISS RAG
    participant TTS as Coqui VITS TTS
    participant VC as FreeVC/WavLM VC

    U->>D: POST /api/v1/agent/sessions/
    D->>LK: 创建房间 (max=2) + 调度 metarang-agent
    D-->>U: 201 Created (session_id, room_name, livekit_url, access_token)
    U->>LK: 连接 WebRTC + 发布麦克风音轨
    LK->>W: JobRequest -> accept_request
    W-->>U: metarang.events.v1: pipeline_state ("listening")
    U->>LK: 语音输入 (Opus -> 16kHz PCM16)
    LK->>W: EnergyEndpointDetector -> 话语缓冲
    W-->>U: metarang.events.v1: pipeline_state ("transcribing")
    W->>STT: POST stt:5001/v1/transcriptions
    STT-->>W: 最终转写文本
    W-->>U: metarang.events.v1: transcription (user, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("thinking")
    W->>LLM: POST llm:5004/v1/chat/stream
    loop 令牌流 -> SentenceBuffer (queue=2)
        LLM-->>W: 文本令牌
        W-->>U: metarang.events.v1: transcription (agent, final=false)
        W->>TTS: POST tts:5002/synthesize
        TTS-->>W: 分句 WAV 音频
        opt enable_voice_conversion == true
            W->>VC: POST vc:5003/convert
            VC-->>W: 音色转换后 WAV
        end
        W-->>U: metarang.events.v1: pipeline_state ("speaking")
        W->>LK: 发布 agent-audio (48kHz PCM16)
        LK->>U: WebRTC 音频播放
    end
    W-->>U: metarang.events.v1: transcription (agent, final=true)
    W-->>U: metarang.events.v1: pipeline_state ("listening")
```

---

## 3. 代码库解剖与核心第一方符号表

`ai-npc-engine` 包含 `298` 个受控文件（含 `16` 个已提交 `.pyc`）、`10,777` 行源码/工作流代码（总计 `11,402` 行）以及 **`163` 个已索引第一方符号**（完整 AST 映射见 [`code-graph/snapshots/repos/ai-npc-engine.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/ai-npc-engine.symbols.json)）。

| 模块 / 文件 | 角色与架构层级 | 代码行数 | 核心第一方符号 |
|:---|:---|:---:|:---|
| **`MetaRangNPC/`** | Django 5.2 配置、ASGI Channels、Celery | `262` | `env_bool`, `env_list`, `debug_task` |
| **`AgentAPI/`** | LiveKit 会话控制 API、JWT 签发、OpenAPI、Prometheus | `439` | `AgentSession`, `AgentSessionAdmin`, `AgentApiConfig`, `create_participant_token`, `provision_room_and_agent`, `delete_room`, `AgentSessionCreateSerializer`, `AgentSessionResponseSerializer`, `ErrorSerializer`, `HealthSerializer`, `AgentSessionCreateView`, `AgentSessionDeleteView`, `LiveHealthView`, `ReadyHealthView`, `MetricsView` |
| **`pipeline_core/`** | 强类型环境配置、`metarang.events.v1` 契约、OTel 日志 | `390` | `ConfigurationError`, `env_bool`, `env_int`, `env_float`, `require_env`, `validate_url`, `safe_identifier`, `AgentSettings`, `data_root`, `TranscriptionEvent`, `PipelineStateEvent`, `PipelineErrorEvent`, `JsonFormatter`, `configure_observability`, `get_tracer`, `inject_trace_headers`, `extract_trace_context` |
| **`realtime_agent/`** | LiveKit 工作进程、能量 VAD、重采样、HTTP 客户端 | `760` | `SentenceBuffer`, `accept_request`, `send_event`, `play_wav`, `handle_turn`, `realtime_session`, `EndpointConfig`, `EnergyEndpointDetector`, `wav_to_pcm16_mono`, `pcm_frames`, `PipelineServiceError`, `PipelineClient` |
| **`services/`** | FastAPI Whisper STT 与流式 FAISS/Ollama 适配器 | `418` | `ChatRequest`, `Runtime`, `lifespan`, `live`, `ready`, `metrics`, `_resolve_store`, `_user_memory_path`, `chat_stream`, `TranscriptionJob`, `WhisperRuntime`, `transcribe` |
| **`LLM/`** | 遗留 RAG 引擎、FAISS 管理器、RSS 采集器、视图 | `1,978` | `RAGService`, `VectorStoreManager`, `MemoryManager`, `RSSUpdater`, `RAGSession`, `RSSIngestor`, `RSSIngestResult`, `VoiceSample`, `RAGChatConsumer`, `extract_text_from_file`, `schedule_rag_warmup`, `rag_chat_api`, `tts_api`, `upload_rss_feed`, `vector_store_rebuild_api`, `vc_convert_api` |
| **`STT/`** | 遗留 Whisper HTTP/WS 视图、录音、Celery 微调任务 | `1,397` | `AudioTranscriptionConsumer`, `AudioRecording`, `FineTuningJob`, `WhisperTrainingForm`, `WhisperTrainingView`, `run_training_sequence`, `training_sequence`, `get_whisper_model`, `record_audio`, `create_sample_dataset` |
| **`TTS/`** | Coqui VITS 神经语音合成器（`:5002`） | `201` | `clean_text`, `synthesize_wav_bytes`, `Handler` |
| **`VC/`** | FreeVC + WavLM-Large + SpeakerEncoder CUDA 服务（`:5003`） | `3,463` | `SynthesizerTrn`, `Generator`, `Encoder`, `SpeakerEncoder`, `ResidualCouplingBlock`, `MultiPeriodDiscriminator`, `WavLM`, `WavLMConfig`, `HParams`, `load_checkpoint`, `convert`, `Handler` |
| **`UnityWebSocketClient.cs`** | 已弃用的原始 PCM Unity WebSocket 客户端 | `368` | `UnityWebSocketClient` |
| **`scripts/` 与 `.github/`** | 健康探测脚本、LiveKit WAV 冒烟测试、CI 工作流 | `283` | `http_check`, `tcp_check`, `run`, `main`, `MetaRang Unified Governance & CI` |

---

## 4. 契约、会话 API、`metarang.events.v1` 与微服务核验矩阵

| 平面 | 端点 / 主题 | 模式与传输协议 | 状态与漂移 |
|:---|:---|:---|:---|
| **会话 API** | `POST /api/v1/agent/sessions/` | `AgentSessionCreateSerializer` -> `201 AgentSessionResponseSerializer` | 活跃（`AllowAny`；将在 `MR-NPC-02` 强制接入 `sso-core` JWT） |
| **会话关闭** | `DELETE /api/v1/agent/sessions/<uuid>/` | HTTP `204` / `404` / `503` | 活跃（`AllowAny`；IDOR 风险记录于 `SEC-NPC-03`） |
| **健康与文档** | `GET /api/v1/health/live/`, `/ready/`, `/metrics/`, `/api/schema/`, `/api/docs/` | DRF + `drf-spectacular` + Prometheus | 活跃（将在 `MR-NPC-02` 于 Nginx 限制 `/metrics/` 与 `/docs/`） |
| **LiveKit 事件** | `metarang.events.v1` (`EVENT_VERSION=1`) | JSON（`TranscriptionEvent`、`PipelineStateEvent`、`PipelineErrorEvent`） | 见 `docs/UNITY_LIVEKIT_CONTRACT.md`；待导出至 `shared-contracts`（`MR-NPC-05`） |
| **内部 STT** | `POST http://stt:5001/v1/transcriptions` | 16 kHz 单声道 PCM16 -> JSON | 私有网络；有界 `asyncio.Queue` |
| **内部 LLM** | `POST http://llm:5004/v1/chat/stream` | `ChatRequest` JSON -> 流式令牌 | 私有网络；有界 `asyncio.Semaphore` |
| **内部 TTS/VC** | `POST http://tts:5002/synthesize` · `POST http://vc:5003/convert` | JSON/WAV -> PCM16 WAV 字节流 | 私有网络（`ThreadingHTTPServer` 全局锁 — `PERF-NPC-01`） |
| **遗留接口面** | 10 个 `@csrf_exempt` `LLM` 路由、6 个 `STT` 视图、`ws/audio-transcription/`、`ws/rag-chat/` | Django HTTP 与 Channels WS | 已弃用；在 `MR-NPC-01` 中下线或加固 |

> **契约漂移：** 目前在 `WORLD-OF-METARANG/shared-contracts` 中尚未注册任何来自本仓库的 OpenAPI/AsyncAPI/Protobuf 规范，且 `UnityWebSocketClient.cs` 仍停留在已弃用的原始 PCM WebSocket 协议（`MR-NPC-05`）。

### `POST /api/v1/agent/sessions/` 与 `metarang.events.v1` 使用示例

```bash
curl -X POST http://localhost:8000/api/v1/agent/sessions/ \
  -H "Content-Type: application/json" \
  -d '{"user_id":"citizen-hm-2000001","vector_store":"main_store","enable_voice_conversion":false}'
```

响应（`201 Created`）：

```json
{
  "session_id": "2e24ec36-1000-4bd1-88e7-5ab66a216cc0",
  "room_name": "agent-session-2e24ec3610004bd188e7",
  "livekit_url": "ws://localhost:7880",
  "access_token": "<short-lived-room-scoped-jwt>",
  "expires_at": "2026-12-19T20:40:00Z"
}
```

**`metarang.events.v1`** 主题上的 LiveKit 文本流事件（`version: 1`；状态值：`listening`、`transcribing`、`thinking`、`speaking`、`ready`）：

```json
{"type":"transcription","version":1,"session_id":"...","turn_id":"t-1","speaker":"user","text":"سلام متارنگ","final":true,"timestamp":1788264000.123}
{"type":"pipeline_state","version":1,"session_id":"...","turn_id":"t-1","state":"thinking","timestamp":1788264000.200}
{"type":"pipeline_error","version":1,"session_id":"...","turn_id":"t-1","stage":"tts","code":"tts_failed","message":"The AI pipeline could not complete this turn.","recoverable":true,"timestamp":1788264000.350}
```

---

## 5. 精确安装、Docker Compose、构建与测试命令

运行需要 Docker Engine（**Compose v2**）、只读挂载的模型权重（`EMBEDDING_MODEL_PATH_HOST`、`TTS_MODEL_PATH_HOST`、Ollama `dorna2`），启用 `--profile voice-conversion` 时需安装 **NVIDIA Container Toolkit**。

```bash
# 初始化 .env 并生成不少于 32 字符的随机 LiveKit 密钥（严禁提交 .env）
cp .env.example .env && openssl rand -hex 32

# 构建并启动核心栈（Redis、LiveKit、Django、STT、Ollama、LLM、TTS、agent-worker、OTel/Grafana）
docker compose up --build
# 后台启动: make up | 启用 CUDA FreeVC: make up-with-vc | 生产 TLS: make production-up

# 校验 Compose 拓扑、执行数据库迁移并探测服务健康
make config && make migrate && make health
```

### 自动化测试套件（`5` 个活跃文件中的 `18` 个测试）

活跃测试文件：`tests/test_config.py`、`tests/test_contracts.py`、`tests/test_audio.py`、`tests/test_service_health.py`、`AgentAPI/tests/test_sessions.py`（`LLM/tests.py` 与 `STT/tests.py` 为空占位文件 — `DEBT-NPC-01`）。请始终设置 `PYTHONDONTWRITEBYTECODE=1`。

```bash
# 仅使用 Python 标准库的本地验证（零第三方依赖）
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest tests/test_config.py tests/test_contracts.py -v

# 完整 unittest 发现执行（需在 venv 或 Docker 中安装 numpy、prometheus_client、fastapi、django）
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests

# Django AgentAPI 测试套件
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test AgentAPI --settings=tests.django_settings

# 容器化完整测试与 LiveKit WAV 端到端冒烟测试
make test && make smoke WAV=path/to/spoken-test.wav
```

---

## 6. 环境变量与运行时配置矩阵

| 分组 | 变量名 | 默认值 | 用途与加固说明 |
|:---|:---|:---|:---|
| **LiveKit (`LIVEKIT_*`)** | `LIVEKIT_API_KEY`、`LIVEKIT_API_SECRET`、`LIVEKIT_AGENT_NAME`、`LIVEKIT_PUBLIC_URL`、`LIVEKIT_TOKEN_TTL_SECONDS`、`LIVEKIT_EVENT_TOPIC` | `devkey`、*轮换 `>=32` 字符*、`metarang-agent`、`ws://localhost:7880`、`600`、`metarang.events.v1` | JWT 签名、工作进程调度、Unity WS 地址、令牌 TTL、事件主题；需清理 `.env.example:5`（`SEC-NPC-03`）。 |
| **Django (`DJANGO_*`, `CORS_*`)** | `DJANGO_DEBUG`、`DJANGO_SECRET_KEY`、`DJANGO_ALLOWED_HOSTS`、`DJANGO_CSRF_TRUSTED_ORIGINS`、`DJANGO_PORT`、`CORS_ALLOW_ALL_ORIGINS` | `true`、`development-only-change-me`、`localhost,127.0.0.1,npc.metarang.com`、`8000`、`true` | 生产环境必须设置 `DJANGO_DEBUG=false`、`CORS_ALLOW_ALL_ORIGINS=false` 与高强度密钥（`MR-NPC-02`）。 |
| **Whisper (`WHISPER_*`, `STT_*`)** | `WHISPER_MODEL`、`WHISPER_DEVICE`、`STT_QUEUE_SIZE`、`STT_INFERENCE_WORKERS` | `turbo`、`auto`、`8`、`1` | 模型检查点、CUDA/CPU 路由、有界 `asyncio.Queue` 深度与推理工作线程。 |
| **LLM/RAG (`LLM_*`, `OLLAMA_*`)** | `LLM_MODEL`、`LLM_USE_GPU`、`EMBEDDING_MODEL_PATH_HOST`、`LLM_MAX_CONCURRENT_REQUESTS`、`LLM_STREAM_QUEUE_SIZE`、`OLLAMA_REQUEST_TIMEOUT_SECONDS` | `dorna2`、`true`、宿主机挂载、`2`、`32`、`180` | Ollama 模型标签、GPU 开关、向量嵌入挂载、并发信号量与超时时间。 |
| **TTS 与 VC (`TTS_*`, `VC_*`)** | `TTS_MODEL_PATH_HOST`、`VC_MODEL_PATH_HOST`、`VC_WAVLM_PATH_HOST`、`VC_SPEAKER_ENCODER_PATH_HOST`、`VC_FAILURE_FALLBACK` | `./TTS/best_model_91323.pth`、`./VC/freevc.pth`、WavLM/说话人权重、`true` | 只读神经网络权重；FreeVC 失败时自动回退至原始 Coqui TTS 音频。 |
| **VAD 与运维** | `SPEECH_THRESHOLD_DBFS`、`SPEECH_END_SILENCE_MS`、`SENTENCE_QUEUE_SIZE`、`PARTICIPANT_WAIT_TIMEOUT_SECONDS`、`LOG_LEVEL`、`GRAFANA_PORT`、`PROMETHEUS_PORT` | `38`（`-38 dBFS`）、`900`、`2`、`45`、`INFO`、`3000`、`9091` | 能量 VAD、分句队列深度、入房超时、OTLP 日志级别与本地监控端口。 |

---

## 7. `ci-actions@v2` 四重零妥协质量门禁与活跃取证审计发现

`.github/workflows/metarang-core.yml` 强制执行 **`ci-actions@v2` 四重零妥协质量门禁**：
1. **`governance`：** 约定式提交、DCO 签核（`git commit -s`）、有效 `Citizen-ID` 以及 `task-hub` 议题关联。
2. **`auto-ci` 与 `domain-pr-gates`：** 语法校验、LF 换行符、模式检查与单元测试。
3. **`security-gate`：** Gitleaks、Semgrep SAST、Trivy、40 位 Action SHA 固定以及严禁任何内联扫描器绕过注解。
4. **`ai-spec-gate`：** 校验交付物与关联议题规范的一致性（必须通过 `needs: [governance, security-gate]` 排队 — 缺口记录于 `SEC-NPC-06`）。

### 活跃取证审计发现（`AUDIT-v2026.12.19-R3` · `d65cf3925e49`）

| 编号 | 严重性 | 精确位置 | 已核验取证依据 |
|:---|:---:|:---|:---|
| **`SEC-NPC-01`** | **严重 (CRITICAL)** | `LLM/views.py:134-168`、`LLM/rag_system.py:77`、`STT/views.py:105-119`、`VC/utils.py:23,57`、`VC/wavlm/WavLM.py:229` | 未经认证的不安全反序列化远程代码执行（RCE）：`@csrf_exempt` `rag_chat_api` 将未受控的 `vector_store_path` 传入 `FAISS.load_local(..., allow_dangerous_deserialization=True)`；`STT/views.py` 将任意 `model` 路径传给 `whisper.load_model()`；`VC/` 在已停服的 `pytorch:1.13.1` 上调用未启用 `weights_only=True` 的 `torch.load` 与 `eval(cfg.conv_feature_layers)`，而 `requirements.txt:172` 锁定 `torch==2.4.0`（CVE-2025-32434）。 |
| **`SEC-NPC-02`** | **严重 (CRITICAL)** | `LLM/views.py:56,62,488-538`、`LLM/rag_system.py:53-54`、`STT/views.py:356-393` | 通过 `POST /api/vector-store/rebuild/` 实现未经认证的任意目录删除（`shutil.rmtree(vs_path)`），并在 `LLM/views.py`、`LLM/rss_ingestor.py:65` 与 `WhisperTrainingView` 中存在 `user_id` 路径遍历漏洞。 |
| **`SEC-NPC-03`** | **严重 (CRITICAL)** | `MetaRangNPC/settings.py:23-26,64,152-155`、`AgentAPI/views.py:42-43,150-151`、`MetaRangNPC/asgi.py:21` | 完全缺失认证、CSRF 与限流：`AgentAPI` 硬编码 `AllowAny`（无限制创建 LiveKit 房间/GPU 资源与 IDOR 删除），10 个 `LLM` 路由标记 `@csrf_exempt`，默认启用 `DEBUG=True` 与 `CORS_ALLOW_ALL_ORIGINS=True`，ASGI 缺少 `AllowedHostsOriginValidator`（CSWSH），Redis 与内部服务缺少认证/mTLS，且 `.env.example:5` 包含真实的 64 位十六进制 `LIVEKIT_API_SECRET`。 |
| **`SEC-NPC-04`** | **高危 (HIGH)** | `LLM/views.py:295-408`、`LLM/rag_system.py:210,234,314-412`、`LLM/templates/rag_chat.html:959` | 通过 `feedparser`/`trafilatura` 导致无限制 SSRF；原始 RSS 文本注入 `PromptTemplate` 引发间接提示词注入与多轮记忆投毒；未净化的 `marked.parse()` 写入 `.innerHTML` 引发 OWASP LLM05 存储型/DOM XSS。 |
| **`SEC-NPC-05`** | **高危 (HIGH)** | `LLM/models.py:13`、`STT/views.py:168-178,427-530`、`VC/utils.py:241` | `/media/` 下无限制文件扩展名上传、`temp_optimized.wav` 并发竞态、`Content-Disposition` 响应头注入、ZIP 路径遍历与无界 `num_samples` DoS、`VC/utils.py:241` 调用 `subprocess.getoutput`，以及缺失 `traceback` 导入（`LLM/views.py:454,480`）。 |
| **`SEC-NPC-06`** | **高危 (HIGH)** | `.github/workflows/metarang-core.yml:16-20,37`、`.github/add-to-project.yml:15-17`、Git 树 | `ai-spec-gate` 的 `needs` 遗漏 `security-gate`；孤立文件 `.github/add-to-project.yml` 使用未固定 SHA 的 `@v1.0.2` 指向旧项目 `iranpsc`；仓库错误提交了 `16` 个 `.pyc`、`celerybeat-schedule`、`TTS/tts_serverlog` 与 `127` 个 `staticfiles/` 文件；缺失 `metarang.dna.json` 与 `AGENTS.md`。 |
| **`PERF-NPC-01`** | **高危 (HIGH)** | `TTS/tts_server.py:63,170`、`VC/vc_server.py:103,267`、`STT/consumers.py:32,53-77` | `ThreadingHTTPServer` 无界线程在全局 `SYNTH_LOCK`/`INFER_LOCK` 后串行阻塞（缺乏 `429` 过载保护）；遗留 `AudioTranscriptionConsumer` 为每个 WebSocket 连接加载完整 Whisper 模型至显存（约 5–10 个客户端即触发 GPU OOM）。 |
| **`PERF-NPC-02`** | **高危 (HIGH)** | `MetaRangNPC/settings.py:88`、`LLM/rag_system.py:82-103,353`、`services/llm_server.py:106` | 单机 SQLite 与本地磁盘 FAISS/媒体文件阻碍水平扩展；`RAGSession` 每轮对话都重新从磁盘反序列化 FAISS；`llm_server.py:106` 每次请求执行 `rglob('index.faiss')`；`append_documents` 缺少 `FileLock`。 |
| **`DEBT-NPC-01`** | **中危 (MEDIUM)** | `realtime_agent/audio.py:26-113`、`worker.py:423-425`、`UnityWebSocketClient.cs`、`tests/` | 仅基于能量的 VAD 丢弃打断音频且使用未滤波的 `np.interp` 重采样；`UnityWebSocketClient.cs` 在非主线程调用已移除的 `WWW` API；`requirements.txt` 臃肿达 202 个包且 OTel 存在三方版本漂移；`LLM/tests.py` 与 `STT/tests.py` 为空文件。 |

---

## 8. `task-hub` 议题优先工作流、XP 贡献积分账本与五大治理金库

每次工程贡献均须在推送分支**之前**在 **`WORLD-OF-METARANG/task-hub`** 中取得获批 `Task-UID` 并关联仓库子议题，执行 DCO 签核（`git commit -s`），声明有效 `Citizen-ID` 以记入 **XP 贡献积分账本与国际工程履历**，编写双语交付文档 `docs/tasks/<TASK-UID>/README.md`，并保持 7 语言 `README.md` 同步一致。

### 优先级整改路线图（`WORLD-OF-METARANG/task-hub`）

| 任务 UID | 优先级 | 专项计划与核心验收范围 |
|:---|:---:|:---|
| **`MR-NPC-01`** | **P0** | 下线或加固遗留 `LLM/` 与 `STT/` 中的 RCE、`rmtree`、SSRF 与 XSS（根目录限制、SHA-256 用户隔离、私有 IP 拦截、上传校验、DOMPurify）。 |
| **`MR-NPC-02`** | **P0** | 接入时间隧道 `sso-core` JWT 认证、所有权校验、DRF 限流、`DEBUG=False`、`AllowedHostsOriginValidator`、Nginx 防护、Redis ACL + mTLS，并清理 `.env.example`。 |
| **`MR-NPC-03`** | **P1** | 升级 PyTorch（`>=2.6.0`，修复 CVE-2025-32434）、淘汰 `pytorch:1.13.1`、强制 `weights_only=True`、替换 `WavLM.py:229` 的 `eval()`、移除 `subprocess.getoutput`、统一 OTel 版本并 `git rm` 误提交的 `.pyc`/日志/`staticfiles/`。 |
| **`MR-NPC-04`** | **P1** | 通过 `ChatOllama` 角色分离建立提示词注入护栏、清洗并限长 RSS 片段、输出校验与 TTL 会话记忆隔离。 |
| **`MR-NPC-05`** | **P1** | 修复 `metarang-core.yml:37`（`needs: [governance, security-gate]`）、清理 `.github/add-to-project.yml`、补齐 `metarang.dna.json`/`AGENTS.md`、向 `shared-contracts` 导出 OpenAPI/AsyncAPI、将 Unity 迁移至 LiveKit SDK 并达到 `>=80%` 测试覆盖率。 |
| **`MR-NPC-06`** | **P2** | 超大规模无状态持久化（PostgreSQL、S3/MinIO、Qdrant/pgvector）、TTS/VC 迁移至有界队列 FastAPI（`429` 限载）、CUDA FP16 Whisper、Silero VAD + 打断支持与多相重采样。 |

### 五大治理金库（Governance Vaults）

| 金库 | 仓库 | 权威归档文档 |
|:---:|:---|:---|
| **金库 1** | [`WORLD-OF-METARANG/audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) | `catalog/ai-mcp-graph/ai-npc-engine/FORENSIC_DOSSIER.md` 与 `technical-analysis.json` |
| **金库 2** | [`WORLD-OF-METARANG/code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) | `snapshots/repos/ai-npc-engine.symbols.json`（全部 `163` 个已索引符号） |
| **金库 3** | [`WORLD-OF-METARANG/repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) | `topology/agents-guides/ai-npc-engine.GEMINI.md` |
| **金库 4** | [`WORLD-OF-METARANG/executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) | `architecture/dossiers/ai-mcp-graph/ai-npc-engine-charter.md` |
| **金库 5** | [`WORLD-OF-METARANG/metarang-media`](https://github.com/WORLD-OF-METARANG/metarang-media) | `geo-dossiers/ai-npc-engine.md` |

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## 实时治理、跨仓库拓扑与主表（Master Sheet）图谱

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **规范角色与架构层:** `ai-npc-engine` · `ai` / `ai-agents-mcp` (`ci_profile: python-ai`) — Python autonomous AI NPC dialogue, memory & spatial behavior engine | موتور هوش مصنوعی تعامل، حافظه و رفتار شهروندان هوشمند (NPC) متارنگ
- **GOV-STAGE-11 交付路径:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **治理控制平面仓库:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [动态治理宪章 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上游提供方:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **下游消费方（`LOCKSTEP` 协同节点）:** 无（独立节点或控制平面）
- **已编目核心算法（`GOV-ALGO-10`）:** [`ALG-AI-06`](https://github.com/WORLD-OF-METARANG/ai-npc-engine/blob/main/LLM/rag_service.py#L124-L143) (get_answer_for_user) · [中央注册表](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **10 标签页主 Google Sheet 实时公开链接（Commenter 权限）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
