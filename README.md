# hyacine279.github.io

Hexo 博客源码。站点地址：https://hyacine279.github.io

> 2026-08 重建：此前仓库里只有 `hexo generate` 的产物，源码从未入库。
> 现在仓库存**源码**，GitHub Actions 负责构建并发布到 GitHub Pages。

## 写文章

```bash
npx hexo new "文章标题"        # 生成 source/_posts/文章标题.md
npx hexo server               # http://localhost:4000 本地预览
git add . && git commit -m "post: 文章标题" && git push
```

推送到 `master` 后 Actions 自动构建部署，约 1~2 分钟生效。**不要再用 `hexo deploy`。**

文章 front-matter 里的 `photos` 字段可以指定首页封面图，例如 `photos: /img/xxx.jpg`（图片放 `source/img/`）。

## 环境

- Node 20+（本地实测 22 可用）
- `npm install` 即可，无需全局安装 hexo，用 `npx hexo` 调用

## 结构

| 路径 | 说明 |
|---|---|
| `_config.yml` | 站点配置。`url` 必须是 `https://hyacine279.github.io`，`permalink` 不要改，否则旧文章链接会失效 |
| `source/_posts/` | 文章 Markdown |
| `source/img/` | 图片资源 |
| `themes/paper/` | 主题（fork 自 [random-yang/paper](https://github.com/random-yang/paper)，含本地改动：`layout/includes/footer.pug` 加了不蒜子访问量统计） |
| `.github/workflows/deploy.yml` | 构建与部署 |
