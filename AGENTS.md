# PROJECT KNOWLEDGE BASE

**Generated:** 2026-12-10
**Commit:** 63e2bdb3
**Branch:** main

## OVERVIEW
Kimchi = fork of MIO-KITCHEN-SOURCE (AGPL-3.0): desktop Android ROM kitchen (unpack/repack boot, super, ext4, erofs, payload, vendor firmware formats). Python 3.9+ (CI 3.13), PySide6 + PySide6-Fluent-Widgets (qfluentwidgets) GUI, prebuilt native tools under `bin/<OS>/<arch>/`, PyInstaller release.

## STRUCTURE
```
Kimchi/
├── tool.py              # entry: guards stdout, `from src.qtui.tool import *`, init(sys.argv)
├── build.py             # Builder: pip install, c_extension install, patch qfluentwidgets, PyInstaller, zip/deb
├── src/
│   ├── qtui/            # PySide6 GUI pages, plugin system, phone-connect + MCP servers -> src/qtui/AGENTS.md
│   ├── core/            # format parsers/packers + utils (no Qt) -> src/core/AGENTS.md
│   ├── porttool/        # MTK port tool dialog (MyUI) + legacy bootimg/cpio code; used only by qtui/plugins.py
│   ├── c_extension/     # cpb_file (cpbtool.c), mio_core (core.c); setup.py each, pip-installed by build.py
│   └── tool_tester.py   # unittest suite run by build.py (stale, see NOTES)
├── bin/
│   ├── Linux|Darwin|Windows|Android/<arch>/  # vendored binaries: magiskboot, lpmake, mkfs.erofs, e2fsdroid, ...
│   ├── languages/       # app_xx_XX.ts (Qt Linguist source) + .qm (compiled, loaded at runtime)
│   ├── settings.json    # QConfig store: version, WorkingFolder, Language, theme (tracked AND runtime-written)
│   ├── help_document.json, context_rules.json, update.json, exec.sh, update-binary, config/
│   ├── extra_flash/     # flashable-zip template; module/ = installed plugins (runtime, untracked)
│   └── temp/            # runtime logs `<timestamp>.log` (tool_log)
├── readmes/             # translated READMEs
├── .github/workflows/   # main.yml (release: win/linux/mac/deb), nightly_build.yml, update_binary.yml
└── run-linux.sh, build-linux.sh, run-linux-binary.sh, shell.nix  # Linux helpers (pt-BR messages)
```

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|
| Add/change a GUI page | `src/qtui/tool.py` (MainWindow nav), `src/qtui/<page>.py` | see `src/qtui/AGENTS.md` |
| Add a built-in plugin dialog | `src/qtui/plugin_*.py` + import in `src/qtui/plugins.py` | |
| Unpack/pack logic for a format | `src/core/<format>.py`, orchestration in `src/qtui/projects.py` | see `src/core/AGENTS.md` |
| Run a bundled binary | `src.core.utils.call()` | prefixes `tool_bin` |
| Settings keys | `src/qtui/settings_cfg.py` (`cfg`) | backed by `bin/settings.json` |
| Translations | `bin/languages/*.ts` -> `.qm` | strings via `self.tr()` |
| Release/packaging | `build.py`, `.github/workflows/main.yml` | `python build.py [grb|ma|deb]` |
| Phone link / MCP | `src/qtui/connect.py`, `connect_core.py`, `connect_api.py`, `mcp_server.py` | Flask + flask-sock |

## CODE MAP
| Symbol | Type | Location | Refs | Role |
|--------|------|----------|------|------|
| `cfg` | Config(QConfig) instance | src/qtui/settings_cfg.py | ~146 | all persisted settings |
| `prog_path` | str | src/core/utils.py | ~45 | install root; base for bin/ paths |
| `call` | func | src/core/utils.py | ~36 | run bundled tool, stream output to print/log |
| `gettype` | func | src/core/utils.py | ~33 | magic-based image type detection |
| `tool_bin` | str | src/core/utils.py | ~16 | `bin/<platform.system()>/<platform.machine()>/` |
| `JsonEdit` | class | src/core/utils.py | ~17 | read/write JSON files |
| `ProjectManager` | class | src/qtui/projects.py | - | project dirs under `cfg.workingFolder` |
| `ModuleManager` / `PluginLoader` | class | src/qtui/plugins.py / src/core/addon_register.py | - | MPK plugin install + entry dispatch |
| `MainWindow`, `init` | class / func | src/qtui/tool.py | 1 | FluentWindow shell; app bootstrap |

## CONVENTIONS
- Imports are absolute from repo root (`from src.core.utils import ...`); run from repo root or `prog_path` breaks. Exception: a few `src/core` modules use relative imports between siblings.
- Binaries are never called by absolute path: `call(['lpmake', ...])` and `extra_path=True` prefixes `tool_bin`. A new tool must exist for every OS/arch dir that ships, or the feature degrades (README: LoongArch lacks magiskboot, delta_generator).
- Settings go through `cfg.<item>.value` / `cfg.set(...)`, never by editing settings.json directly in code.
- Every source file starts with the AGPL MIO-KITCHEN-SOURCE copyright header; keep it on new files.
- Logging: `logging` to `tool_log` (bin/temp); user-facing progress is `print()` (redirected into GUI log widgets).

## ANTI-PATTERNS (THIS PROJECT)
- Do NOT edit `src/core/update_metadata_pb2.py` (protoc-generated).
- `src/core/imp.py` is a vendored copy of the deprecated stdlib `imp`; do not build on it.
- Do not commit personal values into `bin/settings.json` (it is tracked; the running app rewrites WorkingFolder, currentProjectName, Language).
- Do not add Qt imports to `src/core` (it stays GUI-free).

## UNIQUE STYLES
- `src.pro.*` (sn, active_ui) is an optional closed module: imported in try/except, `is_pro` flag. It is absent from this repo, so keep the fallback path working.
- Release tag/version comes from `bin/settings.json` `Tool.Version` (also hardcoded default in settings_cfg.py); bump both.
- build.py patches the installed qfluentwidgets (`common/config.py` line 15 -> `ALERT = None`) before packaging.

## COMMANDS
```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/pip install src/c_extension/cpb_file src/c_extension/mio_core
./run-linux.sh                 # or: python tool.py
./build-linux.sh               # Builder().build(run_tests=False) -> dist/ + zip
python build.py                # full build incl. unit tests (CI path)
python build.py grb | ma | deb # release body.md | move_artifacts | Debian package
python -m unittest src.tool_tester
```

## NOTES
- `src/tool_tester.py` is stale: `test_import` expects tkinter and `sv_ttk_fixes`, and `test_values_files` checks `bin/setting.ini`, which no longer exists (settings moved to settings.json). Expect failures; Linux helper scripts skip tests for this reason.
- `prog_path` = cwd on Windows, else dirname(argv[0]); PyInstaller layout puts `_internal/` and `bin/` beside the `tool` binary.
- Lots of binaries are tracked (~150 MB under bin/); avoid touching them in source PRs.
- `.gitignore` still lists `src/tkui/` (removed Tk UI); the GUI is Qt-only now.
- The MCP server binds 127.0.0.1:8765 from the Connect page; it stops on window close.
