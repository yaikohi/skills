---
name: penpot-kaneo-loop
description: "Work a design ticket end to end against Penpot and a Kaneo board — claim it, build from the source code, audit, write findings back, hand it to review, and raise what you found as new tickets. Triggers: 'pick up AGR-12', 'work the next ticket', 'move it to review', 'design this screen and track it in Kaneo'."
metadata:
  topic: design-systems
  tools: [penpot-mcp, kaneo-mcp]
---

# Penpot ↔ Kaneo ticket loop

One pass of design work that leaves a board honest: a ticket moves, a board gets built, and
everything learned on the way becomes a written finding.

The **findings are the product**. A board nobody can trust is worth less than a board with three
defects named. Build the thing, then say what is wrong with it — including what you got wrong.

Penpot build technique lives in the `penpot-*` kit (route via `penpot-router`). API traps live in
`penpot-gotchas`. Reusable audit code lives in `penpot-audit-kit`. This skill is the choreography
around them.

## 1. Discover the board

Kaneo IDs are opaque and per-install. Read them; never carry them in from memory.

`list_workspaces` → `list_projects` → `list_project_columns` → `list_workspace_labels`.

Column `status` is the **slug** (`to-do`, `in-progress`, `in-review`, `done`), not the display name.
Labels are workspace-scoped and attach by id.

**Done when** you hold the project id, the four column slugs, and the label ids you intend to use.

## 2. Claim the ticket

`update_task_status` → `in-progress`, before any build call. A board that changes while its ticket
sits in To Do is invisible work.

## 3. Read the code, not the ticket

**The ticket is a hypothesis; the source is the truth.** Tickets are written before the work and
are routinely wrong about structure. Open the templates, routes and stylesheet the ticket names and
build what is actually there.

When they disagree, follow the code and **say so in the findings** — a corrected ticket is a
finding, not an embarrassment.

Look for: the container width and padding, which component helpers the markup actually calls,
responsive prefixes, and values that sit outside the token scales.

**Done when** you can name every section the screen renders and where each value comes from.

## 4. Build in small steps

Scaffold → one section → verify → next. One `execute_code` call per logical unit, reading back real
numbers each time.

Instantiate library components rather than redrawing them. Bind every colour, size, spacing, radius
and border to a token. Where the code uses a value with no token, build the real value and record it
as a finding (step 6) rather than snapping it to the nearest token and misrepresenting the design.

## 5. Audit and theme-check

Run the full audit from `penpot-audit-kit` — it covers fills, strokes, fonts, font sizes, **margins,
gaps and paddings**, and overflow. Then flip the theme and read resolved values back on both sides.

Let the layout settle (a short wait) before any containment check; readings taken immediately after
a structural change are stale and will report phantom overflow.

**Done when** every audit list is empty or every entry is a deliberate, named exception.

## 6. Write the findings back

A comment on the ticket, before moving it. Cover, in this order:

- **Built** — board name, size, structure, which components are real instances.
- **Verified** — the audit numbers, and the theme-switch values as hex pairs.
- **Deliberate exceptions** — anything unbound, and why building it faithfully beat binding it.
- **Findings** — what the work exposed: scale gaps, drift between pages, missing component states,
  defects that predate the ticket.
- **Unverified** — state plainly what you did not check. If the exporter is down, say the board was
  never rendered and the numbers are the only evidence.

**Correct your own record here too.** If an earlier comment overclaimed, post the correction on that
ticket rather than letting it stand.

## 7. Hand off and raise what you found

`update_task_status` → `in-review`.

Then turn each finding into a ticket: what was measured, why it matters, options with a
recommendation, and a `DONE WHEN`. Attach labels (`attach_label_to_task`) and cross-reference the
ticket it came from. A finding only mentioned in a comment is lost.

Split a ticket that turned out to be several screens, and raise one for anything the sweep missed.

## 8. Ask about the follow-up — then record the answer either way

Before the ticket leaves your hands, put one question to the user: **does this design differ from
what ships, and does that delta need a ticket?**

Ask on divergence, not on completion. Most design work *documents* code that already exists, and a
reflexive "implement the design" ticket for a screen that already ships is a lie the board then
carries. The useful signal is the gap:

| what you found | follow-up |
|---|---|
| The board matches the shipped screen | **none** — say so on the ticket |
| The design changed something (a token, a component, a layout) | an implementation ticket with the delta spelled out |
| The code has a defect the design exposed | a bug ticket, priority set by what it breaks |
| The design needed something the system lacks | a component or token ticket |

Three of today's most valuable tickets came from that middle pair; none came from "the design is
done, now build it."

Record the answer on the ticket even when it is *no follow-up needed* — an unanswered question
reads the same as an unasked one, and the next person cannot tell whether the gap was checked or
skipped.

**Check the board's columns before promising a destination.** A project may have no Backlog column;
`list_project_columns` is the authority, and a follow-up lands in whatever the first column actually
is.

## Worked example — agrelha

Workspace `ykhi` / project `agrelha` (`AGR`), columns `to-do → in-progress → in-review → done`,
labels `penpot` (design work), `webapp` (code), `infra`.

Penpot file "Agrelha - Website": token sets `hearth-dark` (all invariant tokens + colours) and
`hearth-light` (colour overlay only); themes `Dark`/`Light` in group *Color scheme*. Pages: `Tokens`,
`Components`, `Screens`, `Frames`, `Theme snapshot`.

Screens are built at 1024 wide (`max-w-5xl px-6 py-8`), with full-bleed rows modelled by moving
horizontal padding off the page board onto each section.

## A conflicting Kaneo skill exists

`~/.agents/skills/kaneo/` (v2.3.0, from `fastman/skills`) documents a **different MCP server**. Its
tool names — `kaneo_create_task`, `kaneo_list_labels`, `kaneo_add_comment` — do not exist on this
install, which exposes `mcp__kaneo__create_task`, `mcp__kaneo__list_workspace_labels`,
`mcp__kaneo__create_task_comment`. It is not symlinked into `~/.claude/skills`, so it does not load.

Use the tool names your session actually offers. That skill is tracked in `.skill-lock.json` and any
local edit is lost on its next update, so it is left alone rather than corrected.
