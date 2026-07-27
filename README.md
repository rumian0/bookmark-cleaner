# 🧹 一键整理收藏夹 · Bookmark Cleaner

🌐 **在线体验**：https://bc.mingcy.cn

免费在线收藏夹整理工具。上传浏览器导出的书签 HTML 文件，一键完成：

- 📂 **解析书签**：兼容 Chrome / Edge / Firefox / Safari / 360 / QQ 等所有浏览器导出的 Netscape 格式书签
- 🔍 **死链检测**：并发探测每个链接的可达性，标记疑似失效的网页
- ♻️ **智能去重**：自动识别重复收藏的网址
- ✏️ **在线编辑**：描述列可直接点击修改
- 📤 **多格式导出**：
  - 书签 HTML（可重新导入任意浏览器，一键替换旧收藏夹）
  - Markdown 表格（`名称 | 网址 | 描述`）
  - CSV（Excel / WPS 直接打开）
  - JSON（程序二次处理）
  - 独立展示网页（带搜索的"我的收藏夹"单页，可直接分享）

> 🔒 **隐私安全**：纯前端静态页面，所有解析与检测都在你的浏览器本地完成，数据不会上传到任何服务器。

## 🚀 部署到 Vercel

1. 将本目录推送到你的 GitHub 仓库：

```bash
git init
git add .
git commit -m "feat: bookmark cleaner"
git remote add origin https://github.com/<你的用户名>/bookmark-cleaner.git
git push -u origin main
```

2. 打开 [vercel.com](https://vercel.com) → **Add New Project** → 导入该仓库
3. Framework Preset 选择 **Other**，无需任何构建命令，直接 **Deploy**
4. 完成！Vercel 会分配一个 `*.vercel.app` 域名，所有人都可以访问使用

也可以部署到 GitHub Pages / Cloudflare Pages / EdgeOne Pages，同样零配置。

## 📖 如何导出浏览器书签

| 浏览器 | 操作路径 |
| --- | --- |
| Chrome / Edge | 书签管理器（`Ctrl+Shift+O`）→ 右上角 ⋮ → 导出书签 |
| Firefox | `Ctrl+Shift+O` 打开书签库 → 导入和备份 → 导出书签到 HTML |
| Safari | 文件 → 导出 → 书签 |

## ⚠️ 死链检测说明

浏览器环境受同源策略（CORS）限制，无法读取跨域响应内容。本工具通过 `no-cors` 网络层探测 + favicon 兜底双重策略判断可达性，结果分三类：

- **可访问**：网络层连通（服务器有响应）
- **确定失效**：域名无法解析（DNS 失败）/ 明确返回 404 / 410 —— 可安全剔除
- **无法连接 / 待确认**：多次探测无响应。可能是临时故障，也可能是**地域限制**——有的网站国内能打开、有的仅国外能打开，结论取决于你运行检测时的网络位置。删除前请人工确认

此外，工具会**自动跳过局域网 / 本地地址**（如 `192.168.x.x`、`10.x.x.x`、`.local`、`localhost` 等 NAS / 内网服务），这些是你刻意添加的，不会被判死。

准确率较高，但地域限制类网站可能被误判，批量删除前建议抽查。

## License

MIT
