# src/qtui - PySide6 GUI layer

## OVERVIEW
Fluent-style GUI: pages, dialogs, plugin system, phone-connect and MCP servers. It earned its own file with score >15: 26 files, `cfg` (~146 refs), the largest files in the repo, and its own threading/i18n rules.

## WHERE TO LOOK
| Task | File | Notes |
|------|------|-------|
| App bootstrap, nav items, translator, logging | `tool.py` | `__init__qt` = `init`; `MainWindow(FluentWindow)` |
| Settings schema | `settings_cfg.py` | `Config(QConfig)`; `cfg = Config()` loaded from bin/settings.json at import |
| Settings UI | `settings.py` | `SettingsPage` |
| Project unpack/pack flows (2.4k LOC) | `projects.py` | `ProjectManager`, `PartitionListWorker`, `PackHybridRom`, `unpack_boot`, `logo_dump`, `un_dtbo`, `ProjectsPage` |
| Reusable dialogs | `widgets.py` | `GenericTaskWorker`, `NewProjectDialog`, `PackSettingsDialog`, `PackSuperMessageBox`, `RepackZipMessageBox` |
| Plugin manager (2k LOC) | `plugins.py` | `ModuleManager` (MPK install/export/run), `PluginShellWorker`, `ParseMessageBox` (main.json forms) |
| Built-in tool dialogs | `plugin_*.py` | one `MessageBoxBase` subclass each, imported by plugins.py |
| APK tools | `apk_manager.py` | androguard |
| Phone link | `connect.py` (UI + Flask/websocket handlers), `connect_core.py`, `connect_api.py` (project queries) | |
| MCP server | `mcp_server.py` | Flask on 127.0.0.1:8765, tools wrap connect_api |
| Home summary / About / updates | `home.py`, `about.py` | |
| Log widget | `log_box.py` | `LogMessageBoxBase` |

## CONVENTIONS
- UI strings: `self.tr("...")` (~640 calls); then update `bin/languages/*.ts` and regenerate `.qm` (lupdate/lrelease). `src/core` uses its own `lang.get(key, default)` instead.
- Long work runs in a `QThread` subclass (`*Worker`) or `GenericTaskWorker` and reports back via `Signal`; widgets are touched only from the GUI thread.
- Output capture: `projects.py` swaps `sys.stdout` for `StreamToSignal` around tasks and restores `sys.stdout_old` afterwards. Core code reports progress with `print()`, so keep that pairing intact.
- Dialogs subclass qfluentwidgets `MessageBoxBase` (title via `TitleLabel`, content in `self.viewLayout`).
- Settings items are added in `Config` with a validator, read as `cfg.x.value`, and written with `cfg.set(cfg.x, v)`. `restart=True` marks items that need an app restart.
- Projects live in `cfg.workingFolder.value/<name>/`. `ProjectManager.hide_items` (`bin`, `src`, `readmes`, `_internal`) are never listed as projects.

## PLUGIN MODEL
- Installed plugins live in `bin/module/<id>/` (`info.json`, optional `main.json` form, `main.sh` or Python module exposing `entrances`).
- Python entrances are registered with `PluginLoader.register(id, Entry.x, func)` (src/core/addon_register.py). `Entry.boot` runs immediately on register.
- `.mpk` = zip with `info` (configparser `[module]`) and a `resource` archive. Install checks `supports` (platform) and `depend`.
- See `plugin_developing.md` (mostly empty) and the MPK_Plugins repo (`cfg.pluginRepo`).

## ANTI-PATTERNS
- Do not block the GUI thread with `call()` or file I/O on large images; wrap it in a worker.
- Do not import `cfg` from `src/core`. Core must not depend on qtui.
- Do not read bin/settings.json by hand when `cfg` holds the value. `qconfig` caches it, so a hand-written file gets overwritten.
- `src.pro` imports must stay inside try/except (module absent in this repo).
