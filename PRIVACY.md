# Release Guard Privacy Statement

Effective: 2026-12-24

Release Guard is a local-only Claude Code plugin. This statement describes what the plugin does
with your data.

## What the plugin reads

- The files in the scope you select: staged changes, a folder you pass with `--path`, or
  working-tree changes when nothing is staged.
- File names and metadata needed to decide whether a file is text or binary.
- Its own reference files bundled in the plugin folder.

## What the plugin writes

- One local file, `Release Guard Report.md`, at the project root of the scanned project. It holds
  masked findings, severity counts, file and line numbers, and a verdict. It never contains a raw
  matched value.
- The chat reply in your Claude Code session, which also uses masked values only.
- No other file is created or modified. The plugin does not edit, stage, commit, or delete
  project files.

## Network, telemetry, and storage

- **Zero network calls.** The plugin has no scripts, hooks, MCP servers, or executables. Its
  instructions tell the assistant to read local files only and never to fetch or send data.
- **Zero telemetry.** The plugin does not collect analytics, usage data, identifiers, or crash
  reports.
- **Zero server-side storage.** The plugin runs no server and keeps no database or remote log.
- No credentials, cookies, or account tokens are requested or read.

## What leaves the machine

Nothing leaves the machine *through this plugin*. Release Guard runs inside Claude Code, so the
file content the assistant reads is processed by Claude as part of your normal Claude Code
session under your agreement with Anthropic and Anthropic's privacy practices. That processing is
not controlled by this plugin.

## Removing the report

Delete `Release Guard Report.md` when you no longer need it. It may contain file paths and line
numbers, so keep it out of version control.

## Contact

Questions or reports about the plugin can be opened on the project's issue tracker:
https://github.com/lsszz210/release-guard/issues
