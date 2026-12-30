# Alex Kaper

IT Attestation & Assurance @ BDO USA (San Jose) — building deterministic SOC/ITGC verification systems, tamper-evident audit pipelines, and applied Python/PostgreSQL software.

---

## GRC, Attestation & Audit Systems

| Repository | Role | Controls, Evidence & Verification Highlights |
| --- | --- | --- |
| [**`SABLEHARBOR`**](https://github.com/akaper275/SABLEHARBOR) | Deterministic enterprise & SOC 1 / SOC 2 evaluation simulator | Synthetic seven-business archive with role restrictions, dated evidence, integer-cent double-entry ledgers, SHA-256 hash-chained replay verification, and `sable-tpa` third-party auditor examination suites |
| [**`GRC-Assurance-Specs`**](https://github.com/akaper275/GRC-Assurance-Specs) | Clean-room AI audit & GRC assurance specifications | Organization-neutral regulatory design specs (FRC, PCAOB, IAASB, AICPA, IESBA, IIA), firm audit guidance index (IPE reliability, ICFR, SOC review), bibliographic `source.schema.json`, and 11 domain `evidence-requests.csv` / `test-plan.csv` packs (SOC 2, ISO 27001/42001, NIST, PCI, HIPAA, C5, Agentic AI) |
| [**`Missoula-Pro-Am-Manager`**](https://github.com/akaper275/Missoula-Pro-Am-Manager) *(ITGC & Audit Controls)* | Production Flask + PostgreSQL access, logging & recovery controls | Append-only `audit_logs` (ORM + DB mutation triggers, `ProxyFix`-validated client IP persistence), claim-commit-send-update `SKIP LOCKED` shadow outbox with lease tracking, tournament-scoped RBAC, CSP nonces, `age`-encrypted DB backups, and crash-window recovery drills |

---

## Core Timbersports Software Ecosystem

Three active repositories form a single modular stack built for real competitive woodchopping events (originating from my archived Fall 2025 coursework prototype, [`BMIS-365-Fall-2025-Project`](https://github.com/akaper275/BMIS-365-Fall-2025-Project)):

```mermaid
flowchart LR
  SM["STRATHMARK<br/>Prediction & Handicap Engine<br/>(Python · V2 Core)"]
  MP["Missoula-Pro-Am-Manager<br/>Tournament Web Platform<br/>(Flask · PostgreSQL · CI/Recovery)"]
  SX["STRATHEX<br/>Offline Judge CLI<br/>(Python · Excel/SQLite)"]
  BM["BMIS-365-Fall-2025-Project<br/>(Archived Fall 2025 Prototype)"]

  BM -.->|evolved into| SM
  SM -->|shadow contract & marks| MP
  SM -->|in-process / HTTP| SX
```

| Repository | Role | Stack & Highlights |
| --- | --- | --- |
| [**`STRATHMARK`**](https://github.com/akaper275/STRATHMARK) | Core prediction & handicap engine | Causal time-split Huber-Ridge + empirical Bayes + conformal intervals (V2 production core), CRN joint mark optimizer, PyPI packaging, and Postgres/Python CI |
| [**`Missoula-Pro-Am-Manager`**](https://github.com/akaper275/Missoula-Pro-Am-Manager) | Tournament operations web platform | Flask + PostgreSQL multi-constraint scheduling (equipment-sharing conflict graphs, ability groups, flights, birling brackets, payouts), tournament-scoped staff RBAC, immutable `audit_logs`, `SKIP LOCKED` shadow outbox, and `age`-encrypted backups |
| [**`STRATHEX`**](https://github.com/akaper275/STRATHEX) | Offline judge-facing tournament CLI | Offline-first Excel/SQLite judge workflow, competition-scoped engine routing, atomic workbook & state persistence, `ruff` + `mypy` CI |

---

## Selected Other Repositories

- [**`KYTHEREX-demo-app`**](https://github.com/akaper275/KYTHEREX-demo-app) — Offline-capable PWA demo for Montana/Idaho timber procurement haul, moisture-gap, and bid analysis ([live demo](https://akaper275.github.io/KYTHEREX-demo-app/)).
- [**`STRATHVISION`**](https://github.com/akaper275/STRATHVISION) — Local-first Flutter/Dart + ONNX dual-video athletic technique analysis tool.
- [**`apple1`**](https://github.com/akaper275/apple1) — Apple-1 / Replica 1 Plus preservation archive and deterministic `py65` 6502 harness.

---

## Core Tools
`Python` · `Flask` · `PostgreSQL` · `SQLite` · `SQLAlchemy` · `Alembic` · `scikit-learn` · `NumPy / pandas` · `Dart / Flutter` · `JavaScript / PWA` · `GitHub Actions` · `Linux`
