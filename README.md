# AI Academic Writing

**English** | [繁體中文](README.zh-TW.md)

**Open educational resources and tools for AI-assisted academic writing**

This community-driven project helps educators, graduate students, and researchers use AI tools for academic research and manuscript writing.

We aim to curate useful open-source tools, Model Context Protocol (MCP) integrations, Agent Skills, and research workflows, with accessible tutorials and installation instructions that AI agents can follow.

The project is in its early stages. Ideas, feedback, and contributions are welcome.

## Academic integrity and responsible AI use

**AI assists research and writing; it cannot replace the researcher's reasoning, judgment, or responsibility.** The following are recommended teaching and pre-submission checks for this project. Follow applicable institutional, supervisory, research ethics, and publication requirements; stricter requirements take precedence.

1. **Author accountability:** Take responsibility for accuracy, originality, and conclusions throughout the manuscript. Do not list AI as an author.
2. **Personal reading:** Read and understand every AI-generated or revised passage. Never submit material you have not read or cannot explain.
3. **Supervisor and co-author review:** Students should provide their supervisor with the complete manuscript and details of AI use before submission, and obtain all co-authors' approval of the final manuscript.
4. **Verify every reference:** Check authors, year, title, DOI where available, and whether the original source actually supports the cited claim. Do not present unverified sources as confirmed evidence.
5. **Data and result integrity:** Never fabricate or falsify data, experimental results, figures, statistics, or citations. Distinguish simulations and illustrations from measured results.
6. **Research explainability:** Be able to explain the research questions, methods, code, equations, results, and limitations. Evaluate each AI suggestion individually.
7. **AI-use disclosure:** Disclose tools, purposes, and scope of AI assistance as required by the institution and venue. Do not use rewriting to conceal AI use that must be disclosed.
8. **Copyright, privacy, and research ethics:** Respect permissions, attribution, and participant rights. Do not upload unpublished manuscripts, personal information, or confidential data without authorization.
9. **Traceability:** Retain original data, code, manuscript versions, significant AI edits, and human verification records where appropriate to support reproducibility and review.
10. **Final pre-submission review:** Verify evidence, references, author approval, AI disclosure, and submission requirements individually. Resolve outstanding issues before submission.

### Boundaries for AI editing and detection tools

[speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw) and [academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) provide editorial suggestions, not fact-checking or academic integrity certification. Authors should review each suggestion and verify that meaning, data, equations, citations, and evidence strength are preserved. [GPTZero](https://gptzero.me/) detection results are advisory and may be wrong; scores alone cannot establish authorship, misconduct, or submission compliance. Reducing detection scores should not be a revision objective. Check upload permissions and privacy policies before use.

**Before submission, ask yourself: Have I read, understood, verified, and taken responsibility for every research claim?**

## Academic Research Prompt Library

Copy-ready prompts for AI assistants, with no installation required. V0.1 draft, classroom validation pending.

**[Full prompt index](prompts/README.md)** · [繁體中文](prompts/README.zh-TW.md)

- P01 — [A2Z — Full paper structure](prompts/a2z/README.md)
- P02 — [A2F — Abstract](prompts/a2f/README.md)
- P03 — [5 Cores](prompts/5-cores/README.md)
- P04 — [3 Trade-offs](prompts/3-trade-offs/README.md)
- P05 — [10 Deep Questions](prompts/10-deep-questions/README.md)

## Featured tools

### 01 | Overleaf Web MCP

Our first featured tool is **[mhmdaskari/overleaf-web-mcp](https://github.com/mhmdaskari/overleaf-web-mcp)**.

This third-party open-source project connects MCP-compatible AI agents to Overleaf, enabling manuscript access, LaTeX file management, compilation, and local folder synchronization after reviewing changes.

- **[README.md — Installation tutorial](tutorials/overleaf-mcp/README.md)**: for readers who prefer manual setup.
- **[AGENTS.md — Agent-assisted installation](tutorials/overleaf-mcp/AGENTS.md)**: give this file to an AI agent with local terminal access and ask it to install the tool, guide you through browser sign-in, and ask which IDEs or CLIs to configure.

The lesson is available in English and Traditional Chinese.

- **[Illustrated classroom tutorial (HackMD, Traditional Chinese)](https://hackmd.io/@wupojung/Overleaf-Web-MCP)**

> This repository provides independent educational material and integration guidance. It is not affiliated with Overleaf or the featured tool's developers. Review upstream documentation for compatibility, account security, and terms-of-service risks. Installation and sign-in require user authorization.

## Lesson navigation

- [English lesson](tutorials/overleaf-mcp/README.md) · [Traditional Chinese lesson](tutorials/overleaf-mcp/README.zh-TW.md)
- [Agent installer catalog](AGENTS.md) · [Overleaf installer](tutorials/overleaf-mcp/AGENTS.md)
- [Upstream installation](https://mhmdaskari.github.io/overleaf-web-mcp/install/) · [Tool reference](https://mhmdaskari.github.io/overleaf-web-mcp/tools/)

**Lesson 01 V1.0:** On 2026-12-01 the instructor reported successful Windows / Antigravity installation, manual login and workspace connection. Broader platform and advanced writing/sync acceptance are outside this closeout.

## Future directions

We plan to add more tools and educational resources covering:

- LaTeX writing, compilation, and publication templates.
- Research data and version management with Zotero and GitHub.
- Agent Skills for academic writing, natural scholarly style, literature reviews, and citation verification.
- Reproducible multi-agent research workflows.

These are planned topics, not completed features. We prioritize practical tools with identifiable sources and verifiable behavior.

## Proposed teaching resources: writing and AI detection (not yet implemented)

These are third-party references for a possible future lesson. They are **not part of the completed Overleaf Web MCP Lesson 01**, and have not been installed or validated in our classroom.

- **[speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw)**: Traditional Chinese/Taiwanese usage and natural-prose editing Agent Skill.
- **[academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer)**: Academic English editing Agent Skill emphasizing preservation of numbers, citations, and evidence-calibrated claims.
- **[GPTZero](https://gptzero.me/)**: Third-party AI-text detection service for critical classroom evaluation. **Do not treat its score alone as proof of student misconduct or authorship.**

The first two are editorial Skills; GPTZero is an online detection service, not an MCP server or writing Skill. Use them to teach clear writing, accurate evidence, and responsible AI-use disclosure—not detector evasion. Before submitting unpublished manuscripts or student work to any third party, review permissions, institutional requirements, and privacy terms. GPTZero states that web-scanned text is stored in scan history, with deletion controls.

## Ideas and contributions welcome!

We hope to build a shared educational resource with teachers, students, researchers, and developers.

Have a useful open-source tool, MCP integration, or Agent Skill to recommend? Encountered a problem while using AI for academic research? We would love to hear your ideas, experiences, installation feedback, and suggestions for future tutorials.

Share your ideas through GitHub Issues, or contribute improvements through Pull Requests. When recommending a tool, please include its original repository, purpose, use cases, and any testing experience.

If you find this project useful, please consider giving it a **⭐ Star**. Feel free to **Fork** the repository, share the tutorials, and contribute improvements.

**Together, we can make AI-assisted academic writing more accessible, reliable, and useful for everyone.**

---

This project is under active development. Authors remain responsible for verifying AI-assisted research and writing and following academic integrity, institutional, and publication requirements.
