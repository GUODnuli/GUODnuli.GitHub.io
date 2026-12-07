# Zxs Personal Site (`guodnuli.github.io`)

Monorepo 架构个人站：

- `blog/` — Astro 7 静态博客（支持 KaTeX 数学公式、Shiki 代码高亮、分类/标签即时筛选与 2023 Hexo 旧链接自动跳转）
- `api/` — Phase 2 预留：Rust 边缘 API（Cloudflare Workers + `workers-rs` + D1）
- `games/` — Phase 3 预留：Rust → WebAssembly (`wgpu` + `Trunk`) 浏览器渲染与小游戏实验

## 常用命令

```bash
pnpm dev      # 本地启动博客开发服务器 (http://localhost:4321)
pnpm build    # 构建生产静态产物至 blog/dist/
pnpm preview  # 本地预览构建产物
```

## 旧版 Hexo 归档

2023 年版 Hexo 静态站点已完整保留在 `archive-hexo-2023` 分支。
