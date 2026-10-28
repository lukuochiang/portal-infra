# domain-hub

为多个不同免费域名提供统一的占位展示页，避免域名长期没有网页可访问。

## 简介

这是一个**纯静态**的单页站点，适用于个人持有的多个独立域名共用。
无论通过哪个已正确绑定的域名访问，页面都会自动显示当前访问的主机名，
并提示该域名「已预留，暂未使用」。

## 特性

- 纯静态：以 `index.html` 为主文件（HTML + CSS + 原生 JavaScript），配 `public/favicon.ico` 图标
- 无框架：不使用 Vue / React / Next.js 等
- 无构建：不使用 npm、打包工具、数据库或后端服务
- 兼容 Vercel 静态部署
- 自动读取 `window.location.hostname` 并显示对应域名（用 `textContent` 注入，避免 XSS）
- 极简风格：浅色背景、白色圆角卡片、留白充足、内容居中
- 响应式：适配电脑与手机
- 无外部依赖：不使用外部字体、图片、图标库或 CDN
- SEO 友好节流：`<meta name="robots" content="noindex, nofollow">`，不出现在搜索结果
- 无统计、广告、Cookie、外部请求或追踪脚本

## 目录结构

```
domain-hub/
├── index.html         ← 主文件，静态展示页
├── favicon.ico    ← 自绘地球 + 青绿状态点图标（16/32/48/64/128/256 六种尺寸）
├── favicon.svg    ← 同一图形的矢量版（现代浏览器优先使用）
└── README.md
```

## 页面内容

- 主标题：`Welcome`
- 描述：`This domain is reserved for future use.`
- 动态显示当前访问域名，例如 `example.us.mv`、`xyz.cc.cd`
- 底部：`Nothing to see here.`

## 本地预览

直接用浏览器打开 `index.html` 即可（此时显示的 host 为 `localhost` 或文件路径）。

## 部署到 Vercel

### 方式 A：通过 Git（推荐）

1. 将本仓库推送到 GitHub / GitLab / Bitbucket
2. Vercel → **Add New → Project** → 导入该仓库
3. Framework Preset 选 **Other**，Root Directory 选仓库根目录
4. 点击 **Deploy**

### 方式 B：直接拖拽部署

Vercel → **Add New → Project** → **Deploy** → 拖入本目录，等待完成。

### 关于 favicon

图标文件位于 `public/favicon.ico`，`index.html` 通过相对路径 `public/favicon.ico` 引用。
当前以仓库根目录作为 Vercel 输出目录时，`public/` 会作为 `/public/...` 正常托管，无需改动部署设置。

若希望图标出现在浏览器标准的 `/favicon.ico` 路径，可把 Vercel 的 **Output Directory** 设为 `public`，
并将 `index.html` 一并移入 `public/`（届时引用改回 `href="favicon.ico"` 即可）。

## 绑定多个独立域名

1. Vercel 项目内：**Settings → Domains**，逐个添加你的所有域名
   （如 `example.us.mv`、`xyz.cc.cd` 等）
2. 每个域名都会获得 Vercel 提供的 DNS 验证记录
   （通常为 `A` 记录指向 `76.76.21.21`，或 `CNAME` 指向 `cname.vercel-dns.com`）
3. 到各域名**各自的**注册商 / DNS 服务商后台添加对应记录
4. 回到 Vercel 点击 **Verify**，状态变为 **Valid** 即绑定成功

所有域名共用同一套 Vercel 部署，访问任一域名都会展示此页面并自动显示对应主机名。

> ⚠️ 请勿改动各域名正在使用的已有解析记录，以免影响其现有业务。
> 仅新增 / 替换 Web 访问所需的记录，或确认覆盖无误后再操作。

## 已知限制

- 本页仅提供可访问网页，**不保证免费域名平台不会回收域名**。
- 域名是否保留取决于各平台自身的续期与活跃度规则；
  仅靠本页被访问通常不足以满足各平台的「活跃」要求，需另行按平台规则维护。
