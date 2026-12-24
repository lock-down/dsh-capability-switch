# dsh-capability-switch 1.7.0

Adapted to DSH 0.4.0-alpha.1 and removed MCP management.

## Changes

- Adapted to the DSH 0.4 workspace environment API so project skills keep reading the default directory of each registered workspace.
- `engines.dsh` is now `^0.4.0-alpha.1`.
- Removed the plugin's MCP tab, list, editing, connection tests, reconnect, batch deletion, imports, and the related routes and tool actions. Use DSH's built-in connectors plugin for MCP management.
- The plugin UI and metadata now focus on Skill management while keeping eight languages, auto-update, and release notes.

## Install

```bash
dsh plugin --profile desktop add dsh-capability-switch
```

You can also download `dsh-capability-switch-1.7.0.tgz` from a Release and install it as a directory from the DSH **Plugins** page.
