# DIN 743 Shaft Calculation Tool: Automated Shaft Sizing & Fatigue Strength Excel Workbook

<img width="1920" height="790" alt="DIN 743 Shaft Calculation Tool Preview" src="https://github.com/user-attachments/assets/7488196d-f46b-404a-9ee5-adf83da8c83d" />

![Free Edition](https://img.shields.io/badge/Free%20Edition-%240%20Complete%20Excel%20Workbook-brightgreen.svg)
![Optional Pro](https://img.shields.io/badge/Optional%20Pro-%2429%20Cost%20Optimizer%20%2B%20Executive%20Report-blue.svg)
![Engineering Standard](https://img.shields.io/badge/Standard-DIN%20743%20Fatigue%20Verification-orange.svg)
![Built-In Rules](https://img.shields.io/badge/Built--In%20Logic-22%20Material%20%26%20Valve%20Rules-teal.svg)
![License](https://img.shields.io/badge/License-Apache%202.0-lightgrey.svg)

**Senior-level DIN 743 mechanical judgment—packaged into a lightweight, auditable, macro-free Excel workbook for shaft sizing and valve stem fatigue verification.**

This **DIN 743 Shaft Calculation Tool** translates German shaft fatigue verification principles into a standardized, repeatable Microsoft Excel workflow for mechanical engineers, CAD designers, valve specialists, technical buyers, and QA reviewers. Rather than digging through multi-part DIN 743 charts or maintaining fragile ad-hoc spreadsheets, you can verify **combined bending, torsion, and axial loads**, apply **stress concentration ($K_t$)**, **notch sensitivity ($q$)**, **size ($K_d$)**, and **surface finish ($K_F$)** corrections, and evaluate material endurance limits across **22 built-in alloy and valve operating rules**.

Both the **Free Edition (`$0`)** and the **Optional Pro Edition (`$29`)** share the same core DIN 743 calculation engine and live on the same product page—so you can complete full engineering verifications at `$0`, or choose Pro when you want automated multi-alloy cost optimization and executive client reporting.

> **Try the workflow:** [Open the interactive DIN 743 browser demo](https://hyvoid.github.io/DIN-743-Shaft-automation/) — Explore a representative single-shaft sizing and stress-concentration flow directly in your browser. This trial experience demonstrates how geometry and loads drive DIN 743 fatigue checks; it does not include the full 22-rule alloy library, valve duty classifications, batch workflow, or Excel reporting capabilities of the workbook.
>
> **Use the Excel workbook:** [Compare and get the Free (`$0`) or Optional Pro (`$29`) Excel Edition on Theseus Workshop](https://www.theseusworkshop.com/l/zjyuhp?utm_source=github&utm_medium=readme_hero&utm_campaign=din743_dual_choice) — Choose the `.xlsx` edition that matches your engineering verification, cost comparison, and reporting workflow.

---

## Browser Demo vs. Free Edition vs. Optional Pro Edition at a Glance

Both Excel editions (`Free Edition` and `Optional Pro Edition`) run locally in Microsoft Excel Desktop on the **exact same protected 22-rule DIN 743 calculation engine** (`GUIDE`, `INPUT`, `REFERENCE`, `CALCULATION`, and `RESULTS`). The **Free Edition** provides the complete engineering and commercial verification toolkit, while the **Optional Pro Edition** adds two dedicated helper tabs—`COST OPTIMIZER` and `EXECUTIVE REPORT`—to automate multi-alloy cost comparisons and client-ready PDF packages. The **Browser Demo** is a separate, lightweight interactive walkthrough designed only to preview the core sizing logic before using Excel.

| Capability / Component | Browser Demo (GitHub Pages) | Free Edition (`.xlsx`) | Optional Pro Edition (`.xlsx`) |
| :--- | :---: | :---: | :---: |
| **Best For** | Previewing a representative single-shaft DIN 743 flow | Complete day-to-day shaft & valve stem verification at `$0` | Fast 5-alloy cost optimization & client-ready PDF handoff |
| **Role in Product System** | Interactive trial walkthrough (not a full Excel edition) | Complete core Excel workbook | Same core workbook + automated cost & reporting modules |
| **Offline Use & Data Privacy** | Runs in browser; single-session preview | Runs 100% locally in Excel Desktop; no macros or cloud lock-in | Runs 100% locally in Excel Desktop; no macros or cloud lock-in |
| **Save & Reuse Project Files** | No local `.xlsx` file saving | Full offline saving, archiving & batch input rows | Full offline saving, archiving & batch input rows |
| **Core DIN 743 Calculation Engine** | Simplified single-shaft web check | Included (protected `CALCULATION` engine) | Included (identical protected `CALCULATION` engine) |
| **22 Built-In Alloy & Valve Rules** | Baseline steels only | Included (Martensitic SS, Super Duplex, Nickel, Titanium, AISI 4340) | Included (full library) |
| **$5$ Surface States $\times$ $4$ $R_m$ Matrix** | Single-point input | Included (automated lookup & derating) | Included (automated lookup & derating) |
| **6 Valve Operating Classifications** | General loading only | Included (pre-calibrated service factors) | Included (pre-calibrated service factors) |
| **Multi-Alloy Cost Comparison** | — | Sequential testing on `INPUT` | **Pro-Only `COST OPTIMIZER`:** 5-alloy side-by-side comparison + auto-solved Minimum Safe Diameter & lowest-cost highlight |
| **Calculation Report Output** | On-screen summary only | Clean printable `REPORT` summary tab | **Pro-Only `EXECUTIVE REPORT`:** Cover Page, Revision Log, Reviewer Sign-Off & auto-written formal English conclusions |
| **Commercial Terms** | Free public trial | **Free (`$0` — no artificial locks)** | **`$29` one-time (optional convenience, 30-day guarantee)** |

### Access & Delivery Options

Commercial offers and delivery routes are separate from the product editions above—choose whichever access method works best for your environment:

- **Direct Storefront Download (Recommended):** Get instant `.xlsx` access to either the **Free Edition (`$0`)** or the **Optional Pro Edition (`$29`)** on the same [**Theseus Workshop Product Page**](https://www.theseusworkshop.com/l/zjyuhp?utm_source=github&utm_medium=readme_access&utm_campaign=din743_dual_choice), with notifications for future template updates.
- **Alternative Free Copy via Google Sheets Link:** If storefront checkout is blocked by corporate firewall policies, leave your email address (e.g., `name [at] domain [dot] com`) and the repository name `DIN-743-Shaft-Calculations` in [**GitHub Discussions — Questions**](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions) to request a free Google Sheets download link (typically sent within 24 hours).

> **Excel Desktop Compatibility Note:** If you receive the workbook via Google Sheets, download it as `.xlsx` (`File -> Download -> Microsoft Excel`) and run final calculations in **Microsoft Excel Desktop**. Viewing complex DIN 743 lookup and array formulas directly in cloud spreadsheet viewers may trigger `#NAME?` compatibility warnings.

---

## What It Helps You Track

This workbook connects physical shaft geometry, severe-service material properties, and operating loads directly to DIN 743 safety compliance and procurement decisions. *(Note: Full 22-rule alloy coverage, batch rows, and printable reports are available in the Excel workbook editions; the browser demo illustrates a simplified single-shaft subset.)*

| User Question / Engineering Problem | What the Tool Handles | Result or Decision Supported |
| :--- | :--- | :--- |
| **Will this stepped shaft or valve stem survive cyclic fatigue and peak static loads?** | Computes combined bending, torsion, and axial von Mises stresses and evaluates dynamic fatigue ($S_f$) and static yield safety factors against DIN 743 thresholds. | Clear **PASS / FAIL** verification before releasing drawings to machining or approving a supplier design. |
| **How much do fillets, grooves, keyways, and surface finish reduce real strength?** | Applies geometric stress concentration ($K_t / \alpha$), material notch sensitivity ($q \rightarrow \beta / K_f$), technological size factor ($K_d$), and a $5 \text{ surface states} \times 4 \text{ } R_m$ matrix. | Quantifies true component endurance limits ($\sigma_{WK}, \tau_{WK}$) instead of relying on catalog material values. |
| **How do severe-service alloys behave under harsh valve operating duties?** | Pre-calibrates **22 built-in material and valve rules** across **Martensitic SS, Super Duplex, Nickel Alloys, Titanium Alloys, and AISI 4340** plus **6 valve duty classes**. | Eliminates manual chart lookups and keeps stress derating consistent across engineers and teams. |
| **Are we over-engineering the shaft diameter or buying an unnecessarily expensive alloy?** | **Free Edition:** Test candidate alloys, diameters, and fillet radii sequentially on `INPUT`. **Optional Pro (`COST OPTIMIZER`):** Compare 5 alloys side by side with per-kg pricing and auto-solve **Minimum Safe Diameter**. | Identifies the smallest compliant geometry and lowest-cost safe material without sacrificing DIN 743 safety margins. |
| **How do I document calculations cleanly for design reviews, QA audits, or clients?** | **Free Edition:** Structured, printable `REPORT` summary tab. **Optional Pro (`EXECUTIVE REPORT`):** Cover Page, Revision Log, Sign-Off Block, and dynamic `IF`-driven formal English conclusions. | Produces an auditable calculation record ready for internal sign-off or external client submission. |

---

## Quick Start Workflow

You do not need to write formulas, enable VBA macros, or memorize DIN 743 notation to run a complete check.

> **Browser Trial vs. Full Excel Workflow:** You can preview **Steps 1–3** on a simplified single-shaft baseline steel case in the [**interactive browser demo**](https://hyvoid.github.io/DIN-743-Shaft-automation/). Full multi-alloy coverage (22 rules), valve duty classifications, offline batch rows, cost optimization, and printable reports take place in the **Excel workbook**.

### Step 1: Configure Project Context & Shaft Geometry (`INPUT`)
Open the workbook in Microsoft Excel Desktop, review the scope on `GUIDE`, and enter your project metadata, shaft diameter ($d$), and critical notch feature (shoulder fillet radius $r$, groove, or keyway) on `INPUT`. Built-in validation prevents invalid geometry entries (such as $r \ge d$).

### Step 2: Select Alloy Family, Tensile Bracket & Surface Finish (`INPUT`)
Choose your material grade from the protected `REFERENCE` library (**Martensitic Stainless Steel, Super Duplex, Nickel Alloys, Titanium Alloys, or AISI 4340**) and specify the machining surface state ($R_z$). The workbook automatically maps tensile strength ($R_m$), yield strength ($R_{p0.2}$), notch sensitivity, and surface derating.

### Step 3: Apply Combined Loads & Operating Severity (`INPUT` -> `RESULTS`)
Enter operating bending moment ($M_b$), torsional torque ($T$), axial thrust, service factor ($K_A$), and target minimum safety factor ($S_{\min}$), or select one of the **6 valve operating classifications**. Review the automated `RESULTS` dashboard for immediate **PASS / FAIL** fatigue and static safety status.

<img width="1920" height="790" alt="Automated DIN 743 Excel Dashboard Preview" src="https://github.com/user-attachments/assets/9ffa110b-aa4a-4650-bfe3-ddd5105abfec" />

### Step 4: Compare Alternatives & Export Your Calculation Record
- **In the Free Edition (`$0`):** Iterate diameters, fillet radii, or alloy grades on `INPUT` to verify a safe, cost-effective design, then print or export the standardized `REPORT` tab as a PDF.
- **In the Optional Pro Edition (`$29`) *(Optional Pro Steps)*:** Enter per-kg alloy prices on `COST OPTIMIZER` to reverse-solve **Minimum Safe Diameter** across 5 alloys simultaneously and highlight the lowest-cost compliant option. Then export the `EXECUTIVE REPORT` tab with its Cover Page, Revision Log, Reviewer Sign-Off Block, and auto-written formal English conclusion.

<img width="1920" height="790" alt="22 Pre-Programmed Material and Valve Rules Preview" src="https://github.com/user-attachments/assets/b30e51ae-fade-4f83-8869-7de538238ee4" />

---

## The Business Logic & Methodology

### The Industry Logic Behind DIN 743 Shaft Sizing (and 3 Costly Blind Spots)

> **Practical DIN 743 verification is not just stress arithmetic—it is the balance between preventing field fatigue fracture and eliminating unverified material overspending.**

In day-to-day mechanical design and valve procurement, most sizing errors stem from three recurring analytical blind spots:

#### 1. The "Nominal Stress" Trap
- **What happens in practice:** A designer calculates raw nominal bending stress ($\sigma_b$) and compares it directly against a material catalog's polished-specimen fatigue limit ($\sigma_W$).
- **Why it fails:** Catalog endurance limits assume smooth, small-diameter laboratory test bars. Real shafts suffer compounding strength reductions from geometric notches ($\beta$), larger diameters ($K_d$), machined surface roughness ($K_F$), and dynamic valve operating shocks ($K_A$).
- **The consequence:** A shaft that appears to pass a simplified nominal check can initiate fatigue cracks in service, leading to unplanned downtime, warranty claims, or failed QA audits.
- **Illustrative Example:** Consider a shaft with nominal bending stress of $185\text{ MPa}$ and a catalog fatigue limit of $210\text{ MPa}$. A naive check sees $185\text{ MPa} < 210\text{ MPa}$ and outputs **PASS**. Once notch sensitivity, size derating, surface roughness, and valve service factors are applied under DIN 743, the corrected component endurance limit drops to $168\text{ MPa}$—exposing a **FAIL** ($185\text{ MPa} > 168\text{ MPa}$) before the part is ever machined.
- **How this workbook addresses it:** Both Free and Pro editions automatically compute component-level endurance limits ($\sigma_{WK}, \tau_{WK}$) through the protected `CALCULATION` sheet rather than comparing raw nominal stress to catalog values.

#### 2. The "Independent Load Check" Blind Spot
- **What happens in practice:** Bending safety factor ($S_b$) and torsional safety factor ($S_t$) are checked independently; because both exceed $S_{\min}$ on their own, the shaft is signed off as safe.
- **Why it fails:** Under simultaneous bending and torsion, multi-axial stresses interact nonlinearly. The combined safety factor $S = \frac{S_b \cdot S_t}{\sqrt{S_b^2 + S_t^2}}$ is strictly lower than either individual factor.
- **The consequence:** Two individually passing checks can easily produce a combined **FAIL** (for example, $S_b = 1.95$ and $S_t = 1.95$ both exceed $S_{\min} = 1.50$, yet their combined safety factor is $S \approx 1.38 < 1.50$).
- **How this workbook addresses it:** The calculation engine evaluates combined multi-axial safety automatically and flags `FAIL` whenever combined safety falls below $S_{\min}$.

#### 3. Blind Over-Engineering & "Fear Margins"
- **What happens in practice:** Because teams are uncertain how exotic alloys and tensile strength brackets respond to notch and surface derating, they add arbitrary diameter margins or jump prematurely from **17-4PH / AISI 4340** to high-cost **Inconel 718** or **Titanium**.
- **Why it fails:** Solid bar stock weight scales with the square of shaft diameter ($d^2$). Increasing diameter by just $20\%$ adds $44\%$ more bar stock mass ($1.2^2 = 1.44$), and upgrading alloy tiers without checking whether a slightly larger fillet radius ($r$) solves the fatigue bottleneck inflates BOM cost unnecessarily.
- **The consequence:** Uncompetitive quotes, excessive material spend, and slow internal justification when management or clients ask why an expensive alloy was specified.
- **How this workbook addresses it:** In the **Free Edition**, all 22 alloy rules are unlocked so you can test fillet geometry and material grades sequentially in seconds. In the **Optional Pro Edition**, `COST OPTIMIZER` automates a 5-alloy side-by-side comparison with per-kg pricing to solve the **Minimum Safe Diameter** and highlight the lowest-cost compliant option, while `EXECUTIVE REPORT` generates clear written conclusions for review meetings.

---

### Why Understanding DIN 743 Is Easy — But Applying It Yourself Breaks Down

The textbook equations for shaft stress are straightforward to read. Trouble starts when an engineer tries to maintain a recurring DIY Excel sheet where geometry, material metallurgy, surface finish, and operating duty interact simultaneously:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Tensile Strength ($R_m$) & Surface Roughness ($R_z$) Coupling** | Higher-strength steels are far more sensitive to rough machined surfaces; static lookup constants silently over-predict fatigue capacity when switching alloys. | Automates a **$5 \text{ surface states} \times 4 \text{ } R_m$ bracket matrix** directly inside the protected `REFERENCE` and `CALCULATION` logic. |
| **Notch Geometry ($K_t$) vs. Notch Sensitivity ($q$)** | Engineers either ignore notch sensitivity (too conservative) or hardcode a single $K_f$ value that stops updating when fillet radius ($r$) or material changes. | Separates geometric stress concentration ($\alpha$) from material notch sensitivity ($q$) to recalculate $\beta = 1 + q \cdot (\alpha - 1)$ dynamically on every input change. |
| **Diameter Scaling ($d$) & Size Effect ($K_d$)** | Changing shaft diameter simultaneously alters section moduli ($W_b, W_p$), $r/d$ notch ratios, and the technological size factor ($K_d$); manual sheets frequently miss one link. | Enforces one-way formula dependencies from `INPUT` through `CALCULATION` so every diameter adjustment updates section properties and derating factors together. |
| **Severe-Service Valve Duty & Exotic Alloys** | Standard textbook tables focus on baseline carbon steels, forcing teams to guess derating rules for Super Duplex, Nickel, Titanium, or harsh valve actuation cycles. | Pre-programs **22 alloy and valve operating rules** across 5 severe-service alloy families and **6 valve operating classifications**. |
| **Formula Fragility & Team Copy-Paste Drift** | Dragging formulas across rows or editing copied workbooks introduces silent cell-reference breaks, circular loops, or overwritten constants. | Protects `REFERENCE` and `CALCULATION` as read-only, restricts data entry to validated `INPUT` cells, and eliminates manual formula dragging. |
| **Multi-Alloy Cost Trade-Offs & Reporting** | Comparing 5 candidate alloys across minimum safe diameters and rewriting review conclusions manually takes hours and invites transcription mistakes. | **Free Edition** enables fast sequential testing and printable `REPORT` output; **Optional Pro** automates 5-alloy side-by-side solving (`COST OPTIMIZER`) and dynamic English conclusions (`EXECUTIVE REPORT`). |

---

### Common DIY Spreadsheets vs. This Workbook

| Real-World Challenge | Common DIY / Manual Approach | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Routine Shaft & Valve Stem Verification** | Copying an old project sheet, looking up DIN 743 factors manually from PDFs, and re-checking formulas each time. | Standardized `INPUT` -> `CALCULATION` -> `RESULTS` flow with built-in input validation and zero formula dragging (**Free & Pro**). |
| **Auditing Supplier Drawings or Design Changes** | Checking nominal stress only, or spending half a day rebuilding calculations when a supplier proposes a smaller fillet or alternate alloy. | Switch geometry, surface finish, or any of the 22 built-in alloy/valve rules in seconds to inspect updated combined safety factors (**Free & Pro**). |
| **Balancing Safety Factor Against Material Cost** | Guessing conservative diameters or testing materials one by one in separate tabs without structured cost-per-kg visibility. | Sequential alloy testing in **Free Edition**; automated 5-alloy side-by-side Minimum Safe Diameter & lowest-cost highlight in **Optional Pro (`COST OPTIMIZER`)**. |
| **Preparing QA & Client Documentation** | Taking screenshots of raw calculation cells and manually typing summary narratives in Word or email. | Structured printable `REPORT` tab in **Free Edition**; one-click Cover Page, Revision Log, Sign-Off Block, and auto-written English conclusions in **Optional Pro (`EXECUTIVE REPORT`)**. |

*Note: Like any analytical calculation workbook, final load assumptions, boundary conditions, corrosion/thermal environments, and regulatory sign-off remain under the responsibility of a qualified engineer.*

---

## Who Uses It & Where It Applies

### Intended Users
- **Mechanical Engineers & CAD Designers:** Verify stepped shafts, shoulder fillets, grooves, and keyways alongside SolidWorks, Inventor, or AutoCAD models without days of manual DIN 743 chart lookups.
- **Valve Engineers & Actuator Sizing Specialists:** Evaluate valve stem torque, bending, axial thrust, and fatigue life across **6 valve operating condition classifications** and corrosion-resistant severe-service alloys (**Martensitic SS, Super Duplex, Nickel Alloys, Titanium Alloys, and AISI 4340**).
- **Pump, Gearbox & Rotating Equipment Teams:** Standardize combined bending and torsion verification across junior and senior staff to prevent lookup errors and speed up quotation and design reviews.
- **Technical Buyers, Cost Engineers & QA Reviewers:** Audit supplier shaft drawings, catch under-designed components before procurement, and verify whether expensive alloy upgrades are technically justified *(with **Optional Pro** streamlining 5-alloy cost justification and client packages)*.

### Supported Scenarios vs. Scope Boundaries
- **Well-Supported Scenarios:** Solid circular stepped shafts and valve stems subjected to static and cyclic combined bending, torsion, and axial loading; preliminary and detailed DIN 743 fatigue safety checks; alloy selection and fillet/diameter trade-off studies; internal design records and client review packages.
- **Out-of-Scope / Requires Specialized Tools:** Complex non-axisymmetric 3D geometries requiring full Finite Element Analysis (FEA); hollow shafts or specialized custom spline profiles outside the workbook's built-in solid-shaft section formulas; high-temperature creep, sour-gas chemical cracking (e.g., NACE MR0175/ISO 15156 metallurgy qualification), or formal legally stamped PE/notified-body design certification.

---

## Technical Details

<details>
<summary><strong>Click to expand:</strong> Workbook Architecture, Browser Trial Scope, 3 Engineering Traps & Equations, Worked 17-4PH Valve Stem Example, Excel Formula Reference & Validation Rules</summary>

---

### Workbook Architecture

| Sheet | Included In | Purpose |
| :--- | :--- | :--- |
| `GUIDE` | Free & Pro | Usage instructions, calculation scope, version control, and engineering disclaimer |
| `INPUT` | Free & Pro | Single editable entry point with built-in input validation rules |
| `REFERENCE` | Free & Pro | Protected material database (22 alloy/valve rules) and DIN 743 lookup tables |
| `CALCULATION` | Free & Pro | Protected calculation engine (prevents accidental formula overwrite) |
| `RESULTS` | Free & Pro | Safety factor dashboard and automated **PASS / FAIL** evaluation |
| `REPORT` | Free | Clean, standardized printable calculation summary tab |
| `COST OPTIMIZER` | **Optional Pro** | Automated 5-alloy side-by-side comparison, Minimum Safe Diameter solver & lowest-cost highlight |
| `EXECUTIVE REPORT` | **Optional Pro** | Client-ready PDF package with Cover Page, Revision Log, Reviewer Sign-Off & auto-written English conclusions |

#### Clean One-Way Data Flow

```text
GUIDE -> INPUT -> REFERENCE -> CALCULATION -> RESULTS -> REPORT (Free) / COST OPTIMIZER & EXECUTIVE REPORT (Pro)
```

- Input validation executes directly on `INPUT`.
- Output and reporting tabs reference `CALCULATION` exclusively—zero circular references permitted.

---

### Browser Demo Architecture & Intentional Boundaries

The GitHub Pages trial (`https://hyvoid.github.io/DIN-743-Shaft-automation/`) is a lightweight client-side walkthrough demonstrating how diameter, notch geometry, and combined loads affect DIN 743 safety results on baseline steels. It intentionally omits the full 22-rule exotic alloy database, the $5 \times 4$ surface/tensile matrix, the 6 valve duty classifications, offline batch rows, the 5-alloy `COST OPTIMIZER`, and printable/executive Excel report tabs—all of which reside in the `.xlsx` workbook editions.

---

### Core DIN 743 Equations & Three Classic Engineering Traps

#### Trap 1: Comparing Nominal Stress Directly to Material Fatigue Limits
- **Faulty Decision:** $185\text{ MPa} < 210\text{ MPa} \rightarrow \text{PASS}$
- **Corrected Equation:** Catalog endurance limits must be corrected for technological size ($K_d$), surface influence ($K_F$), and fatigue notch effects ($\beta$):

$$\sigma_{WK} = \frac{\sigma_W \cdot K_d \cdot K_F}{\beta}$$

- **Corrected Outcome:** Component endurance limit drops to $168\text{ MPa}$. Since $185\text{ MPa} > 168\text{ MPa}$, the true result is **FAIL**.

```excel
=(Sigma_W * Kd * KF) / Beta
```

#### Trap 2: Underestimating Geometry & Fillet Radius Effects
- **Corrected Equation:** Convert geometric stress concentration ($\alpha$) into effective fatigue notch factor ($\beta$) via material notch sensitivity ($q$):

$$\beta = 1 + q \cdot (\alpha - 1)$$

- **Engineering Takeaway:** Increasing a shoulder fillet radius ($r$) frequently improves fatigue safety far more cost-effectively than upgrading the entire shaft alloy.

```excel
=1 + q*(Alpha - 1)
```

#### Trap 3: Evaluating Bending and Torsion Independently
- **Corrected Equation:** Evaluate combined multi-axial fatigue safety rather than checking $S_b$ and $S_t$ in isolation:

$$S = \frac{S_b \cdot S_t}{\sqrt{S_b^2 + S_t^2}}$$

- **Engineering Takeaway:** Two individually passing load cases frequently produce a **combined FAIL** under simultaneous bending and torsion.

```excel
=(Sb * St) / SQRT(Sb^2 + St^2)
```

---

### Worked Example Scenario (17-4PH Valve Stem)

| Parameter | Value |
| :--- | ---: |
| Material | 17-4PH |
| Shaft Diameter ($d$) | $40\text{ mm}$ |
| Fillet Radius ($r$) | $2\text{ mm}$ |
| Bending Moment ($M_b$) | $450,000\text{ N}\cdot\text{mm}$ |
| Torque ($T$) | $180,000\text{ N}\cdot\text{mm}$ |
| Service Factor ($K_A$) | $1.25$ |
| Required Safety Factor ($S_{\min}$) | $1.50$ |

**Section Properties & Nominal Stress:**

$$W_b = \frac{\pi d^3}{32}, \quad W_p = \frac{\pi d^3}{16}$$

$$\sigma_b = \frac{M_b \cdot K_A}{W_b}, \quad \tau_t = \frac{T \cdot K_A}{W_p}$$

After applying notch sensitivity, geometry corrections, size effects, and surface influence factors:

- **Calculated Combined Safety Factor:** $S = 1.38$
- **Requirement:** $S \ge 1.50$
- **Result:** **FAIL** ($1.38 < 1.50$)
- **Recommended Action:** Enlarge fillet radius, increase shaft diameter, reduce applied loads, or re-evaluate alloy grade before releasing to manufacturing.

---

### Core Excel Formula Reference

```excel
' Section Properties (Solid Circular Shaft)
Wp = PI()*(d^3)/16
Wb = PI()*(d^3)/32

' Application-Factor-Adjusted Nominal Stress
Sigma_b = (Mb * KA) / Wb
Tau_t   = (T * KA) / Wp

' Fatigue Notch Factor
Beta = 1 + q * (Alpha - 1)

' Component-Level Corrected Endurance Limits
Sigma_WK = (Sigma_W * Kd * KF) / Beta
Tau_WK   = (Tau_W * Kd * KF) / Beta

' Combined Bending + Torsion Safety Factor
S = (Sb * St) / SQRT(Sb^2 + St^2)
```

---

### Built-In Input Validation Rules

| Field | Validation Rule | Behavior |
| :--- | :--- | :--- |
| Project Name | Required | Prevents incomplete report generation |
| Material ID | Must exist in library | Rejects invalid material entry |
| Diameter ($d$) | $> 0$ | Validation warning |
| Fillet Radius ($r$) | $0 < r < d$ | Validation warning |
| Bending Moment ($M_b$) | $\ge 0$ | Rejects negative input |
| Torque ($T$) | $\ge 0$ | Rejects negative input |
| Service Factor ($K_A$) | $1.00 \text{ to } 3.00$ | Prevents out-of-range entry |
| Minimum Safety Factor ($S_{\min}$) | $1.20 \text{ to } 5.00$ | Prevents out-of-range entry |
| Reference Data | Protected | Hidden and locked against accidental edits |
| Calculation Engine | Read-only | Prevents formula overwrite |

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical engineering use and community feedback. If you use the tool, you can ask questions, suggest improvements, report issues, or follow product updates through the links below:

- **Questions & workflow fit (or free Google Sheets link requests):** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest new shaft geometries, alloy rules, or report views](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the DIN-743-Shaft-Calculations issue form](https://github.com/HyVoid/DIN-743-Shaft-Calculations/issues/new?template=bug-report.yml)
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

_Privacy reminder: Share simplified geometry and synthetic load values only. Do not upload confidential customer drawings, proprietary CAD files, supplier QA reports, or unpublished product specifications. When reporting an issue, please include the smallest reproducible example (worksheet name, input cell, expected vs. actual result) and specify whether you are using the Browser Demo, Free Edition workbook, or Optional Pro Edition workbook. Public discussions do not constitute a formal stamped engineering design review._

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established engineering, commercial, and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [DIN 743 Shaft Calculation Tool on Theseus Workshop](https://www.theseusworkshop.com/l/zjyuhp?utm_source=github&utm_medium=readme_about&utm_campaign=din743_dual_choice)
- **Browse all toolkits:** [Theseus Workshop](https://www.theseusworkshop.com?utm_source=github&utm_medium=readme_about_store&utm_campaign=store_discovery)

### Companion Tools

Related decision workbooks for adjacent industrial, equipment, and capital-project workflows:

- **[industrial-energy-tco-calculator](https://github.com/HyVoid/industrial-energy-tco-calculator)** — Compare industrial energy sources for rotating equipment and plant operations by normalizing fuel cost, efficiency, capex, and lifecycle Total Cost of Ownership.
- **[construction-estimating](https://github.com/HyVoid/construction-estimating)** — Standardize capital-project and industrial tender estimating while turning completed estimates into reusable cost libraries.
- **[construction-project-management-excel](https://github.com/HyVoid/construction-project-management-excel)** — Track project budgets, change orders, progress billing, and cash flow across engineering and capital delivery scopes.

---

## License

The documentation, examples, and open-source repository assets in this GitHub repository are licensed under the **Apache License 2.0**.

Downloaded Excel workbook editions distributed through Theseus Workshop are governed by the license and usage terms stated on the product page. All calculations are provided as engineering decision support and do not replace independent verification or statutory engineering sign-off.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your shaft sizing and engineering reviews clearer, smoother, and more rewarding.
