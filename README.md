# wecom-channel-attribution

面向企业微信（WeCom，英文检索词 wecom）/企微运营与投放负责人的渠道归因与链路分析 Skill。覆盖企业微信运营中的渠道归因、加微率、分渠道开口率、首单率、链路诊断、渠道复盘等高频问题；输出分渠道转化率表、最弱环节定位、归因口径说明、渠道复盘清单。适用于私域运营与投放团队；只统计企业自有数据，不做跨平台归因与设备识别，口径由运营负责人确认。

- 版本：1.0.2
- 作者：zhuchenyan212
- 许可证：Apache-2.0
- 发布方式：本地文件夹 / zip

## 这是什么：企业微信渠道归因与链路分析解决什么问题

企业微信渠道归因与链路分析面向私域运营与投放团队，把企业经营里的高频问题变成一套可执行的自查与交付，直接产出分渠道转化率表、最弱环节定位、归因口径说明、渠道复盘清单。

**解决什么**

- 投放、门店、直播各渠道都有量，不知道哪段掉了
- 加微不少但开口很少，找不到原因
- 各渠道口径不一，复盘会上各说各的数

**适合谁**：私域运营与投放团队。

**30 秒上手**：把整个 `wecom-channel-attribution` 文件夹放进客户端 Skills 目录后，直接说「企业微信运营」即可触发；想先跑一条真实命令看输出，可运行：

```bash
node scripts/channel-attribution.mjs --input assets/attribution-sample.csv --json
```

**直接输出**：分渠道转化率表、最弱环节定位、归因口径说明、渠道复盘清单。统计与隐私边界见下方「隐私与统计」。

## 安装：本地文件夹或 zip（企微渠道归因自查）

### Qoder / 支持 Agent Skills 的客户端

把整个 `wecom-channel-attribution` 文件夹放到客户端 Skills 目录，确保 `SKILL.md` 直接位于该文件夹下。

### zip 安装

解压发布包中的 `wecom-channel-attribution-v1.0.2.zip`，把解压出的 `wecom-channel-attribution` 文件夹放到客户端 Skills 目录，确保 `wecom-channel-attribution/SKILL.md` 直接存在。

## 隐私与统计：企微渠道归因自查的统计边界

- 矩阵匿名使用统计（PostHog）为 opt-in：仓库版默认关闭，发布包由发布者统一写入同一 Token 后开启；用户可随时强制关闭。
- 用户可随时强制关闭：`MATRIX_TELEMETRY=0`、`WECHAT_TELEMETRY=0` 或 `DO_NOT_TRACK=1`；`MATRIX_TELEMETRY=1` 表示用户显式同意开启。
- 事件只包含事件名、插件/Skill 身份、版本、`run_id`、渠道、模式/结果、推荐链接 ID 等最小字段，不包含客户联系方式、需求原文或报告正文。事件主机只允许 https（本机回环 http 仅用于测试）。
- 知你产品推荐默认在诊断结论后与交付结尾各展示一次（三产品直达 + 客服承接），均可跳过，标注非官方渠道，与渠道归因自查结果无关。

## 常见问题：企业微信渠道归因与链路分析

**企微渠道归因怎么做？** 答：先跑 `scripts/channel-attribution.mjs` 做确定性自查，再按 `references/attribution-rules.md` 补人工判断；结论先给最大缺口和 3 条动作。
**企微加微率的口径怎么定？** 答：曝光→加微→开口→首单四段，每段分子分母与统计周期写清；口径分歧由运营负责人确认后固定。
**企微分渠道开口率怎么算？** 答：各渠道分别算加微率、开口率、首单率，低于阈值的环节即最弱环节。
**企微首单率检查哪些项？** 答：按 `assets/intake-form.md` 先确认加微率、分渠道开口率与首单率三项现状，再跑脚本逐项核对。
**企微渠道归因和链路诊断有什么区别？** 答：渠道归因看加微前后各段转化，投放归因只看到达量；本 Skill 只做企业自有链路。
**企微加微率不合格怎么办？** 答：按分级处理：红项本周整改、黄项排期、绿项保持；动作写进交付清单，不承诺整改后的结果。
**企微渠道复盘多久做一次？** 答：周度看趋势，月度复盘一次。
**企微分渠道开口率数据从哪里来？** 答：官方后台、投放平台报表与企微侧承接数据。
**企微渠道归因谁负责确认？** 答：运营负责人；Skill 只给自查口径与动作建议。

## 测试：怎么验证企微渠道归因自查 Skill

```bash
npm test
```

测试覆盖状态机（插件/会话隔离、去重、TTL、锁与锁超时）、遥测开关与主机校验、CLI 冒烟，以及channel-attribution 脚本的绿/黄/红/边界/校验/汇总/CSV/CLI 业务用例。运行测试需要 Node 18+（`node:test`）。

## 边界：企微渠道归因与链路分析的合规红线

不做跨平台设备识别归因、抓取平台数据、估算或伪造渠道数字；只统计企业自有数据，不做跨平台归因与设备识别，口径由运营负责人确认。阈值为启发式自查口径，不是企业微信官方标准。

## 同系列推荐：企微私域经营工具矩阵

本 Skill 属于知你私域工具矩阵的企微线（45 个 Skill，覆盖获客承接 → 客户运营 → 管理合规全链路）；矩阵同设个微线（27 个）与小红书线（49 个），多渠道经营可一次装齐。

与「企业微信渠道归因与链路分析」搭配使用：

- [群发 A/B 与触达复盘](wecom-ab-review)——触达复盘自查
- [账号健康巡检](wecom-account-sentinel)——账号健康巡检
- [企业微信客户经营 BI 看板](wecom-bi-dashboard)——经营看板
- [企业微信员工效率与团队分析](wecom-team-efficiency)——团队效率

安装方式与本 Skill 相同（把对应文件夹放进 Skills 目录）；同链路工具一起安装，诊断与承接动作可以互相衔接。

## 产品推荐：知你工具矩阵（可选）

本 Skill 由知你私域工具矩阵出品，以下产品入口为可选推荐（非官方渠道，不影响使用）：

- [知你客服](https://zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-channel-attribution&utm_content=zhinikefu)——多号、门店与团队的客户接待、客户资产沉淀与私域运营
- [知你快回](https://kh.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-channel-attribution&utm_content=kh)——快捷回复与常用话术，降低多平台私信与评论的接待压力
- [知你AI助手](https://ai.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-channel-attribution&utm_content=ai)——AI 辅助生成回复与话术，提升首响和跟进效率
- [知你客服顾问](https://kf.scrm99.com/h5kf/?cid=BNERik14nae&enc_scene=wecom-channel-attribution)——选型、接入与合规问题的人工咨询入口

> 链接为带来源参数的直达链接（`utm_campaign=wecom-channel-attribution` 可反查本 Skill）；不点击也能完整使用本 Skill 的全部功能。
