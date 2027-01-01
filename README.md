# YuHang DSH Plugin Repo

Public home repo for yhyu13's DeepSeek Harness plugins. Each plugin lives in its own repository and is included here as a Git submodule.

## Plugins

| Plugin | Path | Repository |
| --- | --- | --- |
| dsh-path-links | `dsh-path-links/` | https://github.com/yhyu13/dsh-path-links |
| dsh-session-minimap | `dsh-session-minimap/` | https://github.com/yhyu13/dsh-session-minimap |
| dsh-auto-restart | `dsh-auto-restart/` | https://github.com/yhyu13/dsh-auto-restart |
| dsh-composer-ai | `dsh-composer-ai/` | https://github.com/yhyu13/dsh-composer-ai |
| dsh-live-share | `dsh-live-share/` | https://github.com/yhyu13/dsh-live-share |

## Clone

```bash
git clone --recurse-submodules https://github.com/yhyu13/YuHang-DSH-Plugin-Repo.git
```

For an existing clone:

```bash
git submodule update --init --recursive
```

## Add a new plugin repo

```bash
git submodule add https://github.com/yhyu13/<plugin-repo>.git <plugin-name>
git commit -m "Add <plugin-name> submodule"
git push
```
