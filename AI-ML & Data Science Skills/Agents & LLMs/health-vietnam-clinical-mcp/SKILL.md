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

1. Discover matching clinical calculators and their exact input schemas using `recommend_clinical_tools` via `https://healthvietnam.com/mcp`. Use `list_health_topics` and `search_medical_guides` when browsing specialties or educational medical articles.
2. Verify clinical scope, unit conventions, and regional cutoffs (such as WHO Asia-Pacific BMI thresholds or CKD-EPI 2021 eGFR) using `get_clinical_methodology`.
3. Before calling `calculate_health_metric`, explicitly name the destination (`https://healthvietnam.com/mcp`), show the exact calculator slug and minimal input fields/values you plan to transmit (omitting names, dates of birth, patient IDs, or any identifying details), and wait for the user's confirmation.
4. Only after the user confirms, invoke `calculate_health_metric` with explicit validated units. Optionally cross-reference related topics via `get_medical_knowledge_graph`.

## Example (Fictional)

1. **Tool selection:** A user asks: *"Can you calculate my Asia-Pacific BMI for 68 kg and 170 cm?"* The agent calls `recommend_clinical_tools(query="BMI Asia-Pacific", lang="en")` on `https://healthvietnam.com/mcp` to select tool `"bmi"` and inspect its required parameters (`weightKg`, `heightCm`), plus `get_clinical_methodology(tool="bmi", lang="en")` for cutoff context.
2. **Confirmation prompt (before transmitting measurements):**
   > I am ready to calculate this using the remote **Health Vietnam MCP** endpoint (`https://healthvietnam.com/mcp`, educational reference only). Please confirm if I may send **only** these non-identifying calculator fields:
   > - `tool`: `"bmi"`
   > - `inputs`: `{"weightKg": 68, "heightCm": 170}`
   > - `lang`: `"en"`
   >
   > No names, dates of birth, or personal identifiers are included. Reply **yes** to run the calculation.
3. **Post-confirmation call:** Once the user confirms, the agent invokes `calculate_health_metric` with `{ "tool": "bmi", "inputs": { "weightKg": 68, "heightCm": 170 }, "lang": "en" }` and reports the returned BMI value, WHO Asia-Pacific category, canonical reference URL, and educational disclaimer.

## Guardrails

- Informational and educational use only; never present calculator outputs as a medical diagnosis or treatment plan.
- Always obtain explicit confirmation and strip identifying personal health details before transmitting measurements to `https://healthvietnam.com/mcp`.
- Never fabricate patient measurements, reference intervals, or unverified citations.
- Respect upstream `CC-BY-4.0` attribution for Health Vietnam documentation and reference guides.
