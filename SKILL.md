---
name: no-legal-mcp-skill
description: Official Norway (NO) legislation, multi-tier court precedent research, and citation verification skill.
version: 2.0.0
author: JurisAtlas
license: MIT
---

# Norway Legal Research & Multi-Tier Case Law Skill (`no-legal-mcp`)

Use this skill whenever the user asks a legal question, drafts a pleading or contract, or researches case law across any judicial instance in **Norway (NO)**.

## Verification & Research Rules

1. **Honest Citation Verification:** Never fabricate a statutory provision or case citation. Query `search_legislation`, `search_case_law`, `search_tiered_court_decisions`, or `verify_citation` before citing any authority (e.g., `HR-2024-123-A or LOV-2005-06-17-62`). Clearly distinguish `VERIFIED_OFFICIAL_RECORD` (`official_registry_api`) from `UNCONFIRMED_WEB_MATCH` (`web_search_fallback`) and surface any `warnings`.
2. **Multi-Tier Judicial Coverage:**
   - **Tier 1 — First Instance:** 23 Tingretter (District Courts), Jordskifteretter (Land Consolidation Courts) & Forliksråd
   - **Tier 2 — Courts of Appeal (Lagmannsretter):** 6 Lagmannsretter (Borgarting, Eidsivating, Agder, Gulating, Frostating, Hålogaland)
   - **Tier 3 — Supreme & Constitutional:** Norges Høyesterett (Supreme Court of Norway) & EFTA Court
   - **Primary Tiered Database:** Lovdata Rettsavgjørelser (Høyesterett, Lagmannsrettene & Tingrettene — lovdata.no) (`https://lovdata.no`)
3. **Built-in MCP Prompts:** Leverage `verify_citations_in_draft`, `research_statute_and_precedent`, and `map_court_hierarchy`.
