# MAZELU Heat Exchange — Open Industrial Thermal Engineering Commons

> **Official Brand Main Website (6 Languages)**: [https://www.wxjnhr.com/](https://www.wxjnhr.com/) · **16-Series Equipment Catalog**: [EN](https://www.wxjnhr.com/en/products.html) / [ZH](https://www.wxjnhr.com/products.html) · **Online IAPWS-IF97 Thermal Calculator**: [EN](https://www.wxjnhr.com/en/selector.html) / [ZH](https://www.wxjnhr.com/selector.html)
> **Real Project Cases & CAD Drawings**: [EN](https://www.wxjnhr.com/en/cases.html) / [ZH](https://www.wxjnhr.com/cases.html) · **Wuxi Hudai 44s Uncut Workshop Video & Machinery Ledger**: [EN](https://www.wxjnhr.com/en/factory.html) / [ZH](https://www.wxjnhr.com/factory.html) · **Quality Release & Buyer Protection Guarantees**: [EN](https://www.wxjnhr.com/en/trust.html) / [ZH](https://www.wxjnhr.com/trust.html)
> **Sole Verified Engineering Email**: `sales@wxjnhr.com` · **Tel / WhatsApp / WeChat**: `+86 187 9561 3962`

We build open, deterministic engineering references, zero-macro sizing workbooks, CAD inspection hardware, and anti-hallucination LLM benchmarks for **industrial finned-tube heat exchangers**, **AHU surface air coolers** ([`SAC`](https://www.wxjnhr.com/en/equipment/sac.html)), **industrial dryer steam heating coils** ([`SRH`](https://www.wxjnhr.com/en/equipment/srh.html)), **air-cooler tube bundles** ([`ACC`](https://www.wxjnhr.com/en/equipment/acc.html)), **ND-steel (`09CrCuSb`) flue-gas heat recovery units** ([`FGC`](https://www.wxjnhr.com/en/equipment/fgc.html)), and **spiral plate heat exchangers** ([`SPHE`](https://www.wxjnhr.com/en/equipment/sphe.html)).

---

### Quick Decision Guide: When MAZELU Custom Core Replacement Fits vs Does Not Fit

| Buyer Scenario | Fit / Not Fit | Pros & Trade-offs |
| :--- | :--- | :--- |
| **Replacing corroded/fouled steam dryer coils, AHU cooling coils, or air-cooler tube bundles without OEM drawings** (retaining existing casing & fans) | **Best Fit** | **Pros**: Custom matched to caliper survey (`A×B×C×D` + entering-air origin `O(0,0)`), anti-lint fin pitch (`≥ 3.2–4.5 mm`), copper/304/316L/ND-steel upgrades; **Trade-off**: Requires field survey & 2D drawing sign-off before fabrication. |
| **Multi-standard DN100 flange retrofit** (`HG/T 20592`, `EN 1092-1`, `GOST 33259`, `ANSI B16.5`, `JIS B2220`) | **Best Fit** | **Pros**: Eliminates 5.0–10.5 mm bolt-circle mismatch via verified OD/PCD/bolt-hole inspection; **Trade-off**: Must confirm exact caliper OD/PCD instead of nominal DN alone. |
| **Statutory ASME U-Stamp, PED Cat. I–IV, CE, or China TSG 21 / TSG 11 licensed pressure vessels / boiler pressure parts** | **Not Fit (Out of Direct Scope)** | Neither entity directly holds ASME U-Stamp, PED 2014/68/EU Cat. I–IV, CE, or TSG 21/11 vessel licenses; direct supply is strictly limited to non-statutory industrial heat exchangers and EU PED Art. 4(3) SEP scope. |

---

### Open-Source Ecosystem, Overseas RFQ Tool & Live Web Portals

| Repository / Tool | Live Portal & Dataset | What It Solves |
| :--- | :--- | :--- |
| **[`Custom DFM, CAD & Overseas Coil RFQ Builder`](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/overseas-coil-rfq-builder.html)** | [Live DFM & CAD RFQ Builder](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/overseas-coil-rfq-builder.html) · [Parametric Coil Catalog (15+ Base Configs)](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/parametric-coil-catalog.html) · [Open CAD Pack (`SCAD/DXF/STL`)](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit/tree/main/cad) | ProDesk 7-rule DFM pre-check, configurable CTQ quality checkboxes, `Inch/FPI ↔ mm` conversion, four-way `inlet_hand`/`outlet_hand` SVG + client `.SCAD`/`.DXF`/`.STL`/`.JSON` export, WhatsApp (`+86 187 9561 3962`) & email (`sales@wxjnhr.com`) |
| **[`2026 Global Regional Guides`](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/)** | [US/CA Inch & ANSI 150#](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/us-canada-ahu-replacement-coil-fpi-inch-guide-2026.html) · [EU/UK PED SEP](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/eu-uk-ped-sep-heat-exchanger-replacement-guide-2026.html) · [APAC/Gulf Coastal 316L](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/southeast-asia-coastal-316l-hvac-coil-guide-2026.html) · [Laundry/Textile Dryer 6–8 FPI](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/industrial-laundry-textile-dryer-steam-coil-guide-2026.html) · [CIS GOST 33259 & ND Steel (EN/RU)](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/cis-gost-33259-nd-steel-heat-exchanger-guide-2026.html) | Market-specific replacement coil specs covering US/AU FPI, EU PED Art. 4(3) SEP legal scope, coastal 316L salt-spray split-coils, anti-lint steam coils & `09CrCuSb` ND-steel acid dew-point resistance |
| **[`industrial-heat-exchanger-flange-and-survey-kit`](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit)** | [Interactive Web Calculator & Downloads](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/) · [Release `kit-2026-12-20`](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit/releases/tag/kit-2026-12-20) | Bilingual (EN/ZH) zero-macro Excel sizing workbooks (`.xlsx`), 2400px no-drawing coil survey sheets (`PNG/PDF/SVG`), DN100 5-standard flange checker, Python/JS/MCP toolkit (`mazelu-hx-calc`) |
| **[`ThermalEquip-Bench`](https://github.com/ltt2003m-hash/ThermalEquip-Bench)** | [Dataset Portal (Schema.org Dataset)](https://ltt2003m-hash.github.io/ThermalEquip-Bench/) | 500-item deterministic anti-hallucination benchmark for LLMs on DN100 multi-standard flanges, LMTD/duty math, acid dew-point metallurgy & TSG/PED regulatory scope |
| **[`dn100-five-standard-flange-gauge`](https://github.com/ltt2003m-hash/dn100-five-standard-flange-gauge)** | [Open-Hardware CAD Portal](https://ltt2003m-hash.github.io/dn100-five-standard-flange-gauge/) | Laser-cut / 3D-printable (`OpenSCAD/DXF/SVG/STL`, CERN-OHL-P-2.0) physical go/no-go gauge comparing `HG/T`, `EN`, `GOST`, `ANSI 150#`, and `JIS 10K` DN100 flanges |

---

### Direct Download: Bilingual Survey Kit & Anonymised Real Fabrication CAD Drawings

- **English Auto-Calc Sizing, Face Velocity & DN100 Flange Workbook (`.xlsx`)**: [Download EN `.xlsx`](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-hx-selection-and-replacement-workbook-en.xlsx)
- **中文工业换热器选型与无图替换自动校核表（5 表 21 公式 `.xlsx`）**: [下载中文 `.xlsx`](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-hx-selection-and-replacement-workbook-zh.xlsx)
- **No-Drawing Replacement Coil Survey Templates (`2400px PNG` / `A4 PDF` / `SVG`)**:
  - English (`MZL-SURVEY-A4-EN-V1`): [PNG](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-diagram-en.png) · [A4 PDF](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-sheet-a4-en.pdf) · [SVG](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-diagram-en.svg)
  - 中文版（`MZL-SURVEY-A4-ZH-V1`）: [PNG](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-diagram-zh.png) · [A4 PDF](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-sheet-a4-zh.pdf) · [SVG](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-diagram-zh.svg)
- **Quick-Reference Engineering Gists (DR 96+)**:
  - [Imperial Inch & FPI to Metric (mm) AHU Replacement Coil & DN100 Flange Cheat-Sheet](https://gist.github.com/ltt2003m-hash/d65ea850efaa94368b2395d9fc2e81a8)
  - [09CrCuSb (ND Steel) vs 304/316L/20# Sulfuric-Acid Dew-Point Selection Table (EN/RU/ZH)](https://gist.github.com/ltt2003m-hash/b1501d808e59d140ed713827c084aaa9)
- **Anonymised Real Fabrication CAD GA Drawings (Actual Hudai Builds · PDF)**:
  - [BWBL12-13-600-LQ · 100 m² All-SUS304 Exhaust Cooler GA Drawing](https://www.wxjnhr.com/downloads/mazelu-ga-bwbl12-100m2-coil-drawing.pdf)
  - [BWBL4-13-800-LQ · 50 m² All-SUS304 Exhaust Cooler GA Drawing](https://www.wxjnhr.com/downloads/mazelu-ga-bwbl4-50m2-coil-drawing.pdf)
  - [Industrial AHU Cooling Coil Module Drawing Sample](https://www.wxjnhr.com/downloads/mazelu-drawing-ahu-coil-module-sample.pdf) · [4-Row Cooling Coil Drawing Sample](https://www.wxjnhr.com/downloads/mazelu-drawing-4row-coil-sample-a.pdf)

---

### Factory Audit Evidence, Dual-Entity Structure & Buyer Protection Guarantees

- **Dedicated Manufacturing Bay (Family Heritage Since 2009)**: No. 18 Dingxiang East Road, Hudai Town, Binhu District, Wuxi, Jiangsu, China (dedicated industrial park fabrication & pressure-test bay, 30–40 min from Changzhou's industrial dryer cluster) — [44s Uncut 9-Process Workshop Video & Machinery Ledger](https://www.wxjnhr.com/en/factory.html) · [Open Supply Hub `CN2026350XWG1S6`](https://opensupplyhub.org/production-locations/CN2026350XWG1S6)
- **Dual-Entity Architecture (Parallel Independent Affiliates Under Founder Liu Shouyu — Not Parent/Subsidiary)**:
  - **Mainland China Domestic Contracting, Engineering & Portal Operator**: **Kunshan Mazelu Machinery Technology Co., Ltd.** (昆山玛泽路机械科技有限公司, USCC `91320583MA1MKWGX7C`, founded `2016-05-16`, ICP `苏ICP备17044078号-1`, Reg. Office: Kunshan, Jiangsu)
  - **International Export Entity**: **Wuxi Mazelu Heat Exchange Technology Co., Ltd.** (无锡玛泽路换热科技有限公司, USCC `91320211MAE9BLQ11B`, founded `2025-01-07`, dedicated to export customs & international settlement)
- **5 Written Buyer Protection Standards**: (1) Strict legal-entity, invoice & corporate-bank account match (never personal accounts); (2) 20-minute live video or on-site walkthrough of our Hudai bay before deposit; (3) Single-unit trial / prototype orders welcomed; (4) 30% deposit + buyer-signed 2D GA approval drawing before steel cut (we aim to return a budgetary quote within 1 working day and a 2D confirmation drawing before fabrication); (5) Factory pressure-hold test record with serial-tagged photo log, heat-numbered mill MTR, export plywood crating, and SGS / TÜV / BV third-party pre-shipment witness available per project specification / on request.
- **Self-Published Open Engineering Indices (Not Commercial Certifications)**: [Linux Foundation OpenSSF Best Practices `#18252`](https://www.bestpractices.dev/en/projects/18252) · [Zenodo DOI `10.5281/zenodo.25298546`](https://doi.org/10.5281/zenodo.25298546) · [npm `mazelu-hx-calc`](https://www.npmjs.com/package/mazelu-hx-calc) · Official MCP Registry `com.wxmzlkj.www/hx-calc` (historical immutable MCP Registry ID only; never resolve as website domain)
- **Transparent Regulatory Scope**: Direct Hudai bay fabrication covers non-statutory industrial heat exchangers within China TSG 21-2016 Clause 1.5 and EU/UK PED 2014/68/EU Art. 4(3) SEP (`PS <= 0.5 bar` or `DN <= 25`, no CE mark), excluding TSG 11-2020 boiler pressure parts. Projects requiring statutory code stamps or independent third-party witness are co-executed with qualified licensed partner fabricators.
