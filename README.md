# 苏苏的词元 文档站

苏苏的词元（SusuToken）文档站，基于 VitePress 构建并发布到 GitHub Pages。

## 本地开发

```bash
npm install
npm run docs:dev
```

## 构建检查

```bash
npm test
npm run build
```

## 发布

推送到 `main` 分支后，GitHub Actions 会构建 `docs/.vitepress/dist` 并发布到 GitHub Pages。

自定义域名：

- https://docs.susutoken.com

## 目录

- `docs/`: VitePress 站点源码（首页、旧版兼容页面 `/quickstart`、`/faq`、`/clients/*`）
- `docs/docs/`: 中文文档内容（`/docs/*`）
- `docs/en/docs/`: 英文文档内容（`/en/docs/*`）
- `docs/.vitepress/`: 站点配置与主题扩展
- `docs/public/`: 静态资源与图片
