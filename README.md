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
最終更新: **2026-12-04 08:17:27 JST**

MCP関連リポジトリに加え、Claude Code周辺で活用候補になりそうな関連ツールをGitHub Search APIで毎日自動収集してランキング化しています。

Stars / Forks の差分は、UTC基準の前日データ（2026-12-02）との差分です。
CSVには最大500件を保存し、本文では上位100件を表示しています。

> 注意: この一覧はClaude Codeでの動作を保証するものではありません。  
> MCP関連ツールまたはClaude Code関連ツール候補を探すための入口として利用してください。

# 注目MCP・関連ツール候補ランキング

## 1位 [public-apis/public-apis](https://github.com/public-apis/public-apis)

A collective list of free APIs

⭐ **502,823 Stars**（+167）　🍴 **56,779 Forks**（+65）　/　🟢 **3,188 Open Issues**　/　Python

Topics: `api` / `apis` / `dataset` / `development` / `free` / `list` / `lists` / `open-source`

## 2位 [morluto/rea](https://github.com/morluto/rea)

Reverse engineer anything with agents, from app behavior down to native binaries.

⭐ **488,495 Stars**（+1,210）　🍴 **118,134 Forks**（+184）　/　🟢 **1,188 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai` / `android` / `claude-code` / `cli` / `cpp` / `dsh-plugin` / `html`

## 3位 [openclaw/openclaw](https://github.com/openclaw/openclaw)

The AI that really does things. Any OS. Any Platform. The lobster way. 🦞

⭐ **395,622 Stars**（+42）　🍴 **83,073 Forks**（+2）　/　🟢 **9,743 Open Issues**　/　TypeScript

Topics: `ai` / `assistant` / `crustacean` / `molty` / `openclaw` / `own-your-data` / `personal`

## 4位 [mattpocock/skills](https://github.com/mattpocock/skills)

Skills for Real Engineers. Straight from my .agents directory.

⭐ **338,588 Stars**（+711）　🍴 **28,559 Forks**（+76）　/　🟢 **254 Open Issues**　/　Shell

Topics: `topicなし`

## 5位 [obra/superpowers](https://github.com/obra/superpowers)

An agentic skills framework & software development methodology that works.

⭐ **332,232 Stars**（+832）　🍴 **29,727 Forks**（+73）　/　🟢 **389 Open Issues**　/　Shell

Topics: `ai` / `brainstorming` / `coding` / `obra` / `sdlc` / `skills` / `subagent-driven-development` / `superpowers`

## 6位 [affaan-m/ECC](https://github.com/affaan-m/ECC)

The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.

⭐ **315,903 Stars**（+605）　🍴 **46,292 Forks**（+83）　/　🟢 **275 Open Issues**　/　JavaScript

Topics: `ai-agents` / `anthropic` / `claude` / `claude-code` / `developer-tools` / `llm` / `mcp` / `productivity`

## 7位 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

The agent that grows with you

⭐ **268,081 Stars**（+286）　🍴 **61,067 Forks**（+77）　/　🟢 **54,299 Open Issues**　/　Python

Topics: `ai` / `ai-agent` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-code` / `codex`

## 8位 [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)

A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls.

⭐ **238,297 Stars**（+230）　🍴 **23,647 Forks**（+13）　/　🟢 **139 Open Issues**　/　不明

Topics: `topicなし`

## 9位 [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

⭐ **216,216 Stars**（+856）　🍴 **11,535 Forks**（+54）　/　🟢 **879 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `ai-crawler` / `ai-scraping` / `ai-search` / `crawler` / `data-extraction` / `html-to-markdown`

## 10位 [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)

Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.

⭐ **204,285 Stars**（+651）　🍴 **11,732 Forks**（+62）　/　🟢 **375 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `claude` / `claude-code` / `claude-code-plugin` / `cursor-rules` / `developer-tools` / `llm`

## 11位 [anthropics/skills](https://github.com/anthropics/skills)

Public repository for Agent Skills

⭐ **204,027 Stars**（+395）　🍴 **23,887 Forks**（+46）　/　🟢 **1,599 Open Issues**　/　Python

Topics: `agent-skills`

## 12位 [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code)

An agent-managed museum exhibit, built in Rust with Gajae-Code / LazyCodex — developed and maintained with no human intervention.

⭐ **194,668 Stars**（-14）　🍴 **106,911 Forks**（-22）　/　🟢 **6 Open Issues**　/　Rust

Topics: `topicなし`

## 13位 [ollama/ollama](https://github.com/ollama/ollama)

Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.

⭐ **189,017 Stars**（+127）　🍴 **19,372 Forks**（+31）　/　🟢 **4,932 Open Issues**　/　Go

Topics: `deepseek` / `gemma` / `glm` / `go` / `golang` / `gpt-oss` / `llama` / `llm`

## 14位 [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)

AutoGPT gives you a team of AI experts for research, content, sales, and operations. Use the managed platform or self-host with your own infrastructure and model access.

⭐ **188,271 Stars**（+17）　🍴 **45,807 Forks**（-1）　/　🟢 **854 Open Issues**　/　Python

Topics: `agentic-ai` / `agents` / `ai` / `ai-agents` / `artificial-intelligence` / `automation` / `autonomous-agents` / `claude`

## 15位 [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)

A complete AI agency at your fingertips - From frontend wizards to Reddit community ninjas, from whimsy injectors to reality checkers. Each agent is a specialized expert with personality, processes, and proven deliverables.

⭐ **172,971 Stars**（+177）　🍴 **28,276 Forks**（+76）　/　🟢 **296 Open Issues**　/　Shell

Topics: `topicなし`

## 16位 [langgenius/dify](https://github.com/langgenius/dify)

Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.

⭐ **162,380 Stars**（+74）　🍴 **25,650 Forks**（+17）　/　🟢 **1,360 Open Issues**　/　Python

Topics: `agent` / `agentic-ai` / `agentic-framework` / `agentic-workflow` / `ai` / `automation` / `claude` / `deepseek`

## 17位 [farion1231/cc-switch](https://github.com/farion1231/cc-switch)

A cross-platform desktop All-in-One assistant for Claude Code, Codex, OpenCode,DeepSeek Harness and more. Only official website: ccswitch.io

⭐ **158,992 Stars**（+231）　🍴 **10,382 Forks**（+20）　/　🟢 **761 Open Issues**　/　Rust

Topics: `ai-tools` / `claude-code` / `codex` / `deepseek-harness` / `desktop-app` / `grok` / `grokbuild` / `hermes`

## 18位 [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)

An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.

⭐ **158,183 Stars**（+584）　🍴 **16,665 Forks**（+59）　/　🟢 **90 Open Issues**　/　Python

Topics: `ai-skills` / `antigravity` / `claude` / `claude-code` / `codex` / `command-line` / `copilot` / `cursor-ai`

## 19位 [anthropics/claude-code](https://github.com/anthropics/claude-code)

Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natural language commands.

⭐ **158,011 Stars**（+99）　🍴 **25,165 Forks**（+18）　/　🟢 **16,016 Open Issues**　/　TypeScript

Topics: `topicなし`

## 20位 [langflow-ai/langflow](https://github.com/langflow-ai/langflow)

Langflow is a powerful tool for building and deploying AI-powered agents and workflows.

⭐ **157,088 Stars**（+16）　🍴 **10,490 Forks**（+7）　/　🟢 **1,414 Open Issues**　/　Python

Topics: `agents` / `chatgpt` / `generative-ai` / `large-language-models` / `multiagent` / `react-flow`

## 21位 [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)

Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, every edge explained, no vector store.

⭐ **156,686 Stars**（+379）　🍴 **15,070 Forks**（+40）　/　🟢 **1,763 Open Issues**　/　Python

Topics: `ai-agents` / `antigravity` / `ast` / `claude-code` / `code-analysis` / `code-search` / `codex` / `cursor`

## 22位 [stablyai/orca](https://github.com/stablyai/orca)

Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

⭐ **154,152 Stars**（+2,588）　🍴 **9,891 Forks**（+150）　/　🟢 **10,647 Open Issues**　/　TypeScript

Topics: `agent-ide` / `ai-agents` / `automation` / `bot` / `claude-code` / `codex` / `ghostty` / `grok-bot`

## 23位 [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)

利用 AI 大模型和自动化工作流，根据主题或关键词一键生成高清短视频。Generate HD short videos from a topic or keyword with an automated AI workflow.

⭐ **147,456 Stars**（+171）　🍴 **23,809 Forks**（+38）　/　🟢 **87 Open Issues**　/　Python

Topics: `ai-video-generator` / `content-creation` / `ffmpeg` / `instagram-reels` / `llm` / `python` / `short-video` / `subtitles`

## 24位 [x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)

FULL Augment Code, Claude Code, Cluely, CodeBuddy, Comet, Cursor, Devin AI, Junie, Kiro, Leap.new, Lovable, Manus, NotionAI, Orchids.app, Perplexity, Poke, Qoder, Replit, Same.dev, Trae, Traycer AI, VSCode Agent, Warp.dev, Windsurf, Xcode, Z.ai Code, Dia & v0. (And other Open Sourced) System Prompts, Internal Tools & AI Models

⭐ **145,009 Stars**（+29）　🍴 **34,602 Forks**（-1）　/　🟢 **160 Open Issues**　/　不明

Topics: `ai` / `bolt` / `cluely` / `copilot` / `cursor` / `cursorai` / `devin` / `github-copilot`

## 25位 [garrytan/gstack](https://github.com/garrytan/gstack)

Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.

⭐ **143,384 Stars**（+107）　🍴 **21,185 Forks**（+42）　/　🟢 **53 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai-agents` / `claude-code` / `code-review` / `codex`

## 26位 [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw)

Virtual whiteboard for sketching hand-drawn like diagrams

⭐ **136,860 Stars**（+86）　🍴 **16,471 Forks**（+23）　/　🟢 **3,689 Open Issues**　/　TypeScript

Topics: `canvas` / `collaboration` / `diagrams` / `drawing` / `hacktoberfest` / `productivity` / `whiteboard`

## 27位 [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)

Agent skills that give coding agents taste: art direction, reference images and a browser check instead of generic AI pages

⭐ **125,175 Stars**（+484）　🍴 **8,475 Forks**（+31）　/　🟢 **34 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `anti-slop` / `claude-code` / `codex` / `cursor` / `design-system` / `frontend`

## 28位 [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)

why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable.

⭐ **124,713 Stars**（+250）　🍴 **7,307 Forks**（+14）　/　🟢 **146 Open Issues**　/　Go

Topics: `ai` / `anthropic` / `caveman` / `claude` / `claude-code` / `llm` / `meme` / `prompt-engineering`

## 29位 [browser-use/browser-use](https://github.com/browser-use/browser-use)

Browser Use: open source browser agent infrastructure

⭐ **122,698 Stars**（+101）　🍴 **13,735 Forks**（+13）　/　🟢 **593 Open Issues**　/　Python

Topics: `ai-agents` / `ai-tools` / `browser-agent` / `browser-automation` / `browser-use` / `cdp` / `cloud-browser` / `computer-use`

## 30位 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

Production-grade engineering skills for AI coding agents.

⭐ **122,435 Stars**（+327）　🍴 **12,739 Forks**（+32）　/　🟢 **102 Open Issues**　/　JavaScript

Topics: `agent-skills` / `antigravity` / `claude-code` / `codex` / `cursor` / `skills`

## 31位 [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)

VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, video dubbing, dictation, transcription & audiobook creation in 646 languages.

⭐ **122,263 Stars**（+439）　🍴 **13,672 Forks**（+61）　/　🟢 **18 Open Issues**　/　Python

Topics: `ai` / `audiobook` / `cuda` / `dubbing` / `elevenlabs-alternative` / `huggingface` / `local-first` / `mlx`

## 32位 [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)

Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More

⭐ **121,596 Stars**（+205）　🍴 **10,595 Forks**（+18）　/　🟢 **84 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `ai-memory` / `anthropic` / `artificial-intelligence` / `chromadb` / `claude` / `claude-agent-sdk`

## 33位 [pbakaus/impeccable](https://github.com/pbakaus/impeccable)

The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.

⭐ **121,538 Stars**（+583）　🍴 **7,331 Forks**（+46）　/　🟢 **65 Open Issues**　/　Rust

Topics: `agent-skills` / `ai` / `anti-slop` / `design` / `slop`

## 34位 [paperclipai/paperclip](https://github.com/paperclipai/paperclip)

The open-source app everyone uses to manage agents at work

⭐ **119,225 Stars**（+243）　🍴 **19,867 Forks**（+46）　/　🟢 **6,941 Open Issues**　/　TypeScript

Topics: `acpx` / `agent-orchestration` / `agent-skills` / `agentic-ai` / `ai-agents` / `ai-engineering` / `ai-governance` / `ai-tools`

## 35位 [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)

Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.

⭐ **116,945 Stars**（+227）　🍴 **10,559 Forks**（+28）　/　🟢 **180 Open Issues**　/　Python

Topics: `agent-infrastructure` / `ai-agent` / `ai-search` / `automation` / `bilibili` / `claude-code` / `cli` / `cursor`

## 36位 [nexu-io/open-design](https://github.com/nexu-io/open-design)

The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Create motion, prototypes, websites, apps, dashboards, presentations, images, and videos with your team and AI agents. Share work, exchange feedback, and iterate together in one workspace.

⭐ **110,881 Stars**（+124）　🍴 **12,495 Forks**（+16）　/　🟢 **1,531 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai-design` / `byok` / `claude-code-for-design` / `claude-design` / `codex-design` / `cursor-design` / `deepseek`

## 37位 [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

An open-source AI agent that brings the power of Gemini directly into your terminal.

⭐ **109,565 Stars**（+34）　🍴 **15,075 Forks**（+7）　/　🟢 **788 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `cli` / `gemini` / `gemini-api` / `mcp-client` / `mcp-server`

## 38位 [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling)

🕷️ The BEST Web Scraping framework that handles everything from a single request to a full-scale crawl! Don't be shy, join here:  and follow here for daily tips and tricks:

⭐ **107,857 Stars**（+177）　🍴 **11,363 Forks**（+30）　/　🟢 **21 Open Issues**　/　Python

Topics: `ai` / `ai-scraping` / `automation` / `crawler` / `crawling` / `crawling-python` / `data` / `data-extraction`

## 39位 [ruvnet/RuView](https://github.com/ruvnet/RuView)

π RuView turns commodity WiFi signals into real-time spatial intelligence, vital sign monitoring, and presence detection — all without a single pixel of video.

⭐ **105,986 Stars**（+88）　🍴 **13,855 Forks**（+13）　/　🟢 **636 Open Issues**　/　Rust

Topics: `claude` / `claude-code` / `esp32` / `firmware` / `home-assistant` / `home-automation` / `iot` / `mcp`

## 40位 [tt-a1i/archify](https://github.com/tt-a1i/archify)

Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.

⭐ **102,939 Stars**（+405）　🍴 **7,038 Forks**（+27）　/　🟢 **374 Open Issues**　/　JavaScript

Topics: `agent-skills` / `ai-agents` / `architecture-diagram` / `claude-code` / `claude-skills` / `code-analysis` / `codex` / `coding-agents`

## 41位 [microsoft/playwright](https://github.com/microsoft/playwright)

Playwright is a framework for Web Testing and Automation. It allows testing Chromium, Firefox and WebKit with a single API.

⭐ **101,707 Stars**（+82）　🍴 **7,056 Forks**（+10）　/　🟢 **51 Open Issues**　/　TypeScript

Topics: `automation` / `chrome` / `chromium` / `e2e-testing` / `electron` / `end-to-end-testing` / `firefox` / `javascript`

## 42位 [OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut)

The open-source CapCut alternative

⭐ **99,832 Stars**（+61）　🍴 **10,001 Forks**（+6）　/　🟢 **390 Open Issues**　/　TypeScript

Topics: `editor` / `oss` / `videoeditor`

## 43位 [puppeteer/puppeteer](https://github.com/puppeteer/puppeteer)

JavaScript API for Chrome and Firefox

⭐ **95,938 Stars**（+4）　🍴 **9,610 Forks**（+1）　/　🟢 **193 Open Issues**　/　TypeScript

Topics: `automation` / `chrome` / `chromium` / `developer-tools` / `firefox` / `headless-chrome` / `node-module` / `testing`

## 44位 [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.

⭐ **95,343 Stars**（+582）　🍴 **8,998 Forks**（+98）　/　🟢 **306 Open Issues**　/　TypeScript

Topics: `agent-skills` / `ai` / `ai-agents` / `ai-video` / `ai-video-editor` / `animation` / `claude-code` / `ffmpeg`

## 45位 [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything)

Graphs that teach > graphs that impress. Turn any code into an interactive knowledge graph you can explore, search, and ask questions about. Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more.

⭐ **95,330 Stars**（+128）　🍴 **8,118 Forks**（+11）　/　🟢 **379 Open Issues**　/　TypeScript

Topics: `antigravity-skills` / `business-knowledge` / `claude-code` / `claude-skills` / `codebase-analysis` / `codex` / `codex-skills` / `developer-tools-ai-agent`

## 46位 [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)

🙌 OpenHands: AI-Driven Development

⭐ **94,830 Stars**（+66）　🍴 **12,727 Forks**（+9）　/　🟢 **1,284 Open Issues**　/　TypeScript

Topics: `agent` / `artificial-intelligence` / `chatgpt` / `claude-ai` / `cli` / `developer-tools` / `gpt` / `llm`

## 47位 [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

Model Context Protocol Reference Servers

⭐ **92,497 Stars**（+43）　🍴 **12,022 Forks**（+3）　/　🟢 **19 Open Issues**　/　TypeScript

Topics: `topicなし`

## 48位 [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)

OmniRoute is a free, open-source (MIT) AI gateway: one OpenAI-compatible endpoint for 375 providers and 1,400+ models, with smart routing, quota-aware fallback, caching and token compression. Works with Claude Code, Codex, Cursor, Cline and Copilot. Created by Diego Souza.

⭐ **92,053 Stars**（+197）　🍴 **14,454 Forks**（+51）　/　🟢 **1,089 Open Issues**　/　TypeScript

Topics: `a2a` / `ai-agents` / `ai-gateway` / `anthropic` / `claude` / `claude-code` / `cline` / `codex`

## 49位 [storybookjs/storybook](https://github.com/storybookjs/storybook)

Storybook is the industry standard workshop for building, documenting, and testing UI components in isolation

⭐ **91,874 Stars**（+18）　🍴 **10,593 Forks**（-7）　/　🟢 **1,871 Open Issues**　/　TypeScript

Topics: `angular` / `components` / `design-systems` / `documentation` / `html` / `javascript` / `react` / `react-native`

## 50位 [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

⭐ **91,451 Stars**（+33）　🍴 **14,216 Forks**（+4）　/　🟢 **329 Open Issues**　/　TypeScript

Topics: `agent` / `ai` / `dashboard` / `gemini-cli-extension` / `geopolitics` / `mcp` / `mcp-server` / `monitoring`

## 51位 [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat)

✨ Zero-config AI chat assistant. No API key needed — sign up and instantly chat with GPT-5, Claude 4, Gemini 2.5, DeepSeek & 100+ top models. Pay-as-you-go save...

⭐ **88,995 Stars**（-4）　🍴 **58,361 Forks**（-18）　/　🟢 **879 Open Issues**　/　TypeScript

Topics: `calclaude` / `claude` / `cross-platform` / `desktop` / `fe` / `gemini` / `gemini-pro` / `gemini-server`

## 52位 [rtk-ai/rtk](https://github.com/rtk-ai/rtk)

CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies

⭐ **88,708 Stars**（+119）　🍴 **5,723 Forks**（+9）　/　🟢 **1,749 Open Issues**　/　Rust

Topics: `agentic-coding` / `ai-coding` / `anthropic` / `claude-code` / `cli` / `command-line-tool` / `cost-reduction` / `developer-tools`

## 53位 [pingdotgg/t3code](https://github.com/pingdotgg/t3code)

The best way to control Claude Code, Codex and more from any computer or phone

⭐ **88,481 Stars**（+1,139）　🍴 **15,329 Forks**（+145）　/　🟢 **4,357 Open Issues**　/　TypeScript

Topics: `agent-orchestration` / `agents` / `ai` / `chatgpt` / `claude` / `claude-code` / `code` / `vibe-coding`

## 54位 [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)

Official Crawl4AI Cloud: a hosted web scraping, extraction, and search API for AI agents. Free API key, 1,000 credits a month, no card. Fully open source: this repo is the Apache-2.0 crawler that powers it, and you can self-host it.

⭐ **88,454 Stars**（+58）　🍴 **9,246 Forks**（+11）　/　🟢 **386 Open Issues**　/　Python

Topics: `ai` / `ai-agents` / `crawl4ai-cloud` / `crawler` / `data-extraction` / `llm` / `markdown` / `mcp`

## 55位 [lobehub/lobehub](https://github.com/lobehub/lobehub)

🤯 LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week.

⭐ **86,411 Stars**（+40）　🍴 **16,394 Forks**（+5）　/　🟢 **1,385 Open Issues**　/　TypeScript

Topics: `agent` / `agent-collaboration` / `agent-harness` / `loop-engineering` / `mcp` / `personal-assistant` / `proactive-agent` / `skills`

## 56位 [bytedance/deer-flow](https://github.com/bytedance/deer-flow)

An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.

⭐ **86,104 Stars**（+28）　🍴 **12,165 Forks**（+4）　/　🟢 **1,002 Open Issues**　/　Python

Topics: `agent` / `agentic` / `agentic-framework` / `agentic-workflow` / `ai` / `ai-agents` / `deep-research` / `harness`

## 57位 [laravel/laravel](https://github.com/laravel/laravel)

Laravel is a web application framework with expressive, elegant syntax. We’ve already laid the foundation for your next big idea — freeing you to create without sweating the small things.

⭐ **85,522 Stars**（+25）　🍴 **25,308 Forks**（-3）　/　🟢 **33 Open Issues**　/　Blade

Topics: `framework` / `laravel` / `php`

## 58位 [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)

World's first open-source, agentic video production system. 12 production pipelines, 100+ tools, 700+ agent skill and production-knowledge files. Turn your AI coding assistant into a full video production studio.

⭐ **85,355 Stars**（+251）　🍴 **11,673 Forks**（+43）　/　🟢 **376 Open Issues**　/　Python

Topics: `agent` / `agentic-ai` / `ai` / `claude` / `copilot` / `cursor` / `elevenlabs` / `ffmpeg`

## 59位 [storytold/photocraft](https://github.com/storytold/photocraft)

PhotoCraft: An open-source photo editor written from scratch in pure Rust

⭐ **82,856 Stars**（+172）　🍴 **14,520 Forks**（+28）　/　🟢 **7,304 Open Issues**　/　Rust

Topics: `art` / `image-editing` / `image-editing-software` / `image-editor` / `images` / `photo-editing` / `rust`

## 60位 [ruvnet/ruflo](https://github.com/ruvnet/ruflo)

🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive me...

⭐ **82,829 Stars**（+43）　🍴 **9,767 Forks**（+7）　/　🟢 **600 Open Issues**　/　TypeScript

Topics: `agent-memory` / `agent-orchestration` / `agentic-ai` / `agentic-workflow` / `ai-agents` / `autonomous-agents` / `claude` / `claude-code`

## 61位 [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)

AI turns documents or topics into real, native PowerPoint decks—with native shapes, transitions and animations, data-backed charts and tables on demand, audio narration from speaker notes, and support for your own .pptx templates. · by Hugo He

⭐ **82,199 Stars**（+208）　🍴 **6,379 Forks**（+13）　/　🟢 **3 Open Issues**　/　Python

Topics: `ai-agent` / `aippt` / `office` / `powerpoint` / `powerpoint-generation` / `ppt` / `pptx` / `presentation`

## 62位 [netdata/netdata](https://github.com/netdata/netdata)

Full-stack observability · Metrics · Logs · Traces · Flows · Topology · Infrastructure · APM · NPM · DBM · RUM · Synthetics · Cloud · AI SRE · OpenTelemetry · SNMP · NetFlow/IPFIX/sFlow · IPMI · Redfish · 2000+ integrations

⭐ **81,771 Stars**（+20）　🍴 **6,751 Forks**（+4）　/　🟢 **505 Open Issues**　/　Go

Topics: `ai` / `anomaly-detection` / `dashboard` / `data-visualization` / `database` / `devops` / `docker` / `grafana`

## 63位 [abi/screenshot-to-code](https://github.com/abi/screenshot-to-code)

Drop in a screenshot and convert it to clean code (HTML/Tailwind/React/Vue)

⭐ **81,570 Stars**（+17）　🍴 **9,986 Forks**（+1）　/　🟢 **150 Open Issues**　/　Python

Topics: `topicなし`

## 64位 [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)

Learn AI Engineering! Learn it. Build it. Ship it for others.

⭐ **81,521 Stars**（+68）　🍴 **14,680 Forks**（+20）　/　🟢 **72 Open Issues**　/　Python

Topics: `agents` / `ai` / `ai-agents` / `ai-engineering` / `computer-vision` / `course` / `deep-learning` / `dsh`

## 65位 [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)

Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers. Library, proxy, MCP server.

⭐ **81,455 Stars**（+68）　🍴 **6,424 Forks**（+10）　/　🟢 **399 Open Issues**　/　Python

Topics: `agent` / `ai` / `anthropic` / `claude-code` / `compression` / `context-engineering` / `context-window` / `cursor`

## 66位 [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)

Bash is all you need -  A nano claude code–like 「agent harness」, built from 0 to 1

⭐ **81,288 Stars**（+51）　🍴 **12,944 Forks**（+2）　/　🟢 **62 Open Issues**　/　Python

Topics: `agent` / `agent-development` / `ai-agent` / `claude` / `claude-code` / `educational` / `llm` / `python`

## 67位 [unslothai/unsloth](https://github.com/unslothai/unsloth)

Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen3.8, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.

⭐ **80,707 Stars**（+56）　🍴 **7,559 Forks**（+2）　/　🟢 **705 Open Issues**　/　Python

Topics: `agent` / `ai` / `chatgpt` / `deepseek` / `fine-tuning` / `gemma` / `image-generation` / `llama`

## 68位 [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

⭐ **80,203 Stars**（+655）　🍴 **7,386 Forks**（+122）　/　🟢 **38 Open Issues**　/　Python

Topics: `agent-skills` / `artificial-intelligence` / `automation` / `bot` / `command-line` / `data-science` / `dsh` / `dsh-plugin`

## 69位 [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)

Pre-indexed code knowledge graph, auto syncs on code changes, for Claude Code, Codex, Gemini, Cursor, OpenCode, AntiGravity, Kiro, CoPilot, and Hermes Agent — fewer tokens, fewer tool calls, 100% local

⭐ **79,501 Stars**（+66）　🍴 **5,317 Forks**（+6）　/　🟢 **259 Open Issues**　/　TypeScript

Topics: `topicなし`

## 70位 [usestrix/strix](https://github.com/usestrix/strix)

Open-source AI penetration testing tool to find and fix your app’s vulnerabilities.

⭐ **78,938 Stars**（+191）　🍴 **9,158 Forks**（+66）　/　🟢 **701 Open Issues**　/　Python

Topics: `agents` / `ai-hacking` / `ai-penetration-testing` / `ai-pentesting` / `ai-security` / `artificial-intelligence` / `bug-bounty` / `code-quality`

## 71位 [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

⭐ **78,549 Stars**（+691）　🍴 **5,462 Forks**（+38）　/　🟢 **39 Open Issues**　/　HTML

Topics: `agent-skills` / `claude-code` / `codex` / `data-visualization` / `diagrams` / `drawio` / `mermaid` / `svg`

## 72位 [eternity4719/HowToLiveBetter](https://github.com/eternity4719/HowToLiveBetter)

高性价比人生指南: 长寿防病、急救、省钱理财、法律红线、失业与工伤、医保社保、恋爱婚育、怀孕育儿、创业与做平台合规、出国与技能。每条写明成本、收益、证据等级和原始出处，只引期刊论文与官方文件。

⭐ **78,391 Stars**（+104）　🍴 **6,941 Forks**（+6）　/　🟢 **17 Open Issues**　/　HTML

Topics: `topicなし`

## 73位 [nestjs/nest](https://github.com/nestjs/nest)

A progressive TypeScript framework for Node.js backends: from a small API in one file to efficient, scalable, enterprise-grade systems 🚀

⭐ **77,291 Stars**（+11）　🍴 **8,655 Forks**（-2）　/　🟢 **47 Open Issues**　/　TypeScript

Topics: `framework` / `hacktoberfest` / `javascript` / `javascript-framework` / `microservices` / `nest` / `nestjs` / `node`

## 74位 [tw93/Mole](https://github.com/tw93/Mole)

🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running like new. Fast CLI, plus native Mac and Windows apps.

⭐ **77,087 Stars**（+130）　🍴 **2,797 Forks**（+11）　/　🟢 **9 Open Issues**　/　Shell

Topics: `analyzer` / `appcleaner` / `clean` / `cleaner` / `cleanmymac` / `command-line` / `daisydisk` / `deepseek-harness`

## 75位 [blader/humanizer](https://github.com/blader/humanizer)

Agent skill that removes signs of AI-generated writing from text

⭐ **76,706 Stars**（+415）　🍴 **6,042 Forks**（+39）　/　🟢 **15 Open Issues**　/　Python

Topics: `agent-skills` / `ai-humanizer` / `ai-writing` / `chatgpt` / `claude` / `claude-code` / `codex` / `cursor`

## 76位 [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)

Use Claude Code, Codex, Antigravity, VSCode, Pi, and OpenCode (and 6 other harnesses) for free (1.3B+ free tokens) from your terminal, app, IDE, or phone, and now from the browser with native browser sessions (multi-harness + multi-model) like OpenClaw (voice supported + ToS friendly)

⭐ **76,169 Stars**（+209）　🍴 **11,810 Forks**（+45）　/　🟢 **454 Open Issues**　/　Python

Topics: `topicなし`

## 77位 [openbq-org/OpenBB](https://github.com/openbq-org/OpenBB)

Open Data Platform for analysts, quants and AI agents.

⭐ **76,025 Stars**（+24）　🍴 **7,952 Forks**（+8）　/　🟢 **113 Open Issues**　/　Python

Topics: `ai` / `crypto` / `derivatives` / `economics` / `equity` / `finance` / `fixed-income` / `machine-learning`

## 78位 [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)

LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。  LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashbo...

⭐ **75,846 Stars**（+124）　🍴 **59,405 Forks**（+65）　/　🟢 **53 Open Issues**　/　Python

Topics: `a-stock` / `ai-agent` / `aigc` / `llm` / `quant` / `quantitative-finance` / `quantitative-trading`

## 79位 [Eugeny/tabby](https://github.com/Eugeny/tabby)

A terminal for a more modern age

⭐ **75,698 Stars**（+20）　🍴 **4,371 Forks**（+1）　/　🟢 **2,739 Open Issues**　/　TypeScript

Topics: `serial` / `ssh-client` / `telnet-client` / `terminal` / `terminal-emulators`

## 80位 [thedaviddias/Front-End-Checklist](https://github.com/thedaviddias/Front-End-Checklist)

🗂 The essential checklist for modern web development, for humans and AI agents

⭐ **74,920 Stars**（+5）　🍴 **6,772 Forks**（±0）　/　🟢 **24 Open Issues**　/　MDX

Topics: `ai-agent` / `ai-agents` / `checklist` / `css` / `front-end-developer-tool` / `front-end-development` / `frontend` / `guidelines`

## 81位 [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks)

Leaked system prompts of ChatGPT, Claude, Gemini and more. The hidden system prompt of every popular chatbot, in full, every version since May 2025. Also Anthropic Claude Code, OpenAI Codex, Google Antigravity, xAI Grok, Meta Muse, Moonshot Kimi, Alibaba Qwen, Z.ai GLM ZCode, MiniMax, Cursor, Perplexity, DeepSeek and 30+ others. Updated daily.

⭐ **74,043 Stars**（+62）　🍴 **12,183 Forks**（+28）　/　🟢 **29 Open Issues**　/　Python

Topics: `ai` / `ai-agents` / `ai-prompts` / `anthropic` / `chatbot` / `chatgpt` / `claude` / `claude-code`

## 82位 [NanmiCoder/MediaCrawler](https://github.com/NanmiCoder/MediaCrawler)

小红书笔记 \| 评论爬虫、抖音视频 \| 评论爬虫、快手视频 \| 评论爬虫、B 站视频 ｜ 评论爬虫、微博帖子 ｜ 评论爬虫、百度贴吧帖子 ｜ 百度贴吧评论回复爬虫  \| 知乎问答文章｜评论爬虫

⭐ **72,143 Stars**（+50）　🍴 **13,544 Forks**（+2）　/　🟢 **218 Open Issues**　/　Python

Topics: `topicなし`

## 83位 [cline/cline](https://github.com/cline/cline)

Autonomous coding agent as an SDK, IDE extension, or CLI assistant.

⭐ **72,052 Stars**（+13）　🍴 **8,019 Forks**（+8）　/　🟢 **1,837 Open Issues**　/　TypeScript

Topics: `topicなし`

## 84位 [docling-project/docling](https://github.com/docling-project/docling)

Get your documents ready for gen AI

⭐ **71,405 Stars**（+59）　🍴 **5,518 Forks**（+10）　/　🟢 **1,174 Open Issues**　/　Python

Topics: `ai` / `convert` / `document-parser` / `document-parsing` / `documents` / `docx` / `html` / `markdown`

## 85位 [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)

OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of graph engineering.

⭐ **71,313 Stars**（+19）　🍴 **5,940 Forks**（-1）　/　🟢 **2,872 Open Issues**　/　TypeScript

Topics: `ai` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-skills` / `codex` / `cursor`

## 86位 [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

"CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub:

⭐ **70,512 Stars**（+573）　🍴 **6,613 Forks**（+54）　/　🟢 **385 Open Issues**　/　Python

Topics: `topicなし`

## 87位 [mem0ai/mem0](https://github.com/mem0ai/mem0)

The Memory Layer for AI Agents - Drop-in memory infrastructure for AI agents and apps. Context that persists. Built for production.

⭐ **70,015 Stars**（+58）　🍴 **8,346 Forks**（+6）　/　🟢 **1,095 Open Issues**　/　Python

Topics: `agentic-memory` / `agentic-memory-system` / `agents` / `ai` / `ai-agents` / `chatgpt` / `genai` / `llm`

## 88位 [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

from vibe coding to agentic engineering - practice makes claude perfect

⭐ **69,637 Stars**（+12）　🍴 **6,903 Forks**（+1）　/　🟢 **44 Open Issues**　/　HTML

Topics: `agentic-ai` / `agentic-coding` / `agentic-engineering` / `agentic-workflow` / `ai` / `ai-agents` / `anthropic` / `best-practices`

## 89位 [openinterpreter/openinterpreter](https://github.com/openinterpreter/openinterpreter)

A coding agent for open models like Kimi K3.1 and GLM 5.3

⭐ **69,020 Stars**（+3）　🍴 **5,956 Forks**（-1）　/　🟢 **32 Open Issues**　/　Rust

Topics: `acp` / `coding-agent` / `deepseek` / `kimi` / `python` / `qwen` / `rust`

## 90位 [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view)

God's Eye View: a spy satellite simulator in your browser, except the data is real. Live open source spatial intelligence on a photorealistic 3D globe. Official site: godseyeview.ai

⭐ **67,999 Stars**（+134）　🍴 **13,530 Forks**（+43）　/　🟢 **459 Open Issues**　/　JavaScript

Topics: `3d-globe` / `cesium` / `flight-tracking` / `geospatial` / `geospatial-intelligence` / `gis` / `osint` / `photogrammetry`

## 91位 [coollabsio/coolify](https://github.com/coollabsio/coolify)

An open-source, self-hostable PaaS alternative to Vercel, Heroku & Netlify that lets you easily deploy static sites, databases, full-stack applications and 360+ one-click services on your own servers.

⭐ **67,631 Stars**（+108）　🍴 **6,200 Forks**（+21）　/　🟢 **50 Open Issues**　/　PHP

Topics: `coolify` / `databases` / `deployment` / `docker` / `docker-compose` / `inertiajs` / `laravel` / `mariadb`

## 92位 [bradtraversy/design-resources-for-developers](https://github.com/bradtraversy/design-resources-for-developers)

Curated list of design and UI resources from stock photos, web templates, CSS frameworks, UI libraries, tools and much more

⭐ **67,529 Stars**（+7）　🍴 **12,293 Forks**（+2）　/　🟢 **5 Open Issues**　/　不明

Topics: `topicなし`

## 93位 [xtekky/gpt4free](https://github.com/xtekky/gpt4free)

The official gpt4free repository \| various collection of powerful language models \| opus 4.6 gpt 5.3 kimi 2.5 deepseek v3.2 gemini 3

⭐ **67,147 Stars**（+2）　🍴 **13,419 Forks**（+1）　/　🟢 **6 Open Issues**　/　Python

Topics: `chatbot` / `chatbots` / `chatgpt` / `chatgpt-4` / `chatgpt-api` / `chatgpt-free` / `chatgpt4` / `deepseek`

## 94位 [warpdotdev/warp](https://github.com/warpdotdev/warp)

Warp is an agentic development environment, born out of the terminal.

⭐ **66,214 Stars**（+13）　🍴 **5,818 Forks**（±0）　/　🟢 **5,631 Open Issues**　/　Rust

Topics: `bash` / `linux` / `macos` / `rust` / `shell` / `terminal` / `wasm` / `zsh`

## 95位 [Nutlope/hallmark](https://github.com/Nutlope/hallmark)

Anti-AI-slop design skill for Claude Code, Cursor, and Codex.

⭐ **66,188 Stars**（+987）　🍴 **3,685 Forks**（+55）　/　🟢 **63 Open Issues**　/　CSS

Topics: `topicなし`

## 96位 [upstash/context7](https://github.com/upstash/context7)

Context7 Platform -- Up-to-date docs for AI agents

⭐ **65,845 Stars**（+49）　🍴 **3,304 Forks**（+5）　/　🟢 **83 Open Issues**　/　TypeScript

Topics: `llm` / `mcp` / `mcp-server` / `vibe-coding`

## 97位 [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)

DeepTutor: Lifelong Personalized Tutoring.

⭐ **65,412 Stars**（+248）　🍴 **7,869 Forks**（+23）　/　🟢 **399 Open Issues**　/　Python

Topics: `ai-agents` / `ai-tutor` / `clawbot` / `cli-tool` / `deepresearch` / `interactive-learning` / `learning` / `multi-agent-systems`

## 98位 [usememos/memos](https://github.com/usememos/memos)

Memos is an open-source, self-hosted note-taking app that brings your everyday thoughts together in a personal timeline. Your data stays yours, and you choose what to keep private or share.

⭐ **64,862 Stars**（+20）　🍴 **5,032 Forks**（+5）　/　🟢 **83 Open Issues**　/　TypeScript

Topics: `docker` / `foss` / `go` / `markdown` / `memo` / `microblog` / `note-taking` / `notes`

## 99位 [hindsightai/hindsight](https://github.com/hindsightai/hindsight)

Hindsight: Agent Memory That Learns

⭐ **64,644 Stars**（+88）　🍴 **7,450 Forks**（+11）　/　🟢 **166 Open Issues**　/　Python

Topics: `agentic-ai` / `agents` / `ai-memory` / `memory`

## 100位 [BerriAI/litellm](https://github.com/BerriAI/litellm)

The fastest, litest AI Gateway. Rust core with Python SDK. Call 100+ LLM APIs in OpenAI (or native) format with cost tracking, guardrails, load balancing, and logging [Bedrock, Azure, OpenAI, Anthropic, OpenAI, VertexAI, vLLM, Nvidia NIM]

⭐ **64,437 Stars**（+73）　🍴 **13,797 Forks**（+46）　/　🟢 **5,833 Open Issues**　/　Python

Topics: `ai-gateway` / `anthropic` / `azure-openai` / `bedrock` / `gateway` / `langchain` / `litellm` / `llm`

# 最近プッシュされたMCP・関連ツール候補

スター数ランキングとは別に、最近コードがプッシュされたリポジトリを表示します。古いスター数だけではなく、現在も開発が動いていそうな候補を探すための一覧です。

## プッシュ順 1位 [stablyai/orca](https://github.com/stablyai/orca)

Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

⭐ **154,152 Stars**（+2,588）　🍴 **9,891 Forks**（+150）　/　TypeScript　/　最終プッシュ: 2026-12-03

Topics: `agent-ide` / `ai-agents` / `automation` / `bot` / `claude-code` / `codex` / `ghostty` / `grok-bot`

## プッシュ順 2位 [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux)

Open source Ghostty-based macOS terminal with vertical tabs and notifications for AI coding agents. Built for multitasking, organization, and programmability.

⭐ **29,080 Stars**（+12）　🍴 **2,722 Forks**（-1）　/　Swift　/　最終プッシュ: 2026-12-03

Topics: `amp` / `claude-code` / `cli` / `codex` / `coding-agents` / `gemini` / `ghostty` / `macos`

## プッシュ順 3位 [PostHog/posthog](https://github.com/PostHog/posthog)

:hedgehog: PostHog is the leading platform for building self-driving products. Our developer tools – AI observability, analytics, session replay, flags, experiments, error tracking, logs, and more – capture all the context agents need to diagnose problems, uncover opportunities, and ship fixes. Steer it all from Slack, web, desktop, or the MCP.

⭐ **41,351 Stars**（+29）　🍴 **3,765 Forks**（-1）　/　Python　/　最終プッシュ: 2026-12-03

Topics: `ab-testing` / `ai-analytics` / `analytics` / `cdp` / `data-warehouse` / `experiments` / `feature-flags` / `javascript`

## プッシュ順 4位 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

The agent that grows with you

⭐ **268,081 Stars**（+286）　🍴 **61,067 Forks**（+77）　/　Python　/　最終プッシュ: 2026-12-03

Topics: `ai` / `ai-agent` / `ai-agents` / `anthropic` / `chatgpt` / `claude` / `claude-code` / `codex`

## プッシュ順 5位 [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view)

God's Eye View: a spy satellite simulator in your browser, except the data is real. Live open source spatial intelligence on a photorealistic 3D globe. Official site: godseyeview.ai

⭐ **67,999 Stars**（+134）　🍴 **13,530 Forks**（+43）　/　JavaScript　/　最終プッシュ: 2026-12-03

Topics: `3d-globe` / `cesium` / `flight-tracking` / `geospatial` / `geospatial-intelligence` / `gis` / `osint` / `photogrammetry`

## プッシュ順 6位 [tursodatabase/turso](https://github.com/tursodatabase/turso)

A SQL database in Rust: SQLite-compatible, now also speaking Postgres (experimental). The LLVM of databases.

⭐ **25,435 Stars**（+8）　🍴 **1,590 Forks**（+2）　/　Rust　/　最終プッシュ: 2026-12-03

Topics: `database` / `embedded-database` / `sql` / `sqlite3` / `webassembly`

## プッシュ順 7位 [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft)

SolidCraft: an open-source parametric 3D CAD application built in pure Rust. Desktop, web, and automation through MCP.

⭐ **19,735 Stars**（+101）　🍴 **2,836 Forks**（+28）　/　Rust　/　最終プッシュ: 2026-12-03

Topics: `3d-modeling` / `brep` / `cad` / `egui` / `mcp` / `parametric-cad` / `rust` / `step`

## プッシュ順 8位 [screenpipe/screenpipe](https://github.com/screenpipe/screenpipe)

YC (S26) \| Screenpipe finds the work worth automating \| Continuously record computer work locally, discover recurring workflows, and hand the result to any agent you already use.

⭐ **22,650 Stars**（+11）　🍴 **2,328 Forks**（+3）　/　Rust　/　最終プッシュ: 2026-12-03

Topics: `agents` / `agi` / `ai` / `ai-memory` / `audio-recording` / `computer-vision` / `hermes` / `hermes-agent`

## プッシュ順 9位 [meta/astryx](https://github.com/meta/astryx)

An open source design system that's fully customizable and agent ready

⭐ **34,724 Stars**（+250）　🍴 **2,702 Forks**（+18）　/　TypeScript　/　最終プッシュ: 2026-12-03

Topics: `topicなし`

## プッシュ順 10位 [kortix-ai/CompanyOS](https://github.com/kortix-ai/CompanyOS)

Kortix CompanyOS – the open-source operating system for the AI-native company. Connect every data source, orchestrate agents, and keep their skills, memory and connectors in one git repo you own. Any model, in our cloud or yours.

⭐ **20,857 Stars**（+9）　🍴 **3,484 Forks**（+1）　/　TypeScript　/　最終プッシュ: 2026-12-03

Topics: `agent-orchestration` / `agent-platform` / `agentic-ai` / `ai` / `ai-agents` / `ai-assistant` / `ai-workspace` / `company-as-code`

## プッシュ順 11位 [BerriAI/litellm](https://github.com/BerriAI/litellm)

The fastest, litest AI Gateway. Rust core with Python SDK. Call 100+ LLM APIs in OpenAI (or native) format with cost tracking, guardrails, load balancing, and logging [Bedrock, Azure, OpenAI, Anthropic, OpenAI, VertexAI, vLLM, Nvidia NIM]

⭐ **64,437 Stars**（+73）　🍴 **13,797 Forks**（+46）　/　Python　/　最終プッシュ: 2026-12-03

Topics: `ai-gateway` / `anthropic` / `azure-openai` / `bedrock` / `gateway` / `langchain` / `litellm` / `llm`

## プッシュ順 12位 [googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox)

MCP Toolbox for Databases is an open source MCP server for databases.

⭐ **17,052 Stars**（+15）　🍴 **1,827 Forks**（+3）　/　Go　/　最終プッシュ: 2026-12-03

Topics: `agent` / `agents` / `ai` / `bigquery` / `clickhouse` / `cockroachdb` / `database` / `elasticsearch`

## プッシュ順 13位 [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.

⭐ **95,343 Stars**（+582）　🍴 **8,998 Forks**（+98）　/　TypeScript　/　最終プッシュ: 2026-12-03

Topics: `agent-skills` / `ai` / `ai-agents` / `ai-video` / `ai-video-editor` / `animation` / `claude-code` / `ffmpeg`

## プッシュ順 14位 [airbytehq/airbyte](https://github.com/airbytehq/airbyte)

Open-source data movement for ELT pipelines and AI agents — from APIs, databases & files to warehouses, lakes, and AI applications. Both self-hosted and Cloud.

⭐ **22,478 Stars**（+3）　🍴 **5,540 Forks**（-8）　/　Python　/　最終プッシュ: 2026-12-03

Topics: `bigquery` / `change-data-capture` / `data` / `data-analysis` / `data-collection` / `data-engineering` / `data-integration` / `data-pipeline`

## プッシュ順 15位 [openclaw/openclaw](https://github.com/openclaw/openclaw)

The AI that really does things. Any OS. Any Platform. The lobster way. 🦞

⭐ **395,622 Stars**（+42）　🍴 **83,073 Forks**（+2）　/　TypeScript　/　最終プッシュ: 2026-12-03

Topics: `ai` / `assistant` / `crustacean` / `molty` / `openclaw` / `own-your-data` / `personal`

## プッシュ順 16位 [cline/cline](https://github.com/cline/cline)

Autonomous coding agent as an SDK, IDE extension, or CLI assistant.

⭐ **72,052 Stars**（+13）　🍴 **8,019 Forks**（+8）　/　TypeScript　/　最終プッシュ: 2026-12-03

Topics: `topicなし`

## プッシュ順 17位 [pingdotgg/t3code](https://github.com/pingdotgg/t3code)

The best way to control Claude Code, Codex and more from any computer or phone

⭐ **88,481 Stars**（+1,139）　🍴 **15,329 Forks**（+145）　/　TypeScript　/　最終プッシュ: 2026-12-03

Topics: `agent-orchestration` / `agents` / `ai` / `chatgpt` / `claude` / `claude-code` / `code` / `vibe-coding`

## プッシュ順 18位 [block/buzz](https://github.com/block/buzz)

A hive mind communication platform

⭐ **37,908 Stars**（+21）　🍴 **4,965 Forks**（-2）　/　Rust　/　最終プッシュ: 2026-12-03

Topics: `topicなし`

## プッシュ順 19位 [sgl-project/sglang](https://github.com/sgl-project/sglang)

SGLang is a high-performance serving framework for large language models and multimodal models.

⭐ **39,360 Stars**（+52）　🍴 **11,109 Forks**（+31）　/　Python　/　最終プッシュ: 2026-12-03

Topics: `attention` / `blackwell` / `cuda` / `deepseek` / `diffusion` / `glm` / `gpt-oss` / `inference`

## プッシュ順 20位 [Infisical/infisical](https://github.com/Infisical/infisical)

Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.

⭐ **31,067 Stars**（+99）　🍴 **2,513 Forks**（+33）　/　TypeScript　/　最終プッシュ: 2026-12-03

Topics: `acme` / `agents` / `ai-agents` / `certificate-management` / `devsecops` / `environment-variables` / `kubernetes` / `open-source`

## プッシュ順 21位 [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi)

⌥ Coding agent with the IDE wired in. Built by Stencil Labs.

⭐ **40,466 Stars**（+78）　🍴 **4,730 Forks**（+21）　/　TypeScript　/　最終プッシュ: 2026-12-03

Topics: `ai-agent` / `ai-coding-agent` / `anthropic` / `bun` / `claude` / `cli` / `coding-assistant` / `llm`

## プッシュ順 22位 [onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx)

Open Source AI Platform - AI Chat with advanced features that works with every LLM

⭐ **33,647 Stars**（+14）　🍴 **4,794 Forks**（+3）　/　Python　/　最終プッシュ: 2026-12-03

Topics: `ai` / `ai-chat` / `chatgpt` / `chatui` / `enterprise-search` / `gen-ai` / `information-retrieval` / `llm`

## プッシュ順 23位 [storytold/wordcraft](https://github.com/storytold/wordcraft)

WordCraft: an open-source, clean-room word processor in pure Rust

⭐ **18,937 Stars**（+53）　🍴 **5,250 Forks**（+11）　/　Rust　/　最終プッシュ: 2026-12-03

Topics: `topicなし`

## プッシュ順 24位 [twentyhq/twenty](https://github.com/twentyhq/twenty)

The open alternative to Salesforce, designed for AI.

⭐ **61,863 Stars**（+44）　🍴 **10,287 Forks**（+12）　/　TypeScript　/　最終プッシュ: 2026-12-03

Topics: `crm` / `crm-system` / `customer` / `good-first-issue` / `graphql` / `hacktoberfest` / `javascript` / `marketing`

## プッシュ順 25位 [weaviate/weaviate](https://github.com/weaviate/weaviate)

Weaviate is an open-source vector database that stores both objects and vectors, allowing for the combination of vector search with structured filtering with the fault tolerance and scalability of a cloud-native database​.

⭐ **16,983 Stars**（+1）　🍴 **1,444 Forks**（+1）　/　Go　/　最終プッシュ: 2026-12-03

Topics: `approximate-nearest-neighbor-search` / `generative-search` / `grpc` / `hnsw` / `hybrid-search` / `image-search` / `information-retrieval` / `mlops`

## プッシュ順 26位 [pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai)

How Python does AI. Agents, realtime voice, image generation, embeddings. Every model, every interface, typed end to end.

⭐ **21,528 Stars**（+17）　🍴 **3,363 Forks**（+5）　/　Python　/　最終プッシュ: 2026-12-03

Topics: `agent-framework` / `genai` / `harness` / `harness-engineering` / `llm` / `pydantic` / `python`

## プッシュ順 27位 [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)

AutoGPT gives you a team of AI experts for research, content, sales, and operations. Use the managed platform or self-host with your own infrastructure and model access.

⭐ **188,271 Stars**（+17）　🍴 **45,807 Forks**（-1）　/　Python　/　最終プッシュ: 2026-12-03

Topics: `agentic-ai` / `agents` / `ai` / `ai-agents` / `artificial-intelligence` / `automation` / `autonomous-agents` / `claude`

## プッシュ順 28位 [morluto/rea](https://github.com/morluto/rea)

Reverse engineer anything with agents, from app behavior down to native binaries.

⭐ **488,495 Stars**（+1,210）　🍴 **118,134 Forks**（+184）　/　TypeScript　/　最終プッシュ: 2026-12-03

Topics: `agent-skills` / `ai` / `android` / `claude-code` / `cli` / `cpp` / `dsh-plugin` / `html`

## プッシュ順 29位 [monicahq/monica](https://github.com/monicahq/monica)

Personal CRM and backend for your agents. Remember everything about your friends, family and business relationships.

⭐ **25,881 Stars**（+1）　🍴 **2,645 Forks**（+1）　/　PHP　/　最終プッシュ: 2026-12-03

Topics: `crm` / `family` / `friends` / `hacktoberfest` / `laravel` / `php` / `prm` / `social`

## プッシュ順 30位 [atuinsh/atuin](https://github.com/atuinsh/atuin)

✨ Shell history and AI agent sessions, searchable, resumable and synced across machines

⭐ **32,846 Stars**（+36）　🍴 **1,077 Forks**（+2）　/　Rust　/　最終プッシュ: 2026-12-03

Topics: `ai-agents` / `bash` / `claude-code` / `codex` / `fish` / `history` / `mcp` / `rust`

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
