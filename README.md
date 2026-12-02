<div align="center">

<!-- Dynamic Typing SVG Header -->
<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=61DAFB&center=true&vCenter=true&width=750&lines=Hi+there,+I'm+Afnan+Mojumder+%F0%9F%91%8B;Systems+Software+%C2%B7+Compilers+%C2%B7+Applied+AI;CS+Undergrad+%40+BRAC+University;Upstream+Open+Source+Contributor+(Rust,+C%2B%2B,+Python)" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <strong>Systems Engineering • Low-Level Runtimes • Applied AI & Mobile Architecture</strong>
</p>

<!-- Social Connect Badges -->
<p align="center">
  <a href="https://www.linkedin.com/in/afnan-mojumder/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:afnan.mojumder@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/afnan-mojumder">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <img src="https://img.shields.io/badge/Location-Dhaka%2C%20Bangladesh-008080?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location" />
</p>

<!-- Terminal Profile Card -->
<p align="center">
  <img src="./info-card.svg" alt="Terminal Profile Card" width="520" />
</p>

---

</div>

### 🚀 About Me

- 🎓 **Education:** Pursuing B.Sc. in Computer Science & Engineering at **BRAC University** (Dhaka, Bangladesh • Expected May 2027)
- ⚙️ **Systems & Infrastructure:** Deep focus on low-level performance, Linux syscalls & internals, compilers, graphics pipelines (Vulkan, SPIR-V), and asynchronous runtime design (Rust, C/C++)
- 🤖 **Applied AI & Agentic Systems:** Developing multi-agent architectures, on-device SLMs (`Gemma`, `EmbeddingGemma`, `Qwen`), RAG pipelines, explainable AI (SHAP/LIME), and LLM gateway tooling (`LiteLLM`, `TRL`, `llama.cpp`)
- 📱 **Mobile & Modern Web:** Architecting offline-first mobile systems in **Flutter/Dart** (Riverpod, Isar) and high-throughput web platforms (**Next.js 16**, **React 19**, **FastAPI**, **TypeScript**)
- 🌐 **Upstream Open Source:** Prolific contributor to critical systems software, reverse proxies, eBPF libraries, and translation layers

---

### 🌐 Upstream Open Source Contributions

**10 merged upstream PRs** so far, plus active PRs across Rust, C/C++ and Python infrastructure:

| Repository | Tech Stack | Contribution Highlight | Status |
| :--- | :--- | :--- | :--- |
| **[vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton) / [dxil-spirv](https://github.com/HansKristian-Work/dxil-spirv)** | `C` `C++` | Direct3D 12 → Vulkan (Proton): memory-type fallback on allocation failure, cheaper swapchain presents, ARC Raiders wave32 workaround, tiling-fallback format properties; DXIL → SPIR-V compiler crash fixes and `IsHelperLane` constant folding. | ✅ **8 merged** |
| **[BerriAI/litellm](https://github.com/BerriAI/litellm)** | `Python` | Co-authored [#49474](https://github.com/BerriAI/litellm/pull/49474): bearer-auth forwarding across Agent-to-Agent (A2A) hops. | ✅ Merged |
| **[NeuroTechX/moabb](https://github.com/NeuroTechX/moabb)** | `Python` | Normalised `DataStructureMetadata.n_trials` to per-subject counts in the BCI benchmark suite. | ✅ Merged |
| **[cloudflare/pingora](https://github.com/cloudflare/pingora)** | `Rust` | Dynamic `max_retries`, async `retry_backoff` hook and per-session attempt tracking for Cloudflare's proxy framework. | 🔄 Open |
| **[openai/tiktoken](https://github.com/openai/tiktoken)** | `Rust` `Python` | Fixed BPE skipping valid merges whose rank is `u32::MAX`. | 🔄 Open |
| **[pola-rs/polars](https://github.com/pola-rs/polars)** | `Rust` `Python` | Materialise chained `GroupBy.having` predicates as a tuple. | 🔄 Open |
| **[uutils/coreutils](https://github.com/uutils/coreutils)** | `Rust` | GNU-parity error diagnostics for `mv` cross-device fallbacks (+20.6% on the `mv_force_overwrite` CodSpeed benchmark). | 🔄 Open |
| **[falcosecurity/libs](https://github.com/falcosecurity/libs)** | `C++` | Preserve the L4 protocol when an IPv6 socket connects to an IPv4-mapped address. | 🔄 Open |
| **[aya-rs/aya](https://github.com/aya-rs/aya)** | `Rust` | Expose eBPF program section names across all program types. | 🔄 Open |
| **[llama.cpp](https://github.com/ggml-org/llama.cpp) · [LlamaFactory](https://github.com/hiyouga/LlamaFactory) · [distilabel](https://github.com/argilla-io/distilabel)** | `C++` `Python` | Build fix for `std::setw`, RGBA-to-RGB image conversion fix, Genstruct chat template for local LLMs. | 🔄 Open |

---

### 💼 Featured Projects

| Project | Description | Tech Stack |
| :--- | :--- | :--- |
| **[DriveClub Native](https://github.com/afnan-mojumder/DriveClub-Linux)** ⭐ | Native Linux port of a PS4 racing game: ELF loader running x86-64 code on the host, HLE of 57 system libraries, GCN → SPIR-V shader recompilation on Vulkan, artifact-free rendering at a steady 60 FPS. | `C++` `Vulkan 1.3` `SPIR-V` `SDL3` |
| **[DistillEd](https://github.com/Nishmam12/DistillEd)** | Offline-first Android notebook and AI study app: Excalidraw-style canvas, shape recognition, palm rejection, and on-device Gemma/EmbeddingGemma for semantic search, RAG and transcription. **1,380+ tests.** | `Flutter` `Dart` `Riverpod` `Gemma` `ML Kit` |
| **[Budget Kernel](https://github.com/Nishmam12/Fintech-Comp)** | *2026 Shenzhen FinTechathon.* A safe wallet for AI agents: a deterministic kernel authorises every spend against delegated grants, limits, expiry and revocation chains; settlement anchored on Base Sepolia. | `Python` `FastAPI` `PostgreSQL` `Next.js` |
| **[Dhaka Bike Rider](https://github.com/afnan-mojumder/Uthao)** | Browser-based 3D motorcycle ride-hailing life-sim set in a Dhaka-inspired city; runs on desktop and Android Chrome. Built by a two-person team, each working with an AI coding agent. | `TypeScript` `Three.js` `Rapier` |
| **DocFlow** | Free, local-first document platform with 22 tools: PDF/Office/image conversion, OCR, and key-free table and entity extraction, running in the browser via WebAssembly. | `Next.js` `React` `TypeScript` `FastAPI` |
| **Social Scrape** | Desktop app that turns social-media links into a searchable local library with tags, notes, collections and export. Everything stays in SQLite on your machine. | `Tauri` `Python` `FastAPI` `SQLite` `Next.js` |
| **[The Committee](https://github.com/sharzilnfz/QuantAgent)** | Multi-agent paper-trading system with point-in-time data discipline (`TemporalGuard`), deterministic offline replay under a 3-second SLA, and a fractional-Kelly allocator. | `TypeScript` `Python` `Alpaca API` |
| **Explainable AI for IIoT Anomaly Detection** | Reproducible Edge-IIoTset study of deep anomaly detectors with KernelSHAP/LIME evaluation, plus SLM (Qwen2.5) incident-triage narratives grounded in SHAP attributions. | `PyTorch` `SHAP` `LIME` `Qwen2.5` |
| **[Wayfarer](https://github.com/Nishmam12/matha-noshto-game)** | Exploration game that fits on a 1.44 MB floppy disk: C99 + static SDL2, no engine, with build-time size gating and RLE sprite baking. | `C99` `SDL2` |

---

### 🛠️ Tech Stack & Tooling

<div align="center">

#### Systems & Languages
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=rust,c,cpp,python,dart,ts,js,go,bash" alt="Systems and Languages" />
</a>

#### Frameworks & Modern Runtimes
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=flutter,react,nextjs,fastapi,nodejs,express,tailwind" alt="Frameworks" />
</a>

#### AI / ML & Scientific Computing
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,pandas,numpy,opencv" alt="AI and Machine Learning" />
</a>

#### Databases, Cloud & DevOps
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=linux,docker,postgres,mongodb,mysql,redis,git,github,githubactions,cloudflare,vscode" alt="Tools and Infrastructure" />
</a>

</div>

---

### 📊 GitHub Activity & Metrics

<p align="center">
  <img src="https://img.shields.io/github/followers/afnan-mojumder?label=Followers&style=for-the-badge&color=238636&logo=github" alt="Followers" />
  <img src="https://img.shields.io/badge/Status-Active%20Building%20%26%20Contributing-58a6ff?style=for-the-badge&logo=codefactor" alt="Status" />
  <img src="https://img.shields.io/badge/Focus-Systems%20%26%20AI-orange?style=for-the-badge&logo=rust" alt="Focus" />
</p>

<p align="center">
  <img src="./contrib-heatmap.svg" alt="Afnan's GitHub Contribution Heatmap" width="100%" />
</p>

---

<div align="center">
  <sub>Engineered with precision by Afnan Mojumder • © 2026</sub>
</div>
