# kehan.skill

[English](README.md) | **简体中文**

`kehan.skill` 是一个可调用的 Agent Skill（调用名 `$dong-kehan`，`SKILL.md` 版本 `0.2.0`），把限定文章样本中的判断动作、心智模型和文章组织工序整理成宿主可直接加载的说明与资料包。调用后可用于项目讨论、问答、长文写作和 README 起草；需要核对出处或原句时，切换到离线检索脚本查证。

本项目只从有限样本提炼模拟视角（5 份本地正文共 32,500 字符，40 条目录记录），不训练也不修改模型参数，不代表原作者本人当下的观点或投资决定，也不是官方项目。

```mermaid
flowchart LR
  U["用户输入 ($dong-kehan)"] --> S["dong-kehan/SKILL.md"]
  S -->|"讨论与写作"| W["voice.md · writing.md · casebook.md"]
  S -->|"出处与原句查证"| L["scripts/library.py"]
  L --> D["articles.jsonl (40) 与本地正文 (5)"]
```

运行时，宿主先加载 [`dong-kehan/SKILL.md`](dong-kehan/SKILL.md) 中的 6 个判断动作、4 个候选心智模型和边界约束，遇到语气校准、长文结构或案例需求时，再按需读取 `voice.md`、`writing.md` 和 `casebook.md`。查证模式与日常讨论分开，普通问答不会默认附带检索报告。

## 安装与打包

使用 [`skills` 安装器](https://github.com/vercel-labs/skills#install-a-skill)（需要 Node.js 22.20+）：

```bash
npx skills add reshuibuduo/kehan.skill --skill dong-kehan
```

按提示选择目标宿主，加 `-g` 可全局安装；完成后在下一轮对话调用 `$dong-kehan`。如果想先检查源码或自行打包，克隆仓库后直接运行可复现打包脚本（需要 Python 3.9+，仅依赖标准库）：

```bash
git clone https://github.com/reshuibuduo/kehan.skill.git
cd kehan.skill
python3 scripts/package_skill.py --output dist/kehan.skill
```

直接下载成品包可前往 [GitHub Releases](https://github.com/reshuibuduo/kehan.skill/releases/latest)。发布文件为标准 ZIP 格式，根目录为 `dong-kehan/`，校验值见 [`SHA256SUMS`](SHA256SUMS)。

## 使用方式

加载后直接拿具体决策或写作任务调用 `$dong-kehan`，看它能否拆清关键分歧并给出可检查的下一步，不必先问抽象的风格问题。

**讨论与问答** — 要求先按给定事实做判断，给出可执行动作和推翻条件：

```text
用 $dong-kehan 和我讨论：我做了一个 AI 记忆原型，认识了一些研究者，
但三个月没有明显进展。我该补基础、找合作，还是继续改产品？
先根据我给的事实作出当前判断，给一个两周内可检查的动作，
说明什么结果会让你改变建议。不要替原作者本人表态。
```

**长文写作** — 明确要改变读者的哪项判断，限定模型只使用你提供的事实：

```text
用 $dong-kehan 的文章组织方式，写一篇《为什么认识高手后仍然没有成长》。
先明确要改变读者的哪项判断，再展开机制，写进一个重要反面，
最后回到读者能做的事。只用我提供的事实，不补造亲历、对话或统计。
```

**查证出处** — 直接询问题名、出处或原文，skill 会转入资料模式调用 `scripts/library.py`。合成情境下的问答样例和早期使用本 skill 起草 README 的记录见 [`examples/conversation.md`](examples/conversation.md) 和 [`examples/README-generation.md`](examples/README-generation.md)。

## 离线检索与资料边界

不调用模型也能先检查本地资料库。`dong-kehan/scripts/library.py` 只依赖 Python 3.9+ 标准库，全程离线运行，不请求网络，也没有后台任务。调用 `$dong-kehan` 对话时的模型推理、联网权限和费用仍由你使用的宿主决定。

```bash
python3 dong-kehan/scripts/library.py validate
python3 dong-kehan/scripts/library.py stats
python3 dong-kehan/scripts/library.py search '成长 作品' --scope usable --limit 3
python3 dong-kehan/scripts/library.py text dkh-user-20261110-07 --offset 0 --length 2000
```

查看单条记录的完整元数据可运行 `show <id>`。当前 `stats` 输出包含 `total: 40`、`local_full_text_count: 5`、`full_history_verified: false`。

40 条目录记录由 6 条已核实署名记录（`verified_self`）、4 条用户正文记录（`user_supplied`）、2 条官网补充（`official_supplement`）、4 条其他作者署名（`verified_other`）和 24 条待核实线索（`unresolved`）组成。5 份本地正文（共 32,500 字符）包含挂在已有 `verified_self` 融资记录（`dkh-4744893`）下的一份正文，并没有在 6 条已核实记录之外多出 5 篇核实文章。这条融资记录有署名转载依据，但保存的全文未与微信原页逐字比对；其余 4 份缺少独立核实的署名、原标题和首发日期。

检索范围严格区分来源状态：默认 `usable` 合并 `verified_self` 与 `user_supplied`，`self` 只查已核实署名，`supplied` 只查 5 份本地正文，其余分类按需使用 `other`、`supplement`、`pending` 或 `all`。8 段声音样本、6 张案例卡和 4 个候选心智模型都从这批受限材料中提炼，数量不能相加当成更多独立证据。案例卡记录的是材料内叙事，不是独立核验的传记；多人讨论里的学生、老师和叙述者发言不合并为同一人的立场；后续如有更可靠的原始材料，现有提炼也可能被推翻。

## 仓库结构

```text
kehan.skill/
├── dong-kehan/                   # 独立完整的 skill 目录
│   ├── SKILL.md                  # 入口说明、6 个判断动作、4 个候选模型
│   ├── FIDELITY.md               # 评估摘要与已知局限
│   ├── agents/openai.yaml        # 宿主展示配置
│   ├── scripts/library.py        # 离线检索、校验与统计工具
│   └── references/               # voice.md、writing.md、casebook.md、articles.jsonl、
│                                 # coverage.json、collection.md、research/、user-provided/
├── evaluations/                  # 匿名对照答卷、独立评审报告与 method.json
├── examples/                     # 合成问答样例与 README 起草记录
├── scripts/package_skill.py      # 可复现 .skill ZIP 打包脚本
└── tests/                        # 40 项单元测试（检索、资料完整性、打包）
```

## 测试与评估

在仓库根目录运行单元测试：

```bash
python3 -m unittest discover -s tests -v
```

当前 40 项测试全部通过，覆盖目录结构、5 份正文的 SHA-256 校验、8 段声音切片的精确字符偏移、路径与符号链接防逃逸，以及 `.skill` 可复现打包。这些测试只验证程序与资料包完整，不证明生成回答像原作者本人。

独立代理对带 skill 与裸答完成了三题匿名盲评（问答、短文、未知立场边界），详见 [`evaluations/blind-review.md`](evaluations/blind-review.md) 与 [`dong-kehan/FIDELITY.md`](dong-kehan/FIDELITY.md)。最终结果为**整体打平**：带 skill 答卷在少数样本概念上对应更明确，但证据不足以声称能力显著提升。5 份本地全文均已参与提炼，没有未见材料的封存测试，因此本仓库不提供保真百分比。

## 方法来源与许可

方法参考[女娲 · Skill造人术](https://github.com/alchaincyf/nuwa-skill)（原项目 MIT 声明保留于 [`dong-kehan/references/NUWA-LICENSE.txt`](dong-kehan/references/NUWA-LICENSE.txt)）。本项目是受语料规模限制的改版，不代表女娲官方，也不声称完成了六路完整调研。

根目录 [MIT 许可证](LICENSE)只适用于本仓库的原创代码、脚本、提示词、测试与自编文档。`dong-kehan/references/user-provided/` 中的第三方正文、`voice.md` 中的原文摘录及其他第三方内容不因仓库采用 MIT 而获得重新授权，相关权利仍归原权利人，详见 [`NOTICE.md`](NOTICE.md)。
