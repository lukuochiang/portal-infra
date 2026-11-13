# domain-landing — 通用域名占位页

为多个不同的备用 / 免费域名提供统一的「预留」展示页，避免域名长期没有网页可访问。无论通过哪个已正确绑定的域名访问，页面都会自动显示当前访问的主机名，并提示该域名「已预留，暂未使用」。

## 特性

- **「域名注册凭证」版面**：青绿强调（取自 `favicon.svg` 的状态点），卡片改为左对齐的编辑式排版——顶部青绿细条、编号报头（地球徽标 + `NO. 001 / REGISTRY` + 三态主题按钮）、`Domain parked` 状态胶囊 + `Welcome` 主标题；当前域名放在带青绿竖条的凭证字段卡里、左对齐大号等宽展示（可点击复制，成功后字段卡内联显示 `COPIED`），底部两段式 meta（`EST.` 日期 / `One page · no build`）。背景是细网格 + 淡青绿光晕 + 三层呼应的呼吸同心圆环；加载时卡片浮入、内部区块错落浮现。
- **多域名共用**：`#domain` 由 `window.location.hostname` 动态注入（用 `textContent`，避免 XSS）；`og:url` 有意省略——写死的 URL 会指向错误主机。
- **三态主题**：报头右侧圆形按钮循环 `跟随系统 🖥️ → 夜间 🌙 → 日间 ☀️`，选择存在 `localStorage` 的 `domain-landing.theme`；`<head>` 内联脚本在首帧前定好 `data-theme`（防闪），`theme-color` 由脚本按实际深浅同步。显式 `dark` / `light` 与 `auto`（`prefers-color-scheme` 回退）各有一套变量，图标、`aria-label`、`title` 随档位更新，系统换色时 `auto` 档自动跟随。窄屏（≤480px）隐藏编号只留按钮。
- **一键复制域名**：`navigator.clipboard` → `document.execCommand('copy')` 回退 → 完全受限（如 `file://`）时 toast 直接展示完整地址；复制反馈为底部 `aria-live` toast + 字段卡内联 `COPIED` 标记（2.2s 后消失）。
- **文案去重**：状态胶囊 `Domain parked` 与主描述 `This domain is reserved for future use.` 各司其职，不再重复同一句（后者与 `<title>` / `og:description` 一致，保留）。
- **动态日期**与 `noindex, nofollow`、OG / Twitter 元数据、装饰层 `aria-hidden`、按钮 `focus-visible`、`prefers-reduced-motion` 下全部静止。
- 零依赖、零构建、单文件 HTML（CSS / JS 内联）；静态部署于 Vercel。

## 文件

```
domain-landing/
├── index.html   # 整站（HTML + 内联 CSS / JS）
├── favicon.ico  # 自绘地球 + 青绿状态点（16/32/48/64/128/256）
├── favicon.svg  # 矢量版（现代浏览器优先）
└── README.md
```

## 本轮升级

- **重新设计**：居中排版改为左对齐「域名注册凭证」；新增编号报头、三层呼吸同心圆环、凭证式域名字段卡（青绿竖条 + 浅底）、错落入场动效、状态点呼吸、复制成功时字段卡内联 `COPIED`。
- **文案去重**：状态胶囊由 `Reserved for future use` 改为 `Domain parked`，与主描述 `This domain is reserved for future use.` 不再重复。
- **恢复三态主题**：报头右侧圆形按钮切换 跟随系统 / 夜间 / 日间，首屏防闪 + `localStorage` 持久化 + `theme-color` 联动；`auto` 档仍由 `prefers-color-scheme` 驱动。

## 本地预览

直接用浏览器打开 `index.html` 即可（此时 `location.hostname` 为空，显示 `unknown host`）。本地起服务器访问能看到真实域名：

```bash
cd domain-landing
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 修改

- 文案：`<body>` 内的 `.plate__no`、`.brand`、`.status`、`.title`、`.desc`、`.host`、`.note`、`.meta`；保持英文（`<html lang="en">`）。改状态胶囊时注意别与 `.desc` 重复。
- 配色与字体：浅色在 `:root`，深色在 `[data-theme="dark"]` 与 `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) { … } }` **两处**（变量相同，必须同步修改）：`--bg`、`--plate`、`--ink`、`--muted`、`--border`、`--accent`、`--accent-soft`、`--grid`、`--field`（凭证字段卡底）、`--ring`（同心圆环）、`--shadow` 及 `--sans` / `--mono`；`color-scheme` 由三态控制。
- 交互：四段 `<script>` —— `<head>` 内联的首屏防闪主题脚本（读 `domain-landing.theme` 写 `data-theme`），body 末尾三段（动态域名 / 日期、复制与 toast + 字段卡 `COPIED`、三态主题按钮与 `theme-color` 同步）。
- 不要写死域名：`#domain` 始终读取 `location.hostname`；也不要补 `og:url`。
- 部署：Root Directory = `domain-landing`，Build / Output 留空（见根 README）。

## 部署到 Vercel

Framework Preset：`Other`，Root Directory：`domain-landing`，Build / Output 留空；也可用 `vercel` / `vercel --prod` 或拖拽 `domain-landing` 目录到控制台。

## 绑定多个独立域名

1. Vercel 项目内 **Settings → Domains**，逐个添加你的所有域名（如 `example.us.mv`、`xyz.cc.cd` 等）。
2. 每个域名获得 Vercel 的 DNS 验证记录（通常 `A` → `76.76.21.21`，或 `CNAME` → `cname.vercel-dns.com`）。
3. 到各域名**各自**的注册商 / DNS 后台添加对应记录，回到 Vercel 点 **Verify**，状态 `Valid` 即成功。

所有域名共用同一套部署，访问任一域名都会展示此页并自动显示对应主机名。

> ⚠️ 请勿改动各域名正在使用的已有解析记录，以免影响其现有业务；仅新增 / 替换 Web 访问所需的记录，或确认覆盖无误后再操作。

## 已知限制

- 本页仅提供可访问网页，**不保证免费域名平台不会回收域名**。
- 域名是否保留取决于各平台自身的续期与活跃度规则；仅靠本页被访问通常不足以满足「活跃」要求，需另行按平台规则维护。
