# freesite.cc.cd 技术说明

当前仓库对应 GitHub 仓库 `johnJOE666/261226blog`，通过 GitHub Actions 构建 Jekyll 站点并发布到 GitHub Pages。自定义域名 `https://freesite.cc.cd` 已在 Pages 设置中绑定。

## 站点定位

- 对外名称：`freesite.cc.cd`
- 副标题：免费资源信息分享站
- 简介：分享知识和经验的小小站点，希望能在历史长河中激起一点微小的涟漪
- 联系邮箱：`batterysuppliercn@gmail.com`（写在 `_config.yml` 的 `email`）

## 技术栈

- Jekyll 3.x，依赖 `github-pages` gem，以匹配 GitHub Pages 运行时
- GitHub Actions：`.github/workflows/pages.yml`
- 可视化后台：Pages CMS（`.pages.yml`）
- 插件：`jekyll-feed`、`jekyll-seo-tag`、`jekyll-sitemap`、`jekyll-redirect-from`（均为 GitHub Pages 白名单插件）

## 发布流程

1. 向 `main` 推送，或在 Pages CMS 中保存文章。
2. Actions 先运行 `scripts/prepare_seo_front_matter.py`：若文章只有 `cover` 没有 `image`，或只有 `excerpt` 没有 `description`，则补全后交给 Jekyll。
3. `bundle exec jekyll build` 输出 `_site/`。
4. `actions/upload-pages-artifact` + `actions/deploy-pages` 发布。

仓库 Settings → Pages 的 Source 必须是 **GitHub Actions**。该模式下仓库根目录的 `CNAME` 文件不会生效，自定义域名以 GitHub Pages 设置里填写的值为准，因此本仓库不提交 `CNAME`。

`_local_preview/` 只用于本机打开静态样稿，已写入 `.gitignore`，不要提交。

## URL 与 SEO

- `url`: `https://freesite.cc.cd`
- `baseurl`: 空字符串（自定义域名挂在站点根路径）
- 文章永久链接：`/articles/:year/:month/:day/:title/`
- `:title` 来自文件名中的英文 slug，不是 YAML 里的中文标题。Pages CMS 把 `slug` 设为必填主键，文件名格式为 `{year}-{month}-{day}-{slug}.md`
- 首页：`/`
- 文章栏目：`/articles/`
- Atom：`/feed.xml`
- 站点地图：`/sitemap.xml`（jekyll-sitemap）
- `robots.txt` 指向上述站点地图
- 404：`/404.html`，`sitemap: false`，并输出 `noindex`
- 旧中文分类路径 `/文章/2026/12/26/hello-freesite-cc/` 通过 `redirect_from` 跳到新地址
- 社交分享图：文章优先用 front matter 的 `image`，缺省时布局会回退到 `cover`；站点默认图是首页主图

浏览器标题由 `jekyll-seo-tag` 生成，例如首页 `免费资源信息分享 | freesite.cc.cd`。

## Pages CMS

- 文章集合：`_posts/`
- 媒体目录：`assets/images/`，发布后路径为 `/assets/images/...`
- 可见封面字段名为 `image`；旧字段 `cover` 和 `redirect_from` 隐藏保留，避免后台改掉已有跳转
- 还可编辑 `index.md`、`articles.md` 的搜索标题和描述，不会替换首页大标题（大标题在 `_layouts/home.html`）

新增文章时必须填写英文 slug。改 slug 会改网址，需要时再给旧路径加 `redirect_from`。

## 页面结构

| 文件 | 作用 |
| --- | --- |
| `_layouts/default.html` | 壳层、导航、`{% seo %}`、favicon、Feed |
| `_layouts/home.html` | 首页文案、主图、联系邮箱 |
| `_layouts/articles.html` | 文章列表；可见区域只有导语，`文章` 作为隐藏 h1 留给搜索引擎 |
| `_layouts/post.html` | 正文、标签、封面、相邻文章 |
| `assets/css/style.css` | 全站样式；背景为 `damascus-pattern.webp` |
| `favicon.svg` | 站点图标 |

首页文案来源：

- 顶栏小字 / 页脚：`site.tagline`
- 首页 kicker：`site.tagline`（免费资源信息分享站）
- 首页 h1：分享知识和经验的小小站点
- 首页段落：希望能在历史长河中激起一点微小的涟漪

## 资源

- 首页主图：`assets/images/home-hero.webp`
- 第一篇文章封面：`assets/images/metal-powder.webp`
- 背景纹理：`assets/images/damascus-pattern.webp`
- 对应 PNG/JPG 源图保留在仓库中，但已从 Jekyll 输出中排除，避免把大图打进站点

## 自定义域名与 HTTPS（延期项）

以下不影响先把内容和结构做完整，可稍后处理：

1. DNSHE 把 `@` 从 A 记录改成 `CNAME` 到 `johnjoe666.github.io`。`cc.cd` 在 Public Suffix List 上，GitHub 会把 `freesite.cc.cd` 当成子域，健康检查因此要求 CNAME 而不是四条 A 记录。
2. 如需 `www.freesite.cc.cd`，再加一条 CNAME。
3. GitHub Pages 已签发 `freesite.cc.cd` 的 Let’s Encrypt 证书。Enforce HTTPS 勾选后，用无缓存方式确认 `http://` 会跳到 `https://`。
4. GitHub Pages **不能**上传自定义证书。域名注册商处的证书只保护解析到注册商服务器的流量；站点由 GitHub 托管时，浏览器校验的是 GitHub 那张证书。
5. 确认 `https://johnjoe666.github.io/261226blog/` 最终跳到 `https://freesite.cc.cd/`。

## 本地构建

需要 Ruby 3.3 与 Bundler：

```bash
bundle install
python scripts/prepare_seo_front_matter.py
bundle exec jekyll build
bundle exec jekyll serve
```

Windows 上若 `ruby` 不在 PATH，可使用 RubyInstaller 的安装目录，例如 `C:\Ruby33-x64\bin`。

不要提交 `_site/`、`_local_preview/`、`.env` 或密钥。
