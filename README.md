<p align="center"><strong>Open to work:</strong> Python / ML engineering, LLM infrastructure, automation, AI agents (Claude Code, MCP). Freelance, contract or full-time, remote or Nice area. <a href="mailto:casteldazur@gmail.com">casteldazur@gmail.com</a></p>

<div align="center">
  <img src="./terminal-boot.svg" width="840" alt="CastelOS Boot Sequence" />
</div>

<br>

<div align="center">
  <strong><code>I build AI systems that execute, not just chat. Local-first. Governed. Hardware-aware. Real.</code></strong>
</div>

<br>

<div align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
</div>

<br>

---

### What I do

I design and build **[CastelOS](https://castel.studio)** — a local-first AI execution system that turns tasks into governed runs with real artifacts and evidence. Not another wrapper around an API. A full system: from GPU routing to policy enforcement to domain-specific knowledge packs.

The core runs on one workstation I assembled myself. Local models are the default; cloud models are used only when a task needs them and the data allows it.

### Work with me

I build and fix agent setups on Claude Code: agents, hooks with tests, memory between sessions, MCP tools that connect them to your files, email and sheets. Plus the Python automation around them: PDF to table, API to Google Sheets with alerts, CSV cleaning with a log of every change.

Details and prices: [castel.studio/agents](https://castel.studio/agents/) · Also on [Upwork](https://www.upwork.com/freelancers/~0144ae237db3e7626d)

### Security checks for websites and APIs

We test sites, shops and APIs with **UMBRA by CastelDazur**, AI-assisted security-testing software that runs on our own machine in France, and a person confirms every finding in a paid report. The outside check looks only at what is already public; testing from the inside needs your written permission. Nothing destructive.

Public results and a sample report: [umbra-benchmarks](https://github.com/CastelDazur/umbra-benchmarks) (OWASP Juice Shop 99 of 118, VAmPI 19 findings). Start with six commands to [check your own site from the outside](https://github.com/CastelDazur/umbra-benchmarks/blob/main/guides/check-your-site-from-outside.md). Express check free, external diagnosis from 390 €, penetration test from 990 €.

### Field notes

Measured on one RTX 5090 workstation, with the numbers and what they do not prove.

- [KV cache q8_0 vs q4_0](https://github.com/CastelDazur/awesome-local-ai/blob/main/guides/field-notes-kv-cache.md): q8_0 decoded 65% faster at long context.
- [MTP speculative decoding](https://github.com/CastelDazur/awesome-local-ai/blob/main/guides/field-notes-mtp-speculative-decoding.md): +39% tokens per second, and how to check your GGUF has the heads.
- [MTP drafting, second look](https://github.com/CastelDazur/awesome-local-ai/blob/main/guides/field-notes-mtp-head-second-look.md): 66 to 117 tokens/s on a fine-tuned 27B, same scores on 200 tasks, and why the q4 head beat f16.
- [A 125B MoE on one 32 GB GPU](https://github.com/CastelDazur/awesome-local-ai/blob/main/guides/field-notes-moe-expert-cache.md): 19 to 58 tokens/s by caching the busy experts on the card, and what it needs in RAM.
- [llama.cpp build vs new models](https://github.com/CastelDazur/awesome-local-ai/blob/main/guides/field-notes-llama-cpp-build-age.md): a model that looped on an older build, and what we could not separate.
- [QLoRA on one 32 GB GPU](https://github.com/CastelDazur/awesome-local-ai/blob/main/guides/field-notes-qlora-one-gpu.md): five failures from a 27B run, with the fixes.
- [Teaching a 7B model two books](https://github.com/CastelDazur/awesome-local-ai/blob/main/guides/field-notes-books-into-weights.md): what stuck, what it forgot, and the shortcut that dropped its memory of the first book to 58%.
- [When a VRAM check says "fits" and is wrong](https://github.com/CastelDazur/awesome-local-ai/blob/main/guides/field-notes-vram-check-lies.md): `-ngl 0` still put the vision projector on the GPU, and the flags that actually keep it off.

### Things you can run

The reusable pieces live in their own repos. None of them need CastelOS to be useful.

- **[awesome-local-ai](https://github.com/CastelDazur/awesome-local-ai)** is a curated list of tools for running models on your own hardware.
- **[gpu-memory-guard](https://github.com/CastelDazur/gpu-memory-guard)** checks free NVIDIA VRAM before you load a model and returns an exit code your scripts can act on. `pip install gpu-memory-guard`
- **[llm-judge-jury](https://github.com/CastelDazur/llm-judge-jury)** puts several models to a vote on an output instead of trusting one judge.
- **[qlora-single-gpu-playbook](https://github.com/CastelDazur/qlora-single-gpu-playbook)** is the set of guards that kept my QLoRA runs alive on a single card.
- **[merge-quantize-keep-mtp](https://github.com/CastelDazur/merge-quantize-keep-mtp)** merges two LoRA adapters by rank and checks that a GGUF actually contains its speculative-decoding (MTP) heads.
- **[book-to-weights](https://github.com/CastelDazur/book-to-weights)** teaches a 7B model books into its weights, one after another, and measures what it learned, forgot and made up. A test rebuilds the README numbers from the stored verdicts.
- **[csv-cleaner](https://github.com/CastelDazur/csv-cleaner)** takes a messy customer CSV and returns a clean file, a log of every edit and a list of values to decide on. Standard library only.
- **[pdf-invoices-to-table](https://github.com/CastelDazur/pdf-invoices-to-table)** reads PDF invoices with different layouts into one table and flags any whose net + VAT does not match the total.
- **[api-to-sheets-telegram](https://github.com/CastelDazur/api-to-sheets-telegram)** pulls a public API once a day into CSV or Google Sheets without duplicates and sends a Telegram alert when a value moves.


<br>

<div align="center">
  <img src="./assets/runtime-lifecycle.svg" width="840" alt="CastelOS Runtime Lifecycle" />
</div>

<br>

<br>

---

<div align="center">
  <a href="https://castel.studio">
    <img src="https://img.shields.io/badge/castel.studio-0D1117?style=flat-square&logo=googlechrome&logoColor=white" alt="castel.studio" />
  </a>
  &nbsp;
  <a href="https://linkedin.com/in/casteldazur">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="https://x.com/casteldazur">
    <img src="https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white" alt="X" />
  </a>
</div>
