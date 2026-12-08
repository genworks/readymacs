# Readymacs — agent guidance

This file guides Claude Code (claude.ai/code) or other AI agents
working in this repo.

## What this repo is

**Readymacs** is the Genworks-maintained fork of
[Readymax](https://github.com/gornskew/readymax) (remote `upstream`
in a working clone): a complete GNU Emacs distribution for
AI-assisted Lisp development, deployable as the console of a
[Basalt](https://github.com/genworks/basalt) deployment, as
a standalone container (`docker/run`), or directly on a host
(`./setup`).

Upstream changes are merged when chosen; deliberate divergence is
limited to naming, attribution, and documentation voice.  Code fixes
that apply upstream belong upstream first.  **Every upstream Readymax
edit lands here as its analog in the same session** (the user,
2026-09-14): code files byte-identical, docs and comments in this
repo's register, one commit on each repo with the same story.  A
session that leaves the two apart leaves the next one to find out
which is right.

## Register and naming rules for this fork

- Documentation in this repo is written in plain corporate voice —
  services, deployments, consoles, instance names.  No ship-and-crew
  vocabulary in prose.
- **Code identifiers are shared with upstream and are compatibility
  contracts — never rename them in a doc or naming sweep.**  That
  includes the `skewed-*` elisp namespace (`skewed-install`,
  `skewed-icons-*`, `skewed-dashboard-*`), the `lisply-*` backend
  namespace and endpoints, the `emacs-user` account, the
  `-pre-skewed-emacs` backup suffix, and the
  `~/.config/skewed-emacs/` config path.  Renaming any of these is a
  versioned behavior decision coordinated with upstream, never a
  register edit.

## Translation state (first light, 2026-09-01)

Translated to the Genworks register so far: `README.md` (which carries
the copyright attribution; `LICENSE` is the license text alone), this
file, the dashboard footer attribution.

Still tracking upstream untranslated, on the catch-up list:

- `docker/build` and `docker/run` target `genworks/readymacs`
  (`IMAGE_REPO` overrides) and `.gitlab-ci.yml` runs on devo/master
  as of 2026-09-09; `BUILD.md` and `docker/README.md` still document
  the upstream `gornskew/readymax` coordinates.
- `docs/` and elisp docstrings/comments — upstream voice in places.
- The dashboard marquee art (READY MAX / READY ROOM guises in
  `dashboard-config.el`) — a Readymacs marquee needs its own art
  block before the standalone banner can change.

## Operational guidance

**Work through the console's Emacs, not a shell.**  Reading, searching
and editing workspace files -- Lisp or not -- goes through `lisp_eval`
and the file helpers: `(lisply-read FILE N M)`, `(lisply-grep PATTERN
DIR)`, `(lisply-replace FILE OLD NEW)`, `(lisply-form-replace FILE NAME
TEXT)`; `(lisply-help)` lists them all.  They are bounded, check Lisp
balance, and edit through a buffer the user has open rather than
underneath it -- a file changed underneath one of the daemon's buffers
makes Emacs prompt, and a prompt stops every MCP call.  The short guide
is `get_docs(id="primer")` (source:
`dot-files/emacs.d/sideloaded/lisply-backend/PRIMER.md`); where older
guidance disagrees with it, the primer is current.  The helpers live in
`lisply-file-tools.el`, with ERT tests beside it; a new helper goes
there, with a test, and into `lisply-help-groups`.  A Basalt
deployment's `mcp/install-claude-code-config` installs a Claude Code
hook that refuses shell reads and edits of workspace files.

The deep operational material — MCP usage patterns, the shared-buffer
footgun, the event-loop/shell-guard rules, minibuffer-prompt hazards,
webshot/webshot-clip and weblook (a page checked as a visitor's browser
shows it, also served over HTTP by weblook-server), magit-as-plumbing,
bulk-edit verification —
lives in the upstream repo's `CLAUDE.md` and in
`dot-files/emacs.d/sideloaded/lisply-backend/CLAUDE.md` (present in
this repo).  All of it applies here as-is; where it names the
Basilisk stack or its service names, substitute the Basalt deployment
and its service roster.

Two rules worth restating because agents trip on them:

- Never run an unbounded synchronous child process through
  `lisp_eval` — use `(lisply-shell-bounded CMD &optional SECS)`; the
  backend guard refuses bare `shell-command` payloads.
- Never `find-file-noselect` project source files from batch evals
  (mode hooks can prompt and wedge the daemon); use
  `(with-temp-buffer (insert-file-contents ...))` for reads.
- Never curl the console's OWN lisply port from inside a
  `lisp_eval` (even bounded): curl waits on the httpd, and the
  httpd runs on the event loop that is blocked waiting for curl.
  Probe the console's endpoints with `lisply-shell-async`, from
  another service, or from the host.
- Never raise a buffer in a frame with the `skewed-stream` parameter:
  that frame is being broadcast live (`etc/skewed-stream.el`).  To show
  the user a buffer, pick an attached client frame without it.
