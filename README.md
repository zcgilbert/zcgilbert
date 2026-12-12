# Tzu-Chi Huang

M.S. student in Computer Science at National Tsing Hua University (NTHU) in Hsinchu,
Taiwan, working in Prof. TingTing Hwang's lab. I build EDA tools for gate-level
netlists: detecting hardware Trojans, attacking learned Trojan detectors, and editing
netlists with every change checked for equivalence. I also wrote a RISC-V processor
and a C compiler from scratch. B.S. in Computer Science, NTHU, 2026.

## Selected Work

| Repository | What it is | Result |
|---|---|---|
| [iccad-2025-hardware-trojan-detection](https://github.com/zcgilbert/iccad-2025-hardware-trojan-detection) | Finds Trojan gates without a golden reference, using a bidirectional GCN trained on 2,300 labeled netlists. 2025 CAD Contest at ICCAD, Problem A, individual entry. | Top Prize, 121.89 / 160, design-level F1 of 0.875 |
| [iccad-2026-llm-netlist-agent](https://github.com/zcgilbert/iccad-2026-llm-netlist-agent) | Answers and applies plain-English requests on gate-level netlists with 63 netlist tools, a rule-based router, and an LLM fallback. 2026 CAD Contest at ICCAD, Problem A, team of four. | 567 of 628 hidden requests correct (90.3%) |
| [rv32-codesign](https://github.com/zcgilbert/rv32-codesign) | A five-stage RV32IM processor in Verilog and an optimizing C compiler in C++, verified against each other by lock-step co-simulation. | 4.4 million instructions with zero mismatches, up to 57.7% fewer executed instructions |
| [fingerprint-perturbation-attack](https://github.com/zcgilbert/fingerprint-perturbation-attack) | Shows that learned gate-level Trojan detectors rely on a synthesis fingerprint, then attacks them with a formally verified local re-synthesis. First author, with Yun-Chu Hsieh and TingTing Hwang. In preparation for resubmission. | GNN4HT ROC AUC from 0.967 to 0.477 |

## Awards

- Top Prize, 2025 CAD Contest at ICCAD, Problem A, in the domestic division (Ministry
  of Education, Taiwan). Sixth internationally. December 2025.
- Gold Medal, EECS Undergraduate Project Competition, NTHU, for a comparative study of
  graph neural network approaches to hardware Trojan detection. March 2026.
- Top Prize, CS Undergraduate Project Competition, NTHU, for hardware Trojan detection
  on gate-level netlists. January 2026.

## Tools

Synopsys Design Compiler and VCS, Cadence Genus and Virtuoso, AMD Vivado, Yosys,
Berkeley ABC, and OpenROAD. Verilog, SystemVerilog, Python, C, C++, and Tcl, with
PyTorch and PyTorch Geometric for machine learning.
