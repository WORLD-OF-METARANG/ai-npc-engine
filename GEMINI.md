# GEMINI.md — Canonical AI Agent & Gemini CLI Context (`WORLD-OF-METARANG/ai-npc-engine`)

> **Audit Baseline:** `AUDIT-v2026.12.19-R3` · **Baseline SHA:** `d65cf3925e49a8708623a0b87eb704a528ff9e1d`  
> **4D Taxonomy:** `REPO-039` · `ai-mcp-graph` · `Backend-Go-Laravel` · `Tier-2-Core-Domain` · Readiness `77%`

## 1. Repository Role, Stack & Cross-Repo Topology
- **Repository:** `WORLD-OF-METARANG/ai-npc-engine` (`REPO-039`)
- **Primary Stack:** Python 3.11/3.12 (Django 5.2, FastAPI, LiveKit Agents, PyTorch), C# (UnityWebSocketClient), Shell, YAML (`.py(91), .js(20), .yaml(9), .md(8), .yml(4), .sh(4), .json(3)`)
- **Runtime Platform:** Django/Channels/ASGI + LiveKit WebRTC Agent + Whisper STT + Ollama/FAISS RAG + Coqui VITS TTS + FreeVC/WavLM
- **Codebase Scale:** `298` files (`16` committed `.pyc`), `10777` source/workflow LOC (`11402` total LOC), `163` indexed AST/workflow symbols, `18` automated tests.
- **Atomic-Lock Peers:** `world-3d-client`, `world-3d-server`, `sso-core`, `shared-contracts`, `ai-mcp-server`

## 2. Active Forensic Guardrails & High-Priority Security Invariants (`AUDIT-v2026.12.19-R3`)
Before editing code, contracts, or workflows in this repository, every autonomous agent MUST respect these verified findings from `audit-engine/catalog/ai-mcp-graph/ai-npc-engine/FORENSIC_DOSSIER.md`:

- **`SEC-NPC-01` (CRITICAL) — `LLM/views.py:134-168, LLM/rag_system.py:77, STT/views.py:105-119, VC/utils.py:23,57, VC/wavlm/WavLM.py:229`:** Unauthenticated Remote Code Execution (RCE) via unsafe deserialization: `@csrf_exempt` `rag_chat_api` passes caller-controlled `vector_store_path` (no root containment) to `FAISS.load_local(..., allow_dangerous_deserialization=True)` (chainable with unauthenticated file uploads); `STT/views.py:105-119` passes arbitrary `model` paths to `whisper.load_model()`; `VC/` calls `torch.load` without `weights_only=True` and `eval(cfg.conv_feature_layers)` on EOL `pytorch:1.13.1`, while `requirements.txt:172` pins `torch==2.4.0` (CVE-2025-32434).
- **`SEC-NPC-02` (CRITICAL) — `LLM/views.py:56,62,488-538, LLM/rag_system.py:53-54, STT/views.py:356-393`:** Unauthenticated arbitrary directory deletion (`shutil.rmtree(vs_path)`) via `POST /api/vector-store/rebuild/` with untrusted `vector_store_path`/`dataset_path`, plus `user_id` path traversal across legacy `LLM/views.py` and `LLM/rss_ingestor.py:65` and `WhisperTrainingView` (`STT/views.py:356-393`).
- **`SEC-NPC-03` (CRITICAL) — `MetaRangNPC/settings.py:23-26,64,152-155, AgentAPI/views.py:42-43,150-151, MetaRangNPC/asgi.py:21`:** Zero authentication, authorization, CSRF, or rate limiting: `AgentSessionCreateView`/`DeleteView` hardcode `AllowAny` (unbounded LiveKit room/GPU minting + IDOR delete), 10 `LLM/views.py` APIs are `@csrf_exempt`, `DEBUG=True` and `CORS_ALLOW_ALL_ORIGINS=True` by default, bare WebSocket `URLRouter` lacks `AllowedHostsOriginValidator` (CSWSH), internal services & Redis lack auth/mTLS, and `.env.example:5` ships a concrete 64-hex `LIVEKIT_API_SECRET`.
- **`SEC-NPC-04` (HIGH) — `LLM/views.py:295-408, LLM/rag_system.py:210,234,314-412, LLM/templates/rag_chat.html:959`:** Unrestricted SSRF via `feedparser`/`trafilatura` (no private-IP/metadata/internal-Docker block), indirect prompt injection & persistent multi-turn memory poisoning via raw RSS chunks interpolated into `PromptTemplate`, and OWASP LLM05 Stored/DOM XSS via unsanitized `marked.parse()` assigned to `.innerHTML` (`rag_chat.html:959`, `voice_samples.html:366,412`).

## 3. Mandatory Verification & Governance Workflow
- **No Direct Main Commits:** Every change requires an approved `WORLD-OF-METARANG/task-hub` `Task-UID`, DCO sign-off (`git commit -s`), valid `Citizen-ID`, and `Closes WORLD-OF-METARANG/ai-npc-engine#<issue>`.
- **Mandatory Local Verification Commands:**
  ```bash
  PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test AgentAPI --settings=tests.django_settings
  ```
- **Zero-Override Invariants:** Enforce strict `LF` line endings, 40-char Commit SHA pinning for all third-party GitHub Actions, sequential AI queueing (`ai-spec-gate.needs: [governance, security-gate]`), SHA-256 digests (`hashlib.sha256`), zero committed `.pyc` or runtime artifacts, and zero inline SAST or secret-scanner bypass annotations.
- **7-Language Parity & Task Handoff:** Keep root `README.md` synchronized with `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` (`dir="rtl"` for `fa`/`ar`) and document deliverables in bilingual `docs/tasks/<TASK-UID>/README.md`.

## 4. Autonomous Gemini CLI & MCP Tooling
- Inspect `code-graph/snapshots/repos/ai-npc-engine.symbols.json` and call `get_repo_evidence_pack("ai-npc-engine")` on `audit-engine/mcp/polyrepo-stdio-server.mjs` or `dev_get_repo_topology_impact` on `ai-mcp-server` (`/mcp/dev`) before changing any contract, RPC signature, schema, or workflow boundary.

---

<!-- METARANG-GOV-GRAPH:START -->
## Live Governance Graph & Agent Preflight (`v2.3.0`)
- **Preflight CLI:** `python3 ../task-hub/scripts/metarang_preflight.py --repos ai-npc-engine --format markdown --live-leases`
- **Edge MCP Tool:** `metarang_get_live_governance_context({ "repos": ["ai-npc-engine"] })`
- **Living Constitution:** [`governance-constitution.json`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json) (`v2.3.0` · `AE-MOD-01`, `AE-HC-02`, `GOV-STAGE-11`, `GOV-RCA-12`)
- **GOV-STAGE-11 Branch Rule:** Runtime bugfix PRs MUST target `staging` first (`TH-05`), verify Dokploy Stage + Grafana `k6` (`AUD-05`), then promote `staging -> main`.
- **Upstream Providers:** `ci-actions` · **Downstream `LOCKSTEP` Consumers:** None
- **Cataloged `ALG-*` Guards (`CG-ALGO-01`):** `ALG-AI-06` ([registry](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json))
- **Local Verification Commands:** `pytest -v tests/`
- **Master Google Sheet (10 Live Commenter Tabs):** [Discussions_Queue](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [Repo_Registry](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [Issues_Queue](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [Dashboard_Summary](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [Repo_Readmes_Master](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [Org_Audit_Snapshots](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [Contributors_Master](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [Forensic_Bugs_Tracker](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [Historical_Tasks_Catalog](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [Core_Algorithms_Registry](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
