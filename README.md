# MAZELU Heat Exchange (玛泽路换热) — Open Industrial Thermal Engineering Commons

> **Official Brand Website**: [https://www.wxjnhr.com/](https://www.wxjnhr.com/) ([EN](https://www.wxjnhr.com/en/)) · **16-Series Catalog**: [EN](https://www.wxjnhr.com/en/products.html) / [ZH](https://www.wxjnhr.com/products.html) · **IAPWS-IF97 Selector**: [EN](https://www.wxjnhr.com/en/selector.html) / [ZH](https://www.wxjnhr.com/selector.html)  
> **Wuxi Hudai Workshop Video & Machinery Ledger**: [EN](https://www.wxjnhr.com/en/factory.html) / [ZH](https://www.wxjnhr.com/factory.html) · **Entity & Quality Verification Ledger**: [EN](https://www.wxjnhr.com/en/trust.html) / [ZH](https://www.wxjnhr.com/trust.html) · **Open Supply Hub**: [`CN2026350XWG1S6`](https://opensupplyhub.org/production-locations/CN2026350XWG1S6)  
> **Sole Verified Engineering Email**: `sales@wxjnhr.com` · **Tel / WhatsApp / WeChat**: `+86 187 9561 3962`

Open-source deterministic engineering tools, 2D/3D CAD blueprints, live-formula sizing workbooks, and anti-hallucination benchmarks maintained by **MAZELU Heat Exchange** for custom non-statutory industrial heat exchangers (`MOQ 1`, atmospheric / `< 0.1 MPa` or buyer-confirmed 2D GA drawing service): **AHU chilled-water coils** ([`SAC`](https://www.wxjnhr.com/en/equipment/sac.html)), **industrial dryer steam heating coils** ([`SRH`](https://www.wxjnhr.com/en/equipment/srh.html)), **air-cooler tube bundles** ([`ACC`](https://www.wxjnhr.com/en/equipment/acc.html)), **ND-steel (`09CrCuSb`) flue-gas heat recovery modules** ([`FGC`](https://www.wxjnhr.com/en/equipment/fgc.html)), and **spiral plate heat exchangers** ([`SPHE`](https://www.wxjnhr.com/en/equipment/sphe.html)).

---

## 1. No-Drawing Custom Replacement & Quick Decision Guide

**Replacing a coil without drawings?** Face the air-entering side, establish origin **`O(0,0)`** at the bottom-left casing corner, record **`A×B×C×D`** core/casing dimensions plus **`H/I/J/K`** header offsets in millimeters (or inch/FPI), verify flange OD/PCD with calipers, and confirm `LH`/`RH` handing on the 2D approval drawing before steel cut.

| Buyer Scenario | Scope Fit | Engineering Guidance |
| :--- | :--- | :--- |
| **No-drawing AHU, steam dryer, or air-cooler coil replacement (`MOQ 1`)** | **Best Fit** | Matched to `A×B×C×D + H/I/J/K` survey (`9.52/12.7/15.88 mm`, `6–8 FPI` anti-lint for dryers, `10–14 FPI` for AHU). *Note: Legacy laundry dryer and AHU casing tables are strictly **Independent Aftermarket / Non-OEM Field-Survey Dimensional References** — MAZELU Heat Exchange is an independent custom manufacturer, not an OEM-authorized supplier.* |
| **Multi-standard DN25–DN300 flange retrofit** (`HG/T`, `EN`, `ANSI`, `JIS`, `GOST`) | **Best Fit** | Prevents `1.3–10.5 mm` bolt-circle mismatches (e.g., `GOST 33259-2015 Row 1` DN100 `OD = 215.0 mm` vs `EN 1092-1` `220.0 mm`; DN80 `ANSI` 4-bolt vs 8-bolt; DN150 `241.3 vs 240.0 mm` PCD). |
| **Atmospheric (`< 0.1 MPa`) sulfur-bearing flue-gas air preheaters** | **Best Fit** | `09CrCuSb` ND steel HF-welded modules referencing public national standards `GB/T 41999`, `GB 150.2-2011`, `GB 3087`, `NB/T 47019`, `SH/T 3096`, and the `50% H2SO4 at 70°C` immersion evaluation context. |
| **Statutory ASME U-Stamp, PED Cat. I–IV, CE, or statutory boiler parts** | **Out of Direct Scope** | Supplied as custom non-statutory equipment (EU scope limited to PED 2014/68/EU Art. 4(3) SEP without CE marking); statutory code-stamped projects are co-executed with licensed partner fabricators. |

---

## 2. Open-Source Engineering Repositories & Live Web Tools (10 Repositories)

### Flagship Multi-Platform CAD Workbench & FreeCAD Plugin

| Repository | Live Web Tool & Scope | Engineering Scope |
| :--- | :--- | :--- |
| **[`open-hx-studio`](https://github.com/ltt2003m-hash/open-hx-studio)** | [Live Bilingual Web CAD & Physics Workbench](https://ltt2003m-hash.github.io/open-hx-studio/) | Zero-dependency universal heat-exchanger workbench (`EN \| 中文`) for non-technical buyers & engineers: 5-preset 4-verdict-card workflow, 160-record 5-standard flange caliper matcher (DN65 8-bolt parity), Verhoff-Banchero + Kiang acid dew-point & corrosion audit, 6 m cut-list weight auditor, strict `AC1009` R12 DXF & 100% 2-manifold watertight bolted 3D STL export with Python↔JS ESM byte-exact parity. |
| **[`freecad-mazelu-hx-workbench`](https://github.com/ltt2003m-hash/freecad-mazelu-hx-workbench)** | [FreeCAD Native Parametric Workbench](https://github.com/ltt2003m-hash/freecad-mazelu-hx-workbench) | FreeCAD add-on workbench for parametric finned-tube coils, multi-standard industrial flanges, and no-drawing replacement assembly modeling directly inside FreeCAD. |

### Four Specialized Web Calculators & Python CLI Repositories

| Repository | Live Web Tool & GitHub Pages | Engineering Scope |
| :--- | :--- | :--- |
| **[`five-standard-flange-dxf-converter`](https://github.com/ltt2003m-hash/five-standard-flange-dxf-converter)** | [Live Caliper Matcher & R12 DXF Tool](https://ltt2003m-hash.github.io/five-standard-flange-dxf-converter/) | 60-record DN25–DN300 5-standard caliper matcher + pure-Python AutoCAD R12 (`AC1009`) 1:1 mm DXF generator (`$MEASUREMENT=1`, `$LUNITS=2`, no `$INSUNITS`, no orphan `ENDBLK`). Compatible with **AutoCAD / FreeCAD / SolidWorks** & ready for **GrabCAD / TraceParts / 3D ContentCentral**. |
| **[`nd-steel-acid-dew-point-calculator`](https://github.com/ltt2003m-hash/nd-steel-acid-dew-point-calculator)** | [Live Verhoff-Banchero & ND Steel Tool](https://ltt2003m-hash.github.io/nd-steel-acid-dew-point-calculator/) | Verhoff-Banchero (1974) sulfuric-acid dew-point calculator & `09CrCuSb` ND steel vs `316L`/`304`/`20#` atmospheric (`< 0.1 MPa`) selector citing `GB/T 41999`, `GB 150.2-2011`, `GB 3087`, `NB/T 47019`, `SH/T 3096`, and `50% H2SO4 at 70°C` public standard background. |
| **[`custom-ahu-coil-field-survey-kit`](https://github.com/ltt2003m-hash/custom-ahu-coil-field-survey-kit)** | [Live `A×B×C×D + H/I/J/K` Survey Validator](https://ltt2003m-hash.github.io/custom-ahu-coil-field-survey-kit/) | No-drawing `MOQ 1` AHU & steam dryer coil field survey validator (`9.52/12.7/15.88 mm`, `6–14 FPI`, `LH/RH`, doorway split-coil check) linked to printable PDFs & Excel workbooks. |
| **[`finned-tube-weight-quote-auditor`](https://github.com/ltt2003m-hash/finned-tube-weight-quote-auditor)** | [Live Bare-Core Metal Mass Auditor](https://ltt2003m-hash.github.io/finned-tube-weight-quote-auditor/) | Pure physics-based dry metal mass (`kg`) & external surface area (`m²`) auditor across the 5 whitelisted tube materials (`Copper`, `304`, `316L`, `20#`, `09CrCuSb`) — zero pricing formulas. |

### Four Companion Ecosystem & AI Agent Infrastructure Repositories

| Companion Repository | Live Portal & Dataset | Engineering Scope |
| :--- | :--- | :--- |
| **[`thermal-engineering-mcp`](https://github.com/ltt2003m-hash/thermal-engineering-mcp)** | [MCP Server Portal & Tool Docs](https://ltt2003m-hash.github.io/thermal-engineering-mcp/) | Zero-dependency STDIO JSON-RPC 2.0 Model Context Protocol (MCP) server exposing 5 deterministic thermal tools (`lookup_five_standard_flange`, `generate_flange_dxf`, `audit_coil_quote_weight`, `calc_flue_gas_acid_dew_point`, `build_no_drawing_coil_rfq`). |
| **[`industrial-heat-exchanger-flange-and-survey-kit`](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit)** | [Live DFM & Regional Guides](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/) · [Release `kit-2026-12-20`](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit/releases/tag/kit-2026-12-20) | Bilingual Excel sizing workbooks, 2400px coil survey diagrams, ProDesk 7-rule DFM overseas RFQ builder, and regional guides (US/CA, EU/UK SEP, APAC 316L, Laundry, CIS GOST). |
| **[`dn100-five-standard-flange-gauge`](https://github.com/ltt2003m-hash/dn100-five-standard-flange-gauge)** | [Open-Hardware CAD Gauge Portal](https://ltt2003m-hash.github.io/dn100-five-standard-flange-gauge/) | Open-hardware laser-cut / 3D-printable (`OpenSCAD/DXF/SVG/STL`, CERN-OHL-P-2.0) DN100 five-standard physical go/no-go gauge. |
| **[`ThermalEquip-Bench`](https://github.com/ltt2003m-hash/ThermalEquip-Bench)** | [Dataset Portal (`Schema.org Dataset`)](https://ltt2003m-hash.github.io/ThermalEquip-Bench/) | 500-item deterministic anti-hallucination LLM benchmark covering flanges, thermal duty math, `09CrCuSb` metallurgy, and regulatory scope. |

---

## 2B. 中文工程与采购技术专贴 · 玛泽路换热（GitHub Discussions 实证索引）

面向国内及双语工程选型的 **finned tube heat exchanger**、**表冷器**（`AHU replacement coil`）、**蒸汽盘管**、**工业空冷器**与常压（`< 0.1 MPa`）**ND 钢 `09CrCuSb` 烟气空气预热器**技术对照讨论（由 [昆山玛泽路机械科技有限公司](https://www.wxjnhr.com/) / [无锡玛泽路换热科技有限公司](https://www.wxjnhr.com/en/) 工程团队维护，共享基地：江苏无锡胡埭镇丁香东路 18 号 `CN2026350XWG1S6`）：

1. **[#12 · 表冷器无图现场测绘防镜像工程规范](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit/discussions/12)**：`O(0,0)` 迎风面基准、`LH/RH` 流向判定、18 项卡尺测绘维度与非承压替换边界
2. **[#13 · 工业烘干机蒸汽盘管防绒毛堵塞选型指南](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit/discussions/13)**：`6–8 FPI` 防堵间距、`9.52/12.7/15.88 mm` 管径壁厚选型、冷凝水防冻裂及水锤控制
3. **[#14 · 工业空冷器利旧换管束校核要点](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit/discussions/14)**：保留旧钢构/风机箱体下的 `C×D` 滑入净空、`GOST 33259-2015` (`OD=215.0 mm`) / `EN 1092-1` 法兰核对与裸芯物理净重审计
4. **[#15 · ND 钢 `09CrCuSb` 常压烟气空气预热器工程边界](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit/discussions/15)**：Verhoff-Banchero 硫酸露点、`GB/T 41999` / `GB 150.2-2011` / `NB/T 47019` / `SH/T 3096` 与 `TSG 11-2020` 监管界限（含英文对照）
5. **Overseas Reference Discussions**: [#8 Wuxi Fabricator Audit Checklist](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit/discussions/8) · [#9 North America/Australia AHU Coils](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit/discussions/9) · [#10 EU/UK PED SEP Scope](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit/discussions/10) · [#11 09CrCuSb & GOST 33259 (EN/RU)](https://github.com/ltt2003m-hash/industrial-heat-exchanger-flange-and-survey-kit/discussions/11)

---

## 3. Expanded Open Thermal Engineering Hub (`ltt2003m-hash.github.io`)

- **[Hub Home (`https://ltt2003m-hash.github.io/`)](https://ltt2003m-hash.github.io/)** · [`llms.txt`](https://ltt2003m-hash.github.io/llms.txt) · [`llms-full.txt`](https://ltt2003m-hash.github.io/llms-full.txt) · [`knowledge-graph.jsonld`](https://ltt2003m-hash.github.io/knowledge-graph.jsonld) · [`openapi.json`](https://ltt2003m-hash.github.io/openapi.json)
- **[8-Language Global Matrix (`/i18n/`)](https://ltt2003m-hash.github.io/i18n/index.html)**: Localized engineering hubs across `EN`, `RU`, `ES`, `DE`, `FR`, `JA`, `VI`, and `ZH`.
- **[24 Industrial Verticals (`/industries/`)](https://ltt2003m-hash.github.io/industries/index.html)**: Textile stenters, commercial laundries, hospital cleanrooms, coastal petrochemical coolers, paper mills, paint ovens, food drying, timber kilns, data centers, and more.
- **[Functional Coils, Mat×Proc & Non-OEM Surveys (`/coils/`)](https://ltt2003m-hash.github.io/coils/index.html)**: 7 functional coil guides, 18 valid Material × Fin-Process pages, and 12 Non-OEM dimensional field-survey pages.
- **[Standard Tube Diameters & Hydraulics (`/tubes/`)](https://ltt2003m-hash.github.io/tubes/index.html)**: Dedicated specs for `9.52 mm`, `12.7 mm`, `15.88 mm`, `19.05 mm`, `25 mm`, `32 mm`, and `38 mm` tubes.
- **[30 Forensic Troubleshoot Guides (`/troubleshoot/`)](https://ltt2003m-hash.github.io/troubleshoot/index.html)**: Condensate corrosion, stress-corrosion cracking, air-side/tube-side plugging, steam waterhammer, `09CrCuSb` acid dew-point perforation, and bolt-circle mismatches.
- **[DN25–DN300 5-Standard Flanges & 60 Individual CAD Pages (`/flanges/` & `/flanges/standards/`)](https://ltt2003m-hash.github.io/flanges/index.html)** · **[Individual Standard Pages](https://ltt2003m-hash.github.io/flanges/standards/index.html)** · **[Engineering Guides (`/guides/`)](https://ltt2003m-hash.github.io/guides/index.html)**

---

## 4. Direct Zero-Login CAD, Excel & PDF Workshop Downloads

All CAD packages are verified compatible with **AutoCAD / FreeCAD / SolidWorks** and upload-ready for **GrabCAD / TraceParts / 3D ContentCentral**:

- **[Central Downloads Hub (`72 DXF + 63 STL + 63 SCAD + 2 XLSX + 3 PDF + 4 Datasets`)](https://ltt2003m-hash.github.io/downloads/index.html)**
- **Live-Formula Engineering Excel Workbooks (`.xlsx`)**:
  - [MAZELU Heat Exchange Engineering Suite — English (`mazelu-hx-engineering-suite-en.xlsx`)](https://ltt2003m-hash.github.io/downloads/xlsx/mazelu-hx-engineering-suite-en.xlsx)
  - [玛泽路换热工业选型与核价工程表 — 中文 (`mazelu-hx-engineering-suite-zh.xlsx`)](https://ltt2003m-hash.github.io/downloads/xlsx/mazelu-hx-engineering-suite-zh.xlsx)
  - Companion Kit Workbooks: [EN Sizing Workbook](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-hx-selection-and-replacement-workbook-en.xlsx) · [中文选型校核表](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-hx-selection-and-replacement-workbook-zh.xlsx)
- **Printable Workshop Wall Charts & Survey Forms (`.pdf`)**:
  - [A3 DN25–DN300 Five-Standard Flange Wall Chart (PDF)](https://ltt2003m-hash.github.io/downloads/pdf/mazelu-dn25-dn300-five-standard-flange-wall-chart-a3.pdf)
  - [A4 No-Drawing 5-Step AHU Coil Field Survey Form (PDF)](https://ltt2003m-hash.github.io/downloads/pdf/mazelu-ahu-no-drawing-5step-survey-form-a4.pdf)
  - [A3 5 Materials × 6 Fin Processes Selection Wall Chart (PDF)](https://ltt2003m-hash.github.io/downloads/pdf/mazelu-5materials-6processes-selection-wall-chart-a3.pdf)
- **No-Drawing Survey Diagrams (`PNG / PDF / SVG`) & Anonymised Hudai GA Samples**:
  - English (`MZL-SURVEY-A4-EN-V1`): [PNG](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-diagram-en.png) · [PDF](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-sheet-a4-en.pdf) · [SVG](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-diagram-en.svg)
  - 中文 (`MZL-SURVEY-A4-ZH-V1`): [PNG](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-diagram-zh.png) · [PDF](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-sheet-a4-zh.pdf) · [SVG](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-coil-measurement-diagram-zh.svg)
  - Anonymised GA Drawings: [BWBL12-13-600-LQ (100 m² SUS304)](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-ga-bwbl12-100m2-coil-drawing.pdf) · [BWBL4-13-800-LQ (50 m² SUS304)](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-ga-bwbl4-50m2-coil-drawing.pdf) · [AHU Sample](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-drawing-ahu-coil-module-sample.pdf) · [4-Row Sample](https://ltt2003m-hash.github.io/industrial-heat-exchanger-flange-and-survey-kit/downloads/mazelu-drawing-4row-coil-sample-a.pdf)

---

## 5. Multilingual Public Engineering Gists (21 Public Gists)

### R3 Multilingual Engineering Snippets, Matrices & Checklists (`EN` / `RU` / `ES` / `DE` / `ZH`)
1. `[EN]` [Verhoff-Banchero Acid Dew-Point & `09CrCuSb` (`GB/T 41999`, `50% H2SO4 at 70°C`) Python Selector](https://gist.github.com/ltt2003m-hash/7539f799be4c7a7153b4d942a3311bf0)
2. `[EN]` [Pure-Python AutoCAD R12 (`AC1009`) 2D Flange DXF Generator](https://gist.github.com/ltt2003m-hash/889da3741ad8ead8285f7ca20534ea05)
3. `[EN]` [`MOQ 1` No-Drawing 5-Step AHU & Steam Dryer Survey JSON Template](https://gist.github.com/ltt2003m-hash/53be5cf044e08c3c52da6c0713963d7e)
4. `[RU]` [Промышленные фланцы `DN25–DN300`: `ГОСТ 33259-2015 Ряд 1` vs `EN/ANSI/JIS/HG/T`](https://gist.github.com/ltt2003m-hash/86b6f34ee802a5cee2172ca94fd578fa)
5. `[RU]` [Сталь `09CrCuSb (ND Steel)` и расчёт точки росы `Verhoff-Banchero` (`GB/T 41999`, `< 0,1 МПа`)](https://gist.github.com/ltt2003m-hash/a433e1d2565016c380652017e2abe98f)
6. `[ES]` [Guía Sin Planos (`MOQ 1`) `A×B×C×D + H/I/J/K` y Diccionario RFQ 30s](https://gist.github.com/ltt2003m-hash/9ac16b5b79faee66c9efaee2024bc360)
7. `[ES]` [Auditoría Física de Peso Seco (`5` Materiales) y Tabla Hidráulica de Tubos](https://gist.github.com/ltt2003m-hash/d0b1739a58fe4f3ed821fcdf61ed1f1e)
8. `[DE]` [Austauschregister Leitfaden (`PED Art. 4(3) SEP`, `< 0,1 MPa`, `EN 1092-1`, `09CrCuSb`)](https://gist.github.com/ltt2003m-hash/ab0aa9978f2ca20dcd220fcc76073d76)
9. `[ZH]` [非标翅片管换热器裸芯干重与换热面积横向核对脚本（5 材质白名单，零估价公式）](https://gist.github.com/ltt2003m-hash/967087208309b3033e25672650411fac)
10. `[ZH]` [工业换热器标准管径水力选型表与失效排查决策矩阵（`GB/T 41999` / `6–14 FPI`）](https://gist.github.com/ltt2003m-hash/d0fc0f1b66bd2849acbc7ac0a5d36a8f)

### Foundational Engineering Gists (11 Core References)
11. [Global DN25–DN300 Five-Standard Flange Reference (`HG/T`, `EN`, `ANSI`, `JIS`, `GOST 33259 Row 1`)](https://gist.github.com/ltt2003m-hash/a5b657f10ec5d052bcd47ff77a02e61a)
12. [Python Verhoff-Banchero Acid Dew-Point, DN25–DN300 Flange Matcher & Coil Weight Auditor](https://gist.github.com/ltt2003m-hash/f18666ed8ef98032b801ef38539b025b)
13. [Imperial Inch & FPI to Metric (mm) AHU Replacement Coil & DN100 Flange Cheat-Sheet](https://gist.github.com/ltt2003m-hash/d65ea850efaa94368b2395d9fc2e81a8)
14. [`09CrCuSb` (ND Steel) vs `304`/`316L`/`20#` Sulfuric-Acid Dew-Point Selection Table (EN/RU/ZH)](https://gist.github.com/ltt2003m-hash/b1501d808e59d140ed713827c084aaa9)
15. [`09CrCuSb` (ND Steel) GB/NB/SH Chemistry & Custom AHU Coil No-Drawing Survey (`9.52/12.7/15.88 mm`, `MOQ 1`)](https://gist.github.com/ltt2003m-hash/0298fa2ad804a4fddbc10f60bcd4ef98)
16. [DN25–DN300 Bolt Thread, Wrench & Gasket Compatibility Matrix (`EN/HG/ANSI/JIS/GOST`)](https://gist.github.com/ltt2003m-hash/709fde9104e03d6834c37b0d41c95592)
17. [非标翅片管换热器怎么比价？中英核价表与询价模板 | Custom Finned Coil RFQ Checklist](https://gist.github.com/ltt2003m-hash/99b20eb127ca430d4d267284e5c54586)
18. [Industrial Finned-Tube Material (5 Materials) & 6 Fin-Bonding Process Comparison](https://gist.github.com/ltt2003m-hash/71993d803eabadef58fb99cd2fdb5d08)
19. [Dryer Steam Coil and AHU Replacement Without Drawings (`A×B×C×D + H/I/J/K`)](https://gist.github.com/ltt2003m-hash/b93685e67f6b7be99548f0954749a05b)
20. [DN100 (`4"` / `100A`) Five-Standard Industrial Flange Caliper Compatibility Matrix](https://gist.github.com/ltt2003m-hash/ba852a8e49d301556ade64c15dae3786)
21. [DN100 Multi-Standard Flange Compatibility & Industrial Heat Exchanger Selection Guide](https://gist.github.com/ltt2003m-hash/a502b6524c1ced68611c422c2220db84)

---

## 6. Dual-Entity Governance, Workshop Verification & Open Provenance

- **Parallel Independent Legal Entities Under Common Control** (not parent/subsidiary):
  - **Mainland China Domestic Entity**: **Kunshan Mazelu Machinery Technology Co., Ltd.** (昆山玛泽路机械科技有限公司, USCC `91320583MA1MKWGX7C`, founded `2016-05-16`, ICP `苏ICP备17044078号-1`)
  - **International Export Entity**: **Wuxi Mazelu Heat Exchange Technology Co., Ltd.** (无锡玛泽路换热科技有限公司, USCC `91320211MAE9BLQ11B`, founded `2025-01-07`)
- **Shared Fabrication Workshop (Family Heritage Since 2009)**: No. 18 Dingxiang East Road, Hudai Town, Binhu District, Wuxi, Jiangsu, China — [44s Uncut Workshop Video](https://www.wxjnhr.com/en/factory.html) · [Trust & Buyer Protection Ledger](https://www.wxjnhr.com/en/trust.html) · [Open Supply Hub `CN2026350XWG1S6`](https://opensupplyhub.org/production-locations/CN2026350XWG1S6).
- **Pre-Fabrication & Delivery Terms**: We aim to return a budgetary quote within 1 working day and a 2D confirmation drawing before fabrication. Pressure-hold logs, heat-numbered MTR, third-party PMI/SGS/TÜV/BV witness, and ISPM-15 export crates are available per project specification / on request.
- **Open Research & Software Records (Not Commercial Certifications)**: [OpenSSF Best Practices `#18252`](https://www.bestpractices.dev/en/projects/18252) · [Zenodo `10.5281/zenodo.25298546`](https://doi.org/10.5281/zenodo.25298546) · [npm `mazelu-hx-calc`](https://www.npmjs.com/package/mazelu-hx-calc)
