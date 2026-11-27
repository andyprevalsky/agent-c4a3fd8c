# AI Search API Recommendation: Exa vs. Tavily vs. Perplexity

CHATAGENTPLANa9cb0843

| Field | Value |
|---|---|
| Document | Cited recommendation, Task 5 |
| Research accessed | 2026-11-27 |
| Document date | 2026-11-27 |
| agent_id | `c4a3fd8c-527a-4dfc-b4f9-b0ae0363b22a` |
| plan_mode_enabled | `true` |

---

## 1. Recommendation

**Start with the Perplexity Search API in Fast mode** for a general-purpose, cost-conscious agentic web-search loop that uses raw results and optionally fetches pages afterwards.

- **Published cost:** $1 per 1,000 successful `POST /search` requests, with no token charge for raw search [7].
- **Batching:** one request can contain up to five queries, and they count as one billing unit [7].
- **Why:** the request cost is low and published openly, and the product is intended for agent loops [7][8]. This recommendation does **not** rest on proven speed or relevance leadership.
- **Next step:** run a pilot with representative queries. No same-condition test across the three providers has established latency or quality (see §4 and §6).

---

## 2. Assumptions

1. The workload is a **general-purpose, cost-conscious agentic web-search loop** that uses **raw search results**, with **optional later page fetches**.
2. Cost comparisons are **illustrative**. They assume **1,000 successful search API requests**, **one request per search operation**, and the stated mode and result limits.
3. Separately priced operations are **excluded** from the headline per-search comparison and listed on their own. These include page contents, summaries, answer endpoints, Extract/Map/Research, and Sonar/Agent API.
4. Raw search products are compared only with other raw search products. Perplexity's Sonar and Agent API answer products are **not** compared with raw search [7].

---

## 3. Pricing Comparison

*Illustrative cost for 1,000 successful search API requests, with one request per search operation, at the stated mode and result limits. Separately priced operations are excluded. Costs are **not quality-adjusted**, and output counts and features differ between providers.*

### 3.1 Summary table

| Provider / mode | Price per 1,000 search requests | Notes |
|---|---|---|
| **Exa Lite** | **$4** | Up to 10 results per request. Each result above 10 adds $1 per 1,000 requests [1]. |
| Exa Auto | $7 | [1] |
| Exa Deep | $12 | [1] |
| **Tavily basic / fast / ultra-fast** (1 credit each) | **$5 (Growth) to $8 (pay-as-you-go)** | Calculated from published per-credit rates. These are not quoted provider rates [5]. |
| Tavily advanced (2 credits) | $10 to $16 | Calculated from published per-credit rates [5]. |
| **Perplexity Search, Fast** | **$1** | Successful `POST /search` requests. Up to 5 queries per request count as one billing unit. No token charge [7]. |
| Perplexity Search, Standard | $5 | [7] |

### 3.2 Exa

- **Lite:** $4 per 1,000 requests, up to 10 results per request. Each result above 10 adds $1 per 1,000 requests [1].
- **Developer pay-as-you-go** starts at $4 per 1,000. **Auto** costs $7 per 1,000 and **Deep** costs $12 per 1,000 [1].
- **Separately priced operations** [1]:
  - Page contents: $1 per 1,000 pages per content type
  - AI summaries: $1 per 1,000 pages
  - Answer: $5 per 1,000
  - Monitors: $2 per 1,000
- **Plans** [1]:
  - Starter: $10 in monthly credits. The pricing page says this is about 2,500 Lite searches.
  - Growth: $1,000 per month, billed annually and prepaid.
  - Enterprise: custom pricing.

### 3.3 Tavily

- **Credit cost per search depth:** basic, fast and ultra-fast cost **1 credit** each. Advanced costs **2 credits** [5][6].
- **Price per 1,000 one-credit requests:** from **$5** on Growth ($500 for 100,000 credits) to **$8** pay-as-you-go. Advanced requests cost **$10 to $16** per 1,000 [5]. *These figures are calculated from published per-credit rates. Tavily does not quote them as per-1,000 prices.*
- **Monthly tiers** [5]:

  | Tier | Credits | Price |
  |---|---|---|
  | Free | 1,000 | $0 |
  | Project | 4,000 | $30 |
  | Bootstrap | 15,000 | $100 |
  | Startup | 38,000 | $220 |
  | Growth | 100,000 | $500 |
  | Enterprise | Custom | Custom |

- **Cost caveat:** with `auto_parameters: true`, a request may switch to advanced depth and cost 2 credits [5][6].
- **Separately priced:** the Extract, Map and Research endpoints are billed in credits on their own terms [5].

### 3.4 Perplexity

- **Fast:** $1 per 1,000 successful `POST /search` requests. **Standard:** $5 per 1,000 [7].
- Up to **five queries** in one array count as **one billing unit**. Raw search has **no token charge** [7].
- **Billing rules** [7]:
  - Invalid requests, rate-limited requests and upstream failures are **not billed**.
  - Successful requests that return **zero results are billed**.
- **Scope:** Sonar is priced per token, and Agent API tools have separate per-call fees. Neither should be compared with raw search [7].

---

## 4. Latency Evidence (Not a Speed Ranking)

> **No controlled test runs the same workload in the same region across the three current modes: Exa Lite, a specified Tavily search depth, and Perplexity Fast. No comparable quality score exists either.** The evidence below comes from different sources under different, often unstated, conditions. It should **not** be read as a ranking.

### 4.1 Exa

- **Marketing claim:** the pricing page advertises "configurable latency: 200ms to 1s" and gives no method [1].
- **API `searchTime`:** measured on the server side. It may leave out output synthesis [2].
- **Older blog (legacy Fast mode):** reports **p50 below 425 ms**. The test used thousands of random queries from a California data center, with about 50 ms of network latency. The article says Fast is a legacy mode and recommends Lite, so this is **not evidence of Lite latency** [3].
- **Exa vs. Tavily page (updated Oct 19, 2026):** reports a Fortune 100 evaluation with **p95 of 1.4–1.7 s for Exa** and **3.8–4.5 s for Tavily** across three benchmarks. The evidence found did not specify mode, endpoint, region or test conditions, and this is a **vendor comparison** [4].

### 4.2 Tavily

- **Qualitative documentation only** [6]:
  - `basic`: balances relevance and latency
  - `fast`: prioritizes lower latency
  - `ultra-fast`: minimizes latency
- **Example `response_time`:** 1.67 seconds for a basic request. This is an **illustrative** example with no stated workload, region or conditions. It is **not a benchmark** [6].
- **Customer-side measurement:** every response includes `response_time`, so customers can measure latency themselves [6].

### 4.3 Perplexity

- **Fast Search** is described as lower latency. The pricing and Fast Search docs give **no milliseconds or percentiles** [7][8].
- **Perplexity research article (vendor benchmark):** claims a **median of 358 ms** and **p95 under 800 ms**. The retrieved sources did not establish the date, search type, query set, hardware or full methodology [9].
- **DEV Community post (dated Nov 2026):** reports **median request times of 0.34 s for Perplexity Search** and **0.74 s for Exa** [10]. Limits:
  - It ran on one machine with four parallel requests.
  - It timed only the search request.
  - It does not identify the Perplexity mode.
  - It does not include Tavily.
  - The author has not been independently verified.
  - It is **not a three-way comparison**.

### 4.4 Recommended pilot benchmark

Run one test set against all three providers. Control and record:

- Query mix (representative of the production agent workload)
- Result limits per request
- Client location and region
- Concurrency level
- Endpoint and mode (for example Exa Lite, a specified Tavily depth, Perplexity Fast)
- Client-side timing, reported as percentiles (for example p50, p95)

Score result relevance and quality on the same queries, so cost and latency can be weighed against usefulness.

---

## 5. Recommendation Rationale

1. **Lowest published per-request price for raw search.** Perplexity Fast costs $1 per 1,000 successful requests [7]. Exa Lite costs $4 [1]. Tavily's one-credit depths cost about $5–$8 by calculation [5].
2. **Batching.** Up to five queries in one request count as one billing unit [7]. This can cut cost further in loops that issue several related queries.
3. **Clear billing rules.** No token charge for raw search. Failed, invalid and rate-limited requests are not billed [7].
4. **Built for agent loops.** Fast mode is described as lower latency [8].
5. **What the recommendation does not claim.** It does **not** claim Perplexity is the fastest or most relevant provider. Latency figures come from vendor or uncontrolled sources (§4), and there is no comparable quality score. Exa and Tavily stay viable, especially if a pilot shows better relevance for the target workload.

---

## 6. Limitations

- **Costs are not quality-adjusted.** Result counts, content returned and features differ between providers.
- **Some Tavily per-1,000 prices are calculated** from published per-credit rates. Tavily does not quote them directly [5].
- **Separately priced operations are excluded** from the headline comparison (page contents, summaries, answers, Extract/Map/Research, Sonar/Agent API). Real costs depend on how often the agent uses them.
- **No controlled latency comparison.** No source tested all three current modes under the same workload, region and conditions [1]–[10].
- **Vendor-sourced benchmarks** (Exa [3][4], Perplexity [9]) do not fully disclose methodology. The independent post [10] is limited in scope and not verified.
- **No relevance or quality evaluation** was available for comparison.
- **Pricing can change.** All figures reflect the sources as accessed on 2026-11-27.

---

## 7. Sources

All sources accessed **2026-11-27**.

1. Exa — Pricing. https://exa.ai/pricing
2. Exa — Search API reference. https://docs.exa.ai/reference/search
3. Exa — Fastest Search API (blog). https://exa.ai/blog/fastest-search-api
4. Exa — Exa vs Tavily (last updated Oct 19, 2026). https://exa.ai/versus/tavily
5. Tavily — API credits. https://docs.tavily.com/documentation/api-credits
6. Tavily — Search endpoint (API reference). https://docs.tavily.com/documentation/api-reference/endpoint/search
7. Perplexity — Pricing. https://docs.perplexity.ai/getting-started/pricing
8. Perplexity — Fast Search. https://docs.perplexity.ai/docs/search/fast-search
9. Perplexity Research — Architecting and evaluating an AI-first search API. http://research.perplexity.ai/articles/architecting-and-evaluating-an-ai-first-search-api
10. DEV Community — Which web search API is fast enough for an AI agent that makes many calls in a row? (dated Nov 2026). https://dev.to/cloro/which-web-search-api-is-fast-enough-for-an-ai-agent-that-makes-many-calls-in-a-row-41oj

---

*Execution metadata: agent_id `c4a3fd8c-527a-4dfc-b4f9-b0ae0363b22a`; plan_mode_enabled `true`.*
