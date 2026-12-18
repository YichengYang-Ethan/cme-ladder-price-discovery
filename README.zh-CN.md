# CME 合约规模梯队上的价格发现

**简体中文** | [English](README.md)

这是一项研究的代码。研究的问题是：在 CME 同一标的、不同合约规模组成的"梯队"里，哪个合约先发现价格。例如 E-mini 和 Micro 股指期货，黄金的 GC/QO/MGC/1OZ，BTC 和 MBT 等。研究还衡量了：表面上的最小变动价位（tick size）效应，有多少是用中间价（midquote）衡量价格带来的。

本仓库只有代码。论文、研究结果和任何行情数据都不在这里。

## 目录

| 路径 | 内容 |
|---|---|
| `pipeline/src/` | C 程序：`mdp3x` 解码 CME Globex MDP 3.0 抓包文件，`mdp3book` 重建订单簿，`pairlab` 计算合约对和 VECM 统计量。`evlab`、`mdp3q` 和 `mbostat` 来自更早的阶段。 |
| `pipeline/analysis/` | Python，只用标准库。`pairrep.py`：VECM、信息份额和成分份额（IS/CS/ILS）。`paperstats.py`：回归、bootstrap、留一法。`pairs_build.py`：梯队定义。`clock.py`：按交易时段统计流动性。另有其他早期阶段的脚本。 |
| `pipeline/scripts/` | 分阶段的批处理任务，在存放抓包数据的机器上运行。 |
| `pipeline/tests/` | 15 个测试脚本，用合成数据，与独立的 Python 参考实现对照。 |
| `pipeline/schema/`、`pipeline/tools/` | CME 的 MDP 3.0 SBE 模式文件（`templates_FixBinary.xml`）。`tools/gen_layout.py` 由它生成 `src/mdp3_layout.h`。 |
| `sim/` | 中间价偏差的蒙特卡洛模拟（`midquote_bias.py`，需要 NumPy）。 |

## 编译和测试

```bash
bash pipeline/scripts/build.sh          # 需要 C 编译器和 zstd
for t in pipeline/tests/test_*.py; do python3 "$t" || break; done
python3 sim/midquote_bias.py out/sim    # 蒙特卡洛模拟；参数见 --help
```

## 数据

输入数据是 2025 年 2 月至 4 月的 CME Globex MDP 3.0 抓包文件，通过大学课程获得使用权限。这些是授权数据，本仓库不提供。批处理脚本从 `/db_pcaps/glbx_pcaps/` 读取数据，中间文件写到 `/student_work/$USER/` 下。在其他机器上运行时，请修改这些路径。

## 致谢

本项目在伊利诺伊大学厄巴纳-香槟分校（UIUC）算法市场微观结构的研究生课程期间完成。行情数据由 Databento 提供，算力由 AMD 和 Supermicro 提供。

## AI 使用说明

数据处理流程和分析代码在 AI 助手（Anthropic 的 Claude）的大量协助下完成，由作者主导。所有内容和错误由作者负责。

## 作者

Yicheng Yang
