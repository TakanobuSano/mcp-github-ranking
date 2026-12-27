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
最終更新: **2026-12-28 08:17:21 JST**

MCP関連リポジトリに加え、Claude Code周辺で活用候補になりそうな関連ツールをGitHub Search APIで毎日自動収集してランキング化しています。

Stars / Forks の差分は、UTC基準の前日データ（2026-12-26）との差分です。
CSVには最大500件を保存し、本文では上位100件を表示しています。

> 注意: この一覧はClaude Codeでの動作を保証するものではありません。  
> MCP関連ツールまたはClaude Code関連ツール候補を探すための入口として利用してください。

# 注目MCP・関連ツール候補ランキング

## 1位 [morluto/rea](https://github.com/morluto/rea)

Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:

⭐ **512,690 Stars**（+980）　🍴 **121,628 Forks**（+91）　/　🟢 **1,059 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai` / `android` / `blood` / `claude-code` / `cli` / `cpp` / `dsh-plugin`

## 2位 [public-apis/public-apis](https://github.com/public-apis/public-apis)

A collective list of free APIs

⭐ **506,663 Stars**（+188）　🍴 **57,853 Forks**（+51）　/　🟢 **3,977 Open Issues**　/　Python

Topics: `api` / `apis` / `dataset` / `development` / `free` / `list` / `lists` / `open-source`

## 3位 [openclaw/openclaw](https://github.com/openclaw/openclaw)

The AI that really does things. Any OS. Any Platform. The lobster way. 🦞

⭐ **396,927 Stars**（+54）　🍴 **83,313 Forks**（+3）　/　🟢 **10,284 Open Issues**　/　TypeScript

Topics: `ai` / `assistant` / `crustacean` / `molty` / `openclaw` / `own-your-data` / `personal`

## 4位 [mattpocock/skills](https://github.com/mattpocock/skills)

Skills for Real Engineers. Straight from my .agents directory.

⭐ **358,590 Stars**（+551）　🍴 **30,359 Forks**（+59）　/　🟢 **227 Open Issues**　/　Shell

Topics: `topicなし`

## 5位 [obra/superpowers](https://github.com/obra/superpowers)

An agentic skills framework & software development methodology that works.

⭐ **344,543 Stars**（+427）　🍴 **30,542 Forks**（+61）　/　🟢 **255 Open Issues**　/　Shell

Topics: `ai` / `brainstorming` / `coding` / `obra` / `sdlc` / `skills` / `subagent-driven-development` / `superpowers`

## 6位 [affaan-m/ECC](https://github.com/affaan-m/ECC)

The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.

⭐ **330,417 Stars**（+695）　🍴 **48,125 Forks**（+86）　/　🟢 **297 Open Issues**　/　JavaScript

Topics: `ai-agents` / `anthropic` / `claude` / `claude-code` / `developer-tools` / `llm` / `mcp` / `productivity`

## 7位 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

The agent that grows with you

⭐ **276,682 Stars**（+230）　🍴 **63,583 Forks**（+100）　/　🟢 **59,446 Open Issues**　/　Python

Topics: `ai` / `ai-agent` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-code` / `codex`

## 8位 [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)

A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls.

⭐ **243,463 Stars**（+146）　🍴 **24,235 Forks**（+15）　/　🟢 **142 Open Issues**　/　不明

Topics: `topicなし`

## 9位 [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

⭐ **224,609 Stars**（+298）　🍴 **11,724 Forks**（+21）　/　🟢 **1,188 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `ai-crawler` / `ai-scraping` / `ai-search` / `crawler` / `data-extraction` / `html-to-markdown`

## 10位 [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)

Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.

⭐ **220,556 Stars**（+472）　🍴 **13,119 Forks**（+69）　/　🟢 **488 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `claude` / `claude-code` / `claude-code-plugin` / `cursor-rules` / `developer-tools` / `llm`

## 11位 [stablyai/orca](https://github.com/stablyai/orca)

Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

⭐ **216,973 Stars**（+1,768）　🍴 **14,171 Forks**（+146）　/　🟢 **14,415 Open Issues**　/　TypeScript

Topics: `ade` / `agent-ide` / `ai-agents` / `automation` / `bot` / `claude-code` / `codex` / `ghostty`

## 12位 [anthropics/skills](https://github.com/anthropics/skills)

Public repository for Agent Skills

⭐ **212,818 Stars**（+283）　🍴 **24,823 Forks**（+42）　/　🟢 **1,693 Open Issues**　/　Python

Topics: `agent-skills`

## 13位 [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code)

An agent-managed museum exhibit, built in Rust with Gajae-Code / LazyCodex — developed and maintained with no human intervention.

⭐ **194,035 Stars**（-23）　🍴 **106,376 Forks**（-20）　/　🟢 **1 Open Issues**　/　Rust

Topics: `topicなし`

## 14位 [ollama/ollama](https://github.com/ollama/ollama)

Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.

⭐ **191,621 Stars**（+100）　🍴 **19,939 Forks**（+25）　/　🟢 **5,395 Open Issues**　/　Go

Topics: `deepseek` / `gemma` / `glm` / `go` / `golang` / `gpt-oss` / `llama` / `llm`

## 15位 [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)

AutoGPT gives you a team of AI experts for research, content, sales, and operations. Use the managed platform or self-host with your own infrastructure and model access.

⭐ **188,773 Stars**（+29）　🍴 **45,754 Forks**（+5）　/　🟢 **756 Open Issues**　/　Python

Topics: `agentic-ai` / `agentic-workflow` / `agents` / `ai` / `ai-agent-builder` / `ai-agents` / `artificial-intelligence` / `automation`

## 16位 [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)

A complete AI agency at your fingertips - From frontend wizards to Reddit community ninjas, from whimsy injectors to reality checkers. Each agent is a specialized expert with personality, processes, and proven deliverables.

⭐ **178,370 Stars**（+139）　🍴 **29,180 Forks**（+24）　/　🟢 **299 Open Issues**　/　Shell

Topics: `topicなし`

## 17位 [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)

An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.

⭐ **173,818 Stars**（+877）　🍴 **18,034 Forks**（+86）　/　🟢 **213 Open Issues**　/　Python

Topics: `ai-skills` / `antigravity` / `claude` / `claude-code` / `codex` / `command-line` / `copilot` / `cursor-ai`

## 18位 [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev)

A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience

⭐ **168,078 Stars**（+235）　🍴 **11,989 Forks**（+17）　/　🟢 **634 Open Issues**　/　Rust

Topics: `clash` / `clash-meta` / `clash-verge` / `linux` / `mac` / `mihomo` / `tauri-app` / `windows`

## 19位 [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)

Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, every edge explained, no vector store.

⭐ **165,584 Stars**（+323）　🍴 **16,027 Forks**（+45）　/　🟢 **2,089 Open Issues**　/　Python

Topics: `ai-agents` / `antigravity` / `ast` / `claude-code` / `code-analysis` / `code-search` / `codex` / `cursor`

## 20位 [farion1231/cc-switch](https://github.com/farion1231/cc-switch)

A cross-platform desktop All-in-One assistant for Claude Code, Codex, OpenCode,DeepSeek Harness and more. Only official website: ccswitch.io

⭐ **164,440 Stars**（+187）　🍴 **10,655 Forks**（+11）　/　🟢 **790 Open Issues**　/　Rust

Topics: `ai-tools` / `claude-code` / `codex` / `deepseek-harness` / `desktop-app` / `grok` / `grokbuild` / `hermes`

## 21位 [langgenius/dify](https://github.com/langgenius/dify)

Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.

⭐ **163,833 Stars**（+65）　🍴 **26,012 Forks**（+17）　/　🟢 **1,794 Open Issues**　/　Python

Topics: `agent` / `agentic-ai` / `agentic-framework` / `agentic-workflow` / `ai` / `automation` / `claude` / `deepseek`

## 22位 [anthropics/claude-code](https://github.com/anthropics/claude-code)

Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natural language commands.

⭐ **160,692 Stars**（+121）　🍴 **24,888 Forks**（+13）　/　🟢 **12,673 Open Issues**　/　TypeScript

Topics: `topicなし`

## 23位 [langflow-ai/langflow](https://github.com/langflow-ai/langflow)

Langflow is a powerful tool for building and deploying AI-powered agents and workflows.

⭐ **157,555 Stars**（+20）　🍴 **10,557 Forks**（+7）　/　🟢 **1,603 Open Issues**　/　Python

Topics: `agents` / `chatgpt` / `generative-ai` / `large-language-models` / `multiagent` / `react-flow`

## 24位 [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)

利用 AI 大模型和自动化工作流，根据主题或关键词一键生成高清短视频。Generate HD short videos from a topic or keyword with an automated AI workflow.

⭐ **151,061 Stars**（+112）　🍴 **24,432 Forks**（+25）　/　🟢 **128 Open Issues**　/　Python

Topics: `ai-video-generator` / `content-creation` / `ffmpeg` / `instagram-reels` / `llm` / `python` / `short-video` / `subtitles`

## 25位 [garrytan/gstack](https://github.com/garrytan/gstack)

Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.

⭐ **146,073 Stars**（+135）　🍴 **21,561 Forks**（+23）　/　🟢 **76 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai-agents` / `claude-code` / `code-review` / `codex`

## 26位 [x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)

FULL Augment Code, Claude Code, Cluely, CodeBuddy, Comet, Cursor, Devin AI, Junie, Kiro, Leap.new, Lovable, Manus, NotionAI, Orchids.app, Perplexity, Poke, Qoder, Replit, Same.dev, Trae, Traycer AI, VSCode Agent, Warp.dev, Windsurf, Xcode, Z.ai Code, Dia & v0. (And other Open Sourced) System Prompts, Internal Tools & AI Models

⭐ **145,287 Stars**（+2）　🍴 **34,489 Forks**（-12）　/　🟢 **160 Open Issues**　/　不明

Topics: `ai` / `bolt` / `cluely` / `copilot` / `cursor` / `cursorai` / `devin` / `github-copilot`

## 27位 [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw)

Virtual whiteboard for sketching hand-drawn like diagrams

⭐ **138,206 Stars**（+72）　🍴 **16,780 Forks**（+11）　/　🟢 **3,949 Open Issues**　/　TypeScript

Topics: `canvas` / `collaboration` / `diagrams` / `drawing` / `hacktoberfest` / `productivity` / `whiteboard`

## 28位 [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)

VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, video dubbing, dictation, transcription & audiobook creation in 646 languages.

⭐ **136,543 Stars**（+470）　🍴 **15,330 Forks**（+61）　/　🟢 **6 Open Issues**　/　Python

Topics: `ai` / `audiobook` / `cuda` / `dubbing` / `elevenlabs-alternative` / `huggingface` / `local-first` / `mlx`

## 29位 [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)

Agent skills that give coding agents taste: art direction, reference images and a browser check instead of generic AI pages

⭐ **134,229 Stars**（+346）　🍴 **9,131 Forks**（+25）　/　🟢 **67 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `anti-slop` / `claude-code` / `codex` / `cursor` / `design-system` / `frontend`

## 30位 [pbakaus/impeccable](https://github.com/pbakaus/impeccable)

The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.

⭐ **131,695 Stars**（+430）　🍴 **8,073 Forks**（+43）　/　🟢 **69 Open Issues**　/　Rust

Topics: `agent-skills` / `ai` / `anti-slop` / `design` / `slop`

## 31位 [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)

why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable.

⭐ **129,052 Stars**（+160）　🍴 **7,552 Forks**（+3）　/　🟢 **218 Open Issues**　/　Go

Topics: `ai` / `anthropic` / `caveman` / `claude` / `claude-code` / `llm` / `meme` / `prompt-engineering`

## 32位 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

Production-grade engineering skills for AI coding agents.

⭐ **127,016 Stars**（+125）　🍴 **13,215 Forks**（+19）　/　🟢 **146 Open Issues**　/　JavaScript

Topics: `agent-skills` / `antigravity` / `claude-code` / `codex` / `cursor` / `skills`

## 33位 [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)

Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.

⭐ **126,597 Stars**（+1,510）　🍴 **11,470 Forks**（+115）　/　🟢 **293 Open Issues**　/　Python

Topics: `agent-infrastructure` / `ai-agent` / `ai-search` / `automation` / `bilibili` / `claude-code` / `cli` / `cursor`

## 34位 [paperclipai/paperclip](https://github.com/paperclipai/paperclip)

The open-source app everyone uses to manage agents at work

⭐ **124,796 Stars**（+215）　🍴 **20,824 Forks**（+24）　/　🟢 **7,043 Open Issues**　/　TypeScript

Topics: `acpx` / `agent-orchestration` / `agent-skills` / `agentic-ai` / `ai-agents` / `ai-engineering` / `ai-governance` / `ai-tools`

## 35位 [browser-use/browser-use](https://github.com/browser-use/browser-use)

Stealth browser infrastructure for AI agents.

⭐ **124,509 Stars**（+78）　🍴 **14,002 Forks**（+15）　/　🟢 **542 Open Issues**　/　Python

Topics: `ai-agents` / `ai-tools` / `browser-agent` / `browser-automation` / `browser-infrastructure` / `browser-use` / `cdp` / `cloud-browser`

## 36位 [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)

Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More

⭐ **124,337 Stars**（+89）　🍴 **11,013 Forks**（+26）　/　🟢 **139 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `ai-memory` / `anthropic` / `artificial-intelligence` / `chromadb` / `claude` / `claude-agent-sdk`

## 37位 [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.

⭐ **115,014 Stars**（+594）　🍴 **11,021 Forks**（+112）　/　🟢 **299 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai` / `ai-agents` / `ai-video` / `ai-video-editor` / `animation` / `claude-code` / `ffmpeg`

## 38位 [tt-a1i/archify](https://github.com/tt-a1i/archify)

Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.

⭐ **114,673 Stars**（+271）　🍴 **7,898 Forks**（+32）　/　🟢 **403 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `architecture-diagram` / `claude-code` / `claude-skills` / `code-analysis` / `codex` / `coding-agents`

## 39位 [pingdotgg/t3code](https://github.com/pingdotgg/t3code)

The best way to control Claude Code, Codex and more from any computer or phone

⭐ **114,231 Stars**（+927）　🍴 **18,752 Forks**（+127）　/　🟢 **3,098 Open Issues**　/　TypeScript

Topics: `agent-orchestration` / `agents` / `ai` / `chatgpt` / `claude` / `claude-code` / `code` / `vibe-coding`

## 40位 [nexu-io/open-design](https://github.com/nexu-io/open-design)

The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Create motion, prototypes, websites, apps, dashboards, presentations, images, and videos with your team and AI agents. Share work, exchange feedback, and iterate together in one workspace.

⭐ **113,735 Stars**（+96）　🍴 **12,703 Forks**（+2）　/　🟢 **1,436 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai-design` / `byok` / `claude-code-for-design` / `claude-design` / `codex-design` / `cursor-design` / `deepseek`

## 41位 [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling)

🕷️ The BEST Web Scraping framework that handles everything from a single request to a full-scale crawl! Don't be shy, join here:  and follow here for daily tips and tricks:

⭐ **110,764 Stars**（+109）　🍴 **11,698 Forks**（+15）　/　🟢 **15 Open Issues**　/　Python

Topics: `ai` / `ai-scraping` / `automation` / `crawler` / `crawling` / `crawling-python` / `data` / `data-extraction`

## 42位 [ruvnet/RuView](https://github.com/ruvnet/RuView)

π RuView turns commodity WiFi signals into real-time spatial intelligence, vital sign monitoring, and presence detection — all without a single pixel of video.

⭐ **110,589 Stars**（+78）　🍴 **14,233 Forks**（+14）　/　🟢 **473 Open Issues**　/　Rust

Topics: `claude` / `claude-code` / `esp32` / `firmware` / `home-assistant` / `home-automation` / `iot` / `mcp`

## 43位 [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

An open-source AI agent that brings the power of Gemini directly into your terminal.

⭐ **110,313 Stars**（+31）　🍴 **15,239 Forks**（+15）　/　🟢 **923 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `cli` / `gemini` / `gemini-api` / `mcp-client` / `mcp-server`

## 44位 [microsoft/playwright](https://github.com/microsoft/playwright)

Playwright is a framework for Web Testing and Automation. It allows testing Chromium, Firefox and WebKit with a single API.

⭐ **103,633 Stars**（+111）　🍴 **7,337 Forks**（+13）　/　🟢 **31 Open Issues**　/　TypeScript

Topics: `automation` / `chrome` / `chromium` / `e2e-testing` / `electron` / `end-to-end-testing` / `firefox` / `javascript`

## 45位 [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)

无需其它操作，安装即可免费使用kimi k3.1pro，deepseek v4.1 flash等前沿模型，完全免费不限量，本地 AI 路由网关 + Agent 客户端接管：复用各家客户端登录态，一键为你设备本地的agent接入 170+ 家模型额度，统一 OpenAI / Anthropic / 接口，多账号路由、签到...

⭐ **102,417 Stars**（+265）　🍴 **3,011 Forks**（+10）　/　🟢 **29 Open Issues**　/　JavaScript

Topics: `ai-agents` / `ai-gateway` / `deepseek` / `deepseek-harness` / `desktop-app` / `dsh` / `dsh-plugin` / `extension-marketplace`

## 46位 [OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut)

The open-source CapCut alternative

⭐ **101,205 Stars**（+60）　🍴 **10,171 Forks**（+9）　/　🟢 **391 Open Issues**　/　TypeScript

Topics: `editor` / `oss` / `videoeditor`

## 47位 [KnowifyLab/Understand-Anything](https://github.com/KnowifyLab/Understand-Anything)

Graphs that teach > graphs that impress. Turn any code into an interactive knowledge graph you can explore, search, and ask questions about. Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more.

⭐ **97,934 Stars**（+143）　🍴 **8,297 Forks**（+5）　/　🟢 **344 Open Issues**　/　TypeScript

Topics: `antigravity-skills` / `business-knowledge` / `claude-code` / `claude-skills` / `codebase-analysis` / `codex` / `codex-skills` / `developer-tools-ai-agent`

## 48位 [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)

~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.

⭐ **97,020 Stars**（+287）　🍴 **15,560 Forks**（+70）　/　🟢 **538 Open Issues**　/　TypeScript

Topics: `a2a` / `ai-agents` / `ai-gateway` / `anthropic` / `claude` / `claude-code` / `cline` / `codex`

## 49位 [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)

🙌 OpenHands: AI-Driven Development

⭐ **96,516 Stars**（+81）　🍴 **13,003 Forks**（+16）　/　🟢 **1,529 Open Issues**　/　TypeScript

Topics: `agent` / `artificial-intelligence` / `chatgpt` / `claude-ai` / `cli` / `developer-tools` / `gpt` / `llm`

## 50位 [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

⭐ **96,285 Stars**（+45）　🍴 **14,750 Forks**（+12）　/　🟢 **456 Open Issues**　/　TypeScript

Topics: `agent` / `ai` / `dashboard` / `gemini-cli-extension` / `geopolitics` / `mcp` / `mcp-server` / `monitoring`

## 51位 [puppeteer/puppeteer](https://github.com/puppeteer/puppeteer)

JavaScript API for Chrome and Firefox

⭐ **96,012 Stars**（+4）　🍴 **9,590 Forks**（-1）　/　🟢 **206 Open Issues**　/　TypeScript

Topics: `automation` / `chrome` / `chromium` / `developer-tools` / `firefox` / `headless-chrome` / `node-module` / `testing`

## 52位 [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

Model Context Protocol Reference Servers

⭐ **93,246 Stars**（+43）　🍴 **12,100 Forks**（+7）　/　🟢 **18 Open Issues**　/　TypeScript

Topics: `topicなし`

## 53位 [storybookjs/storybook](https://github.com/storybookjs/storybook)

Storybook is the industry standard workshop for building, documenting, and testing UI components in isolation

⭐ **92,109 Stars**（+3）　🍴 **10,598 Forks**（+8）　/　🟢 **1,871 Open Issues**　/　TypeScript

Topics: `angular` / `components` / `design-systems` / `documentation` / `html` / `javascript` / `react` / `react-native`

## 54位 [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid)

Generation of diagrams like flowcharts or sequence diagrams from text in a similar manner as markdown

⭐ **91,663 Stars**（+14）　🍴 **9,685 Forks**（+3）　/　🟢 **1,355 Open Issues**　/　TypeScript

Topics: `diagrams` / `diagrams-as-code` / `documentation` / `flowchart` / `javascript` / `mindmap` / `typescript` / `uml-diagrams`

## 55位 [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)

Create and edit videos with AI agents. OpenMontage is an open-source video production system that turns plain-language prompts into complete videos, from scripting and animation to voiceovers, editing and final rendering.

⭐ **91,445 Stars**（+218）　🍴 **12,533 Forks**（+39）　/　🟢 **441 Open Issues**　/　Python

Topics: `agent` / `agentic-ai` / `ai` / `claude` / `copilot` / `cursor` / `elevenlabs` / `ffmpeg`

## 56位 [rtk-ai/rtk](https://github.com/rtk-ai/rtk)

CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies

⭐ **91,372 Stars**（+106）　🍴 **5,946 Forks**（+12）　/　🟢 **1,806 Open Issues**　/　Rust

Topics: `agentic-coding` / `ai-coding` / `anthropic` / `claude-code` / `cli` / `command-line-tool` / `cost-reduction` / `developer-tools`

## 57位 [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)

A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings

⭐ **90,583 Stars**（+182）　🍴 **6,250 Forks**（+22）　/　🟢 **67 Open Issues**　/　JavaScript

Topics: `topicなし`

## 58位 [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)

Official Crawl4AI Cloud: a hosted web scraping, extraction, and search API for AI agents. Free API key, 1,000 credits a month, no card. Fully open source: this repo is the Apache-2.0 crawler that powers it, and you can self-host it.

⭐ **89,495 Stars**（+33）　🍴 **9,414 Forks**（+12）　/　🟢 **469 Open Issues**　/　Python

Topics: `ai` / `ai-agents` / `crawl4ai-cloud` / `crawler` / `data-extraction` / `llm` / `markdown` / `mcp`

## 59位 [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat)

✨ Zero-config AI chat assistant. No API key needed — sign up and instantly chat with GPT-5, Claude 4, Gemini 2.5, DeepSeek & 100+ top models. Pay-as-you-go save...

⭐ **88,972 Stars**（-5）　🍴 **58,085 Forks**（-12）　/　🟢 **902 Open Issues**　/　TypeScript

Topics: `calclaude` / `claude` / `cross-platform` / `desktop` / `fe` / `gemini` / `gemini-pro` / `gemini-server`

## 60位 [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

⭐ **88,129 Stars**（+282）　🍴 **7,831 Forks**（+25）　/　🟢 **62 Open Issues**　/　Python

Topics: `agent-skills` / `ai-agent` / `artificial-intelligence` / `automation` / `claude-code-plugin` / `claude-code-skills` / `claude-skills` / `codex`

## 61位 [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)

AI turns documents or topics into real, native PowerPoint decks—with native shapes, transitions and animations, data-backed charts and tables on demand, audio narration from speaker notes, and support for your own .pptx templates. · by Hugo He

⭐ **87,221 Stars**（+183）　🍴 **6,693 Forks**（+7）　/　🟢 **2 Open Issues**　/　Python

Topics: `ai-agent` / `aippt` / `office` / `powerpoint` / `powerpoint-generation` / `ppt` / `pptx` / `presentation`

## 62位 [lobehub/lobehub](https://github.com/lobehub/lobehub)

🤯 LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week.

⭐ **86,967 Stars**（+15）　🍴 **16,513 Forks**（+6）　/　🟢 **1,384 Open Issues**　/　TypeScript

Topics: `agent` / `agent-collaboration` / `agent-harness` / `loop-engineering` / `mcp` / `personal-assistant` / `proactive-agent` / `skills`

## 63位 [bytedance/deer-flow](https://github.com/bytedance/deer-flow)

An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.

⭐ **86,837 Stars**（+29）　🍴 **12,417 Forks**（+20）　/　🟢 **1,227 Open Issues**　/　Python

Topics: `agent` / `agentic` / `agentic-framework` / `agentic-workflow` / `ai` / `ai-agents` / `deep-research` / `harness`

## 64位 [storytold/photocraft](https://github.com/storytold/photocraft)

PhotoCraft: An open-source photo editor written from scratch in pure Rust

⭐ **86,323 Stars**（+176）　🍴 **14,881 Forks**（+6）　/　🟢 **9,261 Open Issues**　/　Rust

Topics: `art` / `image-editing` / `image-editing-software` / `image-editor` / `images` / `photo-editing` / `rust`

## 65位 [laravel/laravel](https://github.com/laravel/laravel)

Laravel is a web application framework with expressive, elegant syntax. We’ve already laid the foundation for your next big idea — freeing you to create without sweating the small things.

⭐ **85,742 Stars**（+30）　🍴 **24,636 Forks**（-1）　/　🟢 **31 Open Issues**　/　Blade

Topics: `framework` / `laravel` / `php`

## 66位 [unslothai/unsloth](https://github.com/unslothai/unsloth)

Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.

⭐ **85,460 Stars**（+118）　🍴 **8,030 Forks**（+17）　/　🟢 **1,143 Open Issues**　/　Python

Topics: `agent` / `ai` / `chatgpt` / `deepseek` / `fine-tuning` / `gemma` / `image-generation` / `llama`

## 67位 [ruvnet/ruflo](https://github.com/ruvnet/ruflo)

🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive me...

⭐ **85,441 Stars**（+96）　🍴 **10,039 Forks**（+15）　/　🟢 **714 Open Issues**　/　TypeScript

Topics: `agent-memory` / `agent-orchestration` / `agentic-ai` / `agentic-workflow` / `ai-agents` / `autonomous-agents` / `claude` / `claude-code`

## 68位 [blader/humanizer](https://github.com/blader/humanizer)

Agent skill that removes signs of AI-generated writing from text

⭐ **84,982 Stars**（+293）　🍴 **6,785 Forks**（+25）　/　🟢 **18 Open Issues**　/　Python

Topics: `agent-skills` / `ai-humanizer` / `ai-writing` / `chatgpt` / `claude` / `claude-code` / `codex` / `cursor`

## 69位 [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)

Learn AI Engineering! Learn it. Build it. Ship it for others.

⭐ **84,399 Stars**（+74）　🍴 **15,269 Forks**（+13）　/　🟢 **93 Open Issues**　/　Python

Topics: `agent-swarm` / `agents` / `ai` / `ai-agents` / `ai-engineering` / `computer-vision` / `course` / `deep-learning`

## 70位 [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

⭐ **84,344 Stars**（+151）　🍴 **5,701 Forks**（+15）　/　🟢 **39 Open Issues**　/　HTML

Topics: `agent-skills` / `claude-code` / `codex` / `data-visualization` / `diagrams` / `drawio` / `mermaid` / `svg`

## 71位 [usestrix/strix](https://github.com/usestrix/strix)

Open-source AI penetration testing tool to find and fix your app’s vulnerabilities.

⭐ **82,727 Stars**（+363）　🍴 **9,761 Forks**（+73）　/　🟢 **792 Open Issues**　/　Python

Topics: `agents` / `ai-hacking` / `ai-penetration-testing` / `ai-pentesting` / `ai-security` / `artificial-intelligence` / `bug-bounty` / `code-quality`

## 72位 [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)

Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers. Library, proxy, MCP server.

⭐ **82,674 Stars**（+39）　🍴 **6,579 Forks**（+6）　/　🟢 **436 Open Issues**　/　Python

Topics: `agent` / `ai` / `anthropic` / `claude-code` / `compression` / `context-engineering` / `context-window` / `cursor`

## 73位 [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)

Use Claude Code, Codex, Antigravity, VSCode, Pi, and OpenCode (and 6 other harnesses) for free (1.3B+ free tokens) from your terminal, app, IDE, or phone, and now from the browser with native browser sessions (multi-harness + multi-model) like OpenClaw (voice supported + ToS friendly)

⭐ **82,392 Stars**（+183）　🍴 **12,691 Forks**（+36）　/　🟢 **567 Open Issues**　/　Python

Topics: `topicなし`

## 74位 [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)

Bash is all you need -  A nano claude code–like 「agent harness」, built from 0 to 1

⭐ **82,093 Stars**（+25）　🍴 **13,018 Forks**（+6）　/　🟢 **137 Open Issues**　/　Python

Topics: `agent` / `agent-development` / `ai-agent` / `claude` / `claude-code` / `educational` / `llm` / `python`

## 75位 [netdata/netdata](https://github.com/netdata/netdata)

Full-stack observability · Metrics · Logs · Traces · Flows · Topology · Infrastructure · APM · NPM · DBM · RUM · Synthetics · Cloud · AI SRE · OpenTelemetry · SNMP · NetFlow/IPFIX/sFlow · IPMI · Redfish · 2000+ integrations

⭐ **82,059 Stars**（+8）　🍴 **6,800 Forks**（-1）　/　🟢 **487 Open Issues**　/　Go

Topics: `ai` / `anomaly-detection` / `dashboard` / `data-visualization` / `database` / `devops` / `docker` / `grafana`

## 76位 [abi/screenshot-to-code](https://github.com/abi/screenshot-to-code)

Drop in a screenshot and convert it to clean code (HTML/Tailwind/React/Vue)

⭐ **81,955 Stars**（+8）　🍴 **9,999 Forks**（-1）　/　🟢 **153 Open Issues**　/　Python

Topics: `topicなし`

## 77位 [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)

dsh-go — DeepSeek Harness Claude Code Codex Antigravity等Agent装进口袋：手机本机运行，也能遥控你的电脑。

⭐ **81,736 Stars**（+1,842）　🍴 **3,402 Forks**（+68）　/　🟢 **2,188 Open Issues**　/　Dart

Topics: `ai-agent` / `android` / `android-app` / `coding-agent` / `deepseek` / `deepseek-harness` / `dsh` / `dsh-plugin`

## 78位 [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)

Pre-indexed code knowledge graph, auto syncs on code changes, for Claude Code, Codex, Gemini, Cursor, OpenCode, AntiGravity, Kiro, CoPilot, and Hermes Agent — fewer tokens, fewer tool calls, 100% local

⭐ **81,292 Stars**（+62）　🍴 **5,433 Forks**（+8）　/　🟢 **443 Open Issues**　/　TypeScript

Topics: `topicなし`

## 79位 [eternity4719/HowToLiveBetter](https://github.com/eternity4719/HowToLiveBetter)

高性价比人生指南: 长寿防病、急救、省钱理财、法律红线、失业与工伤、医保社保、恋爱婚育、怀孕育儿、创业与做平台合规、出国与技能。每条写明成本、收益、证据等级和原始出处，只引期刊论文与官方文件。

⭐ **80,251 Stars**（+85）　🍴 **7,114 Forks**（+13）　/　🟢 **15 Open Issues**　/　HTML

Topics: `topicなし`

## 80位 [tw93/Mole](https://github.com/tw93/Mole)

🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running like new. Fast CLI, plus native Mac and Windows apps.

⭐ **79,247 Stars**（+103）　🍴 **2,927 Forks**（+8）　/　🟢 **9 Open Issues**　/　Shell

Topics: `analyzer` / `appcleaner` / `clean` / `cleaner` / `cleanmymac` / `command-line` / `daisydisk` / `deepseek-harness`

## 81位 [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)

LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。  LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashbo...

⭐ **78,877 Stars**（+63）　🍴 **60,439 Forks**（+10）　/　🟢 **49 Open Issues**　/　Python

Topics: `a-stock` / `ai-agent` / `aigc` / `desktop-app` / `electron` / `equity-research` / `hk-stock` / `llm`

## 82位 [nestjs/nest](https://github.com/nestjs/nest)

A progressive TypeScript framework for Node.js backends: from a small API in one file to efficient, scalable, enterprise-grade systems 🚀

⭐ **77,511 Stars**（+22）　🍴 **8,613 Forks**（+3）　/　🟢 **107 Open Issues**　/　TypeScript

Topics: `framework` / `hacktoberfest` / `javascript` / `javascript-framework` / `microservices` / `nest` / `nestjs` / `node`

## 83位 [openbq-org/OpenBB](https://github.com/openbq-org/OpenBB)

Open Data Platform for analysts, quants and AI agents.

⭐ **77,067 Stars**（+64）　🍴 **8,103 Forks**（+10）　/　🟢 **149 Open Issues**　/　Python

Topics: `ai` / `crypto` / `derivatives` / `economics` / `equity` / `finance` / `fixed-income` / `machine-learning`

## 84位 [hindsightai/hindsight](https://github.com/hindsightai/hindsight)

Hindsight: Agent Memory That Learns

⭐ **76,745 Stars**（+138）　🍴 **9,319 Forks**（+7）　/　🟢 **303 Open Issues**　/　Python

Topics: `agentic-ai` / `agents` / `ai-memory` / `memory`

## 85位 [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

from vibe coding to agentic engineering - practice makes claude perfect

⭐ **76,423 Stars**（+274）　🍴 **7,371 Forks**（+18）　/　🟢 **86 Open Issues**　/　HTML

Topics: `agentic-ai` / `agentic-coding` / `agentic-engineering` / `agentic-workflow` / `ai` / `ai-agents` / `anthropic` / `best-practices`

## 86位 [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

"CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub:

⭐ **76,134 Stars**（+170）　🍴 **6,866 Forks**（+16）　/　🟢 **446 Open Issues**　/　Python

Topics: `topicなし`

## 87位 [Eugeny/tabby](https://github.com/Eugeny/tabby)

A terminal for a more modern age

⭐ **75,988 Stars**（+7）　🍴 **4,411 Forks**（+3）　/　🟢 **2,818 Open Issues**　/　TypeScript

Topics: `serial` / `ssh-client` / `telnet-client` / `terminal` / `terminal-emulators`

## 88位 [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks)

Leaked system prompts of ChatGPT, Claude, Gemini and more. The hidden system prompt of every popular chatbot, in full, every version since May 2025. Also Anthropic Claude Code, OpenAI Codex, Google Antigravity, xAI Grok, Meta Muse, Moonshot Kimi, Alibaba Qwen, Z.ai GLM ZCode, MiniMax, Cursor, Perplexity, DeepSeek and 30+ others. Updated daily.

⭐ **75,446 Stars**（+64）　🍴 **12,237 Forks**（+8）　/　🟢 **26 Open Issues**　/　JavaScript

Topics: `ai` / `ai-agents` / `ai-prompts` / `anthropic` / `chatbot` / `chatgpt` / `claude` / `claude-code`

## 89位 [thedaviddias/Front-End-Checklist](https://github.com/thedaviddias/Front-End-Checklist)

🗂 The essential checklist for modern web development, for humans and AI agents

⭐ **75,097 Stars**（+4）　🍴 **6,772 Forks**（±0）　/　🟢 **37 Open Issues**　/　MDX

Topics: `ai-agent` / `ai-agents` / `checklist` / `css` / `front-end-developer-tool` / `front-end-development` / `frontend` / `guidelines`

## 90位 [Nutlope/hallmark](https://github.com/Nutlope/hallmark)

Anti-AI-slop design skill for Claude Code, Cursor, and Codex.

⭐ **73,162 Stars**（+226）　🍴 **4,279 Forks**（+32）　/　🟢 **102 Open Issues**　/　CSS

Topics: `topicなし`

## 91位 [docling-project/docling](https://github.com/docling-project/docling)

Get your documents ready for gen AI

⭐ **72,499 Stars**（+36）　🍴 **5,800 Forks**（+16）　/　🟢 **1,582 Open Issues**　/　Python

Topics: `ai` / `convert` / `document-parser` / `document-parsing` / `documents` / `docx` / `html` / `markdown`

## 92位 [cline/cline](https://github.com/cline/cline)

Autonomous coding agent as an SDK, IDE extension, or CLI assistant.

⭐ **72,397 Stars**（+23）　🍴 **8,271 Forks**（+17）　/　🟢 **1,922 Open Issues**　/　TypeScript

Topics: `topicなし`

## 93位 [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)

OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of graph engineering.

⭐ **71,651 Stars**（-5）　🍴 **5,858 Forks**（+2）　/　🟢 **2,402 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-skills` / `codex` / `cursor`

## 94位 [mem0ai/mem0](https://github.com/mem0ai/mem0)

The Memory Layer for AI Agents - Drop-in memory infrastructure for AI agents and apps. Context that persists. Built for production.

⭐ **71,047 Stars**（+31）　🍴 **8,518 Forks**（+9）　/　🟢 **1,301 Open Issues**　/　Python

Topics: `agentic-memory` / `agentic-memory-system` / `agents` / `ai` / `ai-agents` / `chatgpt` / `genai` / `llm`

## 95位 [Niko1221/Strata](https://github.com/Niko1221/Strata)

Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware.

⭐ **70,358 Stars**（+614）　🍴 **7,899 Forks**（+52）　/　🟢 **2,540 Open Issues**　/　C++

Topics: `topicなし`

## 96位 [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view)

God's Eye View: a spy satellite simulator in your browser, except the data is real. Live open source spatial intelligence on a photorealistic 3D globe. Official site: godseyeview.ai

⭐ **70,329 Stars**（+75）　🍴 **14,016 Forks**（+16）　/　🟢 **433 Open Issues**　/　JavaScript

Topics: `3d-globe` / `cesium` / `flight-tracking` / `geospatial` / `geospatial-intelligence` / `gis` / `osint` / `photogrammetry`

## 97位 [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)

10.1 billion tokens per month. 87 free LLM providers. 1,313 free model endpoints. All behind one /v1 endpoint, plus any custom OpenAI-compatible endpoint. Smart routing, automatic failover, encrypted keys. Personal experimentation only.

⭐ **69,700 Stars**（+366）　🍴 **10,755 Forks**（+85）　/　🟢 **78 Open Issues**　/　TypeScript

Topics: `topicなし`

## 98位 [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)

DeepTutor: Lifelong Personalized Tutoring. Open-Source Home:

⭐ **69,474 Stars**（+147）　🍴 **8,432 Forks**（+15）　/　🟢 **639 Open Issues**　/　Python

Topics: `ai-agents` / `ai-tutor` / `clawbot` / `cli-tool` / `deepresearch` / `interactive-learning` / `learning` / `multi-agent-systems`

## 99位 [openinterpreter/openinterpreter](https://github.com/openinterpreter/openinterpreter)

A coding agent for open models like Kimi K3.1 and GLM 5.3

⭐ **69,132 Stars**（+6）　🍴 **5,958 Forks**（+3）　/　🟢 **49 Open Issues**　/　Rust

Topics: `acp` / `coding-agent` / `deepseek` / `kimi` / `python` / `qwen` / `rust`

## 100位 [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)

Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.

⭐ **68,848 Stars**（+201）　🍴 **10,322 Forks**（+34）　/　🟢 **109 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `ai-seo` / `claude` / `claude-code` / `claude-code-plugin` / `claude-skills` / `codex`

# 最近プッシュされたMCP・関連ツール候補

スター数ランキングとは別に、最近コードがプッシュされたリポジトリを表示します。古いスター数だけではなく、現在も開発が動いていそうな候補を探すための一覧です。

## プッシュ順 1位 [yetone/magpie](https://github.com/yetone/magpie)

Pool every plan you pay for — Claude, ChatGPT, Copilot, GLM Coding Plan, Kimi Code and more — and use them in any agent: Claude Code, Codex, Claude Desktop… When one runs out, the next takes over.

⭐ **52,777 Stars**（+217）　🍴 **5,052 Forks**（+28）　/　Go　/　最終プッシュ: 2026-12-27

Topics: `ai-agents` / `chatgpt` / `claude` / `claude-code` / `codex` / `deepseek` / `gemini-cli` / `github-copilot`

## プッシュ順 2位 [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux)

Open source Ghostty-based macOS terminal with vertical tabs and notifications for AI coding agents. Built for multitasking, organization, and programmability.

⭐ **29,334 Stars**（+3）　🍴 **2,792 Forks**（+2）　/　Swift　/　最終プッシュ: 2026-12-27

Topics: `amp` / `claude-code` / `cli` / `codex` / `coding-agents` / `gemini` / `ghostty` / `macos`

## プッシュ順 3位 [nocobase/nocobase](https://github.com/nocobase/nocobase)

NocoBase is the open-source foundation for building business software with AI.  With 30+ built-in enterprise capabilities including authentication, permissions, organization management, and approvals, coding agents ship faster and more reliably.

⭐ **25,419 Stars**（+14）　🍴 **3,009 Forks**（+4）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `admin-dashboard` / `agent-harness` / `agent-orchestration` / `ai-governance` / `ai-tools` / `coding-agent` / `crm` / `deepseek-harness`

## プッシュ順 4位 [stablyai/orca](https://github.com/stablyai/orca)

Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

⭐ **216,973 Stars**（+1,768）　🍴 **14,171 Forks**（+146）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `ade` / `agent-ide` / `ai-agents` / `automation` / `bot` / `claude-code` / `codex` / `ghostty`

## プッシュ順 5位 [openclaw/openclaw](https://github.com/openclaw/openclaw)

The AI that really does things. Any OS. Any Platform. The lobster way. 🦞

⭐ **396,927 Stars**（+54）　🍴 **83,313 Forks**（+3）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `ai` / `assistant` / `crustacean` / `molty` / `openclaw` / `own-your-data` / `personal`

## プッシュ順 6位 [twentyhq/twenty](https://github.com/twentyhq/twenty)

The open alternative to Salesforce, designed for AI.

⭐ **62,826 Stars**（+52）　🍴 **10,591 Forks**（+15）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `crm` / `crm-system` / `customer` / `good-first-issue` / `graphql` / `hacktoberfest` / `javascript` / `marketing`

## プッシュ順 7位 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

The agent that grows with you

⭐ **276,682 Stars**（+230）　🍴 **63,583 Forks**（+100）　/　Python　/　最終プッシュ: 2026-12-27

Topics: `ai` / `ai-agent` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-code` / `codex`

## プッシュ順 8位 [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)

~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.

⭐ **97,020 Stars**（+287）　🍴 **15,560 Forks**（+70）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `a2a` / `ai-agents` / `ai-gateway` / `anthropic` / `claude` / `claude-code` / `cline` / `codex`

## プッシュ順 9位 [jdx/mise](https://github.com/jdx/mise)

dev tools, env vars, task runner

⭐ **37,483 Stars**（前日なし）　🍴 **1,586 Forks**（前日なし）　/　Rust　/　最終プッシュ: 2026-12-27

Topics: `topicなし`

## プッシュ順 10位 [paperclipai/paperclip](https://github.com/paperclipai/paperclip)

The open-source app everyone uses to manage agents at work

⭐ **124,796 Stars**（+215）　🍴 **20,824 Forks**（+24）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `acpx` / `agent-orchestration` / `agent-skills` / `agentic-ai` / `ai-agents` / `ai-engineering` / `ai-governance` / `ai-tools`

## プッシュ順 11位 [pingdotgg/t3code](https://github.com/pingdotgg/t3code)

The best way to control Claude Code, Codex and more from any computer or phone

⭐ **114,231 Stars**（+927）　🍴 **18,752 Forks**（+127）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `agent-orchestration` / `agents` / `ai` / `chatgpt` / `claude` / `claude-code` / `code` / `vibe-coding`

## プッシュ順 12位 [trycua/cua](https://github.com/trycua/cua)

Scale computer-use 2.0 with open-source drivers, cross-OS sandboxes, and benchmarks for training, evaluation, and data generation.

⭐ **37,229 Stars**（+72）　🍴 **2,838 Forks**（+7）　/　Rust　/　最終プッシュ: 2026-12-27

Topics: `agent` / `ai-agent` / `apple` / `computer-use` / `computer-use-agent` / `containerization` / `cua` / `desktop-automation`

## プッシュ順 13位 [storytold/photocraft](https://github.com/storytold/photocraft)

PhotoCraft: An open-source photo editor written from scratch in pure Rust

⭐ **86,323 Stars**（+176）　🍴 **14,881 Forks**（+6）　/　Rust　/　最終プッシュ: 2026-12-27

Topics: `art` / `image-editing` / `image-editing-software` / `image-editor` / `images` / `photo-editing` / `rust`

## プッシュ順 14位 [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)

Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More

⭐ **124,337 Stars**（+89）　🍴 **11,013 Forks**（+26）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `ai` / `ai-agents` / `ai-memory` / `anthropic` / `artificial-intelligence` / `chromadb` / `claude` / `claude-agent-sdk`

## プッシュ順 15位 [xtekky/gpt4free](https://github.com/xtekky/gpt4free)

The official gpt4free repository \| various collection of powerful language models \| opus 4.6 gpt 5.3 kimi 2.5 deepseek v3.2 gemini 3

⭐ **67,273 Stars**（+8）　🍴 **13,406 Forks**（+2）　/　Python　/　最終プッシュ: 2026-12-27

Topics: `chatbot` / `chatbots` / `chatgpt` / `chatgpt-4` / `chatgpt-api` / `chatgpt-free` / `chatgpt4` / `deepseek`

## プッシュ順 16位 [openbot-hub/openbot](https://github.com/openbot-hub/openbot)

OpenBot — Run a team of AI agents on your computer. Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace.

⭐ **19,800 Stars**（+189）　🍴 **1,974 Forks**（+16）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `ai-agents` / `bun` / `codex` / `electron` / `local-first` / `macos` / `solidjs` / `typescript`

## プッシュ順 17位 [modelscope/FunASR](https://github.com/modelscope/FunASR)

Open-source speech recognition toolkit for training, inference, streaming ASR, VAD, punctuation, speaker diarization pipelines, and OpenAI-compatible/MCP serving.

⭐ **21,485 Stars**（+13）　🍴 **2,215 Forks**（+5）　/　Python　/　最終プッシュ: 2026-12-27

Topics: `asr` / `audio` / `chinese` / `emotion-recognition` / `funasr` / `mcp-server` / `multilingual-asr` / `openai-compatible-api`

## プッシュ順 18位 [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

Open-source AI coding agent for terminal, IDE, desktop, browser & chat — MCP, subagents, skills, multi-model (OpenAI/Anthropic/Gemini/Qwen) & SDK.

⭐ **31,617 Stars**（+14）　🍴 **3,678 Forks**（+7）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `agentic` / `ai` / `ai-agent` / `ai-coding` / `cli` / `coding-agent` / `developer-tools` / `llm`

## プッシュ順 19位 [bytedance/deer-flow](https://github.com/bytedance/deer-flow)

An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.

⭐ **86,837 Stars**（+29）　🍴 **12,417 Forks**（+20）　/　Python　/　最終プッシュ: 2026-12-27

Topics: `agent` / `agentic` / `agentic-framework` / `agentic-workflow` / `ai` / `ai-agents` / `deep-research` / `harness`

## プッシュ順 20位 [pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai)

How Python does AI. Agents, realtime voice, image generation, embeddings. Every model, every interface, typed end to end.

⭐ **21,972 Stars**（+19）　🍴 **3,619 Forks**（+13）　/　Python　/　最終プッシュ: 2026-12-27

Topics: `agent-framework` / `genai` / `harness` / `harness-engineering` / `llm` / `pydantic` / `python`

## プッシュ順 21位 [morluto/rea](https://github.com/morluto/rea)

Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:

⭐ **512,690 Stars**（+980）　🍴 **121,628 Forks**（+91）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `agent-skills` / `ai` / `android` / `blood` / `claude-code` / `cli` / `cpp` / `dsh-plugin`

## プッシュ順 22位 [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

Autonomous Hacking Agent for Red Team

⭐ **26,156 Stars**（+1,750）　🍴 **4,538 Forks**（+359）　/　Python　/　最終プッシュ: 2026-12-27

Topics: `agent` / `ai` / `ai-penetration-testing` / `aof` / `autonomous-exploit-testing` / `cybersecurity` / `generative-ai` / `hacking`

## プッシュ順 23位 [kortix-ai/CompanyOS](https://github.com/kortix-ai/CompanyOS)

Kortix CompanyOS – the open-source operating system for the AI-native company. Connect every data source, orchestrate agents, and keep their skills, memory and connectors in one git repo you own. Any model, in our cloud or yours.

⭐ **20,980 Stars**（+5）　🍴 **3,485 Forks**（-1）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `agent-orchestration` / `agent-platform` / `agentic-ai` / `ai` / `ai-agents` / `ai-assistant` / `ai-workspace` / `claude-cowork-alternative`

## プッシュ順 24位 [sgl-project/sglang](https://github.com/sgl-project/sglang)

SGLang is a high-performance serving framework for large language models and multimodal models.

⭐ **40,247 Stars**（+18）　🍴 **12,070 Forks**（+44）　/　Python　/　最終プッシュ: 2026-12-27

Topics: `attention` / `blackwell` / `cuda` / `deepseek` / `diffusion` / `glm` / `gpt-oss` / `inference`

## プッシュ順 25位 [prisma/orm](https://github.com/prisma/orm)

The Prisma ORM: write your application in TypeScript with human-readable queries instead of SQL. Host your database on Prisma Postgres and your app on Prisma Compute.

⭐ **47,777 Stars**（+6）　🍴 **2,626 Forks**（+1）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `cockroachdb` / `database` / `javascript` / `loggy-core` / `loggy-terminal` / `mariadb` / `mongodb` / `mssql`

## プッシュ順 26位 [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code)

An agent-managed museum exhibit, built in Rust with Gajae-Code / LazyCodex — developed and maintained with no human intervention.

⭐ **194,035 Stars**（-23）　🍴 **106,376 Forks**（-20）　/　Rust　/　最終プッシュ: 2026-12-27

Topics: `topicなし`

## プッシュ順 27位 [different-ai/openwork](https://github.com/different-ai/openwork)

The open-source alternative to Anthropic Work Suite (Claude Cowork, Duet, Claude Tag)

⭐ **24,896 Stars**（+2）　🍴 **2,563 Forks**（+4）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `ai-agent` / `ai-agents` / `claude-cowork` / `claude-cowork-alternative` / `claude-desktop` / `desktop-app` / `local-llm` / `mcp`

## プッシュ順 28位 [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat)

The open-source, self-hosted AI platform. Unified access to OpenAI, Claude, Gemini, DeepSeek, local models & more. Features Agents, Subagents, MCP, Skills, Artifacts, Code Interpreter, Web Search, Memory, Projects, Scheduled Chats, Agent Channels, multimodal chat, Voice & Image Generation, and secure multi-user access. Every AI for Everyone.

⭐ **48,657 Stars**（+24）　🍴 **10,031 Forks**（+2）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `agentic-ai` / `ai` / `ai-agents` / `anthropic` / `artificial-intelligence` / `claude` / `deepseek` / `gemini`

## プッシュ順 29位 [garrytan/gbrain](https://github.com/garrytan/gbrain)

Garry's Opinionated OpenClaw/Hermes Agent Brain

⭐ **34,878 Stars**（+116）　🍴 **5,151 Forks**（+13）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `topicなし`

## プッシュ順 30位 [garrytan/gstack](https://github.com/garrytan/gstack)

Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.

⭐ **146,073 Stars**（+135）　🍴 **21,561 Forks**（+23）　/　TypeScript　/　最終プッシュ: 2026-12-27

Topics: `agent-skills` / `ai-agents` / `claude-code` / `code-review` / `codex`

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
