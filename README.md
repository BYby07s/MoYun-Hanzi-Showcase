# 墨韵智游 · MoYun Ink — HSK Radical Mastery

> 面向海外汉语学习者的交互式汉字学习小游戏
> An interactive Hanzi-learning mini-game for overseas Chinese learners

[![Made with Vanilla JS](https://img.shields.io/badge/Vanilla-JS-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Hanzi Writer](https://img.shields.io/badge/Stroke%20Animation-Hanzi%20Writer-2E7D32)](https://hanziwriter.org/)
[![License: Showcase Only](https://img.shields.io/badge/License-Showcase%20Only-lightgrey)](#acknowledgements--copyright)

**[▶ 点击在线体验 / Live Demo](https://moyun-hsk.netlify.app/)**
---

## Project Overview / 项目概览

**MoYun Ink (HSK Radical Mastery)** is a zero-dependency, browser-based interactive learning game that helps overseas Chinese learners build Hanzi literacy through **radical recognition, stroke tracing, and word synthesis**. It ships as a curated curriculum of **24 scrolls / 180 characters** covering **HSK 1–3**, wrapped in a Song-dynasty-inspired rice-paper minimalist interface.

**墨韵智游** 是一款零依赖、纯浏览器运行的交互式汉字学习小游戏。它以「部首认知 → 笔顺跟写 → 二字成词」的学习闭环，帮助海外汉语学习者系统掌握 **HSK 1–3 的 24 卷 / 180 个核心汉字**，界面采用宋韵宣纸极简美学。

本项目为 **某高校国际交流合作项目** 的交付成果。

The whole experience runs from a single `index.html` — no build step, no server, no framework install.Runs in browser with zero backend dependency
---

## Project Status / 项目状态

- 已上线并完成交付验收，支持面试现场演示。

---

## Core Features / 核心功能亮点

1. **卷轴式游戏化关卡（Scroll-based level design）**
   HSK 1–3 被拆解为 24 个可闯关「卷轴」，每卷聚焦一个部首与字族主题（如 亻 Person / 木 Wood / 氵 Water / 讠 Speech）。大厅以卷轴卡与部首图鉴驱动选关，形成清晰的学习推进节奏。

2. **三阶段交互学习闭环（3-phase gameplay loop）**
   每一卷内按真实代码实现三个阶段：**阶段一「天降辨析」**（限时字义判别）、**阶段二「墨迹跟写」**（米字格内笔顺跟写）、**阶段三「双字成词」**（词义补全交互），最后进入通关结算页，将练习结果沉淀为星级与掌握词汇。

3. **交互式笔画跟写（Interactive stroke tracing）**
   基于 Hanzi Writer 提供笔顺演示与逐笔判定：米字格里支持「笔画演示（Demo）」与「描红跟写（Trace）」两种模式，写错即时反馈，并可对任意汉字生成练习画布。

4. **生命力与星级激励机制（Lives & star motivation）**
   每卷开局 3 点生命值，答错扣血；结算按剩余生命换算为 ★3 / ★2 / ★1，配合发音与音效反馈，形成类 Duolingo 的轻量成瘾循环。

5. **字帖工作室与 AI 助教（Copybook Studio & AI Tutor）**
   独立字帖工作台呈现汉字本体、拼音、部首、笔画、巧记口诀与关联 HSK 词语；内嵌 AI 助教支持「字形溯源 / 记忆口诀 / 例句」三类引导提问，并内置离线兜底讲解，无网络时仍可用。

6. **学习档案与易错本（Student Pass & mistake notebook）**
   所有进度、已收集汉字、易错字通过浏览器本地存储自动保存，形成可回看的「学员档案 / 图鉴 / 错字本」，无需注册登录。

---

## Screenshots / 界面截图

> 以下为产品真实整页截图，聚焦核心学习闭环（大厅入口 + 三阶段交互）。

| 大厅与卷轴 | 天降辨析 |
| :---: | :---: |
| ![大厅与卷轴](./screenshots/02-大厅与卷轴.png) | ![辨析练习](./screenshots/03-辨析练习.png) |
| *大厅首页与卷轴选关* | *阶段一 · 限时字义判别* |

| 墨迹跟写 | 双字成词 |
| :---: | :---: |
| ![笔顺跟写](./screenshots/04-笔顺跟写.png) | ![组词补全](./screenshots/05-组词补全.png) |
| *阶段二 · 米字格笔顺跟写* | *阶段三 · 词义补全成词* |

---

## Tech Stack / 技术栈

| 层 | 实际采用 |
| --- | --- |
| 页面结构 | 原生 HTML5 单页（`index.html`） |
| 样式 | 原生 CSS + Tailwind CSS（CDN 引入） |
| 交互逻辑 | 原生 JavaScript（ES6+，无框架、无构建工具） |
| 笔画引擎 | [Hanzi Writer](https://hanziwriter.org/) `3.5`（jsDelivr CDN） |
| 音效 | Web Audio API（自研 `SoundSynth` 墨滴音阶） |
| 发音 | 浏览器 Web Speech API（`speechSynthesis`） |
| 数据层 | `vocab.js`（`window.VOCAB_DATA`）+ `hsk_fields.json` |
| 本地持久化 | `localStorage`（进度 / 图鉴 / 易错本） |
| 运行方式 | 双击 `index.html` 即可运行，无需 Node.js 或本地服务 |

**浏览器支持：** Chrome / Edge / Safari（推荐最新版本）。

---

## Project Structure / 目录结构（本展示仓库）

```
github-showcase/
├── README.md                        # 本文件：产品展示说明
├── docs/
│   └── PRD.md                       # 极简产品需求文档
└── screenshots/                     # 产品真实整页截图（4 张 · 核心闭环）
```

📄 详细产品需求见 [docs/PRD.md](./docs/PRD.md)。

> ⚠️ 本仓库仅作**产品展示与文档归档**，不包含业务源码与美术原图。

---

<a id="acknowledgements--copyright"></a>

## Acknowledgements & Copyright / 致谢与版权

- **Stroke animation powered by Hanzi Writer (MIT License).**
  Hanzi Writer is an open-source library for Chinese character stroke animation and quizzing, licensed under the MIT License. See <https://hanziwriter.org/>.
- 界面样式通过 Tailwind CSS CDN 引入，遵循其相应开源许可。
- 发音能力由浏览器原生 Web Speech API 提供。

> **本项目业务源码与美术 IP 形象版权归原设计者及项目团队所有，本公开仓库仅作产品展示与文档归档，未经授权禁止二次商用或分发。**
>
> **The business source code and character/IP artwork of this project are the property of the original designer and project team. This public repository is for product showcase and documentation archival purposes only. Unauthorized commercial use or redistribution is prohibited.**

© 2026 MoYun Ink Project Team. All rights reserved.
