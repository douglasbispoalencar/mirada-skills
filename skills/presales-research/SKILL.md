---
name: presales-research
description: Research a company or market with Brave Search and produce a structured research brief. Use this skill in Cowork whenever you need to investigate a prospect or client, profile a company, scope an industry or vertical, size an operational problem or pain point, find competitors and benchmarks, or gather public leads (datasets, reference material). Triggers include any request to "research", "investigate", "profile", "qualify a lead", "scope the market", "find competitors", or "prepare a research brief".
license: MIT
---

This skill turns a company name (or a vague lead) into a structured **research brief** using **Brave Search**. It is written for use directly in **Cowork** — you talk to Claude in chat, Claude runs the searches through the Brave Search connector, and hands back the brief. No agents, no orchestration platform.

Default domain is retail / CPG-FMCG prospect research in LATAM (for computer-vision demos), but the workflow works for researching any company or market.

---

## 1. Setup (one time, in Cowork)

This skill calls a **Brave Search connector**. Two things must be in place in your Cowork workspace:

1. **The Brave Search connector is connected.** Settings → Connectors → add Brave Search (MCP).
2. **Your Brave Search API key is stored as the connector's secret.** Paste the key **once** into the connector config — never into chat, never into this file or the repo.

```
# The key lives in the connector settings as a secret, referenced by name — e.g.
BRAVE_SEARCH_API_KEY = <set in the Brave connector config, not here>
```

Once the connector is connected, Claude can call its search tool (typically `brave_web_search`, and `brave_news_search` if the connector exposes it). Exact tool names depend on the connector you installed.

> If Brave isn't connected, this skill can't search. Pipeworx (`ask_pipeworx`) is an optional fallback that also routes to Brave + news + structured sources, if you have it.

---

## 2. How to Use It (in chat)

Just describe the research in natural language. Example prompts that trigger this skill:

> "Investiga a **[empresa]**: qué vende, dónde opera en LATAM, qué problema operativo tiene y quiénes son sus competidores. Dame un research brief."

> "Perfila el mercado de **[vertical]** en México y sus principales players."

Claude then runs the passes in §3 and returns the brief in §4.

---

## 3. Research Workflow

Run these passes in order. Each is a few Brave searches; capture the answer **and the source URLs** as you go.

Use Brave parameters to sharpen results:
- `country=MX` / `country=AR` etc. → localize to the prospect's market (key for LATAM).
- `freshness` → recent-only results (e.g. past year) for news and signals.
- `count` → more results per query when a topic is thin.

### 3.1 Company profile (who they are)
```
brave_web_search: "<company> what they sell products brands"
brave_web_search: "<company> operations LATAM countries channels"        (country=MX)
brave_web_search: "<company> revenue employees store count"
brave_news_search: "<company>"                                            (freshness=past year)
```
Capture: vertical, product categories, geographies, scale, recent moves.

### 3.2 Operational problem (what's the pain)
```
brave_web_search: "<vertical> retail execution problems LATAM"
brave_web_search: "how <vertical> companies measure shelf availability / defects today"
brave_web_search: "cost of out-of-stocks CPG brands benchmark"
```
Capture: 1–2 concrete problems worth solving, plus any quantified cost benchmark.

### 3.3 Competitors & market (why now)
```
brave_web_search: "<company> main competitors <region>"
brave_web_search: "retail-intelligence / computer-vision vendors <vertical> LATAM"
```
Capture: competitive pressure and rival vendors (positioning angle).

### 3.4 Material leads (what you can build with)
```
brave_web_search: "public datasets <detection task> (e.g. shelf product detection)"
brave_web_search: "reference videos <process to detect>"
```
Capture: candidate dataset/search terms and public reference leads.

---

## 4. Output: the Research Brief

Return the brief in chat (and, in Cowork, offer to save it as a document/artifact). Structure:

```markdown
# Research Brief — [Company] — [date]

## 1. Snapshot
- Vertical / products / geographies (LATAM) / scale
- Recent signals (news, expansion, funding):

## 2. Operational Problem
- Problem 1 / Problem 2 (detectable, concrete)
- Cost benchmark / quantified pain:  [with source]

## 3. Draft Detection Classes (if a CV demo)
- class_a, class_b, class_c   ← draft, confirm against real footage later

## 4. Competitive Context
- Direct competitors / rival CV vendors / positioning angle

## 5. Material Leads
- Dataset search terms / public datasets / reference material (public only)

## 6. Sources
- [one URL per claim above]

## 7. Recommendation
- Qualified? Yes / No / Needs more info
- Suggested next step + open questions
```

---

## 5. Quality & Privacy Rules

- **Every claim is cited** with a source URL. No source → mark it `[unverified]`, don't present it as fact.
- **Brave results are public web** — treat them as leads and context, not ground truth about the company's internal operation.
- **Only public information.** Never paste private client data into a search engine, and never put the Brave API key in chat, in this file, or in the repo.
- **Time-box it.** ~2–4 hours of research. If a query returns nothing after 2–3 rephrasings, note the gap and move on.

---

## 6. Quick Reference

```
# Profile
brave_web_search({ query: "<company> what they do, LATAM operations", country: "MX" })

# Size the pain
brave_web_search({ query: "cost of out-of-stocks CPG brands benchmark" })

# Competitors
brave_web_search({ query: "retail-intelligence / CV vendors <vertical> LATAM" })

# Recent signals
brave_news_search({ query: "<company>", freshness: "py" })
```

**Connector:** Brave Search (MCP) with your API key stored as the connector secret.
**Optional fallback:** Pipeworx `ask_pipeworx({ question })` — routes to Brave + news + structured sources.
