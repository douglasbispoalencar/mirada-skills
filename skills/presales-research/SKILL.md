---
name: presales-research
description: Investigate a prospective client, their vertical, competitors, and the operational problem a Computer Vision demo should solve — using Brave Search web research through the Pipeworx connector. Use this skill when the agent needs to research a company, a CPG/FMCG or retail vertical in LATAM, size a pain point, find competitors or benchmarks, gather public footage/dataset leads, or produce a research brief that feeds the CV demo pipeline. Triggers include any request to research a prospect, qualify a lead, scope a vertical, find market context, or prepare the brief before a demo is built.
license: MIT
---

This skill guides the Research Agent through pre-demo investigation: turning a raw prospect name (or a vague lead) into a structured research brief that the rest of the Presales & Demo Lab can act on. Web research runs through **Brave Search**, exposed via the **Pipeworx** connector already installed on the stack.

The output is a `research_brief.md` that answers: who is the prospect, what do they do, what operational problem could Computer Vision measure, who are their competitors, and what public material exists to build a demo — all in 2–4 hours so the Data/Training agents can start the same day.

---

## 1. When to Use This Skill

Use it at the **front** of the presales pipeline, before any frame extraction or labeling:

- A new lead arrives with only a company name or a website.
- The Presales Manager asks to qualify or size a prospect.
- The demo brief is missing context (industry, use case, competitors, benchmarks).
- You need public/benchmark data leads (datasets, reference videos) to hand to the Data Agent.

**RULE**: Research feeds the demo, it does not replace client footage. Anything found here is context and demo-scaffolding only; the actual CV model still trains on the client's own material (see `computer-vision-presales`).

---

## 2. The Pipeworx + Brave Search Connector

Brave Search is reached through the **Pipeworx** MCP connector. You do not call Brave directly — Pipeworx routes the query to Brave (and, when useful, to news and structured sources) and returns results with citations.

**Primary tool — routed web research:**

```
mcp__Pipeworx__ask_pipeworx({ question: "<your natural-language research question>" })
```

`ask_pipeworx` picks the right source for the question. For open-web / "what's out there" questions it routes to Brave web + news feeds and returns cited results. This is the default entry point for almost every research step below.

**Broader, multi-source questions — fan out:**

```
mcp__Pipeworx__deep_research({ question: "<broad, multi-part research question>" })
```

Use `deep_research` when one question needs many sources at once (e.g. "map the LATAM retail-execution software market and its main players"). It is slower but more complete.

**Discover what's available:**

```
mcp__Pipeworx__discover_tools({ query: "web search news competitors real estate patents ..." })
```

Use only if you suspect a more specialized source exists (SEC filings, patents, trade data) than Brave web search.

**Practical rules:**
- Ask **one focused question per call** — short, specific questions route better than paragraphs.
- Always capture the **citation URIs** Pipeworx returns; every claim in the brief must be sourceable.
- Prefer LATAM / Spanish-language phrasing when the prospect is regional — it surfaces local sources Brave would otherwise rank lower.
- If a call returns thin results, rephrase around a concrete entity (brand, SKU, competitor) rather than an abstract topic.

---

## 3. Research Workflow

Run these passes in order. Each pass is a small set of `ask_pipeworx` questions; log answers + citations as you go.

### 3.1 Company profile (who are they)

```
ask_pipeworx: "What does <company> do, and what products/brands do they sell?"
ask_pipeworx: "Where does <company> operate — which LATAM countries and channels?"
ask_pipeworx: "How large is <company> (revenue, employees, store/point-of-sale count) if public?"
ask_pipeworx: "Recent news about <company> in the last 12 months"
```

Capture: vertical, product categories, geographies, scale, recent moves (expansion, new lines, funding).

### 3.2 Operational problem (what CV could measure)

The demo has to solve a problem *this* prospect feels. Research the pain, don't assume it.

```
ask_pipeworx: "What are the biggest execution/quality problems in <vertical> retail/manufacturing in LATAM?"
ask_pipeworx: "How do <vertical> companies measure shelf availability / planogram compliance / defects today?"
ask_pipeworx: "Cost of out-of-stocks (or defects) for CPG/FMCG brands — benchmarks and figures"
```

Capture: 1–2 concrete problems CV can detect, plus any quantified cost benchmark (feeds deck slide 3).

### 3.3 Competitors & market (why now)

```
ask_pipeworx: "Who are <company>'s main competitors in <region>?"
ask_pipeworx: "What retail-intelligence / computer-vision vendors already serve <vertical> in LATAM?"
deep_research: "Map the retail-execution and shelf-monitoring vendor landscape relevant to <company>"
```

Capture: competitive pressure (why the prospect needs an edge) and rival CV vendors (how to position Mirada against them).

### 3.4 Demo-material leads (what we can build with)

```
ask_pipeworx: "Public datasets or benchmarks for <detection task> (e.g. shelf product detection, defect inspection)"
ask_pipeworx: "Reference videos / footage showing <the process to be detected>"
```

Capture: candidate Roboflow Universe search terms and public/YouTube leads — hand these to the Data Agent. Do **not** treat these as the client's data.

---

## 4. Output: `research_brief.md`

Write the brief into the demo folder so the pipeline can consume it:

```
presales/[client_name]_[date]/research_brief.md
```

Use this structure:

```markdown
# Research Brief — [Company] — [date]

## 1. Prospect Snapshot
- Vertical:
- Products / brands:
- Geographies (LATAM):
- Scale (revenue / stores / employees):
- Recent signals (news, expansion, funding):

## 2. Operational Problem for CV
- Problem 1 (detectable by CV):
- Problem 2:
- Cost benchmark / quantified pain:  [with citation]

## 3. Proposed Detection Classes (draft)
- class_a, class_b, class_c   ← hand to computer-vision-presales §1 for confirmation

## 4. Competitive Context
- Direct competitors:
- CV / retail-intelligence vendors already in this space:
- Mirada positioning angle:

## 5. Demo-Material Leads
- Roboflow Universe search terms:
- Public/benchmark datasets:
- Reference footage (demo-only, not client data):

## 6. Sources
- [pipeworx:// citations, one per claim above]

## 7. Recommendation
- [ ] Qualified for a 24–48h demo?  Yes / No / Needs client footage first
- Suggested demo goal (live meeting / async video / internal validation):
- Open questions for the Presales Manager:
```

**RULE**: Section 3 (detection classes) is a *draft*. It must be confirmed against real client footage in `computer-vision-presales` §1 before any labeling starts.

---

## 5. Handoff

When the brief is done:

1. Save `research_brief.md` in the client's demo folder.
2. Draft detection classes → **Training Agent** confirms against footage (`computer-vision-presales` §1).
3. Dataset/footage leads → **Data Agent** for sourcing (`computer-vision-presales` §2).
4. Problem + cost benchmark + competitive angle → feed directly into the executive deck (`computer-vision-presales` §7, slides 1 and 3).
5. If the prospect can't be qualified or no footage exists → escalate to the Presales Manager with the open questions from section 7.

---

## 6. Quality & Privacy Rules

- **Every claim is cited.** If Pipeworx returned no source, mark the line `[unverified]` — never present it as fact in the deck.
- **Brave results are public web.** Treat them as leads and market context, not ground truth about the client's own operation.
- **LFPDPPP / privacy:** research uses only public information. Never enrich the brief with private client data pulled from other systems, and never send client footage to a search engine.
- **Time-box it:** 2–4 hours. If a pass returns nothing useful after 2–3 rephrasings, note the gap and move on — a good-enough brief today beats a perfect one after the demo window closes.

---

## 7. Quick Reference

```
# Company profile
ask_pipeworx({ question: "What does <company> do and where does it operate in LATAM?" })

# Size the pain
ask_pipeworx({ question: "Cost of out-of-stocks for CPG brands in LATAM — benchmarks" })

# Competitors
ask_pipeworx({ question: "Retail-intelligence / CV vendors serving <vertical> in LATAM" })

# Broad market map
deep_research({ question: "Retail-execution vendor landscape relevant to <company>" })

# Find a specialized source instead of web search
discover_tools({ query: "<the kind of data you need>" })
```

**Connector:** Pipeworx (already installed) → routes to Brave Search web + news + structured sources.
**Tools used:** `ask_pipeworx` (default), `deep_research` (broad), `discover_tools` (source lookup).
