# Alex Kaper

MIS graduate (University of Montana, May 2026) building backend web systems and applied statistical/ML software in Python, Flask, PostgreSQL, and TypeScript.

---

## Core Timbersports Software Ecosystem

Three active repositories form a single modular stack built for real competitive woodchopping events (originating from my archived Fall 2025 coursework prototype, [`BMIS-365-Fall-2025-Project`](https://github.com/SquirmyWormy275/BMIS-365-Fall-2025-Project)):

```mermaid
flowchart LR
  SM["STRATHMARK<br/>Prediction & Handicap Engine<br/>(Python · V2 Core + V3 Exp)"]
  MP["Missoula-Pro-Am-Manager<br/>Tournament Web Platform<br/>(Flask · PostgreSQL · CI/Recovery)"]
  SX["STRATHEX<br/>Offline Judge CLI<br/>(Python · Excel/SQLite)"]
  BM["BMIS-365-Fall-2025-Project<br/>(Archived Fall 2025 Prototype)"]

  BM -.->|evolved into| SM
  SM -->|shadow contract & marks| MP
  SM -->|in-process / HTTP| SX
```

| Repository | Role | Stack & Highlights |
| --- | --- | --- |
| [**`STRATHMARK`**](https://github.com/SquirmyWormy275/STRATHMARK) | Core prediction & handicap engine | Causal time-split Huber-Ridge + empirical Bayes + conformal intervals (V2 production core), CRN joint mark optimizer, experimental V3 adaptive ensemble, PyPI packaging & Postgres/Python CI |
| [**`Missoula-Pro-Am-Manager`**](https://github.com/SquirmyWormy275/Missoula-Pro-Am-Manager) | Tournament operations web platform | Flask + PostgreSQL multi-constraint scheduling (equipment-sharing conflict graphs, ability groups, flights, birling brackets, payouts), HMAC offline score replay, `FOR UPDATE SKIP LOCKED` shadow outbox, `age`-encrypted DB backups, crash-window recovery drills |
| [**`STRATHEX`**](https://github.com/SquirmyWormy275/STRATHEX) | Offline judge-facing tournament CLI | Offline-first Excel/SQLite judge workflow, competition-scoped V2/V3 engine routing, atomic workbook & state persistence |

---

## Selected Other Repositories

- [**`STRATHVISION`**](https://github.com/SquirmyWormy275/STRATHVISION) — Local-first Flutter/Dart + ONNX dual-video athletic technique analysis tool.
- [**`KYTHEREX-demo-app`**](https://github.com/SquirmyWormy275/KYTHEREX-demo-app) — Offline-capable PWA demo for Montana/Idaho timber procurement haul, moisture-gap, and bid analysis.
- [**`strathex-switchyard`**](https://github.com/SquirmyWormy275/strathex-switchyard) — Pre-hardware TypeScript + QMK safety control plane and 176-chord Raw-HID simulator for a proposed Model F Labs B122 operator keyboard.
- [**`SABLEHARBOR`**](https://github.com/SquirmyWormy275/SABLEHARBOR) — Synthetic multi-business enterprise simulator with deterministic replay and Gymnasium/audit evaluation environments.
- [**`apple1`**](https://github.com/SquirmyWormy275/apple1) — Apple-1 / Replica 1 Plus preservation archive and deterministic `py65` 6502 harness.

---

## Core Tools
`Python` · `Flask` · `FastAPI` · `PostgreSQL` · `SQLite` · `SQLAlchemy` · `Alembic` · `scikit-learn` · `NumPy / pandas` · `TypeScript` · `GitHub Actions` · `Docker` · `Linux`
