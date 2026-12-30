# LISA developer toolkit

Everything you need to build an app for [LISA](https://app.lisa.aicompany.at), the AI workspace for
car dealerships. An app gives LISA new Actions: things the assistant can look up or do in your
system, shown to the person as cards inside the chat.

| Package | What it is |
|---|---|
| [`@vaic/lisa-sdk`](https://www.npmjs.com/package/@vaic/lisa-sdk) | the library your server and your cards use |
| [`@vaic/lisa-cli`](https://www.npmjs.com/package/@vaic/lisa-cli) | the command `lisa`: start a project, see your cards, check and send your app |

Both need Node 20.12 or later. Both are MIT licensed.

## Start

```sh
mkdir my-app && cd my-app
npm init -y
npm install @vaic/lisa-sdk
npm install --save-dev @vaic/lisa-cli
npx @vaic/lisa-cli init
```

`init` asks for the app's code and name and writes a working project: one Action, its card, a
server and sample data.

See your cards the way LISA shows them. This runs on your machine only and never calls LISA:

```sh
npx @vaic/lisa-cli dev --open
```

Always write the full name, `npx @vaic/lisa-cli`. Plain `npx lisa` is a different package.

## From your machine to LISA

| Step | Who | How |
|---|---|---|
| Create the app and a developer key | a person of your team | in LISA |
| Check the app | you | `npx @vaic/lisa-cli check` |
| Save it as a draft | you | `npx @vaic/lisa-cli publish` |
| Send the draft to review | a person of your team | in LISA |

The command needs two values in your terminal:

| Variable | What it is |
|---|---|
| `LISA_URL` | `https://preview.app.lisa.aicompany.at` for the sandbox, `https://app.lisa.aicompany.at` for production |
| `LISA_DEVELOPER_KEY` | your developer key, `lisa_dk_…` |

The command writes no key to a file. Put no key into a file that you commit.

## What an app is made of

| Part | Where it lives | Written with |
|---|---|---|
| Actions | your server | `defineAction` |
| Cards | built by the command, shown by LISA | `defineCard` and the elements of `@vaic/lisa-sdk/ui` |
| The description of your app | `lisa.config.mjs` | plain JavaScript |

Your server can speak plain HTTPS or be an MCP server. To start from an MCP server you already have:

```sh
npx @vaic/lisa-cli init my-app --from-mcp https://mcp.example.com/mcp
```

## With an AI assistant

The command can set up Claude Code, Cursor or Codex to work on your app:

```sh
npm install -g @vaic/lisa-cli
lisa assistant claude
```

It writes instructions for the assistant and an entry for the MCP server `lisa mcp`. Through it the
assistant can write a project and Actions, check and build your app, save the draft, read your app's
numbers and search the documentation. It takes no key as input: keys come from your environment. It
cannot create an app and cannot send a version to review.

Use `cursor`, `codex` or `all` in place of `claude`.

## Documentation

The full documentation ships inside the command's package and matches the version you installed:

```
node_modules/@vaic/lisa-cli/docs/partner-developer/
```

| Document | What it covers |
|---|---|
| `quickstart.md` | from an empty folder to a saved draft |
| `guides/write-an-action.md` | an Action, its input, its answers |
| `guides/add-a-card.md` | a card for an Action |
| `guides/connect-an-mcp-server.md` | an app on top of your MCP server |
| `guides/signature-and-keys.md` | how your server knows a call comes from LISA |
| `guides/send-for-review.md` | check, draft, review |
| `reference/` | every command, function, element and error |

## Versions

The packages are at `0.0.x`: early versions for the first partners. Names and behaviour may still
change between versions; each release says what changed.

## Licence

MIT, see [LICENSE](LICENSE). Notices for third-party parts are in each package:
`THIRD-PARTY-NOTICES.md`.
