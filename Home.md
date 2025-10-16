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
To evaluate the potential effectiveness of agentic AI in DAO governance, we compare the AI-simulated decisions with the actual collective outcomes at both the proposal and voter levels. The framework evaluates alignment, which is the degree to which AI and human decisions coincide across governance outcomes.

The evaluation proceeds in two complementary scales:

1. Token-weighted alignment measures whether the AI’s choices align with the distribution of voting power (majority tokens).  
2. Headcount alignment – measures whether the AI’s choices align with the majority of individual voters (democratic consensus).

### **3.1 Alignment Measures**

Let proposals be indexed by *p* and voters by *i*.  
Let *w<sub>i,p</sub>* denote the voting power of voter *i* on proposal *p*, and *T<sub>p</sub> = Σ<sub>i</sub> w<sub>i,p</sub>* be the total voting power cast on proposal *p*.  
Let *vote<sub>i,p</sub>* denote the voter’s selected option, *final<sub>p</sub>* the final winning option, and *AI<sub>p</sub>* the option chosen by the AI.

#### (a) Token-weighted Alignment per Proposal
$$
S_{p} \=\ \frac{\sum_{i} w_{i,p}\*\mathbf{1}\big[\text{vote}_{i,p} = \text{final}_{p}\big]}{T_{p}}
$$

Measures the fraction of total voting power that supported the winning outcome.
When \( S_p = 1 \), it indicates complete consensus, meaning all voting power supported the winning option.  
When \( S_p = 0.5 \), it reflects a balanced or highly contested decision.


#### (b) AI Token-weighted Alignment
$$
A^{AI}_{p} = 
\frac{\sum_{i} w_{i,p}\,\mathbf{1}\big[\text{vote}_{i,p} = \text{AI}_{p}\big]}{T_{p}}
$$

This represents the overall degree to which the AI’s decisions align with the majority of token-weighted voting power across all proposals. It also represents the **share of total tokens that voted the same way as the AI.


### (c) Voter-level Token-weighted Benchmark

$$
\tilde{A}_{i} =
\frac{\sum_{p \in P_{i}} w_{i,p}\*\mathbf{1}\big[\text{vote}_{i,p} = \text{final}_{p}\big]}
     {\sum_{p \in P_{i}} w_{i,p}}
$$

Measures how much of a voter’s token share typically aligned with the winning outcomes. 

---

### **3.2 Headcount-based Alignment (Voter-level Comparison)**

To evaluate AI relative to individual human voters, we define analogous measures in headcount scale.

#### (a) AI Headcount Alignment per Proposal

$$
H^{AI}_{p} =
\frac{\big|\{ i : \text{vote}_{i,p} = \text{AI}_{p} \}\big|}
     {N^{\text{voters}}_{p}}
$$

Fraction of voters whose choice matched the AI’s choice.

#### (b) Human Headcount Alignment per Voter
$$
\hat{A}_{i} =
\frac{1}{\lvert P_{i}\rvert}\*
\sum_{p \in P_{i}} \mathbf{1}\big[\text{vote}_{i,p} = \text{final}_{p}\big]
$$

Fraction of proposals in which voter \(i\) voted for the winning option. \( \lvert P_i \rvert \) denotes the number of proposals that voter \( i \) has participated in.

---
---

## **4.3 AI Token-weighted Alignment and Evaluation Framework**

### **(a) Definition of AI Token-weighted Alignment**

For each proposal \(p\), we define the token-weighted alignment of the AI’s choice as:

$$
A^{AI}_{p} =
\frac{\sum_{i} w_{i,p}\,\mathbf{1}\big[\text{vote}_{i,p} = \text{AI}_{p}\big]}{T_{p}}
$$

where  
- \(w_{i,p}\) is the voting power (token count) of voter \(i\) in proposal \(p\),  
- \(T_p = \sum_i w_{i,p}\) is the total voting power cast,  
- \(\text{AI}_{p}\) is the option chosen by the agentic AI system for proposal \(p\).

This measures the **share of total voting power that voted the same way as the AI** in each proposal.

---

### **(b) Average AI Alignment Across Proposals**

To obtain an aggregate measure across all proposals, we compute the mean AI alignment:

$$
\overline{A}^{AI} = \frac{1}{|P|} \sum_{p \in P} A^{AI}_{p}
$$

where \( |P| \) is the total number of proposals evaluated.

\(\overline{A}^{AI}\) represents the **overall degree to which the AI’s simulated decisions align with the majority of token-weighted voting power** across all DAO proposals.  
In other words, it quantifies how closely the AI’s choices resemble those favored by the majority of tokens in the system.

---

### **(c) Human-level Benchmark for Comparison**

For each human voter \(i\), we define a token-weighted alignment measure:

$$
\tilde{A}_{i} =
\frac{\sum_{p \in P_i} w_{i,p}\,\mathbf{1}\big[\text{vote}_{i,p} = \text{final}_{p}\big]}
     {\sum_{p \in P_i} w_{i,p}}
$$

Here, \(P_i\) is the set of proposals that voter \(i\) participated in.  
\(\tilde{A}_i\) measures **how often the voter’s tokens were aligned with the final winning outcomes**, averaged across all proposals they voted on.

---

### **(d) Evaluation Framework**

To assess whether the AI behaves more like the collective token majority or an average human voter,  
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

### **(e) Interpretation**

| Metric | Level | Meaning |
|---------|--------|----------|
| \(A^{AI}_p\) | Proposal-level | Token-weighted share of voters aligned with AI in a single proposal |
| \(\overline{A}^{AI}\) | Global (AI average) | AI’s overall alignment with token majority across proposals |
| \(\tilde{A}_i\) | Human-level | Each voter’s average token-weighted alignment with final outcomes |
| Comparison | Evaluation | Indicates whether AI aligns more closely with token-weighted consensus than typical human voters |

---

**In summary**,  
\(\overline{A}^{AI}\) provides a holistic benchmark of the AI’s consistency with the economic majority in DAO governance.  
By comparing it to the average or median \(\tilde{A}_i\), we can quantify whether **agentic AI behaves more like a rational delegate (aligned with token power)** or a **democratic participant (aligned with average human voters)** in decentralized decision-making.

---

## **4. Results**


## cf) old, etc, memos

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
