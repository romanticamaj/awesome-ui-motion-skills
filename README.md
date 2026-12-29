<div align="center">

# 🌀 Awesome UI Motion & Design Skills

**The deep, opinionated index of agent skills for motion, animation and UI design.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![tools](https://img.shields.io/badge/tools-104-blue) ![license](https://img.shields.io/badge/data-CC0--1.0-lightgrey) ![updated](https://img.shields.io/badge/updated-2026--12--28-green) [![awesome-hub-gh](https://img.shields.io/badge/family-awesome--hub--gh-purple)](https://github.com/romanticamaj/awesome-hub-gh)

[繁體中文](README.zh-TW.md)

</div>

A **task-indexed, machine-readable** map of open-source tools. Every entry is verified against its source, carries license and agent-readiness facts, and is refreshed weekly from the GitHub API. Data: [`data/tools.json`](data/tools.json).

> Part of **[awesome-hub-gh](https://github.com/romanticamaj/awesome-hub-gh)** — the family of awesome lists curated by Gary Hsieh ([@romanticamaj](https://github.com/romanticamaj)), one shared schema and review process: 🎬 [Video & Animation](https://github.com/romanticamaj/awesome-video-toolkit) · 🎵 [Music Generation](https://github.com/romanticamaj/awesome-music-gen-toolkit) · 🖼️ [Image Generation](https://github.com/romanticamaj/awesome-image-gen-toolkit) · 🎙️ [Voice / TTS / Audio control](https://github.com/romanticamaj/awesome-voice-toolkit) · 🤖 [AI Agents & Agent Infra](https://github.com/romanticamaj/awesome-agent-toolkit) · 🎛️ [Audio Dev & DAW](https://github.com/romanticamaj/awesome-audio-dev-toolkit)

## Contents

- [I want to…](#want)
- [Tools by task](#by-task)
  - [Motion graphics](#task-motion)
  - [UI design](#task-ui)
  - [3D](#task-3d)
  - [Design & taste](#task-design)
  - [Meta](#task-meta)
- [Watch & deprecated](#watch)
- [Legend](#legend)
- [For AI agents](#agents)
- [Contributing](#contributing)

<a id="want"></a>
## I want to…

- **Motion graphics** — [Web animation — Motion / GSAP / scroll](#task-motion-web-animation) (12) · [Vector / Lottie animation](#task-motion-vector-lottie) (4)
- **UI design** — [Mobile / React Native motion](#task-ui-mobile-motion) (5) · [Shaders / generative visuals](#task-ui-shaders) (7) · [Design systems & component libraries](#task-ui-design-system) (33) · [Design tokens](#task-ui-tokens) (6) · [Design → code / Figma handoff](#task-ui-figma-handoff) (4) · [Prototyping / design reviews](#task-ui-prototyping) (9)
- **3D** — [Web 3D (browser)](#task-3d-web) (3)
- **Design & taste** — [Design judgment / anti-"AI look"](#task-design-anti-slop) (23) · [Motion principles / taste](#task-design-motion-principles) (6) · [Icon libraries & icon design](#task-design-icons) (2)
- **Meta** — [Other curated lists](#task-meta-collection) (17)

<a id="by-task"></a>
## Tools by task

<a id="task-motion"></a>
### Motion graphics

<a id="task-motion-web-animation"></a>
#### Web animation — Motion / GSAP / scroll

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [agentic-awesome-skills (scroll-experience)](https://github.com/sickn33/agentic-awesome-skills) 🎯 | skill | 55.5k | 🟢 | 🤖🧩 | Scroll-driven 'experience' pages — pinning, scrub, staged reveals |
| [GSAP skills](https://github.com/greensock/gsap-skills) 🏛 | skill | 20.6k | 🟢 | 🤖🧩 | Official AI skills teaching coding agents to use GSAP correctly |
| [Transitions.dev](https://github.com/Jakubantalik/transitions.dev) ⚖️ | style pack | 8.4k | ⚪ | — | Copy-paste transition patterns for common web-app interactions |
| [scroll-craft](https://github.com/nateherkai/scroll-craft) | skill | 6.8k | 🟢 | 🤖 | An agent skill for building premium, immersive, scroll-driven websites. Works with Codex, Claude Code, and other coding agents. Also available as a Claude Code plugin. |
| [papercraft](https://github.com/xikhar/papercraft) | skill | 5.4k | 🟢 | 🤖 | Agent skill for games, interactive scenes and animations in a pop-up papercraft style |
| [reanimate](https://github.com/NiazMorshed2007/reanimate) | skill | 4.4k | 🟢 | 🤖 | Claude Code skill that reverse-engineers any animation (web, recording, MP4, GIF, Lottie) frame by frame, rebuilds it in your codebase, and verifies the match. |
| [Papermorph](https://github.com/DozenTwelve/Papermorph) | skill | 3.5k | 🟢 | 🤖 | An AI skill that turns books into animated, narrated, interactive web experiences |
| [scrolltide-ai-studio-skill](https://github.com/scrolltide/ai-studio-skill) | skill | 2.1k | 🟠¹ | 🤖 | Claude skill for scroll-driven websites: scroll films, layered parallax, and self-drawing paths. |
| [claudedesignskills](https://github.com/freshtechbro/claudedesignskills) 🎯 👀 | skill | 1.6k | 🟢 | 🤖🧩 | Three.js / R3F / GSAP-ScrollTrigger / Babylon / Motion / Lottie skill collection |
| [Motion.dev animations](https://github.com/199-biotechnologies/motion-dev-animations-skill) 🎯 | skill | 257 | 🟢 | 🤖 | 120fps Motion.dev — spring physics, scroll effects, gesture interactions |
| [animate-skill](https://github.com/delphi-ai/animate-skill) 🎯 | skill | 220 | ⚪ | 🤖 | Next.js/React animations built on Emil Kowalski's course rules |
| [css-animation-skill](https://github.com/neonwatty/css-animation-skill) ⚖️ | skill | 19 | 🟢 | 🤖 | Self-contained HTML/CSS animations for walkthroughs, demos, onboarding |

<a id="task-motion-vector-lottie"></a>
#### Vector / Lottie animation

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Lottie (diffusionstudio)](https://github.com/diffusionstudio/lottie) 🎯 | skill | 5.9k | 🟢 | 🤖 | Generate production-ready Lottie / dotLottie animations |
| [pixel2motion](https://github.com/nolangz/pixel2motion) | skill | 2.8k | 🟢 | 🤖 | AI logo animation skill: turn raster logos into smooth SVG animation, animated HTML demos, GIF/video previews, and motion QA evidence. |
| [line-art-animation](https://github.com/JDhruv14/line-art-animation) | skill | 1.8k | 🟢 | 🤖📚 | Claude skill and TypeScript library for animated ink line-art SVG characters that walk and react, complete with day/night scene cycles. |
| [claudedesignskills](https://github.com/freshtechbro/claudedesignskills) 🎯 👀 | skill | 1.6k | 🟢 | 🤖🧩 | Three.js / R3F / GSAP-ScrollTrigger / Babylon / Motion / Lottie skill collection |

<a id="task-ui"></a>
### UI design

<a id="task-ui-mobile-motion"></a>
#### Mobile / React Native motion

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Emil Kowalski skills](https://github.com/emilkowalski/skills) | skill | 68.8k | 🟢 | 🤖🧩 | Skills for designers and engineers by Emil Kowalski (Vercel, Linear): emil-design-eng, apple-design, mobile-native, animate, animate-expo, gestures and more |
| [Expo Skills](https://github.com/expo/skills) | skill | 4.5k | 🟢 | 🤖🧩 | Official Expo agent skills for building, deploying and debugging Expo apps, including expo-native-ui (native-feeling screens, Apple HIG styling) and expo-design-system |
| [Platform Design Skills](https://github.com/ehmo/platform-design-skills) | skill | 728 | 🟢 | 🤖 | Platform design skill pack: 450+ rules from Apple HIG, Material Design 3 and WCAG 2.2, one skill each for iOS, iPadOS, macOS, watchOS, visionOS, tvOS, Android and Web |
| [Software Mansion skills](https://github.com/software-mansion-labs/skills) 🏛 | skill | 318 | ⚪ | 🤖🧩 | Official — from the authors of Reanimated & Gesture Handler; RN animation, gestures, layout transitions |
| [mobile-taste-skill](https://github.com/draftbit/mobile-taste-skill) | skill | 70 | 🟢 | 🤖🧩 | Anti-slop design taste for React Native / Expo apps, by Draftbit: six skills for building screens, navigation planning, design system, design review, and redesigning a screen or the whole app |

<a id="task-ui-shaders"></a>
#### Shaders / generative visuals

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [React Bits](https://github.com/DavidHDev/react-bits) 🎯 | library | 55.2k | 🟠¹ | 📚 | 220+ free animated React components — text effects, cursor and hover interactions, shader and particle backgrounds — each in JS/TS and CSS/Tailwind, installed with the shadcn CLI |
| [liquid-glass](https://github.com/bilalgursen/liquid-glass) | library | 8.4k | 🟢 | 🤖 | Open-source glass controls for React: every button, switch and slider is a refracting WebGL lens with spring physics. |
| [shaders](https://github.com/shader-effects-inc/shaders) | library | 6.3k | 🟢 | 🔌📚 | WebGPU components for React, Vue, Svelte, Solid, JS & Framer |
| [Libraries.dev](https://github.com/Jakubantalik/Libraries.dev) 🏛 | library | 5.7k | 🟠¹ | 🤖📚 | Nine drop-in UI effect libraries — liquid metal, gooey/jelly morphs, border beam, thinking orbs, voice glow, pixel-mosaic image loader — for React (one is SwiftUI only), with an official agent skill |
| [Paper Shaders](https://github.com/paper-design/shaders) 🎯 | library | 4.3k | 🟢 | 📚 | Zero-dependency canvas shaders — animated backgrounds, textures, masked effects |
| [PixelCore](https://github.com/xikhar/pixelcore) | skill | 3.8k | 🟢 | 🤖 | Agent Skill for creating lit, layered, animated pixel-art games, seamless loops, posters, and UI screens. |
| [cloud-lab](https://github.com/lovisdotio/cloud-lab) | library | 1.0k | 🟢 | 📚 | Volumetric clouds in WebGL 2. Seeded formations, animated airflow and a real-time lighting pipeline. |

<a id="task-ui-design-system"></a>
#### Design systems & component libraries

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) ⚖️ | skill | 174.1k | 🟢 | 🤖🧩 | Opinionated UI styling / UX rules bundle |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) | skill | 84.7k | 🟢 | 🤖 | Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop. |
| [React Bits](https://github.com/DavidHDev/react-bits) 🎯 | library | 55.2k | 🟠¹ | 📚 | 220+ free animated React components — text effects, cursor and hover interactions, shader and particle backgrounds — each in JS/TS and CSS/Tailwind, installed with the shadcn CLI |
| [stitch-skills](https://github.com/google-labs-code/stitch-skills) | skill | 19.1k | 🟢 | 🤖 | Official Google Stitch library of Agent Skills and plugins (stitch-design, stitch-build, stitch-utilities) designed to work with the Stitch MCP server. |
| [AI Design Skills (Elaya)](https://github.com/elayadesign/ai-design-skills) | skill | 18.0k | 🟢 | 🤖 | Design skills for AI coding tools: landing-page-design (intake, structure, conversion copy, full visual system) and figma-designer (structured Figma files with variables, styles and components) |
| [apple-design-skill](https://github.com/dickwu/apple-design-skill) | skill | 10.2k | 🟢 | 🤖 | Cross-platform UI/UX design reviewer based on Apple HIG. Works with Flutter, Tauri, Electron, React Native. Compatible with Claude Code, Cursor, Codex. |
| [Cult UI](https://github.com/nolly-studio/cult-ui) 🎯 | library | 8.3k | 🟢 | 📚 | 150+ free animated shadcn/ui components — cards, device mockups, illustrations, textured buttons — built with Tailwind CSS and Motion; the CLI copies the source into your project |
| [Motion-Primitives](https://github.com/ibelick/motion-primitives) ⚖️ | library | 7.4k | 🟢 | ⌨️📚 | 30+ copy-paste motion components for micro-interactions — text effects, morphing dialogs and popovers, dock, magnetic and spotlight effects — built with Motion and Tailwind CSS |
| [Interface Design](https://github.com/Dammyjay93/interface-design) | skill | 6.3k | 🟢 | 🤖🧩 | Design engineering for dashboards, apps, tools and admin panels (not marketing sites): craft, visual direction, and memory of design decisions across sessions for consistent UI |
| [Libraries.dev](https://github.com/Jakubantalik/Libraries.dev) 🏛 | library | 5.7k | 🟠¹ | 🤖📚 | Nine drop-in UI effect libraries — liquid metal, gooey/jelly morphs, border beam, thinking orbs, voice glow, pixel-mosaic image loader — for React (one is SwiftUI only), with an official agent skill |
| [Animate UI](https://github.com/imskyleen/animate-ui) 🏛 | library | 5.6k | 🟠¹ | 🤖⌨️📚🧩 | Animated drop-in primitives for Radix UI, Base UI and React Aria (Vue: reka-ui), built with Motion; one CLI command animates your installed shadcn/ui components, and the official skill covers the rest |
| [Expo Skills](https://github.com/expo/skills) | skill | 4.5k | 🟢 | 🤖🧩 | Official Expo agent skills for building, deploying and debugging Expo apps, including expo-native-ui (native-feeling screens, Apple HIG styling) and expo-design-system |
| [ibelick/skills](https://github.com/ibelick/skills) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | A 14-skill pack for coding agents: extract a site's taste, film and photograph software, device frames, canvases, design tokens, UI clean-up, accessibility, and animation-jank fixes. Install with `npx skills add ibelick/skills`. |
| [ux-ui-agent-skills](https://github.com/plugin87/ux-ui-agent-skills) 🎯 | skill | 3.4k | 🟢 | 🤖🧩 | DTCG tokens (3-tier) + 42 components + WCAG 2.2 + 138 design systems |
| [affectUI](https://github.com/flohoeller/affectui) | library | 3.0k | 🟢 | 🤖🔌📚 | React components for AI agent interfaces (tool calls, traces, approvals) and general apps; each component is a single file, installable with the shadcn CLI or MCP |
| [Nothing Design Skill](https://github.com/dominikmartn/nothing-design-skill) ⚖️ | skill | 3.0k | 🟢 | 🤖 | Nothing-inspired monochrome, typographic, industrial UI |
| [Dashboard Design](https://github.com/abdiraimov-otabek/dashboard-design-skill) | skill | 1.7k | 🟢 | 🤖🧩 | Dashboard UI skill for web and SwiftUI: KPI tiles, charts, date pickers, ranked lists, states and layouts, with a screenshot QA pass; distilled from 127 shipped dashboards |
| [Material Design 3](https://github.com/hamen/material-3-skill) 🎯 | skill | 1.7k | 🟢 | 🤖🧩 | MD3 tokens, theming, 30+ components, responsive layout, MD3 audits |
| [Superdesign](https://github.com/superdesigndev/superdesign-skill) | skill | 1.2k | 🟢 | 🤖🧩 | Design skill for Claude Code, Cursor and Codex: finds a design direction, sets up design systems, and generates UI, presentations and graphics on an infinite canvas via the Superdesign CLI |
| [Mobile App UI/UX Design](https://github.com/ceorkm/mobile-app-ui-design) | skill | 782 | ⚪ | 🤖 | Mobile app UI/UX design skill for React Native, Flutter and SwiftUI: 5-step design process, industry conventions, typography, 60/30/10 color and 8-point spacing |
| [Platform Design Skills](https://github.com/ehmo/platform-design-skills) | skill | 728 | 🟢 | 🤖 | Platform design skill pack: 450+ rules from Apple HIG, Material Design 3 and WCAG 2.2, one skill each for iOS, iPadOS, macOS, watchOS, visionOS, tvOS, Android and Web |
| [craft](https://github.com/diego3g/craft) | skill | 599 | 🟢 | 🤖🧩 | Design skills for AI agents: /craft-setup writes a design brief, /craft designs screens with every state from your design system and reviews them; works with Paper, pen.dev, Figma, Penpot or HTML |
| [Material Design 3 UI/UX Skill](https://github.com/skydashnet/material-design-3-ui-skill) | skill | 520 | 🟢 | 🤖 | Agent skill for designing, reviewing and implementing UI with Material Design 3, Material You and M3 Expressive: accessibility, adaptive layouts and semantic tokens |
| [generate-icons](https://github.com/sergiobanhos/generate-icons) | skill | 406 | 🟢 | 🤖 | Agent skill that draws an original icon library matching your design system: it reads your tokens, fonts and current icons, fixes a style sheet, shows a small sample inside your UI, then draws the full set as SVG and builds React, Vue, Svelte, React Native or SVG output (plus sprite, CSS and a review catalog). Never copies paths from existing icon sets. Python 3.8+, standard library only. |
| [naksha-studio](https://github.com/Adityaraj0421/naksha-studio) | skill | 360 | 🟢 | 🤖 | A virtual design team for Claude Code, Cursor, Windsurf, Gemini CLI, and Copilot — 30 roles, 70 commands, 16,000+ lines of expert design knowledge. Your agency's design brain, inside your terminal. |
| [dembrandt-skills](https://github.com/dembrandt/dembrandt-skills) | skill | 270 | 🟢 | 🤖🧩 | Senior-level UX and design-system knowledge packaged as ~45 skills (component consistency, color, elevation, app shells, data views) so the agent applies it automatically |
| [Tailwind v4 + shadcn](https://github.com/secondsky/claude-skills) 🎯 | skill | 262 | 🟢 | 🤖🧩 | Production-tested Tailwind v4 + shadcn/ui setup, dark mode, CSS-var debugging |
| [design-system-ops](https://github.com/murphytrueman/design-system-ops) 🎯 | skill | 247 | 🟢 | 🤖🧩 | The ops work that keeps a design system alive |
| [Shadcnblocks](https://github.com/masonjames/Shadcnblocks-Skill) 🎯 | skill | 39 | 🟢 | 🤖🧩 | Expert knowledge of 2,500+ shadcn/ui blocks — select, install, compose sections |
| [Skillry](https://github.com/yihui-dev/skillry-skills) 🏛 | skill | 12 | 🟠¹ | 🤖🔌⌨️🧩 | Curated Agent Skills marketplace and open-source starter pack (87 free creative skills on GitHub, 900+ full catalog on skillry.dev) for building websites, motion graphics, decks and images in Claude Code, Codex and Cursor via MCP or CLI |
| [shadcn-claude-skill](https://github.com/capraidev/shadcn-claude-skill) 🎯 | skill | 4 | 🟢 | 🤖 | Accessible Next.js UIs with shadcn/ui + Radix primitives |
| [Aceternity UI](https://ui.aceternity.com) 🏛 | library | — | 🟠¹ | 🔌📚 | 200+ animated React, Next.js, Tailwind CSS and Motion components, blocks and landing page templates (119+ free copy-paste components) with shadcn CLI and MCP support for Claude Code, Codex and Cursor |
| [Swiss Design System](https://swiss.ziki.boo/) ⚖️ | skill | — | ⚪ | 🤖 | Swiss principles — grotesque type, disciplined grids, restrained color, Tailwind |

<a id="task-ui-tokens"></a>
#### Design tokens

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [ibelick/skills](https://github.com/ibelick/skills) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | A 14-skill pack for coding agents: extract a site's taste, film and photograph software, device frames, canvases, design tokens, UI clean-up, accessibility, and animation-jank fixes. Install with `npx skills add ibelick/skills`. |
| [ux-ui-agent-skills](https://github.com/plugin87/ux-ui-agent-skills) 🎯 | skill | 3.4k | 🟢 | 🤖🧩 | DTCG tokens (3-tier) + 42 components + WCAG 2.2 + 138 design systems |
| [Refactoring UI skill](https://github.com/edisonmbli/refactoring-ui-skill) | skill | 627 | 🟢 | 🤖🧩 | Unofficial Claude skill derived from the book Refactoring UI: a web UI design rulebook and diagnostic layer with 151 tracked rules, design token generation and Tailwind mappings |
| [design-system-ops](https://github.com/murphytrueman/design-system-ops) 🎯 | skill | 247 | 🟢 | 🤖🧩 | The ops work that keeps a design system alive |
| [no-slop-design](https://github.com/agshinrajabov/no-slop-design) | skill | 184 | 🟢 | 🤖🧩 | Design skill that has coding agents research the brief, build a moodboard from real references, set design tokens, follow platform rules and score the result |
| [design-tokens-skill](https://github.com/ilikescience/design-tokens-skill) 🎯 | skill | 18 | 🟢 | 🤖 | Working with design tokens in DTCG format |

<a id="task-ui-figma-handoff"></a>
#### Design → code / Figma handoff

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [AI Design Skills (Elaya)](https://github.com/elayadesign/ai-design-skills) | skill | 18.0k | 🟢 | 🤖 | Design skills for AI coding tools: landing-page-design (intake, structure, conversion copy, full visual system) and figma-designer (structured Figma files with variables, styles and components) |
| [claude2figma](https://github.com/senlindesign/claude2figma) 🎯 | skill | 210 | 🟢 | 🤖🧩 | Enforcement layer keeping AI on your design-system rails in Figma: tokens bound, components linked |
| [claude-code-design-skills](https://github.com/scoobynko/claude-code-design-skills) ⚖️ | skill | 41 | 🟢 | 🤖 | Figma-to-code production workflow |
| [figma-skill](https://github.com/nafiurrahmanniloy/figma-skill) 🎯 | skill | 2 | 🟢 | 🤖 | Universal Figma→code — browse, extract tokens, generate for 7 frameworks |

<a id="task-ui-prototyping"></a>
#### Prototyping / design reviews

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Huashu Design 花叔設計](https://github.com/alchaincyf/huashu-design) 🎯 | skill | 32.9k | 🟢 | 🤖 | HTML-native skill — prototypes, slides, animations, design reviews |
| [onlook](https://github.com/onlook-dev/onlook) | app | 28.8k | 🟢 | 📚 | The Developer Tool for Designers • An Open-Source AI-First Design tool • Visually build, style, and edit your code with AI • World's best, top-most agent recommended #1 Developer tool for Designers an |
| [ibelick/skills](https://github.com/ibelick/skills) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | A 14-skill pack for coding agents: extract a site's taste, film and photograph software, device frames, canvases, design tokens, UI clean-up, accessibility, and animation-jank fixes. Install with `npx skills add ibelick/skills`. |
| [tastelab](https://github.com/PostHog/tastelab) | MCP | 809 | ⚪ | 🔌 | Local MCP server by PostHog that calibrates design taste: when a coding agent faces a UI, motion or copy decision, it shows you sketches side by side and you pick or edit |
| [Origami Studio](https://github.com/facebookincubator/origami-oss) | app | 690 | 🟢 | — | Meta's open-sourced Origami Studio for macOS: design interactive product prototypes by laying out UI on a canvas and connecting gestures, logic and animation in a patch editor |
| [craft](https://github.com/diego3g/craft) | skill | 599 | 🟢 | 🤖🧩 | Design skills for AI agents: /craft-setup writes a design brief, /craft designs screens with every state from your design system and reviews them; works with Paper, pen.dev, Figma, Penpot or HTML |
| [no-slop-ui](https://github.com/LeoStehlik/no-slop-ui) | skill | 514 | 🟢 | 🤖 | Frontend design and review skill for dashboards, forms and tables; checks buried actions, readability and responsive layouts with a review checklist |
| [HTML Canvas](https://github.com/tt-a1i/html-canvas) | app | 305 | 🟢 | 🤖⌨️ | Compare interactive HTML prototypes side by side on a local canvas and share pinned feedback with your coding agent; includes an agent skill |
| [design-anti-slop](https://github.com/prathameshagrawal/design-anti-slop) | skill | 244 | ⚪ | 🤖 | Detects and fixes 25 generic AI design patterns across visual, structural and conceptual layers, before generating a page or by auditing an existing one |

<a id="task-3d"></a>
### 3D

<a id="task-3d-web"></a>
#### Web 3D (browser)

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [scroll-world](https://github.com/oso95/scroll-world) | skill | 12.0k | 🟢 | 🤖 | A skill that turn any brand into a scrollable 3D world landing page |
| [threejs-skills](https://github.com/CloudAI-X/threejs-skills) 🎯 | skill | 5.8k | 🟢 | 🤖 | Three.js scene setup, materials, animation patterns |
| [claudedesignskills](https://github.com/freshtechbro/claudedesignskills) 🎯 👀 | skill | 1.6k | 🟢 | 🤖🧩 | Three.js / R3F / GSAP-ScrollTrigger / Babylon / Motion / Lottie skill collection |

<a id="task-design"></a>
### Design & taste

<a id="task-design-anti-slop"></a>
#### Design judgment / anti-"AI look"

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Frontend Design (Anthropic)](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) 🏛 | skill | 212.9k | ⚪ | 🤖🧩 | Official (Anthropic) — forces deliberate aesthetic choices, bans overused fonts |
| [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) ⚖️ | skill | 174.1k | 🟢 | 🤖🧩 | Opinionated UI styling / UX rules bundle |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) 🎯 | skill | 134.4k | ⚪ | 🤖 | Open-source SKILL.md that stops agents producing cookie-cutter frontends |
| [Impeccable](https://github.com/pbakaus/impeccable) ⚖️ | skill | 131.9k | ⚪ | 🤖 | 20 design commands — typography, spacing, visual hierarchy |
| [Hallmark](https://github.com/Nutlope/hallmark) | skill | 73.3k | 🟢 | 🤖🧩 | Anti-AI-slop design skill for Claude Code, Cursor and Codex |
| [Emil Kowalski skills](https://github.com/emilkowalski/skills) | skill | 68.8k | 🟢 | 🤖🧩 | Skills for designers and engineers by Emil Kowalski (Vercel, Linear): emil-design-eng, apple-design, mobile-native, animate, animate-expo, gestures and more |
| [unslop](https://github.com/heydamir/unslop) | skill | 34.6k | 🟢 | 🤖🧩 | Claude skill that turns vibecoded, AI-looking UI into a designed interface |
| [unslop-anything](https://github.com/erkamyaman/unslop-anything) | skill | 5.3k | 🟢 | 🤖🧩 | Agent skill that finds and fixes AI-looking UI and UX in mobile apps, web apps and websites; scores the app, removes AI tells, and can restyle to Material 3 or Apple HIG |
| [Make Interfaces Feel Better](https://github.com/jakubkrehel/make-interfaces-feel-better) 🎯 | skill | 4.7k | 🟢 | 🤖 | Small design-engineering details that compound into better interfaces |
| [ibelick/skills](https://github.com/ibelick/skills) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | A 14-skill pack for coding agents: extract a site's taste, film and photograph software, device frames, canvases, design tokens, UI clean-up, accessibility, and animation-jank fixes. Install with `npx skills add ibelick/skills`. |
| [unslop-ui](https://github.com/felipebasurto/unslop-ui) | skill | 1.4k | 🟢 | 🤖🧩 | Agent skill that cuts AI tells from UI copy, charts and dashboards: eyebrow labels, decorative numbering, botsplaining, decorative icons, badges and status dots |
| [Superdesign](https://github.com/superdesigndev/superdesign-skill) | skill | 1.2k | 🟢 | 🤖🧩 | Design skill for Claude Code, Cursor and Codex: finds a design direction, sets up design systems, and generates UI, presentations and graphics on an infinite canvas via the Superdesign CLI |
| [StyleSeed](https://github.com/bitjaru/styleseed) ⚖️ | skill | 1.1k | 🟢 | 🤖🧩 | Slash-command skills for design judgment — coherence, hierarchy, UX writing |
| [genjutsu](https://github.com/AThevon/genjutsu) | skill | 1.1k | 🟢 | 🤖🧩 | Design skills for motion, visual identity and whole websites across Web, Jetpack Compose and SwiftUI; shows the look and motion for approval before building, and audits model defaults |
| [tastelab](https://github.com/PostHog/tastelab) | MCP | 809 | ⚪ | 🔌 | Local MCP server by PostHog that calibrates design taste: when a coding agent faces a UI, motion or copy decision, it shows you sketches side by side and you pick or edit |
| [Unprompted](https://github.com/mocasus/unprompted) | skill | 749 | 🟢 | 🤖🔌 | Art-directed web design engine and anti-slop filter for coding agents: 40 craft rules across 7 progressive skills covering UI, copy, accessibility, and mobile. |
| [Refactoring UI skill](https://github.com/edisonmbli/refactoring-ui-skill) | skill | 627 | 🟢 | 🤖🧩 | Unofficial Claude skill derived from the book Refactoring UI: a web UI design rulebook and diagnostic layer with 151 tracked rules, design token generation and Tailwind mappings |
| [Redesign Skill](https://github.com/elayadesign/redesign-skill) | skill | 602 | 🟢 | 🤖 | Design audit for existing sites: finds generic patterns, missing states and sloppy code, then fixes them in place without rewriting the project |
| [no-slop-ui](https://github.com/LeoStehlik/no-slop-ui) | skill | 514 | 🟢 | 🤖 | Frontend design and review skill for dashboards, forms and tables; checks buried actions, readability and responsive layouts with a review checklist |
| [design-anti-slop](https://github.com/prathameshagrawal/design-anti-slop) | skill | 244 | ⚪ | 🤖 | Detects and fixes 25 generic AI design patterns across visual, structural and conceptual layers, before generating a page or by auditing an existing one |
| [SwiftUI Design Skill](https://github.com/Wholiver/swiftui-design-skill) | skill | 227 | 🟢 | 🤖 | SwiftUI design skill: six rules against AI sloppiness, design direction consulting, brand asset guidelines and a five-dimension review |
| [no-slop-design](https://github.com/agshinrajabov/no-slop-design) | skill | 184 | 🟢 | 🤖🧩 | Design skill that has coding agents research the brief, build a moodboard from real references, set design tokens, follow platform rules and score the result |
| [mobile-taste-skill](https://github.com/draftbit/mobile-taste-skill) | skill | 70 | 🟢 | 🤖🧩 | Anti-slop design taste for React Native / Expo apps, by Draftbit: six skills for building screens, navigation planning, design system, design review, and redesigning a screen or the whole app |

<a id="task-design-motion-principles"></a>
#### Motion principles / taste

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Emil Kowalski skills](https://github.com/emilkowalski/skills) | skill | 68.8k | 🟢 | 🤖🧩 | Skills for designers and engineers by Emil Kowalski (Vercel, Linear): emil-design-eng, apple-design, mobile-native, animate, animate-expo, gestures and more |
| [PixelFX](https://github.com/patch-gg/pixelfx) | skill | 14.4k | 🟢 | 🤖📚 | 244 procedural pixel-art effects and animations (fire, explosions, weather, UI) as small code snippets with live playback, palette editing, sprite-sheet export, and a Claude Code skill. |
| [motion-design-skill](https://github.com/LottieFiles/motion-design-skill) 🏛 | skill | 5.2k | 🟢 | 🤖 | Motion design principles for AI agents: timing, easing, choreography, Disney principles |
| [ibelick/skills](https://github.com/ibelick/skills) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | A 14-skill pack for coding agents: extract a site's taste, film and photograph software, device frames, canvases, design tokens, UI clean-up, accessibility, and animation-jank fixes. Install with `npx skills add ibelick/skills`. |
| [design-motion-principles](https://github.com/kylezantos/design-motion-principles) 🎯 | skill | 1.8k | 🟢 | 🤖 | Build with purposeful motion or audit existing animations (Emil Kowalski / Jakub Krehel / Jhey Tompkins) |
| [genjutsu](https://github.com/AThevon/genjutsu) | skill | 1.1k | 🟢 | 🤖🧩 | Design skills for motion, visual identity and whole websites across Web, Jetpack Compose and SwiftUI; shows the look and motion for approval before building, and audits model defaults |

<a id="task-design-icons"></a>
#### Icon libraries & icon design

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [icon-design](https://github.com/Jaksenc/icon-design) | skill | 1.2k | 🟢 | 🤖 | Single icon skill for Claude Code, Codex, and Cursor: matches your project’s existing icon system (Lucide, Heroicons, SF Symbols, Phosphor, etc.) to draw or refine icons. |
| [generate-icons](https://github.com/sergiobanhos/generate-icons) | skill | 406 | 🟢 | 🤖 | Agent skill that draws an original icon library matching your design system: it reads your tokens, fonts and current icons, fixes a style sheet, shows a small sample inside your UI, then draws the full set as SVG and builds React, Vue, Svelte, React Native or SVG output (plus sprite, CSS and a review catalog). Never copies paths from existing icon sets. Python 3.8+, standard library only. |

<a id="task-meta"></a>
### Meta

<a id="task-meta-collection"></a>
#### Other curated lists

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | list | 149.7k | 🟢 | — | 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source. |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | list | 148.4k | 🟢 | — | A collection of DESIGN.md files analysis by popular brand design systems. Drop one into your project and let coding agents generate a matching UI. |
| [ai-agent-book](https://github.com/bojieli/ai-agent-book) | list | 62.5k | 🟢 | 🤖 | 《深入理解 AI Agent：设计原理与工程实践》（李博杰 著）开源主仓库：全书正文、编译版 PDF 与按章配套代码 |
| [awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) | list | 31.5k | ⚪ | — | A list of AI autonomous agents |
| [awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | list | 16.2k | ⚪ | — | General curated Claude skills list |
| [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) | list | 4.4k | 🟢 | — | Curated list: 180 open-source video skills/toolkits for coding agents, by type, security-graded |
| [awesome-musicdsp](https://github.com/olilarkin/awesome-musicdsp) | list | 3.1k | ⚪ | — | A curated list of my favourite music DSP and audio programming resources |
| [OpenAudio](https://github.com/webprofusion/OpenAudio) | list | 2.9k | ⚪ | — | A list of open source audio software projects (Apps, Plugins and Libraries). Please contribute more links or open source your own plugins. |
| [awesome-python-scientific-audio](https://github.com/faroit/awesome-python-scientific-audio) | list | 1.7k | ⚪ | — |  Curated list of python software and packages related to scientific research in audio |
| [awesome-audio-dsp](https://github.com/BillyDM/awesome-audio-dsp) | list | 1.5k | ⚪ | — | My curated list of audio DSP and plugin development resources (Github fork) |
| [Claude-Code-Frontend-Design-Toolkit](https://github.com/wilwaldon/Claude-Code-Frontend-Design-Toolkit) | list | 1.5k | ⚪ | — | Skills, plugins, MCP, CLAUDE.md tricks for better frontends |
| [awesome-juce](https://github.com/sudara/awesome-juce) | list | 1.4k | 🟢 | — | A curated list of JUCE modules, templates, plugins, oh my! |
| [awesome-claude-design](https://github.com/rohitg00/awesome-claude-design) | list | 1.3k | 🟢 | — | DESIGN.md prompts by aesthetic family, skills, video teardowns |
| [awesome-ai-tools-for-ui](https://github.com/maxbogo/awesome-ai-tools-for-ui) | list | 1.1k | ⚪ | — | Broad AI-for-UI list (design subsection) |
| [awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice) | list | 595 | 🟢 | — | List of open-source TTS, voice cloning, and music generation models |
| [Awesome-Blender-Seedance-Workflow-Usecases](https://github.com/Evolink-AI/Awesome-Blender-Seedance-Workflow-Usecases) | list | 371 | ⚪ | 🔌 | Curated Blender + Seedance workflows for AI filmmaking: previs, camera control, Blender MCP, reference video, and agent-guided use cases. |
| [Skillry](https://github.com/yihui-dev/skillry-skills) 🏛 | skill | 12 | 🟠¹ | 🤖🔌⌨️🧩 | Curated Agent Skills marketplace and open-source starter pack (87 free creative skills on GitHub, 900+ full catalog on skillry.dev) for building websites, motion graphics, decks and images in Claude Code, Codex and Cursor via MCP or CLI |

<a id="watch"></a>
## Watch & deprecated

| Tool | Status | Why |
|---|---|---|
| [claudedesignskills](https://github.com/freshtechbro/claudedesignskills) | 👀 watch | no push for 403 days |

<a id="legend"></a>
## Legend

- **Agent:** 🤖 ships agent skill(s) · 🔌 MCP server · ⌨️ CLI · 📚 library / API · 🧩 plugin manifest (Claude / Codex / Cursor)
- **License:** 🟢 permissive / public domain · 🟡 copyleft (GPL/AGPL/MPL) · 🟠 custom: source-available, model licence or mixed — read terms · ⚪ not stated · ¹ commercial use conditional
- **Status:** 👀 watch · 💤 no push in 12+ months · 🗄️ archived · ⛔ deprecated (kept for reference)
- **Curator verdict:** 🏛 official (by the tool's authors) · 🎯 differentiated · ⚖️ borderline
- 🏠 made by the list maintainer (Gary Hsieh) · ⭐ GitHub stars, refreshed weekly · 🤗 Hugging Face-hosted

<a id="agents"></a>
## For AI agents

The whole list is one JSON file — point your agent at it instead of scraping this page.

```bash
curl -sL https://raw.githubusercontent.com/romanticamaj/awesome-ui-motion-skills/main/data/tools.json | jq '.tools[] | select(.tasks[] == "motion.web-animation") | {name, url, install, agent_score}'
```

Schema: [`schema/v3/tools.schema.json`](https://github.com/romanticamaj/awesome-hub-gh/blob/main/schema/v3/tools.schema.json) · Every entry has `tasks`, `interfaces`, `license.class`, `agent` and `usage` fields.

<a id="contributing"></a>
## Contributing

New tool? Open a [**New tool** issue](https://github.com/romanticamaj/awesome-hub-gh/issues/new?template=new-tool.yml) in the hub repo (pick list `motion`). A bot queues it and a human approves every addition and removal in the weekly review — see [GOVERNANCE.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/GOVERNANCE.md) and [CONTRIBUTING.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/CONTRIBUTING.md).

## License

List data and text: [CC0-1.0](LICENSE). Each listed project has its own license — check before use.

<sub>Generated by `scripts/generate.py` from `data/` on 2026-12-28. Do not edit by hand.</sub>
