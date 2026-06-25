# OKLE 官网（okla.me）

OKLE 桌面 AI 工作台官网 · 纯静态站，部署在 Cloudflare Pages（镜像 OKAI 流程）。

## 部署
```bash
cd okle-website
env -u HTTP_PROXY -u HTTPS_PROXY -u http_proxy -u https_proxy -u ALL_PROXY -u all_proxy \
  npx wrangler pages deploy public --project-name=okle --branch=main
```

- 静态文件：`public/`
- 下载指向：GitHub releases `ponyso/okle-releases`
- 自定义域：okla.me（阿里云购买，DNS 指向 Cloudflare Pages）
