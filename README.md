# Claude Code向けMCPツール候補ランキング

GitHub Search APIを使って、Claude Code周辺で活用候補になりそうなMCP関連リポジトリを定期収集するリポジトリです。

> 注意: この一覧は「Claude Codeでの動作」を保証するものではありません。  
> GitHub上のリポジトリ名・説明文・READMEなどに含まれる情報をもとに、MCP関連ツール候補を探すための入口として利用します。

## 仕組み(定常自律運転)

このランキングは cron-job.org → GitHub Actions → Claude API → Qiita / Teams のパイプラインで、毎日無人更新されています。

```mermaid
flowchart LR
    A["cron-job.org<br>毎日 JST 定時"] -->|workflow_dispatch| B["GitHub Actions"]
    B --> C["GitHub Search API<br>収集・急上昇算出"]
    C --> D["Claude API<br>日本語解説(キャッシュ付き)"]
    D --> E["Qiita 2記事を自動更新"]
    D --> F["Teams(毎週月曜 Top10)"]
    D --> G["README / output 自動コミット"]
```

- 仕組みの詳細と**ライブ稼働ステータス**: [定常自律運転ページ](https://takanobusano.github.io/mcp-github-ranking/)
- 作り方の解説記事: [パイプライン編](https://qiita.com/4q_sano/items/913e93ee5cc2731561fc) / [cron-job.org 完全自動化編](https://qiita.com/4q_sano/items/1bc5e0669a8f0166936c)
<!-- MCP_REPOS_START -->
最終更新: **2026-12-20 08:17:39 JST**

MCP関連リポジトリに加え、Claude Code周辺で活用候補になりそうな関連ツールをGitHub Search APIで毎日自動収集してランキング化しています。

Stars / Forks の差分は、UTC基準の前日データ（2026-12-18）との差分です。
CSVには最大500件を保存し、本文では上位100件を表示しています。

> 注意: この一覧はClaude Codeでの動作を保証するものではありません。  
> MCP関連ツールまたはClaude Code関連ツール候補を探すための入口として利用してください。

# 注目MCP・関連ツール候補ランキング

## 1位 [public-apis/public-apis](https://github.com/public-apis/public-apis)

A collective list of free APIs

⭐ **505,524 Stars**（+86）　🍴 **57,491 Forks**（+27）　/　🟢 **3,728 Open Issues**　/　Python

Topics: `api` / `apis` / `dataset` / `development` / `free` / `list` / `lists` / `open-source`

## 2位 [morluto/rea](https://github.com/morluto/rea)

Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:

⭐ **504,783 Stars**（+833）　🍴 **120,672 Forks**（+132）　/　🟢 **1,130 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai` / `android` / `claude-code` / `cli` / `cpp` / `dsh-plugin` / `html`

## 3位 [openclaw/openclaw](https://github.com/openclaw/openclaw)

The AI that really does things. Any OS. Any Platform. The lobster way. 🦞

⭐ **396,471 Stars**（+57）　🍴 **83,255 Forks**（±0）　/　🟢 **10,680 Open Issues**　/　TypeScript

Topics: `ai` / `assistant` / `crustacean` / `molty` / `openclaw` / `own-your-data` / `personal`

## 4位 [mattpocock/skills](https://github.com/mattpocock/skills)

Skills for Real Engineers. Straight from my .agents directory.

⭐ **353,025 Stars**（+1,023）　🍴 **29,929 Forks**（+82）　/　🟢 **230 Open Issues**　/　Shell

Topics: `topicなし`

## 5位 [obra/superpowers](https://github.com/obra/superpowers)

An agentic skills framework & software development methodology that works.

⭐ **340,886 Stars**（+472）　🍴 **30,334 Forks**（+33）　/　🟢 **242 Open Issues**　/　Shell

Topics: `ai` / `brainstorming` / `coding` / `obra` / `sdlc` / `skills` / `subagent-driven-development` / `superpowers`

## 6位 [affaan-m/ECC](https://github.com/affaan-m/ECC)

The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.

⭐ **325,134 Stars**（+427）　🍴 **47,547 Forks**（+71）　/　🟢 **205 Open Issues**　/　JavaScript

Topics: `ai-agents` / `anthropic` / `claude` / `claude-code` / `developer-tools` / `llm` / `mcp` / `productivity`

## 7位 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

The agent that grows with you

⭐ **274,580 Stars**（+322）　🍴 **62,729 Forks**（+65）　/　🟢 **57,699 Open Issues**　/　Python

Topics: `ai` / `ai-agent` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-code` / `codex`

## 8位 [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)

A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls.

⭐ **242,065 Stars**（+153）　🍴 **24,091 Forks**（+13）　/　🟢 **142 Open Issues**　/　不明

Topics: `topicなし`

## 9位 [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

⭐ **221,989 Stars**（+274）　🍴 **11,688 Forks**（+18）　/　🟢 **1,027 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `ai-crawler` / `ai-scraping` / `ai-search` / `crawler` / `data-extraction` / `html-to-markdown`

## 10位 [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)

Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.

⭐ **216,615 Stars**（+608）　🍴 **12,744 Forks**（+52）　/　🟢 **445 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `claude` / `claude-code` / `claude-code-plugin` / `cursor-rules` / `developer-tools` / `llm`

## 11位 [anthropics/skills](https://github.com/anthropics/skills)

Public repository for Agent Skills

⭐ **209,880 Stars**（+396）　🍴 **24,549 Forks**（+27）　/　🟢 **1,641 Open Issues**　/　Python

Topics: `agent-skills`

## 12位 [stablyai/orca](https://github.com/stablyai/orca)

Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

⭐ **196,630 Stars**（+2,224）　🍴 **12,728 Forks**（+162）　/　🟢 **14,785 Open Issues**　/　TypeScript

Topics: `ade` / `agent-ide` / `ai-agents` / `automation` / `bot` / `claude-code` / `codex` / `ghostty`

## 13位 [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code)

An agent-managed museum exhibit, built in Rust with Gajae-Code / LazyCodex — developed and maintained with no human intervention.

⭐ **194,289 Stars**（-32）　🍴 **106,566 Forks**（-25）　/　🟢 **2 Open Issues**　/　Rust

Topics: `topicなし`

## 14位 [ollama/ollama](https://github.com/ollama/ollama)

Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.

⭐ **190,769 Stars**（+116）　🍴 **19,720 Forks**（+20）　/　🟢 **5,258 Open Issues**　/　Go

Topics: `deepseek` / `gemma` / `glm` / `go` / `golang` / `gpt-oss` / `llama` / `llm`

## 15位 [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)

AutoGPT gives you a team of AI experts for research, content, sales, and operations. Use the managed platform or self-host with your own infrastructure and model access.

⭐ **188,622 Stars**（+8）　🍴 **45,773 Forks**（±0）　/　🟢 **874 Open Issues**　/　Python

Topics: `agentic-ai` / `agentic-workflow` / `agents` / `ai` / `ai-agent-builder` / `ai-agents` / `artificial-intelligence` / `automation`

## 16位 [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)

A complete AI agency at your fingertips - From frontend wizards to Reddit community ninjas, from whimsy injectors to reality checkers. Each agent is a specialized expert with personality, processes, and proven deliverables.

⭐ **176,934 Stars**（+108）　🍴 **28,936 Forks**（+20）　/　🟢 **304 Open Issues**　/　Shell

Topics: `topicなし`

## 17位 [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev)

A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience

⭐ **165,971 Stars**（+255）　🍴 **11,879 Forks**（+14）　/　🟢 **612 Open Issues**　/　Rust

Topics: `clash` / `clash-meta` / `clash-verge` / `linux` / `mac` / `mihomo` / `tauri-app` / `windows`

## 18位 [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)

An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.

⭐ **165,708 Stars**（+344）　🍴 **17,363 Forks**（+42）　/　🟢 **104 Open Issues**　/　Python

Topics: `ai-skills` / `antigravity` / `claude` / `claude-code` / `codex` / `command-line` / `copilot` / `cursor-ai`

## 19位 [langgenius/dify](https://github.com/langgenius/dify)

Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.

⭐ **163,353 Stars**（+59）　🍴 **25,898 Forks**（+5）　/　🟢 **1,661 Open Issues**　/　Python

Topics: `agent` / `agentic-ai` / `agentic-framework` / `agentic-workflow` / `ai` / `automation` / `claude` / `deepseek`

## 20位 [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)

Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, every edge explained, no vector store.

⭐ **162,814 Stars**（+351）　🍴 **15,745 Forks**（+47）　/　🟢 **2,048 Open Issues**　/　Python

Topics: `ai-agents` / `antigravity` / `ast` / `claude-code` / `code-analysis` / `code-search` / `codex` / `cursor`

## 21位 [farion1231/cc-switch](https://github.com/farion1231/cc-switch)

A cross-platform desktop All-in-One assistant for Claude Code, Codex, OpenCode,DeepSeek Harness and more. Only official website: ccswitch.io

⭐ **162,593 Stars**（+207）　🍴 **10,553 Forks**（+15）　/　🟢 **866 Open Issues**　/　Rust

Topics: `ai-tools` / `claude-code` / `codex` / `deepseek-harness` / `desktop-app` / `grok` / `grokbuild` / `hermes`

## 22位 [anthropics/claude-code](https://github.com/anthropics/claude-code)

Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natural language commands.

⭐ **159,766 Stars**（+146）　🍴 **24,791 Forks**（+11）　/　🟢 **12,619 Open Issues**　/　TypeScript

Topics: `topicなし`

## 23位 [langflow-ai/langflow](https://github.com/langflow-ai/langflow)

Langflow is a powerful tool for building and deploying AI-powered agents and workflows.

⭐ **157,389 Stars**（+14）　🍴 **10,524 Forks**（+5）　/　🟢 **1,555 Open Issues**　/　Python

Topics: `agents` / `chatgpt` / `generative-ai` / `large-language-models` / `multiagent` / `react-flow`

## 24位 [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)

利用 AI 大模型和自动化工作流，根据主题或关键词一键生成高清短视频。Generate HD short videos from a topic or keyword with an automated AI workflow.

⭐ **149,840 Stars**（+138）　🍴 **24,207 Forks**（+16）　/　🟢 **109 Open Issues**　/　Python

Topics: `ai-video-generator` / `content-creation` / `ffmpeg` / `instagram-reels` / `llm` / `python` / `short-video` / `subtitles`

## 25位 [x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)

FULL Augment Code, Claude Code, Cluely, CodeBuddy, Comet, Cursor, Devin AI, Junie, Kiro, Leap.new, Lovable, Manus, NotionAI, Orchids.app, Perplexity, Poke, Qoder, Replit, Same.dev, Trae, Traycer AI, VSCode Agent, Warp.dev, Windsurf, Xcode, Z.ai Code, Dia & v0. (And other Open Sourced) System Prompts, Internal Tools & AI Models

⭐ **145,240 Stars**（+18）　🍴 **34,547 Forks**（-9）　/　🟢 **157 Open Issues**　/　不明

Topics: `ai` / `bolt` / `cluely` / `copilot` / `cursor` / `cursorai` / `devin` / `github-copilot`

## 26位 [garrytan/gstack](https://github.com/garrytan/gstack)

Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.

⭐ **145,006 Stars**（+151）　🍴 **21,470 Forks**（-2）　/　🟢 **66 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai-agents` / `claude-code` / `code-review` / `codex`

## 27位 [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw)

Virtual whiteboard for sketching hand-drawn like diagrams

⭐ **137,689 Stars**（+43）　🍴 **16,686 Forks**（+16）　/　🟢 **3,905 Open Issues**　/　TypeScript

Topics: `canvas` / `collaboration` / `diagrams` / `drawing` / `hacktoberfest` / `productivity` / `whiteboard`

## 28位 [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)

Agent skills that give coding agents taste: art direction, reference images and a browser check instead of generic AI pages

⭐ **131,360 Stars**（+357）　🍴 **8,925 Forks**（+36）　/　🟢 **37 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `anti-slop` / `claude-code` / `codex` / `cursor` / `design-system` / `frontend`

## 29位 [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)

VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, video dubbing, dictation, transcription & audiobook creation in 646 languages.

⭐ **130,413 Stars**（+605）　🍴 **14,703 Forks**（+85）　/　🟢 **71 Open Issues**　/　Python

Topics: `ai` / `audiobook` / `cuda` / `dubbing` / `elevenlabs-alternative` / `huggingface` / `local-first` / `mlx`

## 30位 [pbakaus/impeccable](https://github.com/pbakaus/impeccable)

The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.

⭐ **128,533 Stars**（+392）　🍴 **7,848 Forks**（+24）　/　🟢 **80 Open Issues**　/　Rust

Topics: `agent-skills` / `ai` / `anti-slop` / `design` / `slop`

## 31位 [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)

why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable.

⭐ **127,662 Stars**（+159）　🍴 **7,491 Forks**（+15）　/　🟢 **192 Open Issues**　/　Go

Topics: `ai` / `anthropic` / `caveman` / `claude` / `claude-code` / `llm` / `meme` / `prompt-engineering`

## 32位 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

Production-grade engineering skills for AI coding agents.

⭐ **125,791 Stars**（+152）　🍴 **13,117 Forks**（+17）　/　🟢 **115 Open Issues**　/　JavaScript

Topics: `agent-skills` / `antigravity` / `claude-code` / `codex` / `cursor` / `skills`

## 33位 [browser-use/browser-use](https://github.com/browser-use/browser-use)

Stealth browser infrastructure for AI agents. 90.5% through bot walls on Stealth Bench V2, #1 of 7.

⭐ **123,924 Stars**（+75）　🍴 **13,912 Forks**（+12）　/　🟢 **606 Open Issues**　/　Python

Topics: `ai-agents` / `ai-tools` / `browser-agent` / `browser-automation` / `browser-infrastructure` / `browser-use` / `cdp` / `cloud-browser`

## 34位 [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)

Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More

⭐ **123,466 Stars**（+117）　🍴 **10,864 Forks**（+30）　/　🟢 **105 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `ai-memory` / `anthropic` / `artificial-intelligence` / `chromadb` / `claude` / `claude-agent-sdk`

## 35位 [paperclipai/paperclip](https://github.com/paperclipai/paperclip)

The open-source app everyone uses to manage agents at work

⭐ **123,106 Stars**（+175）　🍴 **20,573 Forks**（+36）　/　🟢 **6,947 Open Issues**　/　TypeScript

Topics: `acpx` / `agent-orchestration` / `agent-skills` / `agentic-ai` / `ai-agents` / `ai-engineering` / `ai-governance` / `ai-tools`

## 36位 [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)

Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.

⭐ **122,217 Stars**（+270）　🍴 **11,105 Forks**（+28）　/　🟢 **257 Open Issues**　/　Python

Topics: `agent-infrastructure` / `ai-agent` / `ai-search` / `automation` / `bilibili` / `claude-code` / `cli` / `cursor`

## 37位 [nexu-io/open-design](https://github.com/nexu-io/open-design)

The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Create motion, prototypes, websites, apps, dashboards, presentations, images, and videos with your team and AI agents. Share work, exchange feedback, and iterate together in one workspace.

⭐ **112,816 Stars**（+91）　🍴 **12,641 Forks**（-1）　/　🟢 **1,647 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai-design` / `byok` / `claude-code-for-design` / `claude-design` / `codex-design` / `cursor-design` / `deepseek`

## 38位 [tt-a1i/archify](https://github.com/tt-a1i/archify)

Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.

⭐ **112,411 Stars**（+264）　🍴 **7,717 Forks**（+28）　/　🟢 **403 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `architecture-diagram` / `claude-code` / `claude-skills` / `code-analysis` / `codex` / `coding-agents`

## 39位 [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.

⭐ **110,584 Stars**（+453）　🍴 **10,326 Forks**（+66）　/　🟢 **290 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai` / `ai-agents` / `ai-video` / `ai-video-editor` / `animation` / `claude-code` / `ffmpeg`

## 40位 [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

An open-source AI agent that brings the power of Gemini directly into your terminal.

⭐ **110,099 Stars**（+39）　🍴 **15,183 Forks**（+4）　/　🟢 **889 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `cli` / `gemini` / `gemini-api` / `mcp-client` / `mcp-server`

## 41位 [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling)

🕷️ The BEST Web Scraping framework that handles everything from a single request to a full-scale crawl! Don't be shy, join here:  and follow here for daily tips and tricks:

⭐ **109,960 Stars**（+99）　🍴 **11,611 Forks**（+10）　/　🟢 **11 Open Issues**　/　Python

Topics: `ai` / `ai-scraping` / `automation` / `crawler` / `crawling` / `crawling-python` / `data` / `data-extraction`

## 42位 [ruvnet/RuView](https://github.com/ruvnet/RuView)

π RuView turns commodity WiFi signals into real-time spatial intelligence, vital sign monitoring, and presence detection — all without a single pixel of video.

⭐ **107,805 Stars**（+85）　🍴 **14,039 Forks**（+13）　/　🟢 **439 Open Issues**　/　Rust

Topics: `claude` / `claude-code` / `esp32` / `firmware` / `home-assistant` / `home-automation` / `iot` / `mcp`

## 43位 [pingdotgg/t3code](https://github.com/pingdotgg/t3code)

The best way to control Claude Code, Codex and more from any computer or phone

⭐ **105,774 Stars**（+889）　🍴 **17,698 Forks**（+119）　/　🟢 **5,399 Open Issues**　/　TypeScript

Topics: `agent-orchestration` / `agents` / `ai` / `chatgpt` / `claude` / `claude-code` / `code` / `vibe-coding`

## 44位 [microsoft/playwright](https://github.com/microsoft/playwright)

Playwright is a framework for Web Testing and Automation. It allows testing Chromium, Firefox and WebKit with a single API.

⭐ **102,925 Stars**（+74）　🍴 **7,242 Forks**（+11）　/　🟢 **37 Open Issues**　/　TypeScript

Topics: `automation` / `chrome` / `chromium` / `e2e-testing` / `electron` / `end-to-end-testing` / `firefox` / `javascript`

## 45位 [OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut)

The open-source CapCut alternative

⭐ **100,721 Stars**（+32）　🍴 **10,132 Forks**（+8）　/　🟢 **390 Open Issues**　/　TypeScript

Topics: `editor` / `oss` / `videoeditor`

## 46位 [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)

无需其它操作，安装即可免费使用kimi k3.1pro，deepseek v4.1 flash等前沿模型，完全免费不限量，本地 AI 路由网关 + Agent 客户端接管：复用各家客户端登录态，一键为你设备本地的agent接入 170+ 家模型额度，统一 OpenAI / Anthropic / 接口，多账号路由、签到...

⭐ **99,945 Stars**（+261）　🍴 **2,905 Forks**（+8）　/　🟢 **89 Open Issues**　/　JavaScript

Topics: `ai-agents` / `ai-gateway` / `deepseek` / `deepseek-harness` / `desktop-app` / `dsh` / `dsh-plugin` / `extension-marketplace`

## 47位 [KnowifyLab/Understand-Anything](https://github.com/KnowifyLab/Understand-Anything)

Graphs that teach > graphs that impress. Turn any code into an interactive knowledge graph you can explore, search, and ask questions about. Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more.

⭐ **97,070 Stars**（+112）　🍴 **8,250 Forks**（+13）　/　🟢 **348 Open Issues**　/　TypeScript

Topics: `antigravity-skills` / `business-knowledge` / `claude-code` / `claude-skills` / `codebase-analysis` / `codex` / `codex-skills` / `developer-tools-ai-agent`

## 48位 [puppeteer/puppeteer](https://github.com/puppeteer/puppeteer)

JavaScript API for Chrome and Firefox

⭐ **95,974 Stars**（+8）　🍴 **9,583 Forks**（±0）　/　🟢 **186 Open Issues**　/　TypeScript

Topics: `automation` / `chrome` / `chromium` / `developer-tools` / `firefox` / `headless-chrome` / `node-module` / `testing`

## 49位 [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)

🙌 OpenHands: AI-Driven Development

⭐ **95,893 Stars**（+51）　🍴 **12,902 Forks**（+12）　/　🟢 **1,446 Open Issues**　/　TypeScript

Topics: `agent` / `artificial-intelligence` / `chatgpt` / `claude-ai` / `cli` / `developer-tools` / `gpt` / `llm`

## 50位 [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

⭐ **95,737 Stars**（+152）　🍴 **14,649 Forks**（+15）　/　🟢 **379 Open Issues**　/　TypeScript

Topics: `agent` / `ai` / `dashboard` / `gemini-cli-extension` / `geopolitics` / `mcp` / `mcp-server` / `monitoring`

## 51位 [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)

~11.8B free tokens a month. 541 providers, 78 with free access. 308 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.

⭐ **95,055 Stars**（+188）　🍴 **15,176 Forks**（+38）　/　🟢 **862 Open Issues**　/　TypeScript

Topics: `a2a` / `ai-agents` / `ai-gateway` / `anthropic` / `claude` / `claude-code` / `cline` / `codex`

## 52位 [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

Model Context Protocol Reference Servers

⭐ **93,015 Stars**（+16）　🍴 **12,087 Forks**（-1）　/　🟢 **17 Open Issues**　/　TypeScript

Topics: `topicなし`

## 53位 [storybookjs/storybook](https://github.com/storybookjs/storybook)

Storybook is the industry standard workshop for building, documenting, and testing UI components in isolation

⭐ **92,005 Stars**（+8）　🍴 **10,574 Forks**（+5）　/　🟢 **1,851 Open Issues**　/　TypeScript

Topics: `angular` / `components` / `design-systems` / `documentation` / `html` / `javascript` / `react` / `react-native`

## 54位 [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid)

Generation of diagrams like flowcharts or sequence diagrams from text in a similar manner as markdown

⭐ **91,591 Stars**（+12）　🍴 **9,640 Forks**（+2）　/　🟢 **1,309 Open Issues**　/　TypeScript

Topics: `diagrams` / `diagrams-as-code` / `documentation` / `flowchart` / `javascript` / `mindmap` / `typescript` / `uml-diagrams`

## 55位 [rtk-ai/rtk](https://github.com/rtk-ai/rtk)

CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies

⭐ **90,408 Stars**（+101）　🍴 **5,885 Forks**（+14）　/　🟢 **1,777 Open Issues**　/　Rust

Topics: `agentic-coding` / `ai-coding` / `anthropic` / `claude-code` / `cli` / `command-line-tool` / `cost-reduction` / `developer-tools`

## 56位 [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)

Create and edit videos with AI agents. OpenMontage is an open-source video production system that turns plain-language prompts into complete videos, from scripting and animation to voiceovers, editing and final rendering.

⭐ **89,735 Stars**（+229）　🍴 **12,298 Forks**（+41）　/　🟢 **399 Open Issues**　/　Python

Topics: `agent` / `agentic-ai` / `ai` / `claude` / `copilot` / `cursor` / `elevenlabs` / `ffmpeg`

## 57位 [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)

Official Crawl4AI Cloud: a hosted web scraping, extraction, and search API for AI agents. Free API key, 1,000 credits a month, no card. Fully open source: this repo is the Apache-2.0 crawler that powers it, and you can self-host it.

⭐ **89,192 Stars**（+35）　🍴 **9,339 Forks**（+6）　/　🟢 **419 Open Issues**　/　Python

Topics: `ai` / `ai-agents` / `crawl4ai-cloud` / `crawler` / `data-extraction` / `llm` / `markdown` / `mcp`

## 58位 [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)

A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings

⭐ **88,998 Stars**（+204）　🍴 **6,130 Forks**（+22）　/　🟢 **36 Open Issues**　/　JavaScript

Topics: `topicなし`

## 59位 [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat)

✨ Zero-config AI chat assistant. No API key needed — sign up and instantly chat with GPT-5, Claude 4, Gemini 2.5, DeepSeek & 100+ top models. Pay-as-you-go save...

⭐ **88,976 Stars**（+4）　🍴 **58,188 Forks**（-16）　/　🟢 **894 Open Issues**　/　TypeScript

Topics: `calclaude` / `claude` / `cross-platform` / `desktop` / `fe` / `gemini` / `gemini-pro` / `gemini-server`

## 60位 [lobehub/lobehub](https://github.com/lobehub/lobehub)

🤯 LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week.

⭐ **86,780 Stars**（+19）　🍴 **16,454 Forks**（+14）　/　🟢 **1,431 Open Issues**　/　TypeScript

Topics: `agent` / `agent-collaboration` / `agent-harness` / `loop-engineering` / `mcp` / `personal-assistant` / `proactive-agent` / `skills`

## 61位 [bytedance/deer-flow](https://github.com/bytedance/deer-flow)

An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.

⭐ **86,632 Stars**（+25）　🍴 **12,311 Forks**（+11）　/　🟢 **1,124 Open Issues**　/　Python

Topics: `agent` / `agentic` / `agentic-framework` / `agentic-workflow` / `ai` / `ai-agents` / `deep-research` / `harness`

## 62位 [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

⭐ **85,900 Stars**（+249）　🍴 **7,783 Forks**（+33）　/　🟢 **17 Open Issues**　/　Python

Topics: `agent-skills` / `ai-agents` / `artificial-intelligence` / `automation` / `claude-code` / `claude-code-plugin` / `claude-code-skills` / `claude-skills`

## 63位 [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)

AI turns documents or topics into real, native PowerPoint decks—with native shapes, transitions and animations, data-backed charts and tables on demand, audio narration from speaker notes, and support for your own .pptx templates. · by Hugo He

⭐ **85,657 Stars**（+153）　🍴 **6,590 Forks**（+8）　/　🟢 **3 Open Issues**　/　Python

Topics: `ai-agent` / `aippt` / `office` / `powerpoint` / `powerpoint-generation` / `ppt` / `pptx` / `presentation`

## 64位 [laravel/laravel](https://github.com/laravel/laravel)

Laravel is a web application framework with expressive, elegant syntax. We’ve already laid the foundation for your next big idea — freeing you to create without sweating the small things.

⭐ **85,548 Stars**（+20）　🍴 **24,690 Forks**（-5）　/　🟢 **31 Open Issues**　/　Blade

Topics: `framework` / `laravel` / `php`

## 65位 [storytold/photocraft](https://github.com/storytold/photocraft)

PhotoCraft: An open-source photo editor written from scratch in pure Rust

⭐ **85,212 Stars**（+142）　🍴 **14,772 Forks**（+14）　/　🟢 **5,998 Open Issues**　/　Rust

Topics: `art` / `image-editing` / `image-editing-software` / `image-editor` / `images` / `photo-editing` / `rust`

## 66位 [ruvnet/ruflo](https://github.com/ruvnet/ruflo)

🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive me...

⭐ **84,762 Stars**（+78）　🍴 **9,969 Forks**（+4）　/　🟢 **666 Open Issues**　/　TypeScript

Topics: `agent-memory` / `agent-orchestration` / `agentic-ai` / `agentic-workflow` / `ai-agents` / `autonomous-agents` / `claude` / `claude-code`

## 67位 [unslothai/unsloth](https://github.com/unslothai/unsloth)

Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.

⭐ **84,720 Stars**（+101）　🍴 **7,934 Forks**（+17）　/　🟢 **910 Open Issues**　/　Python

Topics: `agent` / `ai` / `chatgpt` / `deepseek` / `fine-tuning` / `gemma` / `image-generation` / `llama`

## 68位 [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)

Learn AI Engineering! Learn it. Build it. Ship it for others.

⭐ **83,675 Stars**（+73）　🍴 **15,111 Forks**（+19）　/　🟢 **84 Open Issues**　/　Python

Topics: `agents` / `ai` / `ai-agents` / `ai-engineering` / `computer-vision` / `course` / `deep-learning` / `dsh`

## 69位 [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

⭐ **83,016 Stars**（+155）　🍴 **5,712 Forks**（+12）　/　🟢 **39 Open Issues**　/　HTML

Topics: `agent-skills` / `claude-code` / `codex` / `data-visualization` / `diagrams` / `drawio` / `mermaid` / `svg`

## 70位 [blader/humanizer](https://github.com/blader/humanizer)

Agent skill that removes signs of AI-generated writing from text

⭐ **82,518 Stars**（+345）　🍴 **6,569 Forks**（+27）　/　🟢 **6 Open Issues**　/　Python

Topics: `agent-skills` / `ai-humanizer` / `ai-writing` / `chatgpt` / `claude` / `claude-code` / `codex` / `cursor`

## 71位 [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)

Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers. Library, proxy, MCP server.

⭐ **82,335 Stars**（+52）　🍴 **6,538 Forks**（+8）　/　🟢 **386 Open Issues**　/　Python

Topics: `agent` / `ai` / `anthropic` / `claude-code` / `compression` / `context-engineering` / `context-window` / `cursor`

## 72位 [netdata/netdata](https://github.com/netdata/netdata)

Full-stack observability · Metrics · Logs · Traces · Flows · Topology · Infrastructure · APM · NPM · DBM · RUM · Synthetics · Cloud · AI SRE · OpenTelemetry · SNMP · NetFlow/IPFIX/sFlow · IPMI · Redfish · 2000+ integrations

⭐ **81,955 Stars**（+5）　🍴 **6,774 Forks**（+2）　/　🟢 **495 Open Issues**　/　Go

Topics: `ai` / `anomaly-detection` / `dashboard` / `data-visualization` / `database` / `devops` / `docker` / `grafana`

## 73位 [abi/screenshot-to-code](https://github.com/abi/screenshot-to-code)

Drop in a screenshot and convert it to clean code (HTML/Tailwind/React/Vue)

⭐ **81,851 Stars**（+6）　🍴 **10,011 Forks**（-1）　/　🟢 **153 Open Issues**　/　Python

Topics: `topicなし`

## 74位 [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)

Bash is all you need -  A nano claude code–like 「agent harness」, built from 0 to 1

⭐ **81,831 Stars**（+19）　🍴 **12,997 Forks**（±0）　/　🟢 **122 Open Issues**　/　Python

Topics: `agent` / `agent-development` / `ai-agent` / `claude` / `claude-code` / `educational` / `llm` / `python`

## 75位 [usestrix/strix](https://github.com/usestrix/strix)

Open-source AI penetration testing tool to find and fix your app’s vulnerabilities.

⭐ **81,198 Stars**（+172）　🍴 **9,514 Forks**（+24）　/　🟢 **770 Open Issues**　/　Python

Topics: `agents` / `ai-hacking` / `ai-penetration-testing` / `ai-pentesting` / `ai-security` / `artificial-intelligence` / `bug-bounty` / `code-quality`

## 76位 [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)

Use Claude Code, Codex, Antigravity, VSCode, Pi, and OpenCode (and 6 other harnesses) for free (1.3B+ free tokens) from your terminal, app, IDE, or phone, and now from the browser with native browser sessions (multi-harness + multi-model) like OpenClaw (voice supported + ToS friendly)

⭐ **81,128 Stars**（+151）　🍴 **12,502 Forks**（+31）　/　🟢 **524 Open Issues**　/　Python

Topics: `topicなし`

## 77位 [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)

Pre-indexed code knowledge graph, auto syncs on code changes, for Claude Code, Codex, Gemini, Cursor, OpenCode, AntiGravity, Kiro, CoPilot, and Hermes Agent — fewer tokens, fewer tool calls, 100% local

⭐ **80,485 Stars**（+60）　🍴 **5,372 Forks**（+2）　/　🟢 **374 Open Issues**　/　TypeScript

Topics: `topicなし`

## 78位 [eternity4719/HowToLiveBetter](https://github.com/eternity4719/HowToLiveBetter)

高性价比人生指南: 长寿防病、急救、省钱理财、法律红线、失业与工伤、医保社保、恋爱婚育、怀孕育儿、创业与做平台合规、出国与技能。每条写明成本、收益、证据等级和原始出处，只引期刊论文与官方文件。

⭐ **79,673 Stars**（+60）　🍴 **7,067 Forks**（+6）　/　🟢 **20 Open Issues**　/　HTML

Topics: `topicなし`

## 79位 [tw93/Mole](https://github.com/tw93/Mole)

🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running like new. Fast CLI, plus native Mac and Windows apps.

⭐ **78,484 Stars**（+56）　🍴 **2,881 Forks**（+8）　/　🟢 **7 Open Issues**　/　Shell

Topics: `analyzer` / `appcleaner` / `clean` / `cleaner` / `cleanmymac` / `command-line` / `daisydisk` / `deepseek-harness`

## 80位 [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)

LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。  LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashbo...

⭐ **77,633 Stars**（+80）　🍴 **60,145 Forks**（+36）　/　🟢 **69 Open Issues**　/　Python

Topics: `a-stock` / `ai-agent` / `aigc` / `desktop-app` / `electron` / `equity-research` / `hk-stock` / `llm`

## 81位 [nestjs/nest](https://github.com/nestjs/nest)

A progressive TypeScript framework for Node.js backends: from a small API in one file to efficient, scalable, enterprise-grade systems 🚀

⭐ **77,292 Stars**（+16）　🍴 **8,599 Forks**（+3）　/　🟢 **58 Open Issues**　/　TypeScript

Topics: `framework` / `hacktoberfest` / `javascript` / `javascript-framework` / `microservices` / `nest` / `nestjs` / `node`

## 82位 [openbq-org/OpenBB](https://github.com/openbq-org/OpenBB)

Open Data Platform for analysts, quants and AI agents.

⭐ **76,600 Stars**（+85）　🍴 **8,032 Forks**（+14）　/　🟢 **134 Open Issues**　/　Python

Topics: `ai` / `crypto` / `derivatives` / `economics` / `equity` / `finance` / `fixed-income` / `machine-learning`

## 83位 [Eugeny/tabby](https://github.com/Eugeny/tabby)

A terminal for a more modern age

⭐ **75,921 Stars**（+9）　🍴 **4,402 Forks**（±0）　/　🟢 **2,776 Open Issues**　/　TypeScript

Topics: `serial` / `ssh-client` / `telnet-client` / `terminal` / `terminal-emulators`

## 84位 [hindsightai/hindsight](https://github.com/hindsightai/hindsight)

Hindsight: Agent Memory That Learns

⭐ **75,108 Stars**（+287）　🍴 **9,281 Forks**（+38）　/　🟢 **183 Open Issues**　/　Python

Topics: `agentic-ai` / `agents` / `ai-memory` / `memory`

## 85位 [thedaviddias/Front-End-Checklist](https://github.com/thedaviddias/Front-End-Checklist)

🗂 The essential checklist for modern web development, for humans and AI agents

⭐ **75,056 Stars**（+8）　🍴 **6,771 Forks**（-2）　/　🟢 **29 Open Issues**　/　MDX

Topics: `ai-agent` / `ai-agents` / `checklist` / `css` / `front-end-developer-tool` / `front-end-development` / `frontend` / `guidelines`

## 86位 [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks)

Leaked system prompts of ChatGPT, Claude, Gemini and more. The hidden system prompt of every popular chatbot, in full, every version since May 2025. Also Anthropic Claude Code, OpenAI Codex, Google Antigravity, xAI Grok, Meta Muse, Moonshot Kimi, Alibaba Qwen, Z.ai GLM ZCode, MiniMax, Cursor, Perplexity, DeepSeek and 30+ others. Updated daily.

⭐ **74,919 Stars**（+45）　🍴 **12,215 Forks**（+3）　/　🟢 **22 Open Issues**　/　JavaScript

Topics: `ai` / `ai-agents` / `ai-prompts` / `anthropic` / `chatbot` / `chatgpt` / `claude` / `claude-code`

## 87位 [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

"CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub:

⭐ **74,776 Stars**（+170）　🍴 **6,865 Forks**（+18）　/　🟢 **443 Open Issues**　/　Python

Topics: `topicなし`

## 88位 [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

from vibe coding to agentic engineering - practice makes claude perfect

⭐ **74,075 Stars**（+556）　🍴 **7,175 Forks**（+35）　/　🟢 **78 Open Issues**　/　HTML

Topics: `agentic-ai` / `agentic-coding` / `agentic-engineering` / `agentic-workflow` / `ai` / `ai-agents` / `anthropic` / `best-practices`

## 89位 [cline/cline](https://github.com/cline/cline)

Autonomous coding agent as an SDK, IDE extension, or CLI assistant.

⭐ **72,248 Stars**（-23）　🍴 **8,185 Forks**（+17）　/　🟢 **1,926 Open Issues**　/　TypeScript

Topics: `topicなし`

## 90位 [docling-project/docling](https://github.com/docling-project/docling)

Get your documents ready for gen AI

⭐ **72,181 Stars**（+27）　🍴 **5,663 Forks**（+10）　/　🟢 **1,376 Open Issues**　/　Python

Topics: `ai` / `convert` / `document-parser` / `document-parsing` / `documents` / `docx` / `html` / `markdown`

## 91位 [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)

OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of graph engineering.

⭐ **71,596 Stars**（+15）　🍴 **5,868 Forks**（-4）　/　🟢 **2,399 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-skills` / `codex` / `cursor`

## 92位 [Nutlope/hallmark](https://github.com/Nutlope/hallmark)

Anti-AI-slop design skill for Claude Code, Cursor, and Codex.

⭐ **71,486 Stars**（+184）　🍴 **4,124 Forks**（+22）　/　🟢 **101 Open Issues**　/　CSS

Topics: `topicなし`

## 93位 [mem0ai/mem0](https://github.com/mem0ai/mem0)

The Memory Layer for AI Agents - Drop-in memory infrastructure for AI agents and apps. Context that persists. Built for production.

⭐ **70,729 Stars**（+39）　🍴 **8,476 Forks**（+8）　/　🟢 **1,234 Open Issues**　/　Python

Topics: `agentic-memory` / `agentic-memory-system` / `agents` / `ai` / `ai-agents` / `chatgpt` / `genai` / `llm`

## 94位 [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view)

God's Eye View: a spy satellite simulator in your browser, except the data is real. Live open source spatial intelligence on a photorealistic 3D globe. Official site: godseyeview.ai

⭐ **69,755 Stars**（+93）　🍴 **13,912 Forks**（+20）　/　🟢 **453 Open Issues**　/　JavaScript

Topics: `3d-globe` / `cesium` / `flight-tracking` / `geospatial` / `geospatial-intelligence` / `gis` / `osint` / `photogrammetry`

## 95位 [openinterpreter/openinterpreter](https://github.com/openinterpreter/openinterpreter)

A coding agent for open models like Kimi K3.1 and GLM 5.3

⭐ **69,099 Stars**（+6）　🍴 **5,957 Forks**（+1）　/　🟢 **39 Open Issues**　/　Rust

Topics: `acp` / `coding-agent` / `deepseek` / `kimi` / `python` / `qwen` / `rust`

## 96位 [coollabsio/coolify](https://github.com/coollabsio/coolify)

An open-source, self-hostable PaaS alternative to Vercel, Heroku & Netlify that lets you easily deploy static sites, databases, full-stack applications and 360+ one-click services on your own servers.

⭐ **68,471 Stars**（+26）　🍴 **6,312 Forks**（+4）　/　🟢 **30 Open Issues**　/　PHP

Topics: `coolify` / `databases` / `deployment` / `docker` / `docker-compose` / `inertiajs` / `laravel` / `mariadb`

## 97位 [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)

DeepTutor: Lifelong Personalized Tutoring. Open-Source Docs:

⭐ **68,271 Stars**（+112）　🍴 **8,274 Forks**（+20）　/　🟢 **506 Open Issues**　/　Python

Topics: `ai-agents` / `ai-tutor` / `clawbot` / `cli-tool` / `deepresearch` / `interactive-learning` / `learning` / `multi-agent-systems`

## 98位 [bradtraversy/design-resources-for-developers](https://github.com/bradtraversy/design-resources-for-developers)

Curated list of design and UI resources from stock photos, web templates, CSS frameworks, UI libraries, tools and much more

⭐ **67,620 Stars**（+9）　🍴 **12,299 Forks**（+1）　/　🟢 **5 Open Issues**　/　不明

Topics: `topicなし`

## 99位 [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)

Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.

⭐ **67,257 Stars**（+180）　🍴 **10,062 Forks**（+26）　/　🟢 **53 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `ai-seo` / `claude` / `claude-code` / `claude-code-plugin` / `claude-skills` / `codex`

## 100位 [xtekky/gpt4free](https://github.com/xtekky/gpt4free)

The official gpt4free repository \| various collection of powerful language models \| opus 4.6 gpt 5.3 kimi 2.5 deepseek v3.2 gemini 3

⭐ **67,234 Stars**（+7）　🍴 **13,406 Forks**（+2）　/　🟢 **9 Open Issues**　/　Python

Topics: `chatbot` / `chatbots` / `chatgpt` / `chatgpt-4` / `chatgpt-api` / `chatgpt-free` / `chatgpt4` / `deepseek`

# 最近プッシュされたMCP・関連ツール候補

スター数ランキングとは別に、最近コードがプッシュされたリポジトリを表示します。古いスター数だけではなく、現在も開発が動いていそうな候補を探すための一覧です。

## プッシュ順 1位 [paperclipai/paperclip](https://github.com/paperclipai/paperclip)

The open-source app everyone uses to manage agents at work

⭐ **123,106 Stars**（+175）　🍴 **20,573 Forks**（+36）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `acpx` / `agent-orchestration` / `agent-skills` / `agentic-ai` / `ai-agents` / `ai-engineering` / `ai-governance` / `ai-tools`

## プッシュ順 2位 [lobehub/lobehub](https://github.com/lobehub/lobehub)

🤯 LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week.

⭐ **86,780 Stars**（+19）　🍴 **16,454 Forks**（+14）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `agent` / `agent-collaboration` / `agent-harness` / `loop-engineering` / `mcp` / `personal-assistant` / `proactive-agent` / `skills`

## プッシュ順 3位 [openclaw/openclaw](https://github.com/openclaw/openclaw)

The AI that really does things. Any OS. Any Platform. The lobster way. 🦞

⭐ **396,471 Stars**（+57）　🍴 **83,255 Forks**（±0）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `ai` / `assistant` / `crustacean` / `molty` / `openclaw` / `own-your-data` / `personal`

## プッシュ順 4位 [stablyai/orca](https://github.com/stablyai/orca)

Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

⭐ **196,630 Stars**（+2,224）　🍴 **12,728 Forks**（+162）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `ade` / `agent-ide` / `ai-agents` / `automation` / `bot` / `claude-code` / `codex` / `ghostty`

## プッシュ順 5位 [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat)

The open-source, self-hosted AI platform. Unified access to OpenAI, Claude, Gemini, DeepSeek, local models & more. Features Agents, Subagents, MCP, Skills, Artifacts, Code Interpreter, Web Search, Memory, Projects, Scheduled Chats, Agent Channels, multimodal chat, Voice & Image Generation, and secure multi-user access. Every AI for Everyone.

⭐ **48,394 Stars**（+36）　🍴 **9,984 Forks**（+9）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `agentic-ai` / `ai` / `ai-agents` / `anthropic` / `artificial-intelligence` / `claude` / `deepseek` / `gemini`

## プッシュ順 6位 [openbot-hub/openbot](https://github.com/openbot-hub/openbot)

OpenBot — Run a team of AI agents on your computer. Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace.

⭐ **18,184 Stars**（+232）　🍴 **1,817 Forks**（+26）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `ai-agents` / `bun` / `codex` / `electron` / `local-first` / `macos` / `solidjs` / `typescript`

## プッシュ順 7位 [nocobase/nocobase](https://github.com/nocobase/nocobase)

NocoBase is the open-source platform for building, running, and evolving business systems with AI. Agents write the code and do the work, NocoBase provides the foundation and governance, and people make the decisions.

⭐ **25,311 Stars**（+1）　🍴 **2,998 Forks**（+1）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `admin-dashboard` / `agent-harness` / `agent-orchestration` / `ai-governance` / `ai-tools` / `coding-agent` / `crm` / `deepseek-harness`

## プッシュ順 8位 [slopus/happy](https://github.com/slopus/happy)

Orchestrate Claude, Codex and Grok in one app. Open-source (MIT), reuses the subscriptions you already pay for.

⭐ **25,131 Stars**（+15）　🍴 **2,179 Forks**（+2）　/　Swift　/　最終プッシュ: 2026-12-19

Topics: `agent-orchestration` / `ai-agents` / `claude-code` / `claude-desktop` / `codex` / `codex-cli` / `coding-agents` / `grok`

## プッシュ順 9位 [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio)

Your AI workspace for models, agents, and productivity.

⭐ **54,572 Stars**（+32）　🍴 **5,420 Forks**（+2）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `agent-skills` / `agent-workspace` / `agentic-workspace` / `ai-agents` / `ai-models` / `ai-productivity` / `ai-workspace` / `computer-use`

## プッシュ順 10位 [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi)

⌥ Coding agent with the IDE wired in. Built by Stencil Labs.

⭐ **41,478 Stars**（+59）　🍴 **4,954 Forks**（+6）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `ai-agent` / `ai-coding-agent` / `anthropic` / `bun` / `claude` / `cli` / `coding-assistant` / `llm`

## プッシュ順 11位 [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)

OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of graph engineering.

⭐ **71,596 Stars**（+15）　🍴 **5,868 Forks**（-4）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `ai` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-skills` / `codex` / `cursor`

## プッシュ順 12位 [pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai)

How Python does AI. Agents, realtime voice, image generation, embeddings. Every model, every interface, typed end to end.

⭐ **21,804 Stars**（+18）　🍴 **3,512 Forks**（+12）　/　Python　/　最終プッシュ: 2026-12-19

Topics: `agent-framework` / `genai` / `harness` / `harness-engineering` / `llm` / `pydantic` / `python`

## プッシュ順 13位 [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft)

SolidCraft: an open-source parametric 3D CAD application built in pure Rust. Desktop, web, and automation through MCP.

⭐ **22,257 Stars**（+98）　🍴 **3,240 Forks**（+18）　/　Rust　/　最終プッシュ: 2026-12-19

Topics: `3d-modeling` / `brep` / `cad` / `egui` / `mcp` / `parametric-cad` / `rust` / `step`

## プッシュ順 14位 [sgl-project/sglang](https://github.com/sgl-project/sglang)

SGLang is a high-performance serving framework for large language models and multimodal models.

⭐ **40,027 Stars**（+24）　🍴 **11,759 Forks**（+26）　/　Python　/　最終プッシュ: 2026-12-19

Topics: `attention` / `blackwell` / `cuda` / `deepseek` / `diffusion` / `glm` / `gpt-oss` / `inference`

## プッシュ順 15位 [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)

~11.8B free tokens a month. 541 providers, 78 with free access. 308 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.

⭐ **95,055 Stars**（+188）　🍴 **15,176 Forks**（+38）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `a2a` / `ai-agents` / `ai-gateway` / `anthropic` / `claude` / `claude-code` / `cline` / `codex`

## プッシュ順 16位 [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code)

An agent-managed museum exhibit, built in Rust with Gajae-Code / LazyCodex — developed and maintained with no human intervention.

⭐ **194,289 Stars**（-32）　🍴 **106,566 Forks**（-25）　/　Rust　/　最終プッシュ: 2026-12-19

Topics: `topicなし`

## プッシュ順 17位 [garrytan/gstack](https://github.com/garrytan/gstack)

Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.

⭐ **145,006 Stars**（+151）　🍴 **21,470 Forks**（-2）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `agent-skills` / `ai-agents` / `claude-code` / `code-review` / `codex`

## プッシュ順 18位 [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

Open-source AI coding agent for terminal, IDE, desktop, browser & chat — MCP, subagents, skills, multi-model (OpenAI/Anthropic/Gemini/Qwen) & SDK.

⭐ **31,483 Stars**（+14）　🍴 **3,666 Forks**（+7）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `agentic` / `ai` / `ai-agent` / `ai-coding` / `cli` / `coding-agent` / `developer-tools` / `llm`

## プッシュ順 19位 [trycua/cua](https://github.com/trycua/cua)

Scale computer-use 2.0 with open-source drivers, cross-OS sandboxes, and benchmarks for training, evaluation, and data generation.

⭐ **36,431 Stars**（+96）　🍴 **2,758 Forks**（+8）　/　Rust　/　最終プッシュ: 2026-12-19

Topics: `agent` / `ai-agent` / `apple` / `computer-use` / `computer-use-agent` / `containerization` / `cua` / `desktop-automation`

## プッシュ順 20位 [mudler/LocalAI](https://github.com/mudler/LocalAI)

LocalAI is the open-source AI engine. Run any model - LLMs, vision, voice, image, video - on any hardware. No GPU required.

⭐ **50,973 Stars**（+20）　🍴 **4,714 Forks**（±0）　/　Go　/　最終プッシュ: 2026-12-19

Topics: `agents` / `ai` / `api` / `audio-generation` / `decentralized` / `distributed` / `image-generation` / `libp2p`

## プッシュ順 21位 [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

⭐ **83,016 Stars**（+155）　🍴 **5,712 Forks**（+12）　/　HTML　/　最終プッシュ: 2026-12-19

Topics: `agent-skills` / `claude-code` / `codex` / `data-visualization` / `diagrams` / `drawio` / `mermaid` / `svg`

## プッシュ順 22位 [mlflow/mlflow](https://github.com/mlflow/mlflow)

The open source AI engineering platform for agents, LLMs, and ML models. MLflow enables teams of all sizes to debug, evaluate, monitor, and optimize production-quality AI applications while controlling costs and managing access to models and data.

⭐ **29,298 Stars**（+4）　🍴 **6,762 Forks**（+3）　/　Python　/　最終プッシュ: 2026-12-19

Topics: `agentops` / `agents` / `ai` / `ai-governance` / `apache-spark` / `evaluation` / `langchain` / `llm-evaluation`

## プッシュ順 23位 [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)

10.1 billion tokens per month. 87 free LLM providers. 1,313 free model endpoints. All behind one /v1 endpoint, plus any custom OpenAI-compatible endpoint. Smart routing, automatic failover, encrypted keys. Personal experimentation only.

⭐ **67,201 Stars**（+358）　🍴 **10,196 Forks**（+73）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `topicなし`

## プッシュ順 24位 [mastra-ai/mastra](https://github.com/mastra-ai/mastra)

Mastra is the modern TypeScript framework for AI-powered applications and agents.

⭐ **30,294 Stars**（+18）　🍴 **3,247 Forks**（+8）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `agents` / `ai` / `chatbots` / `evals` / `javascript` / `llm` / `mcp` / `nextjs`

## プッシュ順 25位 [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

⭐ **85,900 Stars**（+249）　🍴 **7,783 Forks**（+33）　/　Python　/　最終プッシュ: 2026-12-19

Topics: `agent-skills` / `ai-agents` / `artificial-intelligence` / `automation` / `claude-code` / `claude-code-plugin` / `claude-code-skills` / `claude-skills`

## プッシュ順 26位 [getpaseo/paseo](https://github.com/getpaseo/paseo)

Orchestrate multiple coding agents from desktop and mobile

⭐ **28,456 Stars**（+53）　🍴 **3,557 Forks**（+11）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `ade` / `agents` / `android` / `claude-code` / `codex` / `copilot` / `developer-tools` / `hermes`

## プッシュ順 27位 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

The agent that grows with you

⭐ **274,580 Stars**（+322）　🍴 **62,729 Forks**（+65）　/　Python　/　最終プッシュ: 2026-12-19

Topics: `ai` / `ai-agent` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-code` / `codex`

## プッシュ順 28位 [BerriAI/litellm](https://github.com/BerriAI/litellm)

The fastest, litest AI Gateway. Rust core with Python SDK. Call 100+ LLM APIs in OpenAI (or native) format with cost tracking, guardrails, load balancing, and logging [Bedrock, Azure, OpenAI, Anthropic, OpenAI, VertexAI, vLLM, Nvidia NIM]

⭐ **65,339 Stars**（+48）　🍴 **14,227 Forks**（+24）　/　Python　/　最終プッシュ: 2026-12-19

Topics: `ai-gateway` / `anthropic` / `azure-openai` / `bedrock` / `gateway` / `langchain` / `litellm` / `llm`

## プッシュ順 29位 [Yeachan-Heo/oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex)

OmX - Oh My codeX: Your codex is not alone. Add hooks, agent teams, HUDs, and so much more.

⭐ **33,963 Stars**（+1）　🍴 **2,546 Forks**（-3）　/　TypeScript　/　最終プッシュ: 2026-12-19

Topics: `topicなし`

## プッシュ順 30位 [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux)

Open source Ghostty-based macOS terminal with vertical tabs and notifications for AI coding agents. Built for multitasking, organization, and programmability.

⭐ **29,251 Stars**（+12）　🍴 **2,771 Forks**（+5）　/　Swift　/　最終プッシュ: 2026-12-19

Topics: `amp` / `claude-code` / `cli` / `codex` / `coding-agents` / `gemini` / `ghostty` / `macos`

# 検索条件

以下の検索条件でGitHubリポジトリを収集しています。

- "model context protocol" in:name,description,readme stars:>10
- "mcp server" in:name,description,readme stars:>10
- "mcp" "claude" in:name,description,readme stars:>10
- "claude" "mcp" in:name,description,readme stars:>10
- "modelcontextprotocol" in:name,description,readme stars:>10
- "claude code" in:name,description,readme stars:>10
- "claude" "plugin" in:name,description,readme stars:>10
- "claude" "memory" in:name,description,readme stars:>10

<!-- MCP_REPOS_END -->

## 仕組み

```text
GitHub Search API
  ↓
MCP / Claude Code / Model Context Protocol 関連リポジトリを検索
  ↓
スター数・更新日・Fork数・説明文を取得
  ↓
Markdown / CSV を生成
  ↓
GitHub Actionsで毎日自動実行
  ↓
READMEを自動更新
