# Session M3-01: Copilot app, plugins & canvas extensions

**Module:** Agentic Workflows

**Difficulty:** Advanced

**Prerequisites:** Sessions M1-01 to M1-03, M2-01 to M2-04

**Duration:** 3 hours (1 hour trainer content + 2 hours lab)

## Overview

You get a one-page spec, the **contract**, for a small task board with three made-up work items. Each item has a status and an `evidence` field: proof of work, such as a test link. An item can't be marked `ready` without it. You check the spec for gaps, then ask the GitHub Copilot app to build the board as a canvas.

On the board, you change one item yourself and ask Copilot to change another. Then you try to mark an item `ready` without proof, once in the panel and once through Copilot. **Both must refuse.** You add the proof and try again.

A **canvas** is a panel in the Copilot app that you and Copilot both work in. You click its buttons and fields. Copilot calls named actions on the same data, which GitHub calls **agent-callable capabilities**. A **plugin** can bundle a canvas with skills or MCP servers. A canvas doesn't replace the system that owns the data, such as your issue tracker. This session covers plugins only as a way to install canvases. [Session M3-06](../session-m3-06-agent-plugins/README.md) covers building them.

## Learning outcomes

- Choose a canvas only when people and Copilot need to see and change the same data.
- Tell apart the canvas data, what people can do in the panel, and what Copilot can call.
- Review a canvas contract for gaps before you generate code from it.
- Create a repository-scoped or user-scoped canvas and read what it generated.
- Check that a rule holds both in the panel and through Copilot.
- Name the pros, cons, and limits of canvas extensions.
- Recover from a rejected action without weakening the contract.

## You need

- GitHub Copilot app access with the built-in `/create-canvas` skill.
- Permission to create files under `.github/extensions` for repository scope. Otherwise use user scope.
- Optional: Node.js 18 or later to run the starter tests.

New to the Copilot app? Take [Session M2-05](../session-m2-05-copilot-app-for-developers/README.md) first, or spend 10 minutes opening a session and the side panel before the lab.

## Deliverables

1. Answers to the four contract review questions.
2. The generated extension location and scope.
3. A record of two accepted changes, the two refusals (panel and Copilot), and the fix.
4. A final board that matches the sample answer.

## Session materials

| Resource | Purpose |
| --- | --- |
| [`trainer-content/README.md`](trainer-content/README.md) | Minute-mapped teaching and demo plan |
| [`slides.md`](slides.md) | Trainer-facing teaching deck |
| [`lab/README.md`](lab/README.md) | Two-hour learner guide |
| [`lab/starter/`](lab/starter/) | Contract, prepared items, and optional tests of the contract rules (not of Copilot) |
| [`lab/solution/`](lab/solution/) | Sample review answers, change record, and final board |

**Optional:** the Feature Workbench variant uses made-up CI results to decide whether a feature is ready to merge. Skip it if time is short.

- [`lab/starter/feature-workbench-contract.md`](lab/starter/feature-workbench-contract.md)
- [`lab/starter/feature-workbench-sample.json`](lab/starter/feature-workbench-sample.json)
- [`lab/solution/feature-workbench-solution.md`](lab/solution/feature-workbench-solution.md)
- [`lab/solution/feature-workbench-final-state.json`](lab/solution/feature-workbench-final-state.json)

See the [curriculum glossary](../glossary.md) for canvas, capability, plugin, and MCP terms.

## References

Canvas extensions are new and may change. Check current docs for `/create-canvas`, scopes, and file paths.

- [Working with canvas extensions in the GitHub Copilot app](https://docs.github.com/en/copilot/how-tos/github-copilot-app/working-with-canvas-extensions)
- [Built-in skills for the GitHub Copilot app](https://docs.github.com/en/copilot/reference/github-copilot-app-reference/built-in-skills)
- [Customizing the GitHub Copilot app](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app)
- [About GitHub Copilot plugins](https://docs.github.com/en/copilot/concepts/agents/about-plugins)
