# Command reference

The help of the command `lisa`, as `--help` prints it. In a project, run each command as `npx @vaic/lisa-cli <command>`.

## Overview

```text
lisa <command> [options]

Start:
  init [folder]     write a starting project (no call to LISA, no key)
  import-mcp <url>  write Actions from the tools of your MCP server (no call to LISA)
  projects          your projects on this machine; projects add <folder>, projects forget <code>
  remove <folder>   delete a project folder from this machine; nothing in LISA changes
  Example: lisa init my-app

Develop:
  dev [folder]      the home of your apps on this machine: every view and what is missing
  card <action>     write a card file and its samples for an Action
  build             write the built card and page files into a folder, to look at them
  Example: lisa dev --open --server http://localhost:8787/lisa

Publish:
  manifest          print the manifest that would be sent (no call to LISA, no key)
  check             check the app locally, then ask LISA; nothing is kept
  pictures          upload the logo and every screenshot
  publish           check, upload missing pictures, save the draft, check draft and server
  Example: lisa publish

Read:
  apps              your team's apps and their releases
  draft             show the saved draft
  pull <version>    write the files of a sent release into a folder
  calls             single calls of your app
  events            lifecycle events sent to your app
  failed-events     lifecycle events that could not be delivered
  failures          failed calls and events, grouped
  usage             calls per day; --by-organization for totals per organization
  Example: lisa calls --outcome failed --from 2026-12-01

AI assistant:
  assistant <name>  set up the LISA toolkit for claude, cursor, codex or all
  mcp               the MCP server your assistant starts (stdio)
  Example: lisa assistant claude

lisa --version prints the version of the command.
Every command: --help, --json, --no-color (NO_COLOR and FORCE_COLOR are honoured).
Settings: LISA_URL and LISA_DEVELOPER_KEY in the environment.
Exit codes: 0 success, 1 refused by LISA or by a check, 2 wrong usage or a missing setting, 130 cancelled.
```

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | success |
| `1` | refused |
| `2` | usage |
| `130` | cancelled |

## lisa apps

```text
lisa apps
  --limit <n>       releases per page, 1 to 50
  --offset <n>      releases to skip
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa assistant

```text
lisa assistant <claude|cursor|codex|all>
Sets up the LISA toolkit for your AI assistant in this project. No key is written.
claude: turns its plugin on in .claude/settings.json. cursor, codex: downloads its skills
into .agents/skills; cursor also gets the MCP entry.
  --overwrite       replace a file of this command that differs
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa build

```text
lisa build --out <folder>
Writes the card and page files LISA would receive. check and publish build by themselves.
  --out <folder>    where to write them
  --overwrite       replace files that exist
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa calls

```text
lisa calls
  --action <code>  --release <version or id>  --organization <id>
  --outcome succeeded|not_executed|failed|unknown
  --environment sandbox|production
  --cursor <c>
  --from <day>      first day, YYYY-MM-DD (UTC), default: 6 days before --to
  --to <day>        last day, default: today
  --limit <n>       rows per page, 1 to 100
  --app <code>      the app, default: provider.code of the config
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa card

```text
lisa card <action>
Writes a card file and its samples and prints the line to put into the Action. Your own files
are not changed.
  --view <view>     confirmation or result, default: confirmation for an Action that changes
                    something, result for one that reads
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa check

```text
lisa check
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa dev

```text
lisa dev [folder]
The home of your apps on this machine. Starts from any folder and serves every project of the
list. Shows each view in LISA's own frame and rebuilds on save. It never calls
LISA: lisa publish sends the draft.
  --port <n>        the port of the page, default 4180, or a free one when that is taken
  --open            open the page in the browser
  --server <addr>   your own running server on this machine; confirming a card then calls it,
                    signed with a local key that lisa dev prints
  --screen <addr>   the local address of the app's own screen
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa draft

```text
lisa draft
  --app <code>      the app, default: provider.code of the config
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa events

```text
lisa events
  --type <type>  --status pending|delivered|failed|skipped  --organization <id>
  --cursor <c>
  --from <day>      first day, YYYY-MM-DD (UTC), default: 6 days before --to
  --to <day>        last day, default: today
  --limit <n>       rows per page, 1 to 100
  --app <code>      the app, default: provider.code of the config
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa failed-events

```text
lisa failed-events
  --type <type>  --organization <id>  --cursor <c>
  --from <day>      first day, YYYY-MM-DD (UTC), default: 6 days before --to
  --to <day>        last day, default: today
  --limit <n>       rows per page, 1 to 100
  --app <code>      the app, default: provider.code of the config
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa failures

```text
lisa failures
At most 7 days.
  --call-cursor <c>  --event-cursor <c>
  --from <day>      first day, YYYY-MM-DD (UTC), default: 6 days before --to
  --to <day>        last day, default: today
  --limit <n>       rows per page, 1 to 100
  --app <code>      the app, default: provider.code of the config
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa import-mcp

```text
lisa import-mcp <url>
Reads initialize and tools/list only. LISA_MCP_TOKEN is sent as bearer when set.
  --out <file>      default imported-actions.mjs
  --tools <a,b>     only these tools
  --overwrite       write over an existing file; the old one is kept as <file>.bak. Refused when
                    the file holds code of yours, such as a run you wrote
  --discard-code    with --overwrite: write over such a file, too
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa init

```text
lisa init [folder]
Asks for what is not given as an option.
  --code <code>     the app's code
  --name <name>     the app's name
  --transport <t>   https or mcp
  --url <address>   the sandbox address of your server
  --from-mcp <url>  start from your MCP server: transport mcp, its address and its tools
  --tools <a,b>     with --from-mcp: only these tools
  --overwrite       replace files that exist
The project is put on the list of "lisa projects".
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa manifest

```text
lisa manifest
  --out <file>      write it to a file instead of stdout
  --overwrite       replace that file
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa mcp

```text
lisa mcp
The MCP server over stdin and stdout; your AI assistant starts it. It takes no options.
LISA_URL, LISA_DEVELOPER_KEY, LISA_MCP_TOKEN and LISA_MCP_URL come from its environment.
LISA_MCP_TOKEN is sent only to the origin of LISA_MCP_URL.
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa pictures

```text
lisa pictures
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa projects

```text
lisa projects
Lists your projects on this machine: codes, names and folders, never a key.
  lisa projects add <folder>    put a project folder on the list
  lisa projects forget <code>   take it off the list; the folder stays
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa publish

```text
lisa publish
Saves a draft. A person sends it to review in LISA. When the answer gets lost, it looks
whether the draft arrived.
  --overwrite       replace a draft somebody else saved
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa pull

```text
lisa pull <version>
Writes the release as a project: manifest.json, the view files and a lisa.config.mjs that
"lisa manifest" accepts as it is. The code of your server is not in LISA.
  --out <folder>    default <code>-<version>
  --overwrite       replace files that exist
  --app <code>      the app, default: provider.code of the config
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa remove

```text
lisa remove <folder>
Deletes a folder that holds a lisa.config file, after asking. Never the current folder or one
above it, your home folder, a file system root, a folder with a .git or a symlink.
  --yes             do not ask; needed without a terminal
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```

## lisa usage

```text
lisa usage
  --by-organization   totals per organization for the period
  --cursor <c>
  --from <day>      first day, YYYY-MM-DD (UTC), default: 6 days before --to
  --to <day>        last day, default: today
  --limit <n>       rows per page, 1 to 100
  --app <code>      the app, default: provider.code of the config
  --config <file>   the config file, default lisa.config.mjs|js|ts
  --project <code>  run in a project of the list (lisa projects), from any folder
  --json            one JSON document, on stdout on success, on stderr otherwise
  --no-color        no colour, plain symbols
  --help            this text
```
