---
marp: true
theme: ghcp-ttt
paginate: true
header: 'GitHub Copilot Train-the-Trainer'
footer: 'Session M5-03: HVE Core Challenge'
---

<!-- _class: lead -->

# HVE Core challenge

From product intent to reviewed code

Session M5-03 | 4 hours

---

<!-- _class: agenda -->

# Agenda

| Segment | Time |
| --- | --- |
| What HVE is, and how it compares | 12 min |
| RPI and file as interface | 15 min |
| Direct and combined RPI | 8 min |
| Optional: customization and product agents | 12 min |
| Install, fast checks, and lab handoff | 13 min |

---

# What HVE is

Hypervelocity Engineering (HVE) Core is an open-source Microsoft library of
agents, skills, and instructions for GitHub Copilot.

**The problem it solves:** an agent asked to build something writes plausible
code at once. It guesses at patterns it never checked.

HVE splits the work into phases. Research can't write code, so it has to find
what's true. **You review each phase's file before the next one starts.**

---

# Three structured agent frameworks

| | Squad | Spec Kit | HVE Core |
| --- | --- | --- | --- |
| Maintained by | Brady Gaster (community) | GitHub | Microsoft |
| Core idea | A team of agents with roles and memory | The spec is the contract | Research, plan, implement, review |
| Main files | `.squad/` | `specs/<feature>/` | `.copilot-tracking/` |
| You review | Team output and decisions | Spec, analysis, convergence | Each phase, then a final decision |

All three are open source and run on GitHub Copilot.

---

# Which framework to use

| Your situation | Start with |
| --- | --- |
| Independent parts, many sessions, or a backlog to triage | **Squad** |
| Unclear behavior that must be agreed before code | **Spec Kit** |
| Facts to check before coding, and a review after each phase | **HVE Core** |
| A small, clear change | **One agent**, no framework |

A framework adds files, steps, and tokens. Use one when it fixes a problem you can name.

---

# RPI in one slide

**R**esearch → **P**lan → **I**mplement → **R**eview, then Follow-up.

| Phase | Prompt | Writes |
|-------|--------|--------|
| Research | `/rpi-research` | What exists, limits, rejected options |
| Plan | `/rpi-plan` | Tasks, acceptance criteria, checks, critique |
| Implement | `/rpi-implement` | Code and a changes log |
| Review | `/rpi-review` | Per-criterion verdicts and a decision |

`/rpi-refine` is an optional second review. It lists what you could remove or simplify.

Follow-up sends defects to Implement, decision gaps to Plan, and missing facts to
Research.

---

# Four component types

| Component | Job |
|-----------|-----|
| Agents | Own roles and multi-step protocols |
| Prompts | Start repeatable workflows |
| Instructions | Apply standards by file pattern |
| Tracking artifacts | Carry state between phases |

---

# File as interface

Each phase writes a Markdown file. The next phase reads that file, not the chat.

```text
.copilot-tracking/research/<date>/<task>-research.md
  → plans/<date>/<task>-plan.md  (+ critique under reviews/plans/)
  → changes/<date>/<task>-changes.md
  → reviews/logs/<date>/<task>-review.md
```

You can read, diff, and edit a file, then attach it to a fresh chat and carry on.
Paths vary by version.

---

# Research before code

Research answers:

* Which files own the behavior?
* What constraints already exist?
* Which alternatives were rejected?
* What check could disprove the approach?

Output: `.copilot-tracking/research/`

---

# Plan before implementation

Plan maps criteria to files, checks, dependencies, and human gates.

Output:

```text
.copilot-tracking/plans/
```

---

# Implement and Review

Implement follows the approved plan and writes a changes log.

Review checks whether the result meets the request, code quality standards, tests,
and instructions.

The human still decides: approve, request changes, or pause.

---

# Direct and combined RPI

| | Direct prompts | Combined `/rpi` or **RPI Agent** |
|-|----------------|----------------------------|
| You type | One prompt per phase | One prompt for the task |
| Approval | You approve each phase | Depends on the mode you pick |
| Output | One file per phase | The same kinds of files, one task name |
| After Review | You route defects | Follow-up routes them |
| Use it when | Learning, demos, approvals | The team trusts the handoffs |

Both write the same files. Combined only changes who drives.

---

# Optional: HVE customization is additive

```text
.github/copilot-instructions.md
.github/instructions/*.instructions.md
.github/agents/*.agent.md
```

Project context reaches all agents. Custom agents add repository-owned roles and
output contracts.

An instruction loads by `applyTo` glob, set in its frontmatter:

```yaml
applyTo: "src/**/*.js,tests/**/*.test.js"
```

Copilot loads it only when working on a matching file.

---

# Check that it's active

Creating a file doesn't mean HVE used it.

| File | Check |
|------|-------|
| Instructions | Edit a matching file, ask a question. The file shows in References. A non-matching file doesn't load it |
| Agent | It appears in the agent picker (`/agent` in the CLI). Its answer follows your format |
| Prompt | Typing `/name` shows it in the picker, and it runs |

Then find one plan, code, or review change it caused.

---

# Optional: HVE starts before engineering

```text
Business idea
  → BRD Builder (why)
  → PRD Builder (what, with stories and criteria)
  → RPI
  → reviewed code
```

**BRD**: business requirements, why the business wants this. **PRD**: product
requirements, what the product must do.

PRD Builder also tests value and assumptions and writes Given/When/Then criteria.
Older versions split this across Product Manager Advisor and Agile Coach.
The lab starts from a supplied product intent.

---

# Install and check HVE Core

```bash
copilot plugin marketplace add microsoft/hve-core
copilot plugin install hve-core@hve-core
```

VS Code picks up plugins the Copilot CLI installs. **Install one way only.**

| Check | Where |
| --- | --- |
| Chat title starts with **Copilot**, not Local | VS Code |
| **RPI Agent** is in the agent picker | VS Code |
| `/` shows `/hve-core:rpi-research` | VS Code and Copilot CLI |

Add `.copilot-tracking/` to `.gitignore`. **Check the HVE Core docs for your version.**

---

# Spot weak work with fast checks

Agents write code that looks finished. Run a few cheap checks that try to break it.

1. **Bad input**: send a required field as whitespace or a number.
2. **Edge cases**: repeat a value with different case or spacing.
3. **Malformed requests**: send broken JSON.
4. **Error shape**: read the exact error body, not just the status code.
5. **Build boundaries**: check which stage supplies source to the runtime image.

A failed check is a defect for Implement. A check nobody defined is a gap for Plan.

---

# Keep the handoff short

A handoff file points to the work. It doesn't repeat it.

Include:

* the paths of the phase files;
* your decision;
* open risks;
* the next action.

Leave out copied phase text and command output. The next reader opens the files.

---

# Lab handoff

| Stage | Work |
| --- | --- |
| Set up | Install HVE Core, copy the starter, run the tests |
| 1 | Direct Research and Plan. Approve the plan |
| 4 | Implement and Review `POST /api/decisions` |
| Compare | Direct versus combined `/rpi` |
| Optional 2 and 3 | Customization, PRD Builder |
| Optional 5 | Same task, one agent, no HVE |

You end with a decision: **approve, request changes, or pause**.
