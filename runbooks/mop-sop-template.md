# Governed MOP / SOP Runbook Template

Written procedures replace tribal knowledge with repeatable outcomes, so any qualified technician reaches the same result under the same conditions. This template turns physical safety governance (OSHA 29 CFR 1910.147 lockout/tagout and NFPA 70E electrical safety) into a version-controlled Markdown Method of Procedure (MOP) and Standard Operating Procedure (SOP) for critical facilities and technical knowledge repositories. It is built around one diagnostic rule, plus Day-1 structural visibility, explicit quality gates, and a back-out plan.

> "Separate observation from assumption—measure the system state before changing a component."

**This is a template.** Fill every `[bracketed]` field for the specific site and equipment. It does not replace the site's own energy control program, the equipment manufacturer's instructions, or a qualified person's judgment.

---

## 1. Document Control

Every procedure needs one approved source of truth before field work starts. Only approved steps are executed, and no shortcut enters the workflow without a revision.

| Field | Template Value / Requirement | Purpose |
| :--- | :--- | :--- |
| **Procedure ID** | `MOP-YYYYMMDD-NN` (e.g., `MOP-20261213-01`) | Unique ID for every revision. |
| **Document Title** | `[System Name] — [Intervention Type] MOP/SOP` | Names the exact equipment, plant, or subsystem. |
| **Applicable Standards** | `OSHA 29 CFR 1910.147 (LOTO)` · `NFPA 70E` · `JSSP / JHA` · `[site energy control program]` | Anchors the procedure in required safety controls. |
| **Operational Scope** | `[System boundaries & excluded subsystems]` | Prevents scope creep; separates the work zone from live equipment. |
| **Source of Truth** | `[OEM manual / approved spec / site drawings]` | Ties every step to verified manufacturer or engineering data. |
| **Risk Level** | `[Low / Medium / High — per site change policy]` | Sets the approvals and notifications required. |
| **Revision Status** | `Draft` → `In Review` → `Approved` → `Archived` | No field use until `Approved`. |

### Approvals (required before execution)

| Role | Name | Signature / Initials | Date |
| :--- | :--- | :--- | :--- |
| Procedure author | `[ ]` | `[ ]` | `[ ]` |
| Technical reviewer | `[ ]` | `[ ]` | `[ ]` |
| Safety reviewer | `[ ]` | `[ ]` | `[ ]` |
| Facility / change approver | `[ ]` | `[ ]` | `[ ]` |

---

## 2. Pre-Flight: Scope, Safety Boundaries & Job Hazard Analysis

No physical work begins until task boundaries are confirmed, a zero-energy state is verified, and adjacent live protections are validated.

### 2a. Planning and NFPA 70E controls
1. **Confirm task boundaries.** Define the physical and logical boundaries in the Job-Specific Safety Plan (JSSP) or Job Hazard Analysis (JHA). Note explicitly what stays energized nearby.
2. **Complete the NFPA 70E risk assessments.** Shock and arc-flash risk assessments; record the approach boundaries and the arc-flash PPE category or incident energy for the equipment.
3. **Select PPE and tools** from the risk assessment. Confirm test instruments are rated for the task and in calibration.
4. **Energized work.** Plan to work de-energized. If energized work is truly required and justified, obtain an **energized electrical work permit** per NFPA 70E before starting.
5. **Validate adjacent live protections.** Inspect barriers, guards, and boundaries protecting adjacent live circuits or operating loops.
6. **Confirm the back-out plan** (section 6) is written, reviewed, and executable.

### 2b. Lockout/tagout sequence (29 CFR 1910.147)
1. **Prepare.** Identify every energy source: electrical, hydraulic, pneumatic, thermal, gravity, and pressurized fluid in cooling loops.
2. **Notify affected employees** that the equipment will be shut down and locked out, and why.
3. **Shut down** the equipment by its normal stopping procedure.
4. **Isolate** every energy source at its isolation device.
5. **Apply locks and tags.** Each authorized employee applies their own lock and tag.
6. **Release or restrain stored energy.** Bleed hydraulic and coolant pressure, drain or block as required, discharge capacitors, block parts that can move or fall. Verify pressure gauges read zero where fitted.
7. **Verify isolation.** Attempt a normal start (try-out), then return controls to off. For electrical work, test for absence of voltage with a tested meter (test the meter on a known live source before and after).

**Record each reading. Do not assume isolation succeeded.**

---

## 3. System Mapping & Dependency Isolation

A failure in one branch often shows up as a symptom in another. Map the system before opening a loop or replacing a part.

| Loop / Circuit Segment | Upstream Dependency | Possible Failure Mode | Measurement Point | Spec vs. Reading |
| :--- | :--- | :--- | :--- | :--- |
| **Source / Pump** | `[Power feed / supply header]` | `[Chatter / loss of flow / low output]` | `[Flow, pressure, or current draw]` | `[Spec vs. measured]` |
| **Distribution Lines / Hoses** | `[Pump discharge / manifold]` | `[Kinks / pinch points / valve restriction]` | `[Flow by section]` | `[Spec vs. measured]` |
| **Elevation & Venting** | `[Return header / high points]` | `[Height above pump / trapped air]` | `[Flow stability / air purge check]` | `[Spec vs. measured]` |
| **Heat-Transfer / Load Point** | `[Supply line / heat exchanger]` | `[Worn fluid / fouling / temperature rise]` | `[Equipment data / return temperature]` | `[Spec vs. measured]` |

---

## 4. Execution Sequence & Quality Gates

Troubleshooting follows four stages: **Isolate, Measure, Verify, Document.** Each stage ends at a gate; nobody advances to replacing parts until the gate confirms the cause with data.

| Step | Action | Expected Result | Initials | Time |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Isolate individual branches** so downstream resistance cannot hide upstream performance. | `[ ]` | `[ ]` | `[ ]` |
| 2 | **Measure** flow, pressure, electrical, or temperature with the equipment's own data and test instruments. | `[ ]` | `[ ]` | `[ ]` |
| 3 | **Compare against the OEM specification** to separate a design-margin limit from a failed part. | `[ ]` | `[ ]` | `[ ]` |
| 4 | **Correct only the verified cause** (e.g., reroute a kinked line, purge air, replace worn fluid). | `[ ]` | `[ ]` | `[ ]` |
| 5 | **Restore** through the lock-removal steps in section 4a, then **verify operation** against the expected result. | `[ ]` | `[ ]` | `[ ]` |
| 6 | **Document** readings, cause, and equipment limits; **train** on-site technicians on what failed and why. | `[ ]` | `[ ]` | `[ ]` |

### 4a. Lock removal and restore (29 CFR 1910.147)
1. Inspect the work area; remove tools and nonessential items; confirm guards and components are reinstalled.
2. Confirm all employees are clear and notify affected employees before re-energizing.
3. Each lock and tag is removed **by the employee who applied it** (or per the site's documented exception procedure).
4. Re-energize, verify operation, and record the result.

### Quality gates

| Gate | Pass Criterion (data required) | Fail Action |
| :--- | :--- | :--- |
| **Gate 1: Pre-flight safety** | JSSP/JHA complete, risk assessments done, LOTO applied, stored energy released, isolation verified. | Stop all physical work; escalate to the safety lead or facility lead. |
| **Gate 2: Branch isolation** | Each section isolated and measured; greatest restriction located. | Do not order or swap major parts; re-map and re-measure. |
| **Gate 3: Restore and verify** | Operation verified against the expected result after a correct lock-removal sequence. | Execute the back-out plan (section 6); open a root-cause review. |
| **Gate 4: Closeout** | Readings, actions, and training logged with no unverified claims. | Return the runbook to `In Review` until every field is complete. |

---

## 5. Worked Reference: Closed-Loop Cooling and CDU / CRAH Relevance

Industrial closed-loop cooling equipment shares failure mechanics with data-center hydronic cooling, Coolant Distribution Units (CDUs), and Computer Room Air Handlers (CRAHs): pumps losing output to loop resistance, air-bound loops, valve or hose restriction, and worn heat-transfer fluid. Isolating section by section before swapping major assemblies helps avoid unnecessary downtime and parts churn.

**Field case (water-cooled welders).** Every Texas summer, service calls came in for water-cooled welders overheating. The standard fix was a new coolant pump or welding cable, which often didn't solve it. The pumps were *chattering*. Isolating loop sections, measuring flow, and using the welder's own data located the greatest restriction across four interacting variables.

> Design finding: the pump met spec on paper but had no margin for field conditions. Field testing under real conditions before launch would have shown the need for a higher-capacity pump.

| Loop Variable | Field Observation (Welder Loop) | Corrective Action | Data-Center Parallel (CDU / CRAH) |
| :--- | :--- | :--- | :--- |
| **1. Pump margin** | Small pump chattering in summer despite meeting spec. | Traced the problem to resistance in the loop instead of replacing the pump. | A pump losing operating margin to real-world piping resistance. |
| **2. Line restriction** | Hoses twisted and kinked with use. | Untwisted and rerouted the hoses. | A valve, flexible hose, or manifold restricting a branch. |
| **3. Height & trapped air** | Pump-to-torch height and trapped air. | Purged the lines with shop air. | Air-bound loops and static height in piping runs. |
| **4. Worn fluid** | Old coolant cooled less on every pass. | Replaced the coolant; taught shop technicians the causes and equipment limits. | Worn heat-transfer fluid reducing heat rejection. |

---

## 6. Back-Out Plan

Write this before work starts. If any gate fails, or the system does not return to its expected state, stop and execute the back-out.

| Item | Entry |
| :--- | :--- |
| **Trigger** | `[Which gate failure or reading triggers back-out]` |
| **Steps to return to the last known-good state** | `[Numbered steps]` |
| **Who decides** | `[Role]` |
| **Notifications** | `[Who is told, and how]` |
| **Time limit** | `[Maximum time before back-out is mandatory]` |

---

## 7. Post-Work Verification & Audit Log

A procedure is complete when the next qualified technician can follow it without guessing, and the result is logged as an auditable record. Teach the fix with a live demonstration first, then written step-by-step procedures. Recurring problems trigger a root-cause review before the runbook is closed.

| Execution ID | Date | System / Asset | Gate Status | Verified Cause & Action | Sign-Off / Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `MOP-YYYYMMDD-01` | `[YYYY-MM-DD]` | `[Asset / loop ID]` | `[Passed / Backed out]` | `[Measured restriction + corrective action]` | `[Training done; review closed]` |
| *Example entry (illustration only, not a real record)* | `—` | `Closed-loop cooling reference` | `—` | `4 loop variables isolated; hoses rerouted, air purged, coolant replaced` | `Shop technicians trained on equipment limits` |

---

*Template by Christopher Terry · [chrisjterryit.github.io](https://chrisjterryit.github.io). Adapt to your site's energy control program and change-management policy.*
