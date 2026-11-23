<p align="center">
  <img src="docs/images/logo.png" width="76" height="76" alt="zero-to-launch logo" />
</p>

<h1 align="center">zero-to-launch</h1>

<p align="center">
  <strong>先给不靠谱的点子泼冷水，再陪你把靠谱的那个写完、发上线、找到第一批真实用户。</strong>
</p>

<p align="center">
  <a href="https://github.com/zhaomason1991/zero-to-launch/actions/workflows/validate-skill.yml"><img src="https://github.com/zhaomason1991/zero-to-launch/actions/workflows/validate-skill.yml/badge.svg" alt="CI" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/Agent%20Skills-agentskills.io-2ea44f.svg" alt="Agent Skills Standard" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;/&nbsp; <strong>简体中文</strong>
</p>

<p align="center">
  <img src="docs/images/hero-banner.png" alt="zero-to-launch: 先干掉弱点子，再把幸存者发上线" />
</p>

现在用 AI 写代码太快了。很多人周五晚上冒出一个想法，AI 在旁边一路叫好，周末熬两晚就把网站或插件敲出来了。一上线才发现全是坑：压根没人愿意付钱，平台条款不让干，收款接不上，免费数据库七天不活跃就自动休眠，甚至差点把 `.env` 里的密钥推上 GitHub。

**`zero-to-launch`** 是装在 **Antigravity、Claude Code、Cursor、Codex CLI、Gemini CLI** 里的开源 Agent Skill（包含 1 个主控路由 `SKILL.md`、7 份按需加载的阶段手册、1 份跨境合规模块、7 份文档模板，以及 2 个不联网、零第三方依赖的 Python 3.9+ 本地脚本）。不管是做国内小工具、开源项目、内部效率工具，还是出海赚美元的独立产品，装上它直接用中文聊天就行：

1. **动工前先挑刺**：按你的真实时间和预算查竞品、排封号和收款雷区、测真需求，不靠谱的早点改或砍。
2. **定好后再按图施工**：把方案定稿写成 6 份明确文档，让 AI 按步写完跑测，不容易写着写着跑偏。
3. **上线前扫雷，上线后找人**：本地脚本拦截密钥和配置事故；发上线后帮你查首页、服务好首批种子用户、按周算账决定进退。

---

## 用起来什么感觉？看一段对话对比

假设你下班兼职（每周只有 4 小时维护时间），在对话框里输入：

> **“我想做个 19 美元/月的 Chrome 插件，自动抓社交平台主页资料，帮外贸人自动发 AI 开发信。”**

**平时的 AI 编程工具：**
> “很棒的想法！外贸获客需求很大。我马上帮你建好 Chrome 插件项目，先写 `manifest.json` 和页面抓取脚本……”
>
> *结果：熬两个周末写完，一测发现目标平台直接封号、收款平台拒审自动私信类工具、网页一改版根本修不过来。*

**装了 `zero-to-launch` 的 AI：**
> “先别急着写代码，这个做法有三个硬伤：
> 1. 自动抓主页加群发私信违反平台条款，用户用两天号就没了，退款和拒付会立刻压垮你；
> 2. 主流海外收款商把自动社媒群发列为禁入类目，写完也收不了钱；
> 3. 社交网站隔三差五改网页结构，你下班兼职根本维护不过来。
>
> 但‘外贸人嫌 AI 写的开发信太像机器人、又不想每月花 40 刀订大工具’这个痛点是真的。要不要把爬虫和自动发信全砍掉，改成**手动粘贴草稿，网页端免费秒查硬伤 + 29 美元买断 200 次改写**？不再碰社媒平台封号红线，这周末就能先去外贸/销售社区免费帮 5 个人手改草稿，看看大家愿不愿意留邮箱等上线。”
>
> *结果：没白熬两个周末去写一个必被封的插件，5 分钟就把方向扳回了能低成本验证的路子。*

想看这个虚构案例（BriefLint）从挑刺到定稿文档的完整演示？见：[examples/sample-walkthrough_CN.md](examples/sample-walkthrough_CN.md)（[English](examples/sample-walkthrough.md)）。

---

## 快速上手：1 行安装，按你的情况直接开口

### 1. 安装进 AI 编程工具

```bash
npx skills add zhaomason1991/zero-to-launch
```

macOS / Linux 想关闭 `skills` CLI 的匿名统计，可在前面加 `DO_NOT_TRACK=1`。Windows 的 PowerShell 默认会拦截 `.ps1` 脚本，**不用改系统安全策略**，直接换 `npx.cmd`：

```powershell
$env:DO_NOT_TRACK="1"; npx.cmd skills add zhaomason1991/zero-to-launch
```

<details>
<summary>不想用 npx？点这里看纯 Git / ZIP 手动安装路径（全平台对照）</summary>

克隆本仓库（或去 Releases 下载 ZIP 解压），把 `skills/zero-to-launch/` 复制到对应工具的官方目录即可：

| AI 工具 / 平台 | 仅当前项目生效 | 全局生效（所有项目） |
| :--- | :--- | :--- |
| **Antigravity（Skill）** | `.agents/skills/zero-to-launch/` | `~/.gemini/config/skills/zero-to-launch/` *(Windows：`%USERPROFILE%\.gemini\config\skills\zero-to-launch\`)* |
| **Antigravity（Plugin）** | `.agents/plugins/zero-to-launch/` *(复制整个仓库)* | `~/.gemini/config/plugins/zero-to-launch/` *(复制整个仓库)* |
| **Claude Code** | `.claude/skills/zero-to-launch/` | `~/.claude/skills/zero-to-launch/` |
| **Cursor** | `.cursor/skills/zero-to-launch/` *(或 `.agents/skills/`)* | `~/.cursor/skills/zero-to-launch/` |
| **Codex CLI** | `.codex/skills/zero-to-launch/` *(或 `.agents/skills/`)* | `~/.codex/skills/zero-to-launch/` |
| **Gemini CLI** | `.gemini/skills/zero-to-launch/` | `~/.gemini/skills/zero-to-launch/` |

</details>

### 2. 不用从头跑全套，按你现在的情况直接开口

打开项目文件夹，挑一句贴近你现状的话发给 AI（你用中文，它全程用中文回复并写中文文档，底层机读状态字段保持英文）：

| 你现在的情况 | 直接发给 AI 的一句话 |
| :--- | :--- |
| **5 分钟先给点子泼泼冷水**（零负担试水） | “用 zero-to-launch 给我泼泼冷水：我想做个帮独立开发者自动整理更新日志的付费工具，先别写代码，看看值不值得做。” |
| **30 秒只读扫现有代码防翻车**（快上线心里没底） | “项目快写完了，用 zero-to-launch 只读查一遍有没有漏密钥、权限漏洞或打包隐患，别改我代码。” |
| **下班想做副业，但完全没想法** | “用 zero-to-launch，我下班每天大概有 1 小时、预算 2000 块以内，想做个小工具或开源插件，带我找个靠谱方向。” |
| **已经上线了，但几乎没人注册** | “我的产品上线了但没人注册，用 zero-to-launch 帮我看看首页哪里劝退，再定个找第一批真实用户的计划。” |

---

## 全程怎么跑

如果从头走到尾，它会分三段推进，每一步都会停下来等你拍板再继续（也支持跨天断点续传）：

<table>
  <tr>
    <td width="33.3%"><img src="docs/images/card-1-redteam.png" alt="Stage 0–3：写代码前打分排雷与需求验证" /></td>
    <td width="33.3%"><img src="docs/images/card-2-specpack.png" alt="Stage 4：生成 6 份独立施工文档" /></td>
    <td width="33.3%"><img src="docs/images/card-3-launchgate.png" alt="Stage 5–6：5 项本地安全检查与上线后运营" /></td>
  </tr>
  <tr>
    <td valign="top"><b>前半场：先打分排雷，再动工</b><br/><sub>从 6 个维度挑刺打分（缺查证事实直接封顶拦停），口头夸奖记 0 分，靠真实行动决定砍、改还是做。</sub></td>
    <td valign="top"><b>中场：写出 AI 不会跑偏的图纸</b><br/><sub>把范围、表结构、接口、任务和人工配合事项写成 6 份文件，换别的编程 AI 也能接着写。</sub></td>
    <td valign="top"><b>后半场：5 项全绿才放行，上线后抓增长</b><br/><sub>本地脚本自动扫密钥、<code>.env</code> 与打包泄密，全过才允许发版；上线后查首页、手工伺候首批用户、按周复盘。</sub></td>
  </tr>
</table>

按顺序会经过 7 个环节（每个环节都有具体的过关检查，不走过场）：

0. **摸清你的底牌**：一次只问一个小问题，记下目标、现金上限、每周有效工时（自动按 70% 折算，给排错和突发状况留余地）、每周维护上限，以及所在国家/地区（决定后面能用哪家 API 和收款）和不愿干的事（比如不露脸、不打陌生电话）。
1. **找机会，或给想法做体检**：自带想法先查竞品、免费替代品和平台条款；没想法就从付费软件的差评和大家已经在花钱解决的麻烦里，挑出 3 个具体方向让你选。
2. **多角度专家挑刺**：从买家、获客、研发、成本、合规几个角度找硬伤。连托管免费版禁不禁商用、默认登录邮件是不是每小时限发 2 封这种上线后才容易撞的坑，都会提前查清。
3. **小成本测真需求**：朋友的客套夸奖一律记 0 分。先写死“做到什么数据才继续干、不到多少就改或砍”，再花几天测陌生人的真实行动。
4. **定稿 6 份施工文档，边写边测**：先探清你电脑上实际装了什么工具，再把 6 份文档写全，让 AI 按依赖逐项写代码并附真实测试输出；同一报错修 3 次修不好就自动停下找你，不会死循环乱改。
5. **上线前安全自检与发布**：跑本地检查脚本核对密钥、权限、Git 追踪和打包排除规则，先在测试环境走完冒烟测试和不删数据的回滚演练，确认后再发上线。
6. **冷启动与每周复盘**：宣传前先检查首页 5 秒内能不能看懂；靠手工服务好第一批种子用户，流量没起来前禁止瞎加新功能；每周算清收支与工时，决定加码、微调还是提前通知并退款体面收尾。

<details>
<summary>给想看底层机制的开发者：展开查看评分规则、跨境合规检查与自动化脚本清单</summary>

- **3 套差异化评分卡**：商业化产品、免费开源项目、内部工具各有 6 维权重（满分 100%）。缺乏查证事实的维度硬封顶 `<= 5.0` 并阻断通过，待实测的用户假设封顶 `<= 7.5`，最多重改 2 轮，防止 AI 盲目给高分。
- **跨境产品按需合规检查**（`module-cross-border-compliance.md`）：面向海外用户或走跨境收款时自动加载，按最新政策联网核查开发者属地与上游 API/云服务可用性、MoR 间接税与个人所得税边界、GDPR 第 17 条删除权分层设计、AI 数据留存如实披露，以及闭源商业项目依赖的 GPL/AGPL 协议排查。
- **本地自检脚本（`check_launch_gate.py`）**：强制检查状态枚举是否锁定、未替换占位符、`LAUNCH_BLOCKERS` 未勾选项、5 类密钥泄露（覆盖归档目录与前端公开变量前缀，报告脱敏显示）、生产配置中误留 `MOCK_AI` / `MOCK_PAYMENT` / `MOCK_EMAIL=true`、Git 追踪或未忽略的 `.env*` / `.dev.vars*`、非白名单 `.zero-to-launch/` 私有文档、缺失 `.dockerignore` / PaaS 排除规则，以及 `dist/.zero-to-launch` 打包泄露。
- **跨环境自动测试**：仓库自带 `scripts/validate_repo.py --release`，通过 GitHub Actions 在 Ubuntu（`24.04` / `latest`）与 `windows-latest` × Python `3.9` / `3.12` 共 4 个环境中持续跑完元数据、链接与隔离单元测试。

</details>

---

## 你最终会拿到什么？

项目里会新建一个 `.zero-to-launch/` 目录，自带内容为 `*` 的 `.gitignore`，你的预算、限制条件和商业笔记不会被 `git add .` 误传到网上。

<p align="center">
  <img src="docs/images/real-output.png" alt="init_workspace.py 生成的真实工作区目录与 check_launch_gate.py 的真实拦截/放行输出" />
</p>
<p align="center">
  <sub>左：自动生成的私有工作区与 6 份施工文档；右：本地自检脚本真实输出（未填占位符或漏勾必查项时红字直接拦停，全部清零后才放行）。</sub>
</p>

顺便一提，定稿后的 6 份施工文档不绑死本 Skill。哪天换一台没装它的电脑，或者换别的编程 AI，只要丢一句：

> “先读一遍 `.zero-to-launch/spec/RUN_THIS_PLAN.md`，按里面的顺序和检查要求，一步步把项目写完、测完并准备上线。”

它就能顺着文档接着干活。

---

## 丑话说在前面：安全边界与它做不到什么

**你可以放心的安全边界**
- **脚本级路径硬限制**：辅助脚本 `init_workspace.py` 在代码层强制拒绝向盘符根目录、用户主目录 `~`、系统目录、AI 全局配置目录、网络路径或技能自身目录写入（Agent 行为同时受 Skill 规则约束，只动你确认的项目目录）。
- **自带脚本纯本地、零外部依赖**：只用 **Python 3.9+ 标准库**，不装第三方 `pip` 包，**不发任何联网请求**，检出密钥只输出脱敏片段。绝不改动你的 IDE 配置或放宽 Windows PowerShell 安全策略。
- **卸载干净**：删掉 AI 工具 skills/plugins 目录下的 `zero-to-launch/` 文件夹即可；如需清理某项目的过程记录，顺手删掉该项目里的 `.zero-to-launch/` 就行。

**它做不到的事（提前说清楚）**
- **不保证赚钱或爆火**：它能帮你避开大多数拍脑袋白忙活的坑，但市场永远有不确定性。
- **不能替你跟真实用户聊天**：验证需求和冷启动时，它能帮你写话术、定验证标准、复盘反馈，但真正去发消息、听真话还得你自己上。
- **不会背着你花钱、注册账号或直接上线**：买域名、开云服务、接支付、签协议、发生产，每一步都会停下来等你本人确认和操作。

---

## 方法论与技术标准

本 Skill 的不少流程借鉴了几套经典产品方法：Rob Fitzpatrick 的 *The Mom Test*（怎么问出真需求而不是客套话）、Gary Klein 的 *Pre-Mortem*（动工前先假设项目死了来反推死因）、Steve Blank 与 Eric Ries 的客户探索与精益验证思路；底层则按开放的 [Agent Skills 规范](https://agentskills.io) 编写。

---

由 [@zhaomason1991](https://github.com/zhaomason1991)（X：[@Shanchargo](https://x.com/Shanchargo)）维护，[MIT 协议](LICENSE)开源。安全问题请走 [SECURITY.md](SECURITY.md) 私密反馈，欢迎通过 [CONTRIBUTING.md](CONTRIBUTING.md) 一起改进，更新记录见 [CHANGELOG.md](CHANGELOG.md)。
