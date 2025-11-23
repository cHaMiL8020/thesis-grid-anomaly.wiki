
This looks close to a PNG diagram but renders directly in GitHub.

---

# ✅ OPTION 3 — Two-Column Hybrid (If you want “Learning vs Reasoning” separation)

```markdown
```mermaid
flowchart LR

subgraph Left["Learning Pipeline"]
    A1[Data Layer]
    A2[Preprocessing]
    A3[dCeNN Encoder]
    A4[ELM Heads]
    A5[Raw Anomalies]
end

subgraph Right["Reasoning + Finance"]
    B1[ASP Filtering]
    B2[Refined Anomalies]
    B3[Finance Mapping]
end

A1 --> A2 --> A3 --> A4 --> A5 --> B1 --> B2 --> B3
