# portal-infra

域名基础设施仓库：集中存放多个**零依赖、零构建**的静态页面，由 Vercel 分别部署并绑定到不同域名。两个子目录各自独立，可单独导入为 Vercel 项目；仓库根目录仅作统一说明与版本管理。

## 目录

| 目录 | 用途 | 承载域名 | 说明 |
| --- | --- | --- | --- |
| `domain-landing/` | 通用域名占位页 | 任意已绑定的备用 / 免费域名 | 自动显示当前访问主机名，提示「已预留，暂未使用」；多域名共用一份页面 |
| `domain-router/` | 纸感个人中转页 | `kuochiang.cyou`、`kuochiang.bond` | 显示当前域名，并引导访客前往主站 `kuochiang.cc` |

每个目录都包含 `index.html`、`favicon.svg`、`favicon.ico` 和独立的 `README.md`。页面全部是内联 CSS / 原生 JS，没有 `package.json`、依赖安装或构建步骤。

## 本地预览

```bash
cd domain-landing   # 或 domain-router
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

直接双击打开 `index.html` 也可以，但 `window.location.hostname` 为空，页面会显示占位主机名（`unknown host` / `localhost`），属预期行为。

## 部署到 Vercel

两个目录分别导入，**不要**把仓库根目录当作一个站点部署：

1. 在 Vercel 点击 **Import Git Repository**，选择本仓库。
2. 配置：Framework Preset = **Other**，Root Directory 分别填 `domain-landing` 和 `domain-router`。
3. Build Command / Output Directory / Install Command 全部**留空**。
4. 部署后进入各项目 **Settings → Domains** 添加对应域名，并按 Vercel 页面显示的 DNS 记录去注册商后台配置；状态变为 `Valid Configuration` 后再等待证书签发。

之后每次 `git push`，两个项目都会自动重新部署。详细文案、配色、主题与验收清单见各子目录的 `README.md`。

## 约定

- **不要在 `domain-landing` 写死域名或补 `og:url`**：同一份页面服务多个主机，写死会指向错误域名；`#domain` 始终由 `window.location.hostname` 注入。
- **`domain-router` 的 `canonical` / `og:url` 指向主站 `kuochiang.cc`**，用于把权重归到主站；如需两个域名各自独立收录，再删除这两处。
- 两个页面的主题偏好只存在浏览器 `localStorage`，无追踪、无上传；`<head>` 内联脚本在首帧前应用，避免闪烁。
- 修改各域名的 DNS 时，不要动正在使用的已有解析记录，只新增 / 替换 Web 访问所需记录，或确认覆盖无误后再操作。
- 本仓库只保证页面可访问，不保证免费域名平台不会回收域名；域名保留需按各平台规则另行维护。
