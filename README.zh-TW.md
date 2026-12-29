<div align="center">

# 🌀 Awesome UI 動態與設計 Skill

**給 AI agent 的動態、動畫與 UI 設計 skill 精選索引**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![tools](https://img.shields.io/badge/tools-104-blue) ![license](https://img.shields.io/badge/data-CC0--1.0-lightgrey) ![updated](https://img.shields.io/badge/更新-2026--12--28-green) [![awesome-hub-gh](https://img.shields.io/badge/family-awesome--hub--gh-purple)](https://github.com/romanticamaj/awesome-hub-gh)

[English](README.md)

</div>

**依任務索引、機器可讀**的開源工具地圖。每筆資料都對照原始來源驗證過，附授權與 agent 支援資訊，並每週從 GitHub API 自動更新。資料檔：[`data/tools.json`](data/tools.json)。

> 屬於 **[awesome-hub-gh](https://github.com/romanticamaj/awesome-hub-gh)**——Gary Hsieh（[@romanticamaj](https://github.com/romanticamaj)）策展的 awesome 清單系列，共用同一套 schema 與審核流程： 🎬 [影片與動畫](https://github.com/romanticamaj/awesome-video-toolkit) · 🎵 [音樂生成](https://github.com/romanticamaj/awesome-music-gen-toolkit) · 🖼️ [影像生成](https://github.com/romanticamaj/awesome-image-gen-toolkit) · 🎙️ [聲音／TTS／語音控制](https://github.com/romanticamaj/awesome-voice-toolkit) · 🤖 [AI Agent 與基礎設施](https://github.com/romanticamaj/awesome-agent-toolkit) · 🎛️ [音訊開發與 DAW](https://github.com/romanticamaj/awesome-audio-dev-toolkit)

## 目錄

- [我想要…](#want)
- [依任務分類](#by-task)
  - [動態圖像](#task-motion)
  - [UI 設計](#task-ui)
  - [3D](#task-3d)
  - [設計與質感](#task-design)
  - [其他清單](#task-meta)
- [觀察中與已淘汰](#watch)
- [圖例](#legend)
- [給 AI agent 用](#agents)
- [參與貢獻](#contributing)

<a id="want"></a>
## 我想要…

- **動態圖像** — [網頁動畫（Motion／GSAP／捲動）](#task-motion-web-animation) (12) · [向量／Lottie 動畫](#task-motion-vector-lottie) (4)
- **UI 設計** — [手機／React Native 動態](#task-ui-mobile-motion) (5) · [Shader／生成式視覺](#task-ui-shaders) (7) · [設計系統與元件庫](#task-ui-design-system) (33) · [設計 Token](#task-ui-tokens) (6) · [設計轉程式／Figma 交付](#task-ui-figma-handoff) (4) · [原型與設計審查](#task-ui-prototyping) (9)
- **3D** — [網頁 3D](#task-3d-web) (3)
- **設計與質感** — [設計判斷／去 AI 味](#task-design-anti-slop) (23) · [動態原則與品味](#task-design-motion-principles) (6) · [Icon 圖庫與 Icon 設計](#task-design-icons) (2)
- **其他清單** — [其他精選清單](#task-meta-collection) (17)

<a id="by-task"></a>
## 依任務分類

<a id="task-motion"></a>
### 動態圖像

<a id="task-motion-web-animation"></a>
#### 網頁動畫（Motion／GSAP／捲動）

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [agentic-awesome-skills (scroll-experience)](https://github.com/sickn33/agentic-awesome-skills) 🎯 | skill | 55.5k | 🟢 | 🤖🧩 | 捲動驅動的體驗頁：釘選、拖曳播放、分段揭示 |
| [GSAP skills](https://github.com/greensock/gsap-skills) 🏛 | skill | 20.6k | 🟢 | 🤖🧩 | GSAP 官方 agent skills |
| [Transitions.dev](https://github.com/Jakubantalik/transitions.dev) ⚖️ | 風格包 | 8.4k | ⚪ | — | 常見網頁互動的轉場範例，複製即用 |
| [scroll-craft](https://github.com/nateherkai/scroll-craft) | skill | 6.8k | 🟢 | 🤖 | 打造高質感、沉浸式捲動網站的 agent skill，支援 Codex、Claude Code 等 |
| [papercraft](https://github.com/xikhar/papercraft) | skill | 5.4k | 🟢 | 🤖 | 做立體紙藝（pop-up）風格動畫、互動場景的 agent skill |
| [reanimate](https://github.com/NiazMorshed2007/reanimate) | skill | 4.4k | 🟢 | 🤖 | Claude Code skill：逐格逆向解析網站、錄影、MP4、GIF 或 Lottie 動畫，用你的程式碼重建並自動比對驗證 |
| [Papermorph](https://github.com/DozenTwelve/Papermorph) | skill | 3.5k | 🟢 | 🤖 | 把書變成有動畫、旁白、可互動網頁體驗的 skill |
| [scrolltide-ai-studio-skill](https://github.com/scrolltide/ai-studio-skill) | skill | 2.1k | 🟠¹ | 🤖 | 專做「滾動時會演出」網頁的 Claude skill（scroll film、多層視差與路徑動畫） |
| [claudedesignskills](https://github.com/freshtechbro/claudedesignskills) 🎯 👀 | skill | 1.6k | 🟢 | 🤖🧩 | Three.js／R3F／GSAP／Babylon／Motion／Lottie skill 合集 |
| [Motion.dev animations](https://github.com/199-biotechnologies/motion-dev-animations-skill) 🎯 | skill | 257 | 🟢 | 🤖 | Motion.dev 120fps 動畫：彈簧物理、捲動效果、手勢互動 |
| [animate-skill](https://github.com/delphi-ai/animate-skill) 🎯 | skill | 220 | ⚪ | 🤖 | 依 Emil Kowalski 課程規則做 Next.js／React 動畫 |
| [css-animation-skill](https://github.com/neonwatty/css-animation-skill) ⚖️ | skill | 19 | 🟢 | 🤖 | 自包含 HTML／CSS 動畫：導覽、展示、新手引導 |

<a id="task-motion-vector-lottie"></a>
#### 向量／Lottie 動畫

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Lottie (diffusionstudio)](https://github.com/diffusionstudio/lottie) 🎯 | skill | 5.9k | 🟢 | 🤖 | 產生可上線的 Lottie／dotLottie 動畫 |
| [pixel2motion](https://github.com/nolangz/pixel2motion) | skill | 2.8k | 🟢 | 🤖 | AI Logo 動畫 skill：把點陣 Logo 變成流暢的 SVG 動畫、HTML 示範與 GIF／影片預覽 |
| [line-art-animation](https://github.com/JDhruv14/line-art-animation) | skill | 1.8k | 🟢 | 🤖📚 | Claude skill＋TypeScript 套件：會走路、會互動的線稿墨水小人 SVG 元件，附日夜循環場景 |
| [claudedesignskills](https://github.com/freshtechbro/claudedesignskills) 🎯 👀 | skill | 1.6k | 🟢 | 🤖🧩 | Three.js／R3F／GSAP／Babylon／Motion／Lottie skill 合集 |

<a id="task-ui"></a>
### UI 設計

<a id="task-ui-mobile-motion"></a>
#### 手機／React Native 動態

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Emil Kowalski skills](https://github.com/emilkowalski/skills) | skill | 68.8k | 🟢 | 🤖🧩 | Emil Kowalski（Vercel、Linear）的設計師與工程師 skill 合集：emil-design-eng、apple-design、mobile-native、animate、animate-expo、gestures 等 |
| [Expo Skills](https://github.com/expo/skills) | skill | 4.5k | 🟢 | 🤖🧩 | Expo 官方 agent skill，用於開發、部署與除錯 Expo App，包含 expo-native-ui（原生質感畫面、Apple HIG 風格）與 expo-design-system |
| [Platform Design Skills](https://github.com/ehmo/platform-design-skills) | skill | 728 | 🟢 | 🤖 | 平台設計 skill 包：整理 450+ 條 Apple HIG、Material Design 3 與 WCAG 2.2 規範，iOS、iPadOS、macOS、watchOS、visionOS、tvOS、Android 與 Web 各一個 skill |
| [Software Mansion skills](https://github.com/software-mansion-labs/skills) 🏛 | skill | 318 | ⚪ | 🤖🧩 | 官方：Reanimated／Gesture Handler 作者出品，React Native 動畫、手勢、版面轉場 |
| [mobile-taste-skill](https://github.com/draftbit/mobile-taste-skill) | skill | 70 | 🟢 | 🤖🧩 | Draftbit 出品，React Native／Expo App 的去 AI 味設計品味：6 個 skill，涵蓋畫面建置、導覽規劃、設計系統、設計審查，以及單頁或整個 App 重設計 |

<a id="task-ui-shaders"></a>
#### Shader／生成式視覺

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [React Bits](https://github.com/DavidHDev/react-bits) 🎯 | 函式庫 | 55.2k | 🟠¹ | 📚 | 220+ 個免費 React 動態元件：文字特效、游標與 hover 互動、shader／粒子背景；每個都有 JS／TS、CSS／Tailwind 版本，用 shadcn CLI 安裝 |
| [liquid-glass](https://github.com/bilalgursen/liquid-glass) | 函式庫 | 8.4k | 🟢 | 🤖 | React 的開源玻璃質感控制元件：按鈕、開關、滑桿都是 WebGL 折射效果 |
| [shaders](https://github.com/shader-effects-inc/shaders) | 函式庫 | 6.3k | 🟢 | 🔌📚 | 給 React、Vue、Svelte、Solid、JS 與 Framer 用的 WebGPU shader 元件（附 MCP） |
| [Libraries.dev](https://github.com/Jakubantalik/Libraries.dev) 🏛 | 函式庫 | 5.7k | 🟠¹ | 🤖📚 | 九個即插即用的 UI 特效套件：液態金屬、果凍融合變形、邊框光束、思考光球、聲控光暈、像素馬賽克圖片載入等，主要給 React（其中一個只有 SwiftUI），附官方 agent skill |
| [Paper Shaders](https://github.com/paper-design/shaders) 🎯 | 函式庫 | 4.3k | 🟢 | 📚 | 零依賴的 canvas shader：動態背景、材質、遮罩特效 |
| [PixelCore](https://github.com/xikhar/pixelcore) | skill | 3.8k | 🟢 | 🤖 | 專做有光影、有層次、會動的像素藝術 Agent Skill（遊戲、無縫循環動畫、海報與 UI） |
| [cloud-lab](https://github.com/lovisdotio/cloud-lab) | 函式庫 | 1.0k | 🟢 | 📚 | WebGL 2 體積雲：可設種子的雲型、動態氣流與即時光照 |

<a id="task-ui-design-system"></a>
#### 設計系統與元件庫

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) ⚖️ | skill | 174.1k | 🟢 | 🤖🧩 | 有主見的 UI 風格／UX 規則包 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) | skill | 84.7k | 🟢 | 🤖 | 給 coding agent 的編輯風格圖表設計 skill，內含 54 種圖表類型 |
| [React Bits](https://github.com/DavidHDev/react-bits) 🎯 | 函式庫 | 55.2k | 🟠¹ | 📚 | 220+ 個免費 React 動態元件：文字特效、游標與 hover 互動、shader／粒子背景；每個都有 JS／TS、CSS／Tailwind 版本，用 shadcn CLI 安裝 |
| [stitch-skills](https://github.com/google-labs-code/stitch-skills) | skill | 19.1k | 🟢 | 🤖 | Google Stitch 官方 agent skills 與外掛合集（stitch-design／stitch-build／stitch-utilities），搭配 Stitch MCP 使用 |
| [AI Design Skills (Elaya)](https://github.com/elayadesign/ai-design-skills) | skill | 18.0k | 🟢 | 🤖 | 給 AI 寫程式工具的設計 skill：landing-page-design（需求訪談、頁面結構、轉換文案與完整視覺系統）與 figma-designer（含變數、樣式與元件的結構化 Figma 檔） |
| [apple-design-skill](https://github.com/dickwu/apple-design-skill) | skill | 10.2k | 🟢 | 🤖 | 依 Apple HIG 審查 UI/UX 的跨平台 skill（Flutter、Tauri、Electron、React Native） |
| [Cult UI](https://github.com/nolly-studio/cult-ui) 🎯 | 函式庫 | 8.3k | 🟢 | 📚 | 150+ 個免費的 shadcn/ui 動態元件：卡片、裝置外框、插圖、質感按鈕等，以 Tailwind CSS 與 Motion 打造；CLI 會把原始碼複製進你的專案 |
| [Motion-Primitives](https://github.com/ibelick/motion-primitives) ⚖️ | 函式庫 | 7.4k | 🟢 | ⌨️📚 | 30+ 個做微互動的動態元件：文字特效、變形對話框與彈出層、Dock、磁吸與聚光效果，以 Motion 與 Tailwind CSS 打造，複製即用 |
| [Interface Design](https://github.com/Dammyjay93/interface-design) | skill | 6.3k | 🟢 | 🤖🧩 | 針對儀表板、App、工具與後台（非行銷頁）的設計工程 skill：講究工藝、視覺方向，並跨對話記住設計決策以維持一致 |
| [Libraries.dev](https://github.com/Jakubantalik/Libraries.dev) 🏛 | 函式庫 | 5.7k | 🟠¹ | 🤖📚 | 九個即插即用的 UI 特效套件：液態金屬、果凍融合變形、邊框光束、思考光球、聲控光暈、像素馬賽克圖片載入等，主要給 React（其中一個只有 SwiftUI），附官方 agent skill |
| [Animate UI](https://github.com/imskyleen/animate-ui) 🏛 | 函式庫 | 5.6k | 🟠¹ | 🤖⌨️📚🧩 | 可直接替換 Radix UI、Base UI、React Aria（Vue 為 reka-ui）的動態版元件，以 Motion 打造；一行 CLI 就能讓已安裝的 shadcn/ui 元件動起來，並附官方 agent skill |
| [Expo Skills](https://github.com/expo/skills) | skill | 4.5k | 🟢 | 🤖🧩 | Expo 官方 agent skill，用於開發、部署與除錯 Expo App，包含 expo-native-ui（原生質感畫面、Apple HIG 風格）與 expo-design-system |
| [ibelick/skills](https://github.com/ibelick/skills) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | 給寫程式 agent 的 14 個 skill 合集：從網站抽出品味、把軟體拍成產品影片或照片、裝置外框、畫布比較、設計 token、介面清理、無障礙與動畫卡頓修復。用 `npx skills add ibelick/skills` 安裝。 |
| [ux-ui-agent-skills](https://github.com/plugin87/ux-ui-agent-skills) 🎯 | skill | 3.4k | 🟢 | 🤖🧩 | 三層 DTCG token＋42 元件＋WCAG 2.2＋138 套設計系統 |
| [affectUI](https://github.com/flohoeller/affectui) | 函式庫 | 3.0k | 🟢 | 🤖🔌📚 | 用於 AI agent 介面（工具呼叫、執行追蹤、審批）與一般應用程式的 React 元件庫，每個元件只有一個檔案，可用 shadcn CLI 或 MCP 安裝 |
| [Nothing Design Skill](https://github.com/dominikmartn/nothing-design-skill) ⚖️ | skill | 3.0k | 🟢 | 🤖 | Nothing 風格的單色、字體導向、工業感 UI |
| [Dashboard Design](https://github.com/abdiraimov-otabek/dashboard-design-skill) | skill | 1.7k | 🟢 | 🤖🧩 | Web 與 SwiftUI 儀表板 UI skill：KPI 卡片、圖表、日期選擇、排名清單、各種狀態與版面，最後用截圖做視覺檢查；整理自 127 個上線儀表板 |
| [Material Design 3](https://github.com/hamen/material-3-skill) 🎯 | skill | 1.7k | 🟢 | 🤖🧩 | Material Design 3：token、主題、30+ 元件、響應式、MD3 審查 |
| [Superdesign](https://github.com/superdesigndev/superdesign-skill) | skill | 1.2k | 🟢 | 🤖🧩 | 給 Claude Code、Cursor、Codex 的設計 skill：找設計方向、建立設計系統，透過 Superdesign CLI 在無限畫布上產出 UI、簡報與圖像 |
| [Mobile App UI/UX Design](https://github.com/ceorkm/mobile-app-ui-design) | skill | 782 | ⚪ | 🤖 | 適用 React Native、Flutter 與 SwiftUI 的行動 App UI/UX 設計 skill：五步驟設計流程、產業慣例、字體、60/30/10 配色與 8 點間距 |
| [Platform Design Skills](https://github.com/ehmo/platform-design-skills) | skill | 728 | 🟢 | 🤖 | 平台設計 skill 包：整理 450+ 條 Apple HIG、Material Design 3 與 WCAG 2.2 規範，iOS、iPadOS、macOS、watchOS、visionOS、tvOS、Android 與 Web 各一個 skill |
| [craft](https://github.com/diego3g/craft) | skill | 599 | 🟢 | 🤖🧩 | 給 AI agent 的設計 skill：/craft-setup 寫設計 brief，/craft 依你的設計系統設計含各種狀態的畫面並自我審查；支援 Paper、pen.dev、Figma、Penpot 或 HTML |
| [Material Design 3 UI/UX Skill](https://github.com/skydashnet/material-design-3-ui-skill) | skill | 520 | 🟢 | 🤖 | 用 Material Design 3、Material You 與 M3 Expressive 設計、審查與實作 UI 的 agent skill：無障礙、自適應版面與語意化 token |
| [generate-icons](https://github.com/sergiobanhos/generate-icons) | skill | 406 | 🟢 | 🤖 | Agent skill：照你的 design system 畫一整套原創 icon 圖庫。先讀你的 token、字體與現有 icon，定出風格表，把少量樣本放進你的 UI 給你確認，再畫出整套 SVG，並產出 React、Vue、Svelte、React Native 或 SVG（另附 sprite、CSS 與檢視目錄）。不會複製現有 icon 套件的路徑。只需 Python 3.8+ 標準函式庫。 |
| [naksha-studio](https://github.com/Adityaraj0421/naksha-studio) | skill | 360 | 🟢 | 🤖 | 給 Claude Code、Cursor 等的虛擬設計團隊：30 個角色、70 個指令與大量設計知識 |
| [dembrandt-skills](https://github.com/dembrandt/dembrandt-skills) | skill | 270 | 🟢 | 🤖🧩 | 把資深 UX 與設計系統知識包成約 45 個 skill（元件一致性、色彩、層次、App 框架、資料檢視），讓 agent 自動套用 |
| [Tailwind v4 + shadcn](https://github.com/secondsky/claude-skills) 🎯 | skill | 262 | 🟢 | 🤖🧩 | Tailwind v4＋shadcn/ui 實戰設定、深色模式、CSS 變數除錯 |
| [design-system-ops](https://github.com/murphytrueman/design-system-ops) 🎯 | skill | 247 | 🟢 | 🤖🧩 | 維護設計系統的日常營運工作 |
| [Shadcnblocks](https://github.com/masonjames/Shadcnblocks-Skill) 🎯 | skill | 39 | 🟢 | 🤖🧩 | 2,500+ shadcn/ui 區塊的選用、安裝與組合 |
| [Skillry](https://github.com/yihui-dev/skillry-skills) 🏛 | skill | 12 | 🟠¹ | 🤖🔌⌨️🧩 | 精選 Agent Skills 技能庫與開源精選包（GitHub 提供 87 個免費創意 skill，官網完整目錄超過 900 個），透過 MCP 或 CLI 讓 Claude Code、Codex、Cursor 直接產出網站、動態影像、簡報與圖片 |
| [shadcn-claude-skill](https://github.com/capraidev/shadcn-claude-skill) 🎯 | skill | 4 | 🟢 | 🤖 | 用 shadcn/ui＋Radix 做無障礙 Next.js 介面 |
| [Aceternity UI](https://ui.aceternity.com) 🏛 | 函式庫 | — | 🟠¹ | 🔌📚 | 200+ 個 React、Next.js、Tailwind CSS 與 Motion 動畫元件、區塊與落地頁模板（119+ 免費複製貼上元件），支援 shadcn CLI 與 Claude Code／Codex／Cursor MCP 安裝 |
| [Swiss Design System](https://swiss.ziki.boo/) ⚖️ | skill | — | ⚪ | 🤖 | 瑞士設計原則：無襯線字、嚴謹網格、克制配色（Tailwind） |

<a id="task-ui-tokens"></a>
#### 設計 Token

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [ibelick/skills](https://github.com/ibelick/skills) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | 給寫程式 agent 的 14 個 skill 合集：從網站抽出品味、把軟體拍成產品影片或照片、裝置外框、畫布比較、設計 token、介面清理、無障礙與動畫卡頓修復。用 `npx skills add ibelick/skills` 安裝。 |
| [ux-ui-agent-skills](https://github.com/plugin87/ux-ui-agent-skills) 🎯 | skill | 3.4k | 🟢 | 🤖🧩 | 三層 DTCG token＋42 元件＋WCAG 2.2＋138 套設計系統 |
| [Refactoring UI skill](https://github.com/edisonmbli/refactoring-ui-skill) | skill | 627 | 🟢 | 🤖🧩 | 非官方、取材自《Refactoring UI》一書的 Claude skill：網頁 UI 設計規則書與診斷層，含 151 條規則、設計 token 產生與 Tailwind 對應 |
| [design-system-ops](https://github.com/murphytrueman/design-system-ops) 🎯 | skill | 247 | 🟢 | 🤖🧩 | 維護設計系統的日常營運工作 |
| [no-slop-design](https://github.com/agshinrajabov/no-slop-design) | skill | 184 | 🟢 | 🤖🧩 | 讓 coding agent 先研究需求、用真實參考建立情緒板、設定設計 Token、遵守平台規範，最後為成果評分的設計 skill |
| [design-tokens-skill](https://github.com/ilikescience/design-tokens-skill) 🎯 | skill | 18 | 🟢 | 🤖 | 處理 DTCG 格式的設計 token |

<a id="task-ui-figma-handoff"></a>
#### 設計轉程式／Figma 交付

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [AI Design Skills (Elaya)](https://github.com/elayadesign/ai-design-skills) | skill | 18.0k | 🟢 | 🤖 | 給 AI 寫程式工具的設計 skill：landing-page-design（需求訪談、頁面結構、轉換文案與完整視覺系統）與 figma-designer（含變數、樣式與元件的結構化 Figma 檔） |
| [claude2figma](https://github.com/senlindesign/claude2figma) 🎯 | skill | 210 | 🟢 | 🤖🧩 | 強制 AI 遵守設計系統（Figma）：綁定 token、連結元件 |
| [claude-code-design-skills](https://github.com/scoobynko/claude-code-design-skills) ⚖️ | skill | 41 | 🟢 | 🤖 | Figma 轉程式的製作流程 |
| [figma-skill](https://github.com/nafiurrahmanniloy/figma-skill) 🎯 | skill | 2 | 🟢 | 🤖 | 通用 Figma 轉程式：瀏覽、抽 token、產生 7 種框架程式碼 |

<a id="task-ui-prototyping"></a>
#### 原型與設計審查

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Huashu Design 花叔設計](https://github.com/alchaincyf/huashu-design) 🎯 | skill | 32.9k | 🟢 | 🤖 | HTML 原生 skill：原型、簡報、動畫、設計審查 |
| [onlook](https://github.com/onlook-dev/onlook) | 應用程式 | 28.8k | 🟢 | 📚 | 給設計師的開源 AI 設計工具：視覺化編輯真實的 React 程式碼 |
| [ibelick/skills](https://github.com/ibelick/skills) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | 給寫程式 agent 的 14 個 skill 合集：從網站抽出品味、把軟體拍成產品影片或照片、裝置外框、畫布比較、設計 token、介面清理、無障礙與動畫卡頓修復。用 `npx skills add ibelick/skills` 安裝。 |
| [tastelab](https://github.com/PostHog/tastelab) | MCP | 809 | ⚪ | 🔌 | PostHog 的本地 MCP server，用來校正設計品味：coding agent 遇到 UI、動效或文案決策時，會並排顯示草圖讓你挑選或修改 |
| [Origami Studio](https://github.com/facebookincubator/origami-oss) | 應用程式 | 690 | 🟢 | — | Meta 開源的 macOS Origami Studio：在畫布上排版 UI，並在節點編輯器串接手勢、邏輯與動畫，製作互動產品原型 |
| [craft](https://github.com/diego3g/craft) | skill | 599 | 🟢 | 🤖🧩 | 給 AI agent 的設計 skill：/craft-setup 寫設計 brief，/craft 依你的設計系統設計含各種狀態的畫面並自我審查；支援 Paper、pen.dev、Figma、Penpot 或 HTML |
| [no-slop-ui](https://github.com/LeoStehlik/no-slop-ui) | skill | 514 | 🟢 | 🤖 | 用於儀表板、表單與表格的前端設計及審查 skill，透過檢查清單找出不易發現的操作、難讀的內容與響應式版面問題 |
| [HTML Canvas](https://github.com/tt-a1i/html-canvas) | 應用程式 | 305 | 🟢 | 🤖⌨️ | 在本地畫布上並排比較互動式 HTML 原型，並把標記的回饋交給 coding agent；附 agent skill |
| [design-anti-slop](https://github.com/prathameshagrawal/design-anti-slop) | skill | 244 | ⚪ | 🤖 | 偵測並修正 25 種常見的 AI 制式設計模式，涵蓋視覺、結構與概念層面，可在生成前提問或審查既有設計 |

<a id="task-3d"></a>
### 3D

<a id="task-3d-web"></a>
#### 網頁 3D

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [scroll-world](https://github.com/oso95/scroll-world) | skill | 12.0k | 🟢 | 🤖 | 把任何品牌變成可捲動 3D 世界登陸頁的 skill |
| [threejs-skills](https://github.com/CloudAI-X/threejs-skills) 🎯 | skill | 5.8k | 🟢 | 🤖 | Three.js 場景、材質、動畫模式 |
| [claudedesignskills](https://github.com/freshtechbro/claudedesignskills) 🎯 👀 | skill | 1.6k | 🟢 | 🤖🧩 | Three.js／R3F／GSAP／Babylon／Motion／Lottie skill 合集 |

<a id="task-design"></a>
### 設計與質感

<a id="task-design-anti-slop"></a>
#### 設計判斷／去 AI 味

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Frontend Design (Anthropic)](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) 🏛 | skill | 212.9k | ⚪ | 🤖🧩 | 官方（Anthropic）：強迫做出有意識的美感選擇、禁用爛大街字型 |
| [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) ⚖️ | skill | 174.1k | 🟢 | 🤖🧩 | 有主見的 UI 風格／UX 規則包 |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) 🎯 | skill | 134.4k | ⚪ | 🤖 | 開源 SKILL.md，讓 agent 不再做出千篇一律的前端 |
| [Impeccable](https://github.com/pbakaus/impeccable) ⚖️ | skill | 131.9k | ⚪ | 🤖 | 20 個設計指令：字體、間距、視覺層級 |
| [Hallmark](https://github.com/Nutlope/hallmark) | skill | 73.3k | 🟢 | 🤖🧩 | 反「AI 味」設計 skill（Claude Code／Cursor／Codex） |
| [Emil Kowalski skills](https://github.com/emilkowalski/skills) | skill | 68.8k | 🟢 | 🤖🧩 | Emil Kowalski（Vercel、Linear）的設計師與工程師 skill 合集：emil-design-eng、apple-design、mobile-native、animate、animate-expo、gestures 等 |
| [unslop](https://github.com/heydamir/unslop) | skill | 34.6k | 🟢 | 🤖🧩 | 把「一看就是 AI 做的」介面重新設計得像人做的 Claude skill |
| [unslop-anything](https://github.com/erkamyaman/unslop-anything) | skill | 5.3k | 🟢 | 🤖🧩 | 找出並修正行動 App、網頁 App 與網站上「一看就是 AI 做的」UI/UX：先評分、清除 AI 痕跡，也能改成 Material 3 或 Apple HIG 風格 |
| [Make Interfaces Feel Better](https://github.com/jakubkrehel/make-interfaces-feel-better) 🎯 | skill | 4.7k | 🟢 | 🤖 | 讓介面更好用的小細節（設計工程） |
| [ibelick/skills](https://github.com/ibelick/skills) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | 給寫程式 agent 的 14 個 skill 合集：從網站抽出品味、把軟體拍成產品影片或照片、裝置外框、畫布比較、設計 token、介面清理、無障礙與動畫卡頓修復。用 `npx skills add ibelick/skills` 安裝。 |
| [unslop-ui](https://github.com/felipebasurto/unslop-ui) | skill | 1.4k | 🟢 | 🤖🧩 | 清除 UI 文案、圖表與儀表板裡的 AI 痕跡：標題上方小標籤、裝飾性編號、多餘說明、裝飾 icon、徽章與狀態圓點 |
| [Superdesign](https://github.com/superdesigndev/superdesign-skill) | skill | 1.2k | 🟢 | 🤖🧩 | 給 Claude Code、Cursor、Codex 的設計 skill：找設計方向、建立設計系統，透過 Superdesign CLI 在無限畫布上產出 UI、簡報與圖像 |
| [StyleSeed](https://github.com/bitjaru/styleseed) ⚖️ | skill | 1.1k | 🟢 | 🤖🧩 | 設計判斷的 slash 指令 skill：一致性、層級、UX 文案 |
| [genjutsu](https://github.com/AThevon/genjutsu) | skill | 1.1k | 🟢 | 🤖🧩 | 處理動效、視覺識別與整站設計的 skill，支援 Web、Jetpack Compose 與 SwiftUI；動手前先展示外觀與動效讓你確認，並檢查 AI 模型的預設套路 |
| [tastelab](https://github.com/PostHog/tastelab) | MCP | 809 | ⚪ | 🔌 | PostHog 的本地 MCP server，用來校正設計品味：coding agent 遇到 UI、動效或文案決策時，會並排顯示草圖讓你挑選或修改 |
| [Unprompted](https://github.com/mocasus/unprompted) | skill | 749 | 🟢 | 🤖🔌 | 給 coding agent 的 anti-slop 網頁設計引擎：40 條工藝規則與 7 個漸進式 skills，涵蓋 UI、文案、無障礙與行動版 |
| [Refactoring UI skill](https://github.com/edisonmbli/refactoring-ui-skill) | skill | 627 | 🟢 | 🤖🧩 | 非官方、取材自《Refactoring UI》一書的 Claude skill：網頁 UI 設計規則書與診斷層，含 151 條規則、設計 token 產生與 Tailwind 對應 |
| [Redesign Skill](https://github.com/elayadesign/redesign-skill) | skill | 602 | 🟢 | 🤖 | 既有網站的設計審查：找出套版感、缺少的互動狀態與粗糙程式碼，直接原地修正，不重寫整個專案 |
| [no-slop-ui](https://github.com/LeoStehlik/no-slop-ui) | skill | 514 | 🟢 | 🤖 | 用於儀表板、表單與表格的前端設計及審查 skill，透過檢查清單找出不易發現的操作、難讀的內容與響應式版面問題 |
| [design-anti-slop](https://github.com/prathameshagrawal/design-anti-slop) | skill | 244 | ⚪ | 🤖 | 偵測並修正 25 種常見的 AI 制式設計模式，涵蓋視覺、結構與概念層面，可在生成前提問或審查既有設計 |
| [SwiftUI Design Skill](https://github.com/Wholiver/swiftui-design-skill) | skill | 227 | 🟢 | 🤖 | SwiftUI 設計 skill：6 條去 AI 味鐵則、設計方向諮詢、品牌素材規範與五面向審查 |
| [no-slop-design](https://github.com/agshinrajabov/no-slop-design) | skill | 184 | 🟢 | 🤖🧩 | 讓 coding agent 先研究需求、用真實參考建立情緒板、設定設計 Token、遵守平台規範，最後為成果評分的設計 skill |
| [mobile-taste-skill](https://github.com/draftbit/mobile-taste-skill) | skill | 70 | 🟢 | 🤖🧩 | Draftbit 出品，React Native／Expo App 的去 AI 味設計品味：6 個 skill，涵蓋畫面建置、導覽規劃、設計系統、設計審查，以及單頁或整個 App 重設計 |

<a id="task-design-motion-principles"></a>
#### 動態原則與品味

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Emil Kowalski skills](https://github.com/emilkowalski/skills) | skill | 68.8k | 🟢 | 🤖🧩 | Emil Kowalski（Vercel、Linear）的設計師與工程師 skill 合集：emil-design-eng、apple-design、mobile-native、animate、animate-expo、gestures 等 |
| [PixelFX](https://github.com/patch-gg/pixelfx) | skill | 14.4k | 🟢 | 🤖📚 | 244 個像素風特效與動畫（每段都是一小段程式），可即時預覽、改色與匯出 sprite sheet，並附 Claude Code skill |
| [motion-design-skill](https://github.com/LottieFiles/motion-design-skill) 🏛 | skill | 5.2k | 🟢 | 🤖 | 給 AI agent 的動態設計原則（時機、緩動、編排、迪士尼動畫原則） |
| [ibelick/skills](https://github.com/ibelick/skills) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | 給寫程式 agent 的 14 個 skill 合集：從網站抽出品味、把軟體拍成產品影片或照片、裝置外框、畫布比較、設計 token、介面清理、無障礙與動畫卡頓修復。用 `npx skills add ibelick/skills` 安裝。 |
| [design-motion-principles](https://github.com/kylezantos/design-motion-principles) 🎯 | skill | 1.8k | 🟢 | 🤖 | 有目的地做動畫，或審查既有動畫（整理自 Emil Kowalski 等人） |
| [genjutsu](https://github.com/AThevon/genjutsu) | skill | 1.1k | 🟢 | 🤖🧩 | 處理動效、視覺識別與整站設計的 skill，支援 Web、Jetpack Compose 與 SwiftUI；動手前先展示外觀與動效讓你確認，並檢查 AI 模型的預設套路 |

<a id="task-design-icons"></a>
#### Icon 圖庫與 Icon 設計

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [icon-design](https://github.com/Jaksenc/icon-design) | skill | 1.2k | 🟢 | 🤖 | 給 Claude Code／Codex／Cursor 的單一 icon skill：比對專案現有 icon 風格（Lucide、Heroicons、SF Symbols 等）補畫或修正圖示 |
| [generate-icons](https://github.com/sergiobanhos/generate-icons) | skill | 406 | 🟢 | 🤖 | Agent skill：照你的 design system 畫一整套原創 icon 圖庫。先讀你的 token、字體與現有 icon，定出風格表，把少量樣本放進你的 UI 給你確認，再畫出整套 SVG，並產出 React、Vue、Svelte、React Native 或 SVG（另附 sprite、CSS 與檢視目錄）。不會複製現有 icon 套件的路徑。只需 Python 3.8+ 標準函式庫。 |

<a id="task-meta"></a>
### 其他清單

<a id="task-meta-collection"></a>
#### 其他精選清單

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | 清單 | 149.7k | 🟢 | — | 100 多個開源的 AI agent、agent skill 與 RAG 應用 |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 清單 | 148.4k | 🟢 | — | 知名品牌設計系統的 DESIGN.md 合集，丟進專案就能讓 agent 照著做 UI |
| [ai-agent-book](https://github.com/bojieli/ai-agent-book) | 清單 | 62.5k | 🟢 | 🤖 | 《深入理解 AI Agent：設計原理與工程實踐》開源書：全文、PDF 與各章範例程式 |
| [awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) | 清單 | 31.5k | ⚪ | — | 自主 AI agent 清單 |
| [awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | 清單 | 16.2k | ⚪ | — | 綜合性 Claude skills 精選清單 |
| [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) | 清單 | 4.4k | 🟢 | — | 精選清單：180 個讓 coding agent 做影片的開源 skill，依類型分、附安全評級 |
| [awesome-musicdsp](https://github.com/olilarkin/awesome-musicdsp) | 清單 | 3.1k | ⚪ | — | 音樂 DSP 與音訊程式設計資源精選 |
| [OpenAudio](https://github.com/webprofusion/OpenAudio) | 清單 | 2.9k | ⚪ | — | 開源音訊軟體清單（應用程式、外掛與函式庫） |
| [awesome-python-scientific-audio](https://github.com/faroit/awesome-python-scientific-audio) | 清單 | 1.7k | ⚪ | — | 音訊科學研究相關的 Python 軟體與套件精選 |
| [awesome-audio-dsp](https://github.com/BillyDM/awesome-audio-dsp) | 清單 | 1.5k | ⚪ | — | 音訊 DSP 與外掛開發資源精選 |
| [Claude-Code-Frontend-Design-Toolkit](https://github.com/wilwaldon/Claude-Code-Frontend-Design-Toolkit) | 清單 | 1.5k | ⚪ | — | 更好前端的 skill、外掛、MCP 與 CLAUDE.md 技巧合集 |
| [awesome-juce](https://github.com/sudara/awesome-juce) | 清單 | 1.4k | 🟢 | — | JUCE 模組、範本與外掛精選 |
| [awesome-claude-design](https://github.com/rohitg00/awesome-claude-design) | 清單 | 1.3k | 🟢 | — | 依美學風格分類的 DESIGN.md 提示詞、skill、影片拆解 |
| [awesome-ai-tools-for-ui](https://github.com/maxbogo/awesome-ai-tools-for-ui) | 清單 | 1.1k | ⚪ | — | 廣泛的 AI UI 工具清單（含設計分類） |
| [awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice) | 清單 | 595 | 🟢 | — | 開源 TTS、聲音複製與音樂生成模型清單 |
| [Awesome-Blender-Seedance-Workflow-Usecases](https://github.com/Evolink-AI/Awesome-Blender-Seedance-Workflow-Usecases) | 清單 | 371 | ⚪ | 🔌 | Blender + Seedance 的 AI 拍片工作流精選：預視、運鏡控制、Blender MCP、參考影片與 agent 引導用法 |
| [Skillry](https://github.com/yihui-dev/skillry-skills) 🏛 | skill | 12 | 🟠¹ | 🤖🔌⌨️🧩 | 精選 Agent Skills 技能庫與開源精選包（GitHub 提供 87 個免費創意 skill，官網完整目錄超過 900 個），透過 MCP 或 CLI 讓 Claude Code、Codex、Cursor 直接產出網站、動態影像、簡報與圖片 |

<a id="watch"></a>
## 觀察中與已淘汰

| 工具 | 狀態 | 原因 |
|---|---|---|
| [claudedesignskills](https://github.com/freshtechbro/claudedesignskills) | 👀 watch | no push for 403 days |

<a id="legend"></a>
## 圖例

- **Agent：** 🤖 附 agent skill · 🔌 MCP 伺服器 · ⌨️ 指令列 · 📚 函式庫／API · 🧩 外掛設定檔（Claude／Codex／Cursor）
- **授權：** 🟢 寬鬆授權／公眾領域 · 🟡 Copyleft（GPL／AGPL／MPL） · 🟠 自訂授權：原始碼可見、模型授權或混合，請讀條款 · ⚪ 未標示 · ¹ 商用有條件
- **狀態：** 👀 觀察中 · 💤 超過 12 個月沒更新 · 🗄️ 已封存 · ⛔ 已淘汰（保留參考）
- **策展評語：** 🏛 官方出品 · 🎯 有獨特價值 · ⚖️ 邊緣（與基礎模型能力重疊）
- 🏠 清單維護者 Gary Hsieh 自己做的 · ⭐ GitHub 星數，每週更新 · 🤗 放在 Hugging Face

<a id="agents"></a>
## 給 AI agent 用

整份清單就是一個 JSON 檔，直接給 agent 讀，不用爬這個頁面。

```bash
curl -sL https://raw.githubusercontent.com/romanticamaj/awesome-ui-motion-skills/main/data/tools.json | jq '.tools[] | select(.tasks[] == "motion.web-animation") | {name, url, install, agent_score}'
```

Schema: [`schema/v3/tools.schema.json`](https://github.com/romanticamaj/awesome-hub-gh/blob/main/schema/v3/tools.schema.json) · 每筆資料的 `tasks`、`interfaces`、`license.class`、`agent`、`usage` 都是固定欄位。

<a id="contributing"></a>
## 參與貢獻

想推薦新工具？到 hub repo 開一個 [**New tool** issue](https://github.com/romanticamaj/awesome-hub-gh/issues/new?template=new-tool.yml)（清單選 `motion`）。機器人會排進佇列，每一筆新增與移除都由真人在每週審核時決定，詳見 [GOVERNANCE.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/GOVERNANCE.md) 與 [CONTRIBUTING.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/CONTRIBUTING.md)。

## 授權

清單資料與文字採 [CC0-1.0](LICENSE)。各專案有自己的授權，使用前請自行確認。

<sub>Generated by `scripts/generate.py` from `data/` on 2026-12-28. Do not edit by hand.</sub>
