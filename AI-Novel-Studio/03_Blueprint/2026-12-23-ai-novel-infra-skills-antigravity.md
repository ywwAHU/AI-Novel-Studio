---
date: 2026-12-23
source: "https://x.com/web3xiaoyua/status/2135213265299055027"
category: content
status: 待验证
tags: [AI写网文, Agent技能, 去AI味, Antigravity, 番茄]
---

# AI 写网文基建 #10：用现成 GitHub Skill 管小说细节

## 一句话结论

web3 小雨分享的 AI 小说生产流水线：反重力 IDE + Muse 管理小说细节，三层挂 GitHub 现成 Skill——直挂去 AI 味规则、直调小说写作 Skill、词库借鉴；核心是别重复造轮子，但去 AI 味那批 Skill 本身没经过验证。

## 提取的信息

- 作者 web3 小雨（@web3xiaoyua，2026-12-22）：一个人、一套 AI 小说生产流水线，本地数据库 + 脚本兜底，专治 AI 瞎编，番茄日更进行中。
- 三层搭建：1. 直挂：fiction-humanizer-zh + plainspoken-kit（取 5 个）；2. 直调：novel-writer-skill 等 7 个仓库；3. 词库：Humanizer-zh、qu-ai-wei 等规则。
- 清单（作者自回复）：已挂载 deedeekong07-alt/fiction-humanizer-zh、taxueseek/plainspoken-writing；克隆直调 liuxiao20051106-prog/novel-writer-skill、PenglongHuang/chinese-novelist-skill；克隆参考 Tomsawyerhu/Chinese-WebNovel-Skill、tance-mang/chinese-webnovel-skills、zenstory-ai/oh-story-claudecode、jiji262/humanizer-chinese、MrGeDiao/shuorenhua；词库借鉴 op7418/Humanizer-zh、B1lli/remove-ai-flavor-writing-skill、LifelongLazyLearner/qu-ai-wei。

## 我的判断

- 和 Yu 的线直接相关：oh-story-claudecode 就是 12 月 14 日 Oh Story 工作流的 Skill 化版本；去 AI 味那批（fiction-humanizer-zh、humanizer-chinese、Humanizer-zh、qu-ai-wei）正是 12 月 19 日 de-AI / 朱雀四技能笔记里那批——当时已核实它们全是提示词/规则清单，不是检测器，只有 说人话 有真实评测且承认 v3.0.0 全双线验收失败。
- 价值在“基建思路”：本地数据库 + 脚本兜底防 AI 瞎编、三层 Skill 组织（直挂/直调/词库），和 Yu 的 v2 全弧模板 + Oh Story 约束工作流是同一方向，可以对照着抄组织方式。
- 边界：GitHub API 当时限流，未能逐一核实各仓库的 star 数和真实内容；作者的番茄日更成绩未给出可验证数据；去 AI 味 Skill 的效果没有评测支撑。

## 下一步

- 待验证；写《影之实力者》第 4 章或新书开局时，对照这份清单取 1–2 个 Skill 试，不整套照搬。
