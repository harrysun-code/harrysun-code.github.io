# CodeHub

CodeHub 是 [harrysun-code](https://github.com/harrysun-code) 的个人技术博客，站点地址：[https://codehub.com.cn](https://codehub.com.cn)。基于 Jekyll 与 [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 主题，主要记录编程学习与数据库相关内容。

目前发布的系列教程：

- [构建一个简单的数据库](https://codehub.com.cn/posts/db-tutorial/) —— 用 C 语言从零实现 SQLite 克隆的完整中文教程，涵盖 REPL、SQL 编译器、虚拟机、B 树及节点拆分。
- [构建一款完整的游戏：BYTEPATH 教程](https://codehub.com.cn/posts/bytepath/) —— 用 Lua 与 LÖVE 引擎从零开发完整游戏的中文教程。
- [构建你自己的文本编辑器](https://codehub.com.cn/posts/kilo-tutorial/) —— 用 C 语言分 184 步从零实现 kilo 文本编辑器的中文教程，涵盖原始模式、终端 I/O、滚动、搜索与语法高亮。

GitHub：https://github.com/harrysun-code

## 本地运行

需要 Ruby 3.4 环境：

```shell
bundle install
bundle exec jekyll serve
```

浏览器访问 http://localhost:4000 。`Gemfile.lock` 未纳入版本管理，属正常情况。

## 目录结构

- `_posts/`：文章（Markdown）
- `_tabs/`：导航页面（关于、归档、分类、标签）
- `assets/img/`：图片等静态资源
- `_config.yml`：站点配置（域名、语言、评论等）
- `.github/workflows/pages-deploy.yml`：GitHub Actions 自动部署

## 部署

推送到 `main` 分支后，GitHub Actions 会自动构建并发布到 GitHub Pages。自定义域名通过仓库中的 `CNAME` 文件与 `_config.yml` 中的 `url` 配置。

## 主题与许可

本站使用 [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 主题，遵循 [MIT 许可](https://github.com/cotes2020/chirpy-starter/blob/master/LICENSE)。
