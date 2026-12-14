---
description: "Overview of the HVE Core RPI challenge, with optional customization and product agents"
---

# Session M5-03: HVE Core: From research to reviewed code with RPI

**Module:** Structured Agent Frameworks

**Difficulty:** Advanced

**Prerequisites:** Sessions M1-01 to M1-03, M2-01 to M2-04 and M3-03 to M3-04, or equivalent Copilot and custom-agent experience

**Duration:** 4 hours (1 hour trainer content, 3 hours lab)

## Overview

Hypervelocity Engineering (HVE) Core is an open-source Microsoft library of agents,
skills, and instructions for GitHub Copilot. It makes an agent check the facts
in your codebase before it writes code. Its core workflow is RPI:
Research, Plan, Implement, Review. Each phase writes a file the next phase reads,
and you review each file before moving on.

You install HVE Core, then take one API feature from research to reviewed code.
If time allows, you also add repository instructions, a coding standard, and a
custom review agent, use PRD Builder to refine the feature before implementation,
and run the same task with a single agent to see what HVE added.

## Which framework to use

Module 5 teaches three frameworks. Each one solves a different problem.

| Your situation | Start with |
| --- | --- |
| Independent parts, many sessions, or a backlog to triage | [Squad](../session-m5-01-squad-orchestration/README.md) |
| Unclear behavior that must be agreed before code | [Spec Kit](../session-m5-02-spec-kit/README.md) |
| Facts to check before coding, and a review after each phase | [HVE Core](../session-m5-03-hve-core-challenge/README.md) |
| A small, clear change | One agent, no framework |

A framework adds files, steps, and tokens. Use one when it fixes a problem you can name.

## Learning outcomes

* Explain RPI, HVE's agents, prompts, and instructions, and why phases hand off through files.
* Run direct HVE Research, Plan, Implement, and Review phases and read each
  `.copilot-tracking/` file.
* Compare direct phase prompts with the combined `/rpi` and its Follow-up step.
* Build and review one API endpoint that runs in a container.
* Optional: add project context, an `applyTo` coding instruction, and a custom agent, and check that each is active.
* Optional: use PRD Builder to refine the story and criteria.
* Optional: compare the HVE result with a single agent on the same task.

## You need

* GitHub Copilot, with VS Code or the Copilot CLI
* Git and Node.js 20 or later
* Docker or another container engine for the container checks
* HVE Core, installed as below

Without HVE Core you can read the reference files but can't do the lab.

## Install HVE Core

Install the plugin from the Copilot CLI:

```bash
copilot plugin marketplace add microsoft/hve-core
copilot plugin install hve-core@hve-core
```

VS Code picks up plugins that the Copilot CLI installs. You can also type the same
two commands in VS Code Copilot Chat as `/plugin marketplace add microsoft/hve-core`
and `/plugin install hve-core@hve-core`. Install HVE Core one way only, or every
agent shows up twice.

* **In VS Code, use the Copilot harness.** HVE Core doesn't run in the Local harness.
  If the chat title starts with Local, start a new chat and select **Copilot** in
  **Session Target**.
* **Check that it loaded.** **RPI Agent** is in the agent picker, and `/` shows
  skills such as `/hve-core:rpi-research`. In the Copilot CLI, `/help` lists
  `hve-core:rpi-agent`.
* **Commands carry a prefix.** The plugin adds `hve-core:`. The lab writes short
  names such as `/rpi-research`.
* **Ignore the working files.** Add `.copilot-tracking/` to your project's
  `.gitignore`. HVE writes its phase files there.

## HVE references

HVE commands and generated files change between versions. Check the HVE Core README for your version before you teach.

* [HVE Core repository and framework overview](https://github.com/microsoft/hve-core)
* [Install HVE Core](https://github.com/microsoft/hve-core/blob/main/docs/getting-started/install.md)
* [RPI workflow overview](https://github.com/microsoft/hve-core/blob/main/docs/rpi/README.md)
* [Using RPI together](https://github.com/microsoft/hve-core/blob/main/docs/rpi/using-together.md)
* [Why RPI works](https://github.com/microsoft/hve-core/blob/main/docs/rpi/why-rpi.md)

## Materials

| Resource | Location |
|----------|----------|
| Trainer guide | [`trainer-content/`](trainer-content/) |
| Slides | [`slides.md`](slides.md) |
| Lab | [`lab/`](lab/) |
| Starter brief and project | [`lab/starter/`](lab/starter/) |
| Trainer reference solution | [`lab/solution/`](lab/solution/) |
| HVE artifact reference | [`lab/solution/hve-artifacts.md`](lab/solution/hve-artifacts.md) |
