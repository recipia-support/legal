# 小配方技术支持站点

纯静态网站，无构建依赖。打开 `index.html` 即可预览，搜索在浏览器本地执行，不发送用户输入；不支持 JavaScript 时仍可查看全部问题和联系邮箱。

## 页面

- `index.html`：技术支持首页，使用 `support.css`、`support.js`、`icon.png`。
- `privacy.html`、`terms.html`：现有法律页面，继续使用 `styles.css`。
- `icons-LICENSE.txt`：首页所用 Lucide 图标的许可证，图标通过 Iconify 获取并内嵌在 HTML 中。

## 发布到现有 GitHub Pages

目标仓库：`recipia-support/legal`。将本目录的网站文件放到该仓库现有 Pages 发布目录中，保留法律页面和资源。发布后首页地址为 `https://recipia-support.github.io/legal/`，原有 `/legal/privacy.html` 和 `/legal/terms.html` 地址保持不变。

App Store Connect 的“技术支持网址”可填写上述首页地址，需在实际部署成功后使用。

联系方式、功能说明或免费额度发生变化时，应同步更新首页。网站内容不代表实时服务状态。
