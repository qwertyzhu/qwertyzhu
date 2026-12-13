<div align="right">

[简体中文](#简体中文) · [English](#english)

</div>

<a id="简体中文"></a>

# ⚖️ 朱思浩（SiHao Zhu）· 知识产权律师 & 开源法律科技

**浙江天冉律师事务所（Skyward Rise Law Firm）主任**，执业于中国杭州。业务聚焦**知识产权与影视版权诉讼、反不正当竞争、商标及商事争议**，长期服务国内多家大型影视版权方及内容机构，并代理多部知名海外影视剧在国内的版权维权。

在实务办案之外，专注探索 **本地优先（Local-First）、可审计、隐私安全** 的开源法律科技工具与 AI Agent 实务工作流。

### 按任务选用开源工具

| 我想做什么 | 联网边界 | 输入 → 输出 | 五分钟虚构示例 | 安装 / 当前发布 |
| :--- | :--- | :--- | :--- | :--- |
| **给文书脱敏** · [legal-redactor](https://github.com/qwertyzhu/legal-redactor) | CLI 安装后可离线；网页版首次处理 Word/PDF 需加载前端库，文档默认在本机处理，在线模型可选 | Word/PDF → 脱敏文件和审计清单 | [运行虚构合同样例](https://github.com/qwertyzhu/legal-redactor#60-秒上手)，对比交给 AI 和对外提交的脱敏版本 | [网页版](https://qwertyzhu.github.io/legal-redactor/) · [最新发布](https://github.com/qwertyzhu/legal-redactor/releases/latest) |
| **核验文书改稿** · [legal-writing-deai](https://github.com/qwertyzhu/legal-writing-deai) | 单文件版可离线核验；仅在选用在线模型改写时需要联网 | 原稿与改稿（TXT/Markdown/Word）→ 核验报告，可另导出 Word 原生修订 | [运行虚构民事文书样例](https://github.com/qwertyzhu/legal-writing-deai#本地运行演示60-秒验收)，核对金额和法条有没有被改动 | [最新发布（下载单文件 HTML 或 Skill）](https://github.com/qwertyzhu/legal-writing-deai/releases/latest) |
| **审查合同并保留正文** · [OpenLawKit](https://github.com/qwertyzhu/openlawkit) | 安装依赖后可离线复现样例；使用 Agent 时须另行确认所选模型的联网边界 | Word 合同与代表立场 → 原生 Word 批注和问题清单，正文不改 | [运行虚构合同样例](https://github.com/qwertyzhu/openlawkit#运行仓库样例)，查看批注和完整性校验报告 | [最新发布（下载 Skill）](https://github.com/qwertyzhu/openlawkit/releases/latest) |
| **查信息网络传播权纠纷的一审管辖** · [ipc-jurisdiction](https://github.com/qwertyzhu/ipc-jurisdiction) | Python 查表完全离线；网页仅组装命令，不计算法院 | 被告住所地、诉请金额等 → 候选法院和依据 | [试算杭州西湖区、诉请 80 万元的虚构案件](https://github.com/qwertyzhu/ipc-jurisdiction#60-秒上手) | [命令组装页](https://qwertyzhu.github.io/ipc-jurisdiction/) · [最新发布](https://github.com/qwertyzhu/ipc-jurisdiction/releases/latest) |
| **查法条或办理日常诉讼事务** · [中国律师 AI 工具箱](https://github.com/qwertyzhu/cn-lawyer-ai-toolbox) | PWA 加载后核心工具离线；云端知识库与在线 AI 按需联网 | 条号 → 法条与司法解释；表单要素 → 最高法示范文本 Word；还可算诉讼费、出律师费报价单 | [打开工具箱](https://qwertyzhu.github.io/cn-lawyer-ai-toolbox/)，假设要核对合同违约金，在首页搜索「民法典第585条」 | [在线打开并安装 PWA](https://qwertyzhu.github.io/cn-lawyer-ai-toolbox/) · [最新发布](https://github.com/qwertyzhu/cn-lawyer-ai-toolbox/releases/latest) · [离线语料状态](https://qwertyzhu.github.io/cn-lawyer-ai-toolbox/data/laws-manifest.json) |

### 代表司法实绩

- **最高人民法院** 2022 年中国法院 50 件典型知识产权案例（听音识剧再审案）
- **北京互联网法院** 2019 年度十大案例 · **AIPPI 中国分会** 2020 年度版权十大热点案件（听音识剧一审案）
- **杭州互联网法院** 服务保障数字经济发展十大典型案例（三网融合案）· 网络著作权十大典型案例（《金陵十三钗》案）
- **中国人民大学出版社**《著作权法（第二版）》教材收录案例（IPTV 回看案）

### 原则与联系

- **数据边界**：客户资料与案件文书坚持本地处理、先脱敏后验证；刚性法律规则坚持确定性代码查表兜底。
- **公开入口**：[律所官网个人主页](https://tianranlaw.com/team/zhu-si-hao) · [律所免费法律工具箱](https://tianranlaw.com/tools) · 工作邮箱：`lawyerzsh@qq.com`
- **免责声明**：本主页开源项目仅作法律科技研究与实务效率辅助，不构成针对具体案件的法律意见。

---

<a id="english"></a>

## ⚖️ SiHao Zhu — PRC IP & Film Copyright Lawyer · Open-Source LegalTech

**Managing Partner at [Skyward Rise Law Firm](https://tianranlaw.com/en) (浙江天冉律师事务所)**, based in Hangzhou, China (Est. 2009). My legal practice focuses on **China intellectual property & film/micro-drama/AIGC copyright enforcement, unfair competition, trademark disputes, and commercial litigation**—representing major studios, content owners, and international film rightsholders in China.

Alongside litigation practice, I build **local-first, auditable, privacy-preserving** open-source LegalTech tools and AI Agent workflows tailored to PRC legal practice.

### Find an open-source tool by task

| What I want to do | Network requirements | Input → Output | Five-minute fictional example | Install / Current release |
| :--- | :--- | :--- | :--- | :--- |
| **Redact a document** · [legal-redactor](https://github.com/qwertyzhu/legal-redactor) | CLI works offline after setup. The web app loads libraries on first use for Word/PDF; processing is local by default, with an optional online model. | Word/PDF → redacted file and audit report | [Run the fictional contract demo](https://github.com/qwertyzhu/legal-redactor#60-秒上手) and compare the AI-sharing and production redactions. | [Web app](https://qwertyzhu.github.io/legal-redactor/) · [Latest release](https://github.com/qwertyzhu/legal-redactor/releases/latest) |
| **Verify legal edits** · [legal-writing-deai](https://github.com/qwertyzhu/legal-writing-deai) | Single-file app verifies offline; only rewriting with an online model needs a connection. | Original and revised TXT/Markdown/Word → verification report and optional native Word tracked changes | [Run the fictional civil brief demo](https://github.com/qwertyzhu/legal-writing-deai#本地运行演示60-秒验收) to check whether amounts or citations changed. | [Latest release (download HTML or Skill)](https://github.com/qwertyzhu/legal-writing-deai/releases/latest) |
| **Review a contract without changing its text** · [OpenLawKit](https://github.com/qwertyzhu/openlawkit) | Demo works offline after installing dependencies. When using an agent, check the chosen model's network and data handling. | Word contract and represented party's position → native Word comments and issue list without changing the text | [Run the fictional contract demo](https://github.com/qwertyzhu/openlawkit#运行仓库样例) and inspect the comments and integrity report. | [Latest release (download Skill)](https://github.com/qwertyzhu/openlawkit/releases/latest) |
| **Find first-instance venue for an online copyright dispute** · [ipc-jurisdiction](https://github.com/qwertyzhu/ipc-jurisdiction) | Python lookup runs offline; the web page only builds the command and does not calculate venue. | Defendant's domicile, claim amount and other facts → candidate courts and reasons | [Try a fictional RMB 800,000 claim in Xihu District, Hangzhou](https://github.com/qwertyzhu/ipc-jurisdiction#60-秒上手). | [Command builder](https://qwertyzhu.github.io/ipc-jurisdiction/) · [Latest release](https://github.com/qwertyzhu/ipc-jurisdiction/releases/latest) |
| **Look up a statute or handle routine litigation tasks** · [CN Lawyer AI Toolbox](https://github.com/qwertyzhu/cn-lawyer-ai-toolbox) | Core PWA tools work offline after loading; cloud library and online AI are optional. | Article number → statute and judicial interpretations; pleading fields → SPC template in Word; also calculates court fees and prepares lawyer fee quotes | [Open the toolbox](https://qwertyzhu.github.io/cn-lawyer-ai-toolbox/) and search for `民法典第585条` on the home screen to check a fictional contract's liquidated damages. | [Open and install PWA](https://qwertyzhu.github.io/cn-lawyer-ai-toolbox/) · [Latest release](https://github.com/qwertyzhu/cn-lawyer-ai-toolbox/releases/latest) · [Offline corpus status](https://qwertyzhu.github.io/cn-lawyer-ai-toolbox/data/laws-manifest.json) |

### Selected Judicial Recognition

- **Supreme People's Court of China** — Top 50 Typical IP Cases of China (2022) (*Sound-Matching Film Copyright Retrial*)
- **Beijing Internet Court** Top 10 Cases (2019) & **AIPPI China** Top 10 Copyright Hot Cases (2020)
- **Hangzhou Internet Court** — Top 10 Digital Economy Cases & Top 10 Online Copyright Cases
- **Academic Citation** — IPTV Catch-Up Copyright Case featured in Renmin University Press *Copyright Law (2nd Ed.)*

### Connect

- **Firm Overview (EN)**: [tianranlaw.com/en](https://tianranlaw.com/en) · **Attorney Profile (ZH)**: [tianranlaw.com/team/zhu-si-hao](https://tianranlaw.com/team/zhu-si-hao)
- **Work Email**: `lawyerzsh@qq.com`
- *Disclaimer: All open-source repositories on this profile are for legal-tech exploration and workflow efficiency only and do not constitute legal advice.*
