# Runtian Chen

I'm a final-year Computer Science and Technology undergraduate at **Beijing University of Technology**. My work spans machine learning evaluation, time-series forecasting and embedded systems.

## Selected projects

### [Grokking in modular arithmetic](https://github.com/marshallchen99/grokking-mechinterp) · [Interactive demo](https://marshallchen99.github.io/grokking-mechinterp/)

A one-layer Transformer sees pairs of numbers and their sums modulo 113. It learns the training examples long before it generalizes. The demo traces that gap through training, and the code tests which Fourier components the network needs by removing them from its weights.

### [DLinear for time-series forecasting](https://github.com/marshallchen99/dlinear-ltsf-reproduction)

I implemented three linear forecasting models in PyTorch. In a four-dataset benchmark, all three cases where shared DLinear trailed a small Transformer were on Weather. A follow-up compared shared and per-variable weights across 12 settings. [Results and learned weights](https://github.com/marshallchen99/dlinear-ltsf-reproduction#what-changed-on-weather)

### [PYNQ-Z1 audio and voice assistant](https://github.com/marshallchen99/pynq-audio-voice-assistant)

I built the audio subsystem for a team vehicle project and traced a microphone slowdown during video streaming to a shared AXI port. The repository includes Verilog capture and playback modules, Python DMA drivers, [recording diagnostics](https://github.com/marshallchen99/pynq-audio-voice-assistant/blob/master/docs/noise_investigation.md) and [RTL simulations](https://github.com/marshallchen99/pynq-audio-voice-assistant/blob/master/docs/rtl_verification.md).

## Publication

**Runtian Chen** and Yi Liang. [DIBWG: a diversity-interdependency-aware framework for batch workload generation](https://doi.org/10.1117/12.3107318). *Proceedings of SPIE*, AHPCAI 2025, published March 2026.

## Internships

- **Z.AI Co., Ltd.** · Security Intelligence Technology Intern · Jul 2026 – Present<br>
  I used rejection sampling to select model-generated explanations for a vulnerability detection dataset. I removed metadata that revealed the labels and checked the explanations against the code changes in the corresponding patches.<br>
  I deployed LLMs with vLLM on NVIDIA GPUs and Huawei Ascend NPUs. For networks without internet access, I automated deployment of the entire multi-service platform using a single configuration file.
- **China Unicompay Co., Ltd.** · Technical Department Intern · Jul 2025 – Sep 2025<br>
  An enterprise policy Q&A assistant with document retrieval, selective OCR and chart extraction using OpenCLIP and a vision-language model.

## Contributions

DLinear was an individual course submission. On PYNQ I was responsible for audio; a teammate integrated the full FPGA design. AI coding tools assisted with a small part of the original coursework and with later experiments, tests and documentation. The grokking study involved substantial AI assistance in experiment design, implementation, analysis and writing. Each repository describes the scope in more detail.
