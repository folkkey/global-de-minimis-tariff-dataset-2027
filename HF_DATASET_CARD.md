---
pretty_name: "Global De Minimis, US Section 321 Repeal & EU €3+€2 Tariff Dataset (2026–2028)"
license: cc-by-4.0
language:
  - en
task_categories:
  - tabular-regression
  - tabular-classification
  - text-retrieval
tags:
  - ecommerce
  - international-trade
  - customs
  - tariffs
  - de-minimis
  - eu-ioss
  - section-321
  - hs-codes
  - vat
  - landed-cost
  - supply-chain
size_categories:
  - n<1K
source_datasets:
  - original
configs:
  - config_name: de_minimis_32_markets
    default: true
    data_files:
      - split: train
        path: de-minimis-32-markets-2027.csv
  - config_name: margin_shock_50_skus
    data_files:
      - split: train
        path: margin-shock-index-50-skus-2027.csv
---

# Global De Minimis, US Section 321 Repeal & EU €3+€2 Tariff Dataset (2026–2028)

Maintained by **[DutyMeter](https://dutymeter.com/)** under **CC-BY-4.0**.

This dataset provides machine-readable statutory customs duty, VAT/GST, and de minimis rules across **32 cross-border e-commerce markets** (United States, all 27 EU member states, United Kingdom, Japan, Canada, and Australia) alongside a **50-SKU Margin Shock Index** modeling 2026–2028 regulatory transitions.

## Dataset Configs (HuggingFace Dataset Viewer Ready)

| Config Name | File | Rows | Description |
| :--- | :--- | ---: | :--- |
| `de_minimis_32_markets` *(default)* | `de-minimis-32-markets-2027.csv` | 32 | 32-market customs valuation basis (FOB/CIF), standard VAT/GST/JCT rates, duty & tax de minimis thresholds, EU €3/HS + €2/€0.50 UHF fees, and carrier DAP fee defaults. |
| `margin_shock_50_skus` | `margin-shock-index-50-skus-2027.csv` | 50 | 50 common e-commerce SKUs (HS6) with sample FOB values, US MFN + Sec 301 rates, post-Section 321 US landed-cost delta (USD), EU €3+€2 delta (EUR), and Risk Tier. |

Additional structured JSON artifacts included in this repository:
- `de-minimis-32-markets-2027.json` — Nested statutory metadata and milestone dates for all 32 markets.
- `tariff-rules-2026-2028.json` — Deterministic tariff brackets, FY2027 US MPF rules, EU 2026–2028 reform timeline, Japan 60% personal-import & mandatory HS 61/4202/64 exclusions.
- `hs-codes-compact-2027.json` — Compact 6-digit HS reference lookup mapped to destination duty categories.

## Quick Start (`datasets`)

```python
from datasets import load_dataset

# Load the 32-market de minimis & customs threshold table
markets = load_dataset("folkkey/global-de-minimis-tariff-2026-2028", "de_minimis_32_markets", split="train")

# Load the 50-SKU 2026-2028 cross-border margin shock benchmark
shock = load_dataset("folkkey/global-de-minimis-tariff-2026-2028", "margin_shock_50_skus", split="train")
```

## Key 2026–2028 Regulatory Milestones Covered

- **United States (Section 321 / $800 De Minimis):** China/HK termination (May 2, 2025, EO 14256), global suspension (Aug 29, 2025, EO 14324), indefinite CBP IFR extension (Jun 24, 2026), postal transition (Jan 20, 2027), and permanent statutory repeal (Jul 1, 2027), plus FY2027 CBP MPF ($2.77 automated informal / $7.61 postal or manual / $34.58–$670.86 formal).
- **European Union (€150 Exemption Removal):** Enacted €3.00 interim flat customs duty per distinct 6-digit HS subheading effective **Jul 1, 2026**, enacted €2.00 Union Handling Fee effective **Nov 1, 2026** ([Reg. (EU) 2026/2108](https://eur-lex.europa.eu/eli/reg/2026/2108/oj) Art. 20 & [Delegated Reg. (EU) 2026/2152](https://eur-lex.europa.eu/eli/reg_del/2026/2152/oj), TARIC Y126; €0.50 EU-warehouse benchmark), and **Jul 1, 2028** EU Customs Data Hub transition to full TARIC ad valorem duty.
- **Japan (¥10,000 & 60% Rule):** Personal-use 60% retail valuation (exempt up to ¥16,666) vs commercial 100% CIF, mandatory knitwear (HS 61) and leather/footwear (HS 4202/64) exclusions, and 2-step JCT truncation.
- **United Kingdom, Canada & Australia:** UK £135 VAT-at-checkout & duty split, Canada CIRO/CUSMA CAD 20/40/150 tiers, Australia AUD 1,000 duty exemption with 10% GST.

## Interactive Tools & Live Feeds

- 32-Market De Minimis Explorer: https://dutymeter.com/de-minimis-thresholds-2026/
- EU €3+€2 IOSS Calculator: https://dutymeter.com/ioss-calculator/
- US Section 321 Repeal & MPF Calculator: https://dutymeter.com/us-section-321-calculator/
- Live JSON Feeds (CORS enabled): `https://dutymeter.com/data/de-minimis-32-markets.json`

## Citation

```bibtex
@dataset{dutymeter_global_de_minimis_2027,
  author       = {Nguyen, Duong and {DutyMeter}},
  title        = {Global De Minimis, US Section 321 Repeal & EU €3+€2 Tariff Reference Dataset (2026–2028)},
  year         = {2026},
  version      = {2027.1.2},
  publisher    = {DutyMeter},
  url          = {https://dutymeter.com/de-minimis-thresholds-2026/}
}
```

## Disclaimer

Planning and research reference data only — not legal or licensed customs brokerage advice. Always verify binding rulings (CBP CROSS, EU TARIC, Japan NACCS, HMRC) prior to commercial customs declarations.
