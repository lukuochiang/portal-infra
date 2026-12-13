# domain-router — 纸感个人中转页

一个极简、温暖的纸感个人展示页，同时用于临时域名。内容承载在一张居中的「纸张卡」上，四周是缓慢漂移的手绘曲线与几何装饰；页面会读取当前访问域名，并引导访客前往主站 `kuochiang.cc`。

同时服务于两个域名：`kuochiang.cyou` 与 `kuochiang.bond`。页面用原生 JavaScript 读取 `window.location.hostname` 动态显示当前域名（不做任何域名硬编码）。

## 版面

- **纸张卡**：`.wrap` 居中承载内容（`--paper` 纸色 + 发丝边框 + 暖色投影 + 18px 圆角），有机装饰全部在卡背后的全屏 `.backdrop` 上，只在卡片四周露出。
- **顶部**：`TRANSIT` 字标 + 右侧 `A little corner of the internet` 小字，下方一条细线分隔。
- **主区**：`You are visiting <域名>` eyebrow（域名用赭陶土等宽字）、大标题（`corner` 用赭陶土斜体强调，`text-wrap: balance`）、副标题、`Currently exploring what's next.`、主站 CTA 按钮。
- **CTA**：赭陶土描边的胶囊按钮，hover/focus 时整块填充赭陶土、文字转白、箭头右移 4px。
- **页脚**：`© <当前年份> Lu Kuochiang`（年份由 JS 动态写入）+ 右侧三态主题按钮，上方细线分隔。

## 文件结构

```
domain-router/
├── index.html     # 唯一页面：结构 + 内联 CSS + 内联原生 JS（无依赖、无构建）
├── favicon.svg    # 图标（矢量版，现代浏览器优先）
├── favicon.ico    # 同一图形的 16/32/48/64/128/256 多尺寸位图版
└── README.md      # 本说明
```

没有 `package.json`、没有依赖、没有构建步骤——Vercel 直接识别为静态站点。

## 页面内容

| 区域 | 文案 |
| --- | --- |
| 字标 | `TRANSIT` |
| 顶部小字 | `A little corner of the internet` |
| 提示行 | `You are visiting <当前域名>`（JS 动态写入） |
| 标题 H1 | `A little corner of the internet.`（`corner` 为赭陶土斜体） |
| 副标题 | `A personal space by Kuochiang.` |
| 说明 | `Currently exploring what's next.` |
| 主行动 | `Visit kuochiang.cc →` 按钮 → `https://kuochiang.cc` |
| 页脚 | `© 2026 Lu Kuochiang`（年份由 JS 动态写入）+ 主题切换按钮 |

已包含：`<title>`、`meta description`、`meta viewport`（响应式）、`theme-color`、favicon、OG 标签、`prefers-color-scheme` 深色适配、`prefers-reduced-motion` 适配。

## 配色

| 用途 | 变量 | 色值 |
| --- | --- | --- |
| 页面背景（暖纸象牙） | `--bg` | `#F7F5EF` |
| 纸张卡 | `--paper` | `#FBFAF5` |
| 主文字 / 线条 | `--fg` / `--ink` | `#292923` |
| 强调（赭陶土） | `--accent` | `#D98B68` |
| 次强调（淡鼠尾草） | `--sage` | `#D8DCCB` |
| 次级文字 | `--muted` | `#77766E` |
| 分隔线 | `--line` | `#E4E1D6` |

深色模式沿用同一套色相的暖深色变体（背景 `#1B1A16`、纸张卡 `#211F1A`），不是冷灰黑。

## 背景构成

全部由内联 SVG + CSS 实现，无图片资源、无 canvas、无动画库：

- 三组手绘等高线风格的细曲线（`curve-a/b/c`），集中在右侧与外侧边缘，正文区留白。
- 两个描边圆（`ring-1` 双圈、`ring-2` 单圈）+ 三个小圆点。
- 一个赭陶土色实心圆、一个淡鼠尾草色圆角方形。
- 可选纸纹：用 `feTurbulence` 生成的灰度噪点作为内联 data URI 背景，`opacity: 0.05`（深色模式 0.035），160×160 平铺，不产生额外请求。

装饰层 `.backdrop` 为 `position: fixed` + `overflow: hidden` + `pointer-events: none`，`z-index: 0`，内容层 `z-index: 1`，不遮挡文字也不影响链接点击，且不会造成横向滚动条。

## 动效

- 曲线：19–31s 缓慢漂移（位移 12px / 旋转 0.8deg，靠 `--drift-x/--drift-y/--spin` 变量控制）。
- 圆：外层漂移 25–33s，内层 SVG 单独旋转 26–34s（`spin`），不同方向。
- 陶土圆：`pulse` 10s，`scale` 0.98 ↔ 1.03。
- 鼠尾草方块：`tilt` 24s，12° ↔ 22°。
- 各元素时长与负延迟各不相同，不会同步运动；只动 `transform`，不触发重排。
- 入场：页面加载时纸张卡柔和上浮淡入（`rise` 0.8s），内部文案与背景装饰错落淡入；`prefers-reduced-motion` 下跳过。
- `prefers-reduced-motion: reduce` 下全部动画关闭，保留静态构图。
- `≤720px`：隐藏 `curve-c`、`ring-2`、`dot-2`、`dot-3`，并把位移变量降到 6px / 0.4deg；顶部字标与右上小字改为上下排列。

## 主题切换

页脚右侧只有一个图标按钮，点击循环三态：**跟随系统 → 日间 → 夜间 → 跟随系统**。

- 图标随状态变化：显示器（跟随系统）/ 太阳（日间）/ 月亮（夜间）。
- 通过 `<html data-theme="light|dark">` 驱动 CSS 变量；跟随系统时不写该属性，由 `prefers-color-scheme` 决定。
- 选择写入 `localStorage` 的 `theme` 键（仅本地偏好，无追踪、无上传）；读取失败（隐私模式）时静默退回跟随系统。
- 跟随系统模式下会监听系统主题变化实时切换。
- `<head>` 内联脚本在首屏渲染前应用已保存的主题，避免刷新闪白/闪黑。
- `meta theme-color` 由脚本同步为当前实际主题色，移动端浏览器地址栏配色一致。
- 按钮默认 `hidden`，JS 初始化后才显示；禁用 JS 时不影响页面其余内容。
- 触控区 40×40，支持键盘聚焦与 `focus-visible` 描边，`aria-label`/`title` 随状态更新。

> 注意：`index.html` 中的 `canonical` 与 `og:url` 指向 `https://kuochiang.cc/`（把权重归到主站）。如果你希望两个域名各自独立收录，把这两处删掉即可。

## 本地预览

```bash
# 方式一：直接打开文件
open index.html

# 方式二：起一个本地静态服务（推荐，更接近线上）
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

本地访问时域名会显示 `localhost`（或 `127.0.0.1`），这是预期行为；部署到真实域名后会显示为 `kuochiang.cyou` / `kuochiang.bond`。

如需验证真实域名下的效果，可在本地临时映射：

```bash
sudo sh -c 'echo "127.0.0.1 kuochiang.cyou kuochiang.bond" >> /etc/hosts'
# 验证后记得移除该行
```

## 推送至 GitHub

```bash
cd /Users/workstation/os-code/portal-hub/domain-router
git add index.html favicon.svg favicon.ico README.md
git commit -m "Redesign the transit page as an editorial paper sheet"
git push origin main
```

## 在 Vercel 导入项目

1. 打开 https://vercel.com/new ，用 GitHub 账号登录。
2. 在 **Import Git Repository** 列表里选择本仓库，点 **Import**。
3. 配置：
   - Framework Preset：**Other**
   - Root Directory：`domain-router`
   - Build Command / Output Directory / Install Command：**留空**
4. 点 **Deploy**，先在 `*.vercel.app` 预览地址确认页面正常。

之后每次 `git push`，Vercel 会自动重新部署。

## 把两个域名加到同一个 Vercel 项目

进入该项目的 **Settings → Domains**，分别添加 `kuochiang.cyou` 与 `kuochiang.bond`。两个域名指向同一个项目、同一份 `index.html`，无需复制站点。

- 建议每个域名各自只添加一个 apex（根域名）记录，Vercel 会同时签发并托管该域名与 `www` 子域的证书；也可以按需再单独添加 `www.kuochiang.cyou` / `www.kuochiang.bond`。
- Vercel 会自动为每个域名申请 HTTPS 证书，无需额外操作。

## DNS 配置（以 Vercel 后台实际显示为准）

**不要照抄任何教程里的记录值。** 添加域名后，Vercel 会在该域名条目下直接显示它要求的具体记录（推荐 A / AAAA，或在你当前 DNS 服务商支持时显示 CNAME / ALIAS）。

1. 在 Vercel 项目 **Settings → Domains** 中添加域名。
2. 展开该域名，查看 Vercel 给出的**预期 DNS 记录**（类型 + 名称 + 值）。
3. 登录域名注册商 / DNS 服务商后台，**按 Vercel 显示的内容逐条添加**。
4. 回到 Vercel 点 **Refresh**，等待状态变为 **Valid Configuration**；证书签发通常需要几分钟到几十分钟。
5. 若记录类型不匹配（例如注册商不支持在根域名使用 CNAME），可在 Vercel 的域名设置里切换到它提供的备选方案（如 A 记录），再按新显示的值填写。

## 验收清单

- [ ] 桌面端与手机端排版正常，无横向滚动条
- [ ] 纸张卡居中，四周可见有机装饰且不遮挡文字
- [ ] `Visit kuochiang.cc` 按钮可点击、跳转正确，hover 有填充与箭头位移
- [ ] 页脚显示 `© 2026 Lu Kuochiang`（年份动态）
- [ ] 访问 `kuochiang.cyou` 时提示行显示 `kuochiang.cyou`
- [ ] 访问 `kuochiang.bond` 时提示行显示 `kuochiang.bond`
- [ ] 装饰线条/圆点/色块可见且不干扰文字与链接点击
- [ ] 动效缓慢、无布局抖动；开启系统「减少动态效果」后完全静止
- [ ] 主题按钮点击可在 跟随系统 / 日间 / 夜间 之间循环，图标随之变化
- [ ] 切换后刷新页面主题保持，无闪烁
- [ ] 两个域名均能通过 HTTPS 正常访问
