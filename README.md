<!--
Copyright © 2026 Genworks International
Portions Copyright © 2026 Gornskew Enterprises

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as
published by the Free Software Foundation, either version 3 of the
License, or (at your option) any later version.  Distributed WITHOUT
ANY WARRANTY; see <https://www.gnu.org/licenses/agpl-3.0.html>.
-->

# Readymacs: a Ready-to-Run Emacs for People and AI Agents

Readymacs is a complete GNU Emacs setup, ready-made in a container image,
that you and an AI agent can use at the same time. The agent works in the
same running Emacs as you: the same files and buffers, the same REPLs,
the same org-mode agenda. The packages are installed and compiled, and
the settings, a dashboard and an agenda are in place. The same setup can
also go into an Emacs already on your machine.

![The Readymacs dashboard: a standalone container beside a Gendl engine](img/readymacs-dashboard.png)

## Try it

You need Git and Docker (on a Mac, Docker Desktop).

```bash
git clone https://github.com/genworks/readymacs
cd readymacs
docker/run -d
docker exec -it readymacs emacsclient -t
```

This starts a container named `readymacs` and opens its Emacs in your
terminal. If you have a `~/projects/` directory it is mounted, writable,
at `/projects`. `C-c a d` opens Daily Focus, an org-mode agenda, and
offers starter files the first time. `docker stop readymacs` ends it.

To connect an agent that speaks
[MCP](https://modelcontextprotocol.org), you also need Node.js, for
[lisply-mcp](https://github.com/genworks/lisply-mcp), which stands between
the agent and Emacs:

```bash
git clone https://github.com/genworks/lisply-mcp
(cd lisply-mcp/scripts && npm ci --omit=dev)
claude mcp add readymacs -- node "$PWD/lisply-mcp/scripts/mcp-wrapper.js" \
  --server-name readymacs --backend-host 127.0.0.1 --http-host-port 7081
```

The last command is Claude Code's. Any other MCP client takes the same
`node ...` command in its own configuration.

## What the agent gets

| Tool | What it does |
|------|--------------|
| `lisp_eval` | evaluates Emacs Lisp in the running Emacs |
| `lisply_search` | searches an index of Readymacs's own files and the Gendl source |
| `get_docs`, `get_docs_list` | the guides an agent should read first |
| `http_request` | reaches the HTTP services beside this Emacs |
| `ping_lisp` | checks that Emacs is answering |

On connecting, the agent is also told about a set of Emacs Lisp helpers
for reading, searching and editing files. They work through the buffers
you have open, refuse an edit that would unbalance a Lisp file, and put
a time limit on child processes, because one that hangs stops Emacs for
everybody.

**`lisp_eval` runs any code it is sent.** In the container, that code can
reach whatever you mounted, `~/projects/` included, and no password is
asked. So `docker/run` opens the port, 7081, to your own machine only.
`--http-host-address 0.0.0.0` opens it to other machines: do that only on
a network where everybody may run code in the container.

## Lisply: the protocol underneath

Emacs does not speak MCP here. It answers **Lisply**, a small protocol of
HTTP and JSON for evaluating code in a running Lisp and asking what else
it offers. [Gendl](https://gitlab.common-lisp.net/gendl/gendl) answers
the same protocol, and any other Lisp could.

Agents speak MCP, so a middleware normally stands between the two.
lisply-mcp is the default one. It is written in JavaScript, but nothing
depends on that: you are free to replace it with another in the language
of your choice. [The protocol
description](https://github.com/genworks/lisply-mcp/blob/devo/BACKEND-REQS.md)
covers both sides, a Lisp that answers and a middleware that asks.

The Emacs side is a package of its own, separate from the rest of
Readymacs, and works in any Emacs: see [its
README](dot-files/emacs.d/sideloaded/lisply-backend/README.md).

## What is in it

- SLIME, Paredit, Flycheck, Company, Magit, Org and the Doom themes,
  installed and natively compiled.
- A dashboard with your projects, today's agenda and the state of any
  Lisp services nearby.
- `webshot`, `webshot-clip` and `weblook`, which let an agent look at a
  web page at a real desktop or phone width.
- Claude Code, Gemini CLI, Codex and Grok Build, in the image variants
  that carry them ([docker/README.md](docker/README.md)).

The image comes in several sizes, listed in
[docker/BUILD.md](docker/BUILD.md).

## Other ways to run it

**In a Basalt deployment.** [Basalt](https://github.com/genworks/basalt)
starts Readymacs as its editing console, beside Gendl engine services that
agents reach in the same way. This is the recommended environment for
Gendl and GDL work; its README has the steps.

**In your own Emacs, without Docker.** `./setup` links the configuration
into your account. The MCP endpoint stays off until you enable it, because
there it gives an agent your whole machine. Read
[docs/SETUP.md](docs/SETUP.md) before installing, and
[docs/HOST_EMACS_MCP.md](docs/HOST_EMACS_MCP.md) before enabling it.

The three can coexist on one machine.

## The search index

Every image carries a `lisply_search` index of Readymacs's own files and
the [Gendl](https://gitlab.common-lisp.net/gendl/gendl) engine's source,
so a standalone container works by itself. In a deployment, the index also
takes in what each engine image supplies, and the Gendl actually running
outranks the copy packed here. How it searches is in the backend's
[CLAUDE.md](dot-files/emacs.d/sideloaded/lisply-backend/CLAUDE.md); how a
project supplies its own index is in lisply-mcp's
[CORPUS.md](https://github.com/genworks/lisply-mcp/blob/devo/CORPUS.md).

## More

- [docs/SETUP.md](docs/SETUP.md): installing on your own machine, and the
  options of `./setup`
- [docs/CUSTOMIZING.md](docs/CUSTOMIZING.md): your own settings, icons,
  and a gentler frame for someone new to Emacs
- [docs/PROJECT_INSTRUCTIONS.md](docs/PROJECT_INSTRUCTIONS.md): standing
  instructions to paste into an agent's project
- [docs/FIRST_SESSION_TRANSCRIPT.md](docs/FIRST_SESSION_TRANSCRIPT.md): a
  real first session
- [windows-keybindings/README.md](windows-keybindings/README.md): CapsLock
  as Control on Windows, and keeping `C-n` and `C-w` away from the browser

## License

AGPL-3.0-or-later, © 2026 Genworks International; portions © 2026
Gornskew Enterprises; see [LICENSE](LICENSE). Provenance and the
upstream relationship are recorded in [UPSTREAM.md](UPSTREAM.md).
The vendored SLIME under `dot-files/emacs.d/sideloaded/slime-v2.28/` is
third-party and keeps its own terms; see [its
LOCAL-CHANGES.md](dot-files/emacs.d/sideloaded/slime-v2.28/LOCAL-CHANGES.md).
