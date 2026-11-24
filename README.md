# ⚖️ lawyer朱思浩 · LegalTech & AI

中国执业律师（知识产权 / 商事诉讼方向），业余专注探索 **本地优先（Local-First）、可审计、隐私安全** 的开源法律科技工具与 AI Agent 实务工作流。

---

## 🛠️ 开源法律科技项目

| 项目 | 核心定位 | 技术特点 / 在线入口 |
| :--- | :--- | :--- |
| [**cn-lawyer-ai-toolbox**](https://github.com/qwertyzhu/cn-lawyer-ai-toolbox) | **中国律师 AI 工具箱** — 随身办案单兵工作台（最高法要素式起诉状真 Word 导出、4,111 条离线法典、31 省律师费报价、BYOK 脱敏法律 AI 智囊舱） | Offline-First PWA · Apache-2.0 · [在线体验站](https://qwertyzhu.github.io/cn-lawyer-ai-toolbox/) |
| [**legal-redactor**](https://github.com/qwertyzhu/legal-redactor) | **中国法律文书本地脱敏助手** — 双模式脱敏（交在线 AI 前激进去标识 / 对外提交前保留主体仅去敏），支持整方及公章遮挡与残留审计 | Python / 单页 HTML · 可选本机 Ollama · [在线入口](https://qwertyzhu.github.io/legal-redactor/) |
| [**ipc-jurisdiction**](https://github.com/qwertyzhu/ipc-jurisdiction) | **信息网络传播权纠纷一审管辖助手** — 覆盖全国 31 省 570 家知产集中管辖法院的确定性查表引擎，杜绝大模型管辖幻觉 | Python 零依赖标准库 · Agent Skill · [命令组装页](https://qwertyzhu.github.io/ipc-jurisdiction/) |
| [**openlawkit**](https://github.com/qwertyzhu/openlawkit) | **本地优先中国法 Agent Skills** — 不改合同正文添加 Word 原生批注，仅按已核实触发事实与官方节假日历计算诉讼期限 | Python · Claude Code / Codex 插件 · 可复现回归测试 |

---

## 🧭 设计原则

- **本地优先与数据边界**：客户资料与案件文书默认留在本机，涉及在线模型调用前坚持先脱敏、再验证。
- **确定性规则兜底**：管辖、诉讼费、法定节假日顺延等刚性规则坚持确定性代码查表，不把法律底线交给大模型自由发挥。
- **克制与免责**：本主页全部开源工具仅作法律实务效率辅助与技术交流，不构成任何具体案件的法律意见。
