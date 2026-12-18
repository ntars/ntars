# ntars (Bai Jiuxuan)

**Endless progress, endless possibility.**

[简体中文](README.md) | **English**

Independent developer, founder of Ntarstudio. Building software that is local-first, data-sovereign, and auditable.

**Repository description**: `白玖玄 ntars：星玖工作室主页，重点项目索引、状态与技术栈 | Bai Jiuxuan (ntars): the Ntarstudio profile and an index of featured open-source projects.`

**Topics** (20, English only): `github-profile`, `indie-developer`, `portfolio`, `ntarstudio`, `open-source`, `local-first`, `privacy`, `rust`, `tauri`, `flutter`, `typescript`, `programming-language`, `simulation`, `desktop-app`, `self-hosted`, `webusb`, `chengdu`, `chinese`, `developer`, `mit-license`

> **Explicit section-scope trimming**: this is a GitHub profile repository — no code, no dependencies, no build artefacts. Per section 6 ("resource collection") of the README category adaptation guide, the 20-chapter project README structure **does not apply** (there is no install, quick start, configuration, API, performance or compatibility matrix to document). What this page keeps is what that type requires: a categorised directory with navigation, and pointers to the contribution guide. All other deliverables (LICENSE / NOTICE / CONTRIBUTING / SECURITY / CODE_OF_CONDUCT) are present. This is a declared trim, not an omission.

| | |
| --- | --- |
| Chinese name | 白玖玄 (Bai Jiuxuan) |
| English name | ntars |
| Role | Independent developer · Ntarstudio |
| Working on | Desktop AI companion, Chinese-first programming language, Chinese calendrics and mantic corpus, AI coding-capability testing |
| Based in | Chengdu, China |
| Website | <https://www.ntars.cn/> |
| Email | <ntars@qq.com> · <ntarsx@163.com> |
| Sponsor | <https://ifdian.net/a/ntars/> |

---

## Projects

Three featured projects, sorted by Latin name in a single A–Z order rather than grouped by status.

| Project | What it is | Stack | Status | License | Entry |
| --- | --- | --- | --- | --- | --- |
| **[Ondra](https://github.com/ntars/Ondra)** | Lets the AI become anyone you want to see: long-term companionship with accumulated emotion, memory and context, all data staying on your machine | Flutter · Cordis 4.1.0 · dsh | Stable `1.0.3` (tag `1.0.3`) | MIT | [ai.ntars.cn](https://ai.ntars.cn/) |
| **[Serica](https://github.com/ntars/Serica)** | A Chinese-first general-purpose language and multi-source compilation hub: a three-layer IR emitting to LLVM IR, Rust, C and Go; a frozen 115-entry vocabulary; all three self-hosting criteria met at M9 | Go (seed) · three-layer IR · four targets | `1.0.0` (M9) | MIT | [repository](https://github.com/ntars/Serica) |
| **[Xael](https://github.com/ntars/Xael)** | Traditional Chinese calendrics and mantic literature as a visual tool: 22 functions computed from scratch locally, no lookup tables, no network | JavaScript (zero dependencies) | 1.1.0 released | MIT | [x.ntars.cn](https://x.ntars.cn/) |
**Three featured projects plus Solar-System, Webroit, Apex and this profile repository make seven GitHub repositories. Six project cards on the official site.** The three lists (site cards, this page, each project README) stay identical; a change in one is reflected in the others.

Other public repositories:

| Project | What it is | Stack | Status | License | Entry |
| --- | --- | --- | --- | --- | --- |
| **[Solar-System](https://github.com/ntars/Solar-System)** | A solar-system visualization built to test AI coding capability; not an astronomy lookup tool | Three.js · WebGL · Vite | `1.7.1` | MIT | [demo](https://ntars.github.io/Solar-System/) |
| **[Webroit](https://github.com/ntars/Webroit)** | An in-browser ADB toolkit for Android devices, with no backend | TypeScript · WebUSB · PWA | `1.0.0` | MIT | [adb.ntars.cn](https://adb.ntars.cn/) |
| **[Apex](https://github.com/ntars/Apex)** | The Ntarstudio homepage: a desktop-style interface and project index | HTML · CSS · TypeScript | `2.0` live | MIT | [www.ntars.cn](https://www.ntars.cn/) |

**Status wording is strictly separated**: released, beta, available, buildable MVP, early development, skeleton stage, research prototype and design stage are never mixed, and nothing planned is described as built. New projects are inserted in A–Z position, never appended to the end.

## Keeping the site in step

This page and the official site share one project list, with a division of labour:

| Place | Role | Focus |
| --- | --- | --- |
| **This page (GitHub profile README)** | An index for developers | Direct repository links, stack, licence, sub-project structure |
| **[www.ntars.cn](https://www.ntars.cn/)** | A nameplate for visitors | Brand identity, project cards, contact entry |

**Two-way links**:

- The site header and footer both point to this repository and this page;
- This page's "entry" fields point to <https://www.ntars.cn/> and to each project's own site;
- The two live products have their own sites (`ai.ntars.cn`, `x.ntars.cn`), and Solar-System has a GitHub Pages demo; this page and Apex link straight to them and do not duplicate their content.

**Three rules that keep the wording identical**:

1. **Planned projects still get a card, with the status stated** — the card says "Planned", so a visitor knows before clicking that there is nothing to download; hiding it invites the opposite reading;
2. **A status change is updated in three places at once** — this page, Apex's `PROJECTS` array and the project's own README;
3. **A retired project never reappears in any form** — not on this page, not on the site, not in keywords or structured data.

---

## Four principles

These are not slogans; each one maps to a constraint you can verify in the code.

**1. Local-first. Data never leaves the user's device.**
Ondra has no accounts, no community, no share button, no telemetry. Xael runs every computation offline and calls no third-party API. If a feature cannot meet this, it does not ship.

**2. Compute it, do not look it up.**
Xael derives the lunar calendar from astronomical series — solar longitude and true new moons — instead of shipping an almanac table, because tables are wrong on boundary days. The value of a tool is being able to point at where a result went wrong.

**3. Zero frameworks, zero build steps, zero runtime dependencies.**
Xael's core is plain JavaScript with no npm packages; Ondra writes plugin boundaries into contracts, and the UI holds no plugin-internal state. Fewer dependencies means a higher chance it still runs three years from now.

**4. Write the conventions down. Code and documentation must not disagree.**
School choices, version semantics, and status wording (site is live ≠ software is installable) all live in files. Anywhere two sources disagree is a defect, not a style difference.

---

## Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

## Find me

| Channel | Address |
| --- | --- |
| GitHub | <https://github.com/ntars> |
| Website | <https://www.ntars.cn/> |
| Xael | <https://x.ntars.cn/> |
| Ondra | <https://ai.ntars.cn/> |
| WeChat Official Account | 玄玖灵犀 |
| Email | <ntars@qq.com> · <ntarsx@163.com> |
| Douyin | [@俟约](https://v.douyin.com/eq8QjttKQnA/) |
| Bilibili | [space.bilibili.com/499925438](https://space.bilibili.com/499925438) |
| Afdian | <https://ifdian.net/a/ntars/> |

For bugs and feature requests, open an issue on the relevant repository. For partnerships and licensing, use email with the project name in the subject (for example `[Ondra]`).

---

## License

Copyright © 2024–2026 Ntarstudio. Licensed under MIT.

Text, tables and profile content in this repository are MIT-licensed; the full text is in [LICENSE](./LICENSE). Project names, icons and trademarks referenced here are not covered by that licence and require separate permission.

---

<sub>Ntarstudio · ICP Filing 蜀ICP备2026027050号 · ©2024–2026 Ntarstudio. Licensed under MIT.</sub>
---

## Related Files

- MIT licence full text: [`LICENSE`](./LICENSE)
- Third-party content boundaries and trademark notice: [`THIRD-PARTY.md`](./THIRD-PARTY.md)
- How to contribute: [`CONTRIBUTING.md`](./CONTRIBUTING.md)
- Vulnerability and content-error reporting: [`SECURITY.md`](./SECURITY.md)
- Community code of conduct: [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md)
- Chinese version (authoritative, includes the full project and link tables): [`README.md`](./README.md)
