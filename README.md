# Engineering skills

Reusable skills for engineering projects. Keep project-specific contracts, architecture and benchmark results in the repositories they describe.

## High Agency

[High Agency](skills/high-agency/SKILL.md) is a portable workflow for tracing the impact of a change, writing regression checks and measuring the value of agent instructions. Its [context evaluation playbook](skills/high-agency/references/context-eval.md) gives the protocol for an isolated three-condition comparison. Its [impact protocol](skills/high-agency/references/impact.md) and [evidence rules](skills/high-agency/references/evidence.md) adapt parts of [Poteto's pstack](https://github.com/cursor/plugins/tree/main/pstack), so the skill works without pstack installed. The [notice](skills/high-agency/NOTICE.md) lists the sources and license.

Copy the entire `skills/high-agency` directory into a project's `.agents/skills/` directory. Commit the copy to make it part of that project's agent context, including for Codex Cloud tasks using the repository. For personal use across local projects, put the directory under `~/.agents/skills/`. Invoke it as `$high-agency` in Codex.

The portable skill works by itself and can consult installed companion skills when useful. The two pilots demonstrate project-specific adaptations. [Scout pilot](https://github.com/charan-rathore/scout/pull/118) · [Stash pilot](https://github.com/harshsinha-12/stash/pull/9)

## Code Style

[Code Style](skills/code-style/SKILL.md) encodes formatting, naming, typing, module-boundary, error-handling, logging, comment and test conventions for TypeScript, React, Next.js, React Native, Node workers and Python projects, with area-specific references: [web API](skills/code-style/references/web-api.md), [React web](skills/code-style/references/react-web.md), [React Native](skills/code-style/references/react-native.md), [workers & packages](skills/code-style/references/workers.md) and [Python](skills/code-style/references/python.md).

Copy the entire `skills/code-style` directory into a project's `.agents/skills/` directory, or into `~/.agents/skills/` for personal use across local projects. Invoke it as `$code-style` in Codex.
