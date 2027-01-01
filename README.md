<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img src="assets/banner-light.svg" alt="Nazmus Sakib, Machine Learning and AI Engineering" width="100%" />
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/nazmussakib247/"><img src="assets/icon-linkedin.svg" alt="LinkedIn" width="72" /></a>
  <a href="mailto:nazmussakib.cse.nubt@gmail.com"><img src="assets/icon-gmail.svg" alt="Email" width="72" /></a>
  <a href="https://medium.com/@nazmussakib.cse.nubt"><img src="assets/icon-medium.svg" alt="Medium" width="72" /></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Nazmussakib247&label=Profile+Views&color=7C3AED&style=for-the-badge" alt="Profile views" />
</p>

Final-year CSE student at **NUBT Khulna**, Bangladesh. I build ML and LLM systems that have to show their evidence before anyone trusts them.

| Now | Open to |
| --- | --- |
| Final semester of B.Sc. CSE, building Bangla-first AI tools | Machine Learning / AI Engineer roles, remote or in Bangladesh |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-what-i-build-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/h-what-i-build-light.svg" />
  <img src="assets/h-what-i-build-light.svg" alt="What I build" width="600" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pillars-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/pillars-light.svg" />
  <img src="assets/pillars-light.svg" alt="LLM systems with proof (Meeting Intelligence, TracePilot, QueryMind); AI security (Prohori, Porokh, Tadanto, Pahara); Bangla language AI (Bangla Document AI, Shotorko, Small Model Serving)" width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-flagship-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/h-flagship-light.svg" />
  <img src="assets/h-flagship-light.svg" alt="Flagship project: Prohori, an LLM firewall" width="600" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/prohori-flow-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/prohori-flow-light.svg" />
  <img src="assets/prohori-flow-light.svg" alt="Prohori pipeline: input, normalizer, 30 rules, classifier, then a policy that allows, sanitizes or blocks; private data is masked and raw prompts are never stored" width="100%" />
</picture>

**Prohori** (প্রহরী, "guard") sits in front of an LLM app and checks prompts, RAG documents and answers for prompt injection and private data, in English, Bangla and Banglish. Attacks hidden in base64, hex or invisible Unicode are decoded first, also when they are nested, so a rewritten attack still meets the rules.

<sub><code>Python</code> <code>FastAPI</code> <code>scikit-learn</code> <code>SQLAlchemy</code> <code>PostgreSQL</code></sub>

<a href="https://github.com/Nazmussakib247/prohori"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-selected-work-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/h-selected-work-light.svg" />
  <img src="assets/h-selected-work-light.svg" alt="Selected work" width="600" />
</picture>

<a href="https://github.com/Nazmussakib247/bangla-document-ai"><img src="assets/bangla-document-ai-thumbnail.jpg" alt="Bangla Document AI reading a khatian" width="100%" /></a>

<img src="assets/tag-bangla-ai.svg" alt="bangla ai" height="22" /> <img src="assets/tag-ocr.svg" alt="ocr" height="22" />

### Bangla Document AI

**Problem.** Scanned Bangla land records (khatian) and forms have to be read and typed in by hand.

**Approach.** OpenCV clean-up that keeps the Bangla headline, Tesseract Bangla OCR, fuzzy field matching, and sum checks that repair a single misread digit.

**Result.** <b>97.0%</b> field-level accuracy on 200 held-out synthetic pages, about 3.5 seconds a page on one CPU core.

<sub><code>OpenCV</code> <code>Tesseract</code> <code>FastAPI</code> <code>Gradio</code> <code>Docker</code></sub>

<a href="https://github.com/Nazmussakib247/bangla-document-ai"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<br />

<a href="https://youtu.be/3Z-TcYefPOo"><img src="assets/meeting-intelligence-thumbnail.jpg" alt="Meeting Intelligence demo video" width="100%" /></a>

<img src="assets/tag-speech.svg" alt="speech" height="22" /> <img src="assets/tag-llm-proof.svg" alt="llm proof" height="22" />

### Meeting Intelligence

**Problem.** After a meeting someone has to find who promised what, and an LLM given a long transcript can miss or invent tasks.

**Approach.** Speakers are separated, a speech model is picked per language, and the LLM must quote the words behind each task. Code looks for that quote in the transcript.

**Result.** Bangla or English audio becomes a transcript, summary, decisions and tasks. Every item plays back its moment; items nobody said are dropped.

<sub><code>FastAPI</code> <code>sherpa-onnx</code> <code>Silero VAD</code> <code>Streamlit</code></sub>

<a href="https://github.com/Nazmussakib247/meeting-intelligence"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a> <a href="https://youtu.be/3Z-TcYefPOo"><img src="https://img.shields.io/badge/Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Video" /></a>

<br />

<a href="https://youtu.be/KGtvttCpAW8"><img src="assets/tracepilot-thumbnail.jpg" alt="TracePilot demo video" width="100%" /></a>

<img src="assets/tag-llm-proof.svg" alt="llm proof" height="22" /> <img src="assets/tag-sre.svg" alt="sre" height="22" />

### TracePilot

**Problem.** An AI that investigates an outage can name a root cause it cannot prove.

**Approach.** Every claim has to quote the logs, metrics, code or database, and a checker rejects any claim without real evidence.

**Result.** Tested on a demo shop that breaks in ten known ways.

<sub><code>FastAPI</code> <code>PostgreSQL</code> <code>Redis</code> <code>Docker</code></sub>

<a href="https://github.com/Nazmussakib247/tracepilot"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a> <a href="https://youtu.be/KGtvttCpAW8"><img src="https://img.shields.io/badge/Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Video" /></a>

<br />

<a href="https://youtu.be/zr3xsmYQeAI"><img src="https://raw.githubusercontent.com/Nazmussakib247/kormi/main/docs/thumbnail.jpg?v=4" alt="Kormi demo video" width="100%" /></a>

<img src="assets/tag-agents.svg" alt="agents" height="22" />

### Kormi

**Problem.** Can a whole IT company be run by AI agents, with nobody checking their work but other agents?

**Approach.** 54 agents across 14 departments choose their own tools, review each other and approve the work themselves. Works with Gemini and other LLM APIs.

**Result.** A running company of agents, shown end to end in the walkthrough video.

<sub><code>Python</code> <code>Multi-agent</code> <code>LLM APIs</code></sub>

<a href="https://github.com/Nazmussakib247/kormi"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a> <a href="https://youtu.be/zr3xsmYQeAI"><img src="https://img.shields.io/badge/Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Video" /></a>

<br />

<a href="https://youtu.be/de69hJjNHRM"><img src="assets/querymind-thumbnail.jpg" alt="QueryMind demo video" width="100%" /></a>

<img src="assets/tag-llm-proof.svg" alt="llm proof" height="22" /> <img src="assets/tag-data.svg" alt="data" height="22" />

### QueryMind

**Problem.** People who do not write SQL still need answers from their database, and SQL written by an LLM can be unsafe.

**Approach.** An agent writes the query, and a separate gateway checks every query and runs it read-only.

**Result.** A plain-language question returns a chart, a short explanation and the exact query behind it.

<sub><code>Next.js</code> <code>FastAPI</code> <code>LangGraph</code> <code>PostgreSQL</code></sub>

<a href="https://github.com/Nazmussakib247/querymind"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a> <a href="https://youtu.be/de69hJjNHRM"><img src="https://img.shields.io/badge/Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Video" /></a>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-more-projects-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/h-more-projects-light.svg" />
  <img src="assets/h-more-projects-light.svg" alt="More projects" width="600" />
</picture>

<p>
  <a href="#ai-security"><img src="https://img.shields.io/badge/AI%20security%20%C2%B7%204-C2410C?style=for-the-badge" alt="AI security" /></a>
  <a href="#llms-and-serving"><img src="https://img.shields.io/badge/LLMs%20and%20serving%20%C2%B7%204-6D28D9?style=for-the-badge" alt="LLMs and serving" /></a>
  <a href="#data-science"><img src="https://img.shields.io/badge/Data%20science%20%C2%B7%204-1D4ED8?style=for-the-badge" alt="Data science" /></a>
  <a href="#products"><img src="https://img.shields.io/badge/Products%20%C2%B7%204-0F766E?style=for-the-badge" alt="Products" /></a>
</p>

<a id="ai-security"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-g-security-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/h-g-security-light.svg" />
  <img src="assets/h-g-security-light.svg" alt="AI security, 4 projects" width="600" />
</picture>

<a href="https://github.com/Nazmussakib247/porokh"><img src="assets/porokh-thumbnail.jpg" alt="Porokh" width="100%" /></a>

<img src="assets/tag-security.svg" alt="AI security" height="22" />

#### Porokh

Security review for Python pull requests. An LLM can only drop an alert when the code proves the value is safe; 24 kinds of rules.

<a href="https://github.com/Nazmussakib247/porokh"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<br />

<a href="https://github.com/Nazmussakib247/tadanto"><img src="assets/tadanto-thumbnail.jpg" alt="Tadanto" width="100%" /></a>

<img src="assets/tag-security.svg" alt="AI security" height="22" />

#### Tadanto

Reads Linux and web server logs, links attack steps into incidents and writes a report where every sentence points to real log lines.

<a href="https://github.com/Nazmussakib247/tadanto"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<br />

<a href="https://github.com/Nazmussakib247/pahara"><img src="assets/pahara-thumbnail.jpg" alt="Pahara" width="100%" /></a>

<img src="assets/tag-security.svg" alt="AI security" height="22" />

#### Pahara

Flow-based intrusion detection for port scans, password guessing and floods. Checked on 693 public captures.

<a href="https://github.com/Nazmussakib247/pahara"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<br />

<a href="https://github.com/Nazmussakib247/shotorko"><img src="assets/shotorko-thumbnail.jpg" alt="Shotorko" width="100%" /></a>

<img src="assets/tag-security.svg" alt="AI security" height="22" /> <img src="assets/tag-bangla-ai.svg" alt="Bangla AI" height="22" />

#### Shotorko

Scam SMS detector for Bangla, Banglish and English that explains why. False alarms on real bank and office SMS cut from 6.6% to 0.9%.

<a href="https://github.com/Nazmussakib247/shotorko"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<br />


<a id="llms-and-serving"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-g-llm-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/h-g-llm-light.svg" />
  <img src="assets/h-g-llm-light.svg" alt="LLMs and serving, 4 projects" width="600" />
</picture>

<a href="https://github.com/Nazmussakib247/small-model-serving"><img src="assets/small-model-serving-thumbnail.jpg" alt="Small Model Serving" width="100%" /></a>

<img src="assets/tag-llm-serving.svg" alt="LLMs, speech and model serving" height="22" /> <img src="assets/tag-mlops.svg" alt="MLOps" height="22" />

#### Small Model Serving

CPU serving for a fine-tuned 1.5B Bangla summarizer: GGUF quantization, a batching gateway, Prometheus metrics and drift alerts.

<a href="https://github.com/Nazmussakib247/small-model-serving"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<br />

<a href="https://github.com/Nazmussakib247/bangla-news-summarizer"><img src="assets/bangla-news-summarizer-thumbnail.jpg" alt="Bangla News Summarizer" width="100%" /></a>

<img src="assets/tag-llm-serving.svg" alt="LLMs, speech and model serving" height="22" /> <img src="assets/tag-bangla-ai.svg" alt="Bangla AI" height="22" />

#### Bangla News Summarizer

Qwen2.5-1.5B fine-tuned with LoRA on XL-Sum Bengali.

<a href="https://github.com/Nazmussakib247/bangla-news-summarizer"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<br />

<a href="https://youtu.be/wcXI95H9_io"><img src="assets/voice-agents-thumbnail.jpg" alt="Voice Agents" width="100%" /></a>

<img src="assets/tag-llm-serving.svg" alt="LLMs, speech and model serving" height="22" /> <img src="assets/tag-speech.svg" alt="Speech" height="22" />

#### Voice Agents

Phone agents that book appointments, take complaints and answer questions in Bangla and English.

<a href="https://github.com/Nazmussakib247/voice-agents"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a> <a href="https://youtu.be/wcXI95H9_io"><img src="https://img.shields.io/badge/Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Video" /></a>

<br />

<a href="https://youtu.be/kjgRAVYHvAc"><img src="assets/newsbot-thumbnail.jpg" alt="Newsbot" width="100%" /></a>

<img src="assets/tag-llm-serving.svg" alt="LLMs, speech and model serving" height="22" />

#### Newsbot

Waits until two news channels carry the same story, then turns it into a fact-checked photocard.

<a href="https://github.com/Nazmussakib247/newsbot"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a> <a href="https://youtu.be/kjgRAVYHvAc"><img src="https://img.shields.io/badge/Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Video" /></a>

<br />


<a id="data-science"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-g-data-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/h-g-data-light.svg" />
  <img src="assets/h-g-data-light.svg" alt="Data science, 4 projects" width="600" />
</picture>

<a href="https://github.com/Nazmussakib247/dengue-early-warning"><img src="assets/dengue-early-warning-thumbnail.jpg" alt="Dengue early warning" width="100%" /></a>

<img src="assets/tag-data.svg" alt="Data science" height="22" />

#### Dengue early warning

Weekly dengue forecasts for the 8 divisions of Bangladesh. Raised an alert 2 to 4 weeks before all 9 outbreak crossings in the test period.

<a href="https://github.com/Nazmussakib247/dengue-early-warning"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<br />

<a href="https://github.com/Nazmussakib247/bazar-buy-or-wait"><img src="assets/bazar-buy-or-wait-thumbnail.jpg" alt="Buy now or wait?" width="100%" /></a>

<img src="assets/tag-data.svg" alt="Data science" height="22" />

#### Buy now or wait?

Tests stocking-up habits on 346 weeks of Dhaka food prices. None beat buying every week.

<a href="https://github.com/Nazmussakib247/bazar-buy-or-wait"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<br />

<a href="https://youtu.be/k3ayjuwGhIk"><img src="assets/audio-dna-explorer-thumbnail.jpg" alt="Audio DNA Explorer" width="100%" /></a>

<img src="assets/tag-data.svg" alt="Data science" height="22" />

#### Audio DNA Explorer

Dashboard on how 666,629 Spotify songs sound and how that changed from 2010 to 2023.

<a href="https://github.com/Nazmussakib247/audio-dna-explorer"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a> <a href="https://youtu.be/k3ayjuwGhIk"><img src="https://img.shields.io/badge/Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Video" /></a>

<br />

<a href="https://youtu.be/m3TmWSGA0i0"><img src="assets/olist-retention-thumbnail.jpg" alt="Olist Retention Analytics" width="100%" /></a>

<img src="assets/tag-data.svg" alt="Data science" height="22" />

#### Olist Retention Analytics

Cohort, RFM and delivery analysis of about 100,000 marketplace orders, with SQL and Streamlit.

<a href="https://github.com/Nazmussakib247/olist-retention-analytics"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a> <a href="https://youtu.be/m3TmWSGA0i0"><img src="https://img.shields.io/badge/Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Video" /></a>

<br />


<a id="products"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-g-product-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/h-g-product-light.svg" />
  <img src="assets/h-g-product-light.svg" alt="Products, 4 projects" width="600" />
</picture>

<a href="https://youtu.be/T7yXd4DWymg"><img src="assets/omni-omr-thumbnail.jpg" alt="Omni OMR" width="100%" /></a>

<img src="assets/tag-product.svg" alt="Products" height="22" /> <img src="assets/tag-vision.svg" alt="Computer vision" height="22" />

#### Omni OMR

Marks MCQ answer sheets from a phone photo, no OMR machine needed.

<a href="https://github.com/Nazmussakib247/omni-omr"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a> <a href="https://youtu.be/T7yXd4DWymg"><img src="https://img.shields.io/badge/Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Video" /></a>

<br />

<a href="https://youtu.be/TBFQYx9wN14"><img src="assets/nexora-thumbnail.jpg" alt="Nexora" width="100%" /></a>

<img src="assets/tag-product.svg" alt="Products" height="22" />

#### Nexora

Billing and management for internet service providers in Bangladesh, with bKash and Nagad payments.

<a href="https://github.com/Nazmussakib247/nexora"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a> <a href="https://youtu.be/TBFQYx9wN14"><img src="https://img.shields.io/badge/Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Video" /></a>

<br />

<a href="https://youtu.be/VXz9r8ys9jY"><img src="assets/enterprise-nexus-thumbnail.jpg" alt="Enterprise NeXus" width="100%" /></a>

<img src="assets/tag-product.svg" alt="Products" height="22" /> <img src="assets/tag-agents.svg" alt="AI agents" height="22" />

#### Enterprise NeXus

Six AI agents for HR, finance, support, analytics, security and briefings in one dashboard.

<a href="https://enterprise-nexus-delta.vercel.app"><img src="https://img.shields.io/badge/Live%20Demo-0F766E?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo" /></a> <a href="https://github.com/Nazmussakib247/CSE4204-8B-T04-Enterprise-Nexus-Multi-Agent-AI-Business-Automation-OS-with-Security-Intelligence"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a> <a href="https://youtu.be/VXz9r8ys9jY"><img src="https://img.shields.io/badge/Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Video" /></a>

<br />

<a href="https://youtu.be/xirDd5RVkMg"><img src="assets/teletalk-autofiller-thumbnail.jpg" alt="TeletalkAutoFiller" width="100%" /></a>

<img src="assets/tag-product.svg" alt="Products" height="22" />

#### TeletalkAutoFiller

Chrome extension that fills a 50+ field government job form in one click.

<a href="https://nazmussakib247.github.io/teletalk-autofiller/"><img src="https://img.shields.io/badge/Download-1A7F37?style=for-the-badge" alt="Download" /></a> <a href="https://github.com/Nazmussakib247/teletalk-autofiller"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a> <a href="https://youtu.be/xirDd5RVkMg"><img src="https://img.shields.io/badge/Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Video" /></a>

<br />


<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-experience-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/h-experience-light.svg" />
  <img src="assets/h-experience-light.svg" alt="Experience" width="600" />
</picture>

| Role | Where | When |
| --- | --- | --- |
| Machine Learning Engineering Intern | FlyRank AI | Jul 2026 to Oct 2026 |
| ML Engineer Intern (remote) | YuvaIntern | Sep 2026 to Nov 2026 |
| B.Sc. in Computer Science and Engineering, final semester | NUBT Khulna | Now |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-tools-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/h-tools-light.svg" />
  <img src="assets/h-tools-light.svg" alt="Tools" width="600" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/stack-light.svg" />
  <img src="assets/stack-light.svg" alt="Python, SQL, TypeScript, C++; scikit-learn, LightGBM, pandas, Polars, NumPy, statsmodels; Hugging Face, LoRA, llama.cpp, LangGraph, RAG; OpenCV, Tesseract, sherpa-onnx; FastAPI, Django, SQLAlchemy, PostgreSQL, Redis; Docker, GitHub Actions, Prometheus, Grafana; Streamlit, Gradio, Next.js" width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-activity-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/h-activity-light.svg" />
  <img src="assets/h-activity-light.svg" alt="On GitHub" width="600" />
</picture>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Nazmussakib247&amp;show_icons=true&amp;hide_border=true&amp;count_private=true&amp;include_all_commits=true&amp;bg_color=0b1220&amp;title_color=2dd4bf&amp;icon_color=60a5fa&amp;text_color=c9d1d9" /><img src="https://github-readme-stats.vercel.app/api?username=Nazmussakib247&amp;show_icons=true&amp;hide_border=true&amp;count_private=true&amp;include_all_commits=true&amp;bg_color=ffffff&amp;title_color=0f766e&amp;icon_color=1d4ed8&amp;text_color=24292f" alt="GitHub stats" width="49%" /></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Nazmussakib247&amp;layout=compact&amp;langs_count=8&amp;hide_border=true&amp;bg_color=0b1220&amp;title_color=2dd4bf&amp;text_color=c9d1d9" /><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Nazmussakib247&amp;layout=compact&amp;langs_count=8&amp;hide_border=true&amp;bg_color=ffffff&amp;title_color=0f766e&amp;text_color=24292f" alt="Top languages" width="49%" /></picture>
</p>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=Nazmussakib247&amp;hide_border=true&amp;background=0b1220&amp;ring=2dd4bf&amp;fire=60a5fa&amp;currStreakLabel=2dd4bf&amp;sideLabels=c9d1d9&amp;currStreakNum=e6edf3&amp;sideNums=e6edf3&amp;dates=9fb0c8" /><img src="https://streak-stats.demolab.com?user=Nazmussakib247&amp;hide_border=true&amp;background=ffffff&amp;ring=0f766e&amp;fire=1d4ed8&amp;currStreakLabel=0f766e&amp;sideLabels=24292f&amp;currStreakNum=0b1220&amp;sideNums=0b1220&amp;dates=475569" alt="Contribution streak" width="98%" /></picture>
</p>

<p align="center"><sub>Reach me on <a href="https://www.linkedin.com/in/nazmussakib247/">LinkedIn</a> or at <a href="mailto:nazmussakib.cse.nubt@gmail.com">nazmussakib.cse.nubt@gmail.com</a>.</sub></p>
