# **DAO AI: Evaluating Collective Decision-Making through Agentic AI in Decentralized Governance**

---

## **1. Description**

In decentralized autonomous organizations (DAOs), governance proposals are presented as natural-language texts, inviting token holders to collectively deliberate and vote on policy or protocol changes. These decisions represent one of the most transparent and large-scale manifestations of collective intelligence in digital economies.

The goal of this project is to empirically evaluate whether agentic AI systems can replicate or improve the quality of collective decision-making in decentralized governance.  
By systematically comparing AI-simulated votes with real human voting outcomes across thousands of DAO proposals, the study investigates how closely AI aligns with both the distribution of governance power (token-weighted decisions) and the collective consensus of individual voters.

This project introduces **DAO AI**, an agentic governance analysis framework that simulates autonomous decision-making on DAO proposals and systematically compares it with real-world collective outcomes by multiple token holders. Built upon a multi-agent orchestration system using the MCPs, DAO AI deploys a network of specialized agents that gather and reason over heterogeneous evidence, including proposal metadata (Snapshot MCP), forum discourse (Forum MCP), on-chain activity (BigQuery MCP), and token fundamentals (CoinMarketCap MCP). The pipeline currently spans over 3,383 governance proposals across eight major DAOs such as Aave, Uniswap, and Lido. Each agent contributes context-specific insights, allowing the system to infer the most rational stance among multiple governance options.

By integrating language-based reasoning, multi-modal analytics, and decentralized governance data, DAO AI provides a scalable experimental testbed for studying how agentic AI systems can participate in—and potentially improve—the efficiency of collective decision-making in open digital organizations.

---

## **2. MCPs and Data Sources**

DAO AI operates through a modular multi-agent architecture implemented via the MCP framework. Each MCP functions as an autonomous data-gathering and reasoning micro-agent specialized for a particular context of DAO governance. The system currently integrates the following principal MCPs:

> ### **1) Snapshot MCP (Governance Metadata)**
> **Source:** Snapshot.org (https://snapshot.org) API  
> **Data:** Proposal titles, full texts, author, voting options, vote distributions, participation metrics, and temporal information (creation, start, and end times).  
> **Purpose:** Serves as the anchor record for each governance decision, providing both the textual basis for the AI’s reasoning and the empirical outcome (final community vote result) for evaluation.

> ### **2) Governance Forum MCP (Discourse)**
> **Source:** DAO forums (e.g., Aave, Lido, Uniswap).  
> **Data:** Thread-level discussions from token holders participating in proposal deliberations.  
> **Purpose:** Captures *qualitative reasoning and collective sentiment* preceding each vote. Sentiment and stance analysis quantifies tone, polarization, and support dynamics in community discourse.

> ### **3) Voting Dynamics MCP (Temporal Participation Analysis)**
> **Source:** Snapshot.org voting history endpoint  
> **Data:** Individual voting records including voter addresses, voting power, timestamps, and selected options.  
> **Purpose:** Identifies temporal structures in participation dynamics—lead ratios, spike indices, and participation asymmetries across the voting window.

---

## **3. Methodology**

To evaluate the potential effectiveness of agentic AI in DAO governance, we compare the AI-simulated decisions with actual collective outcomes at both the proposal and voter levels.  
The framework measures **alignment** — the degree to which AI and human decisions coincide across governance outcomes — at two complementary scales:

1. **Token-weighted alignment** — whether the AI’s choices align with the distribution of voting power (token majority).  
2. **Headcount alignment** — whether the AI’s choices align with the majority of individual voters (democratic consensus).

---

### **3.1 Token-weighted Alignment Measures**

Let proposals be indexed by \(p\) and voters by \(i\).  
Let \(w_{i,p}\) denote the voting power of voter \(i\) on proposal \(p\), and \(T_{p} = \sum_{i} w_{i,p}\) the total voting power cast.  
Let \(\text{vote}_{i,p}\) denote the voter’s selection, \(\text{final}_{p}\) the winning option, and \(\text{AI}_{p}\) the option chosen by the agentic AI system.

#### (a) Token-weighted Alignment per Proposal

$$
S_{p} = \frac{\sum_{i} w_{i,p}\,\mathbf{1}\big[\text{vote}_{i,p} = \text{final}_{p}\big]}{T_{p}}
$$

\(S_p\) measures the fraction of total voting power that supported the winning outcome.  
When \(S_p = 1\), it indicates **complete consensus**—all voting power supported the winning option.  
When \(S_p = 0.5\), it reflects a **balanced or highly contested** decision.

---

#### (b) AI Token-weighted Alignment per Proposal

$$
A^{AI}_{p} =
\frac{\sum_{i} w_{i,p}\,\mathbf{1}\big[\text{vote}_{i,p} = \text{AI}_{p}\big]}{T_{p}}
$$

\(A^{AI}_{p}\) measures the share of total token-weighted voting power that voted the same way as the AI in each proposal.

---

#### (c) Average AI Alignment Across Proposals

$$
\overline{A}^{AI} = \frac{1}{|P|} \sum_{p \in P} A^{AI}_{p}
$$

\(\overline{A}^{AI}\) represents the **overall degree to which the AI’s simulated decisions align with the majority of token-weighted voting power** across all DAO proposals.  
It provides a holistic benchmark of the AI’s consistency with the economic majority in DAO governance.

---

#### (d) Voter-level Token-weighted Benchmark

$$
\tilde{A}_{i} =
\frac{\sum_{p \in P_{i}} w_{i,p}\,\mathbf{1}\big[\text{vote}_{i,p} = \text{final}_{p}\big]}
     {\sum_{p \in P_{i}} w_{i,p}}
$$

\(\tilde{A}_{i}\) measures how much of voter \(i\)’s token-weighted influence typically aligned with the winning outcomes across all proposals they participated in.  
\( |P_i| \) denotes the number of proposals that voter \(i\) has voted on.

---

### **3.2 Headcount-based Alignment Measures**

To evaluate the AI’s decisions relative to individual human voters, we define analogous metrics in headcount scale (unweighted by tokens).

#### (a) AI Headcount Alignment per Proposal

$$
H^{AI}_{p} =
\frac{\big|\{ i : \text{vote}_{i,p} = \text{AI}_{p} \}\big|}{N^{\text{voters}}_{p}}
$$

\(H^{AI}_{p}\) represents the fraction of individual voters whose choice matched the AI’s choice.

---

#### (b) Human Headcount Alignment per Voter

$$
\hat{A}_{i} =
\frac{1}{|P_{i}|}
\sum_{p \in P_{i}} \mathbf{1}\big[\text{vote}_{i,p} = \text{final}_{p}\big]
$$

\(\hat{A}_i\) measures the proportion of proposals in which voter \(i\) voted for the winning option—i.e., the share of times their vote aligned with the collective final decision.

---

### **3.3 Evaluation Framework**

To determine whether the AI behaves more like the **token-weighted majority** or the **average human voter**,  
we compare the aggregate AI alignment \(\overline{A}^{AI}\) with the distribution of human alignments \(\tilde{A}_i\):

$$
\overline{A}^{AI} \quad \text{vs.} \quad
\text{mean}(\tilde{A}_i),\; \text{median}(\tilde{A}_i)
$$

- If \( \overline{A}^{AI} > \text{median}(\tilde{A}_i) \):  
  The AI is **more often aligned with the dominant token-weighted decisions** than the typical human voter.

- If \( \overline{A}^{AI} < \text{median}(\tilde{A}_i) \):  
  The AI is **less aligned with collective voting power**, behaving more idiosyncratically or contrarian to majority preferences.

---

### **3.4 Interpretation**

| Metric | Level | Meaning |
|---------|--------|----------|
| \(S_p\) | Proposal-level | Share of total voting power supporting the winning outcome |
| \(A^{AI}_p\) | Proposal-level | Share of total voting power aligned with the AI’s choice |
| \(\overline{A}^{AI}\) | Global (AI average) | Overall AI alignment with token-weighted majorities across all proposals |
| \(\tilde{A}_i\) | Human-level | Voter-level average token-weighted alignment with winning outcomes |
| \(H^{AI}_p, \hat{A}_i\) | Headcount-level | AI and human alignment at individual (unweighted) scale |
| Comparison | Evaluation | Determines whether AI aligns more with token power or with average voters |

---

**In summary:**  
\(\overline{A}^{AI}\) serves as a benchmark for the AI’s consistency with the economic majority (token-based consensus), while \(\tilde{A}_i\) and \(\hat{A}_i\) capture human alignment at token and headcount scales.  
By comparing these measures, DAO AI quantitatively assesses whether agentic AI behaves more like a **rational delegate** (aligned with token-weighted power) or a **democratic participant** (aligned with the majority of voters) in decentralized governance.

---
## **4. Results**

This section presents the empirical evaluation of DAO AI’s alignment with collective human voting outcomes.  
We report results across three complementary dimensions: (i) **proposal-level agreement**, (ii) **voter-level agreement**, and (iii) **token-weighted majority alignment**, following the framework proposed by Capponi (2024)\*.

---

### **4.1 Evaluation Overview**

The dataset comprises 3,383 governance proposals across eight major DAOs (Aave, Uniswap, Lido, Balancer, Arbitrum, 1inch, Metis, and Aura).  
Each proposal includes both AI-simulated and realized human voting outcomes, along with individual-level voting records (addresses, voting power, and choices).

We classify all proposals into three groups:

- **Binary (Change)**: Proposals introducing protocol or parameter modifications.  
- **Binary (No Change)**: Proposals maintaining the status quo.  
- **Multi-option**: Proposals presenting more than two possible actions, often including a “No Change” or “Abstain” option.

This stratification allows consistent evaluation of AI–human agreement under different governance contexts.

---

### **4.2 Agreement Between AI and Human Decisions (Proposal-level)**

To assess how frequently the AI and human communities reached the same decision, we compute proposal-level agreement rates across three cases:

1. **Binary (Change)** — Percentage of times AI agreed with the human decision when the proposal involved a protocol change.  
2. **Binary (No Change)** — Percentage of times AI agreed with the human decision when the proposal preserved the status quo.  
3. **Multi-option (No Change)** — Percentage of times AI agreed with the human decision when no change was implemented under a multi-choice setting.

These metrics capture the frequency of alignment between AI-simulated and realized community outcomes, disaggregated by proposal type.

---

### **4.3 Agreement with Final Governance Outcomes**

To evaluate whether AI behaves comparably to human voters, we compute the proportion of times each participant’s vote matched the final decision outcome.

For each human voter \( i \):
$$
A_i^{\text{final}} = \frac{1}{|P_i|} \sum_{p \in P_i} \mathbf{1}\big[\text{vote}_{i,p} = \text{final}_{p}\big],
$$

where \( P_i \) is the set of proposals that voter \( i \) participated in.  
The average human agreement rate is then

$$
\overline{A}^{\text{human}} = \frac{1}{N} \sum_i A_i^{\text{final}}.
$$

For the AI agent, we compute the fraction of proposals in which its decision matched the realized DAO outcome:

$$
\overline{A}^{\text{AI}} = \frac{1}{|P|} \sum_{p \in P} \mathbf{1}\big[\text{AI}_{p} = \text{final}_{p}\big].
$$

If \( \overline{A}^{\text{AI}} > \overline{A}^{\text{human}} \), this indicates that the AI’s simulated decisions are more frequently consistent with realized DAO outcomes than the average voter,  
providing evidence that an AI agent could potentially **replicate or substitute** a typical voter’s judgment in decentralized governance.

---

### **4.4 Agreement with Majority (Token-weighted Alignment)**

Beyond binary agreement, we examine whether AI aligns with the **economic majority**—that is, the side with the most voting power.

For each proposal \(p\):
$$
A^{AI}_{p} = \frac{\sum_i w_{i,p}\,\mathbf{1}\big[\text{vote}_{i,p} = \text{AI}_{p}\big]}{T_p}, \qquad
S_p = \frac{\sum_i w_{i,p}\,\mathbf{1}\big[\text{vote}_{i,p} = \text{final}_{p}\big]}{T_p}.
$$

The mean token-weighted AI alignment across proposals is then

$$
\overline{A}^{AI} = \frac{1}{|P|} \sum_{p \in P} A^{AI}_{p}.
$$

Comparing \( \overline{A}^{AI} \) with the distribution of human-level token alignments

$$
\tilde{A}_i = \frac{\sum_{p \in P_i} w_{i,p}\,\mathbf{1}\big[\text{vote}_{i,p} = \text{final}_{p}\big]}{\sum_{p \in P_i} w_{i,p}},
$$

we can assess whether the AI is more closely aligned with token-weighted consensus than the average human voter.  
A higher \( \overline{A}^{AI} \) suggests that the AI behaves like a **rational delegate**, reflecting aggregate token preferences.

---
### **4.5 Comparative Summary Table**

The following tables summarize AI–human alignment results across different evaluation dimensions.  
Empirical values (Humans, AI, Difference) will be filled after computation.

---

#### **(a) Agreement Breakdown by Proposal Type**

| Metric | Description | Humans (avg) | AI | Difference |
|---------|--------------|--------------|----|-------------|
| Agreement (binary, change = yes) | % of times AI agreed with humans on change-type binary proposals | — | — | — |
| Agreement (binary, change = no) | % of times AI agreed with humans on no-change-type binary proposals | — | — | — |
| Agreement (multi-option, change = yes) | % of times AI agreed with humans on change-type multi-option proposals | — | — | — |
| Agreement (multi-option, change = no) | % of times AI agreed with humans on no-change-type multi-option proposals | — | — | — |
| Agreement w/ final decision | % of times aligned with realized DAO outcomes | — | — | — |
| Agreement w/ majority (token-weighted) | % of times aligned with token-majority outcomes | — | — | — |

---

#### **(b) Token-weighted Alignment Summary**

| Metric | Description | Mean | Median | 25–75% IQR |
|---------|--------------|------|--------|-------------|
| \( \overline{A}^{AI} \) | Average token-weighted alignment of AI decisions | — | — | — |
| \( \tilde{A}_i \) (Human avg) | Average token-weighted alignment of human voters | — | — | — |
| Difference (\( \overline{A}^{AI} - \text{median}(\tilde{A}_i) \)) | Gap in alignment between AI and typical voter | — | — | — |

---

#### **(c) Category-level Breakdown (By Proposal Theme)**

| Category | # of Proposals | Agreement (AI vs Human) | Agreement w/ Final Decision | Token-weighted Alignment (\( \overline{A}^{AI} \)) | Human Avg (\( \tilde{A}_i \)) | Difference |
|-----------|----------------|--------------------------|------------------------------|---------------------------------|-------------------|-------------|
| Treasury / Funding | — | — | — | — | — | — |
| Parameter Change | — | — | — | — | — | — |
| Governance Rules | — | — | — | — | — | — |
| Incentives / Rewards | — | — | — | — | — | — |
| Technical Upgrades | — | — | — | — | — | — |
| Tokenomics | — | — | — | — | — | — |
| DAO Operations | — | — | — | — | — | — |
| Ecosystem Partnerships | — | — | — | — | — | — |
| Miscellaneous | — | — | — | — | — | — |

---

#### **(d) Cross-Protocol Comparison**

| DAO / Protocol | # of Proposals | AI–Human Agreement (%) | Token-weighted Alignment (\( \overline{A}^{AI} \)) | Human Avg (\( \tilde{A}_i \)) | Difference |
|----------------|----------------|-------------------------|--------------------------------|-------------------|-------------|
| Aave | — | — | — | — | — |
| Uniswap | — | — | — | — | — |
| Lido | — | — | — | — | — |
| Balancer | — | — | — | — | — |
| Arbitrum | — | — | — | — | — |
| 1inch | — | — | — | — | — |
| Metis | — | — | — | — | — |
| Aura | — | — | — | — | — |

---

#### **(e) Summary Interpretation**

These tables collectively evaluate the extent to which the agentic AI’s simulated decisions:
- Align with human voting outcomes under both **binary** and **multi-option** governance structures,  
- Reflect the **final DAO decision** and the **token-weighted majority**, and  
- Exhibit consistent performance across **proposal categories** and **protocols**.

A higher alignment rate for AI relative to human voters suggests that **AI agents can serve as rational, data-driven delegates**, potentially improving the efficiency and coherence of decentralized governance.
---