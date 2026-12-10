# src/core - format engines and shared utils (GUI-free)

## OVERVIEW
Pure-Python parsers, unpackers, packers, and decryptors for Android and vendor firmware formats, plus `utils.py` (shared by the whole app). It earned its own file with score >15: 85 files, 4 subpackages, and the most-imported module (`src.core.utils`, ~46 import sites).

## STRUCTURE
```
core/
├── utils.py            # call, gettype, prog_path, tool_bin, temp, tool_log, simg2img, Sdat2img, JsonEdit, LogoDumper, States
├── ntpiutils/          # NTPI firmware extractor (extractor.py ~600 LOC)
├── pygpt/              # GPT partition table lib
├── PySquashfsImage/    # vendored squashfs reader (+ tests/test_library.py)
├── splash_editor/      # logo_gen / logo_gen_decoder (no __init__.py; imported as src.core.splash_editor.src.*)
└── *.py                # one module per format
```

## WHERE TO LOOK
| Format / job | Module |
|--------------|--------|
| Super / dynamic partitions | `lpunpack.py`; `utils.generate_dynamic_list`, `dynamic_list_reader` |
| OTA payload.bin | `payload_extract.py`, `update_metadata_pb2.py` (generated), `sign_payload.py` |
| sparse / dat / br | `sparse_img.py`, `merge_sparse.py`, `image2chunks.py`, `blockimgdiff.py` + `rangelib.py` (img2sdat), `utils.Sdat2img` |
| ext4 | `ext4.py` (reader), `imgextractor.py` (extract + fs_config/contexts), `resize_ext4.py` |
| fs_config / file_contexts patching | `fspatch.py`, `contextpatch.py`, `selinux_audit_allow.py`, `te2cil.py` |
| boot / ramdisk / dtbo | `cpio.py`, `mkdtboimg.py`, `Magisk.py`, `avb_disabler.py`, `encryption_disabler.py` |
| Vendor packages | `unpac.py` (SPRD), `ozipdecrypt.py`, `ofp_qc_decrypt.py`, `ofp_mtk_decrypt.py`, `opscrypto.py` (Oppo/OnePlus), `kdz.py`/`dz.py`/`unkdz.py`/`undz.py`/`mkdz.py`/`mkkdz.py` (LG), `splituapp.py` (Huawei), `allwinnerimage.py`, `aml_image.py`, `rsceutil.py` (Rockchip), `nb0_extractor.py`, `qsb_imger.py`, `xtc_recovery_helper.py` |
| Logos / splash | `opsplash.py`, `utils.LogoDumper`, `utils.GuoKeLogo`, `splash_editor/` |
| Misc FS | `squashfs.py`, `romfs_parse.py`, `gpt.py`, `posix.py` (symlink helpers), `tarsafe.py`, `http_file.py` |
| Plugin entry registry | `addon_register.py` (`Entry`, `Type`, `PluginLoader`) |
| Config/INI parsing | `config_parser.py` |

## CONVENTIONS
- Use `utils.call(cmd_list)` for external tools. It prefixes `tool_bin`, streams stdout (utf-8, then gbk fallback) to `print` or `logging`, and returns the exit code. Pass `extra_path=False` for system commands.
- Type detection: `gettype(path)` (magic bytes) returns a string key that the qtui flows branch on. Add a new format here first.
- Progress goes through `print()`; messages are localized by an injected `lang` object with `lang.get(key, default)` (see `blockimgdiff.DummyLang`), not Qt `tr()`.
- Sibling modules may use relative imports (`from .rangelib import RangeSet`); external callers always use `src.core.<mod>`.
- Most modules are adapted upstream projects (credited in README "Used Projects"). Keep upstream structure when patching so diffs stay mergeable.

## ANTI-PATTERNS
- No PySide6 / qfluentwidgets / `src.qtui` imports here.
- `update_metadata_pb2.py`: DO NOT EDIT (protoc output). Regenerate it from update_metadata.proto.
- `imp.py` is a `# DEPRECATED` shim for the removed stdlib `imp`; do not add new users.
- Known open TODOs: `ext4.py` xattr size handling (L632, L840), `lpunpack.py` liblp 1.2 header flags (L490). Read them before touching those paths.
- Don't hardcode `bin/` paths; derive them from `prog_path` / `tool_bin` / `temp`.
