# Price discovery on CME contract-size ladders

[简体中文](README.zh-CN.md) | **English**

Code for a study of which contract on a CME size ladder discovers prices first: E-mini vs Micro index futures, GC/QO/MGC/1OZ in gold, BTC vs MBT, and others. It also measures how much of the apparent tick-size effect comes from measuring prices with midquotes.

This repository holds code only. The paper, its results and all market data are not included.

## What's here

| Path | What |
|---|---|
| `pipeline/src/` | C programs: `mdp3x` decodes CME Globex MDP 3.0 packet captures, `mdp3book` builds the order book, `pairlab` computes pair and VECM statistics. `evlab`, `mdp3q` and `mbostat` are from earlier stages. |
| `pipeline/analysis/` | Python, standard library only. `pairrep.py`: VECM, information shares and component shares (IS/CS/ILS). `paperstats.py`: regressions, bootstrap, leave-one-out. `pairs_build.py`: ladder definitions. `clock.py`: liquidity by trading session. Plus other earlier-stage scripts. |
| `pipeline/scripts/` | Batch jobs, stage by stage, run on the machine that holds the captures. |
| `pipeline/tests/` | 15 test scripts on synthetic inputs, checked against independent Python references. |
| `pipeline/schema/`, `pipeline/tools/` | CME's MDP 3.0 SBE schema (`templates_FixBinary.xml`). `tools/gen_layout.py` generates `src/mdp3_layout.h` from it. |
| `sim/` | Monte Carlo for the midquote bias (`midquote_bias.py`, needs NumPy). |

## Build and test

```bash
bash pipeline/scripts/build.sh          # needs a C compiler and zstd
for t in pipeline/tests/test_*.py; do python3 "$t" || break; done
python3 sim/midquote_bias.py out/sim    # Monte Carlo; see --help for options
```

## Data

The inputs are CME Globex MDP 3.0 packet captures from February to April 2025, accessed through university coursework. They are licensed data and are not redistributed here. The batch scripts read them from `/db_pcaps/glbx_pcaps/` and write intermediate files under `/student_work/$USER/`. Change those paths to run on another machine.

## Acknowledgments

Developed during graduate coursework in algorithmic market microstructure at the University of Illinois Urbana-Champaign. Market data courtesy of Databento. Compute courtesy of AMD and Supermicro.

## Use of AI

The pipeline and analysis code were written with substantial help from an AI assistant (Claude, Anthropic), working under the author's direction. The author is responsible for all content and errors.

## Author

Yicheng Yang
