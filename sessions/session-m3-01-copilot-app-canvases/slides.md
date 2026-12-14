---
marp: true
theme: ghcp-ttt
paginate: true
header: 'GitHub Copilot Train-the-Trainer'
footer: 'Session M3-01: Copilot App, Plugins & Canvas Extensions'
---

<!-- _class: lead -->
# Canvas extensions
## Define the data, the allowed actions, and the rules

---
# Agenda

| Time | Topic |
| --- | --- |
| 0:00 | Outcome and when to use a canvas |
| 0:08 | Terms, boundaries, and generated files |
| 0:16 | Contracts, capabilities, and validation |
| 0:28 | Live demo: two accepted changes |
| 0:40 | Refusals in the panel and through Copilot, and the fix |
| 0:46 | Review the generated extension |
| 0:50 | Pros, cons, and limits |
| 0:56 | Lab handoff |

---
# Today's outcome

Review one contract, then build a task board canvas from it in the Copilot app.

Record:

- one change by a person in the panel;
- one change by the agent;
- one invalid change, refused **in the panel and through Copilot**;
- the fix.

You need the Copilot app and the built-in `/create-canvas` skill. If repository scope is unavailable, use user scope.

---
# Choose the right customization

| Need | Use |
| --- | --- |
| Repository convention | Instructions |
| Repeatable procedure | Skill |
| Specialist behavior | Custom agent |
| External tool or data | MCP server |
| A board or plan you and the agent both edit | Canvas |
| Packaged customizations | Plugin |

Use a canvas when people and an agent need to see or change the same data.

From M3-03 to M3-05: a skill gives know-how, a custom agent gives a role, an MCP server connects outside tools. A canvas gives you and the agent one panel to work in.

---
# Terms

| Term | Meaning |
| --- | --- |
| **Canvas extension** | A shared, interactive panel in the Copilot app for one piece of work: a board, plan, checklist, or dashboard |
| **Agent-callable capability** | A named action the agent can call on the canvas, such as `move_card`, with a defined list of inputs |
| **Human action** | A control in the panel: button, card, or filter |
| **Plugin** | A package that can ship a canvas with skills or MCP servers. Find canvases under **Customize → Browse → Canvas** |

People and the agent change the **same data**. Capabilities are generated from your prompt, and you can ask the agent to add, remove, or revise them.

---
# Boundaries

| A canvas is | A canvas is not |
| --- | --- |
| A visible panel you and the agent share | The system that owns the data, such as your issue tracker |
| Limited to the capabilities you list | A way to give the agent broad access |
| Editable by a person and the agent | A replacement for review |

**The capabilities are everything the agent can do on the canvas.** If the contract doesn't list one, remove it. Dependencies and saved data files come with the extension, so read them before you keep it.

---
# Canvas anatomy

```text
board data
  ├─ human actions in the interface
  ├─ agent-callable capabilities
  └─ validation before every change
```

The **contract** is a one-page document that names all four parts. Write or review it before you generate anything. Copilot generates the extension from it, and you check the result against it.

---
# Generated files

Scope decides where the extension lives:

| Scope | Path |
| --- | --- |
| Repository | `.github/extensions/<name>/` |
| User | `~/.copilot/extensions/<name>/` |

Docs describe a typical layout. **Check what Copilot actually generated.**

- `package.json`: metadata and dependencies
- a main file such as `extension.mjs`: canvas behavior, capabilities, validation
- optional JSON under `artifacts/`: saved data

Read the main file against the contract. Check `package.json` for packages you did not ask for.

---
# What a contract answers

A contract is one page. Answer five questions:

| Part | Question |
| --- | --- |
| Data | What does the canvas hold, and what are the starting values? |
| Allowed values | Which values are allowed (statuses, types, roles)? |
| Human actions | What can a person do in the panel? |
| Agent capabilities | What can the agent call, with which inputs? |
| Validation | Which changes get rejected, and with what message? |

If you can't answer one, the prompt isn't ready.

---
# Design capabilities as everything the agent can do

Good capabilities are:

- **named** for one verb and one object, such as `update_item`;
- **specific about inputs**, listing each required field and its type;
- **narrow**, so one call changes one thing;
- **read-only** when the agent only needs to look.

Avoid `manage_project`, free-form commands, deployments, credentials, and anything that writes outside the canvas.

Each capability is something the agent can do without asking. **If your workflow doesn't need it, remove it.**

---
# Validate before every change

Put the rules **in the canvas**, so they hold for the person and the agent.

Common rules:

- the item exists;
- the value is in the allowed list;
- the move is allowed from the current status, such as no jump from `planned` to `ready`;
- required fields are present, such as evidence or an owner.

On failure: **change nothing and name the rule** in the message.

The lab contract skips transition order on purpose. Spot it when you review the contract.

---
# One board, two ways to change it

| Who acts | What to check |
| --- | --- |
| A person, in the panel | The panel updates at once |
| Copilot, through a capability | Copilot's reply matches what the panel shows |

Test **each rule both ways**. Generated code can check a rule in the agent capability and forget the panel control, or the reverse. If Copilot's reply and the panel disagree, stop and open the saved data file before you go on.

---
# Rejection is part of the design

A good rejection:

1. changes nothing;
2. names the rule that failed;
3. tells the caller what to supply.

```text
Rejected: evidence is required before ready.
```

A rejection that says only "error" can't be fixed by a person or an agent.

---
# Recover without weakening the rule

When a change is rejected:

1. supply what the rule asked for;
2. retry the same change;
3. check that it is now accepted.

Don't loosen the rule to get past it. Record the status before, the refusal, the fix, and the status after.

---
# Write the prompt from the contract

```text
/create-canvas

Create a <name> canvas from @<data file>.
Use the contract in @<contract file>.
People can <human actions>.
Copilot can <capabilities, with inputs>.
Reject <invalid cases>. Require <field> before <status>.
Do not connect external systems.
```

Name the data, the contract, the allowed actions, the rejections, and the limits. Use repository scope if `.github/extensions` is allowed. Otherwise use user scope.

---
# Review the generated extension

Treat it like code from a new teammate. Check:

- data fields and starting values;
- visible actions;
- agent-callable capabilities;
- dependencies and saved data files.

**Keep** what the contract asks for. **Revise** what is close. **Remove** the rest.

---
# Where canvases fit

| Good fit | Poor fit |
| --- | --- |
| Delivery board with statuses | One-off answer |
| Review checklist with evidence | A single draft |
| Plan that a person and an agent both edit | Data that another system owns |
| Dashboard with a few controlled actions | Broad automation |

Ask: "What breaks if this stays in chat?"

---
# Pros, cons, and limits

| Pros | Cons and limits |
| --- | --- |
| **Visible data** you can check and correct | Canvases are new. Behavior and docs may change |
| People and the agent work on one board | Generated code needs review like any code |
| Data stays between chat turns and when someone else takes over | The canvas doesn't own the data |
| Capabilities limit what the agent can call | Needs the Copilot app. Repository scope needs write access to `.github/extensions` |

Check the current docs before you teach.

---
# In the lab

You apply these ideas to a **task board** with three made-up items:

- items have a status: `planned`, `in-progress`, `review`, or `ready`;
- the agent can read the board, update one item's status, and list flagged items;
- only a person can add evidence, and `ready` needs evidence.

You review the contract, build the canvas, test the evidence rule in the panel and through Copilot, and delete the canvas at the end.

---
<!-- _class: divider -->
# Lab handoff

Use one contract and one prepared data set for the full two hours. Pairs work well: one person drives the app, the other reviews against the contract.
