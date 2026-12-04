# Ruoxian's Blog

个人博客源码，基于 Hexo 7.3.0 和 ShokaX 0.5.4。

- 源码仓库：https://github.com/0606x/shokax-can
- 博客地址：https://0606x.github.io
- 静态页面发布仓库：https://github.com/0606x/0606x.github.io（main 分支）

## 本地运行

安装 Node.js 20 或更高版本，以及 pnpm 10.13.1，然后执行：

```bash
git clone https://github.com/0606x/shokax-can.git
cd shokax-can
pnpm install --frozen-lockfile
pnpm server
```

## 构建和发布

```bash
pnpm build
```

构建命令先运行 Hexo，再通过 Pagefind 生成搜索索引，输出到 `public/`。Pagefind 首次运行需要联网下载。仅运行 `hexo generate` 不会更新搜索索引。

需要更新线上博客时，在配置好 GitHub 推送权限后执行：

```bash
pnpm build
pnpm deploy
```

`pnpm deploy` 会将生成文件推送到发布仓库；源码修改则通过 Git 提交并推送到本仓库。

## 目录与配置

- `_config.yml`：站点信息、发布地址、Feed 和图片压缩配置。
- `_config.shokax.yml`：个人主题配置。主题升级后仍从此文件加载覆盖配置。
- `source/_posts/`：博客文章。
- `source/about/`、`source/admiration/`：关于和赞赏页面。
- `source/_data/images.yml`：背景图片列表。
- `source/_data/assets/`：背景图、头像和赞赏二维码原图。
- `scaffolds/`：新文章和页面模板。
- `package.json`、`pnpm-lock.yaml`、`pnpm-workspace.yaml`：依赖和构建配置。

主题由 `hexo-theme-shokax` 依赖提供，不需要把依赖文件复制进仓库。`node_modules/`、`public/`、`.deploy_git/`、`lightning-minify/` 是依赖、生成文件或缓存，不纳入源码版本控制。

## 可选的主题目录联接

Hexo 可以直接使用已安装的主题依赖。若想从 `themes/shokax` 浏览主题文件，可创建本地联接。

Windows PowerShell：

```powershell
New-Item -ItemType Junction -Path themes/shokax -Target (Resolve-Path node_modules/hexo-theme-shokax).Path
```

Linux / macOS：

```bash
ln -s ../node_modules/hexo-theme-shokax themes/shokax
```

该联接仅供本地使用，已在 `.gitignore` 中排除。个人配置应修改根目录的 `_config.shokax.yml`，自定义样式可放在 `source/_data/custom.styl`，避免直接修改 `node_modules/`。

项目基于 [ShokaX Can](https://github.com/theme-shoka-x/shokax-can)。许可证见 `LICENSE`。
