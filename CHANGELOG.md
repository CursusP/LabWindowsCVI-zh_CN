# 更新日志

## v1.1 — 2026-12-02

**新增**

- 工具类程序界面补译：`UI to Code Converter`（uiconv.exe）的面板、按钮、选项与消息；
  `CVI GUI Localization Utility`（localui.exe）的对话框与属性树标签。
  二进制通道由 169 处增至 274 处。
- 安装程序新增 `--check`（只预检）、`--dry-run`（只预演）、`--json`（结构化输出），
  配合已有的 `--yes` 可用于脚本与自动化代理。
- `AGENTS.md` 与 `llms.txt`：构建、校验流程与数据格式说明，便于自动化工具读取。

**修复**

- `patch.py`：词条可写 `files` 限定作用文件，使 `Add`、`Quit`、`File` 这类单 token 标签
  在指定二进制内可译，同名短标签不会波及别处。
- 词表按"含 `0x0A` 的完整字面量"收录两行文本。
- README/COVERAGE 的"169 处 / 100%"改为"已收录 274 处"，并注明分母为词表条目数。

**范围**

- `fmtwz.exe`、`iconedit.exe`、`convuir.exe` 的面板，以及 `localui.exe` 的主面板、菜单、
  窗口标题不在当前通道内（UIR 内联结构、`RT_VERSION`），说明见 `docs/COVERAGE.md` 第七节。

## v1.0 — 2026-11-23

首个发布版本。

**汉化范围**

- 运行时消息目录 `bin\cvimsgs.txt`：8586 条中翻译 8184 条（95.3%），覆盖菜单、对话框、
  警告配置、编译与链接诊断、调试器、运行时错误。
- 二进制内嵌字符串：8 个文件共 169 处，主要是菜单项、工具栏提示、对话框标题、按钮。
- 欢迎页：`welcome.ini` 与 `welcome_page.dll` 共 23 条。
- 帮助文档 `*.chm`：不在范围，不翻译、不安装、不分发。

**安装与还原**

- 单文件安装程序 `LabWindowsCVI-zh_CN-v1.0-x64.exe`（约 5 MB）：双击安装，
  `--restore` 还原英文，`--cvi` 指定非默认安装目录，`--yes` 供脚本调用。
- 安装程序基于 CPython 3.8.10 构建，可在 Windows 7 SP1（64 位，需 KB2533623）、
  Windows 8.1、10、11 上运行；内置 Python 运行时与 Visual C++ 运行库。
  32 位系统使用仓库内的批处理脚本。
- 仅在目标目录确实不可写时请求管理员权限；便携安装不触发 UAC。
- 任一文件写入失败时，已写入的文件自动退回备份，并返回退出码 4。
- 写入后逐个比对字节数，截断或写入不完整会被判定为失败。
- 首次安装记录 `cvi.exe`、`cvi.dll`、`compile.exe` 的体积指纹；
  CVI 重装或换版本后，旧备份改名为 `backup.<时间戳>` 保留并重新备份，避免版本错配。
- 程序不写入注册表，不创建服务或开机启动项。

**工具与构建**

- 构建链固定为 CPython 3.8.10 x64 + Nuitka 4.3.5 + zstandard 0.23.0 + pefile 2024.8.26，
  见 `requirements.txt` 与 `requirements-build.txt`。
- 新增 `tools/build_exe.py`，统一打包参数（onefile、MinGW-w64、图标、版本资源、
  随包携带 `tm/` 译文表），并在构建前校验解释器版本与必要文件。
- `build.bat` / `install.bat` / `restore.bat` 由 `tools/gen_scripts.py` 生成，
  统一探测顺序与参数归一化；`build.bat` 会识别仅作为应用商店占位符的 `python.exe`；
  `install.bat` 记录备份来源目录，换安装目录时给出警告。

**缺陷修复**

- 进程检测改用 Toolhelp 快照，不再依赖 `tasklist.exe`，Windows 7 及以上均可用；
  同时保留按字节匹配的 `tasklist` 回退路径，避免旧问题的重演。
- 修复备份指纹包含 `cvimsgs.txt` 体积、导致每次正常还原都误报「跨版本」的问题。
- 所有文件读写改为上下文管理器，避免句柄泄漏导致后续覆盖或改名失败。
- `patch.py` 校验 manifest 偏移与长度，损坏的清单不再产生越界写入；
  没有实际替换的文件不再复制进载荷目录。
- `msgpatch.py` 在调用 `countmsg.exe` 前检查工具是否存在；写入后回读校验
  头部条数与逐条内容；译文表 ID 冲突由静默覆盖改为中止。
- `msgfile.py` 检测重复消息 ID；允许行尾空白；不再把带行尾空格的条目误归为异常行。
- `make_payload.py` 生成前清理旧载荷（仅限确认是载荷目录的情形），
  并提示缺失的目标文件；不再依赖进程内文件句柄及时关闭。
- `cviroot.py` 接受带引号、带尾随反斜杠或指向 `bin` 子目录的路径。
- `nlfix.py` 删除无效分支；`stats.py` 从实际文件读取消息总数，避免文档数字漂移。

**性能**

- 二进制补丁一次性扫描并按首字节分组索引：8 个文件 169 处补丁约 0.3 秒。
- 纯净性检查改为 12 条最长译文作为哨兵，约 0.05 秒。
- 实测：安装 1.6 秒，还原 0.8 秒，`--version` 启动 0.9 秒。

**已知限制**

- 单文件安装程序为 64 位；Windows 7 需 SP1 与 KB2533623，32 位系统请使用批处理脚本。
- 只改写 `.rdata` / `.data` 段内的字符串字面量与 `cvimsgs.txt`，不改 PE 结构与 `.text` 代码段。
- 译文 GBK 字节数不得超过原文字面量长度，超长条目在生成阶段被拒绝并记入清单。
- 系统「非 Unicode 程序的语言」必须是中文(简体，中国)，否则界面乱码。

**发布后修订（2026-11-23）**

- `LICENSE` 只保留 MIT 正文，原先附在其后的适用范围说明移入 `NOTICE` 的 A 节。
  此前 GitHub 将该文件识别为 “Other”，修订后可正确显示为 MIT。
- `tools/setup.py` 的退出码说明与实际返回值对齐：未找到 CVI 返回 1，
  3 仅表示载荷生成失败或备份不可用。
- 更正 README 校验一节：`patch.py verify` 只读 `payload\`，不需要英文原版 `cvimsgs.txt`。
- 新增 GitHub Actions 工作流（`.github/workflows/ci.yml`），在 Python 3.8 与 3.12
  下检查脚本语法与译文表格式。
