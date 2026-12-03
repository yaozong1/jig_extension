# CLAUDE.md — jig_extension

给 AI 助手的项目说明。开始任何工作前，**先读 `CHANGELIST.md`**，了解最近的改动和还没同步到设计文件的待办。

## 项目

- Roam Edge plusV2（DUT）的测试治具扩展板，KiCad 10 工程：`JIG_EXTENSION.kicad_sch` / `.kicad_pcb`
- 当前分支：`PE_XL_plusV2`
- 板上：ESP32-S3 DevKit（台架控制器 U8）、K10-3U8 电压采集模块（U12）、CH340E（DUT 串口）、TJA1051（CAN）、
  U5（12V → 5V0）、U13（12V → VBAT_LDO 4.0 V → D5 → DUT 的 VBAT）
- `production/`：生产文件（BOM / 坐标 / Gerber），文件名带日期
- `Roam_Edge_plusV2_*.pdf`：改造建议、落针说明

## 相关仓库（同一台电脑上）

- `C:\Users\h1576\Desktop\Roam\pe_code\pe_board`：DUT 自测固件（ESP-IDF **5.3.2**）
  - `tools/test_jig_firmware`：台架 ESP32 固件（ESP-IDF **5.0.3**），子模块
  - `tools/factory_gui`：测试 GUI “Atlas+ Factory Selftest”（Python / PySide6），子模块
- `C:\Users\h1576\Desktop\Roam\Roam_PCB_GIT\hardware`：DUT 硬件（分支 `Roam_Edge_plusV2`）
- `C:\Users\h1576\Desktop\Altas+ Factory Selftest`：发给工厂的精简包（GUI + 4 个烧录文件 + 启动 .bat）

## 工作约定

- 用中文交流。
- 改动之前，先把待确认的问题提出来，等确认后再动手。
- **KiCad 打开时不要改工程文件**（目录里有 `~*.lck` 锁文件就说明还开着），先请用户关闭 KiCad。
- 改完硬件要同步更新 `CHANGELIST.md`（项目统一用 CHANGELIST 命名，不用 CHANGELOG）：写明实物是否已改、设计文件是否已同步。
- 只有用户要求时才提交。提交命令：
  `git -c user.name=yaozong1 -c user.email=yaozong2024@gmail.com commit`
- 一般不提交：`.kicad_prl`、`fabrication-toolkit-options.json`、`yz_kicad_lib` 子模块、`JIG_EXTENSION-1.*` 副本、
  `JIG_EXTENSION-backups/`、`.history/`、PDF。
- 代码改动后，附上可以直接粘贴到 PowerShell 的编译 / 烧录 / 提交命令。

## 设计上要记住的点

- 12V 入口热插拔时有约 2 倍过冲（实测约 20 V）。12V 上的稳压器输入耐压要 ≥ 1.5～2 倍，入口要有带 ESR 的电解电容阻尼。
- IBL 分压点内阻约 77 kΩ，不能直接接 K10（输入阻抗约 109 kΩ），所以 R65 是 DNP。
- 有 12V 时，DUT 的 boost 也可能从 VBAT 取电（boost 约 4.5 V 和 buck 约 4.9 V 只差约 0.3 V），VBAT 供电要按几百 mA 的故障电流考虑发热。
