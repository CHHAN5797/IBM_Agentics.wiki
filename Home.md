# **DAO AI: Evaluating Collective Decision-Making through Agentic AI in Decentralized Governance**

---

## **1. Description**

In decentralized autonomous organizations (DAOs), governance proposals are presented as natural-language texts, inviting token holders to collectively deliberate and vote on policy or protocol changes. These decisions represent one of the most transparent and large-scale manifestations of collective intelligence in digital economies.

The goal of this project is to empirically evaluate whether agentic AI systems can replicate or improve the quality of collective decision-making in decentralized governance.
By systematically comparing AI-simulated votes with real human voting outcomes across thousands of DAO proposals, the study investigates how closely AI aligns with both the distribution of governance power (token-weighted decisions) and the collective consensus of individual voters.

This project introduces DAO AI, an agentic governance analysis framework that simulates autonomous decision-making on DAO proposals and systematically compares it with real-world collective outcomes by multiple token holders. Built upon a multi-agent orchestration system using the MCPs, DAO AI deploys a network of specialized agents that gather and reason over heterogeneous evidence. Each is responsible for distinct data modalities, including proposal metadata (Snapshot MCP), forum discourse (Forum MCP), on-chain transaction activity (BigQuery MCP), and token fundamentals (CoinMarketCap MCP). The pipeline currently spans over 3,383 governance proposals across major 8 DAOs such as Aave, Uniswap, and Lido. Each agent contributes context-specific insights, allowing the system to infer the most rational stance among multiple governance options.

By integrating language-based reasoning, multi-modal analytics, and decentralized governance data, DAO AI provides a scalable experimental testbed for studying how agentic AI systems can participate in, and potentially improve, the efficiency of collective decision-making in open digital organizations.

---

## **2. MCPs and Data Sources**

DAO AI operates through a modular multi-agent architecture implemented via the MCP framework. Each MCP functions as an autonomous data-gathering and reasoning micro-agent specialized for a particular context of DAO governance. The system currently integrates six principal MCPs, summarized as follows:

> ### **1) Snapshot MCP (Governance Metadata)**
> Source: Snapshot.org (https://snapshot.org) API  
> **Data collected:** Proposal titles, full texts, author, voting options, vote distributions, participation metrics (voter counts, voting timing, voting power statistics), and temporal information (proposal creation, start, and end times).  
> **Purpose:** Serves as the anchor record for each governance decision. This provides both the textual basis on which the agentic model reasons and the empirical outcome (the final community vote result) used for comparative evaluation against AI-simulated decisions.

> ### **2) Governance Forum MCP (Discourse)**
> Source: DAO discussion forums and governance platforms (e.g., Aave Governance (https://governance.aave.com/), Lido Finance Governance (https://lido.fi/governance))  
> **Data collected:** Thread-level texts written by token holders participating in governance discussions.  
> **Purpose:** Captures the *qualitative reasoning and collective deliberation process* preceding each vote.  
> By performing **sentiment and stance analysis** (supportive, neutral, or opposing) on token-holder comments, this MCP quantifies the tone, polarization, and support dynamics in community discourse, providing a linguistic signal that complements quantitative voting data.

> ### **3) Voting Dynamics Analysis MCP (Temporal Patterns of Collective Decision-Making)**
> Source: Snapshot.org (https://snapshot.org) API — *voting history endpoint*  
> **Data collected:** Individual voting records including voter addresses, voting power, timestamps, and selected options for each proposal.  
> **Purpose:** Analyzes how collective decisions unfold over time and identifies structural patterns in participation dynamics.  
> This MCP computes metrics such as:  
> 1. Lead ratio — whether a small subset of voters accumulated more than 50% of total voting power early in the process  
> 2. Spike index — the magnitude of sudden surges in voting activity  
> 3. Follow-up ratio — the extent to which later voters reinforce or oppose early trends  
> 4. Half-slope differential — the asymmetry between the first and second halves of the voting period  

---

## **3. Methodology**
To evaluate the potential effectiveness of agentic AI in DAO governance, we compare the AI-simulated decisions with the actual collective outcomes at both the proposal and voter levels.  
Rather than relying on post-vote market variables such as token price or TVL, the updated framework evaluates alignment, which is the degree to which AI and human decisions coincide across governance outcomes.

The evaluation proceeds in two complementary scales:

1. Token-weighted alignment measures whether the AI’s choices align with the distribution of voting power (majority tokens).  
2. Headcount alignment – measures whether the AI’s choices align with the majority of individual voters (democratic consensus).

### **3.1 Alignment Measures**

Let proposals be indexed by *p* and voters by *i*.  
Let *w<sub>i,p</sub>* denote the voting power of voter *i* on proposal *p*,  
and *T<sub>p</sub> = Σ<sub>i</sub> w<sub>i,p</sub>* be the total voting power cast on proposal *p*.  
Let *vote<sub>i,p</sub>* denote the voter’s selected option,  
*final<sub>p</sub>* the final winning option,  
and *AI<sub>p</sub>* the option chosen by the AI.

#### (a) Token-weighted Alignment per Proposal
$$
S_{p} \;=\; \frac{\sum_{i} w_{i,p}\,\mathbf{1}\{\,\text{vote}_{i,p} = \text{final}_{p}\,\}}{T_{p}}
$$

Measures the fraction of total voting power that supported the winning outcome.


#### (b) AI Token-weighted Alignment
$$
A^{\mathrm{AI}}_{p} \;=\; \frac{\sum_{i} w_{i,p}\,\mathbf{1}\{\,\text{vote}_{i,p} = \text{AI}_{p}\,\}}{T_{p}}
$$

Represents the share of total tokens that voted the same way as the AI.

### (c) Voter-level Token-weighted Benchmark

$$
\tilde{A}_{i} \;=\;
\frac{\sum_{p \in P_{i}} w_{i,p}\,\mathbf{1}\{\,\text{vote}_{i,p} = \text{final}_{p}\,\}}
     {\sum_{p \in P_{i}} w_{i,p}}
$$

Measures how much of a voter’s token share typically aligned with the winning outcomes.

---

### **3.2 Headcount-based Alignment (Voter-level Comparison)**

To evaluate AI relative to individual human voters, we define analogous measures in **headcount scale**.

#### (a) AI Headcount Alignment per Proposal

To evaluate AI relative to individual human voters, we define analogous measures in headcount scale.


$$
H^{\mathrm{AI}}_{p} \;=\; \frac{\#\{\,i \;:\; \text{vote}_{i,p} = \text{AI}_{p}\,\}}{N^{\text{voters}}_{p}}
$$

Fraction of voters whose choice matched the AI’s choice.

#### (b) Human Headcount Alignment per Voter

$$
\hat{A}_{i} \;=\; \frac{1}{\lvert P_{i}\rvert}\,\sum_{p \in P_{i}} \mathbf{1}\{\,\text{vote}_{i,p} = \text{final}_{p}\,\}
$$

Fraction of proposals in which voter \(i\) voted for the winning option.
---

### **3.3 Comparative Interpretation**

| Scale | AI Metric | Human Benchmark | Interpretation |
|--------|------------|------------------|----------------|
| **Token-weighted** | Ā<sup>AI</sup> | mean/median(Ã<sub>i</sub>) | AI vs *token majority*: does AI align with the governance power distribution? |
| **Headcount** | Ĥ<sup>AI</sup> | mean/median(Â<sub>i</sub>) | AI vs *voter majority*: does AI align with the average human participant? |

A higher Ā<sup>AI</sup> than median(Ã<sub>i</sub>) indicates that  
the AI tends to side with **the token-weighted majority**,  
while a higher Ĥ<sup>AI</sup> than median(Â<sub>i</sub>)  
suggests that AI aligns **more closely with the majority of individual voters.**

Together, these comparisons allow us to interpret whether Agentic AI behaves more like  
**a rational delegate of governance power** (token perspective)  
or **a representative of democratic consensus** (voter perspective).

---


## Evaluation Pipeline (Process Flow)

```mermaid
flowchart TD

A[Snapshot Proposals & Votes]
B[LLM Normalization]
C[Agentic AI Decision (AI_p)]
D[Proposal Metadata + Voter Data]
E[Merge: AI_p with DAO Proposals]
F1[Token-weighted Alignment]
F2[Headcount Alignment]
G1[Compute S_p, A_p^AI, \~A_i, \=A^AI]
G2[Compute H_p^AI, Â_i, \=H^AI]
H[Comparative Summary]
I[Outputs: proposal_alignment_stats.csv; voter_alignment_stats.csv; ai_vs_humans_summary.txt]

A --> B
B --> C

A --> D
C --> E
D --> E

E --> F1
E --> F2

F1 --> G1
F2 --> G2

G1 --> H
G2 --> H

H --> I


## **4. Results**



### old, etc, memos

> ### **3) DeFiLlama and CoinMarketCap MCP (Performance Metrics)**
> Source: DeFiLlama(https://defillama.com) (TVL) and CoinMarketCap(https://coinmarketcap.com) (Token Price) APIs  
> **Data collected:** Protocol-level token prices, total value locked (TVL), revenue, and trading volume time series; daily open–high–low–close (OHLC) data for each governance token.  
> **Purpose:** Quantifies the economic consequences of governance outcomes and provides the empirical basis for counterfactual market evaluation.  
> By comparing the **realized market response** following the community’s actual decision with the **simulated counterfactual response** that would have occurred under the agentic AI’s choice, this MCP pair enables direct estimation of how AI-assisted decision-making could have influenced protocol-level financial performance.

### **3.4 Implementation & Output Summary**

All metrics are computed automatically in the analysis pipeline:

| Output File | Contents | Key Columns |
|--------------|-----------|--------------|
| `proposal_alignment_stats.csv` | Proposal-level summary | `token_weighted_alignment_Sp`, `ai_token_weighted_alignment`, `ai_headcount_alignment` |
| `voter_alignment_stats.csv` | Voter-level alignment metrics | `avg_token_weighted_alignment`, `token_weighted_personal_alignment`, `headcount_agreement` |
| `ai_vs_humans_summary.txt` | Aggregate comparison summary | Ā<sup>AI</sup>, Ĥ<sup>AI</sup>, P(AI=final), mean/median of human metrics |

All calculations follow the formal definitions above, with full reproducibility ensured across proposals, voters, and DAO spaces.

---
