---
name: read-x-without-login
description: 免登录、免 API Key 读 X（Twitter）帖子全文、长文（Article）、串与回复：FxTwitter 公开接口为主力，vxTwitter/oEmbed 兜底。当用户贴 x.com/twitter.com 状态链接、要读/总结/保存一条帖或一篇 X 长文时使用。
---

# 免登录读 X

不需要浏览器、不需要登录、不需要 API Key。路线顺序：**FxTwitter 主力 → vxTwitter 备用 → oEmbed 保底**。汇报时点名实际产出文本的那条路线。

## 主力：FxTwitter

`scripts/fetch.py` 调 `https://api.fxtwitter.com`（公开免费、无鉴权），Python 3.9+ 标准库即可：

```bash
python3 scripts/fetch.py "<状态 URL 或 id>" --expand-parent --expand-embeds
```

- `--download <dir>`：保存帖内照片到指定目录（只存照片，视频留 URL）。
- 成功：stdout 一个 JSON，`"ok": true`，`post.text` 存在；X 长文在 `post.article`（title + markdown，图片在 `article.images` 与 markdown 内）。
- `--expand-parent` 取被回复的原帖；`--expand-embeds` 取长文内嵌的帖子（`--max-embeds` 默认 10）。
- `/i/article/<id>` 没有状态本体，脚本退出 1——向用户要分享这篇长文的状态链接。

读结果：有 `post.article` 先讲长文 markdown；否则先 `post.text`，纯回复帖再补 parent。附上用户需要看的照片/视频 URL。用用户语言回答。

失败：stderr 输出 `{"ok": false, "error": ...}` 并退出 1。`PRIVATE_TWEET`/401 = 受保护账号，读不了，如实说；`NOT_FOUND`/404 = 帖子不存在或已删；其他错误原样报告。

## 备用与保底

- FxTwitter 不可用时试 vxTwitter 同构接口（`api.vxtwitter.com`，路径同为 `/<user>/status/<id>` 风格，以其文档为准）。
- 再不行用 oEmbed（`publish.twitter.com/oembed?url=...`）拿嵌入文本——只有单帖、无串无回复，明确告诉用户这是保底粒度。
- 三条都失败才考虑浏览器路线，并说明为什么。

## 读串与回复的纪律

- 先核对返回的作者/根帖 ID 与用户给的链接一致，再总结。
- 分段别混：作者自己的串、被引用的他人帖、回复区反应，是三回事；回复不算作者主张。
- 长文正文按长文呈现，标题行与代码块是正文的一部分，用户要全文时不许丢代码块。
- 回复列表在免登录路线下通常不完整——回复数是下限不是总数，汇报时明说。
- 帖子实质在图片里时（文档/设置/聊天截图），下载照片看；小图不清取大图。视频/GIF 本路线不支持，明说。

## 边界

- 只读用户点名的帖子，不批量采集、不循环重试。公开接口免费，但请求量保持克制。
- 依赖第三方公开接口可用性，接口变更或停服时本技能降级到备用路线。
- 受保护账号、私密内容读不了，不绕。
