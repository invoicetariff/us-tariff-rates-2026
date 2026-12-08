# US Tariff Rates 2026 — Stacked Rate Dataset (Section 301 / 232 / IEEPA / Fees)

Machine-readable snapshot of the non-MFN layers of United States import tariffs for 2026: China and Global Section 301 programs, Section 232 measures, Section 338, the historical IEEPA layer, and the FY2027 MPF/HMF fee table. Every rate line carries its legal basis and a source link.

**Live calculator: https://invoicetariff.com** (free, no sign-up)

## What's inside

`ruleset-seed.json` — version **0.3.5**, as of **2026-11-25**:

| Layer | Contents |
|---|---|
| `china301` | 23 China Section 301 lines (Lists 2–4A + the 2026 four-year-review additions, e.g. lithium batteries 85076000 @ 25%) with legal basis |
| `china301Exclusions` | exclusion windows with expiry dates |
| `global301` | the 2026 Global Section 301 program (effective 2026-07-24): 60 country tiers (China tier = 12.5%) + 39 HTS-prefix exclusions |
| `section232` | 8 measures, e.g. steel/aluminium articles @ 50% (from 2025-06-04) |
| `section338` | 3 Section 338 lines |
| `ieepaHistorical` | IEEPA fentanyl tariff (10%), terminated by the 2026-02-24 Supreme Court ruling — kept for audit trail |
| `fees` | FY2027 fee table (from 2026-10-01): MPF 0.3464% (min $34.58 / max $670.86), HMF 0.125%, informal entry tiers |
| `mfn` | curated MFN reference rows (484 high-frequency 8-digit codes) for context |
| `changelog` pointers | machine-readable rule-change feed: [changelog.json](https://github.com/invoicetariff/invoicetariff/blob/main/data/changelog.json) |

## Quick look (Python)

```python
import json
rs = json.load(open("ruleset-seed.json"))

# 1. find the stacked layers for an HTS code
hts = "61091000"  # cotton T-shirts
mfn  = next(r for r in rs["mfn"] if r["hts8"] == hts)
c301 = [r for r in rs["china301"] if r["hts8"] == hts]
print(mfn["general"], "MFN;", [f'{c["list"]} {c["rate"]}%' for c in c301], "Section 301")

# 2. country tier of the 2026 global program
tier = next(t for t in rs["global301"]["tiers"] if t["country"] == "CN")
print(tier["rate"], "% global 301 (", tier["legalBasis"], ")")

# 3. FY2027 fees
mpf = next(f for f in rs["fees"] if f["fiscalYear"] == 2027)
print(mpf["mpfRate"], "% MPF, min", mpf["mpfMin"], "max", mpf["mpfMax"])
```

## Quality & provenance

- MFN rows: USITC Harmonized Tariff Schedule (official `general` column).
- ⚠️ v0.3.5 status: the MFN codes, China Section 301 lines, Global 301 tiers, and the FY2026/FY2027 fee tables are source-verified per their dated annotations (2026-11-25 line-by-line review against USITC HTS 2026 Revision 23 + Federal Register). Still annotated: 4 MFN codes that only carry 10-digit subrows (`sample`), the chapter-level Section 232/338 scopes (`unverifiedScope`), and the informal-entry fee tiers — estimates, not certified customs values. `meta.nextHardDates` tracks pending dates (China truce review on 2027-01-10; the 178 China 301 exclusions and the port-fee suspension were extended through 2027-01-09 via the Federal Register).
- Part of [invoicetariff](https://github.com/invoicetariff/invoicetariff) — the stacked-rate engine behind https://invoicetariff.com/tariff-calculator and the [Tariff Change Radar](https://invoicetariff.com/radar).
- CSV extracts (CC BY 4.0) & citation guide: https://invoicetariff.com/en/tariff-data
- Updated monthly.

## License

MIT. Rates originate from US government publications (USTR, CBP, Federal Register, USITC) and keep per-line source references in the data.
