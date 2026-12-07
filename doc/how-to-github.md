# how-to-github.md — 部署到 GitHub Pages 的操作手册

本博客基于 [Celeste](https://github.com/nicoelayda/celeste) 主题（Poole 系），Jekyll 静态站点，托管在 GitHub Pages。数学公式用 MathJax 3，图片走 GitHub + jsDelivr（图床方案此处不展开）。

---

## 1. 首次部署（三步走）

### ① 在 GitHub 上建仓库

**推荐：建一个名为 `<你的GitHub用户名>.github.io` 的仓库**（例如 `liste.github.io`）。

这样你的博客地址就是 `https://<用户名>.github.io`，URL 最干净，`_config.yml` 里 `baseurl` 保持 `""` 不用动。

> 备选方案：也可以建普通仓库（如 `blog`），但站点会挂在 `https://<用户名>.github.io/blog/` 下，且 `_config.yml` 的 `baseurl` 必须改成 `"/blog"`，所有链接路径都受影响。不建议，除非你想在同一账号下放多个站。

仓库建好后**先不要**勾选自动生成 README（本地已有）。

### ② 本地 git 初始化并推送

```bash
cd D:/Blog

git init
git add .
git commit -m "init: jekyll blog with celeste theme + mathjax"

# 关联远程仓库（把 yourname 换成你的 GitHub 用户名）
git branch -M main
git remote add origin https://github.com/yourname/yourname.github.io.git
git push -u origin main
```

### ③ 开启 GitHub Pages

1. 打开仓库页面 → **Settings** → 左侧 **Pages**
2. **Build and deployment → Source** 选 `Deploy from a branch`
3. **Branch** 选 `main`，目录选 `/ (root)`，保存
4. 等一两分钟，访问 `https://<用户名>.github.io` 即可

之后每次 `git push`，Pages 会自动重新构建，不用手动操作。

---

## 2. 部署前必须改的配置

**`_config.yml`**（搜 `TODO` 即可找到）：

```yaml
title: 站点标题
url: https://<用户名>.github.io # 必须改成真实地址，否则 atom.xml、绝对链接全错
author:
  name: 你的名字
  url: https://github.com/<用户名> # 页脚 GitHub 图标的链接
  email: 可选
```

**`_layouts/default.html`**：导航栏中间的 logo 字母（第 10 行的 `C`）可以改成你名字的首字母。

**`index.html` / `about.md`**：首页的 "Hello, world!" 和 about 页内容都是主题示例，直接改成你自己的。

---

## 3. 日常写文章

文章放 `blog/_posts/`，文件名必须严格是 `年-月-日-标题slug.md` 格式，例如：

```
blog/_posts/2026-12-07-my-first-post.md
```

### 文章模板

```markdown
---
layout: post
title: 文章标题
math: true # 只有需要数学公式时才加这一行
---

正文……
```

- 文件名里的日期决定文章的 URL 和排序，**不要写未来的日期**，否则 GitHub Pages 默认不发布。
- 站点首页 `https://<用户名>.github.io` 显示最近 5 篇，博客列表页在 `/blog/`。

### 数学公式

在 front matter 加 `math: true` 后：

- 行内公式：`$E = mc^2$` 或 `\(E = mc^2\)`
- 块级公式：`$$...$$` 或 `\[
...\]`

示例文章见 `blog/_posts/2026-12-07-math-demo.md`。

**坑点：**

1. kramdown（GitHub Pages 用的渲染器）会把 `$...$` 之间的内容当公式，所以正文里写价格"$5 and $10"可能被误判。避免方式：价格前后用别的写法，或用 `\$` 转义。
2. 代码块（``` 围栏）内的内容不会被渲染成公式，可放心写。
3. 没加 `math: true` 的页面不会加载 MathJax 脚本，页面速度不受影响。

### 图片

用 GitHub + jsDelivr 图床时，Markdown 里直接引用 jsDelivr 的 URL 即可：

```markdown
![说明](https://cdn.jsdelivr.net/gh/<用户名>/<图床仓库>@main/path/to/img.png)
```

---

## 4. 本地预览

本机 Ruby 在 `C:\tools\ruby33`，jekyll 以 user gem 安装（`C:\Users\liste\.local\share\gem\ruby\3.3.0\`）。注意 PATH 里 WindowsApps 有一个坏的 `jekyll` shim，直接敲 `jekyll` 会报错，用完整路径：

```bash
cd D:/Blog
JEKYLL_NO_BUNDLER_REQUIRE=true /c/tools/ruby33/bin/ruby.exe \
  /c/Users/liste/.local/share/gem/ruby/3.3.0/gems/jekyll-4.4.1/exe/jekyll serve
```

以下命令都可能遇到问题，但大致思路是用 bundle 把 jekyll 装上，再用 jekyll 调试工程。

```bash
bundle install
bundle update jekyll
bundle exec jekyll serve
```

然后浏览器打开 `http://localhost:4000`，改动保存后自动刷新（`Ctrl+C` 停止）。

> 提示：可以把上面那条命令存成 shell 别名，或者以后执行 `gem install jekyll --user-install` 修复 binstub 后就能直接用 `jekyll serve`。

本地构建时若看到 `Conflict: _site/404.html` 提示，是主题自带的小噪音（404 页在两个位置输出），线上部署不受影响，可忽略。

---

## 5. 常用 git 操作备忘

```bash
# 写完新文章后
git add blog/_posts/2026-12-07-xxx.md
git commit -m "post: xxx"
git push          # 推上去等 1-2 分钟自动构建

# 看部署状态：仓库页 Actions 标签，或 Settings → Pages 显示的最新部署时间

# 改了主题样式（_sass/）或布局（_layouts/）后同样 push 即可
```

如果 push 后页面没更新：

1. 等 2-3 分钟再强刷（`Ctrl+F5`）
2. 查看仓库 **Actions** 页是否构建失败（构建报错会发邮件）
3. 检查 `_config.yml` 的 `url` 是否填对

---

## 6. 目录速查

```
D:/Blog/
├── _config.yml          # 站点配置（title/url/author 都在这）
├── _includes/
│   ├── head.html        # <head> 模板
│   └── mathjax.html     # MathJax 加载逻辑（条件：page.math == true）
├── _layouts/
│   ├── default.html     # 全局布局：导航栏 + 页脚
│   ├── post.html        # 文章页
│   └── page.html        # 普通页面
├── _sass/               # 主题样式源码（SCSS）
├── blog/
│   ├── _posts/          # ★ 文章都放这里
│   └── index.html       # 博客列表页
├── css/style.scss       # 样式入口（@import _sass 下的文件）
├── fonts/               # FontAwesome 字体
├── index.html           # 站点首页
├── about.md             # 关于页
├── 404.html             # 404 页
└── atom.xml             # RSS 订阅
```
