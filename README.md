# 月下绮谭 Crescent · v7 离线补丁站

这是可直接发布到 GitHub Pages 的纯静态网站，包含两个页面，补丁数据全部内嵌，无外部字体、图片、脚本、CDN 或统计：

- `index.html`：v7 离线补丁工具首页。
- `guide.html`：33 个结局逐项攻略，支持路线／结局切换、搜索、累计勾选进度、日文原文展开；首页与攻略页可互相跳转。

## 已实现

- 电脑端完整打补丁：选择未汉化原始日版 ISO → 另存为新 ISO → 本地写入 → 首尾采样回读验证。
- 手机端响应式页面：卡片、按钮、说明自动改为单列，兼容窄屏和刘海安全区域。
- 手机检测：手机浏览器或缺少 File System Access API 时显示说明并禁用写盘按钮，避免误以为可以生成 2.2GB ISO。
- 单文件约4.7MB，低于 GitHub 单文件100MB限制；所有补丁字节内嵌，不需要额外请求。

## 为什么手机不能直接打补丁

浏览器端补丁必须读取原盘2.2GB并写出新2.2GB文件。桌面 Edge/Chrome 提供 File System Access API 可直接写大文件；Android/iOS 手机浏览器没有同等桌面写盘能力，且生成2.2GB镜像受存储、内存、后台限制。因此手机版用于查看说明与把链接发到电脑；真正打补丁请在 Windows/macOS 桌面 Edge/Chrome 打开同一页面。

## 发布到 GitHub Pages（无需命令行）

1. 登录 GitHub，新建公开仓库，例如 `utm-crescent-patch`。
2. 把本文件夹的 `index.html`、`.nojekyll`、`README.md` 上传到仓库根目录。
3. 打开仓库 Settings → Pages → Build and deployment。
4. Source 选 Deploy from a branch；Branch 选 `main`，目录选 `/ (root)`，保存。
5. 等待1–3分钟，访问 `https://你的用户名.github.io/utm-crescent-patch/`。
6. 用手机浏览器打开该网址即可看到响应式页面；发给电脑后用桌面 Edge/Chrome 打开即可打补丁。

注意：GitHub Pages 在中国大陆部分网络可能访问较慢。网站不存放受版权保护的完整游戏 ISO，只包含补丁工具；用户必须自备原始日版镜像。

## 自定义域名（可选）

在仓库 Settings → Pages → Custom domain 填自己的域名，并在域名服务商添加 CNAME 指向 `你的用户名.github.io`；HTTPS 可在证书生成后勾选。

## 本地预览

直接双击 `index.html` 即可使用；或在文件所在目录运行 `python -m http.server 8080`，浏览器打开 `http://localhost:8080/`。
