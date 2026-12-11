### Hi, I'm Runtian Chen

Final-year Computer Science and Technology undergraduate at **Beijing University of Technology (BJUT)**. I work on machine learning evaluation, LLM deployment and data engineering, time-series modeling, and embedded/FPGA systems.

Course and engineering projects below were designed and implemented by me, with AI coding assistants used for a small portion of the code and documentation. [grokking-mechinterp](https://github.com/marshallchen99/grokking-mechinterp) is different: its design, implementation, analysis, and writing involved substantial AI assistance, while all experiments were run on my own machine. Each repository's README states its exact scope.

- **First-author publication:** *DIBWG: A diversity-interdependency-aware framework for batch workload generation*, Proc. SPIE 14142 (AHPCAI 2025), pp. 22–32. [DOI: 10.1117/12.3107318](https://doi.org/10.1117/12.3107318)

---

#### Selected Public Projects

| Project | Overview | Stack |
| --- | --- | --- |
| [**grokking-mechinterp**](https://marshallchen99.github.io/grokking-mechinterp/) | Reproduction and mechanistic analysis of grokking on `(a + b) mod 113`: Fourier circuit extraction, controlled weight ablations (`99.98%` vs. `1.05%`), discrete-log multiplication, and a separate orbit-split separability follow-up. ([Repository](https://github.com/marshallchen99/grokking-mechinterp)) | PyTorch, NumPy |
| [**dlinear-ltsf-reproduction**](https://github.com/marshallchen99/dlinear-ltsf-reproduction) | From-scratch PyTorch reproduction of DLinear / NLinear / Linear across 144 benchmark runs (9 methods × 4 datasets × 4 horizons), plus look-back sensitivity and conditional RevIN studies with automated unit & CSV/JSON integrity checks. | PyTorch, pandas, scikit-learn, statsmodels |
| [**pynq-audio-voice-assistant**](https://github.com/marshallchen99/pynq-audio-voice-assistant) | End-to-end FPGA audio subsystem on Zynq-7020 (PYNQ-Z1): custom PDM capture/playback Verilog RTL, dual AXI DMA drivers, root-cause isolation of an AXI HP0 bus-contention bug (`74×` RMS drop under live video), TCP audio server, and on-demand voice assistant. | Verilog, Zynq / Vivado, Python, Linux systemd |

---

#### Industry Experience

- **Z.AI Co., Ltd.** — Security Intelligence Technology Intern *(Jul 2026 – Present)*: LLM deployment with vLLM on NVIDIA GPUs and Huawei Ascend NPUs, offline automation of a 19-microservice platform, domain-model and agent safety evaluation, and chain-of-thought dataset engineering for vulnerability detection.
- **China Unicompay Co., Ltd.** — Technical Department Intern *(Jul 2025 – Sep 2025)*: Enterprise policy Q&A assistant on Dify, selective OCR for scanned PDFs, two-step chart extraction (OpenCLIP + vision-language model), and LoRA style fine-tuning.

---

#### Technical Stack

- **Languages:** Python, C/C++, SQL, JavaScript, Verilog
- **ML & LLM:** PyTorch, vLLM, Dify, LLaMA-Factory, Ollama, scikit-learn, pandas, statsmodels
- **Systems & Hardware:** Linux, Docker, systemd, MySQL, Vivado / Zynq-7020, Arduino
