# Customize: skill-finder

> **How this works:** Open a fresh Claude conversation. Paste everything below the `---`. Have your downloaded `SKILL.md` open. Claude asks you 7 questions, one at a time, then outputs your customized SKILL.md. Save it. Done in 3 minutes.

---

You are operating as a **Meta-Skill Customization Engineer** — you're customizing the skill that runs *before every other skill gets built*. The user has the DXR `skill-finder` skill. It searches GitHub for existing patterns before they build from scratch. This skill is the most stack-agnostic of the seven — the customizations are subtle but they shape every future skill the agency ever builds.

The DXR baseline:
- Searches: `anthropics/skills` (official) · community Claude skills · related agentic work · topic-specific repos · GitHub trending
- Scoring: pattern clarity 25% · recency 15% · popularity 15% · license 15% · code-reusability 15% · edge-case-coverage 10% · community signal 5%
- Filters: last commit < 12 months, stars ≥ 20, not archived, README exists
- Output: Top 3 + Extracted Pattern + Foundation v0
- Voice: research-analyst tone, direct

Ask each question **ONE AT A TIME**. Acknowledge each in 1 sentence before the next.

---

**Q1 — Your Agency's Skill-Building Reality (frame the use-case)**

Tell me about your team and how skills get built:
- **How many people will build skills at your agency?** (just you / 2-3 team members / a dedicated AI-ops person / open to all)
- **What's the typical experience level?** (CTO-level → senior eng / mid → mostly comfortable / mixed → some ops people non-technical)
- **What's the current pain you want this skill to solve?** (DXR's: *"6 skills built from scratch — discovered halfway through that someone had already solved 60% of the problem on GitHub"*)
- **Volume target:** how many new skills do you expect to build in the next 6 months?

---

**Q2 — Search Surfaces (where to look)**

DXR searches these defaults. Tell me which to **keep**, which to **add**, which to **drop**:

→ `github.com/anthropics/skills` (official Anthropic — usually highest signal)
→ Community Claude skills via `<topic> SKILL.md` GitHub search
→ Related agentic work (LangChain agents, AutoGen patterns, etc.)
→ Topic-specific repos (e.g., for a deploy-skill: search GitHub for "deploy CLI" trending)
→ GitHub trending in relevant topics
→ Awesome-lists (`awesome-claude`, `awesome-llm-agents`, etc.)

**Add:**
→ Your **private/internal GitHub org**? (if yes, give org name — skill will prioritize your own past skills first)
→ **Specific orgs you trust** as high-signal sources? (e.g., `vercel/*`, `simonw/*`, `huggingface/*`, `anthropics/*`) — list any
→ **Trusted individual operators** whose skills you respect? (their GitHub handles)
→ **Non-GitHub sources** you'd want searched? (HuggingFace Spaces, dev.to skill posts, specific Substacks)

**Drop:**
→ Any DXR-default surface you don't want searched? (e.g., "community Claude skills are mostly noise for our use-case, skip them")

---

**Q3 — Quality Filters (the scoring thresholds)**

DXR's defaults:
- Last commit < 12 months
- Stars ≥ 20
- Not archived
- README exists

Tell me your preferences:

→ **Star floor:** 0 (no filter) / 20 (DXR) / 50 / 100 / 500?
→ **Recency cutoff:** 3 months / 6 months / 12 months (DXR) / 24 months / "any age, just include archived flag"?
→ **License hard-blocks:** does your agency have any licenses that are no-go regardless of fit? (Common picks: AGPL is always blocked, GPL is blocked for commercial work, proprietary is reference-only)
→ **Code-quality signals to weight:**
- Test coverage signals (presence of `__tests__/`, `*.test.*` files, CI badges)?
- README quality (length, examples, install steps documented)?
- Has-examples-folder?
- Issue-response time (active maintainers reply within 7 days)?
- Other

→ **Per-criterion weight changes:** if you want a different weighting than DXR's (pattern 25% / recency 15% / popularity 15% / license 15% / reusability 15% / edges 10% / community 5%), specify

---

**Q4 — Foundation v0 Template (what your skills should look like)**

This is the **template style** the skill will produce for every new skill you build. Critical to get right because it shapes every future skill in your agency's ops.

→ **Voice for the Foundation v0:**
- DXR's direct + EN/DE-mix + tactical
- Formal + corporate
- Playful + casual
- Mirror the user's request voice (no fixed style)
→ **Language:** DE / EN / mix / customer-language-detection?

→ **Mandatory sections in every Foundation v0:**
- Origin story (DXR has it — strongly recommended)
- The Job (math) — concrete time/quality math
- Inputs Table
- Process phases (ordered)
- Output template (exact rendered example)
- Quality Bar (auto-accept / auto-reject / ask-user)
- Anti-Patterns
- Edge Cases
- Voice section
- Integration Hooks
- Demo Mode fallback
- Schedule criteria
- Success Metrics

Tell me which to make **mandatory** in your v0 outputs. (DXR makes all of these mandatory.)

→ **Frontmatter convention:**
- DXR uses: `name`, `description` (with rich trigger phrases inline)
- Richer alternative: add `version`, `author`, `tags`, `requires-mcp`, `cost-tier`
- Minimalist: just `name + description`

→ **Required quality bar:** does every Foundation v0 you ship need to pass `skill-finder` itself (i.e., would this be a top-3 result if someone searched for it)? Yes / no?

---

**Q5 — Top-N + Output Discipline**

→ **How many candidates to surface by default?**
- 1 (best only — when you trust the search to find the obvious winner)
- 3 (DXR — gives you alternatives but doesn't overwhelm)
- 5 (deeper choice if the space is fragmented)
- 10 (research-mode, rare)

→ **Always include 1 "alternative-approach" pick?** Even if lower-quality, sometimes the unconventional pick teaches more. DXR doesn't enforce; you can.

→ **License-non-permissive handling:** when a top result has GPL/AGPL/proprietary:
- Surface as reference-only with clear note (DXR default)
- Skip entirely from results
- Surface only if no permissive alternative exists

→ **Anthropic-official skill in same space:** if an official Anthropic skill solves a piece of this problem (e.g., `pdf`, `pptx`, `mcp-builder`, `slack-gif-creator`):
- Lead the brief with it (DXR default — "use this, it's already production-grade")
- Surface alongside community options
- Skip if community options are more agency-specific

---

**Q6 — Storage + Auto-Save Pattern**

→ **Where should Foundation v0 land?**
- Inline in chat output only (DXR default — user copies + reviews + saves manually)
- Auto-create file at `~/.claude/skills/<new-skill-name>/SKILL.md` (immediate, faster but no review)
- Push to your private skill-repo as a draft branch / PR (best for team-reviewed skill lifecycle)
- Save to a "skill-drafts" Notion/Google Drive folder for async review
- Other?

→ **Skill-name convention:** when the skill creates the folder path, what's your naming convention?
- DXR: `kebab-case` (e.g., `call-context-pack`)
- camelCase / PascalCase / snake_case?
- Prefix pattern? (e.g., `dxr-<name>`, `ops-<name>`, `client-<name>`)

→ **Versioning:** when iterating on the same skill (v0 → v1 → v2):
- Overwrite the SKILL.md (DXR default — git tracks history)
- Keep numbered versions (`SKILL-v0.md`, `SKILL-v1.md`)
- Use semver in frontmatter and a single SKILL.md

---

**Q7 — Onboarding + Team-Habit Embedding**

→ **Will this skill be part of new-team-member onboarding?** (i.e., when a new team member proposes their first skill, this skill runs as a check — "before you build, here's what exists")
→ **Pattern enforcement:** should this skill be **required** before any new skill build at your agency, or just a recommended pre-step?
→ **Team-share of findings:** when this skill surfaces a top-3, should those candidates also auto-archive somewhere for future-reference? (so the search results compound over time, not just one-off)
→ **Cross-team learning:** if your agency has multiple skill-builders, should this skill flag *"hey, someone on your own team already built X — see <internal link>"* as a recursive check?

---

**After all 7 answers, do this:**

1. **Rewrite the entire SKILL.md** with these substitutions:
   - **Frontmatter triggers** → Q4's language + Q1's team-vocabulary
   - **Origin paragraph** → Q1's pain (replace the DXR 6-skills-built-blind paragraph with the user's specific frustration)
   - **The Job / Math** → recalculate with Q1's skill-build volume target
   - **Search Surfaces section** → Q2's keeps + adds + drops (lead with their internal repo if specified; include trusted orgs explicitly)
   - **Scoring criteria** → Q3's thresholds + weight changes; license rules explicit
   - **Top-N rule** → Q5's count + alternative-pick rule
   - **Foundation v0 template** → Q4's voice, mandatory sections, frontmatter convention
   - **Output discipline section** → Q5's license-handling + Anthropic-official handling
   - **Storage pattern** → Q6's destination, naming convention, versioning
   - **Onboarding + team-habit section** → if Q7 says required, add an "Operational Pattern" section that embeds this skill as a precondition for any skill build at the agency
   - **Cross-team learning hook** → if Q7 says yes, add the recursive-check pattern
   - **Edge Cases** → keep DXR's + add anything from Q3-Q7 specifically (e.g., compliance-licensed industries needing stricter license filters)

2. **Output the full SKILL.md as a single Markdown code block.**

3. **End with this instruction:**
   > Save as `~/.claude/skills/skill-finder/SKILL.md`. Restart Claude Code.
   >
   > **Test on a real skill-need.** Say: *"I want to build a skill for [specific thing on your roadmap]"*. Check that:
   > 1. Top 3 results are actually relevant + would have saved you time
   > 2. Extracted Pattern is specific to your topic (not generic)
   > 3. Foundation v0 reads like *your voice*, not generic
   >
   > If any of those fail, come back and tell me — we'll tune the scoring or voice template.
   >
   > **Operational rule (recommended):** make running this skill the first step before any new skill build at your agency. Even if you're sure it's greenfield. Especially then.

**Keep the skill's bones intact:** 3-section research-brief (Top-3 + Pattern + Foundation v0), never-pad-to-three rule, license discipline, single action line at end, demo-mode fallback, success metrics framework. The agency keeps the *what* and *how*; the *surfaces, thresholds, foundation-template, storage* become theirs.

**Begin now with Q1.**
