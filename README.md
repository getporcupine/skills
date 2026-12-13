# Porcupine skills

Use [Porcupine](https://getporcupine.eu/start) from Codex or Claude Code to review what your app tracks, verify a first event, or answer a product question with project-scoped SQL.

## Install

Review the [skill](skills/porcupine-analytics/SKILL.md) and its [setup guide](skills/porcupine-analytics/references/setup.md). From your project, run

```sh
npx skills add getporcupine/skills --skill porcupine-analytics
```

Choose your agent and installation scope. The public skill is named `porcupine-analytics` so it can coexist with the project-specific `porcupine` skill that `porcupine init` creates.

The skill contains instructions only. Installing it does not connect an account, change your app's tracking or send events to Porcupine. A code review works offline. To inspect delivered events, use an authorized [CLI](https://getporcupine.eu/docs/cli/) or [MCP connection](https://getporcupine.eu/docs/connect-tools/).

## Try it

In Codex, start with `$porcupine-analytics`. In Claude Code, use `/porcupine-analytics`. Try one of these requests.

- “Review this app locally. Where can we reliably tell that someone finished onboarding? Show me what's already tracked and propose one event. Leave the code unchanged.”
- “Help me connect this app to our sandbox project. Show me the plan before making changes. Verify that one successful local signup arrives exactly once.”
- “In the selected project, how many people completed onboarding each day last week in UTC? Check the event definition and tell me what could skew the count.”

Keep credentials and sign-in codes out of prompts. You choose the project, approve changes and complete any sign-in yourself.

[Porcupine docs](https://getporcupine.eu/docs/) · [Agent guide](https://getporcupine.eu/llms.txt)
