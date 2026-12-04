# 个人科研主页（Jekyll · GitHub Pages）

现代简约风格的学术个人主页，包含：首页（个人名片 / 关于我 / 最新动态 / 精选论文）、
论文发表、学术报告、个人简历四个板块，支持深浅色自动切换与移动端适配。

## 目录结构

```
├── _config.yml          # 站点与个人信息（先改这里）
├── _data/
│   ├── navigation.yml   # 顶部导航菜单
│   └── news.yml         # 首页「最新动态」
├── _layouts/            # 页面布局（default / home / page / publication）
├── _includes/           # 头部、导航、页脚、论文卡片组件
├── _pages/              # 各页面内容（Markdown，直接改文字即可）
│   ├── about.md         # 首页自我介绍
│   ├── publications.md  # 论文列表页（自动按年份分组）
│   ├── talks.md         # 学术报告
│   └── cv.md            # 个人简历
├── _publications/       # 论文集合：每篇论文一个 .md 文件
└── assets/
    ├── css/main.css     # 全部样式（主题色等在 :root 变量里）
    └── images/          # 头像与图片资源
```

## 三步部署到 GitHub Pages

1. **建仓库**：在 GitHub 新建公开仓库，名字必须是 `<你的用户名>.github.io`。
2. **推送代码**：
   ```bash
   git init
   git add .
   git commit -m "init: my academic homepage"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/<你的用户名>.github.io.git
   git push -u origin main
   ```
3. **开启 Pages**：仓库 → Settings → Pages → Source 选「Deploy from a branch」，
   分支选 `main` / 目录选 `/(root)` → Save。约 1–2 分钟后访问
   `https://<你的用户名>.github.io` 即可。

> 如果仓库名不是 `<用户名>.github.io`（例如 `homepage`），请把 `_config.yml`
> 里的 `baseurl` 改成 `"/homepage"`，访问地址变为
> `https://<用户名>.github.io/homepage/`。

## 填写自己的内容

| 要改什么 | 改哪里 |
| --- | --- |
| 姓名、单位、邮箱、Scholar/GitHub 链接 | `_config.yml` 的 `author` 段 |
| 头像 | 替换 `assets/images/avatar.svg` 为 `avatar.jpg/png` 并同步修改 `_config.yml` |
| 首页自我介绍 | `_pages/about.md` |
| 最新动态 | `_data/news.yml` |
| 新增一篇论文 | 在 `_publications/` 复制一个 `.md` 改 front matter；加 `selected: true` 可上首页精选 |
| 简历内容 | `_pages/cv.md`（浏览器打印即得 PDF） |
| 主题颜色 | `assets/css/main.css` 顶部 `:root` 变量 |

## 本地预览（可选）

需要安装 Ruby 3.x 与 Bundler：

```bash
bundle install
bundle exec jekyll serve
# 打开 http://localhost:4000
```

不装 Ruby 也不影响部署——GitHub 会在云端自动完成构建。
