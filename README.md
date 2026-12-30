# Global De Minimis, US Section 321 Repeal & EU €3+€2 Tariff Dataset (2026–2028)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Interactive Explorer](https://img.shields.io/badge/Interactive-DutyMeter.com-0f172a.svg)](https://dutymeter.com/de-minimis-thresholds-2026/)

An open, machine-readable statutory reference dataset tracking **2026–2028 cross-border customs duty, VAT/GST, and de minimis rules across 32 destination markets** (United States, all 27 EU member states, United Kingdom, Japan, Canada, and Australia), maintained by **[DutyMeter](https://dutymeter.com/)**.

## Included Files

| File | Format | Contents |
| :--- | :--- | :--- |
| `de-minimis-32-markets-2027.csv` | CSV | Flat research table of 32 markets: valuation method (FOB vs CIF), VAT/GST rate, duty & tax thresholds, EU €3/HS-line & €2/€0.50 UHF fees, carrier DAP disbursement defaults. |
| `de-minimis-32-markets-2027.json` | JSON | Complete nested statutory threshold & rule-date metadata for all 32 markets. |
| `margin-shock-index-50-skus-2027.csv` | CSV | 50 common cross-border e-commerce SKUs (apparel, footwear, electronics, cosmetics, watches) modeling US Section 321 repeal + Section 301 + MPF and EU €3+€2 UHF margin deltas. |
| `tariff-rules-2026-2028.json` | JSON | Full deterministic tariff matrix (MFN brackets, US MPF FY2027, EU 2026–2028 phase dates, UK £135, Japan 60% personal-import & mandatory knitwear/leather exclusions, Canada CUSMA, Australia AUD 1,000 GST). |
| `hs-codes-compact-2027.json` | JSON | Compact 6-digit HS reference lookup mapped to destination duty categories. |
| `datapackage.json` / `CITATION.cff` | JSON / YAML | Frictionless Data & GitHub/academic citation metadata. |
| `.zenodo.json` | JSON | Zenodo GitHub integration metadata (`upload_type: dataset`, `cc-by-4.0`, `related_identifiers`) for instant DOI minting on release. |
| `dataset-metadata.json` | JSON | Kaggle Datasets metadata ready for `kaggle datasets create` or drag-and-drop web upload. |
| `HF_DATASET_CARD.md` | Markdown + YAML | HuggingFace Hub Dataset Card with YAML frontmatter & explicit CSV `configs` for Dataset Viewer compatibility. |

## Key 2026–2028 Regulatory Milestones Covered

- **United States (Section 321 / $800 De Minimis):** China/HK termination (May 2, 2025, EO 14256), global suspension (Aug 29, 2025, EO 14324), indefinite CBP IFR extension (Jun 24, 2026), postal transition (Jan 20, 2027), and permanent statutory repeal (Jul 1, 2027), plus FY2027 CBP MPF ($2.77 automated informal / $7.61 postal or manual / $34.58–$670.86 formal).
- **European Union (€150 Exemption Removal):** Enacted €3.00 interim flat customs duty per distinct 6-digit HS subheading effective **Jul 1, 2026**, enacted €2.00 Union Handling Fee effective **Nov 1, 2026** ([Reg. (EU) 2026/2108](https://eur-lex.europa.eu/eli/reg/2026/2108/oj) Art. 20 & [Delegated Reg. (EU) 2026/2152](https://eur-lex.europa.eu/eli/reg_del/2026/2152/oj), TARIC Y126; €0.50 EU-warehouse benchmark), and **Jul 1, 2028** EU Customs Data Hub transition to full TARIC ad valorem duty.
- **Japan (¥10,000 & 60% Rule):** Personal-use 60% retail valuation (exempt up to ¥16,666) vs commercial 100% CIF, mandatory knitwear (HS 61) and leather/footwear (HS 4202/64) exclusions, and 2-step JCT truncation.
- **United Kingdom, Canada & Australia:** UK £135 VAT-at-checkout & duty threshold, Canada CAD 40/150 CUSMA courier thresholds, Australia AUD 1,000 duty exemption with 10% GST.

## Interactive Calculators & Live Endpoints

- Interactive Landed Cost Workbench: https://dutymeter.com/
- Remote MCP Server (Streamable HTTP, $0 Auth): https://mcp.dutymeter.com/mcp
- EU €3 Flat Duty + €2 UHF & IOSS Comparator: https://dutymeter.com/ioss-calculator/
- US Section 321 Repeal & MPF Calculator: https://dutymeter.com/us-section-321-calculator/
- 32-Market De Minimis Explorer: https://dutymeter.com/de-minimis-thresholds-2026/
- Live CORS-enabled JSON feeds: `https://dutymeter.com/data/de-minimis-32-markets.json`, `https://dutymeter.com/data/fx-latest.json`

## Citation & License

Licensed under **CC-BY-4.0**. Attribution: `DutyMeter (https://dutymeter.com/)`.

> **Disclaimer:** Planning and research estimates only — not legal or licensed customs brokerage advice. Always verify binding rulings (CBP CROSS, EU TARIC, Japan NACCS) before commercial filing.
