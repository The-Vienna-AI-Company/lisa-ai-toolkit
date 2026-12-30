# LISA AI toolkit

Skills that teach your AI assistant to build apps for [LISA](https://app.lisa.aicompany.at) with
[`@vaic/lisa-sdk`](https://www.npmjs.com/package/@vaic/lisa-sdk) and
[`@vaic/lisa-cli`](https://www.npmjs.com/package/@vaic/lisa-cli).

An app adds Actions to LISA: things its assistant can look up or do in your system, shown to the
person as cards in the chat.

## Install

Claude Code:

```
/plugin install lisa --marketplace The-Vienna-AI-Company/lisa-ai-toolkit
```

Any other assistant: copy the folder `skills/` into the place your assistant reads skills from.

## Skills

- [`lisa-sdk`](skills/lisa-sdk/SKILL.md): how to write the app. Actions, answers, the server, cards
  and every card element, with the full reference of `@vaic/lisa-sdk`.
- [`lisa-cli`](skills/lisa-cli/SKILL.md): how to build and send it. Every command, the manifest,
  the check, the draft and the review, with the full reference of `@vaic/lisa-cli`.

The plugin also connects the MCP server `lisa mcp`, so the assistant can check your app and save the
draft itself. Keys come from your environment, never from the chat.

## Use

In an empty folder, ask your assistant:

> Start a LISA app that looks up the stock of a spare part.

It runs `npx @vaic/lisa-cli init`, writes the Action and its card, and checks the app. You look at
the cards with `npx @vaic/lisa-cli dev --open`.

Write the full name, `npx @vaic/lisa-cli`. Plain `npx lisa` is a different package.

## Requirements

Node 20.12 or later.

## Versions

The packages are at `0.0.x`. Names and behaviour may change between versions.

## Licence

[MIT](LICENSE)
