---
name: miniprogram-compat
description: Use when working on WeChat Mini Program UI, WXML, WXSS, page layout, components, typography, Chinese text wrapping, card/button interactions, WeChat Developer Tools rendering, or real-device compatibility issues. If the mini program task mentions CloudBase, 云开发, cloud functions, cloud storage, database, auth, or AI model capabilities, route to the local CloudBase skills first and warn if they are missing.
---

# Mini Program Compatibility

## When To Use

Use this skill for WeChat Mini Program interface work, especially tasks involving:

- WXML/WXSS page or component layout
- Chinese typography, title sizing, line-height, or font fallback
- Card-like tap targets, buttons, lists, tabs, or upload/capture flows
- Text wrapping, width shrinkage, unexpected Flex behavior, or oversized cards
- WeChat Developer Tools or real-device rendering differences


## CloudBase Routing

If a mini program task mentions any of the following, this skill is not sufficient by itself:

- CloudBase, 腾讯云开发, 云开发, TCB, `wx.cloud`
- 云函数, cloud functions, HTTP functions
- 云存储, cloud storage, file upload/download, temporary URLs
- 云数据库, document database, MySQL/relational database
- 登录鉴权, OPENID/UNIONID, auth providers
- 内置大模型, AI model, generateText, streamText, image generation

Required behavior:

1. Prefer the local CloudBase skills under `/Users/leacentsong/.agents/skills/cloudbase/`.
2. Read the relevant CloudBase skill before implementing CloudBase-related code. Common entry points:
   - `/Users/leacentsong/.agents/skills/cloudbase/SKILL.md` for general CloudBase routing.
   - `/Users/leacentsong/.agents/skills/cloudbase/references/miniprogram-development/SKILL.md` for Mini Program + CloudBase integration.
   - `/Users/leacentsong/.agents/skills/cloudbase/references/cloud-functions/SKILL.md` for cloud functions.
   - `/Users/leacentsong/.agents/skills/cloudbase/references/cloud-storage-web/SKILL.md` for Web SDK cloud storage.
   - `/Users/leacentsong/.agents/skills/cloudbase/references/no-sql-wx-mp-sdk/SKILL.md` for Mini Program document database.
   - `/Users/leacentsong/.agents/skills/cloudbase/references/auth-wechat/SKILL.md` for Mini Program identity.
   - `/Users/leacentsong/.agents/skills/cloudbase/references/ai-model-wechat/SKILL.md` for Mini Program AI model calls.
3. If `/Users/leacentsong/.agents/skills/cloudbase/SKILL.md` does not exist, tell the user that local CloudBase skills are missing and ask them to install/download the CloudBase skills before proceeding with CloudBase-specific implementation.
4. Continue using this skill only for the UI/WXSS/font/layout compatibility parts of the same task.

## 云函数错误排查

- 当小程序相关任务中出现云函数错误、调用异常、返回结构不符合预期、云端日志与本地表现不一致时，第一时间检查本地云函数代码与云端已部署版本是否一致。
- 检查内容至少包括函数名、环境 ID、`cloudfunctions/` 下对应函数目录、入口文件、`core.js`/业务文件、`package.json`、环境变量和最近一次部署时间；不要先假设是模型、数据库或前端调用问题。
- 如果发现本地已修改但云端未部署，应先按 CloudBase 规则部署对应云函数，再继续验证错误是否仍存在。

## Required Workflow

1. Before editing mini program UI code, read `references/font-and-layout.md` completely.
2. Prefer stable Chinese sans-serif typography and simple, predictable layout structures.
3. Treat browser CSS results as insufficient evidence for WXSS behavior.
4. After edits, run the project mini program checks when available, for example `npm run check` or the repo-specific verifier.
5. When the change is visually risky, state that WeChat Developer Tools and real-device validation are still needed if they were not run.

## Design Bias

- Use ordinary block flow or single-layer Flex for core vertical lists and operation modules.
- Use `view` with `bindtap`, `hover-class`, `role="button"`, and `aria-label` for complex card tap targets.
- Avoid using native `button` as a complex multi-element card wrapper.
- Keep decoration out of width-critical text containers.
- Investigate layout constraints before changing font size when Chinese text wraps too aggressively.
