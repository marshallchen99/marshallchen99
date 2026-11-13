### Hi, I'm Runtian Chen

Computer Science undergraduate at Beijing University of Technology (BJUT). I work on
time-series forecasting and workload modeling, LLM deployment and evaluation, and
FPGA / embedded systems.

Course and application projects were designed and implemented by me. On those, AI coding
assistants were used for a small portion of the code and documentation.
[grokking-mechinterp](https://github.com/marshallchen99/grokking-mechinterp) is different:
design, implementation, analysis and writing had substantial AI assistance, and the
experiments were run on my own machine. Each repository's README states its own scope.

- First-author paper: **DIBWG: A Diversity-Interdependency-Aware Framework for Batch Workload Generation**,
  Proc. SPIE 14142 (AHPCAI 2025). [DOI 10.1117/12.3107318](https://doi.org/10.1117/12.3107318)
- Homepage: <https://marshallchen99.github.io>

#### Selected projects

| Project | What it is | Stack |
| --- | --- | --- |
| [grokking-mechinterp](https://marshallchen99.github.io/grokking-mechinterp/) | Reproduction of grokking on `(a+b) mod 113`: the Fourier circuit, controlled weight ablations, discrete-log multiplication, and a separate follow-up on when random-split accuracy is symmetry lookup. [Repository](https://github.com/marshallchen99/grokking-mechinterp) | PyTorch |
| [dibwg-batch-workload-generation](https://github.com/marshallchen99/dibwg-batch-workload-generation) | Project page for the DIBWG paper: K-Medoids job clustering, FP-Growth co-arrival mining and ARIMA + Markov generation on the Alibaba 2018 trace; up to 22.24% lower MAPE and 28.75% lower RMSE than the strongest baseline (code release in preparation) | K-Medoids, FP-Growth, ARIMA |
| [dlinear-ltsf-reproduction](https://github.com/marshallchen99/dlinear-ltsf-reproduction) | Reproduction of DLinear / NLinear / Linear against 6 baselines on 4 datasets, with look-back and RevIN studies | PyTorch |
| [pynq-audio-voice-assistant](https://github.com/marshallchen99/pynq-audio-voice-assistant) | Audio subsystem for a team-built PYNQ-Z1 robot car: PDM RTL, AXI DMA drivers, voice assistant, and the fix for an AXI HP-port contention bug | Verilog, Zynq, Python |
| [ems-employee-management](https://github.com/marshallchen99/ems-employee-management) | Full-stack HR system with row-level access control and an intent-only LLM assistant, built for a course on AI-driven software development; 456 unit tests and 65 API tests | Spring Boot 3, Vue 3, MySQL |
| [java-socket-chat](https://github.com/marshallchen99/java-socket-chat) | TCP chat server (extending an instructor skeleton) with a library-free RFC 6455 WebSocket bridge, resumable file transfer and a WebRTC browser client | Java, JavaScript |
| [esp32-bp-monitor](https://github.com/marshallchen99/esp32-bp-monitor) | Non-blocking blood-pressure monitor firmware with UART/I2C devices, speech output and a Wi-Fi web console | C++, ESP32-C3 |
| [bjut-coursework](https://github.com/marshallchen99/bjut-coursework) | Selected course projects: MIPS CPU with interrupts, a small C compiler, Linux system programming and more | Verilog, C, Python |

#### Experience

- **Zhipu AI**, Intern (Jul 2026 - present): LLM deployment on Ascend / NVIDIA, benchmark and safety evaluation, training-data engineering for code-security models.
- **Unicom Payment Co., Ltd.**, Intern, Technology Dept. (Jul - Sep 2025): RAG assistant on Dify, OCR and vision-LLM chart extraction for document ingestion.

#### Tech stack

**ML / LLM:** PyTorch, pandas, statsmodels, scikit-learn, vLLM, LLaMA-Factory, Dify, RAG<br>
**Languages:** Python, C/C++, Java, JavaScript/TypeScript, Verilog, SQL<br>
**Systems:** Linux, Docker, k3s, systemd, Spring Boot, Vue 3, MySQL, Vivado / Zynq, Arduino / ESP32
