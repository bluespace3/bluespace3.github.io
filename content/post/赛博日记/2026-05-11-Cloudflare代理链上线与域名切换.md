---
title: '2026-05-11-Cloudflare代理链上线与域名切换'
categories: ["赛博日记"]
date: 2026-05-11T23:59:40+08:00
lastmod: 2026-12-10T23:55:46+08:00
draft: false
---
# 赛博日记 - 2026-05-11

## 🌐 Cloudflare + Nginx + OpenClaw 部署
- 域名调整：bluespace.eu.org → mm.skyspace.eu.org
- SSL 模式：Full/Full Strict（复用 skyspace Origin CA 证书）
- 代理链：https://mm.skyspace.eu.org → Cloudflare → 服务器 nginx (443) → Mac OpenClaw (Tailscale xxx.xxx.xxx.xxx:18789)
- 验证通过：HTTP 200，页面正常返回
- 下一步：需手动在 ~/.openclaw/openclaw.json 中配置 gateway.auth 为密码认证