# Making Decisions Visible  
## Designing View Layers That Turn AI Analysis into Action

---

## 1. Introduction

Many AI and data analysis projects succeed in building
advanced models and accurate predictions.

Numbers are produced.
Charts are generated.
Reports are delivered.

Yet decisions remain unchanged.

In meetings, familiar questions repeatedly surface:
- “What is this actually telling us?”
- “Where should we look to decide?”
- “What should we do next based on this result?”

The core problem is not analytical accuracy,
but the absence of **intentional design for interpretation and display**.

---

## 2. Why Analysis Fails to Influence Decisions

In many AI PoCs, visualization is treated as:
- The final step
- A secondary task
- A cosmetic layer

In reality, however,
humans always make decisions based on
**what is presented to them**.

The same data can lead to entirely different judgments
depending on whether it is shown as:
- A table
- A network
- A flow
- A time series

Display is not neutral.
It actively shapes understanding.

---

## 3. What Is a View Layer?

This document approaches visualization as a **first-class agent**.

A View Agent:
- Contains no analytical logic
- Maintains no internal state
- Yet operates closest to human decision-making

Its responsibility is not computation,
but **translation**.

It transforms analytical outputs
into structures that invite interpretation and action.

---

## 4. Design Philosophy

Key principles include:

### Separation from Analysis
View logic must be independent from analytical logic.

### Perspective Switching
Different views reveal different decision-relevant structures.

### Reinterpretability
Visualizations should allow multiple readings,
not enforce a single conclusion.

---

## 5. Why Display Determines Judgment

Between numbers and decisions lies a cognitive gap.

Effective view design:
- Reduces cognitive load
- Aligns with human perception
- Makes trade-offs visible
- Clarifies what questions should be asked next

The role of a View Agent is
to bridge this gap deliberately.

---

## 6. Representative View Modes

Common view patterns include:
- Tables, bar charts, and line graphs
- Networks, Sankey diagrams, and heatmaps
- Trees, sunbursts, and hierarchical layouts
- Keyword clouds and relational maps

Each mode supports different types of decisions.

---

## 7. System Architecture Overview

A typical View Agent architecture includes:
- Lightweight server components
- HTML templates and client-side visualization libraries
- Metadata-driven view switching
- Loose coupling with upstream AI agents

The emphasis is simplicity and adaptability,
not analytical complexity.

---

## 8. Implementation Approach

A minimal implementation may involve:
- A lightweight backend (e.g., Flask)
- Template-based rendering
- JavaScript visualization frameworks
- APIs that accept structured outputs from other agents

The View Agent remains replaceable and modular.

---

## 9. Design Considerations

Important cautions include:
- Do not treat visualization as decoration
- Avoid fixing interpretations too early
- Design for evolution from PoC to production

The goal is not prettier charts,
but **clearer decisions**.

---

## 10. Conclusion

A View Agent is not a visualization tool.
It is an **interpretation layer**.

By designing views explicitly,
AI outputs become understandable,
discussable,
and actionable.

This document positions view design
as the final, critical step
in turning AI analysis into real-world decisions.


## About This Document

This repository contains generalized and abstracted design notes
based on real-world system development experience.
All examples are intentionally anonymized.
This is not a production implementation.

## System Map

This repository is one component of a broader
**contract-first AI decision system architecture**.

For the overall structure, layer definitions, and reading paths,
see the system-level map:

👉 **AI Decision System Map**  
https://github.com/masao-watanabe-ai/ai-decision-system-map
