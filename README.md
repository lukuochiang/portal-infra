# transit-website

一个极简、温暖的纸感个人展示页，同时用于临时域名。静态页面 + 轻微有机的线条与几何装饰，提供简洁的在线展示，并引导访客访问主站 kuochiang.cc

同时服务于两个域名：`kuochiang.cyou` 与 `kuochiang.bond`。页面会用原生 JavaScript 读取 `window.location.hostname`，自动显示当前访问的域名（不做任何域名硬编码）。

## 文件结构

```
transit-website/
├── index.html     # 唯一页面：结构 + 内联 CSS + 内联原生 JS（无依赖、无构建）
├── favicon.svg    # 图标（矢量版，现代浏览器优先）
├── favicon.ico    # 同一图形的 16/32/48/64/128/256 多尺寸位图版
├── .gitignore     # 忽略 .idea/、.DS_Store
└── README.md      # 本说明
```

没有 `package.json`、没有依赖、没有构建步骤——Vercel 直接识别为静态站点。

## 页面内容

| 区域 | 文案 |
| --- | --- |
| 字标 | TRANSIT |
| 标题 H1 | A little corner of the internet. |
| 副标题 | A personal space by Kuochiang. |
| 辅助文字 | Currently exploring what's next. |
| 链接 | Visit kuochiang.cc → `https://kuochiang.cc` |
| 域名提示 | You are visiting `kuochiang.cyou` / `kuochiang.bond`（JS 动态写入） |
| 页脚 | © KUOCHIANG + 主题切换按钮（一个图标位） |

已包含：`<title>`、`meta description`、`meta viewport`（响应式）、`theme-color`、favicon、OG 标签、`prefers-color-scheme` 深色适配、`prefers-reduced-motion` 适配。

## 配色

| 用途 | 色值 |
| --- | --- |
| 背景（暖纸象牙） | `#F7F5EF` |
| 主文字 / 线条 | `#292923` |
| 强调（赭陶土） | `#D98B68` |
| 次强调（淡鼠尾草） | `#D8DCCB` |
| 次级文字 | `#77766E` |

深色模式沿用同一套色相的暖深色变体（背景 `#1B1A16`），不是冷灰黑。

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
- `prefers-reduced-motion: reduce` 下全部动画关闭，保留静态构图。
- `≤720px`：隐藏 `curve-c`、`ring-2`、`dot-2`、`dot-3`，并把位移变量降到 6px / 0.4deg。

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

任选一种：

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
cd /Users/workstation/os-code/transit-website
git add index.html favicon.svg .gitignore README.md
git commit -m "Add minimal static landing page for kuochiang.cyou and kuochiang.bond"
git push origin main
```

（当前仓库已配置远端：`https://github.com/lukuochiang/transit-website.git`。若默认分支不是 `main`，请把上面命令中的 `main` 换成实际分支名，可用 `git branch --show-current` 确认。）

## 在 Vercel 导入项目

1. 打开 https://vercel.com/new ，用 GitHub 账号登录。
2. 在 **Import Git Repository** 列表里选择 `lukuochiang/transit-website`，点 **Import**。
3. 配置保持默认即可：
   - Framework Preset：**Other**（或 Vercel 自动识别为静态站点）
   - Root Directory：`./`
   - Build Command：**留空**（无构建步骤）
   - Output Directory：**留空**
   - Install Command：**留空**（无依赖）
4. 点 **Deploy**。首次部署完成后会得到一个 `*.vercel.app` 预览地址，先在这个地址上确认页面正常。

之后每次 `git push`，Vercel 会自动重新部署。

## 把两个域名加到同一个 Vercel 项目

进入该项目的 **Settings → Domains**，分别添加：

1. 输入 `kuochiang.cyou`，点 **Add**。
2. 输入 `kuochiang.bond`，点 **Add**。

两个域名指向的是同一个项目、同一份 `index.html`，无需复制站点，也无需第二个 Vercel 项目。

- 建议每个域名各自只添加一个 apex（根域名）记录，Vercel 会同时签发并托管该域名与 `www` 子域的证书；也可以按需再单独添加 `www.kuochiang.cyou` / `www.kuochiang.bond`。
- Vercel 会自动为每个域名申请 HTTPS 证书，无需额外操作。

## DNS 配置（以 Vercel 后台实际显示为准）

**不要照抄任何教程里的记录值。** 添加域名后，Vercel 会在该域名条目下直接显示它要求的具体记录（推荐 A / AAAA，或在你当前 DNS 服务商支持时显示 CNAME / ALIAS）。

操作顺序：

1. 在 Vercel 项目 **Settings → Domains** 中添加域名。
2. 展开该域名，查看 Vercel 给出的 **预期 DNS 记录**（类型 + 名称 + 值）。
3. 登录你购买域名的注册商 / DNS 服务商后台，**按 Vercel 显示的内容逐条添加**。
4. 回到 Vercel 点 **Refresh**，等待状态变为 **Valid Configuration**；证书签发通常需要几分钟到几十分钟。
5. 若记录类型不匹配（例如注册商不支持在根域名使用 CNAME），可在 Vercel 的域名设置里切换到它提供的备选方案（如 A 记录），再按新显示的值填写。

## 验收清单

- [ ] 桌面端与手机端排版正常，无横向滚动条
- [ ] `Visit kuochiang.cc` 链接可点击且跳转正确
- [ ] 页脚显示 `© KUOCHIANG`
- [ ] 访问 `kuochiang.cyou` 时页面显示 `kuochiang.cyou`
- [ ] 访问 `kuochiang.bond` 时页面显示 `kuochiang.bond`
- [ ] 装饰线条/圆点/色块可见且不干扰文字与链接点击
- [ ] 动效缓慢、无布局抖动；开启系统「减少动态效果」后完全静止
- [ ] 主题按钮点击可在 跟随系统 / 日间 / 夜间 之间循环，图标随之变化
- [ ] 切换后刷新页面主题保持，无闪烁
- [ ] 两个域名均能通过 HTTPS 正常访问
