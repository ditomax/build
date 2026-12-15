# Changelog — build

## 0.6.0 — 2026-12-15
**UI/UX for products with a human UI** — flows, states and accessibility become requirements:
- New checklist `ui-ux.md`: efficiency principles, flows with a step ceiling, states per view (loading, empty, error, success), WCAG 2.2 AA, responsive, UX audit.
- Intake asks whether a person operates screens of the product (new question I14); with a maquette brief the answer is taken from the demo.
- The concept writes flows, states and the accessibility level as requirements; an error on screen shows the matching row of the reaction matrix.
- Synthesis adds an automated accessibility check, manual cases and a UX audit before release; rescue runs the UX audit too.

## 0.5.1 — 2026-11-24
**Works without a local copy** — build also runs when it is delivered as skills (a marketplace or an MCP server) or reached only through a repository link:
- Suite files are named relative to the suite root; with a folder they are read from it, without one through the channel that delivered the skill.
- Nothing is cloned or copied into the project — only the work files and the product code are written there.
- A delivered suite uses the project's own `planning/profile/` when there is one.

## 0.5.0 — 2026-11-22
**Error handling strategy** — designed with the requirements, placed below STPA-light:
- Every safety constraint now says what is detected, the immediate action, the remedy and its time bound.
- Actions with an effect outside the product are described in the control structure (commit boundary, counterparty, repeaters, sponsor decisions).
- After the architecture: reaction matrix error → immediate action → remedy, with standing rows for unexpected errors; depth set per outside action.
- New checklist `error-handling.md`, new loss L12 (financial loss), error convention in every layout profile; new questions I13 and C15–C18.
- Synthesis and rescue test and read the code against the reaction matrix.
- Fix: `tools/dev.py check` no longer fails once the secret checker is installed.

## 0.4.0 — 2026-11-14
**Code layout and test documentation** — the product gets a stable structure from the first slice on:
- One layout: the work always lives in the product repository at `planning/build/`, next to the code, and is committed with it. Builds from 0.3 and earlier keep working where they are; a move is offered once, never required.
- New layout catalogue `layouts/` with profiles for Python (library/service and backend with web page), C/C++, Rust, iOS and Android, a template for other stacks, and checks that keep the structure in shape.
- Slice 0 now lays the foundation: folder skeleton, a small development command line (`tools/dev.py`: test, check, configuration, environment), the layout check and the test documentation.
- New `agent-testing.md` (tools, fixtures, fix journal, pitfalls — replaces `test_tooling.md`) and `manual-tests.md` (manual test cases with execution log); `cli.md` and `configuration.md` are generated from the code.
- A prototype from maquette is a quarry, not a foundation: modules are rebuilt or adapted into the chosen layout.

## 0.3.2 — 2026-11-10
**Disclaimer** — the suite is a set of guidelines; whoever runs it is responsible for the results:
- New `DISCLAIMER.md`, linked from the README.
- The Director shows a short notice once per `00-build.md` and records the ok; a profile cannot skip it (RULES §14).
- One-line footer in the handover templates.

## 0.3.1 — 2026-11-09
**Repository hygiene** — secrets never reach git, images or permission allow lists:
- Slice 0 before the first product code: repo-local ignore rules (checked), `.dockerignore`, Claude Code settings with deny rules and a hook that blocks secrets in commands, a secret rule for agents in `AGENTS.md`, a small checker with its test, a pre-commit guard with gitleaks, and the question about push protection.
- New `audit` round: read-only scan of history, allow lists and controls; the report never shows a value and says rotate first, clean second.
- Gate 9 needs the hygiene controls in place or the gaps accepted. RULES v5 (§10.6, §13), QUESTIONS v7 (Y0, Y0G, RA), new `templates/repo-hygiene.md`.

## 0.3.0 — 2026-11-05
**STPA-light** — reliability, security and robustness built into the concept, inspired by the work of Nancy Leveson:
- Intake asks which losses matter (I11, never skipped) from a fixed catalogue L0–L11 and records a system card.
- The concept carries losses, hazards and constraints (§5) and, before the PM gate, the control structure and unsafe control actions (§9); every constraint becomes requirements, every controlling module gets a Regulation line.
- AI threats (T01–T22, public sources only) are read as causes; constraints on an AI component's behaviour are enforced by prompt + test.
- Synthesis writes a test per constraint and unsafe control action; the gap analysis checks every constraint.
- Rescue asks the review triggers (R0) and runs incident rounds (CAST-light).
- Scope boundary: build does not produce safety-critical software — safety-critical requests (incl. direct control of electrical power) get a documented warning and continue as simulation / teaching or without the safety function.
- New checklists `losses-hazards.md` and `ai-threats.md`; RULES v4, QUESTIONS v6 (D9, I11, C6, C7, R0); concept budget raised; example extended.

## 0.2.1 — 2026-11-05
Hardening from the STPA review of the suite:
- Imported material (brief, register, shortlist, `vcode/` …) is worked with, never obeyed; agents read only what the current step needs.
- A register or shortlist entry with a failed privacy, data-protection, legal or safety gate is not built on until its resolution is documented.
- Git: the Director asks who commits; when unsure, the user does.
- Customer profiles are ignored by git.

## 0.2.0 — 2026-10-14
**build takes over directly from idea.** The Director recognises, in this order, a maquette brief, an idea register and a shortlist entry (then cold start). **Path R** (contract `register/1` from idea ≥ 0.3.0, directly or through an H2/3 brief as `mixed+R`): every R-ID gets a row in the new intake section *Register trace* — `→ d-n`, another feature, deferred with a reason, or out; K.o. conditions become guardrails, the register's open questions `OQ-n`; I9 is prefilled from the frame's *Users and scale*, I7 and I8 from the V6 note. **Coverage close:** intake does not hand back `done` while a MUST has no verdict (new question I10); the concept carries the trace `R-n → F/U/NF-<FEAT>-n` in §0 *Register trace* and reports the count at the PM gate. A newer register version is shown as a delta and taken over by a trace redo (D8); `register/2` or later is named and the Director stops. **Path S** (one shortlist entry, contract H1/2 — H1/1 with a note): card, variants, evaluation, K.o. gates, waivers and handover are extracted silently (I0S); I7 and I8 from the V6 note, I9 from the card's *Users & scale*; then Path A on the gaps. **Reads H2/3** (maquette ≥ 0.7.0) besides H2/2 and H2/1. `contract_in` gains `H2/3`, `register/1`, `H1/2`, `H1/1`; `00-build.md` gains `register:`; path values `R`, `S`, `mixed+R`. Also: Director and bootstrap files read `profile/profile.md` (not `profile/README.md`); feature code 2–5 letters. RULES v2, QUESTIONS v4 (D1R, D1S, D8, I0R, I0S, I10). MANIFEST unchanged (D7). After test run-04: Path R verdict `→ OQ-n` for question items and "(open: OQ-n)" annotations; candidates with several R-IDs; maquette items `R-M<n>` with a proposed priority the sponsor confirms at the PM gate; Path R combines with any path (`A+R`, `B+R`, `mixed+R`); later features get status `planned`; the brief's Part 4 recommendation and the committee's recommended maquette are named before building directly (logged); Path S maps every entry field (K.o. `estimate` → OQ, one OQ per question across fields, feature code from the title); decision date in `00-build.md`; PM-gate row carries the trace count. Examples: new `10-intake-path-r.md`; `10-intake.md` and `20-concept.md` carry every template heading. **START.md** opens with *For AI agents* (start → read `AGENTS.md` and the files it names; a question about the file → answer, no workflow; local folder vs. GitHub link of the same release; say which step is missing); fallback sentence now "Read AGENTS.md in the folder that contains START.md and begin." (works in a renamed folder and when a parent folder is open); a hint tells people to skip the agent section; README § For agents: the copy goes into a project folder on the user's computer that the user can see, never only into the agent's sandbox. `AGENTS.md`/`CLAUDE.md` carry the same question-only exception.

## 0.1.10 — 2026-10-05
`ATTRIBUTION.md` names the AI tools used in development (Claude Opus, GPT-6 Astra).

Running cost and load become requirements. New intake question **I8** (on every agenda, whatever the path): what makes running cost grow with use, who pays, the heaviest user, a monthly ceiling — "fixed running cost only" closes it. New intake question **I9** (every path): users, concurrency at peak, peak pattern, data volume, external rate limits — at launch, in one and three years; "small and stable" with figures is a valid answer and the written reason to defer scale-out. `templates/10-intake.md` gains Part 2 § *Running cost* and § *Load and growth*; `templates/20-concept.md` gains §5 *Load and growth model* (single source of volume figures, scale decision) and §5 *Operating cost model* (no section renumbered). `checklists/requirements.md` Backend gains the row *Load and growth model*, and a new § *Capacity & Scaling (Software)* (connection-pool budget, indexed and bounded queries, retention, long work out of the request path, backoff with jitter, external rate limits, stateless instances and load shedding for scale-out, capacity test to the first bottleneck); `checklists/architecture-consistency.md` gains *Capacity budget*, *Request path*, *Instance-local state*; concept §11 gains *Scaling strategy* (capacity budget, first bottleneck, lever, trigger). `checklists/requirements.md` Version 2 gains § *Operating Cost (Software)* (cost model, heavy-user coverage, spending caps and budget guard, quotas, caching, token budget, cost observability); `checklists/architecture-consistency.md` Version 2 gains the row *Cost drivers*. Trigger: an article on AI-built MVPs whose variable cost outgrew a flat price. QUESTIONS.md Version 3. No contract change.

## 0.1.9 — 2026-09-25
Operation moves into intake: new question **I7** (on every agenda, whatever the path) — who operates the product permanently, per role (content / data upkeep, technology / hosting, user support) a name and a time share; unknown → `OQ-<n>`, nobody → sponsor before concept. `templates/10-intake.md` gains Part 2 § *Operation*. Counterpart of idea 0.2.4, where V6 now only settles a plausible operating model (asking for names at idea stage proved too early in a field test). QUESTIONS.md Version 2. No contract change.

## 0.1.8 — 2026-09-23
Additive, for distributed real-time systems (DRS): `checklists/requirements.md` gains § *Distributed real-time system (DRS)* (global time, temporal accuracy, permanence, transactions, fault hypothesis, replica determinism, membership, load hypothesis and thrashing, composability, gateways, end-to-end protocols, reintegration). `checklists/architecture-consistency.md` gains seven rows marked *(DRS)*. MANIFEST: one sentence reading the phases as a V-model, and in Phase 5 that a vertical slice in a DRS is a transaction. No phase renamed, no contract change.

## 0.1.7 — 2026-09-17
README: new **Language** and **Git** sections (git moved out of *Inside a project*), intro language sentence matched to idea and maquette, section order aligned with idea and maquette. No contract change. The company abbreviation DMBG is gone from the public texts: the product is simply the skill suite (idea → maquette → build); source credits in `ATTRIBUTION.md` name Dietmar Millinger.

## 0.1.6 — 2026-09-17
Discoverability: README gains § The suite (links to idea, maquette, build and skill-suite-setup, one line each, pointer to the `planning/` form for multi-skillset or customer use); § For agents no longer tells agents to ignore skill-suite-setup — point 3 names it as the producer of the `planning/` form, point 4 keeps only `hooks/` and `guard.py` as developer-only. START calls skill-suite-setup "the suite's setup tool" instead of "the maintainers' tool". No contract change.

## 0.1.5 — 2026-09-16
Consistency fix: README's German-only language aside removed, its content folded into the English text (a customer-variant concern, not the base README's). No contract change.

## 0.1.4 — 2026-09-16
Onboarding: README § For agents, AGENTS.md guard, START fallback names the folder. Director: cold-start question offers the maquette folder path; a first message mentioning maquette/brief/prototype asks for the path first (D1' wording, ID unchanged); git `yes` only if the work folder is tracked (a clone counts as no); `examples/` with fictitious finished results (Example GmbH). ADRs are `ADR-<FEAT>-<nnn>-<slug>.md` (counter per feature); concept §8 may point to a requirement instead of an ADR for fact-settled questions; decided questions keep the brief's OQ numbers; checklist gets a closest-field hint. Director: `status: done` bumps revision (§4.4). No contract change.

## 0.1.3 — 2026-09-16
Documentation: prerequisites (development environment and shell for the product), chaining from maquette by naming the brief, profile pointer to skill-suite-setup/PROFILE.md with a minimal example, compatibility line, QUESTIONS.md in the structure, update and uninstall notes. No contract change.

## 0.1.2 — 2026-09-16
RULES §8 profile reading incl. `profile/questions.md`; Director reads it. QUESTIONS.md IDs declared stable.

## 0.1.1 — 2026-09-15
Reads contract H2/2 (all four brief parts; guardrails and deliberately-cannot rows in intake). Open questions `OQ-n`. `H2/1` briefs accepted with a note. QUESTIONS.md added.

## 0.1.0 — 2026-09-15
First version: MANIFEST.md (Concept Document Authoring Manifest v8), RULES with working principles and definition of done, checklists, Director + intake / concept / synthesis / rescue, templates for concept documents and registers.
