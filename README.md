# Sentinel 安全日志分析平台

这是一个无需构建步骤的静态网页原型。当前为前端演示版，日志导入与检测使用浏览器内的模拟逻辑。

## 本地预览

直接用浏览器打开 `index.html`。

## 发布为公开网址（GitHub Pages）

1. 登录 GitHub，创建一个新的 **Public** 仓库，例如 `sentinel-security-platform`。
2. 将本目录中的 `index.html` 和 `README.md` 上传到仓库根目录。
3. 在仓库打开 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**；分支选 `main`，目录选 `/ (root)`，保存。
5. 等待 GitHub Pages 发布完成。访问地址通常为：
   `https://你的GitHub用户名.github.io/sentinel-security-platform/`

如果仓库名是 `你的GitHub用户名.github.io`，地址则是 `https://你的GitHub用户名.github.io/`。

## 发布前检查

- 仓库必须设为 Public，免费 GitHub Pages 才能公开访问。
- 首次发布和后续更新通常需要等待 GitHub 完成构建。
- 不要把真实日志、密钥、内部 IP 或客户信息提交到公开仓库。
- 本项目目前没有后端服务，也没有连接真实大语言模型；页面中的研判内容是演示数据。
