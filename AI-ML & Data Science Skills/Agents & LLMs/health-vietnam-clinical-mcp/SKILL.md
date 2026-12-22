---
name: "Health Vietnam Clinical MCP"
description: "Query evidence-referenced multilingual health guides, WHO Asia-Pacific nutrition/BMI calculators, lab unit checks, and clinical methodology over Health Vietnam's zero-auth Remote MCP."
author: "healthvietnam"
source: "https://github.com/healthvietnam/healthvietnam.com"
---

# Instructions

Use this skill when an agent needs verified clinical calculator outputs, WHO Asia-Pacific anthropometric cutoffs, SI/conventional lab-unit guidance, or multilingual Southeast Asian health topic navigation.

## Upstream references

- Source repository & 5 installable `SKILL.md` skills (CC BY 4.0): https://github.com/healthvietnam/healthvietnam.com
- Calculator methodology reference: https://github.com/healthvietnam/healthvietnam.com/blob/main/HEALTH-CALCULATORS.md
- Zero-auth Remote Streamable HTTP MCP endpoint: https://healthvietnam.com/mcp
- Archived dataset DOI: https://doi.org/10.5281/zenodo.25181432

## Workflow

1. Discover available calculators or health topics with `list_health_topics` and `search_medical_guides` via `https://healthvietnam.com/mcp`.
2. Verify clinical scope, unit conventions, and regional cutoffs (such as WHO Asia-Pacific BMI thresholds or CKD-EPI 2021 eGFR) using `get_clinical_methodology` before running calculations.
3. Compute deterministic scores with `calculate_health_metric` using explicit units and inputs provided by the user.
4. Cross-reference related conditions, nutrition concepts, and 8-language/15-language terminology via `get_medical_knowledge_graph`.

## Guardrails

- Informational and educational use only; never present calculator outputs as a medical diagnosis or treatment plan.
- Never fabricate patient measurements, reference intervals, or unverified citations.
- Respect upstream `CC-BY-4.0` attribution for Health Vietnam documentation and reference guides.
