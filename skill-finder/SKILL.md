---
name: skill-finder
description: Use this skill BEFORE building a new Claude skill from scratch. Searches GitHub (Anthropic's official skills repo, community Claude skills, related agentic-work repos, topic-specific solutions) for repositories that already solve the problem you're about to solve. Scores the candidates by recency, popularity, license, and pattern clarity. Extracts the strongest pattern. Drafts a Foundation SKILL.md you fork, customize, and ship — saving you weeks of reinventing wheels. Triggers on phrases like "I want to build a skill for X", "ich brauch einen skill der Y macht", "skill foundation für Z", "find me a skill that does W", "ist sowas schon gebaut für V", "what skills exist for U", "research existing skills for T".
---

# Skill Finder (The Pre-Step for Every Skill)

> Don't reinvent. Fork. Skills bauen Skills.

## The Origin (why this exists)

The first six DXR skills were built without this one. Every single time, halfway through the build, we'd discover that someone had already solved 60% of the problem on GitHub. Weeks of work that should have been hours. Patterns we re-derived that already had 2k stars and a clean SKILL.md somewhere.

The pattern was the same: the problem felt unique enough to start fresh, but it never actually was. *"Build a skill that drafts call-prep briefs"* → 5 existing solutions, all forkable. *"Build a skill that posts to multiple social platforms"* → 8 existing solutions, two of them excellent. *"Build a skill for managing customer onboarding"* → 4 existing solutions, plus Anthropic's official `pdf` and `mcp-builder` skills that solve adjacent pieces.

So we built this skill as the **pre-step**. Before any new skill: `skill-finder` runs first. It searches the surfaces, scores candidates, extracts patterns, and drafts a Foundation SKILL.md. The Foundation isn't your final skill — it's the starting point that has the edge-cases someone else already discovered baked in.

**Skills bauen Skills.** Operating-system thinking, not one-off code.

## The Job (what this replaces)

**Before:**
- New skill idea → start writing SKILL.md from scratch
- 3 days in: discover existing skill that solves 60% of your problem on GitHub
- Either restart (lose 3 days) or push through (carry technical debt forever)
- Re-derive edge cases that someone else already documented
- Multiple agency teams building variants of the same skill in parallel, never aware of each other

**After:**
- New skill idea → `skill-finder` runs first (30-60 sec)
- Top 3 existing solutions surfaced with their patterns extracted
- Foundation SKILL.md v0 drafted — combines best patterns + your context
- You fork → customize → ship (1 hour vs. 3 days)
- Knowledge of public ecosystem becomes table-stakes, not luck

**Math:**
- Avg new-skill development without skill-finder: 6-12 hours, lots of dead-ends
- With skill-finder: 30-60 sec research + 1-3 hour customization
- **5-10× speedup on skill-creation lifecycle**
- Compounds: each new skill ships faster + with fewer bugs (because existing edge-cases already known)

## When to fire this skill

Trigger this skill whenever:
- User says *"I want to build a skill for X"* — before any other skill-creation work
- User says *"ich brauch einen skill der Y macht"*
- A pattern is repeated 5+ times and the user is considering codifying it
- An existing skill is breaking on an edge case — search for similar skills that may have already solved it

Do **not** fire for:
- General Claude-feature questions ("what can Claude do?")
- Skill *usage* questions (how to invoke an existing skill) — that's a separate concern
- Vague problems not yet framed as a skill ("I want better AI workflows")

## Inputs (data sources)

| Source | What to search | Notes |
|---|---|---|
| **GitHub: `anthropics/skills`** | Anthropic's official public skills repo | First-class — well-maintained, production-tested |
| **GitHub: `<topic> SKILL.md` in:file** | Community Claude skills | Filter for recent + popular |
| **GitHub: `<topic> claude agent`** | Related agentic work | Broader pattern source |
| **GitHub: trending repos in agent/AI tag** | Recent activity | Catch the newest patterns |
| **GitHub: topic-specific repos** | e.g., "deploy CLI tools" for a deploy skill | Pattern source even if not Claude-specific |
| **User's own org's repos** | Internal/private skills | If user provides their org name |
| **Awesome-lists / curated indexes** | `awesome-claude`, `awesome-llm-agents` | Higher signal-to-noise than raw search |

**Demo mode:** Use `demo-fixtures.md` for sample search results when offline.

## The Process (ordered phases)

### Phase 1 — Sharpen the topic (5 sec)

User says *"I want a skill for X"*. If X is vague (*"better marketing"*, *"automate stuff"*), ask exactly one clarifying question to narrow it. Otherwise proceed.

Reformulate into a tight, searchable topic:
- *"I want a skill that drafts pre-call briefs from CRM + email"* → searchable as `call prep CRM SKILL.md`, `pre-meeting brief generator`, `sales call context Claude skill`
- Always check `anthropics/skills` first for adjacent official skills (`pdf`, `mcp-builder`, `pptx`, `slack-gif-creator` may have overlapping patterns)

### Phase 2 — Search the surfaces (10-20 sec, parallel)

Run search queries against:
1. `github.com/anthropics/skills` (official) — first priority
2. `github.com/search?q=<topic>+SKILL.md` (community)
3. `github.com/search?q=<topic>+claude+agent` (related agentic work)
4. Topic-specific (e.g., for a deploy skill: search GitHub for "deploy CLI" + recent activity)
5. User's private GitHub org if specified
6. Curated awesome-lists

Filter for:
- Last commit within 12 months (default — adjustable in customization)
- Stars ≥ 20 (default floor — adjustable)
- Not archived
- README/SKILL.md exists (not just code)

### Phase 3 — Score each candidate (10-20 sec)

For each candidate, score on a 10-point scale:

| Criterion | Weight | Signal |
|---|---|---|
| **Pattern clarity** | 25% | SKILL.md is well-structured, sections present, intent obvious |
| **Recency** | 15% | Last commit within 6mo > 12mo > older |
| **Popularity** | 15% | Stars + forks + traffic |
| **License-friendliness** | 15% | MIT/Apache > BSD > GPL > AGPL/proprietary (which can be referenced but not copied) |
| **Code reusability** | 15% | Self-contained, no exotic dependencies |
| **Edge-case coverage** | 10% | Issues + PRs show edge-cases discovered + fixed |
| **Community signal** | 5% | Active issues, recent PRs, contributor count |

Read the README and the actual SKILL.md (or equivalent) of each — never score from title alone.

### Phase 4 — Pick the top 3

Select the 3 highest-scoring candidates. **Never pad to 3 if genuinely fewer.** If only 1-2 strong candidates exist, surface them and state clearly: *"Only N strong candidates. Pattern is genuinely greenfield."* Foundation v0 then gets built from general agentic conventions + the user's context.

### Phase 5 — Extract the strongest pattern

Across the top 3 (or fewer), distill what they share + where they diverge:

- **Common skeleton:** what sections do all of them have?
- **Trigger phrase patterns:** how do they frame the description?
- **Input shape:** what data do they require?
- **Output shape:** what do they produce?
- **Edge-case handling:** which weird cases do they cover?
- **Anti-patterns called out:** what do they explicitly avoid?

This becomes the "Extracted Pattern" section of the output.

### Phase 6 — Draft Foundation SKILL.md v0

Use the extracted pattern + user's stated context + general best-practices to draft a starting SKILL.md. This is **v0** — not the final. The user will fork, customize trigger phrases, swap in their tools, adjust voice.

The Foundation v0 should have:
- Frontmatter (name + description with placeholder triggers)
- Origin paragraph (placeholder for user's pain story)
- What it produces (extracted shape)
- Process (ordered phases drawn from the best of the 3)
- Edge cases (the union of edge cases from the 3)
- Anti-patterns (the strongest anti-patterns from the 3)
- Voice (placeholder for user)
- Demo mode (recommended convention)

## Output (the 3-section research brief)

```markdown
## 🔎 Top 3 Existing Solutions

### 1. [Repo name] · [stars]⭐ · [license] · [last-commit-date]
**Link:** https://github.com/[owner]/[repo]
**What it does:** [1-line summary, specific]
**Key pattern:** [the strongest pattern this repo demonstrates — be specific, not generic]
**Edge-cases handled:** [2-3 notable edge-cases this repo covers]
**Weakness:** [1 thing this repo doesn't do that you might need]
**Score:** 8.2/10

### 2. [Repo name] · ...
[same structure]

### 3. [Repo name] · ...
[same structure]

---

## 🧩 Extracted Pattern

**Common skeleton across the top 3:**
→ [Section X is universal — they all have it]
→ [Section Y is consistent — pattern is to do Z]

**Trigger phrase pattern:**
→ [What language they use in the description field — e.g., "Use this skill when..."]
→ [Pattern: triggers include both EN and DE phrases / both verb-led and noun-led queries]

**Input shape:**
→ [What data the skill needs — list]
→ [How they handle missing inputs — fallback chain]

**Output shape:**
→ [Common output structure — markdown sections, code blocks, etc.]

**Edge-case handling:**
→ [The 3-5 edge cases worth lifting verbatim]

**Anti-patterns (worth keeping):**
→ [The "never do X" rules from the top 3]

---

## 📝 Foundation SKILL.md (Draft v0)

```markdown
---
name: <your-skill-name>
description: [draft description with placeholder triggers — user customizes]
---

# <Your Skill Title> (<Co-Star>'s Pattern, codified)

> [Placeholder one-liner — describe the value]

## Origin
[Placeholder — write your team's pain story here. Example pain from top-3 research: <one line>.]

## What this skill does
[Drafted from extracted pattern — user adjusts]

## Inputs
[Drafted from extracted pattern]

## The Process
[Phase-by-phase, drafted from extracted pattern]

## Output (the template)
[Drafted from extracted pattern]

## Quality Bar
[Drafted from extracted pattern]

## Anti-Patterns (NEVER do)
[Lifted from top 3]

## Edge Cases
[Lifted from top 3 + your own context placeholders]

## Voice
[Placeholder]

## Demo Mode
[Recommended convention]
```

---

**Next move:** Fork pattern from `[top-1 repo]` for trigger phrasing + input handling. Adapt voice + tools to your context. Test 3× manually before committing. Re-run `skill-finder` for the *next* skill before building it.

*[Demo mode — using fixture results]* (only if demo)
```

## Quality Bar (what "good" looks like)

**Auto-accept the brief if:**
- 3 candidates surfaced with all metadata (stars, license, last-commit, link) — or fewer with clear acknowledgment
- Each candidate has: 1-line summary, key pattern, edge-cases, weakness
- Extracted Pattern is specific (not "they all have a description field")
- Foundation v0 is complete: frontmatter + all major sections drafted
- Single Next-Move action line at the end

**Auto-reject (regenerate) if:**
- 3 candidates surfaced but one is clearly weak just to fill the slot
- Extracted Pattern is generic ("they use markdown")
- Foundation v0 has obvious gaps (missing sections)
- Top-1 has incompatible license but skill copied code anyway
- No Next-Move action

**Ask user if:**
- Topic is vague (Phase 1)
- Zero candidates found (confirm: is this really greenfield, or did the search miss?)
- Multiple licenses non-permissive (confirm reference-only vs. fork-able)

## Anti-Patterns (NEVER do)

- **Never dump links without patterns.** Every link must come with a 1-line "what's the key pattern here".
- **Never copy code verbatim if license is non-permissive.** Surface license per candidate. If GPL/AGPL/proprietary → reference pattern only, do not fork.
- **Never pick 10 candidates.** Three. Best three. If fewer exist, say so.
- **Never write the user's final SKILL.md.** Foundation v0 only. Their skill = their voice + their context.
- **Never skip reading the actual SKILL.md/README.** Title isn't enough. Read the content.
- **Never recommend an archived repo.** Active only.
- **Never miss the official Anthropic skill if one exists** for adjacent pattern. Lead with it.

## Edge Cases

| Case | Handle |
|---|---|
| Zero strong matches | Don't pad. Surface 1-2 if they exist, or state: *"Pattern is genuinely greenfield. Foundation v0 built from agentic conventions + your context."* |
| All candidates non-permissive license | Reference patterns only. Do not copy code. Build Foundation v0 from pattern-knowledge, not code. |
| Topic too vague | Ask exactly one disambiguation question before searching. Don't search vague queries. |
| Anthropic-official skill exists for exact topic | Lead with it. Don't keep searching wider before flagging it. *"`anthropics/skills/<skill>` already does exactly this — start there."* |
| Topic is a meta-skill (skill for managing skills) | Surface `mcp-builder` from Anthropic's official + the meta-pattern from this very skill. |
| Multiple competing patterns (no clear winner) | Surface all 3, name the trade-off explicitly. User picks. |
| Repo looks abandoned but pattern is gold | Include it with a note: *"Repo inactive since X, but pattern is strong. Worth lifting + maintaining locally."* |
| User's internal/private repos relevant | Include them with a note that they're internal-only. |
| User asks during an existing skill-build (mid-flight) | Run skill-finder retroactively. Sometimes catches an existing solution worth abandoning the current attempt for. |

## Voice

- **Research-analyst tone.** Lead with the picks, end with the action.
- **No filler.** No "I found these interesting...". Just: candidate, pattern, score.
- **Direct.** No hedging when a pattern is clear. No false-certainty when it isn't.
- **EN/DE-mix natural** if user works in mixed env.

## Integration Hooks (chain with other skills)

- **Pre-step for EVERY new skill build** — this is the skill that runs before every other skill ever gets built
- **Recursive:** if extracted pattern includes routing to other skills, suggest those too
- **Downstream:** Foundation v0 from this skill is the input for the user's customization → final SKILL.md commit
- **Schedule-pair:** Not a cron. Always event-triggered (when user has a new skill idea).

## Demo Mode

If no GitHub API access (rate-limited or offline), use `demo-fixtures.md` for sample search results. Demo state flagged: `[Demo mode — using fixture results]`.

## When to schedule

**Not a cron candidate.** Pure event-triggered.

But: can be embedded in **agency-onboarding flow** — when a new team member proposes their first skill, this skill runs as a check ("before you build, let me show you what exists"). Embeds best practice as a habit.

## Success Metrics

- **Fork-Rate:** % of times user actually forks a pattern from search results (vs. starting from scratch anyway). Target: 70%+.
- **Skill-Build Speed:** time from "I want to build X" to v1 SKILL.md committed. Target: 1-3 hours (down from 6-12).
- **Edge-Case Discovery Rate post-launch:** how often does the user hit an edge case in production that wasn't in their Foundation v0? Should trend toward zero (because the search-extracted edges are baked in).
- **Unique-vs-Existing Ratio:** % of new skill builds that ARE genuinely greenfield vs. forks. Healthy: 30% greenfield, 70% forks-with-customization.

---

**Customize for your agency.** This skill is the most stack-agnostic of the seven — the customizations are subtle but meaningful:
- Add your private GitHub org as a search surface
- Set your team's scoring thresholds (stars floor, recency cutoff, license rules)
- Define your Foundation v0 template style (your voice, your mandatory sections, your frontmatter conventions)
- Configure where Foundation v0 gets saved (inline only? auto-create file? push as PR?)

Open `CUSTOMIZE.md` for the 7-question conversation starter. 3 minutes.
