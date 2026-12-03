# 白玖玄 ntars

**无限进步，无限可能。**

[简体中文](README.md) | [English](README_EN.md) | [日本語](README_JA.md) | [한국어](README_KO.md) | [Français](README_FR.md) | [Русский](README_RU.md) | [Español](README_ES.md) | [العربية](README_AR.md)

独立开发者，星玖工作室（Ntarstudio）创始人。做本地优先、数据自主、结论可复核的软件。

**仓库描述**：`白玖玄 ntars：星玖工作室主页，十五个开源项目的索引、状态与技术栈 | Bai Jiuxuan (ntars): the Ntarstudio profile and an index of fifteen open-source projects.`

**话题标签**（20 个，仅英文）：`github-profile`、`indie-developer`、`portfolio`、`ntarstudio`、`open-source`、`local-first`、`privacy`、`rust`、`tauri`、`flutter`、`typescript`、`programming-language`、`simulation`、`desktop-app`、`self-hosted`、`webusb`、`chengdu`、`chinese`、`developer`、`mit-license`

> **章节结构的显式裁剪**：本仓库是 GitHub Profile 仓库，不含代码、不含依赖、不产出制品，按 [Gitrule-skill《README分类适配指南》](https://github.com/ntars/Gitrule-skill/blob/main/locales/zh-CN/README分类适配指南.md) 第 6 节「资源合集」类型处理：**不套用 20 章项目首页结构**（无安装、无快速开始、无配置、无 API、无性能、无兼容性矩阵可写）。本页保留的是该类型要求的「目录分类与导航」与「贡献指南入口」，其余交付物（LICENSE / NOTICE / CONTRIBUTING / SECURITY / CODE_OF_CONDUCT）齐备。这是显式裁剪，不是遗漏。

| | |
| --- | --- |
| 中文名 | 白玖玄 |
| 英文名 | ntars |
| 身份 | 独立开发者 · 星玖工作室 Ntarstudio |
| 在做什么 | 桌面 AI 陪伴体、中华术数文献库、跨平台启动器、桌面美化、跨架构互通、中文编程语言 |
| 常驻 | 中国成都 |
| 官网 | <https://www.ntars.cn/> |
| 邮箱 | <ntars@qq.com> · <ntarsx@163.com> |
| 赞助 | <https://ifdian.net/a/ntars/> |

---

## 在做的事

十五个项目，统一按项目名的拉丁字母升序排列，不按状态分组。**官网 <https://www.ntars.cn/> 是同一份清单的另一处呈现**——两处口径一致，任何一处变更都会同步另一处。

| 项目 | 是什么 | 技术 | 状态 | 许可 | 入口 |
| --- | --- | --- | --- | --- | --- |
| **[Amphoreus](https://github.com/ntars/Amphoreus)** | 复刻《崩坏：星穹铁道》的「如我所书」十个界面：2983 个节点、802 条动画曲线全部从解包数据编译，几何误差 0.06px；另附种子决定历史的世界模拟 | JavaScript（参照实现）· Flutter Web + Dart（主线） | JS 版可跑 / Dart 版 M0 | MIT | [仓库](https://github.com/ntars/Amphoreus) |
| **[Apex](https://github.com/ntars/Apex)** | 工作室官网与项目总索引，一个 HTML、一份样式表、几个原生脚本 | HTML · CSS · Vanilla JS | 已上线 | MIT | [www.ntars.cn](https://www.ntars.cn/) |
| **[Chiubay 玖白](https://github.com/ntars/Chiubay)** | 从零长出智能的 AGI 机制研究：不使用现成模型、不依赖预训练，从底层数学运算到训练循环全部自写。自评：当前机制数学上就是训练 | Python · NumPy | 研究原型（六环中仅 ③ 有代码） | Apache-2.0 / MIT | [仓库](https://github.com/ntars/Chiubay) |
| **[Desop](https://github.com/ntars/Desop)** | 给 Windows 的 macOS 风格桌面：dock、顶部栏、小组件与灵动岛，四个部件可单独开关，不替换系统组件、不注入系统进程 | Rust · Tauri 2 · React · TypeScript | M7 代码完成 `0.0.1` | Apache-2.0 / MIT | [仓库](https://github.com/ntars/Desop) |
| **[Flutter-IDE](https://github.com/ntars/Flutter-IDE)** | Flutter 可视化界面工具：画布拖拽、属性面板改值，产出的是项目里标准的 Dart 代码 | Dart · Flutter | 可用 `0.2.0` | Apache-2.0 / MIT | [仓库](https://github.com/ntars/Flutter-IDE) |
| **[Gitrule-skill](https://github.com/ntars/Gitrule-skill)** | 「项目如何做完」的规范集，68 篇规范 × 12 种语言，配套 CLI / MCP / Skill 三种接入 | Markdown · Python CLI | 已交付 | MIT | [仓库](https://github.com/ntars/Gitrule-skill) |
| **[NovaKit](https://github.com/ntars/NovaKit)** | 新电脑装好后第一批小工具：解压、看图、截图标注、批量改名、找重复、算哈希等三十多个，全部离线免登录 | Rust · Tauri 2 | M7 完成 `0.1.0` | Apache-2.0 / MIT | [仓库](https://github.com/ntars/NovaKit) |
| **[空谷 Ondra](https://github.com/ntars/Ondra)** | 让 AI 变成你想见的任何人：长期陪伴，情绪、记忆与上下文可累积，数据只留本机 | Flutter · Cordis 4.1.0 · dsh | 正式版 `1.0.0`（tag `v1.0.0`） | Apache-2.0 / MIT | [ai.ntars.cn](https://ai.ntars.cn/) |
| **[悠然 Relax](https://github.com/ntars/Relax)** | 家庭自托管的聊天、日程、相册与网盘，数据只留在家里那台电脑 | Rust · axum · SQLite · Flutter | 自动卡完成 `0.1.0` | Apache-2.0 / MIT | [仓库](https://github.com/ntars/Relax) |
| **[行简 Serica](https://github.com/ntars/Serica)** | 全中文通用编程语言，同时是多源编译枢纽：三层 IR 发射到 LLVM IR、Rust、C 与 Go 四类目标，词表封版 115 条目，目标是自举 | Go（种子）· 三层 IR · 四目标发射 | M8 四目标可编译 `0.0.1` | Apache-2.0 / MIT | [仓库](https://github.com/ntars/Serica) |
| **[TapMC](https://github.com/ntars/TapMC)** | 七端可用（Android / iOS / Windows / macOS / Linux / Web / HarmonyOS）的《我的世界》Java 版启动器：Rust 核心管下载解压与进程，Flutter 管七端一致界面 | Rust（18 crate）· Flutter · Java 21 | M7 部分完成 `0.0.1` | Apache-2.0 / MIT | [仓库](https://github.com/ntars/TapMC) |
| **[Taycho-OS 太初](https://github.com/ntars/Taycho-OS)** | 以行简（Serica）从零写出的操作系统，能力式副作用、单线程 UI 与消息传递。**占位仓库：只有章程，无源码** | Serica（规划） | 设计阶段 / 占位 | Apache-2.0 / MIT | [仓库](https://github.com/ntars/Taycho-OS) |
| **[Wacmin](https://github.com/ntars/Wacmin)** | Mac 与 Windows 之间「架构不互通」的四件事：双向打包与双向运行，并开放 MCP 接入 | Node.js · Python · Rust | 三项可发布，AppOnWin 实验性 | Apache-2.0 / MIT | [仓库](https://github.com/ntars/Wacmin) |
| **[Webroit](https://github.com/ntars/Webroit)** | 浏览器里的安卓玩机：WebUSB 直连 ADB 与 Fastboot，61 项功能，无后端、无遥测 | TypeScript · Vite · WebUSB | 0.1.0 已上线 | Apache-2.0 / MIT | [adb.ntars.cn](https://adb.ntars.cn/) |
| **[玄玖灵犀 Xael](https://github.com/ntars/Xael)** | 中国传统历法与术数文献的可视化工具：22 项功能本机从零推算，不查表、不联网 | JavaScript（零依赖） | 5.0.0 已上线 | Apache-2.0 / MIT | [x.ntars.cn](https://x.ntars.cn/) |

**十五个项目 + 本主页仓库 = 十六个 GitHub 仓库。** 官网首页的十五张卡片、本页与各项目 README 三处清单口径一致，任一处变更都会同步其余两处；新增项目按拉丁字母插入对应位置，不追加到表尾。

**状态口径严格区分**：已上线、内测、可用、可构建 MVP、早期开发、骨架阶段、研究原型、设计阶段八种状态不混用，不把规划说成已实现。

---

## 与官网的联动

本页与官网共用同一份项目清单，分工如下：

| 位置 | 定位 | 内容侧重 |
| --- | --- | --- |
| **本页（GitHub 自述文件）** | 给开发者的索引 | 仓库直链、技术栈、许可、子项目结构 |
| **[官网 www.ntars.cn](https://www.ntars.cn/)** | 给访客的门牌 | 品牌识别、项目卡片、联系入口 |

**双向链接**：

- 官网顶部与页脚均指向本仓库与本页；
- 本页的「官网」字段指向 <https://www.ntars.cn/>，项目卡片指向各项目独立站点；
- 两个已上线项目各有独立官网（`ai.ntars.cn`、`x.ntars.cn`），本页与 Apex 均直连该地址，不重复建设内容。

**口径一致的三条纪律**：

1. **未发布项目也进官网卡片，但必须标注状态**——卡片上写明「骨架阶段」「设计阶段」等，访客点进去前就知道没有可下载内容；藏着不展示反而更容易被误读为「已经能做」；
2. **状态变化三处同改**——项目上线、下线或换域名时，本页、Apex 的 `PROJECTS` 数组、项目自身的 README 必须同时更新；
3. **已下线项目不得以任何形式回流**——不出现在本页、官网页面、关键词或结构化数据里。

---

## 四条做法

这些不是口号，是每个项目里都能翻到的实际约束。

**一、本地优先，数据不离开用户的设备。**
Ondra 没有账号、没有社区、没有分享按钮、没有遥测；Xael 离线跑完全部演算，不调用任何第三方接口。做不到这一点的功能，宁可不做。

**二、不查表，能算的就算一遍。**
Xael 的农历靠天文级数实时求太阳黄经与日月合朔，不依赖历表——查表法在边界日必错。工具类软件的价值在于出错时能被指出错在哪，而不是给一个无从复核的答案。

**三、零框架、零构建、零运行时依赖。**
Apex 是单页静态站，没有框架、没有构建、没有后端；Xael 内核纯 JavaScript，不引入任何 npm 包。依赖越少，三年后还能跑的概率越高。

**四、口径写进文档，代码与文档不允许各说一套。**
流派选择、版本语义、状态口径（官网在跑 ≠ 软件能装）都落成文件。凡是两处说法不一致，就是缺陷，不是风格差异。

---

## 技术栈

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=flat-square&logo=sass&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white)

![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![微信小程序](https://img.shields.io/badge/微信小程序-07C160?style=flat-square&logo=wechat&logoColor=white)

---

## 找到我

| 渠道 | 地址 |
| --- | --- |
| GitHub | <https://github.com/ntars> |
| 官网（项目总览） | <https://www.ntars.cn/> |
| 玄玖灵犀 | <https://x.ntars.cn/> |
| 空谷 Ondra | <https://ai.ntars.cn/> |
| 微信公众号 | 玄玖灵犀 |
| 邮箱 | <ntars@qq.com> · <ntarsx@163.com> |
| 抖音 | [@俟约](https://v.douyin.com/eq8QjttKQnA/) |
| 哔哩哔哩 | [space.bilibili.com/499925438](https://space.bilibili.com/499925438) |
| 爱发电 | <https://ifdian.net/a/ntars/> |

项目问题请走对应仓库的 Issues；合作与授权走邮箱，主题带上项目名（如 `[Ondra]`）。**只想看有哪些项目，直接去官网 <https://www.ntars.cn/>**，那里的卡片与上面两张表同源。

---

## 许可证

Copyright © 2024–2026 星玖工作室 Ntarstudio. Licensed under MIT.

本仓库的文字、表格与主页内容采用 MIT 许可证，全文见 [LICENSE](./LICENSE)。仓库引用的项目名称、图标与商标不随本许可授权，使用前须另行取得许可。

---

<sub>星玖工作室 Ntarstudio · 蜀ICP备2026027050号 · ©2024–2026 Ntarstudio. Licensed under MIT.</sub>

---

## 相关文件

- MIT 许可全文：[`LICENSE`](./LICENSE)
- 第三方内容边界与商标声明：[`NOTICE`](./NOTICE)
- 参与方式与提交规范：[`CONTRIBUTING.md`](./CONTRIBUTING.md)
- 漏洞与内容纠错上报：[`SECURITY.md`](./SECURITY.md)
- 社区行为规范：[`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md)
- 英文版（含项目与外链清单）：[`README_EN.md`](./README_EN.md)
- 其余语言版本：[`README_JA.md`](./README_JA.md)、[`README_KO.md`](./README_KO.md)、[`README_FR.md`](./README_FR.md)、[`README_ES.md`](./README_ES.md)、[`README_RU.md`](./README_RU.md)、[`README_AR.md`](./README_AR.md)
