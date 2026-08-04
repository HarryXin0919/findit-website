<div align="center">

<img src="assets/banner.svg" alt="FindItem · 寻物 — Open-source Smart Parts Locator" width="820">

# FindItem · 寻物

**Scan · beep · find — open-source smart parts locator**
**扫码、响铃、定位 —— 开源智能零件查找系统**

[![Official case study](https://img.shields.io/badge/official-case%20study-61C4E3?style=flat-square&labelColor=0B0E11)](https://harryxin.com/projects/finditem)
[![GitHub Pages mirror](https://img.shields.io/badge/mirror-GitHub%20Pages-8B949E?style=flat-square&labelColor=0B0E11&logo=github&logoColor=white)](https://harryxin0919.github.io/findit-website/)
[![Pages deploy](https://img.shields.io/github/deployments/HarryXin0919/findit-website/github-pages?style=flat-square&label=pages&labelColor=0B0E11&color=2ea44f)](https://github.com/HarryXin0919/findit-website/deployments)
[![License: MIT](https://img.shields.io/badge/license-MIT-61C4E3?style=flat-square&labelColor=0B0E11)](LICENSE)

🌐 **Official case study / 正式案例页**: <https://harryxin.com/projects/finditem>

🪞 **GitHub Pages mirror / 备用镜像**: <https://harryxin0919.github.io/findit-website/>

</div>

---

## 🎯 About / 关于项目

**EN** — FindItem is an **open-source** smart parts locator. The completed V1 is a one-bin ESP32-C3 reference prototype using an LED, buzzer, and MQTT command. The school target is about 30 bins in a 3 rows × 10 layout; central and row-organized control are still under evaluation.

This repository is the independent **GitHub Pages mirror** of the project page. Its interaction is a static demo: it does not connect to MQTT, FastAPI, WebUSB, the school network, or physical hardware.

**中文** — 一个**开源**的智能零件定位系统。已完成的 V1 是单箱 ESP32-C3 参考原型，使用 LED、蜂鸣器与 MQTT 指令。学校目标现场约 30 箱，布局为 3 排 × 10；集中式与分排式控制仍在评估。

本仓库是项目页的独立 **GitHub Pages 备用镜像**。页面交互仅为静态模拟，不连接 MQTT、FastAPI、WebUSB、学校网络或实体设备。

> The canonical URL is the portfolio case study above. Mirror navigation, relative asset paths, Google Fonts, and standalone storage keys intentionally remain independent from the `harryxin.com` integration.
>
> canonical 指向上方正式案例页；镜像的导航、相对资源路径、Google Fonts 与独立存储键保持自己的发布配置，不应直接被主站文件覆盖。

---

## ✨ Features / 核心功能

| Feature / 功能 | EN | 中文 |
|---|---|---|
| 🔍 **Smart Search / 关键词搜索** | Keyword match by name, model, or category — simple substring search | 按名称、型号或类别关键词匹配，简单子串搜索 |
| 👥 **Multi-user / 多人并发** | *(Planned)* Up to 7 simultaneous users, unique LED color + beep rhythm per user | *(规划中)* 最多 7 人同时查找，每人独立 LED 颜色 + 蜂鸣节奏 |
| 🔐 **Feishu Login / 飞书登录** | *(Planned)* OAuth 2.0 sign-in | *(规划中)* OAuth 2.0 身份验证 |
| 🔋 **Battery Monitor / 电量监控** | *(Planned)* Real-time voltage check, auto Feishu alerts on low battery | *(规划中)* 实时电压检测，低电量自动飞书通知管理员 |
| 📦 **Parts Management / 零件管理** | *(Planned)* Admin CRUD dashboard, max 3 part types per bin | *(规划中)* 管理员后台 CRUD，每个箱子最多 3 种零件 |

---

## 🛠 Tech Stack / 技术栈

### Frontend (this repo) / 前端(本仓库)

**EN**
- Pure **HTML5 + inline CSS + vanilla JavaScript** — zero dependencies, zero build step
- Fonts: **Sora**, **IBM Plex Sans / Mono** (Latin) + **Noto Sans SC** (CJK), loaded via Google Fonts
- Dual themes: dark / light, **auto-switched by visitor's local time** (light from 7:00 to 19:00, dark otherwise)
- Bilingual (EN / 中文) with seamless in-page toggle
- Fully responsive, mobile-friendly
- Accent colors: `#61C4E3` (cyan) on dark surfaces, `#0A7099` (deep cyan) on light surfaces

**中文**
- 纯 **HTML5 + 内联 CSS + Vanilla JavaScript**,零依赖、零构建步骤
- 字体:**Sora**、**IBM Plex Sans / Mono**(英文)+ **思源黑体 Noto Sans SC**(中文),通过 Google Fonts 加载
- 深 / 浅双主题,**按访客本地时间自动切换**(7:00–19:00 浅色,其余深色)
- 中英双语,页面内无刷新切换
- 完整响应式,适配手机
- 主色:`#61C4E3` 青蓝(深色面)/ `#0A7099` 深青(白昼面)

### Hardware + Backend / 硬件 + 后端
- Completed reference prototype: 1 × ESP32-C3 + LED + buzzer + MQTT
- Planned school site: about 30 bins · 3 rows × 10 · topology still under evaluation
- Board/expander-only estimates: ¥360 per-bin nodes · ¥76 central minimum · ¥108 one expander per row · ¥132 three row controllers
- Estimates exclude LEDs, buzzers, power, harnesses, connectors, and installation
- Persistent DB, admin console, Feishu integration — planned / 规划中

---

## 📁 File Structure / 文件结构

```text
findit-website/
├── index.html        # Main page / 主页(~2200 lines, inline <style> + <script>)
├── features.js       # Feature & step modal data + logic / 功能/步骤弹窗数据与逻辑
├── assets/
│   └── banner.svg    # README banner / 自述文件横幅
├── LICENSE           # MIT
├── .gitignore
└── README.md         # This file / 本文件
```

> Section backgrounds use pure CSS gradients (no photos), so the site ships with
> zero raster image assets — fast to load and light to clone.
> 区块背景为纯 CSS 渐变(无照片),整站不含位图资源,加载快、克隆轻。

---

## 🚀 Local Development / 本地开发

**EN** — No build step required. Just open `index.html` in any modern browser:

**中文** — 无需任何构建工具,**双击 `index.html` 用浏览器打开**即可:

```powershell
# Windows
cd path\to\findit-website
start index.html

# macOS / Linux
open index.html      # macOS
xdg-open index.html  # Linux
```

After editing `index.html`, refresh your browser to see changes.
修改 `index.html` 后,刷新浏览器即可看到效果。

### Where to edit what / 想改什么 → 改哪

| Want to change / 想改 | File / 文件 | Search for / 搜索 |
|---|---|---|
| Hero headline / Hero 大标题 | `index.html` | `hero_h1:` (in both zh + en dicts) |
| Stat numbers / 数据(30 箱、3 排...) | `index.html` | `<div class="stat-num">` |
| 3-step explanation / 三步说明 | `index.html` | `step1_title:` etc. |
| Feature cards / 功能卡 | `index.html` | `feat1_title:` etc. |
| **01/02/03 step modals** / **步骤详情弹窗** | `features.js` | `stepDetails` |
| **Feature modals / 功能详情弹窗** | `features.js` | `featureDetails` |
| Roadmap phases / 路线图 | `index.html` | `tl-item` |
| Brand color / fonts / 主色 / 字体 | `index.html` | `:root {` |
| Background visuals / 背景视觉 | pure CSS gradients / 纯 CSS 渐变 | n/a / 无位图资源 |

### About bilingual content / 关于双语文案

**EN** — All user-facing copy lives in two dictionaries at the bottom of `index.html`:

**中文** — 所有用户可见的文案都在 `index.html` 底部的两个字典里:

```javascript
const zh = { hero_h1: '...', ... };
const en = { hero_h1: '...', ... };
```

⚠️ **Both must be updated** when changing copy — otherwise switching language will reveal the old text.
⚠️ 改文案时**两个都要改**,否则切语言时会露出旧文本。

---

## 📤 Deployment / 部署

**EN** — **GitHub Pages auto-deploys** from the `main` branch root. Whatever you push goes live:

**中文** — **GitHub Pages 自动部署**——`main` 分支根目录直接被构建,推什么发什么:

The mirror remains deployable here, while `<link rel="canonical">` and `og:url` point to `https://harryxin.com/projects/finditem`.
镜像继续在 GitHub Pages 发布，但 canonical 与 `og:url` 统一指向 `https://harryxin.com/projects/finditem`。

```powershell
git add .
git commit -m "Update hero copy"
git push
# Live in ~30 seconds / 30 秒后线上更新
```

No build step, pure static hosting.
零构建步骤,纯静态托管。

---

## 🎨 Design Principles / 设计原则

| Principle / 原则 | EN | 中文 |
|---|---|---|
| **Apple-minimal** | Restrained weights (mostly 600 instead of 800), generous whitespace, consistent rhythm | 克制的字重(以 600 为主而非 800),宽松留白,统一节奏 |
| **Visual punch retained** | Bold gradients + accent color rhythm | 大色块渐变 + 主色调节奏 |
| **Smooth motion** | 0.5s theme cross-fade, easing-out panel entry, scroll-triggered reveals | 0.5 秒主题过渡、面板入场缓动、滚动 reveal |
| **Dual-shade accent** | Bright cyan on dark surfaces, deep cyan on light — both readable | 亮青用于深色面,深青用于浅色面,两边都清晰 |
| **Accessible** | Honors `prefers-reduced-motion`, keeps focus rings, HTTPS-everywhere | 尊重 `prefers-reduced-motion`,保留键盘焦点环,全程 HTTPS |

---

## 🗺 Roadmap / 路线图

| Phase / 阶段 | Weeks / 时间 | Goal / 目标 | Status / 状态 |
|---|---|---|---|
| **Phase 1** | Week 1-2 / 第 1-2 周 | MVP prototype · 1 bin, breadboard, basic search + beep / MVP 原型 | ✅ Done / 完成 |
| **Phase 2** | Now / 现在 | 30-bin architecture study · compare per-bin, central, and row-organized control / 30 箱架构评估 | 🧭 Evaluating / 评估中 |
| **Phase 3** | Planned / 规划中 | One-row pilot · validate 10-bin harness, power, labels, and recovery / 一排 10 箱试点 | 📋 Planned / 规划中 |
| **Phase 4** | Planned / 规划中 | School rollout · about 30 bins across 3 rows / 学校约 30 箱、3 排分阶段部署 | 📋 Planned / 规划中 |

---

## 🤝 Credits / 致谢

**An open-source project by [@HarryXin0919](https://github.com/HarryXin0919).**
**开源项目,由 [@HarryXin0919](https://github.com/HarryXin0919) 开发维护。**

## 📄 License / 许可

Released under the [MIT License](LICENSE).
基于 [MIT 许可证](LICENSE) 开源。

---

<sub>© 2026 Harry Xin · Built with HTML, CSS, JavaScript, and a lot of M3 screws / 建于代码与无数 M3 螺丝。</sub>
