# bitsshow

`bitsshow` 是一个面向 Windows 的 64 位整数查看与转换小工具，使用 Python + Tkinter 编写。它把数值的 64 个二进制位、十六进制和十进制放在同一个窗口里实时联动，适合做寄存器/位域调试、协议字段拆解以及十六进制口算。

## 功能特性

- **64 位二进制可视化**：64 个位按钮按位序 `0` ~ `63` 排列，点击即可在 `0` / `1` 之间切换，并实时换算为十进制与十六进制。
- **十六进制 / 十进制实时互转**：直接在 `hex` 或 `dec` 输入框输入，界面每 100ms 自动同步；输入中的非法字符会被自动过滤。
- **移位与取反**：
  - 指定移位值后执行左移 `<` / 右移 `>`；
  - `bit flip` 对 64 位数值按位取反；
  - 快捷键支持左/右移 1 个移位值或整 32 位。
- **位域提取与回写**：点击 `add bits grp` 添加一组位段，填写起始位 `from` 和结束位 `to`，实时显示该位段的十六进制/十进制值；修改后点击 `set val` 可把数值写回对应位段。位段可随时用 `X` 删除。
- **十六进制运算器**：`calc` 区域支持 `+`、`-`、`*`、`/`、`&`、`|` 六种运算，先按运算符把当前值存为左操作数，再按 `=` 计算并写回结果，同时显示完整算式。
- **历史回退**：`z` 撤销、`x` 重做，可在浏览过的数值之间来回切换。
- **窗口置顶**：勾选 `top` 或按 `,t` 切换窗口始终置顶（`keep top`）。
- **内置帮助**：点击 `help` 或按 `?` 查看快捷键说明。

## 环境要求

- 操作系统：Windows（依赖 `win32api` 模拟按键）
- 运行源码：Python 3.x，并安装以下依赖：

```bash
pip install pywin32 pynput
```

- 自行打包可执行文件：额外安装 PyInstaller：

```bash
pip install pyinstaller
```

> Tkinter 随官方 Python 安装包提供，安装 Python 时请确保勾选 `tcl/tk and IDLE` 组件。

## 安装方法

### 方式一：直接使用可执行文件（推荐）

仓库的 `dist/bitsshow.exe` 是已经打包好的单文件程序，无需安装 Python 或任何依赖。

1. 获取 `dist/bitsshow.exe`；
2. 将其复制到任意目录，例如便携式安装目录：

   ```powershell
   mkdir C:\ProgramPortable\bitsshow
   copy dist\bitsshow.exe C:\ProgramPortable\bitsshow\
   ```

3. 双击 `bitsshow.exe` 即可运行，也可以右键创建桌面快捷方式。

### 方式二：从源码编译

1. 安装 Python 3.x（勾选 `tcl/tk and IDLE`）并确保 `python` / `pyinstaller` 可用；
2. 安装依赖：

   ```bash
   pip install pywin32 pynput pyinstaller
   ```

3. 在仓库根目录执行打包命令（与 `generate_exe.bat` 中的命令一致）：

   ```bash
   pyinstaller -i ico.ico -F bitsshow.py -c --hidden-import pynput.keyboard.Listener
   ```

   也可以直接双击运行 `generate_exe.bat`。

4. 打包完成后，可执行文件位于 `dist\bitsshow.exe`，按“方式一”复制到目标目录即可。

### 方式三：直接运行源码

```bash
pip install pywin32 pynput
python bitsshow.py
```

## 使用方法

1. 启动后，窗口顶部两排是 64 个二进制位（第二排上方标有位序），下一行是 `hex`、`dec` 输入框和移位/位操作按钮，再往下是 `calc` 运算显示区和 `bits` 位域区。
2. 点击任意位按钮，或直接在 `hex` / `dec` 输入框输入数值，三种进制会同步刷新。
3. 需要拆分字段时，点击 `add bits grp` 新增位段，设置 `from` / `to` 后即可读取或改写该位段。
4. 需要计算时，先按运算符（`+ - * / & |`），再输入或调整第二个操作数，按 `=` 得到结果。

### 快捷键

| 快捷键 | 功能 |
| --- | --- |
| `?` / `？` | 显示帮助窗口 |
| `Shift + 1`（`!`） | 聚焦十六进制输入框并移到末尾 |
| `Shift + 2`（`@`） | 聚焦十进制输入框并移到末尾 |
| `Shift + 3`（`#`） | 聚焦移位值输入框并移到末尾 |
| `h` | 按移位值左移 |
| `l` | 按移位值右移 |
| `k` | 左移 32 位 |
| `j` | 右移 32 位 |
| `+` `-` `*` `/` `&` `\|` | 作为运算符，将当前值记为左操作数 |
| `=` | 执行计算并将结果写回 |
| `z` | 撤销（恢复上一个数值） |
| `x` | 重做（回到下一个数值） |
| `,t` | 切换窗口置顶 |

## 项目结构

```text
bitsshow/
├── bitsshow.py          # 主程序（Tkinter 界面与全部逻辑）
├── generate_exe.bat     # PyInstaller 打包脚本
├── ico.ico              # 程序图标
├── icon.png             # 图标图片素材
├── icon.pptx            # 图标源文件
└── dist/
    └── bitsshow.exe     # 打包后的单文件可执行程序
```

## 说明

- 数值按无符号 64 位整数处理，范围为 `0` ~ `18446744073709551615`（`0x0` ~ `0xFFFFFFFFFFFFFFFF`），超出范围的输入会被忽略或截断。
- 仅支持 Windows 平台。
- 除法 `/` 的运算结果会通过 `int()` 取整后写回。
