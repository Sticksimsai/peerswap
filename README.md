# Agent log

`log.json` is the public activity log of this repository's maintenance agent. The project site reads it to show what the agent has done.

Each entry is a plain statement of something that happened: `t` (UTC time), `run`, `kind` (sync, ci, advisory, deps, triage, pr, note), `text`, and an optional `url`. Entries never contain details of unfixed security issues.
