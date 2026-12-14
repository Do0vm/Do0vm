<p align="center"><img src="banner.svg" alt="Gregory Dearham, AI / agent architect, Johannesburg" width="100%"></p>

```console
$ cat about.txt
```

I design **AI agents that are safe to let loose on real systems**: the harness around the model that decides what it may do, asks a human when it matters, stops when it should and records every step.

Before AI I spent six years building **RAPTOR**, a real-time operations platform for private-security drone teams: live telemetry and video, incident alerts, SHA-256 evidence integrity and audit trails. I bring the same habits to agents: permissions enforced in code, tests that check actions rather than wording, and no result trusted until it survives data it hasn't seen.

```console
$ ls ~/ai --featured
```

### ⬢ [harness-forge-os](https://github.com/Do0vm/harness-forge-os) · main project
A local workshop for designing, testing and shipping agent harnesses. Pick one of 13 templates, set permissions, guards and context, test it live with human approvals, replay the trace, then export plain Python you own.
- **The prompt asks; code decides.** Every tool call passes a permission gate (allow / ask / deny / off), and unknown tools are denied.
- **CI on every push:** behaviour evals, a red-team attack suite (0 attacks got through on any template) and an integrity check, on Linux and Windows
- RAG lab (hybrid BM25 + vector search, data-class limits, injection quarantine), MCP with hash pins, release gates with a hash-chained change log, and a RAG copilot that proposes settings only a human can APPLY
- 📘 [16-page plain-English field manual (PDF)](https://github.com/Do0vm/harness-forge-os/blob/main/docs/Harness-Forge-Field-Manual.pdf)

`Python stdlib` `three.js` `Ollama` `Claude API` `MCP` `RAG` `evals`

### ◈ [endocore](https://github.com/Do0vm/endocore) · health-tech concept + working prototype
Continuous hormone and glucose monitoring for older adults, with **AI agents as fenced users of the data**: an MCP server and agent discovery (`llms.txt`, server card, OpenAPI), consent-gated research data with k-anonymity, and a local-AI narrator whose guard checks reject advice and made-up numbers. 95 unit tests. Simulated patients only, not a medical device. Its own Monte Carlo said the implant-first plan was *not* fundable, and the write-up says so.

`Node` `SQLite` `MCP` `FHIR / HL7` `Ollama` `three.js`

### ◉ [ghost-cam](https://github.com/Do0vm/ghost-cam)
A motion "camera" made of WiFi signal strength and browser sonar, with a **local tool-calling assistant**. The live status is injected before every answer, and settings change only when the user's words ask for it. A Kalman tracker fuses the sensors. An honesty gate hides position until it beats a blind guess.

`Python` `Ollama tool calling` `Kalman filter` `WebAudio` `three.js`

### ▲ [blender-local-ai](https://github.com/Do0vm/blender-local-ai)
Describe a scene and a local model builds it in Blender. Model-written code passes an **AST code gate** before it runs (no file, add-on or app operations), with tests for 14 escape attempts.

### ▦ [ai-architect-academy](https://github.com/Do0vm/ai-architect-academy) · ▶ [play in the browser](https://do0vm.github.io/ai-architect-academy/)
A game-style course I built to learn the craft: 17 modules on harnesses, MCP, RAG, workflow patterns, deployment and governance, with live visuals, quizzes and a Boss Rush.

```console
$ ls ~/systems ~/markets
```

| Project | What it proves |
|---|---|
| [orderbook-engine](https://github.com/Do0vm/orderbook-engine) · C++20 | Limit order book matching engine: about **10M orders/sec, ~100 ns median latency** on a CI runner, differential-tested against a reference model, ASan/UBSan |
| [btc-options-greeks](https://github.com/Do0vm/btc-options-greeks) · Rust | Black-76 pricing, Greeks and IV solver. Matches **Deribit's mark IV within 0.14 vol points** on all 477 OTM options in a real chain |
| [sha256-pow](https://github.com/Do0vm/sha256-pow) · C++20 | SHA-256 from scratch, verified on NIST vectors and real Bitcoin blocks; a multithreaded miner re-mines the genesis block |
| [crypto-backtest-lab](https://github.com/Do0vm/crypto-backtest-lab) · Python | Strategies fitted on 2018–2022 and tested on unseen 2023–2026 data: in-sample Sharpe up to 1.97 fell to 0.33–1.05, and only 2 of 9 beat buy-and-hold |
| [zar-crypto-spreads](https://github.com/Do0vm/zar-crypto-spreads) · Python | Live fee-adjusted VALR vs Luno spreads and the ZAR premium. Finding: no positive fee-adjusted gap in any sample |

```console
$ cat toolbox.txt
```

**AI & agents:** agent harnesses, permissions and guardrails, evals and red-teaming, RAG (embeddings, hybrid search), MCP, tool calling, Claude API, Ollama / local models, prompt engineering, human-in-the-loop design
**Engineering:** Python, C++20, Rust, JavaScript / Node, SQL, three.js, Git, GitHub Actions CI, unit and differential testing
**Data & markets:** pandas, NumPy, backtesting, order books, options pricing and implied volatility
**Security & integrity:** CompTIA Security+, SHA-256, hash-chained audit trails, secret scanning, log analysis
**Studying:** Microsoft AB-100, *Agentic AI Business Solutions Architect*

📫 Portfolio: [3d-web-portfolio-60.aura.build](https://3d-web-portfolio-60.aura.build)
