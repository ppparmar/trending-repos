# 380 GitHub Repos Worth Your Attention: Seven Weeks of Trending, Curated

Every morning from October 4 to December 6, 2026, I pulled GitHub's daily trending page, enriched the top repos with live API data, and picked the 5–7 freshest ones for a daily digest — never repeating a repo. This post is the whole run so far, distilled: **380 repositories**, each one trending for a reason, organized by what it actually does.

The month had a clear arc. It opened with the agent-skills gold rush, moved through computer-use agents and local AI, and closed with official skill packs from Anthropic, Google, GitHub, and Microsoft — the moment first-party skills became the new docs. The agent-tooling wave kept rolling into late November: model routers, agent memory, multi-agent frameworks, and a self-hosted remote desktop that out-stars most of the list. Along the way: local model serving, offline voice, self-hosted everything, and a surprising amount of taste.

How to use this list: skim the Top 12 for the month's biggest stories, then jump to the category that matches what you're building. Every entry is one line — what it does, in plain English — with its star count as of November 2026. Star counts move; the ideas don't.

## Top 12 Picks

### [anthropics/skills](https://github.com/anthropics/skills) (★ 184,959)

The canonical source for Agent Skills. Anthropic's own public repo — 185k stars — is the reference every other skill pack measures itself against. If you install one skills repo, start here: these are the definitions the format was built around, and they set the quality bar for the whole ecosystem.

### [anthropics/claude-code](https://github.com/anthropics/claude-code) (★ 154,624)

The agentic coding tool that lives in your terminal. Claude Code understands your codebase, plans, edits, and runs commands — and it kicked off the entire agent-coding wave that dominates this list. At 154k stars, it is the tool every other coding agent is compared to.

### [supabase/supabase](https://github.com/supabase/supabase) (★ 112,619)

The open-source Firebase, built on Postgres: database, auth, storage, edge functions, and realtime in one managed package. October 2026 brought a $150M raise and the Turso acquisition, and at 112k stars it remains the default backend for developers who want to ship fast without a DevOps team.

### [fastapi/fastapi](https://github.com/fastapi/fastapi) (★ 103,419)

The closest thing to a default choice for Python APIs. Type-annotated functions become validated endpoints with auto-generated docs, and it pulls roughly 19.4M PyPI downloads a day. The 0.159 release kept the momentum going through the whole digest period.

### [vllm-project/vllm](https://github.com/vllm-project/vllm) (★ 94,242)

The engine behind half the LLM apps you've ever used. PagedAttention manages GPU memory like an operating system manages RAM, so you serve far more requests on the same hardware. At 94k stars, it is the closest thing to a standard in LLM serving.

### [karpathy/nanochat](https://github.com/karpathy/nanochat) (★ 59,650)

The best ChatGPT that $100 can buy. Karpathy's minimal, from-scratch ChatGPT is a teaching tool and a research artifact in one — the whole pipeline, readable and runnable. If you want to truly understand how ChatGPT works instead of just using it, this is the repo.

### [ghostty-org/ghostty](https://github.com/ghostty-org/ghostty) (★ 63,382)

The terminal emulator that made terminals exciting again. Written in Zig with platform-native UI and GPU acceleration, Ghostty is fast to start and rich in features — and at 63k stars it has become the modern terminal to beat.

### [coollabsio/coolify](https://github.com/coollabsio/coolify) (★ 63,852)

Your own Heroku, on your own server, for free. Coolify deploys static sites, databases, and full-stack apps with 360+ one-click services, and at 63k stars it is the flagship of the self-hosting wave that runs through this entire list.

### [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) (★ 113,931)

A whole trading firm, simulated by AI agents. Analyst agents research, bull and bear researchers debate, and a trader agent decides — a landmark framework for studying how agent teams make financial decisions. Treat its outputs as research, not financial advice.

### [public-apis/public-apis](https://github.com/public-apis/public-apis) (★ 494,046)

494,000 stars for a list of free APIs — the cheat sheet every side project starts with. Organized by category, with key and HTTPS requirements noted, it is the fastest shortcut from an idea to real data.

### [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (★ 105,064)

The 105k-star skill that taught coding agents taste. Art direction, reference images, and a browser check instead of generic AI pages — the single most battle-tested answer to the AI-slop problem, and proof that taste can be installed.

### [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) (★ 21,715)

The antivirus for the skills gold rush. NVIDIA's scanner detects prompt injection, data exfiltration, and supply-chain risks in agent skills before you install them — essential hygiene now that thousands of installable skills are one command away.

---

## The Full List

## Agent Skills & Workflows

- **[mattpocock/skills](https://github.com/mattpocock/skills)** — Skills for real engineers, straight from the author's .agents directory. (★ 314,354)
- **[obra/superpowers](https://github.com/obra/superpowers)** — Agentic skills framework and software development methodology that works. (★ 312,774)
- **[multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)** — A single CLAUDE.md file to improve Claude Code behavior, distilled from Andrej Karpathy's observations. (★ 229,723)
- **[anthropics/skills](https://github.com/anthropics/skills)** — Anthropic's public repository for Agent Skills — the canonical, first-party skill definitions. (★ 184,959)
- **[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)** — Makes your AI agent think like the laziest senior dev in the room — the best code is the code you never wrote. (★ 184,935)
- **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** — A complete AI agency at your fingertips - From frontend wizards to Reddit community ninjas, from whimsy injectors to reality checkers. (★ 166,677)
- **[github/spec-kit](https://github.com/github/spec-kit)** — GitHub's toolkit for spec-driven development — write the spec first, then let the agent implement it. (★ 146,966)
- **[garrytan/gstack](https://github.com/garrytan/gstack)** — Garry Tan's exact Claude Code setup: 23 opinionated tools serving as CEO, Designer, Eng Manager, Release Manager, Doc Engineer, and QA. (★ 139,056)
- **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** — Viral skill and proxy for coding agents that cuts token usage by 65%. (★ 117,664)
- **[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)** — Production-grade engineering skills for AI coding agents. (★ 113,404)
- **[blader/humanizer](https://github.com/blader/humanizer)** — An agent skill that removes the signs of AI-generated writing — less formulaic phrasing, more natural voice. (★ 66,195)
- **[ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)** — A skill that stops your coding agent from burying the answer — ADHD-friendly output. (★ 60,170)
- **[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)** — Marketing skills for Claude Code and AI agents — CRO, copywriting, SEO, analytics, and growth. (★ 58,645)
- **[K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)** — Turn any AI agent into an AI scientist — the top skills library for science. (★ 56,186)
- **[obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)** — Official Obsidian skill pack that teaches AI coding agents to create and edit notes, Bases, and canvases — works with Claude Code, ChatGPT, Cursor, Copilot, and more. (★ 54,203)
- **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** — A catalog of 2,600+ ready-made agent skills with a CLI, local MCP server, and browsing Workbench. (★ 48,009)
- **[anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)** — Official, Anthropic-managed directory of high-quality Claude Code plugins. (★ 46,196)
- **[wshobson/agents](https://github.com/wshobson/agents)** — Multi-harness coding-agent plugin marketplace — one shared library of skills for Claude Code, Cursor, and Codex. (★ 41,410)
- **[vercel-labs/skills](https://github.com/vercel-labs/skills)** — The open agent skills tool — install with npx skills. (★ 38,214)
- **[anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)** — Open-source plugins primarily for knowledge workers using Claude Cowork. (★ 34,811)
- **[Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)** — Turns Claude Code into a full game dev studio — 49 AI agents, 72 workflow skills, and a real studio hierarchy. (★ 28,645)
- **[google/skills](https://github.com/google/skills)** — Agent Skills for Google products and technologies, from Google. (★ 22,127)
- **[AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)** — Universal SEO skill for Claude Code: 26 sub-skills and 19 sub-agents covering technical SEO, E-E-A-T, and GEO/AEO. (★ 20,224)
- **[bradautomates/claude-video](https://github.com/bradautomates/claude-video)** — Gives Claude the ability to watch any video — downloads it, extracts frames, transcribes the audio, and hands it all to Claude. (★ 20,191)
- **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** — Google's open-source plugin for designing and reviewing software with agents, for Claude Code, Codex, and Antigravity. (★ 18,862)
- **[cursor/plugins](https://github.com/cursor/plugins)** — Cursor plugin specification and official plugins. (★ 15,454)
- **[ConardLi/garden-skills](https://github.com/ConardLi/garden-skills)** — An open-source skills collection covering web design, knowledge retrieval, image generation, and more. (★ 13,965)
- **[android/skills](https://github.com/android/skills)** — Agent skills for Android development. (★ 10,357)
- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)** — Library of agent skills for Google's Stitch — design skills that follow the Agent Skills open standard. (★ 9,054)
- **[twostraws/SwiftUI-Agent-Skill](https://github.com/twostraws/SwiftUI-Agent-Skill)** — SwiftUI agent skill for Claude Code, Codex, and other AI tools. (★ 6,478)
- **[danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill)** — Simplified Technical English rules as a Claude Code skill for rewriting ambiguous agent output. (★ 6,088)
- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** — Claude Code skill bundle for bug hunting — 82 skills and 681 disclosed-report patterns across 24 vulnerability classes, for systems you're authorized to test. (★ 5,897)
- **[microsoft/skill-recorder](https://github.com/microsoft/skill-recorder)** — Records your on-screen work session and reconstructs it as a reusable Skill for Microsoft Autopilots. (★ 5,151)
- **[expo/skills](https://github.com/expo/skills)** — Official AI agent skills for working with Expo projects and Expo Application Services. (★ 3,360)
- **[aws/agent-toolkit-for-aws](https://github.com/aws/agent-toolkit-for-aws)** — Official, AWS-supported MCP servers, skills, and plugins to help AI agents build on AWS. (★ 2,969)
- **[spotify/portal-ai-plugins](https://github.com/spotify/portal-ai-plugins)** — AI plugins for Spotify's Portal developer platform. (★ 2,926)
- **[scenario-labs/skills](https://github.com/scenario-labs/skills)** — Skills that get production-ready images, video, audio, and 3D from any AI agent — with cost control and character consistency. (★ 2,784)
- **[NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator)** — NVIDIA's framework for evaluating AI agent skills — quality gates, overlap detection, and live agent evaluation. (★ 1,309)
- **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)** — AI agent skill that researches any topic across Reddit, X, YouTube, Hacker News, Polymarket, and the web, then synthesizes a grounded summary of the last 30 days. (★ 67,845)
- **[Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)** — Spec-driven development for AI coding assistants: write the spec first, then let the agent build to it. (★ 75,322)
- **[Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill)** — Thirteen Claude skills that run an Instagram account: Reels from 26 scored hook formulas, a viral-research skill, a caption linter, and a humanizer. (★ 7,523)
- **[vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)** — Vercel's official collection of agent skills — the skills Vercel ships for its own platform. (★ 34,639)
- **[Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills)** — Academic research skills for Claude Code: research → write → review → revise → finalize. (★ 57,948)
- **[michael-denyer/pstack-claude](https://github.com/michael-denyer/pstack-claude)** — Poteto's pstack, translated for every coding agent: rigorous Cursor-style agent workflows for Antigravity, Claude Code, Codex, Copilot, Gemini, and more. (★ 4,809)

- **[Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)** — A plugin for dsh (a DeepSeek harness) that unlocks frontier models — DeepSeek V4.1 Flash, Kimi K3 — with no login, API key, or bill, according to the repo; it doesn't explain how the free access works, so verify before relying on it. (★ 86,837)
- **[Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)** — Eleven free Claude skills that clone any app — reverse-engineer it, rebuild it, test it for bugs, then fix what its users hate. (★ 11,257)
- **[RinDig/icm-architect](https://github.com/RinDig/icm-architect)** — An agent skill that turns any messy folder into an "ICM workspace" — a folder structure that acts as agent architecture, so Claude and Cursor agents work inside a plan instead of a junk drawer. (★ 6,686)

## Coding Agents & Computer Use

- **[morluto/rea](https://github.com/morluto/rea)** — Reverse-engineer anything with agents, from app behavior down to native binaries. (★ 433,022)
- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** — Agent-harness performance optimization system: skills, instincts, memory, security, and research-first dev. (★ 297,597)
- **[anomalyco/opencode](https://github.com/anomalyco/opencode)** — The open source coding agent. (★ 224,730)
- **[anthropics/claude-code](https://github.com/anthropics/claude-code)** — An agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster. (★ 154,624)
- **[stablyai/orca](https://github.com/stablyai/orca)** — Work with a fleet of coding agents (Claude Code, Codex, and more) from one place. (★ 116,228)
- **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** — The open-source app for managing agents at work. (★ 111,284)
- **[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)** — Give your AI agent eyes to see the entire internet — search and read Twitter, Reddit, YouTube, GitHub, and more. (★ 109,040)
- **[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)** — Open-source AI agent that brings the power of Gemini directly into your terminal. (★ 107,604)
- **[ruvnet/ruflo](https://github.com/ruvnet/ruflo)** — 🌊 The original agent harness. (★ 80,956)
- **[Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)** — Use Claude Code, Codex, and ten other agent harnesses free, with 1.3B+ free tokens. (★ 66,587)
- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** — Making all software agent-native — a hub for turning CLIs into agent tools. (★ 58,288)
- **[ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)** — Chrome DevTools as an MCP server — lets coding agents inspect, debug, and test web pages like a developer. (★ 55,245)
- **[herdrdev/herdr](https://github.com/herdrdev/herdr)** — Runtime your coding agents live on: orchestration for Claude Code, Codex, and others, with shared context and coordination. (★ 50,163)
- **[vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)** — Browser automation CLI for AI agents, from Vercel Labs. (★ 45,644)
- **[AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot)** — AI agent assistant and framework integrating chat platforms, LLMs, and plugins — an open OpenClaw alternative. (★ 45,203)
- **[lightpanda-io/browser](https://github.com/lightpanda-io/browser)** — Headless browser designed for AI and automation — built in Zig, speaking the Chrome DevTools Protocol. (★ 37,881)
- **[garrytan/gbrain](https://github.com/garrytan/gbrain)** — Garry Tan's opinionated OpenClaw/Hermes agent brain — a configured setup for running personal AI agents. (★ 31,889)
- **[trycua/cua](https://github.com/trycua/cua)** — Scale computer-use with open-source drivers, cross-OS sandboxes, and benchmarks. (★ 31,794)
- **[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)** — Alibaba's open-source terminal coding agent, powered by Qwen models — a free Claude Code alternative. (★ 29,579)
- **[manaflow-ai/cmux](https://github.com/manaflow-ai/cmux)** — Ghostty-based macOS terminal with vertical tabs and notifications for AI coding agents. (★ 28,706)
- **[NVIDIA/OpenShell](https://github.com/NVIDIA/OpenShell)** — Safe, private runtime for autonomous AI agents. (★ 21,130)
- **[kortix-ai/CompanyOS](https://github.com/kortix-ai/CompanyOS)** — Open-source operating system for your company: multiplayer AI agents, your company as code, sovereign on your infrastructure. (★ 20,589)
- **[anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts)** — Anthropic's official collection of starter projects for building deployable apps with the Claude API — clone, run, and ship. (★ 19,196)
- **[TencentCloud/CubeSandbox](https://github.com/TencentCloud/CubeSandbox)** — Instant, lightweight sandbox runtime for AI agents — disposable isolated environments for running code safely, without touching your machine. (★ 13,479)
- **[TencentCloud/Octop](https://github.com/TencentCloud/Octop)** — Smarter self-hosted AI assistant — multi-user, multi-agent. (★ 11,696)
- **[shadcn/improve](https://github.com/shadcn/improve)** — Use your most capable model to audit your codebase and write plans for cheaper models to execute. (★ 10,461)
- **[backnotprop/plannotator](https://github.com/backnotprop/plannotator)** — Workspace for supervising coding agents — shape, decide, plan, annotate, and send feedback to agents with one click. (★ 10,278)
- **[mvschwarz/openrig](https://github.com/mvschwarz/openrig)** — Build your own network of agents from Claude Code, Codex, and Pi — persistent teams with roles and shared context. (★ 8,649)
- **[vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)** — Gives any agent reliable computer use on the desktop, reading real UI structure through OS accessibility trees. (★ 8,100)
- **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** — Open-source AI coworkers that each get a computer of their own — browser, files, and tools, with every action decided and recorded. (★ 7,773)
- **[elie222/rakazo](https://github.com/elie222/rakazo)** — Open-source Grok Bot alternative — choose your own model and sandbox. (★ 7,118)
- **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** — Open-source Grok Bot alternative with a virtual machine that bots can use. (★ 7,057)
- **[Orkas-AI/Orkas](https://github.com/Orkas-AI/Orkas)** — Open-source, local-first AI team for your desktop: a Commander coordinates 16 specialist agents plus Claude Code, Codex, and more. (★ 5,864)
- **[homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp)** — Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants via MCP. (★ 5,585)
- **[agent-substrate/substrate](https://github.com/agent-substrate/substrate)** — Agent Substrate: the core system for building agents. (★ 5,550)
- **[vercel-labs/fx](https://github.com/vercel-labs/fx)** — Vercel's tiny Zig coding agent that acts like a Unix command — a single native binary that edits files, runs shell commands, and delegates to subagents, with a built-in prompt-injection check on risky actions. (★ 4,073)
- **[makecindy/cindy](https://github.com/makecindy/cindy)** — Open-source AI agent that works out of the box, across Android, iOS, macOS, and desktop. (★ 3,760)
- **[babygoton/WorkDaddy](https://github.com/babygoton/WorkDaddy)** — Desktop companion for WorkBuddy and CodeBuddy — check-ins, multi-account backup, one-click switching, and a do-not-disturb mode so AI runs long tasks unattended — docs are Chinese-only and no license is stated. (★ 3,566)
- **[nightly-labs/openbot](https://github.com/nightly-labs/openbot)** — Local-first desktop workspace for persistent AI teammates — run Codex, Claude, and Grok with task queues and shared files. (★ 1,093)
- **[Tencent/LoopForge](https://github.com/Tencent/LoopForge)** — Self-hosted workflows for coding-agent delivery, with human approval gates before code ships. (★ 697)
- **[google-research/paper-orchestra](https://github.com/google-research/paper-orchestra)** — Multi-agent framework from Google Research for automated AI research-paper writing — agents collaborate to draft, structure, and refine papers. (★ 1,044)
- **[mastra-ai/mastra](https://github.com/mastra-ai/mastra)** — Modern TypeScript framework for AI-powered applications and agents — build agents, workflows, and evals, with MCP support. (★ 29,560)
- **[SWE-agent/mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent)** — A 100-line AI agent that solves GitHub issues from the command line, scoring over 74% on SWE-bench Verified. (★ 9,885)
- **[phone-harness/phone-harness](https://github.com/phone-harness/phone-harness)** — Lets your agent control your phone: a harness that gives AI agents access to a mobile device. (★ 5,289)
- **[wonderwhy-er/DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP)** — MCP server for Claude that gives it terminal control, file system search, and diff file editing. (★ 10,383)
- **[colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)** — Pre-indexed code knowledge graph that auto-syncs on code changes, for Claude Code, Codex, Gemini, Cursor, and more — fewer tokens, fewer tool calls, 100% local. (★ 78,586)
- **[awslabs/cli-agent-orchestrator](https://github.com/awslabs/cli-agent-orchestrator)** — Multi-agent orchestration for AI coding CLIs — Claude Code, Kiro, Codex, and more, coordinated in isolated tmux sessions. (★ 1,665)
- **[earendil-works/pi](https://github.com/earendil-works/pi)** — AI agent toolkit: unified LLM API, agent loop, terminal UI, and a coding agent CLI — the toolkit for building and running agents, in one place. (★ 123,657)
- **[rtk-ai/rtk](https://github.com/rtk-ai/rtk)** — CLI proxy that cuts LLM token consumption by 60–90% on common dev commands — a single Rust binary, zero dependencies. (★ 87,676)
- **[agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope)** — Multi-agent framework for building agents you can see, understand, and trust. (★ 36,628)
- **[opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox)** — Secure, fast, and extensible sandbox runtime for AI agents. (★ 17,868)
- **[yetone/magpie](https://github.com/yetone/magpie)** — Model router for coding agents: run Codex on DeepSeek, Claude Code on Kimi, and more — from the menu bar. One place for every agent's model. (★ 40,901)
- **[openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc)** — Codex Plugin for Claude Code: use Codex from inside Claude Code to review code or delegate tasks, without leaving your workflow. (★ 35,423)
- **[microsoft/copilot-sdk](https://github.com/microsoft/copilot-sdk)** — Multi-platform SDK for integrating GitHub Copilot Agent into your own apps and services. (★ 10,708)
- **[SaladDay/cc-switch-cli](https://github.com/SaladDay/cc-switch-cli)** — Cross-platform CLI assistant for Claude Code, Codex, and Gemini CLI — switch agents, manage configs, keep your CLIs in one place. (★ 5,572)
- **[n8n-io/nod](https://github.com/n8n-io/nod)** — Open-source personal agent with its own computer: chases invoices, preps calls, cancels trials on real websites — and asks before it acts. Runs on your machine, with the model you choose. (★ 3,786)
- **[andrewyng/openworker](https://github.com/andrewyng/openworker)** — An open framework for AI agent workers from Andrew Ng's team — the repo ships with a blank description, so read the README before judging it. (★ 20,202)
- **[yc-software/qm](https://github.com/yc-software/qm)** — A multiplayer agent harness for teams from YC Labs — a whole team shares agents that work together in the same environment, Google Docs-style, instead of one agent per developer. (★ 16,388)

## Agent Infrastructure: Memory, RAG & Knowledge

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — Turns a whole codebase into a queryable knowledge graph your coding agent can walk, with every edge explained. (★ 129,541)
- **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** — Persistent context across sessions for every agent — captures everything your agent does. (★ 113,305)
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** — Compresses tool outputs, logs, files, and RAG chunks before they reach the LLM — 20% fewer tokens for coding agents, 60–95% for JSON. (★ 75,990)
- **[vectorize-io/hindsight](https://github.com/vectorize-io/hindsight)** — Agent memory that learns. (★ 59,004)
- **[facebookresearch/faiss](https://github.com/facebookresearch/faiss)** — A library for efficient similarity search and clustering of dense vectors — the engine that finds the nearest neighbors in your embedding space, fast, and the foundation under most RAG and recommendation systems. (★ 41,955)
- **[VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** — A document index for reasoning-based RAG — no vector store, no embeddings to maintain. (★ 39,338)
- **[block/buzz](https://github.com/block/buzz)** — Hive-mind communication platform from Block — the messaging layer for multi-agent work. (★ 37,170)
- **[mksglu/context-mode](https://github.com/mksglu/context-mode)** — Free local plugin that keeps tool output out of your coding agent's context window. (★ 33,535)
- **[onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx)** — Open-source AI chat platform with enterprise search that works with every LLM. (★ 32,823)
- **[xerj-org/xerj](https://github.com/xerj-org/xerj)** — AI search engine and MCP server for bots and agents — one Rust binary indexes code, docs, logs, and data. (★ 19,165)
- **[ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)** — The Agent-User Interaction Protocol — a standard way for agents and frontend apps to talk to each other. (★ 17,181)
- **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** — Long-term memory for agent coding CLIs, with handoff between different agent vendors. (★ 15,180)
- **[neuml/txtai](https://github.com/neuml/txtai)** — An all-in-one AI framework for semantic search, LLM orchestration, and language-model workflows in one Python package. (★ 13,133)
- **[ranxianglei/billion-context](https://github.com/ranxianglei/billion-context)** — Context-compression plugin for month-long single sessions with billions of tokens. (★ 4,090)
- **[NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)** — Python framework for building semantic, graph-based reasoning layers over data — deterministic queries and explainable AI. (★ 3,845)
- **[HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything)** — All-in-one RAG framework for any modality — retrieval-augmented generation for text, images, and more in one Python package, from the team behind LightRAG. (★ 24,576)

- **[punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)** — A curated collection of MCP servers — the directory of Model Context Protocol servers that tells you what your agents can connect to. (★ 97,873)
- **[gastownhall/beads](https://github.com/gastownhall/beads)** — A memory upgrade for your coding agent: persistent memory across sessions, so it remembers your project, your decisions, and your context. (★ 28,993)
- **[antflydb/antfly](https://github.com/antflydb/antfly)** — A database for semantic search and RAG — stores embeddings, retrieves the right context for your LLM, and scales automatically, with multimodal support. (★ 534)
- **[figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)** — Figma's official guide to its MCP server — the entry point for letting AI agents read and work with your Figma designs through the Model Context Protocol. No license stated. (★ 2,300)
## Local AI & Model Serving

- **[open-webui/open-webui](https://github.com/open-webui/open-webui)** — User-friendly AI interface supporting Ollama, OpenAI, and more. (★ 157,840)
- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)** — Run large language models on ordinary hardware — laptop, even phone — in plain C/C++; the foundation under Ollama and LM Studio. (★ 134,285)
- **[vllm-project/vllm](https://github.com/vllm-project/vllm)** — High-throughput, memory-efficient engine for serving large language models, built on PagedAttention. (★ 94,242)
- **[tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)** — 7.4 billion tokens a month across 34 free LLM providers and 635 free model endpoints, behind one API. (★ 47,821)
- **[JustVugg/colibri](https://github.com/JustVugg/colibri)** — Run frontier MoE models on hardware you already own — pure C, zero dependencies, experts streamed from disk. (★ 46,210)
- **[lyogavin/airllm](https://github.com/lyogavin/airllm)** — Run 2.8T-parameter LLM inference on a single 4GB GPU. (★ 41,773)
- **[microsoft/BitNet](https://github.com/microsoft/BitNet)** — Official inference framework for 1-bit LLMs. (★ 41,459)
- **[ggml-org/ggml](https://github.com/ggml-org/ggml)** — Tensor library for machine learning — the low-level engine under llama.cpp and the local-AI ecosystem. (★ 15,797)
- **[FlashML-org/FreeToken](https://github.com/FlashML-org/FreeToken)** — Datacenter-scale model serving on your desktop — run massive models locally, fast and efficiently. (★ 15,790)
- **[deepseek-ai/DeepGEMM](https://github.com/deepseek-ai/DeepGEMM)** — Clean, efficient GPU BLAS kernel library for FP8 matrix multiplication. (★ 9,158)
- **[vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)** — Hardware plugin that lets vLLM run on Huawei Ascend accelerators instead of NVIDIA GPUs. (★ 3,159)
- **[lightseekorg/tokenspeed](https://github.com/lightseekorg/tokenspeed)** — Speed-of-light LLM inference engine. (★ 2,871)
- **[ddalcu/mlx-serve](https://github.com/ddalcu/mlx-serve)** — Native LLM and media server for Apple Silicon — serves open models over OpenAI-compatible APIs, plus image, video, speech, and 3D generation, all offline on your Mac. (★ 2,696)
- **[ashhart/TensorFold](https://github.com/ashhart/TensorFold)** — LLM inference engine in Zig that runs on Apple Metal, NVIDIA CUDA, and Vulkan — one engine, any GPU. (★ 1,839)

- **[openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)** — Open-source toolkit for optimizing and deploying AI inference — takes trained models and makes them run fast on Intel hardware and beyond. (★ 11,224)
- **[janhq/jan](https://github.com/janhq/jan)** — An open source alternative to ChatGPT — 100% offline, on your computer. (★ 45,982)
- **[beamivalice/sushi](https://github.com/beamivalice/sushi)** — A quantized-model engine for Apple Silicon — STQ and EXL3 formats, claiming frontier quality under 4 bits; no license stated, so check terms before using. (★ 586)
- **[jundot/omlx](https://github.com/jundot/omlx)** — An LLM inference server for Apple Silicon, managed from the menu bar — continuous batching and SSD caching, served over an OpenAI-compatible API so your coding agents can point at a local model. (★ 24,327)
- **[unslothai/unsloth](https://github.com/unslothai/unsloth)** — A local UI to run and train LLMs and diffusion models — GGUF, MLX, Qwen 4, DeepSeek V4.1, FLUX and more, fine-tuning and inference on your own hardware. (★ 80,988)
- **[Niko1221/Strata](https://github.com/Niko1221/Strata)** — An inference engine that runs big AI models on any consumer hardware — one-click install for Windows, Linux, and Mac, across Intel, AMD, Nvidia, and Apple chips. (★ 51,514)

## Voice, Audio & Video

- **[Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)** — The most powerful and modular diffusion-model GUI, API, and backend with a graph/nodes interface. (★ 145,177)
- **[harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)** — Generate HD short videos from a topic or keyword with an automated AI workflow. (★ 138,612)
- **[openai/whisper](https://github.com/openai/whisper)** — OpenAI's speech-to-text model — near-human accuracy in 99 languages, free and fully offline. (★ 112,558)
- **[debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)** — Open-source, fully local ElevenLabs alternative — voice cloning, voice design, and video dubbing. (★ 101,548)
- **[OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut)** — Open-source CapCut alternative: timeline editing, effects, and export for short-form video, free and open. (★ 97,890)
- **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)** — Write HTML, render video — built for agents. (★ 79,306)
- **[calesthio/OpenMontage](https://github.com/calesthio/OpenMontage)** — World's first open-source agentic video production system — 12 pipelines, 100+ tools, 700+ agent skills. (★ 76,919)
- **[jamiepine/voicebox](https://github.com/jamiepine/voicebox)** — An open-source AI voice studio — clone voices, dictate, and create audio, running locally on CUDA or Apple Silicon. (★ 60,076)
- **[microsoft/VibeVoice](https://github.com/microsoft/VibeVoice)** — Open-source frontier voice AI from Microsoft. (★ 55,434)
- **[OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM)** — Open-source text-to-speech and voice-cloning model — including CPU-friendly inference. (★ 40,010)
- **[mpv-player/mpv](https://github.com/mpv-player/mpv)** — A free, open-source command-line media player. (★ 37,772)
- **[cjpais/Handy](https://github.com/cjpais/Handy)** — Free, offline speech-to-text that never sends your voice to the cloud. (★ 36,111)
- **[Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft)** — AI video skill for Claude Code and Codex — cinematic, editable product promos with Remotion and 124 shot recipe cards. (★ 19,846)
- **[k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)** — Offline speech AI — speech-to-text, text-to-speech, diarization, and keyword spotting on almost any hardware, in 12 languages, no internet needed. (★ 16,336)
- **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** — Open-source AI video clipping desktop tool: turns long videos into short clips automatically, with subtitles, covers, and publishing copy. (★ 10,920)
- **[pablostanley/yoinks](https://github.com/pablostanley/yoinks)** — Download any video from your terminal, no shady ads. (★ 6,637)
- **[Kruk2/jasna](https://github.com/Kruk2/jasna)** — Video restoration tool (★ 4,521)
- **[samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp)** — MCP server that lets your AI agent drive DaVinci Resolve Studio — timelines, clips, and cuts through the Model Context Protocol. (★ 4,450)
- **[anomalyco/hex](https://github.com/anomalyco/hex)** — macOS/Linux local-first dictation — hold a key, speak, and text appears anywhere. (★ 2,619)
- **[Likely7/Veyra-NRVideo](https://github.com/Likely7/Veyra-NRVideo)** — Windows video player with AI super resolution and DLSS 5 enhancement for videos, images, and capture sources. (★ 1,434)
- **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** — Local video editor for coding agents — 42 FFmpeg tools with an MCP server for Claude Code, Cursor, and Codex; cut, captions, reframe, and platform exports with no cloud or API keys. (★ 6,167)
- **[FlashML-org/FreeVideo](https://github.com/FlashML-org/FreeVideo)** — Runs MiniMax H3 video generation locally on as little as 8 GB of VRAM — no cloud. (★ 3,629)
- **[CroqueMr/libreelec-CB1](https://github.com/CroqueMr/libreelec-CB1)** — A LibreELEC build for home-theater PCs — Dolby Vision, HDR10+, and Blu-ray menus on x86 hardware. (★ 476)
- **[HaD0Yun/CozyClay](https://github.com/HaD0Yun/CozyClay)** — Open-source previs software that runs in the browser — block a scene, pose characters, author camera moves and cuts, then take the same shots to an AI video model. (★ 1,906)

## Design & UI

- **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** — Agent skills that give coding agents taste: art direction, reference images, and a browser check instead of generic AI pages. (★ 105,064)
- **[pbakaus/impeccable](https://github.com/pbakaus/impeccable)** — The design vocabulary for your coding agent — steer with polish, review with critique. (★ 103,466)
- **[tailwindlabs/tailwindcss](https://github.com/tailwindlabs/tailwindcss)** — A utility-first CSS framework for rapidly building custom user interfaces. (★ 98,231)
- **[storytold/photocraft](https://github.com/storytold/photocraft)** — Open-source photo editor written from scratch in pure Rust. (★ 77,095)
- **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** — Editorial diagram design skills for Claude Code, Codex, Copilot, Cursor, and other agents. (★ 65,206)
- **[saadeghi/daisyui](https://github.com/saadeghi/daisyui)** — The most popular free, open-source Tailwind CSS component library — pre-built components that drop into your Tailwind project and look good immediately. (★ 43,038)
- **[storytold/artcraft](https://github.com/storytold/artcraft)** — An intentional crafting engine for artists, designers, and filmmakers. (★ 38,912)
- **[Nutlope/hallmark](https://github.com/Nutlope/hallmark)** — Anti-AI-slop design skill for Claude Code, Cursor, and Codex. (★ 31,510)
- **[alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design)** — HTML-native design skill for agents: one sentence in, a shippable web page, app prototype, or editable PPTX out. (★ 26,449)
- **[earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad)** — Design physical products with AI. (★ 25,569)
- **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** — Agent skill for creating detailed, interactive isometric illustrations of real-world machines. (★ 25,121)
- **[meta/astryx](https://github.com/meta/astryx)** — Meta's open-source React design system — 150+ accessible components built for human developers and AI coding agents alike. (★ 14,158)
- **[elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills)** — A collection of AI design skills that teach coding agents to make good visual decisions. (★ 10,569)
- **[basketikun/infinite-canvas](https://github.com/basketikun/infinite-canvas)** — Open-source infinite canvas workbench for AI creation: image and video generation, agent assistance, and multi-agent collaboration. (★ 10,105)
- **[jakubkrehel/skills](https://github.com/jakubkrehel/skills)** — A collection of agent skills that help you build great interfaces. (★ 9,101)
- **[thesysdev/openui](https://github.com/thesysdev/openui)** — The open standard for generative UI — lets AI agents generate user interfaces on the fly, with React components, LangChain and Mastra support. (★ 16,772)
- **[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)** — A collection of DESIGN.md files analysed from popular brand design systems — drop one into your project and let coding agents generate a matching, on-brand UI. (★ 134,098)

## Developer Tools & Frameworks

- **[react/react](https://github.com/react/react)** — The library for web and native user interfaces. (★ 252,071)
- **[tensorflow/tensorflow](https://github.com/tensorflow/tensorflow)** — Open-source machine learning framework for everyone. (★ 201,315)
- **[microsoft/vscode](https://github.com/microsoft/vscode)** — Visual Studio Code — Microsoft's free, extensible code editor. (★ 194,823)
- **[flutter/flutter](https://github.com/flutter/flutter)** — Build beautiful apps for mobile and beyond, fast. (★ 181,060)
- **[huggingface/transformers](https://github.com/huggingface/transformers)** — The model framework for state-of-the-art machine learning in text, vision, audio, and more. (★ 168,570)
- **[nodejs/node](https://github.com/nodejs/node)** — Node.js — the JavaScript runtime behind a huge share of backend services, CLIs, and build tools. (★ 122,605)
- **[rust-lang/rust](https://github.com/rust-lang/rust)** — Empowering everyone to build reliable and efficient software. (★ 121,093)
- **[supabase/supabase](https://github.com/supabase/supabase)** — Open-source backend-as-a-service on Postgres: database, auth, storage, edge functions, and realtime. (★ 112,619)
- **[pytorch/pytorch](https://github.com/pytorch/pytorch)** — Tensors and dynamic neural networks in Python with strong GPU acceleration. (★ 105,153)
- **[fastapi/fastapi](https://github.com/fastapi/fastapi)** — Modern Python web framework for building APIs, with automatic validation and interactive docs. (★ 103,419)
- **[angular/angular](https://github.com/angular/angular)** — Google's TypeScript framework for building web apps with confidence. (★ 101,156)
- **[oven-sh/bun](https://github.com/oven-sh/bun)** — Incredibly fast JavaScript runtime, bundler, test runner, and package manager — all in one. (★ 96,433)
- **[nvm-sh/nvm](https://github.com/nvm-sh/nvm)** — Node Version Manager — manage multiple active Node.js versions. (★ 95,765)
- **[zed-industries/zed](https://github.com/zed-industries/zed)** — A high-performance, multiplayer code editor from the creators of Atom and Tree-sitter. (★ 94,058)
- **[vitejs/vite](https://github.com/vitejs/vite)** — Next-generation frontend tooling: an instant dev server with hot module replacement and a fast production build. (★ 83,596)
- **[caddyserver/caddy](https://github.com/caddyserver/caddy)** — Fast, extensible multi-platform web server with automatic HTTPS. (★ 78,798)
- **[ghostty-org/ghostty](https://github.com/ghostty-org/ghostty)** — Fast, feature-rich, cross-platform terminal emulator with platform-native UI and GPU acceleration. (★ 63,382)
- **[BerriAI/litellm](https://github.com/BerriAI/litellm)** — AI gateway to call 100+ LLM APIs in OpenAI format, with a Rust core and Python SDK. (★ 62,766)
- **[rails/rails](https://github.com/rails/rails)** — Ruby on Rails — the full-stack Ruby web framework. (★ 58,901)
- **[PowerShell/PowerShell](https://github.com/PowerShell/PowerShell)** — PowerShell for every system — Microsoft's cross-platform automation shell and scripting language. (★ 56,002)
- **[dbeaver/dbeaver](https://github.com/dbeaver/dbeaver)** — Free, multi-platform database tool that talks to 350+ databases — SQL editor, ER diagrams, data migration, and an AI chat that writes SQL. (★ 52,577)
- **[astral-sh/ruff](https://github.com/astral-sh/ruff)** — An extremely fast Python linter and code formatter, written in Rust. (★ 50,827)
- **[alibaba/open-code-review](https://github.com/alibaba/open-code-review)** — Secure, fast, battle-tested code review tool from Alibaba, built for scale. (★ 49,484)
- **[pingdotgg/t3code](https://github.com/pingdotgg/t3code)** — Coding tool from the creator of the T3 Stack. (★ 47,521)
- **[cli/cli](https://github.com/cli/cli)** — GitHub's official command line tool — pull requests, issues, releases, and more from your terminal, without opening a browser. (★ 47,296)
- **[getsentry/sentry](https://github.com/getsentry/sentry)** — Developer-first error tracking and performance monitoring. (★ 45,715)
- **[php/php-src](https://github.com/php/php-src)** — The source code of PHP itself — the language powering most of the web's server side. (★ 41,453)
- **[PostHog/posthog](https://github.com/PostHog/posthog)** — Platform for building self-driving products: AI observability, analytics, session replay, feature flags, experiments, error tracking, and logs — all in one place. (★ 41,215)
- **[hyprwm/Hyprland](https://github.com/hyprwm/Hyprland)** — Independent, highly customizable, dynamic tiling Wayland compositor that doesn't sacrifice on looks. (★ 39,662)
- **[nginx/nginx](https://github.com/nginx/nginx)** — Web server and reverse proxy that runs a huge share of the internet: HTTP, HTTP/2, HTTP/3, load balancing, caching, and mail proxying. (★ 32,236)
- **[vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils)** — Free, open-source macOS menu bar toolkit — Alt-Tab, app uninstaller, keep-awake, and more. (★ 31,532)
- **[symfony/symfony](https://github.com/symfony/symfony)** — The Symfony PHP framework. (★ 31,266)
- **[gabime/spdlog](https://github.com/gabime/spdlog)** — Fast, header-only C++ logging library — formatted, thread-safe logs to console or files with almost no setup and minimal overhead. (★ 29,860)
- **[openjdk/jdk](https://github.com/openjdk/jdk)** — The JDK main-line development repository — where new Java features land before they ship in a release. (★ 23,593)
- **[ntdevlabs/tiny11builder](https://github.com/ntdevlabs/tiny11builder)** — WinUI app for building smaller, customized Windows 11 images. (★ 21,672)
- **[vercel-labs/json-render](https://github.com/vercel-labs/json-render)** — Generative UI framework from Vercel Labs: renders interfaces from JSON so agents can generate UIs as structured data. (★ 19,484)
- **[windmill-labs/windmill](https://github.com/windmill-labs/windmill)** — Code-first platform for workflows, apps, and AI agents, on the fastest self-hostable orchestrator. (★ 18,751)
- **[Robbyant/lingbot-map](https://github.com/Robbyant/lingbot-map)** — Geometric context transformer for streaming 3D reconstruction (ECCV 2026 best-paper candidate). (★ 18,542)
- **[xtool-org/xtool](https://github.com/xtool-org/xtool)** — Cross-platform Xcode replacement — build and deploy iOS apps with SwiftPM on Linux, Windows, and macOS. (★ 14,794)
- **[The-PR-Agent/pr-agent](https://github.com/The-PR-Agent/pr-agent)** — The original open-source AI PR reviewer — describes, reviews, and improves pull requests automatically. (★ 14,532)
- **[langchain4j/langchain4j](https://github.com/langchain4j/langchain4j)** — LangChain, but idiomatic Java — an open-source library for building LLM-powered applications on the JVM, with MCP support. (★ 13,462)
- **[tester-army/e2e](https://github.com/tester-army/e2e)** — Next-generation end-to-end testing framework for web and mobile apps. (★ 13,290)
- **[blackboardsh/electrobun](https://github.com/blackboardsh/electrobun)** — Build ultra-fast, tiny, cross-platform desktop apps in TypeScript, Zig, Rust, Go, or Odin — a small native binary instead of a bundled browser. (★ 13,124)
- **[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)** — Open-source agent for CI/CD reliability: watches pipelines, alerts on failures, and helps fix them. (★ 12,924)
- **[XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3)** — Cross-platform download manager: HTTP, FTP, BitTorrent, and more — async, with a Fluent design interface. (★ 12,325)
- **[lz4/lz4](https://github.com/lz4/lz4)** — Extremely fast compression algorithm — speed over size, for real-time systems. (★ 12,244)
- **[kornia/kornia](https://github.com/kornia/kornia)** — PyTorch-based computer-vision library for spatial AI — geometry, image matching, and camera motion. (★ 11,598)
- **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** — CLI for Git worktree management, designed for parallel AI agent workflows. (★ 9,848)
- **[0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig)** — Rust framework for building modular LLM applications — providers, agents, and tools, with the performance and type safety Rust developers expect instead of a Python wrapper. (★ 9,309)
- **[tailscale/tailcat](https://github.com/tailscale/tailcat)** — Netcat over Tailscale's encrypted data plane — pipe data between machines without the control plane. (★ 9,218)
- **[EpicGames/raddebugger](https://github.com/EpicGames/raddebugger)** — Native, user-mode, multi-process graphical debugger. (★ 8,772)
- **[vercel-labs/native](https://github.com/vercel-labs/native)** — A toolkit for building native desktop apps — from Vercel Labs, without Electron's weight. (★ 7,866)
- **[egoist/mygo](https://github.com/egoist/mygo)** — Build desktop apps in Go with a real native UI or a web frontend, from the same codebase. (★ 7,032)
- **[tokio-rs/topcoat](https://github.com/tokio-rs/topcoat)** — Batteries-included framework for building web apps in Rust, from the Tokio team. (★ 6,606)
- **[JiaFeiMiao-K-Cat/DiscImageStudio](https://github.com/JiaFeiMiao-K-Cat/DiscImageStudio)** — Disc-image tooling utility, built in C#. (★ 6,058)
- **[Gaurav-Gosain/tuios](https://github.com/Gaurav-Gosain/tuios)** — A terminal window manager that knows what your agents are doing — tiling panes, workspaces, and one agent Inbox. (★ 5,892)
- **[mitchellh/libxev](https://github.com/mitchellh/libxev)** — A cross-platform, high-performance event loop from the author of Terraform and Vagrant — non-blocking IO on Linux, macOS, and Wasm. (★ 3,617)
- **[LiberNT/LiberNT](https://github.com/LiberNT/LiberNT)** — Free, Windows-compatible operating system — an open-source OS aiming to run Windows software natively, across amd64, arm64, and riscv64. (★ 2,372)
- **[googlecolab/google-colab-cli](https://github.com/googlecolab/google-colab-cli)** — A CLI for using Google Colab runtimes — manage free GPU notebooks from the terminal, no browser tab needed. (★ 2,059)
- **[mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance)** — Open playbook and pre-submission guard for App Store and Google Play: 117 documented rejection patterns and fixes, privacy manifest and Data Safety checks. (★ 1,529)
- **[micromatch/picomatch](https://github.com/micromatch/picomatch)** — Blazing-fast glob matcher that powers Jest, Rollup, Astro, and 5M+ projects — zero dependencies. (★ 1,341)
- **[JetBrains/thinkrail](https://github.com/JetBrains/thinkrail)** — JetBrains' lightweight IDE for vibe coding with the Pi agent, built around spec-driven development. (★ 1,136)
- **[karlseguin/websocket.zig](https://github.com/karlseguin/websocket.zig)** — WebSocket client/server library for Zig — the plumbing for real-time features like live dashboards and chat, without hand-rolling the protocol. (★ 529)
- **[sveltejs/svelte](https://github.com/sveltejs/svelte)** — Compiler-based web framework that compiles components into efficient JavaScript at build time, so apps ship smaller and faster with less code. (★ 88,762)
- **[BurntSushi/jiff](https://github.com/BurntSushi/jiff)** — A datetime library for Rust that puts you in the pit of success — dates, times, durations, time zones, and ISO 8601, from the author of ripgrep. (★ 3,131)

- **[astral-sh/uv](https://github.com/astral-sh/uv)** — An extremely fast Python package and project manager, written in Rust — replaces pip, virtualenv, and more with a single tool that's 10–100x faster. (★ 92,133)
- **[jquery/jquery](https://github.com/jquery/jquery)** — The JavaScript library that defined a generation of web development: DOM manipulation, events, and AJAX, simplified — still running on a huge share of the web. (★ 59,982)
- **[appwrite/appwrite](https://github.com/appwrite/appwrite)** — Open-source cloud for agents and developers — Auth, Databases, Storage, Functions, and more — a self-hostable backend-as-a-service, the open alternative to Firebase. (★ 58,135)
- **[solidjs/solid](https://github.com/solidjs/solid)** — A declarative, efficient, flexible JavaScript library for building user interfaces with fine-grained reactivity and no virtual DOM. (★ 36,357)
- **[bendlang/bend](https://github.com/bendlang/bend)** — A fast programming language that blocks AI mistakes via proof: dependent types and theorem proving, with GPU-parallel execution. (★ 25,654)
- **[pytorch/torchtitan](https://github.com/pytorch/torchtitan)** — PyTorch-native platform for training generative AI models — the reference implementation for large-scale distributed training, built by the PyTorch team. (★ 5,969)
- **[lbjlaq/Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager)** — Professional Antigravity account manager and switcher — one-click seamless account switching for Antigravity tools, built with Tauri v2 + React. (★ 33,879)
- **[t8y2/dbx](https://github.com/t8y2/dbx)** — 25 MB lightweight cross-platform database client for 100+ databases — MySQL, PostgreSQL, SQLite, Redis, MongoDB, DuckDB, SQL Server, and more. (★ 31,315)

- **[juspay/hyperswitch](https://github.com/juspay/hyperswitch)** — Open-source payments platform: one API to route payments across Stripe, Adyen, and dozens of providers, with smart routing, reconciliation, and fraud hooks. (★ 45,909)
- **[keycloak/keycloak](https://github.com/keycloak/keycloak)** — Open-source identity and access management: logins, single sign-on, social login, and multi-factor auth via OIDC and SAML, self-hosted. (★ 38,049)
- **[nats-io/nats-server](https://github.com/nats-io/nats-server)** — Cloud- and edge-native messaging system in Go — publish and subscribe for microservices, IoT fleets, and connected vehicles. (★ 21,144)
- **[superdesigndev/treg](https://github.com/superdesigndev/treg)** — OpenRouter for agent tools: one place to route, manage, and proxy agent tools, with API keys, credentials, and a registry. (★ 9,356)
- **[oxc-project/tsrs](https://github.com/oxc-project/tsrs)** — A Rust port of the TypeScript 7 type checker — the engine that checks your types, rebuilt on the Oxc toolchain's fast Rust foundation. (★ 3,538)
- **[Seafoam-Labs/Shelly-ALPM](https://github.com/Seafoam-Labs/Shelly-ALPM)** — A graphical package manager for Arch Linux — Pacman with a GTK4 face, for Arch, CachyOS, and Garuda users who want packages without the terminal. (★ 1,308)
- **[natecraddock/ziglua](https://github.com/natecraddock/ziglua)** — Zig bindings for the Lua C API — lets Zig programs embed Lua scripting without writing the C bindings by hand. (★ 554)
- **[ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS)** — A lightweight, LXC-like container runtime for Android — runs full Linux distributions natively, with zero performance penalty. (★ 2,906)

## Learning & Education

- **[bregman-arie/devops-exercises](https://github.com/bregman-arie/devops-exercises)** — A massive collection of DevOps exercises and interview questions — Linux, Kubernetes, AWS, Terraform, and more. (★ 85,562)
- **[mlabonne/llm-course](https://github.com/mlabonne/llm-course)** — Course to get into large language models, with roadmaps and Colab notebooks. (★ 84,918)
- **[chrislgarry/Apollo-11](https://github.com/chrislgarry/Apollo-11)** — The original Apollo 11 Guidance Computer source code for the command and lunar modules. (★ 76,405)
- **[rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)** — Learn AI engineering by building it — a hands-on course to ship AI for others. (★ 71,267)
- **[TheAlgorithms/Java](https://github.com/TheAlgorithms/Java)** — All algorithms implemented in Java: sorting, searching, data structures, and more. (★ 66,875)
- **[rust-unofficial/awesome-rust](https://github.com/rust-unofficial/awesome-rust)** — A curated list of Rust code and resources — the map of the Rust ecosystem: libraries, tools, and learning material in one place. (★ 60,885)
- **[karpathy/nanochat](https://github.com/karpathy/nanochat)** — The best ChatGPT that $100 can buy — a minimal, from-scratch ChatGPT you can train yourself. (★ 59,650)
- **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** — Lifelong personalized tutoring — a multi-agent AI tutor that adapts to how you learn. (★ 44,882)
- **[luongnv89/claude-howto](https://github.com/luongnv89/claude-howto)** — A visual, example-driven guide to Claude Code — from basics to advanced agents, with copy-paste templates. (★ 42,638)
- **[THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)** — Open multi-agent interactive classroom — an immersive learning experience with AI agents in classroom roles, in one click. (★ 42,000)
- **[patchy631/ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub)** — Hands-on tutorials for LLMs, RAG, and AI agents — runnable notebooks, not just articles. (★ 39,852)
- **[MichaelCade/90DaysOfDevOps](https://github.com/MichaelCade/90DaysOfDevOps)** — A structured 90-day learning map for DevOps, built in public over three years. (★ 30,173)
- **[liquidslr/system-design-notes](https://github.com/liquidslr/system-design-notes)** — Notes from the book 'System Design Interview — An Insider's Guide'. (★ 27,541)
- **[jbiaojerry/ebook-treasure-chest](https://github.com/jbiaojerry/ebook-treasure-chest)** — A curated collection of ebook download links across literature, business, self-improvement, and tech. (★ 22,286)
- **[xiaolai/the-craft-of-selfteaching](https://github.com/xiaolai/the-craft-of-selfteaching)** — A beloved book on self-directed learning, written as Jupyter notebooks. (★ 18,269)
- **[withmarbleapp/os-taxonomy](https://github.com/withmarbleapp/os-taxonomy)** — Open taxonomy of what children learn in primary school: 1,590 micro-topics and 3,221 prerequisite edges across 8 subjects. (★ 5,860)

- **[GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)** — The source behind Google Chrome's modern web guidance: documentation and examples for building fast, modern web experiences. (★ 1,450)
- **[DeanChensj/jiangshan-map](https://github.com/DeanChensj/jiangshan-map)** — Interactive historical atlas of China across 18 dynasties — 198 territory snapshots from 403 BCE to today, with ancient-to-modern place genealogy and classical poetry routes. (★ 6,504)
- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** — Minimal, educational LLM pipeline — train a 64M-parameter language model from scratch in about 2 hours on ordinary hardware. (★ 65,693)
- **[Universidade-Livre/ciencia-da-computacao](https://github.com/Universidade-Livre/ciencia-da-computacao)** — A guided path to a self-taught computer science education — courses, books, and resources in Portuguese, built for Brazilian learners. (★ 21,213)
- **[anthropics/formal-math](https://github.com/anthropics/formal-math)** — Anthropic's official repository of formal mathematics in Lean — proofs a computer can verify, the infrastructure behind AI doing rigorous, verifiable math instead of guessing. (★ 2,082)

## Trading & Finance

- **[TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)** — A multi-agent framework that simulates a trading firm — analysts, researchers, and a trader agent debating trades. (★ 113,931)
- **[ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)** — LLM-powered daily stock-analysis system: market data, real-time news, a decision dashboard, and scheduled alerts. (★ 68,497)
- **[shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)** — A foundation model for the language of financial markets. (★ 41,322)
- **[anthropics/financial-services](https://github.com/anthropics/financial-services)** — Anthropic's skills and plugins for financial-services work in Claude. (★ 41,054)
- **[nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader)** — Production-grade, Rust-native trading engine with deterministic event-driven architecture. (★ 30,935)
- **[Open-Dev-Society/OpenStock](https://github.com/Open-Dev-Society/OpenStock)** — Open-source alternative to expensive market platforms: real-time prices, alerts, and company insights. (★ 20,772)
- **[tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)** — Claude Code skills for equity investors and traders — market analysis, charting, screeners, and strategy development. Treat its outputs as research, not financial advice. (★ 3,900)
- **[wealthfolio/wealthfolio](https://github.com/wealthfolio/wealthfolio)** — Beautiful, private, local-first personal finance tracker: investments, net worth, spending, and simulations — on your machine, not in the cloud. (★ 9,774)
- **[bitcoin/bitcoin](https://github.com/bitcoin/bitcoin)** — Bitcoin Core, the reference implementation that runs the network — validates transactions, secures the blockchain, and defines the protocol the whole network runs on. (★ 90,888)

## Security Research

- **[sherlock-project/sherlock](https://github.com/sherlock-project/sherlock)** — Hunt down social media accounts by username across 400+ social networks. (★ 99,525)
- **[martin-olivier/airgorah](https://github.com/martin-olivier/airgorah)** — WiFi security auditing software in Rust with a GUI — for networks you own or have permission to test. (★ 5,480)
> **Note on Security Research:** the repos in this section are included for defensive and research context — understanding attack surface, auditing agents, and building safer systems. Descriptions are factual only.
- **[NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra)** — Software reverse-engineering framework from the NSA. (★ 98,008)
- **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** — Coding-agent skill for multi-phase security audits with independently verified, machine-readable findings. (★ 60,382)
- **[ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi)** — Independent auditing of AI agents, run by a human or the agent itself. (★ 43,612)
- **[p-e-w/heretic](https://github.com/p-e-w/heretic)** — Training-free language model modification tool (included for defensive research context only). (★ 38,497)
- **[vxcontrol/pentagi](https://github.com/vxcontrol/pentagi)** — Fully autonomous AI agent system for complex penetration-testing tasks. (★ 33,394)
- **[NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector)** — Security scanner for AI agent skills — detects prompt injection, data exfiltration, and supply-chain risks before you install. (★ 21,715)
- **[openai/codex-security](https://github.com/openai/codex-security)** — OpenAI's Codex Security CLI and TypeScript SDK for finding, validating, and fixing security vulnerabilities. (★ 11,431)
- **[togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks)** — A collection of jailbreak prompts for AI models (included for defensive research context only). (★ 9,989)
- **[SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red)** — Offensive-security agent framework for authorized red-team penetration testing (included for defensive research context). (★ 8,034)
- **[YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge)** — Jailbreak harness for DeepSeek with per-model swappable prompts (included for defensive research context). (★ 7,740)
- **[beenuar/AiSOC](https://github.com/beenuar/AiSOC)** — Self-hosted AI SOC: alert fusion, AI triage, MITRE ATT&CK investigation, and a replayable agent ledger — no API keys needed. (★ 5,893)
- **[sleep3r/mtproto.zig](https://github.com/sleep3r/mtproto.zig)** — A tiny, self-hosted Telegram proxy written in Zig — hides Telegram traffic inside plain HTTPS. (★ 1,994)
- **[usestrix/strix](https://github.com/usestrix/strix)** — Open-source AI penetration testing — AI agents probe, exploit, and report your app's vulnerabilities, for systems you're authorized to test. (★ 76,215)
- **[Autumn-27/ScopeSentry](https://github.com/Autumn-27/ScopeSentry)** — Cyberspace mapping and security scanning platform: subdomain enumeration, port scanning, and vulnerability scanning with distributed nodes — for systems you're authorized to test. (★ 2,708)
- **[DependencyTrack/dependency-track](https://github.com/DependencyTrack/dependency-track)** — An intelligent component analysis platform — tracks your dependencies, flags known vulnerabilities, and produces a bill of materials; the OWASP-backed standard for supply-chain security. (★ 4,571)
- **[Infisical/infisical](https://github.com/Infisical/infisical)** — An open-source platform for securing secrets, certificates, access, and AI agents — environment variables, PKI, and privileged access, with Kubernetes support. License metadata is unclear, so check the terms before using. (★ 31,117)

## Productivity, Office & Self-Hosting

- **[louislam/uptime-kuma](https://github.com/louislam/uptime-kuma)** — Self-hosted monitoring tool that watches your sites and services and alerts you when something goes down. (★ 93,644)
- **[toeverything/AFFiNE](https://github.com/toeverything/AFFiNE)** — Next-gen knowledge base bringing planning, sorting, and creating together: docs, whiteboards, and databases in one privacy-first, open-source workspace. (★ 74,845)
- **[hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)** — AI turns documents or topics into real, native PowerPoint decks. (★ 73,832)
- **[coollabsio/coolify](https://github.com/coollabsio/coolify)** — Open-source, self-hostable PaaS — a Vercel/Heroku/Netlify alternative with 360+ one-click services. (★ 63,852)
- **[twentyhq/twenty](https://github.com/twentyhq/twenty)** — Open-source, self-hosted CRM — a Salesforce/HubSpot alternative you run yourself. (★ 58,802)
- **[gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app)** — Agentic social media scheduling tool — plan, schedule, and publish across platforms with AI help. (★ 37,944)
- **[dream-num/univer](https://github.com/dream-num/univer)** — Office SDK for building your own AI office — spreadsheets, docs, and slides, embeddable and agent-ready. (★ 24,223)
- **[cloudflare/cloudflare-os](https://github.com/cloudflare/cloudflare-os)** — Agent workspace built on Cloudflare Workers for documents, apps, and running agents. (★ 11,690)
- **[we-promise/sure](https://github.com/we-promise/sure)** — Open-source personal finance app: track money, budgets, and accounts without handing financial data to a company. (★ 11,467)
- **[nextcloud/all-in-one](https://github.com/nextcloud/all-in-one)** — The official Nextcloud installation method — your whole self-hosted cloud in one Docker deployment. (★ 10,729)
- **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** — Free, open-source AI office suite — Docs, Sheets, Slides, PDF, and Markdown editors with a built-in AI agent. (★ 10,446)
- **[macro-inc/macro](https://github.com/macro-inc/macro)** — A unified workspace for teams: email, chat, docs, tasks, agents, calls, and CRM, @-linked with shared AI memory. (★ 5,184)
- **[NYLLON-SOFTWARE/SignuDoc](https://github.com/NYLLON-SOFTWARE/SignuDoc)** — Open-source e-signature platform: upload, sign, and track documents on your own server, no per-envelope fees. (★ 3,750)
- **[strelov1/freehire](https://github.com/strelov1/freehire)** — Self-hosted job search engine in Go and SvelteKit — run your own job board for free. (★ 2,018)
- **[mbillow/localthings](https://github.com/mbillow/localthings)** — A Home Assistant integration that controls Samsung smart appliances locally over your home network — no cloud needed. (★ 949)
- **[MadsLorentzen/ai-job-search](https://github.com/MadsLorentzen/ai-job-search)** — AI-powered job search agent.
- **[getarcaneapp/arcane](https://github.com/getarcaneapp/arcane)** — Modern, self-hosted Docker management UI — a clean interface for containers and Compose stacks, built in Go with a SvelteKit frontend. (★ 8,430)
- **[karakeep-app/karakeep](https://github.com/karakeep-app/karakeep)** — Self-hostable bookmark-everything app — save links, notes, and images, with AI-based automatic tagging and full-text search. (★ 30,634)

- **[n8n-io/n8n](https://github.com/n8n-io/n8n)** — Fair-code workflow automation platform with native AI capabilities and 400+ integrations — combine visual building with custom code, self-host or cloud. (★ 210,867)
- **[microsoft/markitdown](https://github.com/microsoft/markitdown)** — Microsoft's Python tool for converting PDFs, Word, Excel, PowerPoint, and more to clean Markdown, ready for LLMs and agents. (★ 197,176)
- **[tianma-if/edgeever](https://github.com/tianma-if/edgeever)** — AI-native note-taking app and Evernote/Obsidian alternative — instant sync, rich notes, web clipper, and MCP, 100% free. (★ 3,468)
- **[hieunc229/mailflare](https://github.com/hieunc229/mailflare)** — Email for professionals and teams, built on Cloudflare Workers — self-hosted email infrastructure without the traditional mail-server pain. (★ 7,439)
- **[multica-ai/multica](https://github.com/multica-ai/multica)** — A human-plus-AI team platform — humans and AI agents working as one team, open-source and self-hostable. (★ 57,684)
- **[rustdesk/rustdesk](https://github.com/rustdesk/rustdesk)** — Open-source remote desktop, self-hosted — the TeamViewer alternative: control any computer from anywhere, with your own server, no subscription. (★ 130,937)
- **[croffasia/itsaplan](https://github.com/croffasia/itsaplan)** — Open-source, self-hosted alternative to Linear and Plane — project management and issue tracking where teams and AI agents work side by side. (★ 2,601)
- **[odoo/odoo](https://github.com/odoo/odoo)** — Suite of open-source business apps: CRM, sales, inventory, accounting, HR, and more — the ERP that grows with your business. (★ 56,118)
- **[chrisryugj/kordoc](https://github.com/chrisryugj/kordoc)** — Lets AI read and write Korean official documents — HWP, PDF, and scans to Markdown, and back — as a library, a CLI, and an MCP server. (★ 3,211)
- **[ArnasDon/wacrm](https://github.com/ArnasDon/wacrm)** — A self-hostable CRM built around WhatsApp — shared team inbox, contacts, sales pipelines and no-code automations on Next.js and Supabase, no SaaS subscription. (★ 3,422)
- **[kunkundi/crossdesk](https://github.com/kunkundi/crossdesk)** — A lightweight cross-platform remote desktop with a web client — control another machine from any browser over WebRTC, a lighter open alternative to TeamViewer and RustDesk. No license stated, so check before reusing. (★ 11,968)

## Data, Scraping & Infrastructure

- **[public-apis/public-apis](https://github.com/public-apis/public-apis)** — A community-curated directory of free public APIs, organized by category. (★ 494,046)
- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** — Search, scrape, and data API for agents — search, scrape, and 550+ data providers through one API, turning the web into structured knowledge. (★ 203,626)
- **[D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling)** — Web scraping framework that handles everything from a single request to a full-scale crawl. (★ 92,240)
- **[prometheus/prometheus](https://github.com/prometheus/prometheus)** — The Prometheus monitoring system and time series database. (★ 66,998)
- **[hmjz100/LinkSwift](https://github.com/hmjz100/LinkSwift)** — Downloads files directly from Chinese cloud drives (Baidu, Aliyun, and more) — a direct-link extractor. (★ 37,952)
- **[kestra-io/kestra](https://github.com/kestra-io/kestra)** — The open-source control plane for workflows across data, infrastructure, business processes, and AI agents — declarative YAML, event-driven, Git-versioned. (★ 30,410)
- **[floci-io/floci](https://github.com/floci-io/floci)** — Light, fluffy, and always free — a lightweight AWS local emulator alternative. (★ 28,231)
- **[tigerbeetle/tigerbeetle](https://github.com/tigerbeetle/tigerbeetle)** — Financial transactions database built for mission-critical safety — a ledger that can't lose or double-count a cent, fast enough for real-time payments. (★ 17,523)
- **[Usagi-org/ai-goofish-monitor](https://github.com/Usagi-org/ai-goofish-monitor)** — Playwright- and AI-powered monitoring and analysis for Goofish (Xianyu), China's secondhand marketplace. (★ 16,152)
- **[visgl/deck.gl](https://github.com/visgl/deck.gl)** — WebGL2-powered visualization framework for large-scale data — maps, 3D layers, and scatterplots on the GPU at 60fps. (★ 14,831)
- **[opensearch-project/OpenSearch](https://github.com/opensearch-project/OpenSearch)** — Open-source, distributed search and analytics engine — the community fork of Elasticsearch, for log analytics, full-text search, and observability at scale. (★ 14,087)
- **[skypilot-org/skypilot](https://github.com/skypilot-org/skypilot)** — Turns fragmented AI compute into one AI supercomputer — schedules training, serving, and tuning across clouds and GPUs. (★ 10,899)
- **[dsx-ai-factory/nvke](https://github.com/dsx-ai-factory/nvke)** — NVIDIA Kubernetes Engine — a management plane for running a managed Kubernetes service on your own NVIDIA GPU infrastructure (preview). (★ 366)
- **[crossplane/crossplane](https://github.com/crossplane/crossplane)** — The cloud native control plane — compose and manage multi-cloud infrastructure from Kubernetes, with the Kubernetes API as the interface. (★ 12,248)
- **[datazip-inc/olake-go](https://github.com/datazip-inc/olake-go)** — Open-source replication from databases, Kafka, and S3 — to Iceberg and Parquet. (★ 2,163)
- **[apache/airflow](https://github.com/apache/airflow)** — Platform to author, schedule, and monitor workflows — define data pipelines as code (DAGs), run them on a schedule, and watch them in a dashboard. (★ 47,583)
- **[malisper/pgrust](https://github.com/malisper/pgrust)** — Postgres rewritten in Rust — now faster than Postgres and ClickHouse. (★ 6,038)

- **[pola-rs/polars](https://github.com/pola-rs/polars)** — Extremely fast DataFrame library in Rust with a Python API — lazy evaluation and out-of-core datasets, the pandas upgrade. (★ 40,502)

- **[putyy/res-downloader](https://github.com/putyy/res-downloader)** — Downloads network resources — video, music, live streams, m3u8 — from WeChat, Douyin, Kuaishou, Xiaohongshu, Kugou, QQ Music, and more. (★ 21,586)

- **[perspective-dev/perspective](https://github.com/perspective-dev/perspective)** — Data visualization and analytics component built for large, streaming datasets: charts, datagrids, and dashboards that stay fast as data pours in. (★ 11,793)
- **[apache/polaris](https://github.com/apache/polaris)** — An interoperable, open-source catalog for Apache Iceberg — manages table metadata for your lakehouse so different engines can share the same tables without vendor lock-in. (★ 2,130)
- **[apache/skywalking](https://github.com/apache/skywalking)** — An application performance monitoring system — traces requests across microservices, collects metrics and logs, and shows where your distributed system is slow or broken, with eBPF and OpenTelemetry support. (★ 25,041)

## Robotics, Hardware & Fun

- **[ruvnet/RuView](https://github.com/ruvnet/RuView)** — Turns commodity WiFi signals into real-time spatial intelligence, vital-sign monitoring, and presence detection — no cameras. (★ 100,547)
- **[bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view)** — A spy-satellite simulator in your browser, with real live spatial-intelligence data. (★ 62,905)
- **[boykopovar/AnyPS5](https://github.com/boykopovar/AnyPS5)** — Tool for automatically porting PS5 executables to Linux and Windows. (★ 51,359)
- **[DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym)** — Open-source gym and body-weight tracker for iPhone, Apple Watch, and Android. (★ 19,577)
- **[ruffle-rs/ruffle](https://github.com/ruffle-rs/ruffle)** — A Flash Player emulator written in Rust — old Flash games, animations, and websites run again in modern browsers. (★ 19,013)
- **[google-deepmind/mujoco](https://github.com/google-deepmind/mujoco)** — A general-purpose physics simulator — the standard testbed for robotics, reinforcement learning, and biomechanics. (★ 16,169)
- **[pollen-robotics/microduck](https://github.com/pollen-robotics/microduck)** — A tiny biped duck robot — open source, walkable, and hackable. (★ 10,636)
- **[Meloong-Git/PCL](https://github.com/Meloong-Git/PCL)** — Plain Craft Launcher — a community Minecraft launcher popular with Chinese-speaking players. (★ 8,544)
- **[Renhuai123/ziwei-doushu](https://github.com/Renhuai123/ziwei-doushu)** — Zi Wei Dou Shu (Purple Star) Chinese astrology, rebuilt as an interactive open-source app. (★ 6,571)
- **[pookjw/HermesEnabler](https://github.com/pookjw/HermesEnabler)** — Unlocks Apple's Hermès-exclusive watch faces so they work on any Apple Watch. (★ 1,362)
- **[intrinsic-ai/intrinsic-core](https://github.com/intrinsic-ai/intrinsic-core)** — Open, local runtime for industrial robotics — hardware-agnostic, real-time control from Alphabet's robotics arm, Intrinsic. (★ 814)
- **[louis-e/arnis](https://github.com/louis-e/arnis)** — Generate any real-world location in Minecraft with a high level of detail — pulls OpenStreetMap data and builds your city, your street, your house, in blocks. (★ 18,815)

- **[zephyrproject-rtos/zephyr](https://github.com/zephyrproject-rtos/zephyr)** — Real-time operating system for microcontrollers — schedules tasks and manages Bluetooth and power across hundreds of boards. (★ 17,179)
- **[carla-simulator/carla](https://github.com/carla-simulator/carla)** — Open-source simulator for autonomous driving research, built on Unreal Engine — test perception and planning in virtual cities with zero real-world risk. (★ 14,709)
---

## Methodology

Each day, the top 15 repos from [GitHub Trending (daily)](https://github.com/trending?since=daily) were enriched via the GitHub API (stars, forks, language, license, last push, open issues) and deduplicated against everything featured before — so no repo appears twice. When the daily page yielded fewer than five new repos, the weekly board backfilled the rest. Star counts in this post are from November 2026 and will have moved since; descriptions are condensed from each repo's own description and the daily digest notes. The digest keeps running every morning, so this list keeps growing — check back for the next edition.
