![MasterHead](https://user-images.githubusercontent.com/10498744/210012254-234538ff-d198-48aa-8964-37e6fd45d227.gif)
<h1 align="center">Hi 👋, I'm Sai Venu Kiran Bolla</h1>
<h3 align="center">AI Engineer · LLM inference (Rust/CUDA) · Agents · Model training · 8+ years shipping production software</h3>
<img align="right" alt="Coding" width="400" src="https://raw.githubusercontent.com/abhisheknaiidu/abhisheknaiidu/master/code.gif">

<p align="left"> <img src="https://komarev.com/ghpvc/?username=saivenukiran&label=Profile%20views&color=0e75b6&style=flat" alt="saivenukiran" /> </p>

- 🔭 Software Engineer at **Glidewell Dental**: building and running services on AWS and Kubernetes, on regulated healthcare data
- 🚀 Outside my day job I build the **layers underneath AI products**: an LLM inference engine, agent runtimes, model training and AI-driven testing
- 🧭 Previously **Technical Lead at Alcatel-Lucent Enterprise**: led a production team and worked directly with customers on deployments and incidents
- 🔬 How I work: **measure first, find the real bottleneck, then optimise**, and report what doesn't work as plainly as what does
- 🎯 Looking for **founding or senior engineer roles in AI agents, LLM inference or ML infrastructure**. Open to relocation (Switzerland, EU, UK, UAE)
- 🌍 Based in **Vijayawada, India**
- 📫 Reach me at **saivenukiran@gmail.com** or on [LinkedIn](https://www.linkedin.com/in/saivenukiran/)

<h3 align="left">🤖 Recent work: AI infrastructure and agents (2026)</h3>

These repositories are private. Below is a high-level view, and I'm happy to give a live demo of any of it. Commit counts are from each repo's main branch, as of November 2026: **6,079 commits** across these eight repos.

**LLM and vision-language inference engine** · Rust, CUDA/C++ · Feb 2026 to now · **4,490 commits**
- A from-scratch engine: one binary with an OpenAI-compatible API (also Anthropic Messages), a web UI and a Windows desktop app. It serves consumer and datacenter NVIDIA GPUs on Windows and Linux and takes text, image, audio and video input.
- Engine work: paged KV cache with continuous batching, batched decode, CUDA-graph capture, tensor-core split-KV attention, prefix caching, speculative decoding, grammar-constrained output, and quantized weights (GGUF K-quants, AWQ with Marlin, FP8, NVFP4).
- Measured against llama.cpp across a 50-model sweep on an RTX 5070 Ti: median decode ratio 0.96 at 1 stream and 1.09 at 8 concurrent streams. Against vLLM on an H100 (Qwen2.5-7B-AWQ): parity up to 16 concurrent requests, still behind at 64 and above.
- Enterprise features: tenant isolation, SSO/RBAC, audit log and licence activation. Over 260 Prometheus metrics, plus Linux OS integration (hugepage KV, NUMA placement, an eBPF scheduler).
- Scale: about 7,000 tests across 11 crates.

**Model training: pretraining from scratch and a training studio** · Python, PyTorch · **606 commits** (studio)
- Pretrained a 503M-parameter decoder from scratch on 1.0B tokens on one consumer GPU, with 2.2x throughput from MXFP8 and torch.compile. Debugged a deterministic divergence (resume was silently restoring the checkpoint's learning rate) and fixed a validation metric that read only one of four domains.
- Built an MCP-first, end-to-end-encrypted training studio for domain-tuned small models: dataset → train (local GPU, or Kaggle/RunPod/Modal) → two-stage eval that refuses regressions → GGUF quantization → serve. It has tenant-scoped data and 1,800+ tests.
- Also: QLoRA, DPO and GRPO fine-tuning, and a Telugu speech model distilled to 4-bit (about 32 MB) for phones.

**Agent SDK for agents that act on real systems** · Python · **53 commits**
- About 12,700 lines, compared feature by feature against six open-source agent frameworks.
- Tool calling, MCP, OpenAI/Anthropic/any OpenAI-compatible server with automatic fallback, checkpointed resumable runs and built-in evals.
- Safety first: tool output is sanitised and fenced before the model sees it (prompt-injection defence), and writes are refused when they cite IDs no earlier read returned. Also a symlink-safe workspace jail, a sandboxed shell, and human approval that pauses before any side effect.

**AI-driven UI test automation** · Rust, TypeScript · **402 commits**
- Crawls a web app, writes a test suite, runs it in a real browser (Chromium family over CDP, Firefox over WebDriver BiDi) and heals selectors when the page changes.
- Ships as one binary with a desktop app, a REST API, an MCP server so AI agents can drive it, and clients for TypeScript, Python, Java and .NET.

**Security-response governance layer** · Rust · **218 commits**
- Consumes alerts that SIEM/EDR tools already raised (Splunk, Elastic, Sentinel, CrowdStrike), correlates them and decides the next step. The decision is deterministic, with the model kept out of every decision that matters.
- Every containment passes five gates, names a human and a reason, and is recorded on a hash-chained audit log. Vendor actions are read back, and anything unconfirmed is marked "Unconfirmed", never "Applied".
- 1,254 tests, all run against live Splunk, Elasticsearch, Keycloak and TimescaleDB.

**More**
- A "leadership council" of role-based Claude Code agents (CTO, product, QA, GTM, board skeptic) that reviews my repos against a written plan and reports to a single inbox for my decisions *(17 commits)*.
- An ML equity-research product: FastAPI, TimescaleDB, Redis, XGBoost and React/TypeScript, with every daily prediction graded against the real outcome *(263 commits)*.
- [kaabil](https://github.com/saivenukiran/kaabil) *(public)*: a voice-first medicine reminder and safety companion, built for the Scaler × Wispr "Build Out Loud" hackathon *(30 commits)*.

<h3 align="left">🤝 Open-source contributions</h3>

- **vLLM** [#64516](https://github.com/vllm-project/vllm/pull/64516): keep `current_stream()` in sync with `torch.accelerator.set_stream`
- **SGLang** [#47284](https://github.com/sgl-project/sglang/pull/47284): JIT uses the ninja package's binary when ninja is not on PATH

<h3 align="left">🧰 What I bring to the table:</h3>

- **AI and LLM engineering:** LLM inference and serving (KV cache, batching, quantization, CUDA kernels), pretraining and fine-tuning (QLoRA, DPO, GRPO), agents and MCP servers, evals, RAG
- **Languages:** Rust, C++, Python, TypeScript/JavaScript, C#, CUDA, Bash
- **Backend and data:** FastAPI, REST APIs, microservices, PostgreSQL/TimescaleDB, Redis, Node.js
- **Cloud and DevOps:** AWS (Certified Developer), Azure, GCP, Docker, Kubernetes, Jenkins, GitLab CI, Linux
- **Observability:** Prometheus, Grafana, OpenTelemetry
- **Frontend and desktop:** React, Tauri
- **Testing and automation:** browser automation (Chrome DevTools Protocol, WebDriver BiDi, Selenium), Jest, Mocha, Postman
- **Security:** CEH v9; TLS/PKI hardening, audit-grade logging, prompt-injection defence

<h3 align="left">Connect with me:</h3>
<p align="left">
<a href="https://linkedin.com/in/saivenukiran" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="saivenukiran" height="30" width="40" /></a>
<a href="https://www.hackerrank.com/saivenukiran" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/hackerrank.svg" alt="saivenukiran" height="30" width="40" /></a>
</p>

<h3 align="left">Languages and Tools:</h3>
<p align="left">
<a href="https://www.rust-lang.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/rust/rust-original.svg" alt="rust" width="40" height="40"/> </a>
<a href="https://www.w3schools.com/cpp/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/cplusplus/cplusplus-original.svg" alt="cplusplus" width="40" height="40"/> </a>
<a href="https://www.python.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="python" width="40" height="40"/> </a>
<a href="https://pytorch.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pytorch/pytorch-original.svg" alt="pytorch" width="40" height="40"/> </a>
<a href="https://developer.nvidia.com/cuda-toolkit" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nvidia/nvidia-original.svg" alt="cuda" width="40" height="40"/> </a>
<a href="https://www.typescriptlang.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="typescript" width="40" height="40"/> </a>
<a href="https://www.w3schools.com/cs/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/csharp/csharp-original.svg" alt="csharp" width="40" height="40"/> </a>
<a href="https://fastapi.tiangolo.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/fastapi/fastapi-original.svg" alt="fastapi" width="40" height="40"/> </a>
<a href="https://reactjs.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="react" width="40" height="40"/> </a>
<a href="https://www.postgresql.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" alt="postgresql" width="40" height="40"/> </a>
<a href="https://redis.io" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original.svg" alt="redis" width="40" height="40"/> </a>
<a href="https://aws.amazon.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" alt="aws" width="40" height="40"/> </a>
<a href="https://azure.microsoft.com/en-in/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/microsoft_azure/microsoft_azure-icon.svg" alt="azure" width="40" height="40"/> </a>
<a href="https://cloud.google.com" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/google_cloud/google_cloud-icon.svg" alt="gcp" width="40" height="40"/> </a>
<a href="https://www.docker.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="docker" width="40" height="40"/> </a>
<a href="https://kubernetes.io" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/kubernetes/kubernetes-icon.svg" alt="kubernetes" width="40" height="40"/> </a>
<a href="https://www.jenkins.io" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/jenkins/jenkins-icon.svg" alt="jenkins" width="40" height="40"/> </a>
<a href="https://prometheus.io" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/prometheus/prometheus-original.svg" alt="prometheus" width="40" height="40"/> </a>
<a href="https://grafana.com" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/grafana/grafana-icon.svg" alt="grafana" width="40" height="40"/> </a>
<a href="https://www.linux.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" alt="linux" width="40" height="40"/> </a>
<a href="https://git-scm.com/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="git" width="40" height="40"/> </a>
</p>

<p><img align="left" src="https://github-readme-stats.vercel.app/api/top-langs?username=saivenukiran&locale=en&layout=compact&langs_count=8&size_weight=0.5&count_weight=0.5" alt="saivenukiran top languages" /></p>

<p>&nbsp;<img align="center" src="https://github-readme-stats.vercel.app/api?username=saivenukiran&show_icons=true&rank_icon=github&include_all_commits=true&count_private=true&locale=en" alt="saivenukiran github stats" /></p>

<p><img align="center" src="https://streak-stats.demolab.com?user=saivenukiran" alt="saivenukiran streak stats" /></p>
