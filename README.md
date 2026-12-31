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
最終更新: **2027-01-01 08:17:19 JST**

MCP関連リポジトリに加え、Claude Code周辺で活用候補になりそうな関連ツールをGitHub Search APIで毎日自動収集してランキング化しています。

Stars / Forks の差分は、UTC基準の前日データ（2026-12-30）との差分です。
CSVには最大500件を保存し、本文では上位100件を表示しています。

> 注意: この一覧はClaude Codeでの動作を保証するものではありません。  
> MCP関連ツールまたはClaude Code関連ツール候補を探すための入口として利用してください。

# 注目MCP・関連ツール候補ランキング

## 1位 [morluto/rea](https://github.com/morluto/rea)

Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:

⭐ **518,332 Stars**（+1,184）　🍴 **122,396 Forks**（+142）　/　🟢 **1,100 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai` / `android` / `blood` / `claude-code` / `cli` / `cpp` / `dsh-plugin`

## 2位 [public-apis/public-apis](https://github.com/public-apis/public-apis)

A collective list of free APIs

⭐ **507,590 Stars**（+198）　🍴 **58,140 Forks**（+65）　/　🟢 **4,240 Open Issues**　/　Python

Topics: `api` / `apis` / `dataset` / `development` / `free` / `list` / `lists` / `open-source`

## 3位 [openclaw/openclaw](https://github.com/openclaw/openclaw)

The AI that really does things. Any OS. Any Platform. The lobster way. 🦞

⭐ **397,208 Stars**（+72）　🍴 **83,348 Forks**（+15）　/　🟢 **10,216 Open Issues**　/　TypeScript

Topics: `ai` / `assistant` / `crustacean` / `molty` / `openclaw` / `own-your-data` / `personal`

## 4位 [mattpocock/skills](https://github.com/mattpocock/skills)

Skills for Real Engineers. Straight from my .agents directory.

⭐ **363,566 Stars**（+1,238）　🍴 **30,738 Forks**（+103）　/　🟢 **248 Open Issues**　/　Shell

Topics: `topicなし`

## 5位 [obra/superpowers](https://github.com/obra/superpowers)

An agentic skills framework & software development methodology that works.

⭐ **346,561 Stars**（+476）　🍴 **30,704 Forks**（+41）　/　🟢 **257 Open Issues**　/　Shell

Topics: `ai` / `brainstorming` / `coding` / `obra` / `sdlc` / `skills` / `subagent-driven-development` / `superpowers`

## 6位 [affaan-m/ECC](https://github.com/affaan-m/ECC)

The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.

⭐ **332,696 Stars**（+462）　🍴 **48,388 Forks**（+59）　/　🟢 **339 Open Issues**　/　JavaScript

Topics: `ai-agents` / `anthropic` / `claude` / `claude-code` / `developer-tools` / `llm` / `mcp` / `productivity`

## 7位 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

The agent that grows with you

⭐ **278,570 Stars**（+385）　🍴 **64,036 Forks**（+89）　/　🟢 **57,000 Open Issues**　/　Python

Topics: `ai` / `ai-agent` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-code` / `codex`

## 8位 [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)

A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls.

⭐ **244,305 Stars**（+175）　🍴 **24,293 Forks**（+16）　/　🟢 **143 Open Issues**　/　不明

Topics: `topicなし`

## 9位 [stablyai/orca](https://github.com/stablyai/orca)

Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

⭐ **228,238 Stars**（+2,430）　🍴 **14,932 Forks**（+181）　/　🟢 **15,258 Open Issues**　/　TypeScript

Topics: `ade` / `agent-ide` / `ai-agents` / `automation` / `bot` / `claude-code` / `codex` / `ghostty`

## 10位 [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

⭐ **227,322 Stars**（+977）　🍴 **11,851 Forks**（+49）　/　🟢 **1,297 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `ai-crawler` / `ai-scraping` / `ai-search` / `crawler` / `data-extraction` / `html-to-markdown`

## 11位 [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)

Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.

⭐ **223,218 Stars**（+569）　🍴 **13,324 Forks**（+55）　/　🟢 **501 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `claude` / `claude-code` / `claude-code-plugin` / `cursor-rules` / `developer-tools` / `llm`

## 12位 [anthropics/skills](https://github.com/anthropics/skills)

Public repository for Agent Skills

⭐ **214,043 Stars**（+272）　🍴 **24,986 Forks**（+47）　/　🟢 **1,697 Open Issues**　/　Python

Topics: `agent-skills`

## 13位 [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code)

An agent-managed museum exhibit, built in Rust with Gajae-Code / LazyCodex — developed and maintained with no human intervention.

⭐ **194,027 Stars**（+1）　🍴 **106,256 Forks**（-29）　/　🟢 **3 Open Issues**　/　Rust

Topics: `topicなし`

## 14位 [ollama/ollama](https://github.com/ollama/ollama)

Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.

⭐ **192,060 Stars**（+87）　🍴 **20,042 Forks**（+10）　/　🟢 **5,297 Open Issues**　/　Go

Topics: `deepseek` / `gemma` / `glm` / `go` / `golang` / `gpt-oss` / `llama` / `llm`

## 15位 [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)

AutoGPT gives you a team of AI experts for research, content, sales, and operations. Use the managed platform or self-host with your own infrastructure and model access.

⭐ **188,856 Stars**（+24）　🍴 **45,741 Forks**（-8）　/　🟢 **795 Open Issues**　/　Python

Topics: `agentic-ai` / `agentic-workflow` / `agents` / `ai` / `ai-agent-builder` / `ai-agents` / `artificial-intelligence` / `automation`

## 16位 [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)

A complete AI agency at your fingertips - From frontend wizards to Reddit community ninjas, from whimsy injectors to reality checkers. Each agent is a specialized expert with personality, processes, and proven deliverables.

⭐ **179,292 Stars**（+140）　🍴 **29,294 Forks**（+26）　/　🟢 **306 Open Issues**　/　Shell

Topics: `topicなし`

## 17位 [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)

An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.

⭐ **177,334 Stars**（+726）　🍴 **18,307 Forks**（+61）　/　🟢 **304 Open Issues**　/　Python

Topics: `ai-skills` / `antigravity` / `claude` / `claude-code` / `codex` / `command-line` / `copilot` / `cursor-ai`

## 18位 [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev)

A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience. DESKTOP devices only.

⭐ **169,392 Stars**（+264）　🍴 **12,057 Forks**（+7）　/　🟢 **651 Open Issues**　/　Rust

Topics: `clash` / `clash-meta` / `clash-verge` / `linux` / `mac` / `mihomo` / `tauri-app` / `windows`

## 19位 [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)

Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, every edge explained, no vector store.

⭐ **167,554 Stars**（+396）　🍴 **16,176 Forks**（+34）　/　🟢 **2,130 Open Issues**　/　Python

Topics: `ai-agents` / `antigravity` / `ast` / `claude-code` / `code-analysis` / `code-search` / `codex` / `cursor`

## 20位 [farion1231/cc-switch](https://github.com/farion1231/cc-switch)

A cross-platform desktop All-in-One assistant for Claude Code, Codex, OpenCode,DeepSeek Harness and more. Only official website: ccswitch.io

⭐ **165,538 Stars**（+246）　🍴 **10,707 Forks**（+14）　/　🟢 **828 Open Issues**　/　Rust

Topics: `ai-tools` / `claude-code` / `codex` / `deepseek-harness` / `desktop-app` / `grok` / `grokbuild` / `hermes`

## 21位 [langgenius/dify](https://github.com/langgenius/dify)

Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.

⭐ **164,046 Stars**（+45）　🍴 **26,079 Forks**（+9）　/　🟢 **1,842 Open Issues**　/　Python

Topics: `agent` / `agentic-ai` / `agentic-framework` / `agentic-workflow` / `ai` / `automation` / `claude` / `deepseek`

## 22位 [anthropics/claude-code](https://github.com/anthropics/claude-code)

Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natural language commands.

⭐ **161,125 Stars**（+105）　🍴 **24,944 Forks**（+21）　/　🟢 **12,849 Open Issues**　/　TypeScript

Topics: `topicなし`

## 23位 [langflow-ai/langflow](https://github.com/langflow-ai/langflow)

Langflow is a powerful tool for building and deploying AI-powered agents and workflows.

⭐ **157,619 Stars**（+15）　🍴 **10,593 Forks**（+1）　/　🟢 **1,602 Open Issues**　/　Python

Topics: `agents` / `chatgpt` / `generative-ai` / `large-language-models` / `multiagent` / `react-flow`

## 24位 [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)

利用 AI 大模型和自动化工作流，根据主题或关键词一键生成高清短视频。Generate HD short videos from a topic or keyword with an automated AI workflow.

⭐ **151,632 Stars**（+122）　🍴 **24,546 Forks**（+27）　/　🟢 **147 Open Issues**　/　Python

Topics: `ai-video-generator` / `content-creation` / `ffmpeg` / `instagram-reels` / `llm` / `python` / `short-video` / `subtitles`

## 25位 [garrytan/gstack](https://github.com/garrytan/gstack)

Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.

⭐ **146,689 Stars**（+111）　🍴 **21,590 Forks**（+12）　/　🟢 **74 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai-agents` / `claude-code` / `code-review` / `codex`

## 26位 [x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)

FULL Augment Code, Claude Code, Cluely, CodeBuddy, Comet, Cursor, Devin AI, Junie, Kiro, Leap.new, Lovable, Manus, NotionAI, Orchids.app, Perplexity, Poke, Qoder, Replit, Same.dev, Trae, Traycer AI, VSCode Agent, Warp.dev, Windsurf, Xcode, Z.ai Code, Dia & v0. (And other Open Sourced) System Prompts, Internal Tools & AI Models

⭐ **145,324 Stars**（+5）　🍴 **34,473 Forks**（-7）　/　🟢 **160 Open Issues**　/　不明

Topics: `ai` / `bolt` / `cluely` / `copilot` / `cursor` / `cursorai` / `devin` / `github-copilot`

## 27位 [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)

VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, video dubbing, dictation, transcription & audiobook creation in 646 languages.

⭐ **138,831 Stars**（+476）　🍴 **15,578 Forks**（+54）　/　🟢 **19 Open Issues**　/　Python

Topics: `ai` / `audiobook` / `cuda` / `dubbing` / `elevenlabs-alternative` / `huggingface` / `local-first` / `mlx`

## 28位 [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw)

Virtual whiteboard for sketching hand-drawn like diagrams

⭐ **138,407 Stars**（+48）　🍴 **16,826 Forks**（+20）　/　🟢 **3,985 Open Issues**　/　TypeScript

Topics: `canvas` / `collaboration` / `diagrams` / `drawing` / `hacktoberfest` / `productivity` / `whiteboard`

## 29位 [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)

Agent skills that give coding agents taste: art direction, reference images and a browser check instead of generic AI pages

⭐ **135,915 Stars**（+450）　🍴 **9,248 Forks**（+28）　/　🟢 **104 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `anti-slop` / `claude-code` / `codex` / `cursor` / `design-system` / `frontend`

## 30位 [pbakaus/impeccable](https://github.com/pbakaus/impeccable)

The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.

⭐ **134,665 Stars**（+702）　🍴 **8,247 Forks**（+46）　/　🟢 **89 Open Issues**　/　Rust

Topics: `agent-skills` / `ai` / `anti-slop` / `design` / `slop`

## 31位 [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)

Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.

⭐ **131,760 Stars**（+529）　🍴 **11,822 Forks**（+56）　/　🟢 **337 Open Issues**　/　Python

Topics: `agent-infrastructure` / `ai-agent` / `ai-search` / `automation` / `bilibili` / `claude-code` / `cli` / `cursor`

## 32位 [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)

why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable.

⭐ **129,753 Stars**（+144）　🍴 **7,618 Forks**（+13）　/　🟢 **246 Open Issues**　/　Go

Topics: `ai` / `anthropic` / `caveman` / `claude` / `claude-code` / `llm` / `meme` / `prompt-engineering`

## 33位 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

Production-grade engineering skills for AI coding agents.

⭐ **127,712 Stars**（+127）　🍴 **13,307 Forks**（+26）　/　🟢 **138 Open Issues**　/　JavaScript

Topics: `agent-skills` / `antigravity` / `claude-code` / `codex` / `cursor` / `skills`

## 34位 [paperclipai/paperclip](https://github.com/paperclipai/paperclip)

The open-source app everyone uses to manage agents at work

⭐ **125,941 Stars**（+232）　🍴 **20,951 Forks**（+30）　/　🟢 **6,841 Open Issues**　/　TypeScript

Topics: `acpx` / `agent-orchestration` / `agent-skills` / `agentic-ai` / `ai-agents` / `ai-engineering` / `ai-governance` / `ai-tools`

## 35位 [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)

Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More

⭐ **124,787 Stars**（+115）　🍴 **11,084 Forks**（+15）　/　🟢 **126 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `ai-memory` / `anthropic` / `artificial-intelligence` / `chromadb` / `claude` / `claude-agent-sdk`

## 36位 [browser-use/browser-use](https://github.com/browser-use/browser-use)

Stealth browser infrastructure for AI agents.

⭐ **124,773 Stars**（+56）　🍴 **14,047 Forks**（+5）　/　🟢 **549 Open Issues**　/　Python

Topics: `ai-agents` / `ai-tools` / `browser-agent` / `browser-automation` / `browser-infrastructure` / `browser-use` / `cdp` / `cloud-browser`

## 37位 [pingdotgg/t3code](https://github.com/pingdotgg/t3code)

The best way to control Claude Code, Codex and more from any computer or phone

⭐ **119,518 Stars**（+1,110）　🍴 **19,414 Forks**（+158）　/　🟢 **3,688 Open Issues**　/　TypeScript

Topics: `agent-orchestration` / `agents` / `ai` / `chatgpt` / `claude` / `claude-code` / `code` / `vibe-coding`

## 38位 [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.

⭐ **117,612 Stars**（+574）　🍴 **11,508 Forks**（+115）　/　🟢 **302 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai` / `ai-agents` / `ai-video` / `ai-video-editor` / `animation` / `claude-code` / `ffmpeg`

## 39位 [tt-a1i/archify](https://github.com/tt-a1i/archify)

Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.

⭐ **116,285 Stars**（+383）　🍴 **7,989 Forks**（+27）　/　🟢 **347 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `architecture-diagram` / `claude-code` / `claude-skills` / `code-analysis` / `codex` / `coding-agents`

## 40位 [nexu-io/open-design](https://github.com/nexu-io/open-design)

The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Create motion, prototypes, websites, apps, dashboards, presentations, images, and videos with your team and AI agents. Share work, exchange feedback, and iterate together in one workspace.

⭐ **114,255 Stars**（+108）　🍴 **12,741 Forks**（+4）　/　🟢 **1,510 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai-design` / `byok` / `claude-code-for-design` / `claude-design` / `codex-design` / `cursor-design` / `deepseek`

## 41位 [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling)

🕷️ The BEST Web Scraping framework that handles everything from a single request to a full-scale crawl! Don't be shy, join here:  and follow here for daily tips and tricks:

⭐ **111,225 Stars**（+88）　🍴 **11,749 Forks**（+14）　/　🟢 **24 Open Issues**　/　Python

Topics: `ai` / `ai-scraping` / `automation` / `crawler` / `crawling` / `crawling-python` / `data` / `data-extraction`

## 42位 [ruvnet/RuView](https://github.com/ruvnet/RuView)

π RuView turns commodity WiFi signals into real-time spatial intelligence, vital sign monitoring, and presence detection — all without a single pixel of video.

⭐ **111,000 Stars**（+107）　🍴 **14,273 Forks**（+6）　/　🟢 **493 Open Issues**　/　Rust

Topics: `claude` / `claude-code` / `esp32` / `firmware` / `home-assistant` / `home-automation` / `iot` / `mcp`

## 43位 [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

An open-source AI agent that brings the power of Gemini directly into your terminal.

⭐ **110,492 Stars**（+44）　🍴 **15,285 Forks**（+11）　/　🟢 **967 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `cli` / `gemini` / `gemini-api` / `mcp-client` / `mcp-server`

## 44位 [microsoft/playwright](https://github.com/microsoft/playwright)

Playwright is a framework for Web Testing and Automation. It allows testing Chromium, Firefox and WebKit with a single API.

⭐ **104,050 Stars**（+119）　🍴 **7,414 Forks**（+21）　/　🟢 **43 Open Issues**　/　TypeScript

Topics: `automation` / `chrome` / `chromium` / `e2e-testing` / `electron` / `end-to-end-testing` / `firefox` / `javascript`

## 45位 [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)

无需其它操作，安装即可免费使用kimi k3.1pro，deepseek v4.1 flash等前沿模型，完全免费不限量，本地 AI 路由网关 + Agent 客户端接管：复用各家客户端登录态，一键为你设备本地的agent接入 170+ 家模型额度，统一 OpenAI / Anthropic / 接口，多账号路由、签到...

⭐ **103,801 Stars**（+367）　🍴 **3,053 Forks**（+5）　/　🟢 **32 Open Issues**　/　JavaScript

Topics: `ai-agents` / `ai-gateway` / `deepseek` / `deepseek-harness` / `desktop-app` / `dsh` / `dsh-plugin` / `extension-marketplace`

## 46位 [OpenCut-app/editor](https://github.com/OpenCut-app/editor)

The open-source CapCut alternative

⭐ **101,457 Stars**（+40）　🍴 **10,197 Forks**（+7）　/　🟢 **391 Open Issues**　/　TypeScript

Topics: `editor` / `oss` / `videoeditor`

## 47位 [KnowifyLab/Understand-Anything](https://github.com/KnowifyLab/Understand-Anything)

Graphs that teach > graphs that impress. Turn any code into an interactive knowledge graph you can explore, search, and ask questions about. Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more.

⭐ **98,562 Stars**（+137）　🍴 **8,358 Forks**（+13）　/　🟢 **356 Open Issues**　/　TypeScript

Topics: `antigravity-skills` / `business-knowledge` / `claude-code` / `claude-skills` / `codebase-analysis` / `codex` / `codex-skills` / `developer-tools-ai-agent`

## 48位 [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)

~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.

⭐ **98,428 Stars**（+350）　🍴 **15,809 Forks**（+47）　/　🟢 **281 Open Issues**　/　TypeScript

Topics: `a2a` / `ai-agents` / `ai-gateway` / `anthropic` / `claude` / `claude-code` / `cline` / `codex`

## 49位 [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)

🙌 OpenHands: AI-Driven Development

⭐ **96,792 Stars**（+64）　🍴 **13,058 Forks**（+9）　/　🟢 **1,574 Open Issues**　/　TypeScript

Topics: `agent` / `artificial-intelligence` / `chatgpt` / `claude-ai` / `cli` / `developer-tools` / `gpt` / `llm`

## 50位 [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

⭐ **96,659 Stars**（+87）　🍴 **14,810 Forks**（+20）　/　🟢 **426 Open Issues**　/　TypeScript

Topics: `agent` / `ai` / `dashboard` / `gemini-cli-extension` / `geopolitics` / `mcp` / `mcp-server` / `monitoring`

## 51位 [puppeteer/puppeteer](https://github.com/puppeteer/puppeteer)

JavaScript API for Chrome and Firefox

⭐ **96,025 Stars**（+11）　🍴 **9,608 Forks**（+1）　/　🟢 **224 Open Issues**　/　TypeScript

Topics: `automation` / `chrome` / `chromium` / `developer-tools` / `firefox` / `headless-chrome` / `node-module` / `testing`

## 52位 [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

Model Context Protocol Reference Servers

⭐ **93,345 Stars**（+27）　🍴 **12,121 Forks**（+5）　/　🟢 **7 Open Issues**　/　TypeScript

Topics: `topicなし`

## 53位 [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)

Create and edit videos with AI agents. OpenMontage is an open-source video production system that turns plain-language prompts into complete videos, from scripting and animation to voiceovers, editing and final rendering.

⭐ **92,260 Stars**（+179）　🍴 **12,640 Forks**（+29）　/　🟢 **481 Open Issues**　/　Python

Topics: `agent` / `agentic-ai` / `ai` / `claude` / `copilot` / `cursor` / `elevenlabs` / `ffmpeg`

## 54位 [storybookjs/storybook](https://github.com/storybookjs/storybook)

Storybook is the industry standard workshop for building, documenting, and testing UI components in isolation

⭐ **92,121 Stars**（+8）　🍴 **10,618 Forks**（+6）　/　🟢 **1,872 Open Issues**　/　TypeScript

Topics: `angular` / `components` / `design-systems` / `documentation` / `html` / `javascript` / `react` / `react-native`

## 55位 [rtk-ai/rtk](https://github.com/rtk-ai/rtk)

CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies

⭐ **92,001 Stars**（+111）　🍴 **5,984 Forks**（+7）　/　🟢 **1,780 Open Issues**　/　Rust

Topics: `agentic-coding` / `ai-coding` / `anthropic` / `claude-code` / `cli` / `command-line-tool` / `cost-reduction` / `developer-tools`

## 56位 [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid)

Generation of diagrams like flowcharts or sequence diagrams from text in a similar manner as markdown

⭐ **91,732 Stars**（+17）　🍴 **9,741 Forks**（+12）　/　🟢 **1,415 Open Issues**　/　TypeScript

Topics: `diagrams` / `diagrams-as-code` / `documentation` / `flowchart` / `javascript` / `mindmap` / `typescript` / `uml-diagrams`

## 57位 [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)

A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings

⭐ **91,541 Stars**（+159）　🍴 **6,341 Forks**（+13）　/　🟢 **100 Open Issues**　/　JavaScript

Topics: `topicなし`

## 58位 [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)

Official Crawl4AI Cloud: a hosted web scraping, extraction, and search API for AI agents. Free API key, 1,000 credits a month, no card. Fully open source: this repo is the Apache-2.0 crawler that powers it, and you can self-host it.

⭐ **89,644 Stars**（+36）　🍴 **9,467 Forks**（+12）　/　🟢 **525 Open Issues**　/　Python

Topics: `ai` / `ai-agents` / `crawl4ai-cloud` / `crawler` / `data-extraction` / `llm` / `markdown` / `mcp`

## 59位 [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

⭐ **89,180 Stars**（+154）　🍴 **7,957 Forks**（+35）　/　🟢 **37 Open Issues**　/　Python

Topics: `agent-skills` / `ai-agent` / `artificial-intelligence` / `automation` / `claude-code-plugin` / `claude-code-skills` / `claude-skills` / `codex`

## 60位 [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat)

✨ Zero-config AI chat assistant. No API key needed — sign up and instantly chat with GPT-5, Claude 4, Gemini 2.5, DeepSeek & 100+ top models. Pay-as-you-go save...

⭐ **88,969 Stars**（+4）　🍴 **58,027 Forks**（-12）　/　🟢 **908 Open Issues**　/　TypeScript

Topics: `calclaude` / `claude` / `cross-platform` / `desktop` / `fe` / `gemini` / `gemini-pro` / `gemini-server`

## 61位 [bytedance/deer-flow](https://github.com/bytedance/deer-flow)

An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.

⭐ **88,246 Stars**（+433）　🍴 **12,642 Forks**（+62）　/　🟢 **971 Open Issues**　/　Python

Topics: `agent` / `agentic` / `agentic-framework` / `agentic-workflow` / `ai` / `ai-agents` / `deep-research` / `harness`

## 62位 [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)

AI turns documents or topics into real, native PowerPoint decks—with native shapes, transitions and animations, data-backed charts and tables on demand, audio narration from speaker notes, and support for your own .pptx templates. · by Hugo He

⭐ **87,941 Stars**（+142）　🍴 **6,744 Forks**（+11）　/　🟢 **2 Open Issues**　/　Python

Topics: `ai-agent` / `aippt` / `office` / `powerpoint` / `powerpoint-generation` / `ppt` / `pptx` / `presentation`

## 63位 [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)

dsh-go — DeepSeek Harness Claude Code Codex Antigravity等Agent装进口袋：手机本机运行，也能遥控你的电脑。

⭐ **87,317 Stars**（+1,319）　🍴 **3,596 Forks**（+45）　/　🟢 **2,307 Open Issues**　/　Dart

Topics: `ai-agent` / `android` / `android-app` / `coding-agent` / `deepseek` / `deepseek-harness` / `dsh` / `dsh-plugin`

## 64位 [storytold/photocraft](https://github.com/storytold/photocraft)

PhotoCraft: An open-source photo editor written from scratch in pure Rust

⭐ **87,161 Stars**（+196）　🍴 **14,942 Forks**（+18）　/　🟢 **9,387 Open Issues**　/　Rust

Topics: `art` / `image-editing` / `image-editing-software` / `image-editor` / `images` / `photo-editing` / `rust`

## 65位 [lobehub/lobehub](https://github.com/lobehub/lobehub)

🤯 LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week.

⭐ **87,036 Stars**（+13）　🍴 **16,519 Forks**（±0）　/　🟢 **1,324 Open Issues**　/　TypeScript

Topics: `agent` / `agent-collaboration` / `agent-harness` / `loop-engineering` / `mcp` / `personal-assistant` / `proactive-agent` / `skills`

## 66位 [blader/humanizer](https://github.com/blader/humanizer)

Agent skill that removes signs of AI-generated writing from text

⭐ **86,300 Stars**（+234）　🍴 **6,877 Forks**（+23）　/　🟢 **2 Open Issues**　/　不明

Topics: `agent-skills` / `ai-humanizer` / `ai-writing` / `chatgpt` / `claude` / `claude-code` / `codex` / `cursor`

## 67位 [unslothai/unsloth](https://github.com/unslothai/unsloth)

Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.

⭐ **86,252 Stars**（+260）　🍴 **8,101 Forks**（+25）　/　🟢 **1,159 Open Issues**　/　Python

Topics: `agent` / `ai` / `chatgpt` / `deepseek` / `fine-tuning` / `gemma` / `image-generation` / `llama`

## 68位 [ruvnet/ruflo](https://github.com/ruvnet/ruflo)

🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive me...

⭐ **85,855 Stars**（+125）　🍴 **10,088 Forks**（+8）　/　🟢 **670 Open Issues**　/　TypeScript

Topics: `agent-memory` / `agent-orchestration` / `agentic-ai` / `agentic-workflow` / `ai-agents` / `autonomous-agents` / `claude` / `claude-code`

## 69位 [laravel/laravel](https://github.com/laravel/laravel)

Laravel is a web application framework with expressive, elegant syntax. We’ve already laid the foundation for your next big idea — freeing you to create without sweating the small things.

⭐ **85,768 Stars**（+4）　🍴 **24,616 Forks**（-4）　/　🟢 **30 Open Issues**　/　Blade

Topics: `framework` / `laravel` / `php`

## 70位 [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

⭐ **84,990 Stars**（+108）　🍴 **5,744 Forks**（+10）　/　🟢 **17 Open Issues**　/　HTML

Topics: `agent-skills` / `claude-code` / `codex` / `data-visualization` / `diagrams` / `drawio` / `mermaid` / `svg`

## 71位 [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)

Learn AI Engineering! Learn it. Build it. Ship it for others.

⭐ **84,795 Stars**（+72）　🍴 **15,340 Forks**（+10）　/　🟢 **103 Open Issues**　/　Python

Topics: `agent-swarm` / `agents` / `ai` / `ai-agents` / `ai-engineering` / `computer-vision` / `course` / `deep-learning`

## 72位 [usestrix/strix](https://github.com/usestrix/strix)

Open-source AI penetration testing tool to find and fix your app’s vulnerabilities.

⭐ **83,680 Stars**（+193）　🍴 **9,958 Forks**（+41）　/　🟢 **824 Open Issues**　/　Python

Topics: `agents` / `ai-hacking` / `ai-penetration-testing` / `ai-pentesting` / `ai-security` / `artificial-intelligence` / `bug-bounty` / `code-quality`

## 73位 [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)

Use Claude Code, Codex, Antigravity, VSCode, Pi, and OpenCode (and 6 other harnesses) for free (1.3B+ free tokens) from your terminal, app, IDE, or phone, and now from the browser with native browser sessions (multi-harness + multi-model) like OpenClaw (voice supported + ToS friendly)

⭐ **83,111 Stars**（+150）　🍴 **12,849 Forks**（+27）　/　🟢 **589 Open Issues**　/　Python

Topics: `topicなし`

## 74位 [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)

Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers. Library, proxy, MCP server.

⭐ **82,864 Stars**（+41）　🍴 **6,604 Forks**（+6）　/　🟢 **377 Open Issues**　/　Python

Topics: `agent` / `ai` / `anthropic` / `claude-code` / `compression` / `context-engineering` / `context-window` / `cursor`

## 75位 [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)

Bash is all you need -  A nano claude code–like 「agent harness」, built from 0 to 1

⭐ **82,228 Stars**（+35）　🍴 **13,033 Forks**（+2）　/　🟢 **164 Open Issues**　/　Python

Topics: `agent` / `agent-development` / `ai-agent` / `claude` / `claude-code` / `educational` / `llm` / `python`

## 76位 [netdata/netdata](https://github.com/netdata/netdata)

Full-stack observability · Metrics · Logs · Traces · Flows · Topology · Infrastructure · APM · NPM · DBM · RUM · Synthetics · Cloud · AI SRE · OpenTelemetry · SNMP · NetFlow/IPFIX/sFlow · IPMI · Redfish · 2000+ integrations

⭐ **82,091 Stars**（+6）　🍴 **6,800 Forks**（+2）　/　🟢 **499 Open Issues**　/　Go

Topics: `ai` / `anomaly-detection` / `dashboard` / `data-visualization` / `database` / `devops` / `docker` / `grafana`

## 77位 [abi/screenshot-to-code](https://github.com/abi/screenshot-to-code)

Drop in a screenshot and convert it to clean code (HTML/Tailwind/React/Vue)

⭐ **81,973 Stars**（+3）　🍴 **10,005 Forks**（±0）　/　🟢 **154 Open Issues**　/　Python

Topics: `topicなし`

## 78位 [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)

Pre-indexed code knowledge graph, auto syncs on code changes, for Claude Code, Codex, Gemini, Cursor, OpenCode, AntiGravity, Kiro, CoPilot, and Hermes Agent — fewer tokens, fewer tool calls, 100% local

⭐ **81,563 Stars**（+57）　🍴 **5,462 Forks**（+10）　/　🟢 **493 Open Issues**　/　TypeScript

Topics: `topicなし`

## 79位 [eternity4719/HowToLiveBetter](https://github.com/eternity4719/HowToLiveBetter)

高性价比人生指南: 长寿防病、急救、省钱理财、法律红线、失业与工伤、医保社保、恋爱婚育、怀孕育儿、创业与做平台合规、出国与技能。每条写明成本、收益、证据等级和原始出处，只引期刊论文与官方文件。

⭐ **80,550 Stars**（+55）　🍴 **7,139 Forks**（+5）　/　🟢 **13 Open Issues**　/　HTML

Topics: `topicなし`

## 80位 [tw93/Mole](https://github.com/tw93/Mole)

🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running like new. Fast CLI, plus native Mac and Windows apps.

⭐ **79,563 Stars**（+54）　🍴 **2,940 Forks**（±0）　/　🟢 **17 Open Issues**　/　Shell

Topics: `analyzer` / `appcleaner` / `clean` / `cleaner` / `cleanmymac` / `command-line` / `daisydisk` / `deepseek-harness`

## 81位 [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)

LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。  LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashbo...

⭐ **79,225 Stars**（+122）　🍴 **60,578 Forks**（+60）　/　🟢 **64 Open Issues**　/　Python

Topics: `a-stock` / `ai-agent` / `aigc` / `desktop-app` / `electron` / `equity-research` / `hk-stock` / `llm`

## 82位 [nestjs/nest](https://github.com/nestjs/nest)

A progressive TypeScript framework for Node.js backends: from a small API in one file to efficient, scalable, enterprise-grade systems 🚀

⭐ **77,546 Stars**（+10）　🍴 **8,633 Forks**（+3）　/　🟢 **70 Open Issues**　/　TypeScript

Topics: `framework` / `hacktoberfest` / `javascript` / `javascript-framework` / `microservices` / `nest` / `nestjs` / `node`

## 83位 [hindsightai/hindsight](https://github.com/hindsightai/hindsight)

Hindsight: Agent Memory That Learns

⭐ **77,415 Stars**（+152）　🍴 **9,333 Forks**（±0）　/　🟢 **342 Open Issues**　/　Python

Topics: `agentic-ai` / `agents` / `ai-memory` / `memory`

## 84位 [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

from vibe coding to agentic engineering - practice makes claude perfect

⭐ **77,382 Stars**（+271）　🍴 **7,426 Forks**（+20）　/　🟢 **93 Open Issues**　/　HTML

Topics: `agentic-ai` / `agentic-coding` / `agentic-engineering` / `agentic-workflow` / `ai` / `ai-agents` / `anthropic` / `best-practices`

## 85位 [openbq-org/OpenBB](https://github.com/openbq-org/OpenBB)

Open Data Platform for analysts, quants and AI agents.

⭐ **77,285 Stars**（+45）　🍴 **8,128 Forks**（+2）　/　🟢 **158 Open Issues**　/　Python

Topics: `ai` / `crypto` / `derivatives` / `economics` / `equity` / `finance` / `fixed-income` / `machine-learning`

## 86位 [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

"CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub:

⭐ **76,582 Stars**（+68）　🍴 **6,899 Forks**（+8）　/　🟢 **453 Open Issues**　/　Python

Topics: `topicなし`

## 87位 [Eugeny/tabby](https://github.com/Eugeny/tabby)

A terminal for a more modern age

⭐ **76,033 Stars**（+15）　🍴 **4,418 Forks**（-1）　/　🟢 **2,827 Open Issues**　/　TypeScript

Topics: `serial` / `ssh-client` / `telnet-client` / `terminal` / `terminal-emulators`

## 88位 [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks)

Leaked system prompts of ChatGPT, Claude, Gemini and more. The hidden system prompt of every popular chatbot, in full, every version since May 2025. Also Anthropic Claude Code, OpenAI Codex, Google Antigravity, xAI Grok, Meta Muse, Moonshot Kimi, Alibaba Qwen, Z.ai GLM ZCode, MiniMax, Cursor, Perplexity, DeepSeek and 30+ others. Updated daily.

⭐ **75,757 Stars**（+69）　🍴 **12,263 Forks**（+2）　/　🟢 **27 Open Issues**　/　JavaScript

Topics: `ai` / `ai-agents` / `ai-prompts` / `anthropic` / `chatbot` / `chatgpt` / `claude` / `claude-code`

## 89位 [thedaviddias/Front-End-Checklist](https://github.com/thedaviddias/Front-End-Checklist)

🗂 The essential checklist for modern web development, for humans and AI agents

⭐ **75,123 Stars**（+5）　🍴 **6,773 Forks**（+1）　/　🟢 **41 Open Issues**　/　MDX

Topics: `ai-agent` / `ai-agents` / `checklist` / `css` / `front-end-developer-tool` / `front-end-development` / `frontend` / `guidelines`

## 90位 [Nutlope/hallmark](https://github.com/Nutlope/hallmark)

Anti-AI-slop design skill for Claude Code, Cursor, and Codex.

⭐ **74,027 Stars**（+177）　🍴 **4,379 Forks**（+21）　/　🟢 **107 Open Issues**　/　CSS

Topics: `topicなし`

## 91位 [docling-project/docling](https://github.com/docling-project/docling)

Get your documents ready for gen AI

⭐ **72,670 Stars**（+62）　🍴 **5,887 Forks**（+27）　/　🟢 **1,638 Open Issues**　/　Python

Topics: `ai` / `convert` / `document-parser` / `document-parsing` / `documents` / `docx` / `html` / `markdown`

## 92位 [cline/cline](https://github.com/cline/cline)

Autonomous coding agent as an SDK, IDE extension, or CLI assistant.

⭐ **72,472 Stars**（+14）　🍴 **8,303 Forks**（+4）　/　🟢 **1,914 Open Issues**　/　TypeScript

Topics: `topicなし`

## 93位 [Niko1221/Strata](https://github.com/Niko1221/Strata)

Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware.

⭐ **72,461 Stars**（+459）　🍴 **8,134 Forks**（+64）　/　🟢 **1,897 Open Issues**　/　C++

Topics: `topicなし`

## 94位 [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)

OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of graph engineering.

⭐ **71,676 Stars**（+1）　🍴 **5,867 Forks**（+5）　/　🟢 **2,456 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-skills` / `codex` / `cursor`

## 95位 [mem0ai/mem0](https://github.com/mem0ai/mem0)

The Memory Layer for AI Agents - Drop-in memory infrastructure for AI agents and apps. Context that persists. Built for production.

⭐ **71,233 Stars**（+46）　🍴 **8,549 Forks**（+1）　/　🟢 **1,342 Open Issues**　/　Python

Topics: `agentic-memory` / `agentic-memory-system` / `agents` / `ai` / `ai-agents` / `chatgpt` / `genai` / `llm`

## 96位 [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)

10.1 billion tokens per month. 87 free LLM providers. 1,313 free model endpoints. All behind one /v1 endpoint, plus any custom OpenAI-compatible endpoint. Smart routing, automatic failover, encrypted keys. Personal experimentation only.

⭐ **71,127 Stars**（+268）　🍴 **11,102 Forks**（+67）　/　🟢 **89 Open Issues**　/　TypeScript

Topics: `topicなし`

## 97位 [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view)

God's Eye View: a spy satellite simulator in your browser, except the data is real. Live open source spatial intelligence on a photorealistic 3D globe. Official site: godseyeview.ai

⭐ **70,915 Stars**（+134）　🍴 **14,088 Forks**（+17）　/　🟢 **415 Open Issues**　/　JavaScript

Topics: `3d-globe` / `cesium` / `flight-tracking` / `geospatial` / `geospatial-intelligence` / `gis` / `osint` / `photogrammetry`

## 98位 [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)

Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.

⭐ **70,392 Stars**（+498）　🍴 **10,536 Forks**（+55）　/　🟢 **137 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `ai-seo` / `claude` / `claude-code` / `claude-code-plugin` / `claude-skills` / `codex`

## 99位 [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)

DeepTutor: Lifelong Personalized Tutoring. Open-Source Home:

⭐ **70,161 Stars**（+120）　🍴 **8,519 Forks**（+13）　/　🟢 **745 Open Issues**　/　Python

Topics: `ai-agents` / `ai-tutor` / `clawbot` / `cli-tool` / `deepresearch` / `interactive-learning` / `learning` / `multi-agent-systems`

## 100位 [emilkowalski/skills](https://github.com/emilkowalski/skills)

Skills for Designers and Engineers.

⭐ **69,708 Stars**（+268）　🍴 **4,264 Forks**（+17）　/　🟢 **15 Open Issues**　/　Markdown

Topics: `agent-skills` / `animation` / `claude-code` / `codex` / `cursor` / `design-engineering`

# 最近プッシュされたMCP・関連ツール候補

スター数ランキングとは別に、最近コードがプッシュされたリポジトリを表示します。古いスター数だけではなく、現在も開発が動いていそうな候補を探すための一覧です。

## プッシュ順 1位 [ruvnet/ruflo](https://github.com/ruvnet/ruflo)

🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive me...

⭐ **85,855 Stars**（+125）　🍴 **10,088 Forks**（+8）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `agent-memory` / `agent-orchestration` / `agentic-ai` / `agentic-workflow` / `ai-agents` / `autonomous-agents` / `claude` / `claude-code`

## プッシュ順 2位 [stablyai/orca](https://github.com/stablyai/orca)

Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

⭐ **228,238 Stars**（+2,430）　🍴 **14,932 Forks**（+181）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `ade` / `agent-ide` / `ai-agents` / `automation` / `bot` / `claude-code` / `codex` / `ghostty`

## プッシュ順 3位 [openclaw/openclaw](https://github.com/openclaw/openclaw)

The AI that really does things. Any OS. Any Platform. The lobster way. 🦞

⭐ **397,208 Stars**（+72）　🍴 **83,348 Forks**（+15）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `ai` / `assistant` / `crustacean` / `molty` / `openclaw` / `own-your-data` / `personal`

## プッシュ順 4位 [openbot-hub/openbot](https://github.com/openbot-hub/openbot)

OpenBot — Run a team of AI agents on your computer. Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace.

⭐ **20,832 Stars**（+204）　🍴 **2,067 Forks**（+14）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `ai-agents` / `bun` / `codex` / `electron` / `local-first` / `macos` / `solidjs` / `typescript`

## プッシュ順 5位 [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

Open-source AI coding agent for terminal, IDE, desktop, browser & chat — MCP, subagents, skills, multi-model (OpenAI/Anthropic/Gemini/Qwen) & SDK.

⭐ **31,740 Stars**（+28）　🍴 **3,703 Forks**（+4）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `agentic` / `ai` / `ai-agent` / `ai-coding` / `cli` / `coding-agent` / `developer-tools` / `llm`

## プッシュ順 6位 [jdx/mise](https://github.com/jdx/mise)

dev tools, env vars, task runner

⭐ **37,658 Stars**（+27）　🍴 **1,594 Forks**（+1）　/　Rust　/　最終プッシュ: 2026-12-31

Topics: `topicなし`

## プッシュ順 7位 [onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx)

Open Source AI Platform - AI Chat with advanced features that works with every LLM

⭐ **33,978 Stars**（+3）　🍴 **4,876 Forks**（+8）　/　Python　/　最終プッシュ: 2026-12-31

Topics: `ai` / `ai-chat` / `chatgpt` / `chatui` / `enterprise-search` / `gen-ai` / `information-retrieval` / `llm`

## プッシュ順 8位 [pingdotgg/t3code](https://github.com/pingdotgg/t3code)

The best way to control Claude Code, Codex and more from any computer or phone

⭐ **119,518 Stars**（+1,110）　🍴 **19,414 Forks**（+158）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `agent-orchestration` / `agents` / `ai` / `chatgpt` / `claude` / `claude-code` / `code` / `vibe-coding`

## プッシュ順 9位 [different-ai/openwork](https://github.com/different-ai/openwork)

The open-source alternative to Anthropic Work Suite (Claude Cowork, Duet, Claude Tag)

⭐ **24,948 Stars**（+9）　🍴 **2,573 Forks**（+4）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `ai-agent` / `ai-agents` / `claude-cowork` / `claude-cowork-alternative` / `claude-desktop` / `desktop-app` / `local-llm` / `mcp`

## プッシュ順 10位 [unslothai/unsloth](https://github.com/unslothai/unsloth)

Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.

⭐ **86,252 Stars**（+260）　🍴 **8,101 Forks**（+25）　/　Python　/　最終プッシュ: 2026-12-31

Topics: `agent` / `ai` / `chatgpt` / `deepseek` / `fine-tuning` / `gemma` / `image-generation` / `llama`

## プッシュ順 11位 [ollama/ollama](https://github.com/ollama/ollama)

Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.

⭐ **192,060 Stars**（+87）　🍴 **20,042 Forks**（+10）　/　Go　/　最終プッシュ: 2026-12-31

Topics: `deepseek` / `gemma` / `glm` / `go` / `golang` / `gpt-oss` / `llama` / `llm`

## プッシュ順 12位 [modelscope/FunASR](https://github.com/modelscope/FunASR)

Open-source speech recognition toolkit for training, inference, streaming ASR, VAD, punctuation, speaker diarization pipelines, and OpenAI-compatible/MCP serving.

⭐ **21,538 Stars**（+16）　🍴 **2,237 Forks**（+2）　/　Python　/　最終プッシュ: 2026-12-31

Topics: `asr` / `audio` / `chinese` / `emotion-recognition` / `funasr` / `markitdown-plugin` / `mcp-server` / `multilingual-asr`

## プッシュ順 13位 [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)

Rewrite your app in Rust, piece by piece, checked against the original at every step. Claude Code plugin and skill that also works in Codex and Cursor. Ports TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin, PowerShell and Swift.

⭐ **19,009 Stars**（+121）　🍴 **1,606 Forks**（+13）　/　Rust　/　最終プッシュ: 2026-12-31

Topics: `agent-skills` / `claude-code` / `cli` / `code-migration` / `codex` / `ffi` / `golang` / `java`

## プッシュ順 14位 [trycua/cua](https://github.com/trycua/cua)

Scale computer-use 2.0 with open-source drivers, cross-OS sandboxes, and benchmarks for training, evaluation, and data generation.

⭐ **37,561 Stars**（+103）　🍴 **2,876 Forks**（+11）　/　Rust　/　最終プッシュ: 2026-12-31

Topics: `agent` / `ai-agent` / `apple` / `computer-use` / `computer-use-agent` / `containerization` / `cua` / `desktop-automation`

## プッシュ順 15位 [experientiallabs/experiential](https://github.com/experientiallabs/experiential)

Experiential is the open source, zero markup gateway for BYOK, self-hosted and 1000+ marketplace models. It learns from your traffic to cut costs, recommend better models, and train a specialized model you own.

⭐ **27,228 Stars**（+260）　🍴 **423 Forks**（+4）　/　Python　/　最終プッシュ: 2026-12-31

Topics: `topicなし`

## プッシュ順 16位 [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)

Video editing for AI agents: say what should change, one call makes it with FFmpeg on your machine and checks the file. Captions, vertical, pauses out, loudness. For Claude Code, Cursor and Codex. No cloud, no API keys.

⭐ **19,753 Stars**（+426）　🍴 **1,575 Forks**（+54）　/　Rust　/　最終プッシュ: 2026-12-31

Topics: `agent-skills` / `ai-agents` / `audio-processing` / `captions` / `claude-code` / `codex` / `coding-agent` / `cursor`

## プッシュ順 17位 [paperclipai/paperclip](https://github.com/paperclipai/paperclip)

The open-source app everyone uses to manage agents at work

⭐ **125,941 Stars**（+232）　🍴 **20,951 Forks**（+30）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `acpx` / `agent-orchestration` / `agent-skills` / `agentic-ai` / `ai-agents` / `ai-engineering` / `ai-governance` / `ai-tools`

## プッシュ順 18位 [simstudioai/sim](https://github.com/simstudioai/sim)

Translate company workflows into background agents. 280+ integrations, durable execution, and observability.

⭐ **30,409 Stars**（+11）　🍴 **3,970 Forks**（+2）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `agent-workflow` / `agentic-workflow` / `agents` / `ai` / `aiagents` / `anthropic` / `artificial-intelligence` / `automation`

## プッシュ順 19位 [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft)

SolidCraft: an open-source parametric 3D CAD application built in pure Rust. Desktop, web, and automation through MCP.

⭐ **23,839 Stars**（+109）　🍴 **3,540 Forks**（+17）　/　Rust　/　最終プッシュ: 2026-12-31

Topics: `3d-modeling` / `brep` / `cad` / `egui` / `mcp` / `parametric-cad` / `rust` / `step`

## プッシュ順 20位 [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio)

Open-source AI workspace for multi-model chat and workflow automation. Build AI agents with Skills, MCP, and computer use.

⭐ **55,022 Stars**（+38）　🍴 **5,517 Forks**（+12）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `agent-skills` / `agent-workspace` / `ai-assistant` / `ai-automation` / `ai-chat` / `ai-workspace` / `browser-use` / `computer-use`

## プッシュ順 21位 [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode)

Teams-first Multi-agent orchestration for Claude Code

⭐ **41,490 Stars**（+13）　🍴 **3,694 Forks**（±0）　/　JavaScript　/　最終プッシュ: 2026-12-31

Topics: `agentic-coding` / `ai-agents` / `automation` / `claude` / `claude-code` / `multi-agent-systems` / `oh-my-opencode` / `opencode`

## プッシュ順 22位 [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)

OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of graph engineering.

⭐ **71,676 Stars**（+1）　🍴 **5,867 Forks**（+5）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `ai` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-skills` / `codex` / `cursor`

## プッシュ順 23位 [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

Autonomous Hacking Agent for Red Team

⭐ **33,138 Stars**（+1,127）　🍴 **5,847 Forks**（+215）　/　Python　/　最終プッシュ: 2026-12-31

Topics: `agent` / `ai` / `ai-penetration-testing` / `aof` / `autonomous-exploit-testing` / `cybersecurity` / `generative-ai` / `hacking`

## プッシュ順 24位 [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo)

Test your prompts, agents, and RAGs. Red teaming/pentesting/vulnerability scanning for AI. Compare performance of GPT, Claude, Gemini, DeepSeek, and more. Simple declarative configs with command line and CI/CD integration.  Used by OpenAI and Anthropic.

⭐ **29,099 Stars**（+45）　🍴 **3,238 Forks**（+11）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `ci` / `ci-cd` / `cicd` / `evaluation` / `evaluation-framework` / `llm` / `llm-eval` / `llm-evaluation`

## プッシュ順 25位 [prisma/orm](https://github.com/prisma/orm)

The Prisma ORM: write your application in TypeScript with human-readable queries instead of SQL. Host your database on Prisma Postgres and your app on Prisma Compute.

⭐ **47,806 Stars**（+31）　🍴 **2,623 Forks**（+3）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `cockroachdb` / `database` / `javascript` / `loggy-core` / `loggy-terminal` / `mariadb` / `mongodb` / `mssql`

## プッシュ順 26位 [spacedriveapp/spacedrive](https://github.com/spacedriveapp/spacedrive)

Spacedrive is an open source cross-platform file explorer, powered by a virtual distributed filesystem written in Rust.

⭐ **40,012 Stars**（+10）　🍴 **1,410 Forks**（+3）　/　Rust　/　最終プッシュ: 2026-12-31

Topics: `cross-platform` / `distributed-systems` / `encryption` / `file-manager` / `open-source` / `rust` / `storage` / `typescript`

## プッシュ順 27位 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

The agent that grows with you

⭐ **278,570 Stars**（+385）　🍴 **64,036 Forks**（+89）　/　Python　/　最終プッシュ: 2026-12-31

Topics: `ai` / `ai-agent` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-code` / `codex`

## プッシュ順 28位 [Infisical/infisical](https://github.com/Infisical/infisical)

Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.

⭐ **34,615 Stars**（+19）　🍴 **2,790 Forks**（+2）　/　TypeScript　/　最終プッシュ: 2026-12-31

Topics: `acme` / `agents` / `ai-agents` / `certificate-management` / `devsecops` / `environment-variables` / `kubernetes` / `open-source`

## プッシュ順 29位 [bee-san/RustScan](https://github.com/bee-san/RustScan)

🤖 The Modern Port Scanner 🤖

⭐ **21,058 Stars**（+5）　🍴 **1,444 Forks**（+3）　/　Rust　/　最終プッシュ: 2026-12-31

Topics: `docker` / `hacking` / `hacktoberfest` / `networking` / `nmap` / `pentesting` / `port` / `rust`

## プッシュ順 30位 [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)

AutoGPT gives you a team of AI experts for research, content, sales, and operations. Use the managed platform or self-host with your own infrastructure and model access.

⭐ **188,856 Stars**（+24）　🍴 **45,741 Forks**（-8）　/　Python　/　最終プッシュ: 2026-12-31

Topics: `agentic-ai` / `agentic-workflow` / `agents` / `ai` / `ai-agent-builder` / `ai-agents` / `artificial-intelligence` / `automation`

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
