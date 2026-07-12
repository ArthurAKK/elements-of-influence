# NOTES — 教学偏好与工作笔记

## 用户偏好
- **语言**：中英对照。讲解中文为主；技巧/原则名称、关键术语、原文引用保留英文。
- **课程节奏**：每节短、可快速完成，必须有即时反馈（测验/练习）。
- **场景导向**：四大场景全要——职场/领导、销售/谈判、日常人际、演讲/内容。每个技巧尽量给跨场景例子。
- **零基础**：从心智模型搭起，不要一上来堆术语。
- **边界**：操纵术只学识别与防御，不教施行（见 MISSION「Out of scope」）。

## 待办 / 下次开课要点
- [ ] 确认用户是否愿意加入社群（影响 RESOURCES 的 Wisdom 部分）。
- [x] 第 1 课：影响力工具箱（顺从vs承诺 + 三家族 + 适应性）。已交付并发布。
- [x] 第 2 课：理性家族 · 逻辑说服（主张→证据→推理；三大反噬陷阱）。已交付；`lessons/0002-logical-persuading.html`。已 commit（33c91e3），**待推送**。
- [x] 第 3–10 课：一次批量交付（2026-07-12），全课 10 课完成。见下「课程结构」。**尚未 commit / 未推送**。
- [ ] 后续：无新课可上。转入**实战复盘**模式——让用户带真实场景走诊断流程、选招、事后拆解（第 10 课 ask 已埋此钩）。
- [ ] 找/补：中文实战社群、横向影响案例（见 RESOURCES「Gaps」）。
- [ ] 尚无技能掌握证据：用户还没做过任一课的测验/反馈。下次可先问练习结果再定深度。

## 课程结构（10 课全景）
- L1 工具箱（顺从vs承诺 · 三家族 · 适应性）
- L2 逻辑说服 ｜ L3 借势+交换 ｜ L4 明确表态+理性家族诊断（理性家族收齐）
- L5 建立交情+动用关系（关系家族）
- L6 征询参与+结盟 ｜ L7 诉诸价值观+以身作则（感召家族，10 招收齐）
- L8 Cialdini 七原则（视角切换：为什么人会说 yes）
- L9 暗面：识别与防御 ｜ L10 综合诊断 capstone（五步诊断流程 + 四场景交错实战）
- 每课复用 `assets/style.css` + `assets/quiz.js`，各含 4 题即时反馈测验；术语全部锚定 `reference/glossary.html`（已含全部 10 技巧 + 7 原则，无需改动）。
- 小遗留：`index.html` 的 `.soon` CSS 规则现已无引用（无害，留作未来占位复用）。

## 发布 / 运维（手机学习）
- 线上地址（GitHub Pages）：https://arthurakk.github.io/elements-of-influence/ ——用户的手机学习入口。
- 仓库：`arthurakk/elements-of-influence`；本地 `/Users/arthurkwan/Claude/Teach` 是 git repo（分支 main），**未配置 remote**。
- 发布方式：每次用一次性 PAT 临时推送 `git push https://x-access-token:<token>@github.com/arthurakk/elements-of-influence.git main`；token 只用于内存中的单条命令，**不写入任何文件**，用完提醒用户去 https://github.com/settings/tokens 撤销。
- `headroom_memory.db` 是 MCP 本地库，**勿提交**。
- ⚠️ 成本教训：本会话累计成本一度冲到 $222，根因是巨量 skill/tool 上下文 + GateGuard 每次操作翻倍。**下次开课建议以 `ECC_GATEGUARD=off` 启动会话**，并一次性批量出多课，减少来回。

## 教学法备忘
- 重 storage strength：多用提取练习、间隔、跨家族交错。
- quiz 选项保持等长、不靠格式泄题（quiz.js 已支持）。
- 复用 assets/（style.css、quiz.js）；新可复用件先进 assets/ 再链接。
