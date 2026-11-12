# domain-landing — 通用域名占位页

为多个不同的备用 / 免费域名提供统一的「预留」展示页，避免域名长期没有网页可访问。无论通过哪个已正确绑定的域名访问，页面都会自动显示当前访问的主机名，并提示该域名「已预留，暂未使用」。

## 特性

- **整页「预留牌」版面**：青绿强调（取自 `favicon.svg` 的状态点），卡片顶部青绿细条、地球徽标（子午线缓慢旋转）+ `Reserved for future use` 状态胶囊 + `Welcome` 主标题；当前域名放在上下细线的分区里、左对齐大号等宽展示（可点击复制），底部两段式 meta（`EST.` 日期 / `One page · no build`）。
- **多域名共用**：`#domain` 由 `window.location.hostname` 动态注入（用 `textContent`，避免 XSS）；`og:url` 有意省略——写死的 URL 会指向错误主机。
- **主题跟随系统**：不提供手动切换，深浅色完全由 `prefers-color-scheme` 驱动，`theme-color` 用两条带 `media` 的 meta 自动跟随，`:root` 内声明 `color-scheme: light dark`。
- **一键复制域名**：`navigator.clipboard` → `document.execCommand('copy')` 回退 → 完全受限（如 `file://`）时 toast 直接展示完整地址；复制反馈为底部 `aria-live` toast，替代原地闪字。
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

## 本地预览

直接用浏览器打开 `index.html` 即可（此时 `location.hostname` 为空，显示 `unknown host`）。本地起服务器访问能看到真实域名：

```bash
cd domain-landing
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 修改

- 文案：`<body>` 内的 `.brand`、`.status`、`.title`、`.desc`、`.host`、`.note`、`.meta`；保持英文（`<html lang="en">`）。
- 配色与字体：`:root`（浅色）与 `@media (prefers-color-scheme: dark) { :root { … } }`（深色）两块变量（`--bg`、`--plate`、`--ink`、`--muted`、`--border`、`--accent`、`--accent-soft`、`--grid`、`--shadow` 及 `--sans` / `--mono`）；两块需保持一致。
- 交互：body 末尾两段 `<script>` —— 动态域名 / 日期、复制与 toast（`hostname`）。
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
