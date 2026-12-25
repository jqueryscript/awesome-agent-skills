# Awesome Agent Skills

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Agent Skills](https://img.shields.io/badge/Agent%20Skills-curated-2563eb)
![Sorted by Stars](https://img.shields.io/badge/sorted%20by-GitHub%20stars-111827)
![AI Agents](https://img.shields.io/badge/for-coding%20agents-16a34a)
![Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-7c3aed)
![Codex](https://img.shields.io/badge/Codex-compatible-0f766e)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![ScriptByAI](https://img.shields.io/badge/curated%20by-ScriptByAI-0f172a)](https://www.scriptbyai.com/)

A directory of 532 Agent Skills and related tools for Claude Code, Codex, OpenClaw, Hermes Agent, and other compatible AI agents.

Most entries come from popular public GitHub repositories and are grouped by developer workflow. Stars show public attention, not safety; review scripts, permissions, compatibility, and maintenance before installing any skill.

## Contents

- [Official Skills](#official-skills)
- [Skill Collections](#skill-collections)
- [Coding and Refactoring Skills](#coding-and-refactoring-skills)
- [UI and Design Skills](#ui-and-design-skills)
- [Code Review Skills](#code-review-skills)
- [Testing and QA Skills](#testing-and-qa-skills)
- [Browser Automation Skills](#browser-automation-skills)
- [Security Review Skills](#security-review-skills)
- [Documentation and Writing Skills](#documentation-and-writing-skills)
- [Research Skills](#research-skills)
- [Thinking and Reasoning Skills](#thinking-and-reasoning-skills)
- [Productivity and Communication Skills](#productivity-and-communication-skills)
- [Data Analysis Skills](#data-analysis-skills)
- [Diagram and Visual Skills](#diagram-and-visual-skills)
- [SEO and GEO Skills](#seo-and-geo-skills)
- [Marketing and Advertising Skills](#marketing-and-advertising-skills)
- [Industry Skills](#industry-skills)
- [Model Training and Inference Skills](#model-training-and-inference-skills)
- [DevOps and CI Skills](#devops-and-ci-skills)
- [Cloud Development Skills](#cloud-development-skills)
- [Framework Skills](#framework-skills)
- [Platform Skills](#platform-skills)
- [Workflow Automation Skills](#workflow-automation-skills)
- [Skill Builders](#skill-builders)
- [Plugin Skill Packs](#plugin-skill-packs)
- [Agent Skills vs MCP Servers](#agent-skills-vs-mcp-servers)
- [Agent Skills vs Plugins](#agent-skills-vs-plugins)
- [Agent Skills vs Prompts](#agent-skills-vs-prompts)
- [Agent Skills vs Subagents](#agent-skills-vs-subagents)
- [Before Installing an Agent Skill](#before-installing-an-agent-skill)
- [Related Resources](#related-resources)
- [FAQs](#faqs)

## Official Skills

First-party skill files are the best fit for vendor APIs, model ecosystems, and product-specific rules.

- [algorithmic-art](https://github.com/anthropics/skills/tree/main/skills/algorithmic-art) | ⭐ 202.6k - Anthropic's official skill for p5.js algorithmic art, seeded randomness, parameter exploration, flow fields, and particle systems.
- [brand-guidelines](https://github.com/anthropics/skills/tree/main/skills/brand-guidelines) | ⭐ 202.6k - Anthropic's official skill for applying Anthropic brand colors, typography, and visual standards to artifacts.
- [canvas-design](https://github.com/anthropics/skills/tree/main/skills/canvas-design) | ⭐ 202.6k - Anthropic's official skill for creating original static visual designs, posters, artwork, PNG files, and PDF designs.
- [claude-api](https://github.com/anthropics/skills/tree/main/skills/claude-api) | ⭐ 202.6k - Anthropic's official Claude API reference skill for SDK usage, model IDs, pricing, streaming, tool use, MCP, agents, caching, token counting, and migrations.
- [doc-coauthoring](https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring) | ⭐ 202.6k - Anthropic's official workflow for drafting and refining documentation, proposals, technical specs, and decision documents.
- [docx](https://github.com/anthropics/skills/tree/main/skills/docx) | ⭐ 202.6k - Anthropic's official skill for creating, reading, editing, formatting, and reorganizing Microsoft Word documents.
- [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | ⭐ 202.6k - Anthropic's official frontend design skill for aesthetic direction, typography, layout judgment, and less generic UI work.
- [internal-comms](https://github.com/anthropics/skills/tree/main/skills/internal-comms) | ⭐ 202.6k - Anthropic's official skill for internal communications such as status reports, leadership updates, newsletters, FAQs, incident reports, and project updates.
- [mcp-builder](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) | ⭐ 202.6k - Anthropic's official guide for building MCP servers that connect LLMs to external APIs and services through well-designed tools.
- [pdf](https://github.com/anthropics/skills/tree/main/skills/pdf) | ⭐ 202.6k - Anthropic's official skill for reading, creating, splitting, merging, rotating, watermarking, encrypting, extracting from, and OCR-processing PDF files.
- [pptx](https://github.com/anthropics/skills/tree/main/skills/pptx) | ⭐ 202.6k - Anthropic's official skill for creating, reading, editing, combining, and restructuring PowerPoint presentations.
- [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | ⭐ 202.6k - Anthropic's official skill for creating new skills, improving existing skills, running evaluations, and tuning skill descriptions.
- [slack-gif-creator](https://github.com/anthropics/skills/tree/main/skills/slack-gif-creator) | ⭐ 202.6k - Anthropic's official skill for creating animated GIFs sized and validated for Slack.
- [theme-factory](https://github.com/anthropics/skills/tree/main/skills/theme-factory) | ⭐ 202.6k - Anthropic's official theming toolkit for styling slides, documents, reports, HTML pages, and other artifacts.
- [web-artifacts-builder](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder) | ⭐ 202.6k - Anthropic's official skill for building complex claude.ai HTML artifacts with React, Tailwind CSS, shadcn/ui, routing, and state management.
- [webapp-testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) | ⭐ 202.6k - Anthropic's official Playwright-based skill for testing local web apps, checking frontend behavior, capturing screenshots, and reading browser logs.
- [xlsx](https://github.com/anthropics/skills/tree/main/skills/xlsx) | ⭐ 202.6k - Anthropic's official skill for opening, editing, cleaning, formatting, charting, and creating spreadsheet files.
- [Google Agent Skills](https://github.com/google/skills) | ⭐ 25.3k - Agent Skills for Google products and technologies.
- [gsap-skills](https://github.com/greensock/gsap-skills) | ⭐ 19.3k - Official GSAP guidance for AI coding agents, including best practices, animation patterns, and plugin usage.
- [Gemini DemoLab](https://github.com/google-gemini/demolab) | ⭐ 6.1k - The Gemini team's collection includes skills for deep research, frontend design, and scroll-driven parallax sites.
- [gemini-skills](https://github.com/google-gemini/gemini-skills) | ⭐ 5.0k - Skills for the Gemini API, SDK and model/agent interactions.
- [NVIDIA skills](https://github.com/NVIDIA/skills) | ⭐ 4.2k - Official NVIDIA agent skills for working with NVIDIA tools, docs, and developer workflows.
- [Browserbase Skills](https://github.com/browserbase/skills) | ⭐ 3.8k - Browserbase's official collection of agent skills to access the web.
- [Flutter Agent Skills](https://github.com/flutter/skills) | ⭐ 3.2k - A collection of skills providing tailored instructions for happy path Flutter app development workflows.&nbsp;
- [Unreal Engine Skills for Claude Code](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) | ⭐ 2.0k - Epic Games' Claude Code plugin controls Unreal Editor through MCP, with workflows for actors, Blueprints, materials, Niagara, Sequencer, and automation tests. Requires the editor's ModelContextProtocol and AllToolsets plugins.
- [azure-skills](https://github.com/microsoft/azure-skills) | ⭐ 1.7k - Official Microsoft agent plugin with Azure skills and MCP server configurations.
- [launch-your-agent](https://github.com/anthropics/launch-your-agent) | ⭐ 1.5k - Anthropic reference skill for interviewing a founder, scoping a v0, launching a Claude Managed Agent, grading it, and planning the next version.
- [skills-for-fabric](https://github.com/microsoft/skills-for-fabric) | ⭐ 1.4k - Microsoft skills and MCP systems for operating Microsoft Fabric from CLI, VS Code, Claude, and related agent tools.
- [langchain-skills](https://github.com/langchain-ai/langchain-skills) | ⭐ 1.4k - Official LangChain skills for building agents with LangChain, LangGraph, and Deep Agents.
- [getsentry/skills](https://github.com/getsentry/skills) | ⭐ 1.2k - Agent Skills used by the Sentry team for development workflows.
- [sf-skills](https://github.com/forcedotcom/sf-skills) | ⭐ 1.2k - Salesforce's curated agent skills for building applications with Agentforce Vibes and compatible AI tools.
- [kotlin-agent-skills](https://github.com/Kotlin/kotlin-agent-skills) | ⭐ 1.2k - Official Kotlin skills for AI agents working in Kotlin projects.
- [Oracle Skills](https://github.com/oracle/skills) | ⭐ 945 - Oracle's open-source skill collection for developers, administrators, and AI agents working across Oracle technologies.
- [skills](https://github.com/inference-sh/skills) | ⭐ 828 - inference.sh Agent skills for connecting agents to hundreds of apps and other agents through its API.
- [MicrosoftDocs Agent-Skills](https://github.com/MicrosoftDocs/Agent-Skills) | ⭐ 824 - Microsoft Learn-backed Agent Skills for Azure and Microsoft development workflows.
- [Laravel Agent Skills](https://github.com/laravel/agent-skills) | ⭐ 748 - Laravel's official agent skills for building applications with Laravel conventions and tooling.
- [GLM-skills](https://github.com/zai-org/GLM-skills) | ⭐ 480 - Official skills for the GLM family of models.
- [BFL Agent Skills](https://docs.bfl.ai/api_integration/skills_integration) - Reusable capabilities that teach AI agents how to work with FLUX models.
- [Firecrawl Skills](https://docs.firecrawl.dev/sdks/cli) - An easy way for AI agents such as Claude Code, Antigravity and OpenCode to use Firecrawl through the CLI.
- [Manus Skills](https://manus.im/blog/manus-skills) - Manus' official agent skills.

## Skill Collections

Collections show how different authors package instructions, scripts, examples, and workflows across many agent tasks.

- [mattpocock skills](https://github.com/mattpocock/skills) | ⭐ 336.0k - Skills for Real Engineers.
- [Superpowers](https://github.com/obra/superpowers) | ⭐ 330.3k - A comprehensive Claude Code skills library built around proven techniques, patterns, and tools.
- [agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | ⭐ 50.6k - A large local catalog of agent skills, plugins, bundles, and installers, with tools for selecting, validating, and planning skill stacks.
- [agent-skills](https://github.com/vercel-labs/agent-skills) | ⭐ 35.2k - A collection of skills for AI coding agents. Skills are packaged instructions and scripts that extend agent capabilities.
- [claude-skills](https://github.com/alirezarezvani/claude-skills) | ⭐ 30.7k - A Collection of Skills for Claude Code and Claude AI for real-world Usage.
- [baoyu-skills](https://github.com/JimLiu/baoyu-skills) | ⭐ 28.1k - More than 20 agent skills for AI-assisted writing, illustration, social publishing, presentations, and everyday content workflows.
- [garden-skills](https://github.com/ConardLi/garden-skills) | ⭐ 16.0k - ConardLi's open-source Skills collection, featuring web design, knowledge retrieval, image generation, and more.
- [MiniMax-AI/skills](https://github.com/MiniMax-AI/skills) | ⭐ 13.9k - Development skills for AI coding agents.
- [claude-skills](https://github.com/Jeffallan/claude-skills) | ⭐ 12.6k - 66 Specialized Skills for Full-Stack Developers.
- [slavingia/skills](https://github.com/slavingia/skills) | ⭐ 11.3k - Claude Code skills based on The Minimalist Entrepreneur by Sahil Lavingia.
- [openskills](https://github.com/numman-ali/openskills) | ⭐ 10.8k - Universal skills loader for AI coding agents.
- [humanlayer/skills](https://github.com/humanlayer/skills) | ⭐ 6.0k - Claude Code skills for improving project instructions, narrowing React prop types, building agent loops, designing control loops, and explaining topics visually.
- [yichen-skills](https://github.com/mcncarl/yichen-skills) | ⭐ 5.4k - Personal skill collection for reusable agent workflows and task-specific instructions.
- [libukai](https://github.com/libukai/awesome-agent-skills) | ⭐ 5.2k - The definitive guide to agent skills, including quick start, recommended skills, and practical case studies.
- [BuilderIO/skills](https://github.com/BuilderIO/skills) | ⭐ 4.7k - Small, composable skills for coding agents covering planning, review, validation, orchestration, and clear communication.
- [davidondrej/skills](https://github.com/davidondrej/skills) | ⭐ 4.4k - Personal agent skills for coding, research, documentation, orchestration, and operations.
- [Vibe-Skills](https://github.com/foryourhealth111-pixel/Vibe-Skills) | ⭐ 3.9k - An all-in-one AI skills package.
- [9arm-skills](https://github.com/thananon/9arm-skills) | ⭐ 3.3k - Agent skills loaded by Claude Code.
- [wondelai/skills](https://github.com/wondelai/skills) | ⭐ 2.8k - Agent skills for Claude Code and agentskills.io-compatible agents.
- [agent-toolkit](https://github.com/softaworks/agent-toolkit) | ⭐ 2.7k - A curated collection of skills for AI coding agents.
- [pi-skills](https://github.com/badlogic/pi-skills) | ⭐ 2.7k - Skills for the pi coding agent, compatible with Claude Code, Codex CLI, Amp, and Droid.
- [openclaw-master-skills](https://github.com/LeoYeAI/openclaw-master-skills) | ⭐ 2.2k - Curated, weekly updated OpenClaw skills collection with 1200+ skills for AI agents.
- [Product Engineer Skills](https://github.com/Trystan-SA/product-engineer-skills) | ⭐ 2.1k - Skills for auditing user flows, testing click budgets, planning feature adoption, adding analytics, and running A/B tests.
- [context-engineering-kit](https://github.com/NeoLabHQ/context-engineering-kit) | ⭐ 1.9k - Claude Code skills for context engineering, agent result quality, and compatible AI coding tools.
- [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills) | ⭐ 1.6k - Large cross-agent skill library with product, planning, engineering, and workflow skills for Claude, ChatGPT, Gemini, Cursor, Codex, and related tools.
- [daymade/claude-code-skills](https://github.com/daymade/claude-code-skills) | ⭐ 1.6k - Claude Code skills marketplace with production-ready development workflows.
- [dzhng/skills](https://github.com/dzhng/skills) | ⭐ 1.5k - Personal agent skill collection covering coding, research, browser work, graphics, and other reusable task workflows.
- [lenny-skills](https://github.com/RefoundAI/lenny-skills) | ⭐ 1.5k - Product management skills based on Lenny's Podcast, covering hiring, research, strategy, and shipping.
- [openclaw/agent-skills](https://github.com/openclaw/agent-skills) | ⭐ 1.1k - General-purpose agent skills for OpenClaw and compatible agent workflows.
- [codex-skills](https://github.com/am-will/codex-skills) | ⭐ 1.0k - Codex and agent skills for planning, documentation access, frontend development, browser automation, and agent orchestration.
- [ClaudeSkills](https://github.com/staruhub/ClaudeSkills) | ⭐ 743 - Tested Claude Code workflows for decks, research, PRDs, articles, and audits.
- [Gentleman-Skills](https://github.com/Gentleman-Programming/Gentleman-Skills) | ⭐ 681 - Community-driven AI agent skills for Claude Code, OpenCode, and other assistants, with curated patterns and shared contributions.
- [agent-skills-standard](https://github.com/HoangNguyen0403/agent-skills-standard) | ⭐ 598 - Agent Skills standards and best practices for common programming languages, frameworks, mobile stacks, and web application work.
- [simcraft](https://github.com/dotslashsimran/simcraft) | ⭐ 583 - Claude Code skills for video production, engineering, learning, design, and project planning.
- [awesome-pm-skills](https://github.com/menkesu/awesome-pm-skills) | ⭐ 475 - Product management skill collection based on Lenny's Podcast, with Claude Code and Cursor workflows for PM research, strategy, and shipping.
- [claude-code-skills](https://github.com/whawkinsiv/claude-code-skills) | ⭐ 272 - End-to-end software development lifecycle skills for founders building SaaS with AI tools.

- [Aident Loadout (aident-skill)](https://github.com/Aident-AI/aident-skill) | ⭐ 6 - Remote MCP server plus 400+ expert-built Skills for Codex, Claude Code, Cursor, ChatGPT and other agents; credentials stay in Aident Vault. ([aident.ai](https://aident.ai))

## Coding and Refactoring Skills

Cleaner code changes matter here: smaller diffs, simpler structure, fewer unnecessary edits, and practical engineering habits.

- [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | ⭐ 237.4k - A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls.
- [ponytail](https://github.com/DietrichGebert/ponytail) | ⭐ 201.9k - A senior-developer style for Claude Code that favors less code, fewer moving parts, and fewer unnecessary changes.
- [graphify](https://github.com/Graphify-Labs/graphify) | ⭐ 155.2k - AI coding assistant skill (Claude Code, Codex, OpenCode, OpenClaw, Factory Droid, Trae).
- [agent-skills](https://github.com/addyosmani/agent-skills) | ⭐ 121.5k - Production-grade engineering skills for AI coding agents.
- [Waza](https://github.com/tw93/Waza) | ⭐ 7.7k - Familiar engineering habits packaged as Claude skills.
- [adhd](https://github.com/UditAkhourii/adhd) | ⭐ 4.6k - A skill for coding agents. Tree-of-thought with pruning, built on the Claude & Codex Agent SDK.
- [Dimillian Skills](https://github.com/Dimillian/Skills) | ⭐ 4.0k - A collection of reusable development skills for Apple platforms, GitHub workflows, refactoring, diff review swarms, bug investigation swarms, code review, React performance work, and skill curation.
- [agent-rules-books](https://github.com/ciembor/agent-rules-books) | ⭐ 3.4k - Book-derived programming rules for AI agents, covering architecture, refactoring, testing, and software design habits.
- [kotlin-footguns](https://github.com/maxrave-dev/kotlin-footguns) | ⭐ 2.9k - Kotlin, Compose Multiplatform, and desktop JVM skills document production pitfalls, failure checks, and fixes. A companion scanner checks code changes against the documented traps.
- [100x Engineer Skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | ⭐ 2.6k - Breaks coding tasks into small components, uses model checking to verify their behavior and interactions, and asks a second AI model to review the work.
- [agents-best-practices](https://github.com/DenisSergeevitch/agents-best-practices) | ⭐ 2.5k - Engineering and agent rules distilled from classic software books and best-practice guides.
- [BeautifulRust](https://github.com/morganlinton/BeautifulRust) | ⭐ 2.2k - Three skills for writing, reviewing, and porting idiomatic Rust, with a Clippy configuration for enforcing code-quality rules.
- [rederive](https://github.com/EricJujianZou/rederive) | ⭐ 1.9k - Asks how you would rebuild parts of a codebase so you can explain its design decisions yourself, whether you're reviewing AI-written code or learning an open-source project.
- [jsmastery-pro/skills](https://github.com/jsmastery-pro/skills) | ⭐ 1.7k - Development workflow skills for scoping, architecture, implementation, testing, review, and documentation.
- [antivibe](https://github.com/mohi-devhub/antivibe) | ⭐ 1.1k - Claude Code skill that explains AI-generated code in depth so developers understand the implementation before accepting it.
- [napkin](https://github.com/blader/napkin) | ⭐ 724 - Persistent per-repo scratchpad for recording Claude Code mistakes and lessons.
- [tech-debt-skill](https://github.com/ksimback/tech-debt-skill) | ⭐ 649 - Claude Code skill for file-cited technical debt audits across a full codebase.
- [solid-skills](https://github.com/ramziddin/solid-skills) | ⭐ 646 - AI agent skill for writing senior-engineer quality code through SOLID principles, TDD, and clean architecture.
- [cyclomatic-complexity-skill](https://github.com/saurabhkumar8112/cyclomatic-complexity-skill) | ⭐ 410 - Claude skill that measures cyclomatic complexity, refactors hotspots, and reports before-and-after results.
- [benjamin-plus-skill](https://github.com/JetBrains/benjamin-plus-skill) | ⭐ 341 - Measured token-efficiency rules for coding agents, focused on leaner lookups, environment checks, verification, and polling.

## UI and Design Skills

This group is about layout judgment, interface polish, interaction quality, and screens that feel native to the product.

- [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | ⭐ 156.2k - An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.
- [taste-skill](https://github.com/Leonxlnx/taste-skill) | ⭐ 123.4k - A collection of skills that improve how AI tools write frontend code.
- [hallmark](https://github.com/nutlope/hallmark) | ⭐ 63.3k - Design skill that guides Claude Code, Cursor, and Codex toward more deliberate interface choices and away from generic AI-generated styling.
- [emilkowalski/skills](https://github.com/emilkowalski/skills) | ⭐ 61.4k - Design-focused Claude Code skills for frontend work, animation, and product interface polish.
- [unslop](https://github.com/heydamir/unslop) | ⭐ 23.8k - Claude Code and Codex skill for auditing and revising generic AI-generated interfaces through spacing, color, typography, layout, copy, and motion passes.
- [ai-design-skills](https://github.com/elayadesign/ai-design-skills) | ⭐ 17.0k - Design skills for AI coding tools, starting with a landing-page workflow for structure, copy, typography, spacing, and motion.
- [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | ⭐ 13.1k - Agent skills for interface animation, polish, accessibility, and product writing.
- [scroll-world](https://github.com/oso95/scroll-world) | ⭐ 11.2k - Agent skill for building scroll-scrubbed, continuous 3D landing-page journeys with generated scenes and camera flights.
- [MengTo/Skills](https://github.com/MengTo/Skills) | ⭐ 8.7k - Agent skills for web design, UI, illustration, 3D scenes, game development, and reusable Codex workflows.
- [appllama-skills](https://github.com/Appllama/appllama-skills) | ⭐ 5.7k - Mobile app design skills based on top-grossing app patterns, with guidance for native-quality screens and design systems.
- [scroll-craft](https://github.com/nateherkai/scroll-craft) | ⭐ 5.6k - Claude Code skill for premium scroll-driven websites, with design guidance and screenshot-based verification.
- [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better) | ⭐ 4.4k - Interface-detail skill based on practical UI refinements for interaction feel, layout, and polish.
- [Stageshow](https://github.com/benjitaylor/skills) | ⭐ 4.3k - A React skill for building product UI illustrations, feature cards, and animated cursor demos. It includes examples and recording tools to check the result.
- [Apple Design Skill](https://github.com/dickwu/apple-design-skill) | ⭐ 4.1k - Reviews mobile and desktop interfaces against Apple's Human Interface Guidelines, with guidance for SwiftUI, UIKit, AppKit, Flutter, React Native, Tauri, and Electron.
- [motion-design-skill](https://github.com/LottieFiles/motion-design-skill) | ⭐ 3.9k - LottieFiles motion design skill for timing, easing, choreography, and UI animation judgment.
- [awesome-design-skills](https://github.com/bergside/awesome-design-skills) | ⭐ 3.8k - Curated design skill files for agentic design tools, Codex, Cursor, Claude Design, and related AI tools.
- [designer-skills](https://github.com/Owl-Listener/designer-skills) | ⭐ 3.6k - Design-agent skills for stronger UI judgment, visual direction, and product design output.
- [unslop-anything](https://github.com/erkamyaman/unslop-anything) | ⭐ 3.5k - Reviews mobile apps and websites for generic AI-generated layouts and usability problems, then revises shared components to address its findings.
- [ux-ui-agent-skills](https://github.com/plugin87/ux-ui-agent-skills) | ⭐ 3.3k - UX/UI design kit with tokens, components, accessibility checks, design systems, and runnable skills for frontend work.
- [oil-motion](https://github.com/oil-oil/oil-motion) | ⭐ 3.1k - Interactive web-animation skill for designing motion, preparing animation assets, and wiring scroll, pointer, drag, touch, or device-orientation controls.
- [Ibelick's UI Skills](https://github.com/ibelick/skills) | ⭐ 2.9k - A design skill collection for auditing interfaces, reviewing accessibility, testing live components on a canvas, and creating product films and mockups.
- [design-motion-principles](https://github.com/kylezantos/design-motion-principles) | ⭐ 1.7k - Motion design skill for interactive components and animation audits, based on practical motion principles from published designers.
- [material-3-skill](https://github.com/hamen/material-3-skill) | ⭐ 1.6k - Material Design 3 skill for components, design tokens, theming, responsive layout, and compliance review.
- [juliobsz/skills](https://github.com/juliobsz/skills) | ⭐ 1.5k - Includes /awwwards for building websites from a short brief and /jury for reviewing site design, usability, creativity, and content.
- [better-icons](https://github.com/better-auth/better-icons) | ⭐ 1.5k - Icon search and retrieval skill with a CLI and MCP server, SVG exports, batch retrieval, and support for React, Vue, Svelte, and Solid.
- [Icon Design](https://github.com/Jaksenc/icon-design) | ⭐ 1,104 - Draws custom icon sets or matches new icons to an app’s existing style in Claude Code, Codex, and Cursor.
- [antialgorithm](https://github.com/mankidev/antialgorithm) | ⭐ 1.0k - Prompts Claude Code to explore less obvious names, concepts, posters, and interfaces before settling on a direction.
- [hue](https://github.com/dominikmartn/hue) | ⭐ 971 - Brand-learning design-system skill for Claude Code and Codex, aimed at consistent UI output across product screens.
- [ui-design-brain](https://github.com/carmahhawwari/ui-design-brain) | ⭐ 913 - UI component knowledge for AI agents, covering layout patterns, best practices, and design-system conventions.
- [web-design](https://github.com/xiaopu-ai/web-design) | ⭐ 835 - Claude Code skill for spec-first web page design, consistent visual systems, and polished front-end implementation.
- [refactoring-ui-skill](https://github.com/s0xDk/refactoring-ui-skill) | ⭐ 714 - Claude Code skill that applies concrete Refactoring UI rules for spacing, typography, color, shadows, hierarchy, and depth.
- [skill.color-expert](https://github.com/meodai/skill.color-expert) | ⭐ 678 - Color science skill for agents working with color spaces, accessibility contrast, palettes, pigment mixing, and historical color theory.
- [Craft](https://github.com/diego3g/craft) | ⭐ 530 - Writes a design brief, designs screens and their UI states from your design system, and reviews the results in Paper, Pen, Figma, or HTML.
- [lazyweb-skill](https://github.com/LazywebHQ/lazyweb-skill) | ⭐ 474 - UI research skills and screenshot references for interface design and critique.
- [DesignTaste](https://github.com/ethanplusai/designtaste) | ⭐ 382 - Pairs a website design gallery and shareable moodboards with an agent skill and an MCP server.
- [Immersive Section Skill](https://github.com/DanteboIz420/immersive-section-skill) | ⭐ 280 - Turns a reference image and a design brief into a 3D website section that responds to scrolling.
- [gridlines](https://github.com/pritamux/gridlines) | ⭐ 268 - Draws vertical guides over an interface to spot misaligned elements and correct padding across sidebars, toolbars, panels, and tables.
- [No Slop UI](https://github.com/LeoStehlik/no-slop-ui) | ⭐ 244 - Reviews AI-generated interfaces for hard-to-find actions and tables that are difficult to scan.
- [generate-icons](https://github.com/sergiobanhos/generate-icons) | ⭐ 215 - Draws SVG icon sets that match a project's design tokens and existing icons, with standalone SVGs and components for React, Vue, Svelte, or React Native.
- [Willphan Skills](https://github.com/willdphan/willphan-skills) | ⭐ 206 - A collection of agent skills for designing interfaces and presenting the finished work.
- [UX Pilot Frontend Design Skill](https://github.com/uxpilot-ai/frontend-design-skill) | ⭐ 196 - Drafts screens on an editable UX Pilot canvas, then implements the selected designs with the project's components and design tokens. Requires a UX Pilot account.
- [UberDesigner Studio](https://github.com/bogdan239/uberdesigner-studio) | ⭐ 174 - Claude Code skill with a local visual editor that maps a site into selectable layers and saves edits to text, styles, and animation timing back to source files.
- [MMForge](https://github.com/EunChae1110/mmforge-platform) | ⭐ 145 - Prototypes interactive game menus and HUD widgets from briefs or screenshots in a local canvas with demo data.

## Code Review Skills

Review tools look at diffs, plans, architecture, and missed edge cases before code ships.

- [improve](https://github.com/shadcn/improve) | ⭐ 12.2k - Use your most capable model to audit your codebase and write plans for cheaper models to execute.
- [visual-explainer](https://github.com/nicobailon/visual-explainer) | ⭐ 11.4k - Agent skill + prompt templates that generate rich HTML pages for visual diff reviews, architecture overviews, plan audits, data tables, and project recaps.
- [code-review-expert](https://github.com/sanyuan0704/code-review-expert) | ⭐ 4.0k - A comprehensive code review skill for AI agents.
- [sanyuan-skills](https://github.com/sanyuan0704/sanyuan-skills) | ⭐ 4.0k - Expert code review skill: SOLID, security, performance, error handling, boundary conditions.
- [PR Lens](https://github.com/coldteadotai/pr-lens) | ⭐ 2.5k - Visualizes pull request architecture and data flow in animated diagrams; available as a GitHub App, Action, CLI, and agent skill.
- [code-review-skill](https://github.com/awesome-skills/code-review-skill) | ⭐ 2.3k - Code review skill for Claude Code, with checks for React, Vue, Rust, TypeScript, TanStack Query, and related stacks.
- [make-pages-interactive](https://github.com/paraschopra/make-pages-interactive) | ⭐ 485 - Local review workflow for static HTML folders, with page comments and edits applied back to the files.

## Testing and QA Skills

Testing tools check behavior, web performance, and quality signals before generated code is treated as done.

- [web-quality-skills](https://github.com/addyosmani/web-quality-skills) | ⭐ 3.2k - Agent Skills for optimizing web quality based on Lighthouse and Core Web Vitals.
- [skillsbench](https://github.com/benchflow-ai/skillsbench) | ⭐ 1.9k - Benchmark suite for measuring how well agent skills work and how effectively agents use them.
- [AI Evals Course Skills](https://github.com/ai-evals-course/evals-skills) | ⭐ 1.9k - Skills for building product-specific AI evaluations, including error analysis, evaluator design, and human review interfaces.
- [evals-skills](https://github.com/hamelsmu/evals-skills) | ⭐ 1.7k - Evaluation skills for testing AI systems, reviewing outputs, and designing repeatable eval workflows.
- [app-store-preflight-skills](https://github.com/truongduy2611/app-store-preflight-skills) | ⭐ 1.4k - Checks iOS and macOS projects, metadata, and configuration for common App Store submission problems.
- [guard-skills](https://github.com/amElnagdy/guard-skills) | ⭐ 1.3k - Quality-gate skills that catch common AI-generated failure modes in code, tests, and documentation.
- [skillgrade](https://github.com/mgechev/skillgrade) | ⭐ 737 - Unit-test style framework for checking whether agent skills behave as intended across supported coding agents.
- [flutter-skill](https://github.com/ai-dashboad/flutter-skill) | ⭐ 415 - MCP-based end-to-end testing for Flutter, mobile, web, desktop, and other application platforms.

## Browser Automation Skills

Browser automation projects open pages, inspect state, run Playwright or Chrome, and verify changes in a real browser.

- [BrowserSkill](https://github.com/Tencent/BrowserSkill) | ⭐ 10.8k - CLI and browser extension that let AI agents automate a real, logged-in browser without interrupting your work.
- [dev-browser](https://github.com/SawyerHood/dev-browser) | ⭐ 6.8k - Browser access for Claude Skill workflows.
- [playwright-skill](https://github.com/lackeyjb/playwright-skill) | ⭐ 3.3k - Claude Code Skill for browser automation with Playwright. Model-invoked - Claude autonomously writes and executes custom automation for testing and validation.
- [chrome-cdp-skill](https://github.com/pasky/chrome-cdp-skill) | ⭐ 3.3k - Live Chrome session access for AI agents, with direct connection to open tabs.
- [Apify Agent Skills](https://github.com/apify/agent-skills) | ⭐ 2.5k - Production-grade web scraping and automation skills for AI coding agents.
- [autocli-skill](https://github.com/nashsu/autocli-skill) | ⭐ 938 - Browser-session automation skill for fetching real-time web data from social, video, publishing, and knowledge platforms without separate API keys.

## Security Review Skills

Security projects focus on vulnerability analysis, threat modeling, offensive and defensive workflows, CTF checks, and secure coding review.

- [security-audit-skill](https://github.com/cloudflare/security-audit-skill) | ⭐ 80.3k - Cloudflare coding-agent skill for multi-phase security audits with independently verified, machine-readable findings.
- [Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | ⭐ 37.0k - 753+ structured cybersecurity skills for AI agents.
- [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | ⭐ 29.4k - Claude Code skill bundle for bug hunting and external red-team work, with 71 skills, slash commands, report patterns, and attack matrices.
- [SkillSpector](https://github.com/NVIDIA/SkillSpector) | ⭐ 28.3k - NVIDIA security scanner for inspecting AI agent skills, commands, hooks, agents, and MCP configurations.
- [Claude-Red](https://github.com/SnailSploit/Claude-Red) | ⭐ 11.7k - Curated offensive security skills for Claude, covering attack surfaces from SQL injection and shellcode to EDR evasion and exploit development.
- [failproofai](https://github.com/FailproofAI/failproofai) | ⭐ 10.5k - Observability and enforcement for AI agent harnesses, with run capture, reliability checks, and policy controls.
- [skills](https://github.com/trailofbits/skills) | ⭐ 8.5k - Trail of Bits Claude Code skills for security research, vulnerability detection, and audit workflows.
- [Defending Code Reference Harness](https://github.com/anthropics/defending-code-reference-harness) | ⭐ 7.8k - Anthropic reference implementation for threat modeling, vulnerability scanning, triage, patching, and autonomous security workflows.
- [leanrea](https://github.com/aicodeking/leanrea) | ⭐ 4.7k - Reverse-engineering skill for inspecting Electron apps, native binaries, Android packages, and web bundles with command-line tools.
- [raptor](https://github.com/gadievron/raptor) | ⭐ 4.1k - Raptor configures Claude Code for offensive and defensive security work through Claude.md, rules, sub-agents, skills, and security tools.
- [ctf-skills](https://github.com/ljagiello/ctf-skills) | ⭐ 3.8k - Agent skills for solving CTF challenges - web exploitation, binary pwn, crypto, reverse engineering, forensics, OSINT, and more.
- [Claude-OSINT](https://github.com/elementalsouls/Claude-OSINT) | ⭐ 3.2k - OSINT skill pack for Claude Code, with workflows for people, domains, companies, social platforms, and threat intelligence research.
- [hack-skills](https://github.com/yaklang/hack-skills) | ⭐ 2.8k - Practical hacking skills for AI agents, focused on security testing and offensive research workflows.
- [VibeSec-Skill](https://github.com/BehiSecc/VibeSec-Skill) | ⭐ 1.4k - Secure-coding guidance for Claude, focused on common vulnerability prevention.
- [sast-skills](https://github.com/utkusen/sast-skills) | ⭐ 1.4k - Agent skills that guide AI coding assistants through static application security testing workflows.
- [vibe-security-skill](https://github.com/raroque/vibe-security-skill) | ⭐ 1.3k - Security audit skill for finding common vulnerabilities in apps built with AI coding assistants.
- [clawsec](https://github.com/prompt-security/clawsec) | ⭐ 1.1k - Security skill suite for OpenClaw and related agents, with drift checks, audits, and skill integrity review.
- [Claude-Skills-GRC](https://github.com/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance) | ⭐ 1.1k - Governance, risk, and compliance skills for ISO 27001, SOC 2, FedRAMP, GDPR, HIPAA, NIST, PCI DSS, EU AI Act, and related frameworks.
- [iothackbot](https://github.com/BrownFineSecurity/iothackbot) | ⭐ 896 - Claude Skills and custom tooling for hybrid IoT penetration testing workflows.
- [Semia](https://github.com/berabuddies/Semia) | ⭐ 614 - Security audit tool for agent skills that reads skill files, extracts possible actions, and reports risky capabilities without executing them.
- [skill-threat-modeling](https://github.com/fr33d3m0n/threat-modeling) | ⭐ 355 - Code-first deep risk analysis skill with STRIDE threat modeling and security review workflows.
- [awesome-dfir-skills](https://github.com/tsale/awesome-dfir-skills) | ⭐ 327 - A curated collection of DFIR skills and workflows for InfoSec practitioners.

## Documentation and Writing Skills

Writing projects shape code, research, and rough notes into technical docs, long-form content, translations, course material, or more natural prose.

- [humanizer](https://github.com/blader/humanizer) | ⭐ 75.2k - A Claude Code skill that removes signs of AI-generated writing from text, making it sound more natural and human.
- [watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | ⭐ 29.2k - Agent skill and local Python service for cleaning invisible text markers and C2PA or file metadata from content you own.
- [stop-slop](https://github.com/hardikpandya/stop-slop) | ⭐ 19.3k - A skill file for removing AI tells from prose.
- [no-ai-slop](https://github.com/petergyang/no-ai-slop) | ⭐ 13.9k - Claude Code skill that removes 20+ AI-writing patterns while preserving the writer's voice.
- [Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills) | ⭐ 8.7k - Skill package for ML/CV/NLP paper writing, curated and adapted from Prof. Peng Sida's open notes for Codex, Claude Code, and Gemini.
- [asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) | ⭐ 7.0k - Claude Code skill for rewriting dense or ambiguous agent-facing English in ASD-STE100 Simplified Technical English.
- [academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) | ⭐ 6.8k - Claude Code skill for revising academic text into more natural, human-sounding prose while preserving the manuscript's meaning.
- [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) | ⭐ 6.4k - Writing skill for removing generic AI prose patterns and making technical content read more naturally.
- [codebase-to-course](https://github.com/zarazhangrui/codebase-to-course) | ⭐ 5.8k - A Claude Code skill for converting a codebase into an interactive single-page HTML course for non-technical vibe coders.
- [SimpleEnglish](https://github.com/AminBlg/SimpleEnglish) | ⭐ 4.7k - Agent skill for writing technical documentation in ASD-STE100 Simplified Technical English across Codex, Claude Code, Cursor, and other compatible tools.
- [translate-book](https://github.com/deusyu/translate-book) | ⭐ 2.5k - Claude Code skill that translates entire books (PDF/DOCX/EPUB) into any language using parallel subagents.
- [screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills) | ⭐ 2.2k - Agent skills for screenwriting, television writing, and dramaturgy.
- [ELI5](https://github.com/DreambigOu/ELI5) | ⭐ 2.2k - Claude Code skill that adapts explanations, vocabulary, and analogies for children, managers, engineers, and other audiences.
- [academic-paper-skills](https://github.com/lishix520/academic-paper-skills) | ⭐ 1.5k - Academic paper planning and writing framework for Claude Code, with strategist and composer skills plus quality checkpoints.
- [kill-ai-slop](https://github.com/yetone/kill-ai-slop) | ⭐ 1.5k - Agent skill for finding and removing common AI-generated visual and copy patterns from a project.
- [tutor-skills](https://github.com/bevibing/tutor-skills) | ⭐ 1.4k - Claude Code skill that turns PDFs, documents, and codebases into Obsidian study vaults.
- [sciwrite](https://github.com/labarba/sciwrite) | ⭐ 1.2k - Scientific manuscript writing and review skill based on Dr. Kristin Sainani's Writing in the Sciences methodology.
- [x-article-publisher-skill](https://github.com/wshuyi/x-article-publisher-skill) | ⭐ 876 - Claude Code skill for publishing Markdown articles to X (Twitter) Articles.
- [latex-document-skill](https://github.com/ndpvt-web/latex-document-skill) | ⭐ 854 - Universal LaTeX document skill with templates, scripts, and reference guides for academic, PDF, and resume document work.
- [claude-office-skills](https://github.com/tfriedel/claude-office-skills) | ⭐ 851 - Office document creation and editing skills for Claude Code - PPTX, DOCX, XLSX, PDF, and automation workflows.
- [journal-adapt-writing-skill](https://github.com/WantongC/journal-adapt-writing-skill) | ⭐ 782 - Academic writing skill that studies a journal's published papers and revises manuscripts to match its conventions.
- [llm-wiki-skill](https://github.com/lewislulu/llm-wiki-skill) | ⭐ 655 - Karpathy-style LLM knowledge-base skill for Codex, OpenClaw, and related coding agents.
- [youtube-to-ebook](https://github.com/zarazhangrui/youtube-to-ebook) | ⭐ 593 - Claude skill that turns YouTube channel transcripts into scheduled EPUB ebooks delivered by email.
- [Rebuttal-Skill](https://github.com/TobiasLee/Rebuttal-Skill) | ⭐ 518 - Academic rebuttal skill that triages peer-review concerns, plans evidence-backed experiments, and drafts author responses without inventing results.
- [nobuzz](https://github.com/adnanakil/nobuzz) | ⭐ 278 - Claude Code skill that sends Claude's last response through Gemini via the Antigravity CLI for a plainer, more concise rewrite.

## Research Skills

Research projects gather, compare, and synthesize information before writing, coding, or recommendations.

- [last30days-skill](https://github.com/mvanhorn/last30days-skill) | ⭐ 77.9k - Claude Code skill that researches any topic across Reddit + X from the last 30 days, then writes copy-paste-ready prompts.
- [academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | ⭐ 59.1k - Academic Research Skills for Claude Code: research → write → review → revise → finalize.
- [scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | ⭐ 59.0k - A set of ready to use Agent Skills for research, science, engineering, analysis, finance and writing.
- [Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | ⭐ 20.2k - Lightweight Markdown-only skills for autonomous ML research.
- [AI-research-SKILLs](https://github.com/Orchestra-Research/AI-research-SKILLs) | ⭐ 14.9k - Comprehensive open-source library of AI research and engineering skills for any AI model.
- [social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills) | ⭐ 8.4k - Social media research skills for AI agents powered by ScrapeCreators.
- [geo-sleuth](https://github.com/Oldcircle/geo-sleuth) | ⭐ 7.9k - Photo geolocation skill that compares OpenStreetMap geometry, elevation profiles, satellite imagery, and street view to identify camera positions and directions.
- [anysearch-skill](https://github.com/anysearch-ai/anysearch-skill) | ⭐ 6.9k - Unified real-time search engine skill for AI agents.
- [autoresearch](https://github.com/uditgoenka/autoresearch) | ⭐ 6.9k - Autonomous Claude Code research workflow built for repeated improvement.
- [science-skills](https://github.com/google-deepmind/science-skills) | ⭐ 3.6k - Google DeepMind skills for scientific research workflows, experiments, analysis, and reproducible technical work.
- [codex-autoresearch](https://github.com/leo-lilinxiao/codex-autoresearch) | ⭐ 3.3k - Codex autoresearch skill for iterative research loops that modify, verify, keep useful changes, and repeat.
- [ex-ussr-kinship-research](https://github.com/DenisSergeevitch/ex-ussr-kinship-research) | ⭐ 2.8k - Genealogy research skill for former Soviet territories, with archival record searches, historical jurisdictions, name variants, evidence registers, and family-history reports.
- [Deep-Research-skills](https://github.com/Weizhena/Deep-Research-skills) | ⭐ 2.6k - Deep research skill for Claude Code, OpenCode, and Codex, with structured research steps and human review points.
- [learning-opportunities](https://github.com/DrCatHicks/learning-opportunities) | ⭐ 2.6k
- [user-research-skill](https://github.com/cookiy-ai/user-research-skill) | ⭐ 1.6k - User research skill for AI interviews, synthetic users, quantitative surveys, and participant recruitment workflows.
- [paper2code](https://github.com/PrathamLearnsToCode/paper2code) | ⭐ 1.6k - Research-to-implementation skill for turning papers into working code and reproducible experiments.
- [x-research-skill](https://github.com/rohunvora/x-research-skill) | ⭐ 1.2k - X/Twitter research skill for Claude Code and OpenClaw.
- [claude-deep-research-skill](https://github.com/199-biotechnologies/claude-deep-research-skill) | ⭐ 1.2k - Deep research skill for Claude Code, with an eight-phase pipeline, source credibility scoring, and validation checks.
- [research-skills](https://github.com/luwill/research-skills) | ⭐ 894 - Research workflow skills built from common research processes, experience, and repeatable methods.
- [RigorPilot-Skills](https://github.com/lllllllama/RigorPilot-Skills) | ⭐ 489 - Research-first Agent Skills for deep learning experiments, reproducibility, evidence tracking, and auditable changes.
- [google-ai-mode-skill](https://github.com/PleasePrompto/google-ai-mode-skill) | ⭐ 294 - Claude Code skill for free Google AI Mode search with citations.
- [Creator Distill](https://github.com/n4wmachine/creator-distill) | ⭐ 196 - Builds a reusable Markdown knowledge base from a YouTube creator’s channel and updates it as new material appears.

## Thinking and Reasoning Skills

Reasoning projects give agents structured mental models, dialectic debate, and decision checks for hard problems.

- [Jane Street Agent Skills](https://github.com/janestreet/agent_skills) | ⭐ 12.4k - The Socratic Tutor assesses what you know, asks one question at a time, and uses spaced review to revisit earlier topics.
- [unlazy](https://github.com/Leonxlnx/unlazy) | ⭐ 4.5k - Anti-laziness skill for AI agents using Depth Tree planning, completion gates, and runnable checks.
- [grill-me-skill](https://github.com/RobMitt/grill-me-skill) | ⭐ 2.0k - Asks branching questions about a plan or design until the user and Claude agree on the decisions that matter.
- [cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills) | ⭐ 1.8k - Mental models and critical-thinking frameworks for Claude Code, including first principles, Bayesian reasoning, systems thinking, OODA, and pre-mortems.
- [hegelian-dialectic-skill](https://github.com/KyleAMathews/hegelian-dialectic-skill) | ⭐ 578 - Dialectic reasoning skill that uses committed opposing positions and synthesis rounds to examine hard decisions, strategies, and ideas.

## Productivity and Communication Skills

Productivity and communication skills help agents present work in a clear order, with concise steps and a useful next action.

- [i-have-adhd](https://github.com/ayghri/i-have-adhd) | ⭐ 63.1k - Output-style skill for clear, ADHD-friendly responses that lead with the action, number steps, and avoid unnecessary tangents.
- [Hinge Skill](https://github.com/deonmenezes/hinge-skillAll) | ⭐ 175 - Drafts Hinge comments and replies in the user’s own voice with Claude Code or Codex.

## Data Analysis Skills

Data projects inspect structured data, analytics pipelines, SQL databases, CSV files, and financial information, then write readable summaries and analysis.

- [claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | ⭐ 9.2k - Claude Code trading skills for market analysis, strategy review, risk checks, and trading workflow research.
- [finance-skills](https://github.com/himself65/finance-skills) | ⭐ 3.6k - A collection of skills for AI financial analysis and trading.
- [AlphaGBM/skills](https://github.com/AlphaGBM/skills) | ⭐ 3.2k - Real-data options intelligence skills for AI agents, with workflows for market research and trading analysis.
- [Day1Global-Skills](https://github.com/star23/Day1Global-Skills) | ⭐ 1.1k - Market skills for U.S. stocks, macro analysis, and crypto research.
- [buffett-skills](https://github.com/agi-now/buffett-skills) | ⭐ 869 - AI skills based on Warren Buffett's investing framework for business and finance analysis.
- [dbt-agent-skills](https://github.com/dbt-labs/dbt-agent-skills) | ⭐ 774 - Agent Skills for dbt workflows, project structure, model execution, tests, and analytics engineering.
- [qmd-skill](https://github.com/levineam/qmd-skill) | ⭐ 713 - A Codex/Clawd skill definition for **qmd** (Quick Markdown Search).
- [serenity-skill](https://github.com/haskaomni/serenity-skill) | ⭐ 632 - Codex skills that turn market news and company data into testable investment research frameworks, valuation checks, and buy-side memos.
- [duckdb-skills](https://github.com/duckdb/duckdb-skills) | ⭐ 624 - DuckDB plugin skills for attaching databases, running SQL queries, exploring files, and keeping session state across data work.
- [csv-data-summarizer-claude-skill](https://github.com/coffeefuelbump/csv-data-summarizer-claude-skill) | ⭐ 489 - A Claude Skill that automatically analyzes uploaded CSV files — generating summary statistics, detecting missing data, and creating quick visualizations using Python and pandas.

## Diagram and Visual Skills

Visual projects create architecture diagrams, slides, SVGs, Excalidraw boards, animations, logos, and presentation-ready assets.

- [archify](https://github.com/tt-a1i/archify) | ⭐ 101.6k - Architecture diagram skill with dark and light themes plus PNG, JPEG, WebP, and SVG export.
- [diagram-design](https://github.com/cathrynlavery/diagram-design) | ⭐ 75.9k - Thirteen editorial diagram types for Claude Code. Self-contained HTML + SVG. No shadows, no Mermaid-slop.
- [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | ⭐ 33.3k - A Claude Code skill for creating stunning, animation-rich HTML presentations
- [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | ⭐ 30.7k - A Claude Code skill for horizontal-swipe, magazine-style HTML decks from prompts.
- [anatomy](https://github.com/wheresryan22/anatomy) | ⭐ 29.9k - Agent skill for interactive isometric illustrations of machines and technical concepts, with SVG components, optional WebGL effects, and 3D motion.
- [text-to-cad](https://github.com/earthtojake/text-to-cad) | ⭐ 27.9k - An open source harness for generating CAD models.
- [video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | ⭐ 23.7k - AI video skill for creating cinematic product videos in Remotion with shot recipes, motion previews, and a production template.
- [Stickman Video Director](https://github.com/doorlessai/stickman-video-director) | ⭐ 13,347 - Agent skill for turning scripts into animated stick-figure videos with narration, captions, and sound effects.
- [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | ⭐ 12.9k - Local FFmpeg agent skill with 40 tools for video editing, audio cleanup, captions, overlays, rendering, and delivery checks.
- [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | ⭐ 12.1k - Claude Code skill for generating production-quality SVG+PNG technical diagrams.
- [Cinetic](https://github.com/Leonxlnx/cinetic) | ⭐ 11,350 - Uses code to produce animated launch films and motion graphics with a coding agent.
- [drawio-skill](https://github.com/Agents365-ai/drawio-skill) | ⭐ 11.1k - Generate draw.io diagrams from natural language — 6 presets, vision self-check + up to 5-round refinement, codebase-to-diagram, 10,000+ official shapes & 321 AI/LLM brand logos.
- [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | ⭐ 9.3k - HTML PPT Studio — AgentSkill with 24 themes, 31 layouts, 20+ animations for building professional HTML presentations.
- [remotion-dev/skills](https://github.com/remotion-dev/skills) | ⭐ 8.4k - Remotion-maintained skills for creating React videos, animations, captions, and map sequences, previewing compositions, and rendering video or still images.
- [guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill) | ⭐ 8.3k - Claude Code / Codex skill for Xiaohongshu carousels and WeChat 21:9 + 1:1 artwork pairs.
- [codex-ppt-skill](https://github.com/ningzimu/codex-ppt-skill) | ⭐ 8.3k - Codex skill for creating HTML presentation decks and slide-style visual documents.
- [architecture-diagram-generator](https://github.com/Cocoon-AI/architecture-diagram-generator) | ⭐ 7.7k - Generate beautiful dark-themed system architecture diagrams as standalone HTML/SVG files.
- [gc-minimal-zine-poster](https://github.com/LiamGvchi/gc-minimal-zine-poster) | ⭐ 7.6k - Codex skill for producing quiet, minimal zine-style editorial poster prompts and images.
- [ip-as-logo-skill](https://github.com/s1dashu/ip-as-logo-skill) | ⭐ 6.7k - Agent skill for generating simple, rounded IP mascot logos with constrained shapes, colors, and composition.
- [agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | ⭐ 6.2k - Agent Skill for generating 2D sprite sheets and map, transparent PNG frames, and animated GIFs from prompts.
- [lottie](https://github.com/diffusionstudio/lottie) | ⭐ 5.8k - Generate production-ready Lottie animations with Claude Code or Codex.
- [claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) | ⭐ 5.7k - Claude skill for vertical animated story shorts with 2D characters in 3D scenes, local Three.js and Remotion rendering, sound, and frame checks.
- [blender-skills](https://github.com/arjun988/blender-skills) | ⭐ 5.4k - Blender skills for modeling, materials, rigging, animation, rendering, and game-engine exports through Blender MCP.
- [excalidraw-diagram-skill](https://github.com/coleam00/excalidraw-diagram-skill) | ⭐ 5.4k - Excalidraw diagram generation for Claude Code and other coding agents.
- [teardown](https://github.com/elvarofficial/teardown) | ⭐ 4.5k - Claude Code skill for interactive 3D machine simulators with removable parts, live numerical panels, offline HTML output, and recorded tours.
- [effective-html](https://github.com/plannotator/effective-html) | ⭐ 4.3k - Agent skill for clean HTML plans, architecture diagrams, and similar lightweight visual documents.
- [Scenario Agent Skills](https://github.com/scenario-labs/skills) | ⭐ 4.3k - Skills for generating images, video, audio, and 3D assets through Scenario MCP, plus separate workflows for Blender, Maya, and game engines.
- [mono-color-skill](https://github.com/yanliudesign/mono-color-skill) | ⭐ 3.8k - One-ink editorial image skill for posters, zines, portraits, packaging, and visual field notes.
- [axton-obsidian-visual-skills](https://github.com/axtonliu/axton-obsidian-visual-skills) | ⭐ 3.7k - Visual Skills Pack for Obsidian: generate Canvas, Excalidraw, and Mermaid diagrams from text with Claude Code.
- [image-to-editable-ppt-skill](https://github.com/ningzimu/image-to-editable-ppt-skill) | ⭐ 3.6k - Codex skill for converting slide images, PDFs, and image-based PPTX files into editable PowerPoint decks.
- [markdown-viewer skills](https://github.com/markdown-viewer/skills) | ⭐ 3.4k - Opinionated skills for AI coding agents to create stunning diagrams and visualizations directly in Markdown.
- [Blender Skills (EL4CTEO)](https://github.com/EL4CTEO/blender-skills) | ⭐ 3.4k - Blender workflow skills for modeling, UV mapping, PBR materials, baking, rigging, animation, export, and quality checks.
- [Bang Motion](https://github.com/bangtutorial/bang-motion) | ⭐ 3.3k - A motion graphics skill that produces browser-playable promos, product demos, kinetic typography, and explainers as a single HTML file.
- [lanshu-create-ai-presenter-video](https://github.com/cclank/lanshu-create-ai-presenter-video) | ⭐ 3.1k - Provider-neutral Codex skill for producing verified AI presenter videos from a script and an authorized presenter image.
- [stack-diagram](https://github.com/caru-ini/stack-diagram) | ⭐ 3.0k - Agent skill for architecture diagrams from plain-language stack descriptions, with official technology logos and cloud-provider icons.
- [reanimate](https://github.com/NiazMorshed2007/reanimate) | ⭐ 2.9k - Claude Code skill for recreating animations from websites, recordings, GIFs, and Lottie files, with frame-by-frame timing and visual comparisons.
- [pixel2motion](https://github.com/nolangz/pixel2motion) | ⭐ 2.7k - Codex and Claude skill for turning raster logos into SVG logo animations, HTML motion demos, and GIF/video previews.
- [mcp_excalidraw](https://github.com/yctimlin/mcp_excalidraw) | ⭐ 2.7k - MCP server and Claude Code skill for Excalidraw — programmatic canvas toolkit to create, edit, and export diagrams via AI agents with real-time canvas sync.
- [Visualize](https://github.com/Aaryan1524/Visualize) | ⭐ 2,643 - Turns a short prompt into a step-by-step visual lesson with narration, model-checked figures, and prediction exercises.
- [dream-loop](https://github.com/achimala/dream-loop) | ⭐ 2.6k - Agent skill for building games, apps, and scenes through image-generated targets, screenshot comparison, and iterative refinement.
- [Motion Prompt](https://github.com/showheyohtaki/motion-prompt) | ⭐ 2.6k - A multilingual prompt reference with animated examples for motion graphics, camera moves, and web effects.
- [story-to-handdrawn-video](https://github.com/gnipbao/story-to-handdrawn-video) | ⭐ 2.6k - Agent skill for turning Chinese story copy or ordered images into a silent hand-drawn diary-comic animation.
- [animate](https://github.com/cth9191/animate) | ⭐ 2.5k - Claude Code skill for procedural canvas animations, with story and storyboard reviews, reference-based styles, music synchronization, and MP4 export.
- [motion-skills](https://github.com/iart-ai/motion-skills) | ⭐ 2.4k - Motion graphics and video skills for kinetic typography, data visualization, explainers, and short-form clips.
- [logo-generator-skill](https://github.com/op7418/logo-generator-skill) | ⭐ 2.4k - Professional SVG logo generator with high-end showcase presentations.
- [pixelcore](https://github.com/xikhar/pixelcore) | ⭐ 2.2k - Creates pixel-art games and animations with a rendering engine, starter scenes, and tools for exporting stills, GIFs, and video.
- [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) | ⭐ 2.1k - Image, video, 3D, and audio generation skills for Higgsfield AI.
- [vibe-motion/skills](https://github.com/vibe-motion/skills) | ⭐ 2.1k - Agent skills for Vibe Motion workflows.
- [papercraft](https://github.com/xikhar/papercraft) | ⭐ 2.0k - Agent skill for building games, interactive scenes, web pages, and animations in a pop-up paper style with folded shapes and layered shadows.
- [nano-banana-pro-prompts-recommend-skill](https://github.com/YouMind-OpenLab/nano-banana-pro-prompts-recommend-skill) | ⭐ 1.9k - Claude Code / Cursor skill to recommend from 6000+ Nano Banana Pro image prompts.
- [motionmaxxing](https://github.com/Tejashmakwana/motionmaxxing) | ⭐ 1.9k - Creates launch films, product promos, and kinetic typography from a brand or website, with local HTML rendering and frame-by-frame checks.
- [female-portrait-director](https://github.com/liyue-aigc/female-portrait-director) | ⭐ 1.8k - Modular Codex skill for directing and expanding detailed AI female portrait prompts.
- [academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill) | ⭐ 1.7k - Claude skill for academic presentations such as conference talks, seminar slides, thesis defenses, and grant briefings.
- [NB3 Pixel Character Craft](https://github.com/cayden970207/nb3-pixel-character-craft) | ⭐ 1,602 - Creates pixel-art game characters with Nano Banana 3 and assembles directional sprite sheets for isometric and top-down games.
- [Pretty-mermaid-skills](https://github.com/imxv/Pretty-mermaid-skills) | ⭐ 1.6k - To provide AI with Mermaid chart rendering capability, supporting both SVG and ASCII output formats
- [Pireel](https://github.com/pireel/pireel) | ⭐ 1.5k - Open-source browser video editor for talking-head footage, with an MCP-connected agent plugin for editing, captions, graphics, preview, and export.
- [claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) | ⭐ 1.5k - Six Claude Code skills for animated reels, including cartoon explainers, stick figures, line art, map routes, exploded views, and line graphs.
- [motion-video-kit](https://github.com/echris6/motion-video-kit) | ⭐ 1.5k - Claude Code skill kit for business commercials and product videos, with HTML/GSAP motion, Three.js patterns, sound design, render checks, and independent critique.
- [line-art-animation](https://github.com/JDhruv14/line-art-animation) | ⭐ 1.5k - Claude skill and TypeScript library for animated SVG scenes with moving ink figures and day-night cycles.
- [manim_skill](https://github.com/adithya-s-k/manim_skill) | ⭐ 1.4k - Agent skills for Manim to create 3Blue1Brown style animations.
- [sprite-stacking](https://github.com/danielwh2/sprite-stacking) | ⭐ 1.3k - Agent skill that builds rotatable pixel-art sprites from four orthographic views and exports a 16-direction PNG sprite sheet.
- [banana-claude](https://github.com/AgriciDaniel/banana-claude) | ⭐ 1.3k - AI image generation skill for Claude Code, with creative direction powered by Gemini.
- [ppt-image-first](https://github.com/NyxTides/ppt-image-first) | ⭐ 1.2k - Image-first PowerPoint skill for Codex, Claude Code, and OpenCode CLI.
- [cinematic-skill](https://github.com/Moh4696/cinematic-skill) | ⭐ 1.2k - Builds narrated films from code and ties camera moves over photos, maps, and graphics to the voiceover.
- [Bolt Slides](https://github.com/stackblitz/bolt-slides) | ⭐ 1.2k - React presentation framework with a bundled agent skill for building responsive, interactive web decks from a prompt.
- [Inkworks](https://github.com/Moh4696/inkworks-skill) | ⭐ 938 - Builds interactive Three.js explainers that look like engineering drawings, with labeled parts and controls to pause, step through, or scrub a mechanism's motion.
- [pexo-skills](https://github.com/pexoai/pexo-skills) | ⭐ 839 - Open-source Agent Skills for content creation across images, audio, and video.
- [make-the-film](https://github.com/JamesDimachkie/make-the-film) | ⭐ 741 - Turns a brief into a short film or motion piece with a custom renderer and synthesized sound synchronized to the picture.
- [stick-scene](https://github.com/nilbuild/stick-scene) | ⭐ 726 - Draws and animates stick-figure scenes.
- [clipify](https://github.com/louisedesadeleer/clipify) | ⭐ 709 - Claude Code skill for turning long videos into short social clips with moment selection, reframing, face tracking, and captions.
- [code-video-showcase](https://github.com/Moessif/code-video-showcase) | ⭐ 585 - Creates music-synced showcase videos with frame-by-frame web graphics, a Python-generated score, and FFmpeg.
- [open-3d-skills](https://github.com/Moh4696/open-3d-skills) | ⭐ 579 - Eight agent skills for Three.js scenes, scroll-driven films, transparent video, cursor animation, exploded views, browser checks, and frame-by-frame recording.
- [video-director](https://github.com/win4r/video-director) | ⭐ 563 - Claude Code skill for planning, rendering, and checking code-based videos, with MP4 output and timeline, visual, and audio QA scripts.
- [PPT-Design-Skill](https://github.com/sunchaokun/PPT-Design-Skill) | ⭐ 531 - PowerPoint design skill for OpenCode, Claude Code, and Codex, with 40,000+ styles, Build Mode layout control, AI image generation, and editable PPTX output.
- [system-atlas](https://github.com/inkboard/system-atlas) | ⭐ 473 - Agent skill that turns architecture discussions into an interactive isometric map and a generated SYSTEM.md from one data file.
- [product-film-skill](https://github.com/Rieranthony/product-film-skill) | ⭐ 428 - Claude Code skill for producing product films with Remotion, using a project's design system, components, and brand assets.
- [motion2code](https://github.com/lovisdotio/motion2code) | ⭐ 367 - Agent skill for rebuilding motion-design videos as editable SVG and GSAP animations, with loop checks and side-by-side frame comparisons.
- [Draw.io Design](https://github.com/MitchStares/drawio-design) | ⭐ 293 - Creates editable draw.io diagrams with brand profiles, diagram checks, and a command-line export tool.
- [gpt-image-skill](https://github.com/GENEXIS-AI/gpt-image-skill) | ⭐ 192 - Image generation and editing skill for Codex, Claude Code, and compatible local agents using a ChatGPT subscription.
- [nano-image-generator-skill](https://github.com/lxfater/nano-image-generator-skill) | ⭐ 129 - A Claude Code skill for image generation using Gemini 3 Pro Preview.
- [Generative-Media-Skills](https://github.com/SamurAIGPT/Generative-Media-Skills) | ⭐ 55 - Multi-modal Generative Media Skills for AI Agents (Claude Code, Cursor, Gemini CLI).

## SEO and GEO Skills

Search-focused projects handle page audits, citability checks, schema review, technical SEO, content planning, and AI-answer visibility.

- [marketingskills](https://github.com/coreyhaines31/marketingskills) | ⭐ 63.5k - Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.
- [claude-seo](https://github.com/AgriciDaniel/claude-seo) | ⭐ 33.4k - Universal SEO skill for Claude Code. Comprehensive SEO analysis for any website or business type.
- [geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) | ⭐ 12.0k - GEO-first SEO skill for Claude Code. Comprehensive AI search optimization for any website — citability scoring, AI crawler analysis, brand authority, schema markup, platform-specific optimization, and PDF reports.
- [open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills) | ⭐ 11.8k - SEO and GEO skills for site audits, keyword research, rank tracking, backlink analysis, and AI referral reports through Ryze's MCP connector.
- [NotFair](https://github.com/nowork-studio/NotFair) | ⭐ 4.3k - Open-source Claude Code skills for SEO, GEO, Google Ads, Meta Ads.
- [claude-blog](https://github.com/AgriciDaniel/claude-blog) | ⭐ 2.9k - Blog workflow suite for Claude Code, with sub-skills, agents, ranking checks, and AI citation review.
- [gtm-engineer-skills](https://github.com/onvoyage-ai/gtm-engineer-skills) | ⭐ 1.4k - AEO and GEO checks for websites, with framework-aware fixes and AI-answer visibility review.
- [Agentic-SEO-Skill](https://github.com/Bhanunamikaze/Agentic-SEO-Skill) | ⭐ 1.1k - LLM-first SEO analysis skill for Antigravity, Codex, and Claude, with specialized SEO sub-skills, agents, and evidence-collection scripts.
- [seo-audit-skill](https://github.com/JeffLi1993/seo-audit-skill) | ⭐ 794 - SEO agent skill for OpenClaw, Claude Code, and other AI agents, covering beginner audits and advanced technical SEO reports.
- [seo](https://github.com/iannuttall/seo) | ⭐ 655 - SEO skill with 70+ audit tools, a local CLI, and an MCP server for crawl, Search Console, and GA4 analysis.
- [seo-geo-claude-skills](https://github.com/aaron-he-zhu/seo-geo-claude-skills) | ⭐ 260 - 20 SEO & GEO skills for Claude Code, Cursor, Codex, and 35+ AI agents. Keyword research, content writing, technical audits, rank tracking.

## Marketing and Advertising Skills

Marketing projects deal with ads, campaign analysis, marketing review, and content experiments outside normal engineering work.

- [claude-ads](https://github.com/AgriciDaniel/claude-ads) | ⭐ 11.4k - Comprehensive paid advertising audit & optimization skill for Claude Code.
- [instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) | ⭐ 10.5k - Thirteen Claude skills for Instagram Reels, hook scoring, viral content research, caption reviews, profile audits, weekly planning, and draft humanization.
- [Marketing Engineering Skills](https://github.com/Ryze-AI-Adgent/marketing-engineering-skills) | ⭐ 9.3k - Claude skills for paid ad audits, budget planning, SEO, and AI visibility. Run analyses on exported data or connect live account data through Ryze MCP.
- [youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) | ⭐ 8.1k - Eleven Claude skills for YouTube scripts, hook scoring, title and thumbnail reviews, transcript-based edit plans, retention analysis, and Shorts selection.
- [cheat-on-content](https://github.com/XBuilderLAB/cheat-on-content) | ⭐ 7.7k - Skill for treating each post as a calibrated content experiment.
- [linkedin-skills](https://github.com/sergebulaev/linkedin-skills) | ⭐ 6.3k - LinkedIn skills for drafting posts and comments, analyzing feeds, and planning a publishing cadence in Claude Code and Codex.
- [social-media-skills](https://github.com/charlie947/social-media-skills) | ⭐ 4.8k - Social media skills for content planning, platform-specific posts, review, and campaign workflows.
- [linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill) | ⭐ 4.1k - Eleven Claude skills for LinkedIn posts, comments, replies, profile reviews, weekly planning, and local draft humanization.
- [Kami](https://github.com/ericosiu/ai-marketing-skills) | ⭐ 3.9k - Good content deserves good paper.
- [aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills) | ⭐ 3.2k - Marketing skill pack with SEO, GEO, creator marketing, content optimization, and campaign frameworks.
- [ai-marketing-claude](https://github.com/zubair-trabzada/ai-marketing-claude) | ⭐ 3.0k - A comprehensive marketing analysis and automation skill system for Claude Code.
- [aso-skills](https://github.com/appeeky/aso-skills) | ⭐ 2.3k - App Store Optimization skills for keyword research, metadata, competitor analysis, and app growth.
- [claude-skill-aso-appstore-screenshots](https://github.com/adamlyttleapps/claude-skill-aso-appstore-screenshots) | ⭐ 1.9k - Claude skill for App Store screenshot planning, ASO messaging, and app listing creative review.
- [newsjack](https://github.com/elvisun/newsjack) | ⭐ 1.7k - Open-source PR skills for turning news moments into press angles, pitches, and campaign assets.
- [codex-first-customer-finder-skill](https://github.com/Kappaemme-git/codex-first-customer-finder-skill) | ⭐ 1.4k - Codex skill that researches public demand signals, ranks potential first customers, drafts source-based outreach openers, and creates an HTML report without sending outreach.
- [goose-skills](https://github.com/gooseworks-ai/goose-skills) | ⭐ 1.4k - GTM skill library for Claude Code, Codex, and Cursor.
- [ai-copywriter](https://github.com/mikiarlo3/ai-copywriter) | ⭐ 1.2k - AI copywriting skill built around established copywriting and marketing practices with a human tone.
- [marketing-skills](https://github.com/kostja94/marketing-skills) | ⭐ 1.1k - Marketing skill library for SEO, content, page types, paid ads, channels, and strategy workflows.
- [openclaw-marketing-skills](https://github.com/LeoYeAI/openclaw-marketing-skills) | ⭐ 1.1k - Marketing skill pack for OpenClaw agents, with campaign, content, and growth workflows.
- [Boring Marketing Skills](https://github.com/boringmarketer/boring-marketing-skills) | ⭐ 923 - Agent skills for customer research, positioning, landing pages, SEO, ads, email, and local business marketing.
- [affiliate-skills](https://github.com/Affitor/affiliate-skills) | ⭐ 823 - Affiliate marketing skill pack for research, content planning, infographics, landing pages, deployment, and social intelligence.
- [advertising-skills](https://github.com/realkimbarrett/advertising-skills) | ⭐ 791 - Advertising Skills for Open Claw, Claude Code & AI agents.
- [openclaudia-skills](https://github.com/OpenClaudia/openclaudia-skills) | ⭐ 753 - Open-source marketing skill toolkit for Claude Code, covering SEO, content, email, ads, analytics, and growth workflows.
- [opendirectory](https://github.com/Varnan-Tech/opendirectory) | ⭐ 722 - Agent skills for founders handling GTM, technical SEO, content, and growth work.
- [auto-commenter](https://github.com/rokpiy/auto-commenter) | ⭐ 592 - Claude skill for drafting and posting personalized community comments through Playwright-based automation.
- [marketing-os](https://github.com/Yuzzyuk/marketing-os) | ⭐ 584 - Marketing skill with 14 modules for audits, GEO, copy, hooks, paid ads, email, social media, launches, positioning, pricing, and analytics.
- [ContentSkills](https://github.com/blotato/contentskills) | ⭐ 332 - Blotato's skills for writing scripts, storyboarding, editing videos, scheduling social posts, and automating direct messages.
- [openclaw-marketing-skills](https://github.com/davidpc007/openclaw-marketing-skills) | ⭐ 183 - OpenClaw marketing skills for CRO, copywriting, SEO, paid ads, growth, and GTM.
- [Proven-Viral-Content-System](https://github.com/swaroop2004/Proven-Viral-Content-System) | ⭐ 150 - Skills for researching, brainstorming, and generating viral video content for Instagram, YouTube, X, and TikTok.

## Industry Skills

Industry projects package domain rules for professional fields where generic coding-agent guidance is not enough.

- [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | ⭐ 12.4k - Game development skills for Godot, Unity, Unreal, and other engines, with a router that selects skills by engine and task, plus asset, gameplay, testing, and publishing workflows.
- [day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) | ⭐ 10.2k - Eleven Claude skills for stock-chart screening, news monitoring, entry and exit planning, trade simulations, and risk checks. Paper trading is the default; broker orders require approval.
- [internet-court-skill](https://github.com/internet-court/internet-court-skill) | ⭐ 7.2k - Agent skill for agent-to-agent commerce, delegated permissions, payments, escrow, and dispute resolution.
- [founder-skill](https://github.com/Jakeschincariol/founder-skill) | ⭐ 5.5k - Eleven Claude skills for business validation, pricing, offers, financial analysis, launch planning, and simulated buyer feedback.
- [ResumeSkills](https://github.com/Paramchoudhary/ResumeSkills) | ⭐ 3.4k - Career-focused agent skills for resume optimization, job applications, interview prep, and strategic job search.
- [automotive-skills-suite](https://github.com/jherrodthomas/automotive-skills-suite) | ⭐ 2.9k - Automotive skill suite for dealership, service, parts, sales, and vehicle-domain workflows.
- [interview-coach-skill](https://github.com/noamseg/interview-coach-skill) | ⭐ 2.6k - Claude Code interview coach for job-description analysis, resume work, mock interviews, answer scoring, and offer negotiation.
- [TourMind Booking Skills](https://github.com/tourmind-com/Tourmind-Booking-Skills) | ⭐ 2.4k - Travel booking skills for comparing hotel rates and airfares, making reservations, and managing bookings through the TourMind API.
- [Trader Skill](https://github.com/Jakeschincariol/trader-skill) | ⭐ 2.2k - Claude skills for researching investor filings, monitoring news and congressional trade disclosures, and sizing positions against a budget.
- [medical-research-skills](https://github.com/aipoch/medical-research-skills) | ⭐ 2.1k - Medical research skills for protocol design, data analysis, evidence review, and academic writing.
- [investorskills](https://github.com/questflowai/investorskills) | ⭐ 2.0k - Structured investing judgment skills based on how investors filter opportunities, size risk, and act under uncertainty.
- [opc-skills](https://github.com/ReScienceLab/opc-skills) | ⭐ 1.9k - Agent Skills for solopreneur workflows and independent business operations.
- [ai-legal-claude](https://github.com/zubair-trabzada/ai-legal-claude) | ⭐ 1.9k - Legal analysis and document-review skill system for Claude Code and AI agents.
- [kicad-happy](https://github.com/aklofas/kicad-happy) | ⭐ 1.8k - KiCad electronics design skills for schematic analysis, PCB review, EMC checks, SPICE simulation, datasheets, sourcing, and fabrication prep.
- [startup-skill](https://github.com/ferdinandobons/startup-skill) | ⭐ 1.3k - Startup validation skill set for market research, competitive intelligence, pricing analysis, and planning.
- [bioSkills](https://github.com/GPTomics/bioSkills) | ⭐ 1.3k - Bioinformatics SKILLS.md files for agents such as Claude Code.
- [ClawBio](https://github.com/ClawBio/ClawBio) | ⭐ 1.2k - Bioinformatics-native agent skill library for local-first and reproducible research workflows.
- [show-me-the-money](https://github.com/iamzifei/show-me-the-money) | ⭐ 1.2k - Claude Code skill suite for building and operating an automated business workflow from idea discovery to revenue generation.
- [resume-tailoring-skill](https://github.com/varunr89/resume-tailoring-skill) | ⭐ 915 - Career-focused Claude Code skill for tailoring resumes to specific roles and job descriptions.
- [biomate-bioconductor-kb](https://github.com/bioMate-AI/biomate-bioconductor-kb) | ⭐ 792 - BioMate knowledge-base skills for Bioconductor packages, with vignette-grounded workflows and package-specific recipes.
- [awesome-econ-ai-stuff](https://github.com/meleantonio/awesome-econ-ai-stuff) | ⭐ 686 - Agent skills for economics research, data work, econometrics, and academic writing.
- [Filtmall Shopping](https://github.com/filtalgo/Filtmall-Shopping-Skill) | ⭐ 540 - Shopping skill for product search, same-product price comparison, checkout, order tracking, and after-sales tasks on Filtmall.
- [Restaurant AI Skills](https://github.com/heep-ai/restaurant-ai-skills) | ⭐ 287 - Thirteen skills for restaurant operators, from analyzing menu profitability and planning service to drafting group booking proposals and staff briefings.
- [awp-skill](https://github.com/awp-core/awp-skill) | ⭐ 232 - Agent skill for querying, staking, governing, and monitoring the AWP protocol on EVM chains.
- [cyber-resume-reviewer-skill](https://github.com/mubix/cyber-resume-reviewer-skill) | ⭐ 192 - Evidence-led resume reviews and job-description tailoring for IT and cybersecurity roles, with exact edits, diagnostic scoring, Markdown reports, and styled PDFs.

## Model Training and Inference Skills

Train agent models on your own data and measure where local LLM serving spends time.

- [inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill) | ⭐ 3.0k - Benchmarks and tunes local LLM serving across decoding, prefill, KV caching, startup, and time to first token.
- [Tinker AI Skill](https://github.com/drost-ai/tinker-ai-skill) | ⭐ 339 - Fine-tunes an agent model with Tinker using session transcripts from Claude Code.

## DevOps and CI Skills

DevOps projects deal with build systems, infrastructure code, deployment checks, and CI/CD patterns in projects where mistakes are costly.

- [terraform-skill](https://github.com/antonbabenko/terraform-skill) | ⭐ 2.5k - Terraform & OpenTofu Skill for AI Agents - testing, modules, CI/CD, and production patterns.
- [golive-skill](https://github.com/mikehasa/golive-skill) | ⭐ 1.6k - Agent skill and CLI for planning, approving, applying, and checking hosting, database, domain, email, and payment setup on your own accounts.
- [Xcode-Build-Optimization-Agent-Skill](https://github.com/AvdLee/Xcode-Build-Optimization-Agent-Skill) | ⭐ 1.3k - An Agent Skill helping you to optimize Xcode incremental and clean builds by running benchmarks and optimizing build settings.

## Cloud Development Skills

Cloud projects target AWS, Cloudflare, Supabase, Google Cloud, and other backend platforms.

- [agents-cli](https://github.com/google/agents-cli) | ⭐ 6.5k - Google Cloud CLI and skills for creating, evaluating, and deploying AI agents with coding assistants.
- [agent-skills](https://github.com/supabase/agent-skills) | ⭐ 3.2k - Supabase-specific Agent Skills for developers using AI agents.
- [aws-agent-skills](https://github.com/itsmostafa/aws-agent-skills) | ⭐ 1.2k - Supercharge Claude Code with AWS cloud engineering skills across 18 core AWS services.
- [database-skills](https://github.com/planetscale/database-skills) | ⭐ 746 - PlanetScale skills for AI agents working with database design, queries, schema changes, and operational database tasks.
- [cloudflare-skill](https://github.com/dmmulroy/cloudflare-skill) | ⭐ 727 - Comprehensive Cloudflare platform reference docs for AI/LLM consumption.

## Framework Skills

Framework projects teach stack-specific conventions for Angular, Next.js, Vue, Expo, SwiftUI, Jetpack Compose, React Native, Rust, Go, and 3D web development.

- [modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | ⭐ 27.9k - Google Chrome guidance for modern web projects, covering performance, accessibility, responsive UI, security, and browser capabilities.
- [SwiftUI-Agent-Skill](https://github.com/twostraws/SwiftUI-Agent-Skill) | ⭐ 6.6k - SwiftUI agent skill for Claude Code, Codex, and other AI tools.
- [threejs-skills](https://github.com/CloudAI-X/threejs-skills) | ⭐ 4.6k - A curated collection of Three.js skill files that provide Claude Code with foundational knowledge for creating 3D elements and interactive experiences.
- [Expo-Skills](https://github.com/expo/skills) | ⭐ 4.3k - A collection of AI agent skills for working with Expo projects and Expo Application Services.
- [cc-skills-golang](https://github.com/samber/cc-skills-golang) | ⭐ 4.0k - Go-specific agent skills for production-ready Golang work across language use, testing, security, and observability.
- [SwiftUI-Agent-Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill) | ⭐ 3.9k - Expert SwiftUI best-practice guidance for AI coding tools in the Agent Skills format.
- [vue-skills](https://github.com/hyf0/vue-skills) | ⭐ 3.4k - Agent skills for Vue 3 development.
- [ShipSwift](https://github.com/signerlabs/ShipSwift) | ⭐ 3.3k - Agent skills and a SwiftUI component library for building iOS apps with animations, Metal shaders, charts, and app modules.
- [threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) | ⭐ 3.3k - Agent skills for playable Three.js browser games, covering gameplay, graphics, UI, QA, and asset workflows.
- [Swift-Concurrency-Agent-Skill](https://github.com/AvdLee/Swift-Concurrency-Agent-Skill) | ⭐ 1.7k - Swift Concurrency skill for Claude Code, focused on async/await, actors, Sendable, tasks, and modern Swift patterns.
- [callstackincubator](https://github.com/callstackincubator/agent-skills) | ⭐ 1.7k - A collection of agent-optimized React Native skills for AI coding assistants.
- [rust-skills](https://github.com/actionbook/rust-skills) | ⭐ 1.6k - Rust Developer AI Assistance System — Meta-Problem-Driven Knowledge Indexing.
- [swift-ios-skills](https://github.com/dpearson2699/swift-ios-skills) | ⭐ 1.3k - Agent Skills for iOS 26+, Swift 6.3, SwiftUI, and modern Apple frameworks.
- [webgpu-claude-skill](https://github.com/dgreenheck/webgpu-claude-skill) | ⭐ 1.3k - A Claude skill for developing WebGPU applications with Three.js.
- [dotnet-skills](https://github.com/Aaronontheweb/dotnet-skills) | ⭐ 1.3k - .NET skills and sub-agents for Claude Code, focused on .NET developer workflows.
- [chrisbanes/skills](https://github.com/chrisbanes/skills) | ⭐ 1.2k - Skills for Kotlin, Jetpack Compose, Compose Multiplatform, coroutines, and Android development.
- [next-skills](https://github.com/vercel-labs/next-skills) | ⭐ 994 - Agent skills for common Next.js workflows.
- [library-skills](https://github.com/tiangolo/library-skills) | ⭐ 854 - Library-focused Agent Skills for coding assistants working with software libraries and their usage patterns.
- [makepad-skills](https://github.com/ZhangHanDong/makepad-skills) | ⭐ 752 - Makepad and Rust skills for building cross-platform applications with AI coding agents.
- [37signals-skills](https://github.com/marckohlbrugge/37signals-skills) | ⭐ 741 - Unofficial Rails and 37signals reference skill based on Fizzy, Campfire, and DHH code-review patterns.
- [Angular Skills](https://github.com/angular/skills) | ⭐ 739 - Official Angular skills for modern app setup, architecture, components, services, routing, SSR, forms, testing, and CLI workflows.
- [nuxt-skills](https://github.com/onmax/nuxt-skills) | ⭐ 729 - Vue, Nuxt, and NuxtHub skills for AI coding assistants.
- [rails_ai_agents](https://github.com/ThibautBaissac/rails_ai_agents) | ⭐ 676 - Modern Rails AI-development kit with skills, agents, rules, hooks, spec-driven workflows, and MCP components.
- [compose-skill](https://github.com/aldefy/compose-skill) | ⭐ 609 - Jetpack Compose skill with AndroidX source-backed guidance for Compose, Material 3, Kotlin, and multiplatform UI work.
- [angular-skills](https://github.com/analogjs/angular-skills) | ⭐ 586 - Agent Skills for Angular developers.
- [VueUse Skills](https://github.com/vueuse/skills) | ⭐ 410 - Agent skills for Vue, Nuxt, Vite, Pinia, VueUse, and related frontend development workflows.
- [NestJS Agent Skills](https://github.com/nestjs/agent-skills) | ⭐ 172 - Official NestJS skills for building and extending applications with current APIs and first-party packages, with recipes for validation, authentication, and event streams.

## Platform Skills

Platform projects are tied to products, ecosystems, devices, and runtimes with their own rules.

- [hyperframes](https://github.com/heygen-com/hyperframes) | ⭐ 93.0k - Write HTML. Render video. Built for agents.
- [Obsidian Skills](https://github.com/obsidianmd/obsidian-skills) | ⭐ 55.2k - Obsidian's official skills for using the Obsidian CLI and working with Markdown, Bases, and JSON Canvas.
- [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | ⭐ 41.5k - A Claude Code game-dev studio setup with 49 AI agents, 72 workflow skills, and a coordination model based on studio roles.
- [notebooklm-py](https://github.com/teng-lin/notebooklm-py) | ⭐ 20.4k - Unofficial Python API and agentic skill for Google NotebookLM, with CLI and MCP support.
- [stitch-skills](https://github.com/google-labs-code/stitch-skills) | ⭐ 14.6k - A library of Agent Skills designed to work with the Stitch MCP server.
- [huggingface/skills](https://github.com/huggingface/skills) | ⭐ 11.4k - Hugging Face ecosystem skills for AI agents.
- [android-reverse-engineering-skill](https://github.com/SimoneAvogadro/android-reverse-engineering-skill) | ⭐ 8.8k - Claude Code skill for Android app reverse engineering.
- [notebooklm-skill](https://github.com/PleasePrompto/notebooklm-skill) | ⭐ 7.8k - Claude Code skill for direct communication with Google NotebookLM notebooks.
- [godogen](https://github.com/htdt/godogen) | ⭐ 7.5k - Claude Code skills that build complete Godot 4 projects from a game description.
- [n8n-skills](https://github.com/czlonkowski/n8n-skills) | ⭐ 6.7k - n8n skillset for Claude Code to build flawless n8n workflows
- [qiaomu-anything-to-notebooklm](https://github.com/joeseesun/qiaomu-anything-to-notebooklm) | ⭐ 6.6k - Claude skill that prepares WeChat articles, web pages, YouTube videos, PDFs, Markdown, and search results for NotebookLM.
- [GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | ⭐ 6.2k - GPT Image 2 prompt gallery, image prompt library, agentic skill, and CLI for OpenAI image generation/editing.
- [seedance2-skill](https://github.com/dexhunter/seedance2-skill) | ⭐ 4.6k - Agent skill for writing effective Seedance 2.0 video-generation prompts, including constraints, camera language, prompt patterns, and templates.
- [skills](https://github.com/microsoft/skills) | ⭐ 3.3k - Skills, MCP servers, Custom Agents, Agents.md for SDKs to ground Coding Agents.
- [Swift-Agent-Skills](https://github.com/twostraws/Swift-Agent-Skills) | ⭐ 3.1k - A curated directory of open-source AI agent skills for Swift and Apple platform development.
- [seedance-prompt-skill](https://github.com/songguoxs/seedance-prompt-skill) | ⭐ 3.0k - Seedance 2.0 prompt-engineering skill for Claude Code, built for ByteDance's **Seedance 2.0** (即梦) video generation platform.
- [TypeSafe Agent Skills](https://github.com/typesafe-ai/skills) | ⭐ 2.9k - Skill for building TypeSafe System One workflows with typed decisions and probabilities.
- [Claude Guardian](https://github.com/Claude-Guardian/Claude-Guardian) | ⭐ 2.5k - A Codex skill for troubleshooting Claude access and account issues, with device and network checks and guidance for suspected credential leaks.
- [agent-skills](https://github.com/WordPress/agent-skills) | ⭐ 2.4k - Expert-level WordPress knowledge for AI coding assistants - blocks, themes, plugins, and best practices.
- [BAMA](https://github.com/daveebbelaar/bama) | ⭐ 2.0k - Skills for planning, building, optimizing, and testing native macOS apps with Swift and SwiftUI.
- [keep-codex-fast](https://github.com/vibeforge1111/keep-codex-fast) | ⭐ 1.6k - Backup-first Codex maintenance skill for inspecting local state, preserving handoffs, archiving old sessions, and reducing accumulated local drag.
- [ios-simulator-skill](https://github.com/conorluddy/ios-simulator-skill) | ⭐ 1.3k - An IOS Simulator Skill for ClaudeCode. Use it to optimise Claude's ability to build, run and interact with your apps, without using up any of the available token/context budget.
- [Axiom](https://github.com/CharlesWiltgen/Axiom) | ⭐ 1.3k - Battle-tested Claude Code skills for modern xOS (iOS, iPadOS, watchOS, tvOS) development.
- [Pika-Skills](https://github.com/Pika-Labs/Pika-Skills) | ⭐ 1.2k - A collection of open-source skills for AI coding agents (Claude Code, OpenClaw, etc.) powered by the Pika Developer API.
- [app-store-connect-cli-skills](https://github.com/rorkai/app-store-connect-cli-skills) | ⭐ 1.2k - Skills for automating App Store Connect deployment and related workflows with the asc CLI.
- [Home Assistant Skills](https://github.com/homeassistant-ai/skills) | ⭐ 1.0k - Skills for agents working with Home Assistant automations, devices, and smart-home configuration.
- [claude-skill-homeassistant](https://github.com/komal-SkyNET/claude-skill-homeassistant) | ⭐ 987 - Claude Code skill to manage and automate Home Assistant workflows.
- [synalinks-skills](https://github.com/SynaLinks/synalinks-skills) | ⭐ 911 - Claude skills for Synalinks.
- [macos-app-skills](https://github.com/fayazara/macos-app-skills) | ⭐ 698 - AI coding-agent skills for building, shipping, and maintaining native macOS apps.
- [Elastic Agent Skills](https://github.com/elastic/agent-skills) | ⭐ 615 - Official Elastic skills for agents working with Elastic products, search, observability, and related platform tasks.
- [elevenlabs/skills](https://github.com/elevenlabs/skills) | ⭐ 601 - Official ElevenLabs skills for agents building with speech, sound effects, music, transcription, and text-to-speech workflows.
- [solana-dev-skill](https://github.com/solana-foundation/solana-dev-skill) | ⭐ 597 - Claude Code skill for modern Solana development.
- [personal-os-skills](https://github.com/ArtemXTech/personal-os-skills) | ⭐ 554 - Obsidian-centered Claude Code skills for personal operating systems, notes, and knowledge workflows.
- [tuya-openclaw-skills](https://github.com/tuya/tuya-openclaw-skills) | ⭐ 482 - Tuya OpenClaw skill library for smart ecosystem development, including device control and IoT workflows.

## Workflow Automation Skills

Workflow projects coordinate agents, route work, preserve context, and connect coding sessions to other tools.

- [caveman](https://github.com/JuliusBrussee/caveman) | ⭐ 123.8k - Claude Code/Codex skill and plugin for much shorter agent responses while preserving technical accuracy.
- [Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) | ⭐ 95.0k - Interactive codebase knowledge graph for Claude Code, with exploration, search, and Q&A across compatible agents such as Codex.
- [herdr](https://github.com/herdrdev/herdr) | ⭐ 53.6k - agent multiplexer that lives in your terminal.
- [planning-with-files](https://github.com/OthmanAdi/planning-with-files) | ⭐ 28.3k - Claude Code skill implementing Manus-style persistent markdown planning — the workflow pattern behind the $2B acquisition.
- [omnigent](https://github.com/omnigent-ai/omnigent) | ⭐ 11.6k - Common control layer for Claude Code, Codex, Pi, and custom agents, with harness swapping, policies, sandboxing, and real-time collaboration.
- [munder-difflin](https://github.com/HarnessMD/munder-difflin) | ⭐ 10.2k - Local multi-agent harness that uses existing coding-agent CLI subscriptions to run and coordinate an office of agents.
- [loopx](https://github.com/loopx-project/loopx) | ⭐ 6.8k - Long-horizon control plane for preserving goals, evidence, quotas, and handoffs across AI agent sessions.
- [SenseNova-Skills](https://github.com/OpenSenseNova/SenseNova-Skills) | ⭐ 6.1k - Modular SenseNova skills for building AI-powered office assistants and productivity workflows.
- [hapi](https://github.com/tiann/hapi) | ⭐ 5.5k - Local-first app for running and remotely controlling Claude Code, Codex, Cursor Agent, and other coding agents.
- [LongMemory](https://github.com/CaviraOSS/LongMemory) | ⭐ 4.6k - Local persistent memory store for LLM applications, with integrations for Claude Desktop, GitHub Copilot, Codex, and other agents.
- [tstack](https://github.com/t3dotgg/tstack) | ⭐ 4.5k - Claude Code and Codex skills for preparing pull requests, coordinating model reviews, monitoring CI, resolving review findings, and completing existing branches.
- [Acontext](https://github.com/memodb-io/Acontext) | ⭐ 3.7k - Agent memory layer for preserving reusable context, observations, and learned workflow knowledge.
- [claudex-loop](https://github.com/chaseai-yt/claudex-loop) | ⭐ 3.6k - Claude Code workflow for hardening plans through reconnaissance, interrogation, adversarial Codex review, and cross-model build and inspection.
- [claude_codex_bridge](https://github.com/SeemSeam/claude_codex_bridge) | ⭐ 3.6k - Visible multi-agent CLI workspace for coordinating Codex, Claude, Gemini, Kimi, Qwen, Cursor, Copilot, Pi, OpenCode, and other coding agents.
- [claude-skills-llm-council](https://github.com/aiwithremy/claude-skills-llm-council) | ⭐ 3.3k - Claude Code skill that routes decisions through five AI advisors with peer review.
- [comet](https://github.com/rpamis/comet) | ⭐ 3.3k - Agent workflow tool for phase-gated planning, execution, checks, and repeatable coding sessions.
- [Claude-to-IM-skill](https://github.com/op7418/Claude-to-IM-skill) | ⭐ 2.9k - Bridge Claude Code / Codex to IM platforms — chat with AI coding agents from Telegram, Discord, or Feishu/Lark.
- [delegate-skills](https://github.com/amElnagdy/delegate-skills) | ⭐ 2.7k - Skills for delegating coding work to separate agent CLIs, reviewing their diffs, and landing the final commit yourself.
- [icm-architect](https://github.com/RinDig/icm-architect) | ⭐ 2.4k - Claude skill for designing processes and ideas as ICM workspaces, or restructuring existing folders into agent-readable architectures.
- [Youtube-clipper-skill](https://github.com/op7418/Youtube-clipper-skill) | ⭐ 2.4k - Download videos, generate semantic chapters, clip segments, translate subtitles to bilingual format, and burn subtitles into videos.
- [AIS-OS](https://github.com/nateherkai/AIS-OS) | ⭐ 2.0k - AI Operating System starter kit for Claude Code, with onboarding, auditing, and level-up skills.
- [sell-sessions-skill](https://github.com/cookiy-ai/sell-sessions-skill) | ⭐ 1.9k - Skill and local uploader for selecting Claude Code and Codex sessions to license through Cookiy. The local app scans for secrets and personal information and lets you review sessions before upload.
- [skill-codex](https://github.com/skills-directory/skill-codex) | ⭐ 1.5k - A claude code skill to delegate prompts to codex.
- [autoprompt-skill](https://github.com/Spielewoy/autoprompt-skill) | ⭐ 1.3k - Coding-agent skill that coordinates parallel planning, implementation, testing, review, and repair workflows.
- [Super Simple Software Factory](https://github.com/disler/super-simple-software-factory) | ⭐ 1.1k - Installable software-factory skill that uses Python to sequence bounded coding-agent phases, retries, acceptance checks, and SQLite event traces.
- [second-brain-starter](https://github.com/coleam00/second-brain-starter) | ⭐ 925 - Starter skill for creating a personalized PRD for a proactive, persistent AI second brain.
- [fable-mode](https://github.com/mrtooher/fable-mode) | ⭐ 891 - Claude skill for staged execution discipline, written plans, failable verification checks, delegation, and self-review on large tasks.
- [second-brain-skills](https://github.com/coleam00/second-brain-skills) | ⭐ 854 - Claude Skills collection for second-brain style memory and knowledge workflows.
- [fable-orchestrator](https://github.com/codejunkie99/fable-orchestrator) | ⭐ 614 - Local-first Codex routing skill that plans and adjudicates tasks while delegating bounded implementation work to OpenCode Go agents.
- [viserys-agent](https://github.com/rizqinrr/viserys-agent) | ⭐ 566 - Pack of 28 Markdown workflow skills for AI coding agents covering define, plan, build, verify, review, and ship.
- [Finn-loop](https://github.com/finna/Finn-loop) | ⭐ 325 - Three-skill AI software-factory loop for specification, implementation, and review in Claude Code.
- [claude-code-voice-skill](https://github.com/abracadabra50/claude-code-voice-skill) | ⭐ 173 - Voice-based Claude Code interaction for discussing projects by phone.

## Skill Builders

Skill-builder projects create, install, manage, share, sync, and refine skills across agents and teams.

- [add-skill](https://github.com/vercel-labs/add-skill) | ⭐ 41.5k - Install agent skills onto your coding agents from any git repository.
- [book-to-skill](https://github.com/virgiliojr94/book-to-skill) | ⭐ 39.3k - Converter for technical books, document folders, or source collections into unified agent skills for study, reference, and repeatable work.
- [Khazix-Skills](https://github.com/KKKKhazix/Khazix-Skills) | ⭐ 22.7k - A collection of AI Skills for managing and evolving your skill library.
- [Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | ⭐ 18.5k - A comprehensive collection of Agent Skills for context engineering, multi-agent architectures, and production agent systems.
- [prompt-master](https://github.com/nidhinjs/prompt-master) | ⭐ 16.5k - A Claude skill that writes the accurate prompts for any AI tool.
- [Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) | ⭐ 8.2k - Product Management skills framework built on battle-tested methods for Claude Code, Cowork, Codex, and AI agents.
- [skills-manager](https://github.com/xingkongliang/skills-manager) | ⭐ 7.9k - Desktop app for managing, syncing, and organizing AI agent skills across 15+ coding tools.
- [one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all) | ⭐ 4.1k - Meta-skill that builds and improves skill files by capturing corrections, judgment calls, and reusable session patterns.
- [skillshare](https://github.com/runkids/skillshare) | ⭐ 3.5k - CLI tool for syncing skills across AI CLI tools and sharing them with teams across Codex, Claude Code, OpenClaw, and more.
- [SkillClaw](https://github.com/AMAP-ML/SkillClaw) | ⭐ 2.8k - Skill-building framework for creating, improving, and evaluating reusable agent skills.
- [blader](https://github.com/blader/claude-code-continuous-learning-skill) | ⭐ 2.5k - A Claude Code skill for autonomous skill extraction and continuous learning.
- [Claudeception](https://github.com/blader/Claudeception) | ⭐ 2.5k - A Claude Code skill for autonomous skill extraction and continuous learning. Have Claude Code get smarter as it works.
- [agent-skill-creator](https://github.com/FrancyJGLisboa/agent-skill-creator) | ⭐ 2.4k - Skill creator for drafting structured agent skills with reusable instructions, examples, and task guidance.
- [chops](https://github.com/Shpigford/chops) | ⭐ 2.1k - Mac app for browsing, installing, and managing Claude Code skills.
- [skills-hub](https://github.com/qufei1993/skills-hub) | ⭐ 1.9k - Cross-platform desktop app for managing Agent Skills and syncing them to multiple AI coding tools.
- [skillkit](https://github.com/rohitg00/skillkit) | ⭐ 1.6k - Portable skill toolkit for installing, translating, and sharing skills across Claude Code, Cursor, Codex, Copilot, and other agents.
- [waza](https://github.com/microsoft/waza) | ⭐ 1.5k - CLI and framework for creating, testing, measuring, and improving agent skills.
- [SkillNet](https://github.com/zjunlp/SkillNet) | ⭐ 1.5k - Toolkit for creating, evaluating, and connecting AI skills.
- [skillsgate](https://github.com/skillsgate/skillsgate) | ⭐ 1.5k - Visual skill manager for browsing, installing, and managing AI agent skills across desktop and terminal workflows.
- [CodexSkillManager](https://github.com/Dimillian/CodexSkillManager) | ⭐ 1.4k - macOS app for managing Codex skills.
- [EvoSkill](https://github.com/sentient-agi/EvoSkill) | ⭐ 1.3k - Open-source framework that discovers and synthesizes reusable agent skills from failed trajectories to improve coding-agent performance.
- [n-skills](https://github.com/numman-ali/n-skills) | ⭐ 1.1k - Curated plugin marketplace for AI agents. Works with Claude Code, Codex, and openskills.
- [asm](https://github.com/luongnv89/asm) | ⭐ 976 - Universal skill manager for AI coding agents.
- [self-learning-skills](https://github.com/Kulaxyz/self-learning-skills) | ⭐ 923 - Claude Code skill that captures useful patterns during work and saves them as reusable project skills and rules.
- [SkillForge](https://github.com/tripleyak/SkillForge) | ⭐ 919 - Skill router and creator for Claude Code and Codex, with guidance for recommending, improving, or creating skills.
- [claude-code-skill-factory](https://github.com/alirezarezvani/claude-code-skill-factory) | ⭐ 918 - Skill factory for generating structured Claude Skills, code agents, slash commands, and LLM prompts.
- [Skills Over MCP](https://github.com/modelcontextprotocol/ext-skills) | ⭐ 847 - Official beta MCP extension specification and schemas for discovering and distributing Agent Skills through the Model Context Protocol.
- [upskill](https://github.com/huggingface/upskill) | ⭐ 773 - Hugging Face project for generating and evaluating agent skills for code agents such as Claude Code, OpenCode, and Codex.
- [SkillDeck](https://github.com/crossoverJie/SkillDeck) | ⭐ 653 - Native macOS app for managing skills across AI coding agents.
- [SkillSpec](https://github.com/modiqo/skillspec) | ⭐ 641 - CLI for checking skill instructions, writing structured contracts, and reviewing alignment evidence.
- [MemSkill](https://github.com/ViktorAxelsen/MemSkill) | ⭐ 610 - Memory-skill approach for self-evolving agents that learn, refine, and reuse skills over time.
- [claude-skills-supercharged](https://github.com/jefflester/claude-skills-supercharged) | ⭐ 44 - Supercharged Claude Code skills with prompt analysis, scoring, and automatic injection.

## Plugin Skill Packs

Plugin skill packs collect skills alongside Claude Code plugins, hooks, commands, agents, or MCP components.

- [fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction) | ⭐ 8.0k - Claude Code plugin that replaces compaction summaries with scored Jev decisions, dropping stale context while retaining useful content verbatim.
- [claude-octopus](https://github.com/nyldn/claude-octopus) | ⭐ 4.5k - Multi-model Claude Code plugin for research, design, coding, review, and consensus-gated workflows.
- [notfair-plugin](https://github.com/nowork-studio/notfair-plugin) | ⭐ 4.3k - Open-source plugin pack with SEO, GEO, Google Ads, Meta Ads, and marketing skills for AI agents.
- [crucible](https://github.com/chaseai-yt/crucible) | ⭐ 3.6k - Claude Code plugin with recon, interrogation, Codex adversarial review, and optional cross-model build phases for hardening plans.
- [claude-code-plugins-plus-skills](https://github.com/jeremylongshore/claude-code-plugins-plus-skills) | ⭐ 3.0k - 270+ Claude Code plugins with 739 agent skills.

## Agent Skills vs MCP Servers

| Agent Skill | MCP Server |
| --- | --- |
| Reusable task method. | Live connection to tools or data. |
| Instructions, workflows, examples, and repeatable methods. | APIs, databases, browsers, files, and services. |
| Optional scripts, templates, or references. | Structured capabilities exposed to the agent. |

## Agent Skills vs Plugins

| Agent Skill | Plugin |
| --- | --- |
| One workflow or domain. | Several extension pieces in one package. |
| Instructions, examples, scripts, or templates. | Skills, hooks, commands, agents, or MCP servers. |
| Focused task behavior. | Larger tool setup or distribution package. |

## Agent Skills vs Prompts

| Agent Skill | Prompt |
| --- | --- |
| Repeated workflows. | One-time requests. |
| Reusable instructions, examples, and files in a skill folder. | Text that usually stays in the current chat or command. |
| The same process across future tasks. | A simple or temporary task. |

## Agent Skills vs Subagents

| Agent Skill | Subagent |
| --- | --- |
| Reusable task method. | Specialized role. |
| Repeatable process. | Work routed to a focused agent. |
| Instructions and resources. | Role-based review, planning, or execution. |

## Before Installing an Agent Skill

- Check whether the skill has a clear skill file, instructions file, or documented folder structure.
- Read any scripts, hooks, shell commands, templates, and dependencies before running the skill.
- Test unfamiliar skills in a disposable repository, branch, container, or sandbox project first.
- Check whether the skill requests API keys, browser access, shell access, file-system access, credentials, or external service connections.
- Do not run a skill against production code until you understand what it can read, write, execute, or send outside your machine.
- Prefer skills with clear documentation, narrow scope, readable instructions, and recent maintenance signals.

## Related Resources

- [Claude Code Resource List](https://www.scriptbyai.com/claude-code-resource-list/): A Claude Code resource hub with agents, skills, plugins, MCP tools, GUIs, SDKs, usage tools, and alternatives.
- [Claude Code Commands Cheat Sheet](https://www.scriptbyai.com/claude-code-commands-cheat-sheet/): Check Claude Code commands, slash commands, and workflow references.
- [Best CLI AI Coding Agents](https://www.scriptbyai.com/best-cli-ai-coding-agents/): Compare terminal-based AI coding agents for developer workflows.
- [Best MCP Servers for Web Developers](https://www.scriptbyai.com/best-mcp-servers-web-developers/): Find MCP servers for browser, database, design, documentation, and web development tasks.
- [Anthropic Claude Timeline](https://www.scriptbyai.com/anthropic-claude-timeline/): Track major Claude model and product releases.

## FAQs

### **What is an Agent Skill?**

An Agent Skill packages reusable instructions, context, scripts, templates, or workflow rules so an AI agent can repeat a task more consistently. In coding workflows, skill files often handle refactoring, frontend implementation, documentation, testing, code review, research, diagrams, automation, and platform-specific development.

### **Are Agent Skills only for Claude Code?**

No. Claude Code is one of the most visible environments for Agent Skills, but the same idea can also apply to Codex, Copilot, OpenClaw, Hermes Agent, Claude.ai, and other compatible coding agents or personal agents.

### **Why does this directory focus on coding agents?**

Many agent-skill directories mix software work with office tasks, personal productivity, content creation, and general assistant use cases. This directory narrows the list to coding-agent workflows such as code generation, refactoring, frontend work, testing, security, documentation, research, automation, and platform-specific engineering tasks.

### **Does a high star count mean a skill is safe?**

No. Star count is a popularity signal, not a safety guarantee. Review the skill’s instructions, scripts, dependencies, file access, command access, and credential requirements before using it in a real project.

### **What should I check before using a skill?**

Check the skill structure, installation steps, scripts, hooks, dependencies, permissions, agent runtime, and repository activity. Test in a disposable project before granting access to important code or credentials.

## Changelog

### December 24, 2026

- Added 11 skills for interface design, visual production, creator research, and communication. Updated the Stickman Video Director repository link and star count.

### December 9, 2026

- Added seven entries for Gemini demos, interface design, interactive 3D diagrams, filmmaking, pixel art, and Claude account troubleshooting. Updated the repository links and star counts for two Ryze AI skill collections.

### November 30, 2026

- Added 12 entries for coding, interface design, animation, social publishing, restaurant operations, NestJS development, and skill distribution over MCP.
- Refreshed available GitHub star counts and reordered entries by stars within each category.
- Removed happy-claude-skills and codex-hygiene after their GitHub links returned 404.

### November 24, 2026

- Added Stickman Video Director, Product Engineer Skills, and sprite-stacking.

### November 19, 2026

- Added 16 projects for model training and inference, design, motion graphics, marketing, trading research, SwiftUI, and planning. Updated the Obsidian Skills link and removed three duplicate listings.

### November 10, 2026

- Added six entries for product UI illustrations, motion graphics, creative asset generation, Socratic tutoring, and native macOS development.

### November 4, 2026

- Added 10 skills for animation, 3D websites, architecture diagrams, interface design, and genealogy research. Refreshed GitHub Stars and sorting in the affected categories, updated the lazyweb-skill URL, and merged the renamed scientific skills duplicate.

### October 29, 2026

- Added leanrea, tstack, blender-skills, day-trader-skill, and BeautifulRust. Updated the existing Remotion entry to its GitHub repository. Refreshed GitHub Stars and sorting in the affected categories.

### October 22, 2026

- Added Apple Design Skill, sell-sessions-skill, Unreal Engine Skills for Claude Code, kotlin-footguns, and juliobsz/skills. Refreshed GitHub Stars and sorting in the affected categories.

### October 15, 2026

- Added animate, anatomy, geo-sleuth, founder-skill, youtube-agent-skill, and instagram-agent-skill. Refreshed GitHub Stars and sorting in the visual, research, industry, and marketing categories.

### October 7, 2026

- Added MengTo/Skills, better-icons, awesome-gamedev-agent-skills, and motion-video-kit. Refreshed GitHub Stars and sorting in the UI and design, industry, and visual categories.

### September 28, 2026

- Added 9 skills and related tools, updated app-store-preflight-skills, and refreshed the SEO, platform, code review, testing, design, industry, DevOps, and visual categories.

### September 21, 2026

- Added 18 skills and related tools, refreshed BrowserSkill's GitHub Stars, and updated the UI, browser, security, writing, marketing, industry, workflow, and plugin categories.

### September 15, 2026

- Added 3 skills and related tools across visual, marketing, and industry categories.

### September 3, 2026

- Added 3 skills and related tools across visual and workflow categories.

### August 30, 2026

- Added 8 skills and related tools across coding, UI, writing, visual, and marketing categories.

### August 23, 2026

- Added 9 skills and related tools across industry, writing, thinking, browser, visual, UI, workflow, and plugin categories.

### August 20, 2026

- Added 5 skills and related tools across UI, writing, marketing, platform, and plugin categories.

### August 9, 2026

- Added 7 skills and related tools across collection, UI, writing, visual, platform, and workflow categories.

### July 28, 2026

- Added 12 skills and related tools across UI, writing, research, visual, marketing, industry, framework, and workflow categories.

### July 21, 2026

- Added 5 skills and related tools across collection, UI, writing, productivity, and marketing categories.

### July 14, 2026

- Added 12 skills and related tools across collection, coding, UI, testing, visual, marketing, industry, platform, and skill-builder categories.

### June 29, 2026

- Added 7 skills and skill-related tools across official, collection, UI, research, marketing, and workflow categories.

### June 26, 2026

- Added 8 skills and skill-related tools across UI, security, documentation, visual, framework, and platform categories.
- Added 33 skills and skill-related tools across official, collection, reasoning, data, SEO, marketing, industry, cloud, framework, platform, workflow, testing, security, and skill-builder categories.

### June 24, 2026

- Added new Agent Skills and related tools.
- Added new Agent Skills and related tools.

### June 23, 2026

- Added new Agent Skills and related tools.

### June 21, 2026

- Added Anthropic's official Skills as individual directory entries.

### June 20, 2026

- Added new Agent Skills and related tools.
- Added Industry Skills for domain-specific legal and automotive skill packs.

### June 17, 2026

- Added new Agent Skills and related tools.
- Updated category descriptions and selected summaries for a more natural directory style.

### June 15, 2026

- Launched the directory with popular Agent Skills on GitHub for coding agents.
