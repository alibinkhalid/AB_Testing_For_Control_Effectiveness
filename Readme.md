# A/B Testing for Audit – Control Effectiveness Testing

## Overview

This repository demonstrates how **A/B testing** can be applied in an **Internal Audit context** to evaluate the **operating effectiveness of internal controls** using data analytics.

Unlike marketing or product optimisation, A/B testing in Audit is used **strictly as an evidence‑gathering technique** to support conclusions about whether a revised or alternative control performs differently from an existing control.

This example uses **synthetic data** and **Orange 3** (visual analytics) to illustrate the approach end‑to‑end.

---

## Business Context / Need

Management has implemented a **revised control** to address control weaknesses identified in a prior audit or risk assessment.  
Internal Audit is required to assess whether this revised control is:

- Operating as intended, and  
- More effective than the legacy control in reducing control failures or exceptions.

Traditional audit testing (sampling, walkthroughs, observation) provides **point‑in‑time evidence**.  
Data‑driven A/B testing provides **population‑level, outcome‑based evidence**, strengthening audit assurance.

---

## Audit Use Case

**Use Case:** Control Effectiveness Testing (Operating Effectiveness)

**Scenario:**
- A legacy control (Control A) is in place.
- A revised control (Control B) has been implemented.
- Both controls have been applied to comparable transactions.

**Audit Question (The “Ask”):**

> Does Control B reduce the rate of control exceptions compared to Control A?

---

## Objective

The objective of this analysis is to **determine whether there is a statistically significant difference in control exception rates** between Control A and Control B.

This supports:
- Audit conclusions on operating effectiveness
- Control reliance decisions
- Validation of management remediation

---

## Hypotheses

### Null Hypothesis (H₀)

> There is **no difference** in control exception rates between Control A and Control B.

### Alternative Hypothesis (H₁)

> There **is a difference** in control exception rates between Control A and Control B.


---

## Data Description

The dataset used in this analysis is **synthetic but audit‑realistic**, designed to simulate transaction‑level control testing.

### Dataset Size
- **5,000+ transactions**

### Columns

| Column Name | Type | Description |
|------------|------|-------------|
| `Transaction_ID` | Categorical | Unique identifier for each transaction |
| `Control_Variant` | Categorical (`A`, `B`) | Indicates which control was applied |
| `Control_Exception_Flag` | Binary (0/1) | `1` = control exception (failure), `0` = effective operation |
| `Transaction_Amount` | Numeric | Transaction value (risk exposure driver) |
| `Processing_Day` | Integer | Day of processing within audit window |
| `Business_Unit` | Categorical | Business unit processing the transaction |

Only fields relevant to **control effectiveness** are included. No optimisation or revenue metrics are used.

![Control Exception A/B Test – Sample Data](AB_Sample_Data.png)   
*Figure 1: Sample Data.

---

## Methodology

1. Load the dataset into **Orange 3**.
2. Configure the analysis as follows:
   - **Variable:** `Control_Exception_Flag`
   - **Subgroup:** `Control_Variant`
3. Use the **Box Plot** widget to:
   - Visually compare control exception rates.
   - Perform an appropriate statistical test.
   
![Control Exception A/B Test – Orange Workflow](AB_Test_Workflow.png)   
*Figure 2: Overall Workflow.


### Statistical Test Used

- **Chi‑square test of independence**
- Appropriate because:
  - Outcome is categorical (exception vs no exception),
  - Groups are categorical (Control A vs Control B).

---

## Results (Orange Output)

### Visual Comparison

The Box Plot shows:
- Control A has a **higher proportion of control exceptions**.
- Control B has a **lower proportion of control exceptions**.



---

### Statistical Result

Orange reports:


Chi-square = 58.91
p-value < 0.001
Degrees of freedom = 1

![Control Exception A/B Test – Orange Workflow](AB_Results.png)   
*Figure 2: Comparison of control exception rates between Control A and Control B using Orange Box Plot.


---

## Interpretation

- The p‑value is well below the conventional 0.05 threshold.
- The null hypothesis is **rejected**.
- There is a **statistically significant association** between control design and control exceptions.
- **Control B is associated with fewer exceptions than Control A**.

This provides population‑level evidence that Control B operates more effectively within the assessed period and scope.

---

## Audit Conclusion

Based on population‑level analysis of more than 5,000 transactions, there is statistically significant evidence that the revised control (Control B) is associated with a lower rate of control exceptions compared to the legacy control (Control A). This supports the conclusion that Control B demonstrates improved operating effectiveness, subject to ongoing monitoring, governance oversight, and professional judgement.

---

## Key Takeaways

- A/B testing can be applied in Internal Audit **when framed as control‑effectiveness evaluation**, not optimisation.
- Binary, risk‑linked outcomes (e.g. control exceptions) are ideal for this technique.
- Population‑level analysis strengthens audit evidence beyond traditional sampling.
- Statistical significance supports — but does not replace — auditor judgement.
- Results should be used as **audit evidence**, not as management decision authority.

---

## Important Notes

- This example uses **synthetic data** for demonstration purposes.
- In real audits:
  - Management and governance approval is required.
  - Mandatory controls must not be withheld.
  - Ethical and regulatory constraints apply.
- A/B testing should complement, not replace, traditional audit procedures such as walkthroughs and design assessment.

---

## Tools Used

- **Orange 3** – visual analytics and statistical testing
- **Python** – synthetic data generation

---

## Intended Audience

- Internal Auditors
- Audit Analytics / Data Analytics teams
- Risk and Assurance professionals
- Learning and demonstration use cases

---

## Disclaimer

This repository is provided for **educational and illustrative purposes only** and does not constitute audit advice or formal assurance.

