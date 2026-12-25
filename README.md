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
最終更新: **2026-12-26 08:17:36 JST**

MCP関連リポジトリに加え、Claude Code周辺で活用候補になりそうな関連ツールをGitHub Search APIで毎日自動収集してランキング化しています。

Stars / Forks の差分は、UTC基準の前日データ（2026-12-24）との差分です。
CSVには最大500件を保存し、本文では上位100件を表示しています。

> 注意: この一覧はClaude Codeでの動作を保証するものではありません。  
> MCP関連ツールまたはClaude Code関連ツール候補を探すための入口として利用してください。

# 注目MCP・関連ツール候補ランキング

## 1位 [morluto/rea](https://github.com/morluto/rea)

Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:

⭐ **510,807 Stars**（+912）　🍴 **121,431 Forks**（+126）　/　🟢 **1,117 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai` / `android` / `claude-code` / `cli` / `cpp` / `dsh-plugin` / `html`

## 2位 [public-apis/public-apis](https://github.com/public-apis/public-apis)

A collective list of free APIs

⭐ **506,329 Stars**（+134）　🍴 **57,751 Forks**（+38）　/　🟢 **3,926 Open Issues**　/　Python

Topics: `api` / `apis` / `dataset` / `development` / `free` / `list` / `lists` / `open-source`

## 3位 [openclaw/openclaw](https://github.com/openclaw/openclaw)

The AI that really does things. Any OS. Any Platform. The lobster way. 🦞

⭐ **396,809 Stars**（+60）　🍴 **83,293 Forks**（+3）　/　🟢 **10,217 Open Issues**　/　TypeScript

Topics: `ai` / `assistant` / `crustacean` / `molty` / `openclaw` / `own-your-data` / `personal`

## 4位 [mattpocock/skills](https://github.com/mattpocock/skills)

Skills for Real Engineers. Straight from my .agents directory.

⭐ **357,498 Stars**（+587）　🍴 **30,259 Forks**（+42）　/　🟢 **238 Open Issues**　/　Shell

Topics: `topicなし`

## 5位 [obra/superpowers](https://github.com/obra/superpowers)

An agentic skills framework & software development methodology that works.

⭐ **343,722 Stars**（+417）　🍴 **30,427 Forks**（+36）　/　🟢 **256 Open Issues**　/　Shell

Topics: `ai` / `brainstorming` / `coding` / `obra` / `sdlc` / `skills` / `subagent-driven-development` / `superpowers`

## 6位 [affaan-m/ECC](https://github.com/affaan-m/ECC)

The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.

⭐ **328,901 Stars**（+806）　🍴 **47,937 Forks**（+105）　/　🟢 **264 Open Issues**　/　JavaScript

Topics: `ai-agents` / `anthropic` / `claude` / `claude-code` / `developer-tools` / `llm` / `mcp` / `productivity`

## 7位 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

The agent that grows with you

⭐ **276,221 Stars**（+249）　🍴 **63,398 Forks**（+111）　/　🟢 **59,024 Open Issues**　/　Python

Topics: `ai` / `ai-agent` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-code` / `codex`

## 8位 [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)

A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls.

⭐ **243,179 Stars**（+153）　🍴 **24,209 Forks**（+21）　/　🟢 **142 Open Issues**　/　不明

Topics: `topicなし`

## 9位 [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

⭐ **224,008 Stars**（+261）　🍴 **11,679 Forks**（+10）　/　🟢 **1,131 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `ai-crawler` / `ai-scraping` / `ai-search` / `crawler` / `data-extraction` / `html-to-markdown`

## 10位 [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)

Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.

⭐ **219,709 Stars**（+417）　🍴 **13,014 Forks**（+29）　/　🟢 **476 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `claude` / `claude-code` / `claude-code-plugin` / `cursor-rules` / `developer-tools` / `llm`

## 11位 [stablyai/orca](https://github.com/stablyai/orca)

Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

⭐ **213,305 Stars**（+2,624）　🍴 **13,870 Forks**（+197）　/　🟢 **14,114 Open Issues**　/　TypeScript

Topics: `ade` / `agent-ide` / `ai-agents` / `automation` / `bot` / `claude-code` / `codex` / `ghostty`

## 12位 [anthropics/skills](https://github.com/anthropics/skills)

Public repository for Agent Skills

⭐ **212,239 Stars**（+387）　🍴 **24,745 Forks**（+47）　/　🟢 **1,686 Open Issues**　/　Python

Topics: `agent-skills`

## 13位 [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code)

An agent-managed museum exhibit, built in Rust with Gajae-Code / LazyCodex — developed and maintained with no human intervention.

⭐ **194,083 Stars**（-31）　🍴 **106,415 Forks**（-23）　/　🟢 **1 Open Issues**　/　Rust

Topics: `topicなし`

## 14位 [ollama/ollama](https://github.com/ollama/ollama)

Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.

⭐ **191,401 Stars**（+107）　🍴 **19,893 Forks**（+27）　/　🟢 **5,368 Open Issues**　/　Go

Topics: `deepseek` / `gemma` / `glm` / `go` / `golang` / `gpt-oss` / `llama` / `llm`

## 15位 [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)

AutoGPT gives you a team of AI experts for research, content, sales, and operations. Use the managed platform or self-host with your own infrastructure and model access.

⭐ **188,727 Stars**（+11）　🍴 **45,755 Forks**（-2）　/　🟢 **775 Open Issues**　/　Python

Topics: `agentic-ai` / `agentic-workflow` / `agents` / `ai` / `ai-agent-builder` / `ai-agents` / `artificial-intelligence` / `automation`

## 16位 [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)

A complete AI agency at your fingertips - From frontend wizards to Reddit community ninjas, from whimsy injectors to reality checkers. Each agent is a specialized expert with personality, processes, and proven deliverables.

⭐ **178,052 Stars**（+191）　🍴 **29,134 Forks**（+48）　/　🟢 **299 Open Issues**　/　Shell

Topics: `topicなし`

## 17位 [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)

An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.

⭐ **171,698 Stars**（+1,756）　🍴 **17,862 Forks**（+155）　/　🟢 **183 Open Issues**　/　Python

Topics: `ai-skills` / `antigravity` / `claude` / `claude-code` / `codex` / `command-line` / `copilot` / `cursor-ai`

## 18位 [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev)

A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience

⭐ **167,596 Stars**（+288）　🍴 **11,958 Forks**（+21）　/　🟢 **621 Open Issues**　/　Rust

Topics: `clash` / `clash-meta` / `clash-verge` / `linux` / `mac` / `mihomo` / `tauri-app` / `windows`

## 19位 [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)

Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, every edge explained, no vector store.

⭐ **164,959 Stars**（+289）　🍴 **15,949 Forks**（+37）　/　🟢 **2,083 Open Issues**　/　Python

Topics: `ai-agents` / `antigravity` / `ast` / `claude-code` / `code-analysis` / `code-search` / `codex` / `cursor`

## 20位 [farion1231/cc-switch](https://github.com/farion1231/cc-switch)

A cross-platform desktop All-in-One assistant for Claude Code, Codex, OpenCode,DeepSeek Harness and more. Only official website: ccswitch.io

⭐ **164,050 Stars**（+266）　🍴 **10,623 Forks**（+11）　/　🟢 **847 Open Issues**　/　Rust

Topics: `ai-tools` / `claude-code` / `codex` / `deepseek-harness` / `desktop-app` / `grok` / `grokbuild` / `hermes`

## 21位 [langgenius/dify](https://github.com/langgenius/dify)

Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.

⭐ **163,714 Stars**（+44）　🍴 **25,983 Forks**（+14）　/　🟢 **1,720 Open Issues**　/　Python

Topics: `agent` / `agentic-ai` / `agentic-framework` / `agentic-workflow` / `ai` / `automation` / `claude` / `deepseek`

## 22位 [anthropics/claude-code](https://github.com/anthropics/claude-code)

Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natural language commands.

⭐ **160,450 Stars**（+110）　🍴 **24,857 Forks**（+10）　/　🟢 **12,616 Open Issues**　/　TypeScript

Topics: `topicなし`

## 23位 [langflow-ai/langflow](https://github.com/langflow-ai/langflow)

Langflow is a powerful tool for building and deploying AI-powered agents and workflows.

⭐ **157,502 Stars**（+27）　🍴 **10,542 Forks**（±0）　/　🟢 **1,583 Open Issues**　/　Python

Topics: `agents` / `chatgpt` / `generative-ai` / `large-language-models` / `multiagent` / `react-flow`

## 24位 [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)

利用 AI 大模型和自动化工作流，根据主题或关键词一键生成高清短视频。Generate HD short videos from a topic or keyword with an automated AI workflow.

⭐ **150,841 Stars**（+141）　🍴 **24,388 Forks**（+35）　/　🟢 **117 Open Issues**　/　Python

Topics: `ai-video-generator` / `content-creation` / `ffmpeg` / `instagram-reels` / `llm` / `python` / `short-video` / `subtitles`

## 25位 [garrytan/gstack](https://github.com/garrytan/gstack)

Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.

⭐ **145,806 Stars**（+132）　🍴 **21,527 Forks**（+10）　/　🟢 **77 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai-agents` / `claude-code` / `code-review` / `codex`

## 26位 [x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)

FULL Augment Code, Claude Code, Cluely, CodeBuddy, Comet, Cursor, Devin AI, Junie, Kiro, Leap.new, Lovable, Manus, NotionAI, Orchids.app, Perplexity, Poke, Qoder, Replit, Same.dev, Trae, Traycer AI, VSCode Agent, Warp.dev, Windsurf, Xcode, Z.ai Code, Dia & v0. (And other Open Sourced) System Prompts, Internal Tools & AI Models

⭐ **145,283 Stars**（+6）　🍴 **34,510 Forks**（-6）　/　🟢 **159 Open Issues**　/　不明

Topics: `ai` / `bolt` / `cluely` / `copilot` / `cursor` / `cursorai` / `devin` / `github-copilot`

## 27位 [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw)

Virtual whiteboard for sketching hand-drawn like diagrams

⭐ **138,070 Stars**（+52）　🍴 **16,758 Forks**（+8）　/　🟢 **3,942 Open Issues**　/　TypeScript

Topics: `canvas` / `collaboration` / `diagrams` / `drawing` / `hacktoberfest` / `productivity` / `whiteboard`

## 28位 [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)

VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, video dubbing, dictation, transcription & audiobook creation in 646 languages.

⭐ **135,626 Stars**（+415）　🍴 **15,208 Forks**（+49）　/　🟢 **5 Open Issues**　/　Python

Topics: `ai` / `audiobook` / `cuda` / `dubbing` / `elevenlabs-alternative` / `huggingface` / `local-first` / `mlx`

## 29位 [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)

Agent skills that give coding agents taste: art direction, reference images and a browser check instead of generic AI pages

⭐ **133,581 Stars**（+319）　🍴 **9,081 Forks**（+19）　/　🟢 **60 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `anti-slop` / `claude-code` / `codex` / `cursor` / `design-system` / `frontend`

## 30位 [pbakaus/impeccable](https://github.com/pbakaus/impeccable)

The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.

⭐ **130,909 Stars**（+319）　🍴 **8,003 Forks**（+17）　/　🟢 **67 Open Issues**　/　Rust

Topics: `agent-skills` / `ai` / `anti-slop` / `design` / `slop`

## 31位 [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)

why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable.

⭐ **128,752 Stars**（+151）　🍴 **7,537 Forks**（+11）　/　🟢 **210 Open Issues**　/　Go

Topics: `ai` / `anthropic` / `caveman` / `claude` / `claude-code` / `llm` / `meme` / `prompt-engineering`

## 32位 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

Production-grade engineering skills for AI coding agents.

⭐ **126,757 Stars**（+138）　🍴 **13,183 Forks**（+13）　/　🟢 **143 Open Issues**　/　JavaScript

Topics: `agent-skills` / `antigravity` / `claude-code` / `codex` / `cursor` / `skills`

## 33位 [paperclipai/paperclip](https://github.com/paperclipai/paperclip)

The open-source app everyone uses to manage agents at work

⭐ **124,375 Stars**（+209）　🍴 **20,764 Forks**（+25）　/　🟢 **6,958 Open Issues**　/　TypeScript

Topics: `acpx` / `agent-orchestration` / `agent-skills` / `agentic-ai` / `ai-agents` / `ai-engineering` / `ai-governance` / `ai-tools`

## 34位 [browser-use/browser-use](https://github.com/browser-use/browser-use)

Stealth browser infrastructure for AI agents.

⭐ **124,357 Stars**（+74）　🍴 **13,965 Forks**（+12）　/　🟢 **578 Open Issues**　/　Python

Topics: `ai-agents` / `ai-tools` / `browser-agent` / `browser-automation` / `browser-infrastructure` / `browser-use` / `cdp` / `cloud-browser`

## 35位 [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)

Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More

⭐ **124,147 Stars**（+100）　🍴 **10,962 Forks**（+7）　/　🟢 **125 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `ai-memory` / `anthropic` / `artificial-intelligence` / `chromadb` / `claude` / `claude-agent-sdk`

## 36位 [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)

Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.

⭐ **123,638 Stars**（+211）　🍴 **11,260 Forks**（+32）　/　🟢 **265 Open Issues**　/　Python

Topics: `agent-infrastructure` / `ai-agent` / `ai-search` / `automation` / `bilibili` / `claude-code` / `cli` / `cursor`

## 37位 [tt-a1i/archify](https://github.com/tt-a1i/archify)

Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.

⭐ **114,093 Stars**（+194）　🍴 **7,835 Forks**（+15）　/　🟢 **410 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `architecture-diagram` / `claude-code` / `claude-skills` / `code-analysis` / `codex` / `coding-agents`

## 38位 [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.

⭐ **113,842 Stars**（+432）　🍴 **10,787 Forks**（+76）　/　🟢 **351 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai` / `ai-agents` / `ai-video` / `ai-video-editor` / `animation` / `claude-code` / `ffmpeg`

## 39位 [nexu-io/open-design](https://github.com/nexu-io/open-design)

The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Create motion, prototypes, websites, apps, dashboards, presentations, images, and videos with your team and AI agents. Share work, exchange feedback, and iterate together in one workspace.

⭐ **113,537 Stars**（+103）　🍴 **12,694 Forks**（+14）　/　🟢 **1,438 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai-design` / `byok` / `claude-code-for-design` / `claude-design` / `codex-design` / `cursor-design` / `deepseek`

## 40位 [pingdotgg/t3code](https://github.com/pingdotgg/t3code)

The best way to control Claude Code, Codex and more from any computer or phone

⭐ **112,199 Stars**（+1,260）　🍴 **18,492 Forks**（+143）　/　🟢 **2,779 Open Issues**　/　TypeScript

Topics: `agent-orchestration` / `agents` / `ai` / `chatgpt` / `claude` / `claude-code` / `code` / `vibe-coding`

## 41位 [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling)

🕷️ The BEST Web Scraping framework that handles everything from a single request to a full-scale crawl! Don't be shy, join here:  and follow here for daily tips and tricks:

⭐ **110,563 Stars**（+80）　🍴 **11,675 Forks**（+7）　/　🟢 **16 Open Issues**　/　Python

Topics: `ai` / `ai-scraping` / `automation` / `crawler` / `crawling` / `crawling-python` / `data` / `data-extraction`

## 42位 [ruvnet/RuView](https://github.com/ruvnet/RuView)

π RuView turns commodity WiFi signals into real-time spatial intelligence, vital sign monitoring, and presence detection — all without a single pixel of video.

⭐ **110,454 Stars**（+84）　🍴 **14,213 Forks**（+4）　/　🟢 **463 Open Issues**　/　Rust

Topics: `claude` / `claude-code` / `esp32` / `firmware` / `home-assistant` / `home-automation` / `iot` / `mcp`

## 43位 [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

An open-source AI agent that brings the power of Gemini directly into your terminal.

⭐ **110,268 Stars**（+35）　🍴 **15,215 Forks**（+7）　/　🟢 **923 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `cli` / `gemini` / `gemini-api` / `mcp-client` / `mcp-server`

## 44位 [microsoft/playwright](https://github.com/microsoft/playwright)

Playwright is a framework for Web Testing and Automation. It allows testing Chromium, Firefox and WebKit with a single API.

⭐ **103,443 Stars**（+90）　🍴 **7,306 Forks**（+12）　/　🟢 **38 Open Issues**　/　TypeScript

Topics: `automation` / `chrome` / `chromium` / `e2e-testing` / `electron` / `end-to-end-testing` / `firefox` / `javascript`

## 45位 [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)

无需其它操作，安装即可免费使用kimi k3.1pro，deepseek v4.1 flash等前沿模型，完全免费不限量，本地 AI 路由网关 + Agent 客户端接管：复用各家客户端登录态，一键为你设备本地的agent接入 170+ 家模型额度，统一 OpenAI / Anthropic / 接口，多账号路由、签到...

⭐ **101,839 Stars**（+259）　🍴 **2,991 Forks**（+9）　/　🟢 **44 Open Issues**　/　JavaScript

Topics: `ai-agents` / `ai-gateway` / `deepseek` / `deepseek-harness` / `desktop-app` / `dsh` / `dsh-plugin` / `extension-marketplace`

## 46位 [OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut)

The open-source CapCut alternative

⭐ **101,093 Stars**（+84）　🍴 **10,156 Forks**（+8）　/　🟢 **391 Open Issues**　/　TypeScript

Topics: `editor` / `oss` / `videoeditor`

## 47位 [KnowifyLab/Understand-Anything](https://github.com/KnowifyLab/Understand-Anything)

Graphs that teach > graphs that impress. Turn any code into an interactive knowledge graph you can explore, search, and ask questions about. Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more.

⭐ **97,665 Stars**（+99）　🍴 **8,282 Forks**（+12）　/　🟢 **339 Open Issues**　/　TypeScript

Topics: `antigravity-skills` / `business-knowledge` / `claude-code` / `claude-skills` / `codebase-analysis` / `codex` / `codex-skills` / `developer-tools-ai-agent`

## 48位 [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)

~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.

⭐ **96,427 Stars**（+272）　🍴 **15,441 Forks**（+46）　/　🟢 **796 Open Issues**　/　TypeScript

Topics: `a2a` / `ai-agents` / `ai-gateway` / `anthropic` / `claude` / `claude-code` / `cline` / `codex`

## 49位 [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)

🙌 OpenHands: AI-Driven Development

⭐ **96,380 Stars**（+89）　🍴 **12,978 Forks**（+11）　/　🟢 **1,498 Open Issues**　/　TypeScript

Topics: `agent` / `artificial-intelligence` / `chatgpt` / `claude-ai` / `cli` / `developer-tools` / `gpt` / `llm`

## 50位 [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

⭐ **96,198 Stars**（+47）　🍴 **14,736 Forks**（+10）　/　🟢 **400 Open Issues**　/　TypeScript

Topics: `agent` / `ai` / `dashboard` / `gemini-cli-extension` / `geopolitics` / `mcp` / `mcp-server` / `monitoring`

## 51位 [puppeteer/puppeteer](https://github.com/puppeteer/puppeteer)

JavaScript API for Chrome and Firefox

⭐ **96,003 Stars**（+12）　🍴 **9,587 Forks**（-2）　/　🟢 **198 Open Issues**　/　TypeScript

Topics: `automation` / `chrome` / `chromium` / `developer-tools` / `firefox` / `headless-chrome` / `node-module` / `testing`

## 52位 [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

Model Context Protocol Reference Servers

⭐ **93,182 Stars**（+32）　🍴 **12,087 Forks**（±0）　/　🟢 **14 Open Issues**　/　TypeScript

Topics: `topicなし`

## 53位 [storybookjs/storybook](https://github.com/storybookjs/storybook)

Storybook is the industry standard workshop for building, documenting, and testing UI components in isolation

⭐ **92,101 Stars**（+9）　🍴 **10,586 Forks**（+4）　/　🟢 **1,855 Open Issues**　/　TypeScript

Topics: `angular` / `components` / `design-systems` / `documentation` / `html` / `javascript` / `react` / `react-native`

## 54位 [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid)

Generation of diagrams like flowcharts or sequence diagrams from text in a similar manner as markdown

⭐ **91,640 Stars**（+10）　🍴 **9,673 Forks**（+5）　/　🟢 **1,340 Open Issues**　/　TypeScript

Topics: `diagrams` / `diagrams-as-code` / `documentation` / `flowchart` / `javascript` / `mindmap` / `typescript` / `uml-diagrams`

## 55位 [rtk-ai/rtk](https://github.com/rtk-ai/rtk)

CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies

⭐ **91,160 Stars**（+97）　🍴 **5,929 Forks**（+7）　/　🟢 **1,807 Open Issues**　/　Rust

Topics: `agentic-coding` / `ai-coding` / `anthropic` / `claude-code` / `cli` / `command-line-tool` / `cost-reduction` / `developer-tools`

## 56位 [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)

Create and edit videos with AI agents. OpenMontage is an open-source video production system that turns plain-language prompts into complete videos, from scripting and animation to voiceovers, editing and final rendering.

⭐ **91,056 Stars**（+186）　🍴 **12,472 Forks**（+40）　/　🟢 **420 Open Issues**　/　Python

Topics: `agent` / `agentic-ai` / `ai` / `claude` / `copilot` / `cursor` / `elevenlabs` / `ffmpeg`

## 57位 [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)

A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings

⭐ **90,241 Stars**（+159）　🍴 **6,223 Forks**（+9）　/　🟢 **62 Open Issues**　/　JavaScript

Topics: `topicなし`

## 58位 [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)

Official Crawl4AI Cloud: a hosted web scraping, extraction, and search API for AI agents. Free API key, 1,000 credits a month, no card. Fully open source: this repo is the Apache-2.0 crawler that powers it, and you can self-host it.

⭐ **89,424 Stars**（+41）　🍴 **9,391 Forks**（+15）　/　🟢 **435 Open Issues**　/　Python

Topics: `ai` / `ai-agents` / `crawl4ai-cloud` / `crawler` / `data-extraction` / `llm` / `markdown` / `mcp`

## 59位 [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat)

✨ Zero-config AI chat assistant. No API key needed — sign up and instantly chat with GPT-5, Claude 4, Gemini 2.5, DeepSeek & 100+ top models. Pay-as-you-go save...

⭐ **88,983 Stars**（+2）　🍴 **58,116 Forks**（-18）　/　🟢 **902 Open Issues**　/　TypeScript

Topics: `calclaude` / `claude` / `cross-platform` / `desktop` / `fe` / `gemini` / `gemini-pro` / `gemini-server`

## 60位 [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

⭐ **87,595 Stars**（+240）　🍴 **7,793 Forks**（+25）　/　🟢 **49 Open Issues**　/　Python

Topics: `agent-skills` / `ai-agent` / `artificial-intelligence` / `automation` / `claude-code-plugin` / `claude-code-skills` / `claude-skills` / `codex`

## 61位 [lobehub/lobehub](https://github.com/lobehub/lobehub)

🤯 LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week.

⭐ **86,924 Stars**（+23）　🍴 **16,501 Forks**（+12）　/　🟢 **1,452 Open Issues**　/　TypeScript

Topics: `agent` / `agent-collaboration` / `agent-harness` / `loop-engineering` / `mcp` / `personal-assistant` / `proactive-agent` / `skills`

## 62位 [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)

AI turns documents or topics into real, native PowerPoint decks—with native shapes, transitions and animations, data-backed charts and tables on demand, audio narration from speaker notes, and support for your own .pptx templates. · by Hugo He

⭐ **86,888 Stars**（+153）　🍴 **6,670 Forks**（+7）　/　🟢 **2 Open Issues**　/　Python

Topics: `ai-agent` / `aippt` / `office` / `powerpoint` / `powerpoint-generation` / `ppt` / `pptx` / `presentation`

## 63位 [bytedance/deer-flow](https://github.com/bytedance/deer-flow)

An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.

⭐ **86,789 Stars**（+26）　🍴 **12,386 Forks**（+9）　/　🟢 **1,173 Open Issues**　/　Python

Topics: `agent` / `agentic` / `agentic-framework` / `agentic-workflow` / `ai` / `ai-agents` / `deep-research` / `harness`

## 64位 [storytold/photocraft](https://github.com/storytold/photocraft)

PhotoCraft: An open-source photo editor written from scratch in pure Rust

⭐ **85,965 Stars**（+129）　🍴 **14,863 Forks**（+15）　/　🟢 **10,215 Open Issues**　/　Rust

Topics: `art` / `image-editing` / `image-editing-software` / `image-editor` / `images` / `photo-editing` / `rust`

## 65位 [laravel/laravel](https://github.com/laravel/laravel)

Laravel is a web application framework with expressive, elegant syntax. We’ve already laid the foundation for your next big idea — freeing you to create without sweating the small things.

⭐ **85,662 Stars**（+25）　🍴 **24,637 Forks**（-1）　/　🟢 **31 Open Issues**　/　Blade

Topics: `framework` / `laravel` / `php`

## 66位 [ruvnet/ruflo](https://github.com/ruvnet/ruflo)

🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive me...

⭐ **85,235 Stars**（+99）　🍴 **10,005 Forks**（+6）　/　🟢 **698 Open Issues**　/　TypeScript

Topics: `agent-memory` / `agent-orchestration` / `agentic-ai` / `agentic-workflow` / `ai-agents` / `autonomous-agents` / `claude` / `claude-code`

## 67位 [unslothai/unsloth](https://github.com/unslothai/unsloth)

Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.

⭐ **85,216 Stars**（+96）　🍴 **7,993 Forks**（+9）　/　🟢 **1,170 Open Issues**　/　Python

Topics: `agent` / `ai` / `chatgpt` / `deepseek` / `fine-tuning` / `gemma` / `image-generation` / `llama`

## 68位 [blader/humanizer](https://github.com/blader/humanizer)

Agent skill that removes signs of AI-generated writing from text

⭐ **84,426 Stars**（+246）　🍴 **6,733 Forks**（+27）　/　🟢 **17 Open Issues**　/　Python

Topics: `agent-skills` / `ai-humanizer` / `ai-writing` / `chatgpt` / `claude` / `claude-code` / `codex` / `cursor`

## 69位 [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)

Learn AI Engineering! Learn it. Build it. Ship it for others.

⭐ **84,219 Stars**（+152）　🍴 **15,226 Forks**（+22）　/　🟢 **93 Open Issues**　/　Python

Topics: `agent-swarm` / `agents` / `ai` / `ai-agents` / `ai-engineering` / `computer-vision` / `course` / `deep-learning`

## 70位 [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

⭐ **84,043 Stars**（+121）　🍴 **5,671 Forks**（-1）　/　🟢 **41 Open Issues**　/　HTML

Topics: `agent-skills` / `claude-code` / `codex` / `data-visualization` / `diagrams` / `drawio` / `mermaid` / `svg`

## 71位 [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)

Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers. Library, proxy, MCP server.

⭐ **82,594 Stars**（+41）　🍴 **6,566 Forks**（+3）　/　🟢 **436 Open Issues**　/　Python

Topics: `agent` / `ai` / `anthropic` / `claude-code` / `compression` / `context-engineering` / `context-window` / `cursor`

## 72位 [usestrix/strix](https://github.com/usestrix/strix)

Open-source AI penetration testing tool to find and fix your app’s vulnerabilities.

⭐ **82,184 Stars**（+122）　🍴 **9,650 Forks**（+16）　/　🟢 **786 Open Issues**　/　Python

Topics: `agents` / `ai-hacking` / `ai-penetration-testing` / `ai-pentesting` / `ai-security` / `artificial-intelligence` / `bug-bounty` / `code-quality`

## 73位 [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)

Bash is all you need -  A nano claude code–like 「agent harness」, built from 0 to 1

⭐ **82,042 Stars**（+41）　🍴 **13,008 Forks**（+5）　/　🟢 **133 Open Issues**　/　Python

Topics: `agent` / `agent-development` / `ai-agent` / `claude` / `claude-code` / `educational` / `llm` / `python`

## 74位 [netdata/netdata](https://github.com/netdata/netdata)

Full-stack observability · Metrics · Logs · Traces · Flows · Topology · Infrastructure · APM · NPM · DBM · RUM · Synthetics · Cloud · AI SRE · OpenTelemetry · SNMP · NetFlow/IPFIX/sFlow · IPMI · Redfish · 2000+ integrations

⭐ **82,038 Stars**（+8）　🍴 **6,795 Forks**（+3）　/　🟢 **487 Open Issues**　/　Go

Topics: `ai` / `anomaly-detection` / `dashboard` / `data-visualization` / `database` / `devops` / `docker` / `grafana`

## 75位 [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)

Use Claude Code, Codex, Antigravity, VSCode, Pi, and OpenCode (and 6 other harnesses) for free (1.3B+ free tokens) from your terminal, app, IDE, or phone, and now from the browser with native browser sessions (multi-harness + multi-model) like OpenClaw (voice supported + ToS friendly)

⭐ **82,025 Stars**（+138）　🍴 **12,622 Forks**（+22）　/　🟢 **570 Open Issues**　/　Python

Topics: `topicなし`

## 76位 [abi/screenshot-to-code](https://github.com/abi/screenshot-to-code)

Drop in a screenshot and convert it to clean code (HTML/Tailwind/React/Vue)

⭐ **81,934 Stars**（+4）　🍴 **10,001 Forks**（-3）　/　🟢 **153 Open Issues**　/　Python

Topics: `topicなし`

## 77位 [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)

Pre-indexed code knowledge graph, auto syncs on code changes, for Claude Code, Codex, Gemini, Cursor, OpenCode, AntiGravity, Kiro, CoPilot, and Hermes Agent — fewer tokens, fewer tool calls, 100% local

⭐ **81,172 Stars**（+129）　🍴 **5,416 Forks**（+8）　/　🟢 **423 Open Issues**　/　TypeScript

Topics: `topicなし`

## 78位 [eternity4719/HowToLiveBetter](https://github.com/eternity4719/HowToLiveBetter)

高性价比人生指南: 长寿防病、急救、省钱理财、法律红线、失业与工伤、医保社保、恋爱婚育、怀孕育儿、创业与做平台合规、出国与技能。每条写明成本、收益、证据等级和原始出处，只引期刊论文与官方文件。

⭐ **80,101 Stars**（+59）　🍴 **7,090 Forks**（+4）　/　🟢 **14 Open Issues**　/　HTML

Topics: `topicなし`

## 79位 [tw93/Mole](https://github.com/tw93/Mole)

🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running like new. Fast CLI, plus native Mac and Windows apps.

⭐ **79,065 Stars**（+70）　🍴 **2,913 Forks**（+4）　/　🟢 **6 Open Issues**　/　Shell

Topics: `analyzer` / `appcleaner` / `clean` / `cleaner` / `cleanmymac` / `command-line` / `daisydisk` / `deepseek-harness`

## 80位 [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)

LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。  LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashbo...

⭐ **78,750 Stars**（+41）　🍴 **60,401 Forks**（+4）　/　🟢 **56 Open Issues**　/　Python

Topics: `a-stock` / `ai-agent` / `aigc` / `desktop-app` / `electron` / `equity-research` / `hk-stock` / `llm`

## 81位 [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)

dsh-go — DeepSeek Harness Claude Code Codex Antigravity等Agent装进口袋：手机本机运行，也能遥控你的电脑。

⭐ **77,551 Stars**（+2,273）　🍴 **3,220 Forks**（+126）　/　🟢 **2,149 Open Issues**　/　Dart

Topics: `ai-agent` / `android` / `android-app` / `coding-agent` / `deepseek` / `deepseek-harness` / `dsh` / `dsh-plugin`

## 82位 [nestjs/nest](https://github.com/nestjs/nest)

A progressive TypeScript framework for Node.js backends: from a small API in one file to efficient, scalable, enterprise-grade systems 🚀

⭐ **77,445 Stars**（+24）　🍴 **8,606 Forks**（+5）　/　🟢 **82 Open Issues**　/　TypeScript

Topics: `framework` / `hacktoberfest` / `javascript` / `javascript-framework` / `microservices` / `nest` / `nestjs` / `node`

## 83位 [openbq-org/OpenBB](https://github.com/openbq-org/OpenBB)

Open Data Platform for analysts, quants and AI agents.

⭐ **76,969 Stars**（+40）　🍴 **8,087 Forks**（+9）　/　🟢 **144 Open Issues**　/　Python

Topics: `ai` / `crypto` / `derivatives` / `economics` / `equity` / `finance` / `fixed-income` / `machine-learning`

## 84位 [hindsightai/hindsight](https://github.com/hindsightai/hindsight)

Hindsight: Agent Memory That Learns

⭐ **76,422 Stars**（+178）　🍴 **9,308 Forks**（+11）　/　🟢 **280 Open Issues**　/　Python

Topics: `agentic-ai` / `agents` / `ai-memory` / `memory`

## 85位 [Eugeny/tabby](https://github.com/Eugeny/tabby)

A terminal for a more modern age

⭐ **75,974 Stars**（+8）　🍴 **4,408 Forks**（+4）　/　🟢 **2,809 Open Issues**　/　TypeScript

Topics: `serial` / `ssh-client` / `telnet-client` / `terminal` / `terminal-emulators`

## 86位 [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

from vibe coding to agentic engineering - practice makes claude perfect

⭐ **75,886 Stars**（+217）　🍴 **7,335 Forks**（+13）　/　🟢 **83 Open Issues**　/　HTML

Topics: `agentic-ai` / `agentic-coding` / `agentic-engineering` / `agentic-workflow` / `ai` / `ai-agents` / `anthropic` / `best-practices`

## 87位 [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

"CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub:

⭐ **75,862 Stars**（+111）　🍴 **6,838 Forks**（±0）　/　🟢 **445 Open Issues**　/　Python

Topics: `topicなし`

## 88位 [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks)

Leaked system prompts of ChatGPT, Claude, Gemini and more. The hidden system prompt of every popular chatbot, in full, every version since May 2025. Also Anthropic Claude Code, OpenAI Codex, Google Antigravity, xAI Grok, Meta Muse, Moonshot Kimi, Alibaba Qwen, Z.ai GLM ZCode, MiniMax, Cursor, Perplexity, DeepSeek and 30+ others. Updated daily.

⭐ **75,303 Stars**（+75）　🍴 **12,228 Forks**（+9）　/　🟢 **26 Open Issues**　/　Python

Topics: `ai` / `ai-agents` / `ai-prompts` / `anthropic` / `chatbot` / `chatgpt` / `claude` / `claude-code`

## 89位 [thedaviddias/Front-End-Checklist](https://github.com/thedaviddias/Front-End-Checklist)

🗂 The essential checklist for modern web development, for humans and AI agents

⭐ **75,085 Stars**（+7）　🍴 **6,771 Forks**（+1）　/　🟢 **36 Open Issues**　/　MDX

Topics: `ai-agent` / `ai-agents` / `checklist` / `css` / `front-end-developer-tool` / `front-end-development` / `frontend` / `guidelines`

## 90位 [Nutlope/hallmark](https://github.com/Nutlope/hallmark)

Anti-AI-slop design skill for Claude Code, Cursor, and Codex.

⭐ **72,759 Stars**（+193）　🍴 **4,235 Forks**（+19）　/　🟢 **101 Open Issues**　/　CSS

Topics: `topicなし`

## 91位 [docling-project/docling](https://github.com/docling-project/docling)

Get your documents ready for gen AI

⭐ **72,441 Stars**（+34）　🍴 **5,765 Forks**（+26）　/　🟢 **1,511 Open Issues**　/　Python

Topics: `ai` / `convert` / `document-parser` / `document-parsing` / `documents` / `docx` / `html` / `markdown`

## 92位 [cline/cline](https://github.com/cline/cline)

Autonomous coding agent as an SDK, IDE extension, or CLI assistant.

⭐ **72,356 Stars**（+13）　🍴 **8,246 Forks**（+11）　/　🟢 **1,921 Open Issues**　/　TypeScript

Topics: `topicなし`

## 93位 [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)

OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of graph engineering.

⭐ **71,639 Stars**（+9）　🍴 **5,859 Forks**（+2）　/　🟢 **2,538 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-skills` / `codex` / `cursor`

## 94位 [mem0ai/mem0](https://github.com/mem0ai/mem0)

The Memory Layer for AI Agents - Drop-in memory infrastructure for AI agents and apps. Context that persists. Built for production.

⭐ **70,985 Stars**（+48）　🍴 **8,503 Forks**（+11）　/　🟢 **1,288 Open Issues**　/　Python

Topics: `agentic-memory` / `agentic-memory-system` / `agents` / `ai` / `ai-agents` / `chatgpt` / `genai` / `llm`

## 95位 [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view)

God's Eye View: a spy satellite simulator in your browser, except the data is real. Live open source spatial intelligence on a photorealistic 3D globe. Official site: godseyeview.ai

⭐ **70,185 Stars**（+59）　🍴 **13,999 Forks**（+16）　/　🟢 **430 Open Issues**　/　JavaScript

Topics: `3d-globe` / `cesium` / `flight-tracking` / `geospatial` / `geospatial-intelligence` / `gis` / `osint` / `photogrammetry`

## 96位 [Niko1221/Strata](https://github.com/Niko1221/Strata)

Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware.

⭐ **69,243 Stars**（+439）　🍴 **7,795 Forks**（+62）　/　🟢 **2,219 Open Issues**　/　C++

Topics: `topicなし`

## 97位 [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)

DeepTutor: Lifelong Personalized Tutoring. Open-Source Home:

⭐ **69,213 Stars**（+141）　🍴 **8,395 Forks**（+20）　/　🟢 **598 Open Issues**　/　Python

Topics: `ai-agents` / `ai-tutor` / `clawbot` / `cli-tool` / `deepresearch` / `interactive-learning` / `learning` / `multi-agent-systems`

## 98位 [openinterpreter/openinterpreter](https://github.com/openinterpreter/openinterpreter)

A coding agent for open models like Kimi K3.1 and GLM 5.3

⭐ **69,122 Stars**（-2）　🍴 **5,954 Forks**（±0）　/　🟢 **39 Open Issues**　/　Rust

Topics: `acp` / `coding-agent` / `deepseek` / `kimi` / `python` / `qwen` / `rust`

## 99位 [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)

10.1 billion tokens per month. 87 free LLM providers. 1,313 free model endpoints. All behind one /v1 endpoint, plus any custom OpenAI-compatible endpoint. Smart routing, automatic failover, encrypted keys. Personal experimentation only.

⭐ **69,006 Stars**（+320）　🍴 **10,601 Forks**（+67）　/　🟢 **45 Open Issues**　/　TypeScript

Topics: `topicなし`

## 100位 [coollabsio/coolify](https://github.com/coollabsio/coolify)

An open-source, self-hostable PaaS alternative to Vercel, Heroku & Netlify that lets you easily deploy static sites, databases, full-stack applications and 360+ one-click services on your own servers.

⭐ **68,674 Stars**（+28）　🍴 **6,334 Forks**（+1）　/　🟢 **39 Open Issues**　/　PHP

Topics: `coolify` / `databases` / `deployment` / `docker` / `docker-compose` / `inertiajs` / `laravel` / `mariadb`

# 最近プッシュされたMCP・関連ツール候補

スター数ランキングとは別に、最近コードがプッシュされたリポジトリを表示します。古いスター数だけではなく、現在も開発が動いていそうな候補を探すための一覧です。

## プッシュ順 1位 [unslothai/unsloth](https://github.com/unslothai/unsloth)

Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.

⭐ **85,216 Stars**（+96）　🍴 **7,993 Forks**（+9）　/　Python　/　最終プッシュ: 2026-12-25

Topics: `agent` / `ai` / `chatgpt` / `deepseek` / `fine-tuning` / `gemma` / `image-generation` / `llama`

## プッシュ順 2位 [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale)

Open-source agent for terminal, web, and desktop. Contributions always welcome!

⭐ **41,318 Stars**（-1）　🍴 **3,613 Forks**（+1）　/　Rust　/　最終プッシュ: 2026-12-25

Topics: `agent-client-protocol` / `agent-orchestration` / `ai-agent` / `ai-coding` / `cli` / `coding-agent` / `deepseek` / `developer-tools`

## プッシュ順 3位 [stablyai/orca](https://github.com/stablyai/orca)

Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

⭐ **213,305 Stars**（+2,624）　🍴 **13,870 Forks**（+197）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `ade` / `agent-ide` / `ai-agents` / `automation` / `bot` / `claude-code` / `codex` / `ghostty`

## プッシュ順 4位 [mlflow/mlflow](https://github.com/mlflow/mlflow)

The open source AI engineering platform for agents, LLMs, and ML models. MLflow enables teams of all sizes to debug, evaluate, monitor, and optimize production-quality AI applications while controlling costs and managing access to models and data.

⭐ **30,288 Stars**（+226）　🍴 **6,844 Forks**（+14）　/　Python　/　最終プッシュ: 2026-12-25

Topics: `agentops` / `agents` / `ai` / `ai-governance` / `apache-spark` / `evaluation` / `langchain` / `llm-evaluation`

## プッシュ順 5位 [kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)

Full-stack React starter kit for multi-tenant SaaS. TypeScript, Bun, tRPC, PostgreSQL, Stripe, and Cloudflare Workers. Run AI coding agents in parallel with a separate database and ports per Git worktree.

⭐ **23,750 Stars**（±0）　🍴 **4,186 Forks**（-1）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `better-auth` / `bun` / `cloudflare-workers` / `drizzle-orm` / `git-worktrees` / `hono` / `monorepo` / `postgresql`

## プッシュ順 6位 [Yeachan-Heo/oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex)

OmX - Oh My codeX: Your codex is not alone. Add hooks, agent teams, HUDs, and so much more.

⭐ **33,989 Stars**（+4）　🍴 **2,542 Forks**（-1）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `topicなし`

## プッシュ順 7位 [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux)

Open source Ghostty-based macOS terminal with vertical tabs and notifications for AI coding agents. Built for multitasking, organization, and programmability.

⭐ **29,325 Stars**（+9）　🍴 **2,788 Forks**（+2）　/　Swift　/　最終プッシュ: 2026-12-25

Topics: `amp` / `claude-code` / `cli` / `codex` / `coding-agents` / `gemini` / `ghostty` / `macos`

## プッシュ順 8位 [openclaw/openclaw](https://github.com/openclaw/openclaw)

The AI that really does things. Any OS. Any Platform. The lobster way. 🦞

⭐ **396,809 Stars**（+60）　🍴 **83,293 Forks**（+3）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `ai` / `assistant` / `crustacean` / `molty` / `openclaw` / `own-your-data` / `personal`

## プッシュ順 9位 [pingdotgg/t3code](https://github.com/pingdotgg/t3code)

The best way to control Claude Code, Codex and more from any computer or phone

⭐ **112,199 Stars**（+1,260）　🍴 **18,492 Forks**（+143）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `agent-orchestration` / `agents` / `ai` / `chatgpt` / `claude` / `claude-code` / `code` / `vibe-coding`

## プッシュ順 10位 [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

Open-source AI coding agent for terminal, IDE, desktop, browser & chat — MCP, subagents, skills, multi-model (OpenAI/Anthropic/Gemini/Qwen) & SDK.

⭐ **31,587 Stars**（+21）　🍴 **3,667 Forks**（+6）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `agentic` / `ai` / `ai-agent` / `ai-coding` / `cli` / `coding-agent` / `developer-tools` / `llm`

## プッシュ順 11位 [trycua/cua](https://github.com/trycua/cua)

Scale computer-use 2.0 with open-source drivers, cross-OS sandboxes, and benchmarks for training, evaluation, and data generation.

⭐ **37,099 Stars**（+81）　🍴 **2,823 Forks**（+10）　/　Rust　/　最終プッシュ: 2026-12-25

Topics: `agent` / `ai-agent` / `apple` / `computer-use` / `computer-use-agent` / `containerization` / `cua` / `desktop-automation`

## プッシュ順 12位 [sgl-project/sglang](https://github.com/sgl-project/sglang)

SGLang is a high-performance serving framework for large language models and multimodal models.

⭐ **40,210 Stars**（+33）　🍴 **11,981 Forks**（+41）　/　Python　/　最終プッシュ: 2026-12-25

Topics: `attention` / `blackwell` / `cuda` / `deepseek` / `diffusion` / `glm` / `gpt-oss` / `inference`

## プッシュ順 13位 [openbot-hub/openbot](https://github.com/openbot-hub/openbot)

OpenBot — Run a team of AI agents on your computer. Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace.

⭐ **19,420 Stars**（+175）　🍴 **1,928 Forks**（+22）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `ai-agents` / `bun` / `codex` / `electron` / `local-first` / `macos` / `solidjs` / `typescript`

## プッシュ順 14位 [appwrite/appwrite](https://github.com/appwrite/appwrite)

The open-source cloud for agents & devs. Including Auth, Databases, Storage, Functions, Messaging, Hosting, Realtime, WAF and more

⭐ **59,391 Stars**（+34）　🍴 **5,945 Forks**（+3）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `android` / `appwrite` / `backend` / `backend-as-a-service` / `docker` / `firebase` / `firewall` / `flutter`

## プッシュ順 15位 [storytold/filmcraft](https://github.com/storytold/filmcraft)

FilmCraft: An open-source, nonlinear video editor written from scratch in pure Rust

⭐ **20,322 Stars**（+26）　🍴 **7,976 Forks**（+12）　/　Rust　/　最終プッシュ: 2026-12-25

Topics: `art` / `rust` / `video` / `video-editing` / `video-editor` / `video-processing`

## プッシュ順 16位 [longbridge/gpui-kit](https://github.com/longbridge/gpui-kit)

Rust GUI components for building fantastic cross-platform desktop application by using GPUI.

⭐ **23,932 Stars**（+60）　🍴 **1,515 Forks**（+5）　/　Rust　/　最終プッシュ: 2026-12-25

Topics: `desktop-application` / `gpui` / `rust` / `uikit`

## プッシュ順 17位 [anefzaoui/misterdownloadmanager](https://github.com/anefzaoui/misterdownloadmanager)

misterdownloadmanager: The ultimate open-source, clean-room download manager written from scratch in pure Rust for Windows, Mac, and Linux

⭐ **27,182 Stars**（+191）　🍴 **2,227 Forks**（+11）　/　Rust　/　最終プッシュ: 2026-12-25

Topics: `bittorrent-client` / `debrid` / `download-accelerator` / `download-manager` / `downloadmanager` / `egui` / `file-downloader` / `gallery-dl`

## プッシュ順 18位 [morluto/rea](https://github.com/morluto/rea)

Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:

⭐ **510,807 Stars**（+912）　🍴 **121,431 Forks**（+126）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `agent-skills` / `ai` / `android` / `claude-code` / `cli` / `cpp` / `dsh-plugin` / `html`

## プッシュ順 19位 [storytold/wordcraft](https://github.com/storytold/wordcraft)

WordCraft: an open-source, clean-room word processor in pure Rust

⭐ **19,674 Stars**（+24）　🍴 **5,445 Forks**（+11）　/　Rust　/　最終プッシュ: 2026-12-25

Topics: `topicなし`

## プッシュ順 20位 [yetone/magpie](https://github.com/yetone/magpie)

Pool every plan you pay for — Claude, ChatGPT, Copilot, GLM Coding Plan, Kimi Code and more — and use them in any agent: Claude Code, Codex, Claude Desktop… When one runs out, the next takes over.

⭐ **52,290 Stars**（+332）　🍴 **4,995 Forks**（+39）　/　Go　/　最終プッシュ: 2026-12-25

Topics: `ai-agents` / `chatgpt` / `claude` / `claude-code` / `codex` / `deepseek` / `gemini-cli` / `github-copilot`

## プッシュ順 21位 [getpaseo/paseo](https://github.com/getpaseo/paseo)

Orchestrate multiple coding agents from desktop and mobile

⭐ **28,912 Stars**（+89）　🍴 **3,632 Forks**（+12）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `ade` / `agents` / `android` / `claude-code` / `codex` / `copilot` / `developer-tools` / `hermes`

## プッシュ順 22位 [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

Autonomous Hacking Agent for Red Team

⭐ **23,955 Stars**（+355）　🍴 **4,079 Forks**（+59）　/　Python　/　最終プッシュ: 2026-12-25

Topics: `agent` / `ai` / `ai-penetration-testing` / `aof` / `autonomous-exploit-testing` / `cybersecurity` / `generative-ai` / `hacking`

## プッシュ順 23位 [kortix-ai/CompanyOS](https://github.com/kortix-ai/CompanyOS)

Kortix CompanyOS – the open-source operating system for the AI-native company. Connect every data source, orchestrate agents, and keep their skills, memory and connectors in one git repo you own. Any model, in our cloud or yours.

⭐ **20,973 Stars**（+8）　🍴 **3,486 Forks**（+1）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `agent-orchestration` / `agent-platform` / `agentic-ai` / `ai` / `ai-agents` / `ai-assistant` / `ai-workspace` / `claude-cowork-alternative`

## プッシュ順 24位 [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code)

An agent-managed museum exhibit, built in Rust with Gajae-Code / LazyCodex — developed and maintained with no human intervention.

⭐ **194,083 Stars**（-31）　🍴 **106,415 Forks**（-23）　/　Rust　/　最終プッシュ: 2026-12-25

Topics: `topicなし`

## プッシュ順 25位 [bytedance/deer-flow](https://github.com/bytedance/deer-flow)

An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.

⭐ **86,789 Stars**（+26）　🍴 **12,386 Forks**（+9）　/　Python　/　最終プッシュ: 2026-12-25

Topics: `agent` / `agentic` / `agentic-framework` / `agentic-workflow` / `ai` / `ai-agents` / `deep-research` / `harness`

## プッシュ順 26位 [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)

~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.

⭐ **96,427 Stars**（+272）　🍴 **15,441 Forks**（+46）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `a2a` / `ai-agents` / `ai-gateway` / `anthropic` / `claude` / `claude-code` / `cline` / `codex`

## プッシュ順 27位 [anthropics/claude-code](https://github.com/anthropics/claude-code)

Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natural language commands.

⭐ **160,450 Stars**（+110）　🍴 **24,857 Forks**（+10）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `topicなし`

## プッシュ順 28位 [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft)

SolidCraft: an open-source parametric 3D CAD application built in pure Rust. Desktop, web, and automation through MCP.

⭐ **22,975 Stars**（+118）　🍴 **3,376 Forks**（+16）　/　Rust　/　最終プッシュ: 2026-12-25

Topics: `3d-modeling` / `brep` / `cad` / `egui` / `mcp` / `parametric-cad` / `rust` / `step`

## プッシュ順 29位 [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)

VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, video dubbing, dictation, transcription & audiobook creation in 646 languages.

⭐ **135,626 Stars**（+415）　🍴 **15,208 Forks**（+49）　/　Python　/　最終プッシュ: 2026-12-25

Topics: `ai` / `audiobook` / `cuda` / `dubbing` / `elevenlabs-alternative` / `huggingface` / `local-first` / `mlx`

## プッシュ順 30位 [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.

⭐ **113,842 Stars**（+432）　🍴 **10,787 Forks**（+76）　/　TypeScript　/　最終プッシュ: 2026-12-25

Topics: `agent-skills` / `ai` / `ai-agents` / `ai-video` / `ai-video-editor` / `animation` / `claude-code` / `ffmpeg`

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
