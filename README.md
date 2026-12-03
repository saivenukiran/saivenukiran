<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=1000&color=0E75B6&center=true&vCenter=true&width=760&lines=Hi%2C+I'm+Sai+Venu+Kiran+Bolla;AI+Engineer+%7C+LLM+Inference+(Rust+%2F+CUDA);Agents+that+act+on+real+systems+(MCP%2C+evals%2C+guardrails);Pretraining+and+fine-tuning+on+one+GPU;8%2B+years+shipping+production+software" alt="Typing header" />

**AI Engineer · LLM inference · Agentic systems · Model training · 8+ years in production software**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/saivenukiran/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:saivenukiran@gmail.com)
[![HackerRank](https://img.shields.io/badge/HackerRank-2EC866?style=for-the-badge&logo=hackerrank&logoColor=white)](https://www.hackerrank.com/saivenukiran)
![Location](https://img.shields.io/badge/Based_in-Vijayawada%2C_India-0e75b6?style=for-the-badge)
![Open to](https://img.shields.io/badge/Open_to-AI_infra_%26_agent_roles-2ea44f?style=for-the-badge)

<img src="https://komarev.com/ghpvc/?username=saivenukiran&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" />

</div>

---

## 👋 About me

- 🔭 **Now:** Software Engineer at **Glidewell Dental**, building and running services on AWS and Kubernetes, on regulated healthcare data.
- 🚀 **Outside work:** I build the layers underneath AI products: an LLM inference engine, agent runtimes, model training and AI-driven testing.
- 🧭 **Before:** Technical Lead at **Alcatel-Lucent Enterprise**. I led a production team and worked directly with customers on deployments and incidents.
- 🔬 **How I work:** measure first, find the real bottleneck, then optimise. I report what did not work as plainly as what did.
- 💬 **Ask me about:** KV cache and batching, quantization, agent evals and guardrails, MCP, training on a single consumer GPU.
- 🎯 **Looking for:** senior or founding engineer roles in AI agents, LLM inference or ML infrastructure.
- 🌍 **Relocation:** open to Switzerland, the EU, the UK and the UAE.
- 🎥 **Demos:** my project repositories are private. I am happy to give a live demo of any of them.
- 📫 **Reach me:** saivenukiran@gmail.com or [LinkedIn](https://www.linkedin.com/in/saivenukiran/)

---

## 🤖 What I have built (2026)

Counts are commits on each repository's main branch, as of November 2026: **6,079 commits** across these eight private repositories.

| | What it is | Highlights | Demo |
|---|---|---|---|
| 🧠 | **LLM and vision-language inference engine** <br> Rust, CUDA/C++ · 4,490 commits | One binary with an OpenAI-compatible API, a web UI and a Windows desktop app. Paged KV cache, continuous batching, CUDA graphs, prefix caching, speculative decoding, grammar-constrained output, GGUF, AWQ, FP8 and NVFP4 weights. Median decode ratio against llama.cpp across 50 models on an RTX 5070 Ti: 0.96 at 1 stream, 1.09 at 8. Parity with vLLM up to 16 concurrent requests on an H100, still behind at 64 and above. About 7,000 tests. | On request |
| 🏋️ | **Pretraining and a training studio** <br> Python, PyTorch · 606 commits | Pretrained a 503M-parameter decoder from scratch on 1.0B tokens on one consumer GPU, 2.2x faster with MXFP8 and torch.compile. Found and fixed a loss divergence caused by resume restoring the wrong learning rate. Encrypted, MCP-first pipeline from dataset to training, a two-stage eval that refuses regressions, quantization and serving. 1,800+ tests. | On request |
| 🛡️ | **Agent SDK for agents that act on real systems** <br> Python · 53 commits | Tool calling, MCP, OpenAI and Anthropic providers with fallback, checkpointed resumable runs, built-in evals. Tool output is sanitised before the model sees it, writes are refused when they cite IDs no earlier read returned, and human approval pauses any side effect. Compared feature by feature against six open-source frameworks. | On request |
| 🧪 | **AI-driven UI test automation** <br> Rust, TypeScript · 402 commits | Crawls a web app, writes a test suite, runs it in a real browser and heals selectors when the page changes. One binary, a desktop app, an MCP server so AI agents can drive it, and clients for TypeScript, Python, Java and .NET. | On request |
| 🔐 | **Security-response governance layer** <br> Rust · 218 commits | Correlates alerts from existing SIEM and EDR tools and decides the next step deterministically, with the model kept out of the decisions that matter. Every containment passes five gates, names a human and is written to a hash-chained audit log. 1,254 tests run against live Splunk, Elasticsearch, Keycloak and TimescaleDB. | On request |
| 📈 | **ML equity-research product** <br> Python, FastAPI, TimescaleDB, React · 263 commits | Daily predictions graded against the real outcome, with XGBoost models and a React/TypeScript front end. | On request |
| 🗣️ | **On-device speech recognition** <br> Python, PyTorch, Rust | A Telugu and English recogniser small enough to run on a phone. Recent work: robustness to echo, noise and crosstalk; better recognition of English words inside Telugu speech; a compact language-model decoder in the Rust runtime with a lossless compressed format; and an export that is checked against the shipped runtime clip by clip. Errors are broken down by script, district and gender, and every number is tuned on dev data and read once on test data. | On request |
| 🔊 | **Telugu voice and live voice loop** <br> Python, PyTorch | A text-to-speech voice for Telugu, trained and compared in blind listening tests against alternatives, with a quality gate and a round-trip check that scores the voice by transcribing it back. On top of it, a live talk loop: push-to-talk microphone, a reply written in character, and the voice kept loaded so it answers without a cold start. English words, abbreviations and numbers are rewritten into Telugu script before speaking, and characters avoid guessing the speaker's gender. | On request |
| ⚙️ | **Training-run reliability** <br> Python, PowerShell | Pre-run readiness gate, data registry with content hashes, provenance rule for every dataset, checkpoint writing that survives a power cut, and a launcher that resumes interrupted runs by itself. | On request |
| 🩺 | **[kaabil](https://github.com/saivenukiran/kaabil)** (public) <br> 30 commits | A voice-first medicine reminder and safety companion, built for the Scaler × Wispr "Build Out Loud" hackathon. | [Repo](https://github.com/saivenukiran/kaabil) |

---

## 🤝 Open-source contributions

- **vLLM** [#64516](https://github.com/vllm-project/vllm/pull/64516): keep `current_stream()` in sync with `torch.accelerator.set_stream`
- **SGLang** [#47284](https://github.com/sgl-project/sglang/pull/47284): JIT uses the ninja package's binary when ninja is not on PATH

---

## 🧰 Toolbelt

<p align="center">
<img src="https://skillicons.dev/icons?i=rust,cpp,py,pytorch,ts,js,cs,nodejs,fastapi,react,tauri,postgres,redis,bash&perline=14" alt="Languages and frameworks" /><br>
<img src="https://skillicons.dev/icons?i=aws,azure,gcp,docker,kubernetes,jenkins,gitlab,prometheus,grafana,linux,git&perline=14" alt="Cloud and DevOps" />
</p>

- **AI and LLM engineering:** inference and serving (KV cache, batching, quantization, CUDA kernels), pretraining and fine-tuning (QLoRA, DPO, GRPO), agents and MCP, evals, RAG
- **Observability:** Prometheus, Grafana, OpenTelemetry
- **Testing and automation:** Chrome DevTools Protocol, WebDriver BiDi, Selenium, Jest, Mocha, Postman
- **Security:** CEH v9, TLS and PKI hardening, audit-grade logging, prompt-injection defence
- **Certifications:** AWS Certified Developer (Associate)

---

## 📊 GitHub activity

<p align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=saivenukiran&show_icons=true&rank_icon=github&include_all_commits=true&count_private=true&locale=en" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs?username=saivenukiran&locale=en&layout=compact&langs_count=8&size_weight=0.5&count_weight=0.5" alt="Top languages" />
</p>
<p align="center">
<img src="https://streak-stats.demolab.com?user=saivenukiran&hide_border=true" alt="Streak stats" />
</p>
<p align="center">
<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=saivenukiran&bg_color=0d1117&color=0e75b6&line=0e75b6&point=ffffff&area=true&hide_border=true" alt="Contribution graph" />
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0e75b6&height=90&section=footer" alt="" />

<p align="center"><i>Measure first. Ship what is proven.</i></p>
