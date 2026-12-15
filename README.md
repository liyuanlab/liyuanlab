<p align="center"><img src="assets/banner.png" alt="历元AI实验室 · LiYuanLab" width="100%"></p>

<h2 align="center">历元AI实验室 · LiYuanLab</h2>

<p align="center">AI 投资 · AI 安全 · AI 游戏开发 &nbsp;|&nbsp; AI for investing, security and game development</p>

---

### 在做什么

我们用 AI 做三件事，每件事都公开写笔记：做过的写过程和数据，没做过的明说没做过。

| 方向 | 笔记仓库 | 内容 |
|---|---|---|
| **AI 投资** | [ai-invest-notes](https://github.com/LiYuanLab/ai-invest-notes) | AI 与量化 × 基本面研究的方法论：回测怎样才算数、选股门槛的检验、AI 在投资研究里的工具和评测。只讲方法，不涉及投资建议 |
| **AI 安全** | [ai-security-notes](https://github.com/LiYuanLab/ai-security-notes) | 安全技术科普（密码学、漏洞、攻防赛事与行业），以及 AI 工具与智能体的评测和拆解 |
| **AI 游戏开发** | [ai-gamedev-notes](https://github.com/LiYuanLab/ai-gamedev-notes) | 用 AI 做游戏的技术取舍与美术管线：3D H5 性能、AI 美术流程、服务端实践 |

### 产品

实验室官网：**[liyuanlab.ai](https://liyuanlab.ai)**（国内可直接访问）

- **[历元智能投研系统](https://invest.liyuanlab.ai)**（原「历元多因子研究系统」，英文名 Antares）：实验室自研的量化 × 基本面研究框架，覆盖 A 股、港股、美股，短线、中线、长线三个周期；以私有化部署的方式提供，只做研究工具，不提供投资信号。
- **[历元网络安全威胁情报系统](https://vul.liyuanlab.ai)**：汇总国产软件与 AI 工具的公开漏洞公告，每日中文简报、高危推送与资产清单匹配；只汇总已公开信息。
- **[历元短剧舆情系统](https://duanju.liyuanlab.ai)**：短剧备案、发行许可与平台榜单的每日快照，按剧名关联到出品方，生成每日市场简报。
- **[历元自媒体舆情系统](https://creator.liyuanlab.ai)**：把博主分散在各平台的公开数据归并整理，按赛道出速览与样张。
- **[历元智能游戏工坊](https://game.liyuanlab.ai)**：用 AI 做游戏，3D H5 性能、AI 美术流程与服务端实践。

### 仓库

**AI 投资**

| 仓库 | 内容 |
|---|---|
| [ai-invest-notes](https://github.com/LiYuanLab/ai-invest-notes) | AI投资笔记（原 research-notes）：研究方法论文章，不涉及个股推荐 |
| [ipo-notes](https://github.com/LiYuanLab/ipo-notes) | 新股笔记：美股招股书中文速读、港股上市半年回头看、三地同类新股对比；只整理招股书与公告里的事实，每条注明页码 |
| [forward-record](https://github.com/LiYuanLab/forward-record) | 规则模拟盘前向记录：每次调仓在成交前加盐哈希锁定、哈希链账本，约一个月后公开原文，任何人可用 `verify.py` 复算（纸面记账，非投资建议） |
| [backtest-audit](https://github.com/LiYuanLab/backtest-audit) | 回测结论方法论审计：九条清单（前视/幸存者/成本/样本量/持有期重叠/极端值/样本外/多重检验/基准）+ 引用一致 + 文稿核对，可放进 CI（Python 标准库） |

**AI 安全**

| 仓库 | 内容 |
|---|---|
| [ai-security-notes](https://github.com/LiYuanLab/ai-security-notes) | AI安全笔记（原 tech-notes）：安全技术科普、AI 工具与智能体评测；附 SEO 伪装检测实验靶机 |

**AI 游戏开发**

| 仓库 | 内容 |
|---|---|
| [ai-gamedev-notes](https://github.com/LiYuanLab/ai-gamedev-notes) | AI游戏开发笔记：Cocos 3D 在 H5 上的性能取舍、用 AI 做游戏美术的流程（新开） |

**开源小工具**（都是我们日常在用的部件，单文件、尽量零依赖）

| 仓库 | 内容 |
|---|---|
| [tg-markdown](https://github.com/LiYuanLab/tg-markdown) | Markdown → Telegram 消息格式；表格自动转卡片，适配手机端（Python） |
| [multi-notify](https://github.com/LiYuanLab/multi-notify) | 一个函数同时推送到 Telegram / 邮件 / 企业微信 / Server酱 / PushPlus / Bark / Webhook（Python 标准库） |
| [wechat-mp-format](https://github.com/LiYuanLab/wechat-mp-format) | Markdown → 微信公众号编辑器可直接粘贴的排版（Python） |
| [shared-ratelimit](https://github.com/LiYuanLab/shared-ratelimit) | 多个程序共用一个 API 账号时的共享限频器 + 调用计数（Python 标准库） |
| [wx-cloud-relay](https://github.com/LiYuanLab/wx-cloud-relay) | 小程序云开发中转模板：境外 API 免备案接入，白名单 + 缓存 + 兜底（Node.js） |

### 原则

- **只用当时看得到的数据**：投资研究的回测只用当时已经公告的版本（point-in-time）。
- **结论写下证伪条件**，失败的尝试也公开复盘。
- **调研和实测分开标注**：没实测过的明说没实测。
- **数据对两遍**：关键数字双源复核，取不到的明确写「信息不足」。
- **不做什么**：不提供投资建议、个股推荐、目标价或买卖时机；安全内容只讲原理与防御，不提供攻击工具和未公开漏洞细节。

### 关注

| 平台 | 入口 |
|---|---|
| 官网 | [liyuanlab.ai](https://liyuanlab.ai) · [智能投研](https://invest.liyuanlab.ai) · [研究笔记](https://invest.liyuanlab.ai/notes/) |
| 雪球 | [历元Antares](https://xueqiu.com/antares) |
| 微信公众号 | 搜索「历元智能投研」 |
| 知乎 | [历元研究](https://www.zhihu.com/people/antares_liyuan) |
| X | [@antares_liyuan](https://x.com/antares_liyuan) |

<sub>2026-12-14 起，GitHub 账号由 antares-liyuan 更名为 LiYuanLab，旧仓库链接自动跳转。投资相关内容为研究方法讨论与公开数据的历史统计，不构成投资建议；模拟盘为纸面记账。Not financial advice.</sub>
