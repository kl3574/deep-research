# deep-research

面向 Codex 的 12 个研究技能和一个可选的 Zotero 执行器。可以从一个版本问题、单篇论文或有争议的主张开始。先确定证据缺口，再选择要运行的步骤。

## 安装 v0.8.4

在 Linux 上准备 Python 3.10+、Git、可运行的 Codex CLI 和远端标签访问权限。安装器要求已有的普通目录 `${CODEX_HOME:-$HOME/.codex}/skills`，它和备份目录须位于支持 `renameat2(RENAME_EXCHANGE)` 的同一文件系统。先确认运行 `codex doctor --json` 时所有检查均为 `ok`。

```bash
git clone --branch v0.8.4 --depth 1 https://github.com/kl3574/deep-research.git
cd deep-research
python3 -B scripts/install_tagged_skills.py --tag v0.8.4
```

已有本地定制时，可将最后一行换为下面的命令，只更新主调研技能。重复使用 `--skill` 可以选择多个核心技能。选择范围以 `--help` 为准。

```bash
python3 -B scripts/install_tagged_skills.py --tag v0.8.4 --skill deep-research
```

- 选中的技能目录会整体替换。先核对本地修改。安装器在加锁后核验干净工作树、本地与远端附注标签对象、提交及 `HEAD`。下载的源码压缩包适合离线审阅，安装需保留 Git 元数据。
- [安装器](scripts/install_tagged_skills.py) 在技能目录外准备备份与完整副本，再原子交换目录。未选技能随副本保留。它核对文件路径、权限和 SHA-256，另起 Codex 进程检查每个目标只加载一次，并要求 `doctor` 所有项目通过。新会话使用新技能。
- 成功后保存输出的 `backup_root`。其中包含原目录、标签快照、清单和精简的加载回执。交换后检查失败时，若目录身份仍可核对，安装器会回滚。身份不明时保留恢复材料，请按错误中给出的路径核查。

安装器可识别 Codex 0.177.4 单独返回的工具目录。技能路径仍以实际加载记录为准。若出现同名冲突，先核对用户目录、共享目录和插件中的启用状态，再重试。

## 选入口

| 手里有什么 | 调用哪个技能 | 先看什么结果 |
|---|---|---|
| 版本问题、技术选型或争议 | [`$deep-research`](skills/deep-research/SKILL.md) | 原始来源、适用版本、相反证据与待确认项 |
| 明确的论文检索条件 | [`$scholar-discovery`](skills/scholar-discovery/SKILL.md) | 可复查的查询、去重候选与覆盖缺口 |
| 待获取的文献 | [`$scholarly-source-acquisition`](skills/scholarly-source-acquisition/SKILL.md) | 合法获取的全文、身份与哈希，或明确的失败原因 |
| 本地 PDF | [`$scholarly-document-normalization`](skills/scholarly-document-normalization/SKILL.md) | 逐页质量、是否需要 OCR 和衍生文件来源 |
| 一篇关键论文 | [`$learn-from-papers`](skills/learn-from-papers/SKILL.md) | 可回到原文核对的推导、证据、边界和 `PaperUnderstanding/v1` |
| 主张与证据的具体关系 | [`$evidence-appraisal`](skills/evidence-appraisal/SKILL.md) | 反证、独立复核结果和仍缺的证据 |
| 分散的证据记录 | [`$research-knowledge-network`](skills/research-knowledge-network/SKILL.md) | 带来源、覆盖范围与冲突的 `KnowledgeNetwork/v1` |
| 已审阅的证据网络 | [`$network-gap-discovery`](skills/network-gap-discovery/SKILL.md) | 可能遗漏的关系、反证检索与修订提案 |
| 准备分享的网络 | [`$research-network-publish`](skills/research-network-publish/SKILL.md) | 隐私检查及独立 HTML 视图 |
| 经审阅的文献、附件与笔记 | [`$curate-research-to-zotero`](skills/curate-research-to-zotero/SKILL.md) | 目标库快照、导入清单及逐项回读 |
| 现有条目的书目信息错误 | [`$repair-zotero-metadata`](skills/repair-zotero-metadata/SKILL.md) | 身份与字段依据、冲突及待审修改 |
| 完成、失败或中断的流程 | [`$research-workflow-retrospective`](skills/research-workflow-retrospective/SKILL.md) | 可追溯的失效原因与可复测改进 |
| 已审批的现有条目写入清单 | [`$zotero-declarative-bridge`](skills/zotero-declarative-bridge/SKILL.md)（可选） | 范围检查、操作结果和独立回读 |

## 两个起点

> `$deep-research` 对照指定版本的规范、发行说明和实现，判断这个参数从哪个版本开始生效。列出定位信息，区分文档承诺和实测行为。

按[有限问题调研](skills/deep-research/references/bounded-research.md)查到足以回答的问题即可。获准委派时限定来源、权限、预算、输出和验收方法。恢复工作先查询原任务，再决定是否需要补查。

> `$learn-from-papers` 对照这篇论文的公式和实验表，解释结论依赖的假设，列出一个会改变判断的反例。取不到全文时保留缺口。

学术检索的元数据和摘要只用于发现候选。关键结论需要适用的原始全文、定位和反证检查。Google Scholar 仅用人工检索和导出，自动检索使用正式接口。受治理的正式报告须执行[引用审计](skills/deep-research/references/report-citation-audit.md)。针对性调查、快速综述和系统综述分别说明范围和协议。结构检查无法证明科学结论正确，高风险决定需要领域专家复核。

## Zotero 可选组件

默认安装跳过执行器，也不会安装插件。需要写入时先核对目标库、授权、运行版本和回滚方案。按[执行器说明](skills/zotero-declarative-bridge/SKILL.md)单独部署，经 Zotero 的附加组件界面安装 [0.1.11 XPI](dist/zotero-declarative-bridge-0.1.11.xpi)，随后做能力检查、探测与回读。父条目、附件、笔记和集合归属须分别核对。研究笔记标题和书目 `shortTitle` 各自独立，默认保留原始书目信息。

## 验证与历史

- [验证流程](.github/workflows/validate.yml)列出各测试入口与固定工具版本。公开候选树先运行 `python3 -B scripts/check_public_privacy.py`。真实场景见[稀疏动力学](evals/real-world/sparse-dynamics-2026-07-29.md)和[试验设计与代理模型](evals/real-world/doe-surrogate-2026-08-06.md)。
- [同类系统审计](docs/analogous-systems-review.md) · [研究代理综述](docs/agentic-research-systems-review-2026.md) · [真实工作流复盘](docs/evaluations/v0.8.0-real-case-retrospective.md)
- [v0.8.4 变更](docs/releases/v0.8.4.md) · [历史说明](docs/releases/) · [MIT 许可](LICENSE)。[v0.8.2](docs/releases/v0.8.2.md) 与 [v0.8.0](docs/releases/v0.8.0.md) 是已撤回的候选标签，仅用于审计，请勿按其说明安装。
