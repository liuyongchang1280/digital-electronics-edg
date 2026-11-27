# 数字电子技术课程设计 · 组合逻辑与数码显示系统（edg）

Quartus II 工程 `Block1.qpf`：用 VHDL 实现常用组合逻辑模块，再在原理图（Block Editor）里用 74163 计数器搭成顶层系统，驱动八位数码管与 LED。

器件：**EP4CE10E22C8**（Cyclone IV E），引脚约束见 `Block1.qsf`。

## 模块

| 文件 | 功能 | 端口 |
|---|---|---|
| `D38YMQ.vhd` | 3-8 译码器 | `A[2:0]` → `D[7:0]` 独热输出 |
| `D818YMQ.vhd` | 8 选 1 数据选择器（8 位） | `A[2:0]` 选择 `B0..B7` → `D[7:0]` |
| `D81YMQ.vhd` | 8 选 1 数据选择器（4 位） | `A[2:0]` 选择 `B0..B7` → `D[3:0]` |
| `CR666.vhd` | 3 选 1 数据选择器（8 位） | `A[1:0]` 选择 `B0..B2` → `D[7:0]` |
| `D8DYMQ.vhd` | BCD → 七段译码器 | `D[3:0]` → `Q[7:0]`（共阴，含小数点位） |

## 顶层

顶层 `Block1.bdf` 由上述模块 + 2 个 74163 同步计数器（Primitive `COUNTER`）组成，端口：

| 端口 | 说明 |
|---|---|
| `CLK` / `CLK1` | 时钟输入 |
| `CLEAN1` | 清零 |
| `EN` | 使能 |
| `OP[1:0]` | 操作选择（送 3 选 1 选择器） |
| `number[7:0]` | 计数输入 / 数据 |
| `lednum[7:0]` | LED 输出 |
| `DY` / `DY6` | 数码管动态扫描控制 |

原理图源文件 `Block1.bdf` 已包含全部连线；波形仿真激励见 `Waveform.vwf`。

## 编译

1. Quartus II / Quartus Prime 打开 `Block1.qpf`
2. `Processing > Start Compilation`
3. 目标板下载 `output_files/Block1.sof`（需重新编译生成）

本工程在 2025-06-22 编译通过：Fitter Successful，445 个逻辑单元（4%），24/92 引脚。

> 仓库只保留源码、工程设置与波形文件；`db/`、`incremental_db/`、`output_files/`、`simulation/` 等编译产物已忽略。
