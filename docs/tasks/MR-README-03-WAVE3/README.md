# Task Handoff: `MR-README-03-WAVE3` (`WORLD-OF-METARANG/ai-npc-engine`)

- **Task-UID:** `MR-README-03-WAVE3`
- **Citizen-ID:** `HM-2000001` (`@hosseinqadiri`)
- **Parent Hub Epic:** https://github.com/WORLD-OF-METARANG/task-hub/issues/97
- **Linked Repository Issue:** `WORLD-OF-METARANG/ai-npc-engine#116`
- **Audit Baseline:** `AUDIT-v2026.12.19-R3` (`origin/main` SHA `d65cf3925e49a8708623a0b87eb704a528ff9e1d`)
- **Repository Taxonomy:** `REPO-039` · `ai-mcp-graph` (`stage3-ai-mcp`) · `Tier-2-Core-Domain` · Readiness `77%`

---

## English Technical Handoff

### 1. Scope & Deliverables
This documentation-only Pull Request delivers full-depth 7-language `README.md` parity, Schema.org `SoftwareSourceCode` microdata, live `audit-engine` SVG badges, canonical `GEMINI.md` AI agent instructions, and bilingual task handoff documentation for `WORLD-OF-METARANG/ai-npc-engine` without altering any runtime source code:

1. `README.md` (`en-US`, LTR) — Full-depth 8-section enterprise README grounded in `AUDIT-v2026.12.19-R3`, featuring two `mermaid` diagrams (topology flowchart + `metarang.events.v1` sequence diagram), 4D governance taxonomy, core first-party symbol table (`163` indexed symbols), session API & microservices contract matrix, Docker Compose & test commands, runtime environment configuration matrix, `ci-actions@v2` 4-gate summary + active forensic findings (`SEC-NPC-01`..`SEC-NPC-06`, `PERF-NPC-01`..`02`, `DEBT-NPC-01`), `MR-NPC-01`..`06` roadmap, and all 5 Governance Vault links.
2. `docs/i18n/README.fa.md` (`fa-IR`, full-document RTL) — Complete native Persian translation (zero summarization).
3. `docs/i18n/README.ar.md` (`ar-SA`, full-document RTL) — Complete native Arabic translation (zero summarization).
4. `docs/i18n/README.ru.md` (`ru-RU`, LTR) — Complete native Russian translation (zero summarization).
5. `docs/i18n/README.zh.md` (`zh-CN`, LTR) — Complete native Simplified Chinese translation (zero summarization).
6. `docs/i18n/README.tr.md` (`tr-TR`, LTR) — Complete native Turkish translation (zero summarization).
7. `docs/i18n/README.ja.md` (`ja-JP`, LTR) — Complete native Japanese translation (zero summarization).
8. `GEMINI.md` — Verbatim copy of canonical `repo-topology/topology/agents-guides/ai-npc-engine.GEMINI.md`.
9. `docs/tasks/MR-README-03-WAVE3/README.md` — This bilingual (English + Persian) task handoff record.

### 2. Verified Ground-Truth Sources
- `audit-engine/catalog/ai-mcp-graph/ai-npc-engine/FORENSIC_DOSSIER.md`
- `audit-engine/catalog/ai-mcp-graph/ai-npc-engine/technical-analysis.json` (`schema_version: 2.3.0`)
- `repo-topology/topology/agents-guides/ai-npc-engine.GEMINI.md`

### 3. Local Verification Commands & Results
```bash
# Stdlib-compatible unit tests (zero external runtime deps, zero .pyc artifacts)
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest tests/test_config.py tests/test_contracts.py -v

# Full containerized test suite (requires Docker with numpy, prometheus_client, fastapi, django)
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test AgentAPI --settings=tests.django_settings
```
- **Local Verification Outcome:** All 4 stdlib unit tests in `tests/test_config.py` and `tests/test_contracts.py` passed (`OK`). Full test discovery (`tests/test_audio.py`, `tests/test_service_health.py`, `AgentAPI/tests/test_sessions.py`) requires third-party GPU/web runtime packages (`numpy`, `prometheus_client`, `fastapi`, `django`) provisioned in Docker/venv (`make test`).
- **Hygiene Checks:** Verified strict LF (`\n`) line endings, trailing newlines, zero `.pyc` creation, and zero inline SAST/secret-scanner suppression keywords across all 9 files.

---

<div dir="rtl" lang="fa-IR">

## مستند تحویل فنی فارسی (`MR-README-03-WAVE3`)

### ۱. محدوده و اقلام تحویلی
این درخواست ادغام (Pull Request) منحصراً مستندسازی و حاکمیتی است و بدون هیچ‌گونه تغییر در کدهای اجرایی مخزن `WORLD-OF-METARANG/ai-npc-engine`، مجموعه کامل مستندات ۷ زبانه `README.md` با میکرودیتای `Schema.org SoftwareSourceCode`، نشان‌های زنده `audit-engine`، راهنمای رسمی عامل هوش مصنوعی `GEMINI.md` و سند تحویل دوزبانه را مطابق خط پایه ممیزی **`AUDIT-v2026.12.19-R3`** (کامیت `d65cf3925e49a8708623a0b87eb704a528ff9e1d`) مستقر می‌کند:

1. `README.md` (`en-US`، چپ‌به‌راست) — مستند جامع ۸ بخشی شامل جدول طبقه‌بندی چهاربعدی حاکمیتی، دو نمودار `mermaid` (فلوچارت توپولوژی و نمودار توالی `metarang.events.v1`)، جدول نمادهای کلیدی (`163` نماد نمایه‌شده)، ماتریس قراردادهای API و میکروسرویس‌ها، دستورات Docker Compose و تست، ماتریس متغیرهای محیطی، یافته‌های فعال ممیزی (`SEC-NPC-01` تا `SEC-NPC-06`، `PERF-NPC-01` تا `02`، `DEBT-NPC-01`)، نقشه راه `MR-NPC-01` تا `06` و پیوند ۵ خزانه حاکمیتی.
2. `docs/i18n/README.fa.md` (`fa-IR`، راست‌به‌چپ کامل) — ترجمه کامل و اصیل فارسی بدون هیچ‌گونه خلاصه‌سازی.
3. `docs/i18n/README.ar.md` (`ar-SA`، راست‌به‌چپ کامل) — ترجمه کامل و اصیل عربی بدون هیچ‌گونه خلاصه‌سازی.
4. `docs/i18n/README.ru.md` (`ru-RU`، چپ‌به‌راست) — ترجمه کامل و اصیل روسی بدون خلاصه‌سازی.
5. `docs/i18n/README.zh.md` (`zh-CN`، چپ‌به‌راست) — ترجمه کامل و اصیل چینی ساده‌شده بدون خلاصه‌سازی.
6. `docs/i18n/README.tr.md` (`tr-TR`، چپ‌به‌راست) — ترجمه کامل و اصیل ترکی استانبولی بدون خلاصه‌سازی.
7. `docs/i18n/README.ja.md` (`ja-JP`، چپ‌به‌راست) — ترجمه کامل و اصیل ژاپنی بدون خلاصه‌سازی.
8. `GEMINI.md` — رونوشت دقیق و کلمه‌به‌کلمه از `repo-topology/topology/agents-guides/ai-npc-engine.GEMINI.md`.
9. `docs/tasks/MR-README-03-WAVE3/README.md` — سند تحویل دوزبانه (انگلیسی + فارسی) با ارجاع به اپیک مادر `task-hub#97` و زیر-ایشوی `ai-npc-engine#116`.

### ۲. راستی‌آزمایی محلی و بهداشت مخزن
- آزمون‌های واحد مبتنی بر کتابخانه استاندارد پایتون (`tests/test_config.py` و `tests/test_contracts.py`) با `PYTHONDONTWRITEBYTECODE=1` به طور کامل موفق بودند (۴ از ۴ تست `OK`). اجرای آزمون‌های وابسته به `numpy`، `prometheus_client`، `fastapi` و `django` نیازمند محیط کانتینری Docker (`make test`) یا محیط مجازی اختصاصی است.
- پایان خط تمام ۹ فایل به صورت قطعی `LF` بوده، هیچ فایل بایت‌کد `.pyc` جدیدی تولید نشده و هیچ کلیدواژه دورزدن اسکنر امنیتی در کل دیف وجود ندارد.

</div>
