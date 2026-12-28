# freesite.cc.cd

免费资源信息分享站。站点由 Jekyll 生成，托管在 GitHub Pages，自定义域名为 [https://freesite.cc.cd](https://freesite.cc.cd)。文章用 [Pages CMS](https://app.pagescms.org/) 编辑。

## 日常更新

1. 打开 Pages CMS，用有仓库写入权限的 GitHub 账号登录。
2. 在「文章管理」中新建或修改文章。
3. **网址别名（slug）必填**，只用小写英文、数字和短横线，例如 `hello-freesite-cc`。它会出现在文章网址里，发布后尽量不要改。
4. 封面请上传 WebP 或压缩后的图片。摘要会显示在文章列表，也会作为搜索结果说明。
5. 保存后 GitHub Actions 会自动构建并发布。到仓库 Actions 页确认 `Build and deploy Jekyll site` 成功。

更细的 URL、SEO、CMS 字段和域名说明见 [docs/TECHNICAL.md](docs/TECHNICAL.md)。

## 本机预览

```bash
bundle install
bundle exec jekyll serve
```

浏览器打开提示的本地地址。`_local_preview/` 是不经 Jekyll 的静态样稿，不会随仓库发布。

## 仓库约定

- 自定义域名在 GitHub Pages 设置里维护，不要提交 `CNAME`（Actions 发布模式会忽略该文件）。
- 不要提交 `_site/`、`_local_preview/`、密钥或 `.env`。
- 全站背景使用 `assets/images/damascus-pattern.webp`。源 PNG 只保留在仓库里，不会打进站点。
