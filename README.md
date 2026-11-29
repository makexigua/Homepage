# 赵智超的个人主页

访问地址：https://makexigua.github.io/Homepage/

基于 Academic Pages / Jekyll，通过 GitHub Actions 构建并部署到 GitHub Pages。

## 修改内容

| 文件 | 用途 |
| --- | --- |
| `_pages/about.md` | 关于我与联系方式 |
| `_pages/skills.md` | T 型技能树 |
| `_pages/experience.md` | 学习、工作与实习经历 |
| `_pages/portfolio.md` | 项目卡片与视频占位 |
| `_data/navigation.yml` | 顶部导航 |
| `_config.yml` | 网站地址、个人资料和构建配置 |
| `images/profile.png` | 头像 |

## 发布

向 `master` 提交修改后，`.github/workflows/jekyll.yml` 会压缩 JavaScript、构建 Jekyll 并部署。到仓库 Actions 查看结果。

## 本地预览

需要 Ruby、Bundler 和 Node.js。

```sh
bundle install
npm install
npm run build:js
bundle exec jekyll serve --baseurl /Homepage
```

访问 http://localhost:4000/Homepage/ 。修改 `_config.yml` 后需要重启预览。

## 运行依赖

`_layouts/`、`_includes/`、`_sass/` 与 `assets/` 包含页面布局、导航、样式及字体依赖，不能整体删除。主题当前使用 default 的明暗两套配色。

## 来源与许可

基于 [Academic Pages](https://github.com/academicpages/academicpages.github.io)，保留原 MIT 许可证，见 `LICENSE`。
