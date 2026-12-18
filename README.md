# HUIYE · 主站

Banana 的个人主站，采用「主站索引 + 项目子站」结构。

- 线上：<https://www.huiye-biotech.com> · <https://songyuanhong-nnn.github.io/HuiYE/>
- 子站：`/batterylink/`（BatteryLink）· `/huiye/`（辉晔生物）· `/gilbert-obfuscator/`（Gilbert Obfuscator）

---

## 站点结构

```
HuiYE/
├── index.html            主站：个人介绍 + 项目索引 + 子站入口
├── batterylink/
│   ├── index.html        BatteryLink 项目子站
│   └── assets/           封面、hero 背景、四张实机截图
├── huiye/
│   └── index.html        辉晔生物子站（原首页迁入）
├── gilbert-obfuscator/
│   ├── index.html        Gilbert Obfuscator 子站（内嵌在线运行）
│   ├── app.html          工具本体（单文件，无依赖）
│   └── assets/           banner.svg · cover.svg
├── logo.png              共用 Logo
├── hero_video.mp4        辉晔子站首屏视频
├── p_exterior.webp       辉晔产品图
├── p_ai_app.webp         辉晔 App 图
└── CNAME                 www.huiye-biotech.com
```

## 设计约定

| 项 | 规范 |
|---|---|
| 英文/数字字体 | Times New Roman |
| 中文字体 | 微软雅黑 |
| 主色 | `#2BC0AE`（青）· `#FFC53D`（金） |
| 背景 | `#0A1211` 深墨，叠加光晕与网格 |
| 动效 | 纯 CSS `fadeUp` 入场；`prefers-reduced-motion` 下关闭 |
| 依赖 | 零框架（主站与 BatteryLink 子站）；辉晔子站沿用 Tailwind/GSAP CDN |

## 语言切换

主站与 BatteryLink 子站内置中 / 英双语切换，选择记录在 `localStorage`。

## 添加新项目子站

1. 新建目录 `/<项目名>/`，放入 `index.html` 与 `assets/`；
2. 在主站 `index.html` 的「项目」与「子站」区块各加一张卡片，指向该目录；
3. 卡片封面建议 16:10、宽度 ≥ 1200 px，压到 250 KB 以内。

## 本地预览

```bash
python -m http.server 8899
# 打开 http://127.0.0.1:8899/
```

## 维护

直接推送 `main` 分支，GitHub Pages 自动构建（CNAME 指向 `www.huiye-biotech.com`，DNS 生效后约 1–10 分钟）。

---

Made by Banana
