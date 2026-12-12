# dsh-capability-switch 1.6.4

Compatible with DSH 0.3.0-alpha.1.

## Fixed

- `engines.dsh` is now `^0.2.3-alpha.2 || ^0.3.0-alpha.1`, so DSH 0.3.0-alpha.1 no longer reports the plugin as incompatible.
- The Host services, Web routes, and Client slots used by the panel were checked against the DSH 0.3.0-alpha.1 upgrade guides and running sources; Skills, MCP, sync, batch deletion, and release notes need no runtime changes.
- DSH 0.2.3-alpha.2 remains supported.

## Install

```bash
dsh plugin --profile desktop add dsh-capability-switch
```

You can also download `dsh-capability-switch-1.6.4.tgz` from a Release and install it as a directory from the DSH **Plugins** page.
