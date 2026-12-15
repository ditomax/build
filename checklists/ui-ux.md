# UI/UX — Checklist

**Version 1**

**A user interface is a requirement surface, not a styling layer: every screen a person operates gets flows, states and accessibility as numbered `U-` requirements with falsifiable acceptance.**

Companion to `RULES.md` and `checklists/requirements.md`. Applies when intake records a **human UI** (I14): screens a person operates — web, mobile, desktop, an embedded display. A product without one writes "not relevant for this feature" in concept §4 and skips this file. A user CLI gets §2 and §3 only (steps, defaults, error prevention, feedback); the dev CLI (`tools/dev.py`) is not a user interface.

What maquette already settled arrives through the brief — click path (Part 1), slices with acceptance and design choice (Part 3), `cU-` candidates with their edge cases — and is taken over, never re-asked. This checklist adds the measure: how many steps, which states, which accessibility level, and how it is tested.

---

## 1. Words

| Term | Meaning | Example |
| --- | --- | --- |
| flow | the path from a person's entry to a result they wanted: entry → main action → completion with feedback | open the order → change the quantity → "saved" |
| step | one thing the person must do: a click, a choice, a typed field, a page change | three steps from list to saved change |
| step ceiling | the maximum number of steps a flow may take — the flow's acceptance | "≤ 3 steps for the frequent case" |
| primary action | the one thing a view exists for; at most one per view | "Save", "Find product" |
| state | what a view shows besides the happy path: loading · empty · error · success | "No orders yet — create the first one" |

## 2. Efficiency principles — each one becomes a requirement or a reason why not

| Principle | Asks | Becomes |
| --- | --- | --- |
| **Step minimisation** | which step can go, which can be merged, which entry is typed twice? | step ceiling per flow (§3) |
| **Progressive disclosure** | what does this step really need — what is an expert or rare option? | U row: rare options behind one named control, never on the main path |
| **Smart defaults** | what can be preselected, remembered, completed or suggested from context? | U row per default with its source ("last used site", "today") |
| **Fitts's law** | is the primary action large, unambiguous and where the eye and pointer already are? | U row: position and size of the primary action; touch targets (§5) |
| **Hick's law** | how many choices does one view offer at once? | U row: choices per view bounded, or grouped / searched beyond that bound |
| **Error prevention before error message** | can the wrong input be made impossible or caught while typing? | U row: input format shown, inline validation, invalid options explained before they are disabled |

## 3. Flows — per main user goal

1. Name the main user goals (from the brief's click path and Part 1, otherwise from intake I14) — usually two to five.
2. Write each as **entry → main action → completion and feedback**, one line per step.
3. Remove what does not serve the goal: branches, a change of medium (print, e-mail, another tool), double entry, a confirmation that protects nothing.
4. Give each flow a **step ceiling** for the frequent case as its acceptance — a test or a manual case counts the steps.
5. A destructive or irreversible step gets **undo** or a confirmation that names the consequence; a confirmation on everything is not prevention.

## 4. Views and states — per view

- **One primary goal per view**; every element is primary, secondary or tertiary — and looks it.
- **States**, each a U row or "not relevant — reason":
  - **loading** — what the person sees while waiting, and from which wait time on (the NF time bound of §5 load and growth decides);
  - **empty** — what the view says and offers when there is nothing yet (first use) and when a filter finds nothing;
  - **error** — what the person sees and can do next. **An error state shows the indication of an E row** (concept §11 *Error handling*, `checklists/error-handling.md` §8): the U row cites the `E-<FEAT>-n` and adds only the screen — wording, place, next action. It never defines its own reaction; a screen for an error no row knows is a missing row (ignore test);
  - **success / feedback** — every action that changes something gets visible confirmation (Nielsen: visibility of system status).
- **Interaction behaviour** of the primary action: hover / focus, disabled (with the reason shown), busy while running, done.

## 5. Quality standards

| Area | Required | Verified by |
| --- | --- | --- |
| Visual hierarchy | one primary action per view; secondary actions visibly lower; information never styled as an action | UX audit (§7) |
| Nielsen heuristics | system status visible; consistency across views; recognition rather than recall; a clear way out (cancel, back, undo) | UX audit (§7) |
| Accessibility — WCAG 2.2 AA | text contrast ≥ 4.5:1 (large text 3:1); every input has a visible label — a placeholder is not a label; full keyboard operation in a logical tab order with visible focus; no information by colour alone; text zoomable to 200 % without loss; touch and click targets ≥ 24 × 24 CSS px | automated check (axe, Lighthouse or the platform's accessibility scanner) in CI + manual keyboard and screen-reader pass (`MT`) |
| Accessibility obligation (public sector / EU) | EN 301 549 on top of WCAG 2.2 AA — a profile may require it | the above + conformance statement |
| Responsive — desktop | efficient for frequent users: keyboard shortcuts for the primary action, multi-column overview where it saves steps | manual case on the reference screen size |
| Responsive — mobile | primary action within thumb reach, vertical flow, no hover-only functions | manual case on a real device |
| Language | UI text in the project language and the vocabulary of `CONTEXT.md` | UX audit (§7) |

## 6. Where it lands

| Stage | What happens |
| --- | --- |
| intake | I14: is there a human UI — which users, which devices, which main flows? With a brief the answer is extracted (click path, slices, design choice) and confirmed. Yes → this checklist joins the concept's agenda (Part 3). |
| concept §4 | flows with step ceilings, states per view, primary actions, defaults and accessibility level as `U-<FEAT>-n` rows; the accessibility level is one NF row (WCAG 2.2 AA unless the profile requires more). Error states cite their E row. |
| synthesis | automated accessibility check in CI; step ceilings tested end to end where the stack allows, otherwise an `MT` case; look and feel, real devices, keyboard and screen-reader pass as `MT` cases; the UX audit (§7) in §14 before the release point. |
| rescue | the UX audit as part of the scan, when the product has a human UI. Every finding changes behaviour: a concept redo, then a synthesis slice — never a refactor. |

## 7. UX audit

Walk every main flow and every view of the running product — not the concept, not screenshots. One row per finding:

| # | Where (view · flow) | Finding | Priority | Principle broken | Fix |
| --- | --- | --- | --- | --- | --- |
| 1 | <view, step> | <what slows, confuses or excludes a person> | high · medium · low | <step minimisation · progressive disclosure · smart default · Fitts · Hick · error prevention · hierarchy · Nielsen <which> · WCAG <criterion> · responsive · language> | <concrete and checkable: "primary action right-aligned in view, secondary links as text buttons" — never "make it more modern"; existing U-ID or a new one via concept redo> |

**high** — a person cannot finish a main flow, or a WCAG AA criterion fails. **medium** — a main flow exceeds its step ceiling or a state is missing. **low** — everything else.

## 8. Pitfalls

| Don't | Do instead |
| --- | --- |
| "Usable", "intuitive", "modern" as acceptance | a step ceiling, a named state, a WCAG criterion |
| Design only the happy path | loading, empty, error and success per view |
| Write error texts in the UI that the reaction matrix does not know | cite the E row; a new error is a new row first |
| Placeholder text as the only label | a visible label; the placeholder is an example at most |
| Confirm every action | undo where possible, a confirmation only where the consequence is irreversible |
| Re-ask what the maquette showed | extract from the brief and `vcode/`, confirm once |
| Fix UX findings in rescue | concept redo, then a slice — rescue preserves behaviour |
