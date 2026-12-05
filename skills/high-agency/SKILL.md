---
name: high-agency
description: Use for engineering changes that need impact analysis, regression evidence, or an evaluation of repository instructions.
---

Trace affected callers, contracts and state before choosing a change. Find the one fact the change is safe because of and prove it by running real code, following the [impact protocol](references/impact.md). Use Poteto's **how** skill on unfamiliar paths when available. Define a failing black-box example at the nearest stable seam, following Matt Pocock's **tdd** workflow. For critical changes, test the likeliest failure and use Addy Osmani's **doubt-driven-development** skill when available.

Follow the [evidence rules](references/evidence.md) for tests, root causes and done checks. Turn recurring failures into executable checks. For instruction changes, follow the [context evaluation playbook](references/context-eval.md). Freeze the comparison, measure the outcome and keep only guidance supported by evidence. Record the result where the team tracks verification. This follows Meta RAM's evaluate-before-retaining loop.
