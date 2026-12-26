# PragmaSeer

**An LLM agent that writes its own HLS pragmas, looks ahead at routing congestion, and proves every design with a real router before handing it in.**

一個會自己寫 HLS pragma 的 AI agent：用 U-Net 預測繞線壅塞、把熱點追溯回 C 程式，交卷前一定用真實繞線驗證。

**Author:** 林孟霆 &nbsp;|&nbsp; B.S. in Computer Science, NTHU · M.S. student, College of AI, NYCU · Parallel Computing Systems Lab (PCS Lab), Institute of Electronics, NYCU<br>
清大資工學士 · 交大 AI 學院碩士生 · 交大電子所平行運算系統實驗室

[Slides (PDF)](slides/PragmaSeer_slides.pdf) · [Slides with the demo video (PPTX)](slides/PragmaSeer_slides.pptx) · [Demo video, 72 s](docs/demo.mp4)

![The agent optimises a CNN accelerator, step by step](docs/demo.gif)

*A recorded session: every round shows the agent's reasoning, the directives it changed, latency, and the predicted or real congestion map. The CNN goes from 256,091 to 480 cycles and passes real global routing.*

## Highlights

- **3.5x faster than the best of 36 hand-written configurations** (geometric mean over 6 kernels, 24 sessions).
- **24 of 24 submitted designs passed real global routing.**
- **Works on kernels it has never seen:** correlation with the real routing map is 0.77 to 0.78 on two new kernels, against 0.59 to 0.67 for the usual RUDY estimate.
- **From hotspot to source line:** congestion is traced back to the C line, loop or array that caused it.
- **Take the design away:** one click downloads C source, directives, rebuild scripts, reports and congestion maps.

## Why

HLS reports give latency and area. They do not say whether the design can be routed. An aggressive pragma can look excellent in the report and then fail in physical design. Here the agent gets that information early, and the final answer is always checked with real global routing.

## The loop

```
C kernel
  -> agent writes directives (pipeline / unroll / array_partition / ...)
  -> Vitis HLS -> Yosys -> OpenROAD placement (Nangate45)         real tools, every round
  -> RouteVision U-Net ensemble predicts the routing-utilisation map
  -> hotspots are traced back to C lines, loops and arrays
  -> ensemble members disagree? run the real router on that placement
  -> agent revises the directives, or finishes
  -> the submitted design must pass real global routing
```

"Routable" means no global-route overflow and at most 4 of 64 patches with utilisation >= 0.6.

## Results

Workflow: Claude Haiku (medium effort) + prediction + tracing, 24 sessions. **24 of 24 submitted designs were routable.** Latency in cycles:

| Kernel | Sessions | No pragma | Best of 36 hand-written configs | Agent, median | Agent, best |
|---|---:|---:|---:|---:|---:|
| GEMM 16x16 | 5 | 21,025 | 264 | 72 | 72 |
| Histogram | 2 | 1,123 | 358 | 452 | 316 |
| FFT-64 | 2 | 1,807 | 1,807 | 893.5 | 877 |
| Stencil 3x3 | 5 | 49,874 | 2,583 | 740 | 461 |
| FIR 32-tap | 5 | 57,890 | 265 | 73 | 73 |
| 8-bit CNN (`edgecls`) | 5 | 256,091 | 11,609 | 786 | 480 |

How to read this:

- The goal was latency only, so fast designs are large. The 480-cycle CNN uses 274,475 cells; the best of the 36 configurations uses 46,794.
- The 36 configurations are a fixed hand-written list, not an optimum. On Histogram the median session was slower than that list.
- An agent that saw only HLS reports also did well: 23 of 24 routable, with similar latency. The experiment is too small to claim that the predictor alone makes designs faster.
- Every comparison, with confidence intervals, is in [`physhls/agent/results/live_groups.md`](physhls/agent/results/live_groups.md) (Chinese).

## Try it

Recorded sessions replay on any computer. No EDA tools and no API key are needed.

```bash
pip install flask numpy
python physhls/agent/web/server.py        # http://127.0.0.1:5050
```

Pick a kernel and press the green button to replay a session step by step.

![Agent page](docs/agent_page.jpg)

When a session has finished, **Download design package (.zip)** gives you the design to take away: the C source, the
directives the agent chose (`directives.tcl`), scripts that rebuild the RTL and the layout with the same flow
(`vitis_hls -f scripts/hls.tcl`, `scripts/run_flow.sh`), the HLS / synthesis / routing reports, the predicted and real
congestion maps, and every step of the agent's reasoning. The same file is at `GET /api/p/design/<session>.zip`.
Reports, RTL and layout files are included when the machine serving the page has the run folder (the EDA server);
on other computers the package says which files to regenerate.

To run the loop for real you need a Linux machine with Vitis HLS 2024.1, Yosys, OpenROAD, the Claude Code CLI and trained RouteVision models:

```bash
export VITIS_SETTINGS=/path/to/Vitis_HLS/2024.1/settings64.sh
export ENVS=/path/to/conda/envs           # physhls-yosys, physhls-openroad, physhls-train
bash physhls/server/setup_flow.sh         # checks every tool
bash physhls/server/live_batch.sh 3 1 haiku medium
```

## Layout

| Path | Content |
|---|---|
| `physhls/agent/` | The agent: closed loop (`live.py`), MCP tools, baselines, analysis, web page |
| `physhls/server/` | Vitis HLS -> Yosys -> OpenROAD flow and hotspot tracing |
| `physhls/kernels/` | C++ kernels. The `edgecls` weights are a structural example, not a trained detector |
| `physhls/train/` | Leave-one-kernel-out training of the congestion models |
| `routevision/`, `app/` | The congestion predictor, first trained on CircuitNet-N14, and its own page (needs checkpoints) |
| `slides/`, `docs/` | Slides (Chinese) and the demo video |
| `tests/` | `pytest tests`; tests that need checkpoints are skipped |

**Not included:** datasets, trained weights, raw tool output and full agent transcripts.

## Credits

[CircuitNet](https://github.com/circuitnet/CircuitNet), [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD), [Yosys](https://github.com/YosysHQ/yosys), Nangate45 Open Cell Library, AMD Vitis HLS, [Model Context Protocol](https://modelcontextprotocol.io), Claude Code. Claude assisted with the code.
