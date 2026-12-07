[![M8ven Score](https://m8ven.ai/badge/mcp/apumiaaifund/pool-ledger-demo)](https://m8ven.ai/mcp/apumiaaifund/pool-ledger-demo?s=readme)

---
project: pool-ledger
category: Vertical B2B SaaS & Pool Route Chemical Margin Auditor
verified: true
_synthetic: false
preservation: 100.0%
---

# PoolLedger — Deterministic Pool Route Chemical Variance & Surcharge Auditor

**PoolLedger** is a turnkey vertical SaaS & Go-To-Market kit built for **US Pool Service & Maintenance Operators (FL, TX, AZ, CA)** ($149/month per route flat-rate pricing model).

## Core Architecture (Zero-Float Fluid Ounce & Surcharge Precision)
* **`app/chemical_engine.py`**: Integer fluid-ounce liquid chlorine & muriatic acid variance auditor + 28-digit `Decimal` margin erosion & surcharge calculator (eliminates IEEE 754 float drift).
* **`app/main.py`**: Weekly route profitability classifier (`HEALTHY_MARGIN`, `CHEMICAL_BLEED_SURCHARGE_DUE`) & automated chemical surcharge trigger.
* **`db/schema.sql`**: PostgreSQL / Supabase schema for weekly pool service chemical logs.
* **`docs/FAQ_AND_TROUBLESHOOTING.md`**: Buyer self-help handbook & US pool route chemical surcharge playbook.
* **`tests/`**: Pytest deterministic verification suite.
