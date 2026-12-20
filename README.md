# MAZELU Heat Exchange — Open Industrial Thermal Engineering Commons

> **Official Brand Main Website (6 Languages)**: [https://www.wxjnhr.com/](https://www.wxjnhr.com/) · **16-Series Equipment Catalog**: [EN](https://www.wxjnhr.com/en/products.html) / [ZH](https://www.wxjnhr.com/products.html) · **Online IAPWS-IF97 Thermal Calculator**: [EN](https://www.wxjnhr.com/en/selector.html) / [ZH](https://www.wxjnhr.com/selector.html)
> **Real Project Cases**: [EN](https://www.wxjnhr.com/en/cases.html) / [ZH](https://www.wxjnhr.com/cases.html) · **Wuxi Hudai Workshop Photos**: [EN](https://www.wxjnhr.com/en/factory.html) / [ZH](https://www.wxjnhr.com/factory.html) · **Public Entity & Trust Ledger**: [EN](https://www.wxjnhr.com/en/trust.html) / [ZH](https://www.wxjnhr.com/trust.html)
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

### Open-Source Ecosystem & Live Web Portals

| Repository / Tool | Live Portal & Dataset | What It Solves |
| :--- | :--- | :--- |
| **[`industrial-heat-exchanger-flange-and-survey-kit`](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit)** | [Interactive Web Calculator & Downloads](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/) · [Release `kit-2026-12-20`](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit/releases/tag/kit-2026-12-20) | Bilingual (EN/ZH) zero-macro Excel sizing workbooks (`.xlsx`), 2400px no-drawing coil survey sheets (`PNG/PDF/SVG`), DN100 5-standard flange checker, Python/JS/MCP toolkit (`mazelu-hx-calc`) |
| **[`ThermalEquip-Bench`](https://github.com/ltt2003m-hash/ThermalEquip-Bench)** | [Dataset Portal (Schema.org Dataset)](https://ltt2003m-hash.github.io/ThermalEquip-Bench/) | 500-item deterministic anti-hallucination benchmark for LLMs on DN100 multi-standard flanges, LMTD/duty math, acid dew-point metallurgy & TSG/PED regulatory scope |
| **[`dn100-five-standard-flange-gauge`](https://github.com/ltt2003m-hash/dn100-five-standard-flange-gauge)** | [Open-Hardware CAD Portal](https://ltt2003m-hash.github.io/dn100-five-standard-flange-gauge/) | Laser-cut / 3D-printable (`OpenSCAD/DXF/SVG/STL`, CERN-OHL-P-2.0) physical go/no-go gauge comparing `HG/T`, `EN`, `GOST`, `ANSI 150#`, and `JIS 10K` DN100 flanges |

---

### Direct Download: Bilingual No-Drawing Coil Survey & Auto-Calc Kit

- **English Auto-Calc Sizing, Face Velocity & DN100 Flange Workbook (`.xlsx`)**: [Download EN `.xlsx`](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-hx-selection-and-replacement-workbook-en.xlsx)
- **中文工业换热器选型与无图替换自动校核表（5 表 21 公式 `.xlsx`）**: [下载中文 `.xlsx`](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-hx-selection-and-replacement-workbook-zh.xlsx)
- **No-Drawing Replacement Coil Survey Templates (`2400px PNG` / `A4 PDF` / `SVG`)**:
  - English (`MZL-SURVEY-A4-EN-V1`): [PNG](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-diagram-en.png) · [A4 PDF](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-sheet-a4-en.pdf) · [SVG](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-diagram-en.svg)
  - 中文版（`MZL-SURVEY-A4-ZH-V1`）: [PNG](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-diagram-zh.png) · [A4 PDF](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-sheet-a4-zh.pdf) · [SVG](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-diagram-zh.svg)

---

### Independent Third-Party Verifications & Transparent Compliance Scope

- **Manufacturing Workshop**: No. 18 Dingxiang East Road, Hudai Town, Binhu District, Wuxi, Jiangsu, China — [Open Supply Hub `CN2026350XWG1S6`](https://opensupplyhub.org/production-locations/CN2026350XWG1S6) (family heat-exchanger manufacturing heritage since 2009)
- **Legal Entities (Parallel Independent Affiliates)**:
  - Mainland China Domestic Entity & Main Website Operator: **Kunshan Mazelu Machinery Technology Co., Ltd.** (昆山玛泽路机械科技有限公司, USCC `91320583MA1MKWGX7C`, founded `2016-05-16`, ICP `苏ICP备17044078号-1`)
  - International Export Entity: **Wuxi Mazelu Heat Exchange Technology Co., Ltd.** (无锡玛泽路换热科技有限公司, USCC `91320211MAE9BLQ11B`, founded `2025-01-07`)
- **Open-Source & Research Registries**: [Linux Foundation OpenSSF Best Practices `#18252`](https://www.bestpractices.dev/en/projects/18252) · [Zenodo DOI `10.5281/zenodo.25298546`](https://doi.org/10.5281/zenodo.25298546) · [npm `mazelu-hx-calc`](https://www.npmjs.com/package/mazelu-hx-calc) · Official MCP Registry `com.wxmzlkj.www/hx-calc`
- **Compliance Boundary Disclosure**: Neither entity currently holds active ISO 9001, ASME U-Stamp, PED 2014/68/EU, or CE certificates. Standard orders include mill Material Test Reports (MTR) and unit factory hydrostatic/pneumatic leak test sheets. Scope is strictly limited to non-statutory industrial heat exchangers outside China TSG 21 / TSG 11 statutory pressure-vessel / boiler pressure-part categories and within EU PED Art. 4(3) SEP.
