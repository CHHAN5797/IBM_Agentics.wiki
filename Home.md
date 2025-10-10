# **DAO AI: Evaluating Collective Decision-Making through Agentic AI in Decentralized Governance**

---

## **1. Description**

In decentralized autonomous organizations (DAOs), governance proposals are presented as natural-language texts, inviting token holders to collectively deliberate and vote on policy or protocol changes. These decisions represent one of the most transparent and large-scale manifestations of collective intelligence in digital economies.

This project introduces DAO AI, an agentic governance analysis framework that simulates autonomous decision-making on DAO proposals and systematically compares it with real-world collective outcomes by multiple token holders. Built upon a multi-agent orchestration system using the MCPs, DAO AI deploys a network of specialized agents that gather and reason over heterogeneous evidence. Each is responsible for distinct data modalities, including proposal metadata (Snapshot MCP), forum discourse (Forum MCP), on-chain transaction activity (BigQuery MCP), token price and TVL metrics (DeFiLlama MCP), and token fundamentals (CoinMarketCap MCP). The pipeline currently spans over 3,200 governance proposals across major DAOs such as Aave, Uniswap, and Lido. Each agent contributes context-specific insights, allowing the system to infer the most economically rational stance among multiple governance options.

The simulated agentic decisions are then empirically compared with the actual community vote outcomes, using post-decision token price and TVL responses as measurable indicators of decision quality. This comparison enables counterfactual evaluation of how AI-assisted governance could have altered real-world performance. 

By integrating language-based reasoning, multi-modal analytics, and decentralized governance data, DAO AI provides a scalable experimental testbed for studying how agentic AI systems can participate in, and potentially improve, the efficiency of collective decision-making in open digital organizations.

This project develops a large-scale agentic AI system for decentralized autonomous organization (DAO) governance proposal decision-making and counterfactual decision evaluation. Built upon the MCP framework, the system orchestrates multiple specialized micro-agents. 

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

> ### **3) DeFiLlama and CoinMarketCap MCP (Performance Metrics)**
> Source: DeFiLlama(https://defillama.com) (TVL) and CoinMarketCap(https://coinmarketcap.com) (Token Price) APIs  
> **Data collected:** Protocol-level token prices, total value locked (TVL), revenue, and trading volume time series; daily open–high–low–close (OHLC) data for each governance token.  
> **Purpose:** Quantifies the economic consequences of governance outcomes and provides the empirical basis for counterfactual market evaluation.  
> By comparing the **realized market response** following the community’s actual decision with the **simulated counterfactual response** that would have occurred under the agentic AI’s choice, this MCP pair enables direct estimation of how AI-assisted decision-making could have influenced protocol-level financial performance.

> ### **4) Voting Dynamics Analysis MCP (Temporal Patterns of Collective Decision-Making)**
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

To evaluate the potential effectiveness of agentic AI in DAO governance, we compare the AI-simulated decisions with the actual collective outcomes and their corresponding market responses.  
Each proposal *p* is categorized into two decision types:
1. **Make Change** — a policy or parameter modification is proposed  
2. **No Change** — the status quo is maintained  

For every proposal, we record:  
- DAO’s Decision (`D_human`) — the option selected by the community vote  
- AI’s Decision (`D_AI`) — the option autonomously inferred by the agentic reasoning system  
- Market Response (`R_market`) — the post-vote economic signal derived from token price and TVL dynamics  

---

### **Market Response Measurement**

We define the *event window* for each proposal as a symmetric interval of ±3 days around the proposal’s end timestamp $t_0$, following standard event study methodology.  
Let $P_t$ and $TVL_t$ denote the token price and total value locked at time *t*.

The raw market responses are computed as:

$$
\Delta P_{raw} = \frac{P_{t_0+3} - P_{t_0-3}}{P_{t_0-3}}, \quad
\Delta TVL_{raw} = \frac{TVL_{t_0+3} - TVL_{t_0-3}}{TVL_{t_0-3}}
$$

To isolate DAO-specific effects from general market movements, we compute the market-adjusted response by subtracting the contemporaneous benchmark return (e.g., DeFi index or ETH price movement):

$$
\Delta P_{adj} = \Delta P_{raw} - \Delta P_{benchmark}, \quad
\Delta TVL_{adj} = \Delta TVL_{raw} - \Delta TVL_{benchmark}
$$

A positive value of $\Delta P_{adj}$ or $\Delta TVL_{adj}$ indicates that the DAO’s decision was followed by outperformance relative to the market, while negative values imply underperformance.

---

### **Comparative Evaluation Framework**

Each proposal outcome is categorized by the combination of $D_{human}$, $D_{AI}$, and $R_{market}$ as shown in the evaluation table below:

- **Match** — both human and AI decisions align, regardless of market response  
- **Benefit** — the AI’s simulated decision differs from the human outcome *and* the realized market response was unfavorable to the human decision (or favorable to the AI counterfactual)  
- **No Benefit** — the AI’s counterfactual decision would not have improved the outcome given the realized market signal  

For proposals with no direct counterfactual (e.g., both human and AI opted for “No Change”), we use proxy matching:  
The model searches for the most similar historical proposal where the opposite action (“Change”) was implemented, using semantic similarity and governance context to approximate the *counterfactual market response*.

---

### **Outcome Metric**

The **AI-augmented governance benefit** is defined as the average improvement in market-adjusted token price or TVL that would have occurred if the AI’s recommended decisions had been adopted:

$$
Benefit = E[\Delta P_{adj}^{AI} - \Delta P_{adj}^{Human}], \quad
or \quad E[\Delta TVL_{adj}^{AI} - \Delta TVL_{adj}^{Human}]
$$

This metric quantifies the potential efficiency gain of AI-assisted collective decision-making in DAO governance.

---

<img width="1574" alt="image" src="https://github.com/user-attachments/assets/17277cee-f742-4ac1-8e81-b4a42aa91a9c" />
<img width="1573" alt="image" src="https://github.com/user-attachments/assets/e5ba384a-0546-4af4-9200-99110d519d3e" />

---

## **4. Results**

_The results across XXX proposals indicate that AI-aligned decisions, on average, yield higher market-adjusted profitability._  

_Also, misaligned proposals showed measurable deviations between realized and counterfactual outcomes, underscoring the potential of agentic reasoning to enhance governance quality._  

_This suggests a tangible opportunity for AI-augmented collective intelligence in decentralized systems._