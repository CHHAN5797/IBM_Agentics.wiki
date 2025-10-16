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

*Results section forthcoming: summary statistics, cross-DAO comparisons, and visual alignment distributions.*
