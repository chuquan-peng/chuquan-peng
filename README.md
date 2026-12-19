# Hi, I'm Chuquan

I'm a **oneDNN Contributor** focused on AI infrastructure, kernel correctness, and LLM inference performance.

## Current interests

- MoE inference, quantization, and efficient CPU/GPU kernels.
- SIMD, cache blocking, and reproducible performance measurement.
- Computer architecture, with RISC-V and FPGA projects.

## Open-source work

- **[oneDNN #6748](https://github.com/uxlfoundation/oneDNN/pull/6748)** (merged) — Tuned AVX2 K blocking for FP32 LSTM and LBR GRU inference based on L1 cache capacity. Added regression tests for partial K blocks.
- oneDNN: FP32 CPU forward behavior with zero input channels — [inner product](https://github.com/uxlfoundation/oneDNN/pull/6802) and [convolution](https://github.com/uxlfoundation/oneDNN/pull/6808), including regression tests.
- [Triton: i1 dot-operand conversions through i8 shared storage](https://github.com/triton-lang/triton/pull/13189) — draft compiler fix with a lit regression test.

## Architecture projects

- [RISC-V pipelined FPGA project](https://github.com/chuquan-peng/riscv-pipelined-fpga)
- [PYNQ reproduction project](https://github.com/chuquan-peng/ismart2-pynq-repro)

## Tools and approach

C++ / CUDA / Python · oneDNN / OpenVINO / Triton

I value minimal reproducers, focused regression tests, and performance results that others can reproduce.
