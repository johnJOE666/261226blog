# 素页｜GitHub Pages + Pages CMS

这是一个可直接放入 GitHub 仓库的 Jekyll 博客项目。保留原有的白底、浅薄荷绿大马士革纹理。首页介绍文字下方展示 `assets/images/home-hero.webp`。主图下方的联系邮箱写在 `_config.yml` 的 `email` 中，点击即可发信。

## 方案说明

- 网站：Jekyll + GitHub Pages
- 可视化后台：Pages CMS（https://app.pagescms.org/）
- 文章：Markdown 文件，保存在 `_posts/`
- 图片：保存在 `assets/images/`
- 背景纹理：`assets/images/damascus-pattern.webp`，由 `assets/css/style.css` 引用
- 发布：Pages CMS 保存后提交到 GitHub；GitHub Actions 自动构建并部署
- 后台权限：由 GitHub 仓库写入权限控制。请只给可信任的账号写入权限。

## 第一步：上传到 GitHub

1. 在 GitHub 新建一个仓库，例如 `suye-blog`。
2. 如果希望博客公开访问，仓库可以设为 Public；这意味着仓库源码和文章文件也会公开。若希望源码私有，请先确认你的 GitHub 账号/组织是否支持私有仓库发布 GitHub Pages。
3. 将本项目全部文件上传到仓库根目录，确保 `.github` 和 `.pages.yml` 也上传。
4. 在仓库 Settings → Pages → Build and deployment 中，将 Source 设为 **GitHub Actions**。
5. 打开 Actions，等待 `Build and deploy Jekyll site` 工作流完成。成功后 GitHub 会显示网站地址。

## 第二步：连接可视化编辑器 Pages CMS

1. 打开 https://app.pagescms.org/ ，使用 GitHub 账号登录。
2. 按提示安装/授权 Pages CMS GitHub App，并选择你的博客仓库。
3. Pages CMS 会读取仓库根目录的 `.pages.yml` 配置。
4. 进入“文章管理”即可新建、编辑文章；正文使用富文本编辑器，封面和正文图片可上传到仓库的 `assets/images/`。
5. 保存后 Pages CMS 会把改动提交到 GitHub，Actions 随后自动重新构建网站。

## 第三步：新增文章

在 Pages CMS 的“文章管理”中创建文章，填写：
- 文章标题
- 发布日期
- 文章分类
- 摘要
- 封面图片（可选）
- 标签（可选）
- 正文（富文本编辑器）

保存后查看 Actions 是否部署成功，再打开网站的“文章”栏目。

## 重要提醒

- 本项目提供的是可部署的初始骨架；首次上线请检查 GitHub Actions 构建结果。
- Pages CMS 是第三方服务，授权时请核对它申请的仓库权限。
- 文章和图片保存在 GitHub 仓库中。不要上传身份证件、私人资料、未获授权的图片或其他敏感内容。
- Pages CMS 的配置格式和功能可能更新；若后台提示配置字段不兼容，以 Pages CMS 当前官方文档为准：https://pagescms.org/docs/
- 当前没有预置示例文章，因此文章列表初始显示“暂无内容”。
- 全站背景使用 `assets/images/damascus-pattern.webp`。更换背景时上传新的 WebP，并确认 `assets/css/style.css` 中的文件名一致。原 PNG 仅作源图保留，页面不再加载它。
