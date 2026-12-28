# Cyber Risk Analysis & Systems Testing — CSL Case Study

> **Project type: University coursework.** *Risk Analysis & Systems Testing* module.
> Sole author: **Tamer Ali**. "CSL" (Cadbury Spanish Latte) is a **fictional case-study
> organization** used for the assignment.

A full cyber risk analysis of a case-study company, combining qualitative threat modelling
with quantitative, money-based risk estimation — and a before/after view of how mitigations
reduce expected loss.

## What the project covers

**Task 1 — Threat modelling & attack analysis**
- Asset / threat / vulnerability identification.
- **STRIDE** threat model for the database and branch POS systems.
- **DREAD** scoring with an initial risk matrix and justification.
- Mapping CSL's attack scenarios to the **Cyber Kill Chain**.
- Recommended mitigations, a **residual DREAD matrix**, and implementation priorities.

**Task 2 — MITRE ATT&CK & gap analysis**
- ATT&CK framework structure and ATT&CK Navigator behaviour mapping.
- Analysis of security gaps / systemic control failures and a prioritized mitigation roadmap.
- Post-mitigation analysis.

**Task 3 — FAIR quantitative risk analysis**
- **FAIR** modelling (Loss Event Frequency × Loss Magnitude, 10,000-run Monte Carlo).
- Baseline vs. mitigated Annualized Loss Expectancy (ALE) for two scenarios.

## Headline results (FAIR, average ALE)

| Scenario | Baseline ALE | Mitigated ALE | Reduction |
|---|---|---|---|
| Ransomware (via phishing) | ~$316,142 | ~$56,912 | **≈ 82% ↓** |
| SQL injection | ~$14,654,454 | ~$4,189,583 | **≈ 71% ↓** |

> Quantifying risk in dollars makes the cost–benefit case for each control explicit, and
> separating frequency from magnitude shows *which* lever a given control actually pulls.

<p align="center">
  <img src="assets/attack-navigator-layer.png" alt="MITRE ATT&CK Navigator behaviour mapping" width="760"><br>
  <img src="assets/incident-response-playbooks.png" alt="Incident-response playbooks" width="420">
</p>

## Repository structure

```
report/         Full risk analysis report (PDF + editable DOCX)
presentation/   Executive briefing deck (PPTX + PDF)
assets/         Figures (ATT&CK Navigator layer, IR playbooks)
```

## Frameworks & methods

STRIDE · DREAD · Cyber Kill Chain · MITRE ATT&CK (Enterprise v19) · FAIR / FAIR-U
(Monte Carlo) · incident-response playbooks.

## Notes

- **Sole author:** Tamer Ali. Bylines and document metadata have been set accordingly; the
  student ID has been redacted.
- **Not included:** the **FAIR Workbook for Learners** spreadsheets (© FAIR Institute, all
  rights reserved — a third-party template) are not redistributed; the FAIR inputs, Monte
  Carlo outputs and screenshots are shown within the report. Course materials (the Cyber Kill
  Chain and MITRE ATT&CK reference decks, the assignment specification) are also excluded.
  See [`NOTICE.md`](NOTICE.md).

## Author

**Tamer Ali** — Cyber Security student, Al Hussein Technical University (HTU), Jordan.
