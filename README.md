# Aaron Skills — 一人公司方法论技能库

一个人 + 一群 AI Agent 运营多个内容平台，真实产线上跑出来的方法，提炼成可复用的 Agent 技能（SKILL.md 格式，兼容 Muse / Codex 等支持技能目录的 Agent）。

不是收集来的链接清单：每个技能都在真实生产里翻过车、改过版，写的是验收口径和坑，不只是步骤。

## 技能列表

### AI 视频生产四件套

| 技能 | 解决什么问题 | 调用示例 |
|---|---|---|
| [realistic-landscape-video](skills/realistic-landscape-video/SKILL.md) | AI 风景片一眼假、镜头间跳光：母图锁光→双联图首帧→逐镜原生声→32 秒剪辑四层流水线 | 「做一条超写实风景片」 |
| [character-continuity](skills/character-continuity/SKILL.md) | AI 影片跨镜换脸、服装漂移、双人同框串脸：选角资产、身份块、漂移诊断、修复vs重生 | 「这部片子主角每镜长得不一样怎么办」 |
| [video-prompt-craft](skills/video-prompt-craft/SKILL.md) | 视频提示词总偏离预期：六段式模板+写作纪律+分段拼接+抽帧验证闭环 | 「帮我写这条视频的提示词」 |
| [verify-generated-media](skills/verify-generated-media/SKILL.md) | 生成完不知道能不能发：逐帧验收清单，含接口报失败先查账号历史再重交 | 「验一下这条片子能不能发」 |

### Agent 工作法三件套

| 技能 | 解决什么问题 | 调用示例 |
|---|---|---|
| [active-learning](skills/active-learning/SKILL.md) | Agent 动不动说做不到：卡住先查记忆、再搜 GitHub+全网、验证确认后沉淀 | 「这个做不到」之前自动触发 |
| [memory-curator](skills/memory-curator/SKILL.md) | AI 长期记忆越记越乱找不到：时间戳格式+七大类+判断机制+防漂移 | 「整理一下记忆」 |
| [read-x-without-login](skills/read-x-without-login/SKILL.md) | 读 X 帖要登录要 Key：FxTwitter 免登录读全文/长文/串，附兜底路线 | 贴一条 x.com 链接 |

## 安装

把需要的技能目录拷进你的 Agent 技能目录即可（如 `~/.claude/skills/`、Codex 的 skills 目录，或项目内 `skills/`）：

```bash
git clone <本仓库地址>
cp -r aaron-skills/skills/realistic-landscape-video ~/.claude/skills/
```

每个技能自包含：SKILL.md 为主体，references/ 为细则，scripts/ 为配套脚本（如有）。

## 来源与署名

- realistic-landscape-video：灵感来自 @shengtang135754 的公开长文骨架，参数与验收为作者产线实测重写。
- character-continuity：原作者 Maurice Holda，MIT 许可，原文收录（见该目录 LICENSE），作者在自己产线使用并推荐。
- video-prompt-craft：六段式思想借鉴 LuoJiangYong/muse-video-skill，字段与纪律为作者实测重写。
- active-learning：触发点概念来自 @HoneyBiu《让 Muse 学会主动性学习》，执行版为作者重写。
- find-skills：上游 Vercel vercel-labs/skills（MIT），作者改造版——去掉自动安装，改为人工审查后手动安装。
- frontend-design：Apache-2.0 许可收录，见该目录 LICENSE.txt。
- every-frame-is-code：上游 kiselas/every-frame-is-code（MIT，见该目录 LICENSE），作者本地适配版。
- 其余技能为作者原创。

## 第二批收录（开源衍生）

| 技能 | 解决什么问题 | 来源 |
|---|---|---|
| [find-skills](skills/find-skills/SKILL.md) | 发现技能但拒绝盲装：审查后手动安装 | Vercel（MIT）改造 |
| [frontend-design](skills/frontend-design/SKILL.md) | 前端视觉设计指导 | Apache-2.0 收录 |
| [every-frame-is-code](skills/every-frame-is-code/SKILL.md) | 代码逐帧渲染动效片 | kiselas（MIT）适配 |

## 许可

MIT，见 [LICENSE](LICENSE)。character-continuity 目录内附其原作者的 MIT 许可文本。
