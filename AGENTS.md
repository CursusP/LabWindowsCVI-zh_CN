# AGENTS.md

Instructions for automated agents working on this repository.

## What this is

An unofficial Simplified Chinese interface pack for National Instruments
LabWindows/CVI 2015 (15.0.0.408, 32-bit). The repository contains **no vendor
binaries**: `payload/` is generated on the user's machine from their own CVI
installation, then copied over the same files in place.

Two translation channels:

| Channel | Data | Writer |
| --- | --- | --- |
| Runtime message catalogue `bin\cvimsgs.txt` (8586 entries) | `tm/*.tsv` → `tm/core_ui*.tsv` etc. | `tools/msgpatch.py` |
| NUL-terminated ASCII literals in `.rdata` / `.data` | `tm/core_entries.json` | `tools/patch.py` |
| Welcome page | `tm/welcome.tsv`, `welcome_page.dll` strings | `tools/make_payload.py` |

## Quick start

```bat
py -3.8 -m pip install -r requirements.txt    :: pefile only; 3.8+ works for the tools
python tools\lint_tm.py                       :: no CVI needed
python tools\make_payload.py --cvi "D:\CVI2015"
python tools\patch.py verify --dir payload
python tools\msgpatch.py verify --src "D:\CVI2015\bin" --dir payload\bin
```

Building the single-file installer needs CPython **3.8.10 x64** (Windows 7 support)
plus `requirements-build.txt`: `py -3.8 tools\build_exe.py`.

## Hard constraints

Violating any of these breaks the product, not just the style:

1. **In-place overwrite only.** `len(zh.encode("gbk")) <= len(src.encode("ascii"))`.
   There is no room to grow a string; never reflow, never add padding beyond the slot.
2. **Never touch `.text`.** Only `.rdata` and `.data` are rewritten. No PE header,
   section table, import table or resource-directory edits.
3. **NUL boundary on both sides.** A literal is only a candidate when the byte before
   and after it is `0x00`. Without this, `Open` matches `ExplorerOpen`.
4. **Never translate identifiers.** Win32 class names (`Button`, `Edit`), `.uir` type
   tokens (`ToggleButton`), registry values (`REG_SZ`), config literals (`True`),
   file extensions, function names, vendor names. `patch.CLASS_BLACKLIST` is a floor,
   not the whole list.
5. **Single-token labels need `files`.** `Add`, `Quit`, `File` are rejected by
   `is_safe_to_patch()` unless the entry lists the exact binaries it may touch.
6. **One literal, one entry.** A string displayed on two lines is a single literal
   containing `0x0A`; do not split it into two entries.
7. **Do not commit generated data.** `payload/`, `dist/`, `backup/`, `out/`, `build/`
   are gitignored and contain vendor bytes or build output.
8. **Encoding.** Sources are UTF-8; patched bytes are GBK (code page 936). The target
   machine must have the Chinese ANSI code page, otherwise output is mojibake.

## Adding a binary-channel translation

Edit `tm/core_entries.json` → `entries`:

```json
{
  "src": "Generate Code",
  "zh": "生成代码",
  "cat": "工具界面",
  "action": "translate",
  "files": ["bin\\uiconv.exe"]
}
```

- `action`: `translate` | `keep` | `confirm`. Only `translate` is applied.
- `files`: optional; restrict the entry to those relative paths. Required for
  single-token strings.
- `src` must be pure ASCII and match the bytes in the file exactly, including
  mnemonic markers (`__Add`, `A__dd`) and embedded `\n`.
- Rebuild the payload and confirm the entry actually matched; an unmatched entry is
  silent by design.

## Verifying a change

| Check | Command | Needs CVI |
| --- | --- | --- |
| TSV format, duplicates, encoding | `python tools\lint_tm.py` | no |
| Format specifiers and `\n` count | `python tools\tmcheck.py` | English `cvimsgs.txt` |
| Patched bytes vs. manifest | `python tools\patch.py verify --dir payload` | no |
| Message catalogue vs. manifest | `python tools\msgpatch.py verify --src ... --dir payload\bin` | yes |
| Coverage numbers | `python tools\stats.py` | no |
| Python syntax (3.8 and 3.12) | `python -m py_compile tools\*.py` | no |

`tools/patch.py verify` proves the bytes written match the manifest. It does **not**
prove the UI reads correctly — for visible changes, run the tool from `payload\bin\`
and look at the window. Do not claim a UI fix without that step.

## Installer behaviour

`tools/setup.py` is packaged by Nuitka into `dist\LabWindowsCVI-zh_CN-v1.0-x64.exe`.

```bat
LabWindowsCVI-zh_CN-v1.0-x64.exe [--cvi DIR] [--restore] [--yes] [--check] [--dry-run] [--json]
```

Exit codes: `0` success · `1` nothing to do / not found · `2` CVI running ·
`3` payload or backup failure · `4` write failure (rolled back) · `5` permission denied ·
`9` unexpected exception.

`--yes` suppresses the final "press Enter" prompt. `--check` installs nothing; its only
side effect is a temporary empty probe file in the install root, used to test writability.
`--dry-run` builds the payload in `%LOCALAPPDATA%\LabWindowsCVI-zh_CN\payload` and reports
the files it would write, without touching the installation.

## Out of scope

- Help files (`*.chm`): not translated, not installed, not distributed.
- Example programs and `.fp` instrument panels: treated as code assets.
- Tool panels whose labels are inline UIR structures or `RT_VERSION` UTF-16 resources:
  outside the current channel. See `docs/COVERAGE.md` §7 before proposing work here;
  it requires structural writes, not literal overwrite.
- CVI versions other than 15.0.0.408.

## Commits

One line, imperative, no body unless the change is genuinely non-obvious:

```
i18n: 补充工具程序按钮译文
fix: 修正短标签在多文件间的串扰
docs: 说明 UIR 标签的范围限制
```

Do not put audit narratives, coverage arguments or self-criticism in commit messages.
