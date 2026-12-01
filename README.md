# Jinpeng Wu 的个人学术主页

在浏览器里打开 `index.html` 即可预览。站点是静态页面，GitHub Pages 可以直接从仓库发布。

## 更新资料

在 `index.html` 中维护简介、研究方向和联系方式。论文区块保留在源码注释中。添加论文后，取消该区块的注释，并在顶部导航加入 `<a href="#publications">Publications</a>`。

## 发布到 GitHub Pages

1. 在 `jinpeng832` 账号下创建公开仓库 `jinpeng832.github.io`。如果已有同名仓库，可直接使用该仓库。
2. 将本目录内的文件和文件夹放在仓库根目录，确保首页的路径是 `index.html`。用 Git 上传时可以一并提交隐藏的 `.nojekyll` 文件。
3. 打开仓库的 **Settings → Pages**。在 **Build and deployment** 下将 **Source** 设为 **Deploy from a branch**，选择 `main` 和 `/ (root)`，然后保存。
4. 在 Pages 设置里看到 **Visit site** 后，打开它并核对资料。发布成功后的主页地址是 `https://jinpeng832.github.io/`。将该地址填入 OpenReview 个人资料的 **Homepage** 字段。

[GitHub Pages 官方指南](https://docs.github.com/en/pages/quickstart) · [OpenReview 个人资料官方指南](https://docs.openreview.net/getting-started/creating-an-openreview-profile)

页面字体使用 Instrument Serif 和 Source Sans 3，许可证位于 `assets/fonts/`。
