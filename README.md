# 前期决策 skill · 产品思维练兵场

当 AI 让“把东西做出来”变得更快，稀缺能力变成：在动手前判断什么值得做、先验证什么、什么时候应该停。

这是一个面向 AI 独立开发者与 Vibe Coder 的轻量决策与学习 skill。它不替你堆一份看似完整的 PRD，也不模拟某位大佬替你拍板；它让真实想法经过证据、反证、实验与复盘，留下未来可复用的判断力。

```mermaid
flowchart LR
    A["目标与约束"] --> B["用户问题"]
    B --> C["产品与体验"]
    C --> D["市场与业务"]
    D --> E["技术与模型边界"]
    E --> F["逆向与风险"]
    F --> G["实验、结果与校准"]
    G --> A
```

## 为什么需要它

Vibe coding 降低了实现门槛，却不会自动回答：

- 谁在什么场景下真的需要它，而不是礼貌地说“挺有意思”？
- 现有产品、手工流程、模板、通用 LLM 或“不做”是否已经足够？
- 谁为价值付费，付费意愿怎样被拒绝或证明？
- AI 是必要能力，还是昂贵、缓慢且不可控的装饰？
- 一旦方向错了，最小、最便宜的止损动作是什么？

## 三种深度：把 token 花在会改变决定的地方

| 模式 | 适用 | 产出 | 透镜 |
| --- | --- | --- | --- |
| 快速检查 | 想法初现、低风险、信息少 | 结果/约束、最大未知、下一步 | 0–1 |
| 标准决策 | 有明确选择，需要验证 | 七维压缩表、实验卡、反方检查 | 1 + 必要反方 |
| 深度研究 | 敏感数据、模型重投入、公开发布或不可逆承诺 | 来源、模型适配、风险与校准计划 | 最多 2 + 风险检查 |

默认选最浅的足够模式：一次只验证一个最高决策影响的不确定项，每轮最多追问一个高信息量问题；没有会改变行动的新信息时停止。

## 七维决策卡

| 维度 | 必答问题 | 最小产物 |
| --- | --- | --- |
| 目标与约束 | 要在何时、以什么投入换取什么结果？ | 结果与基线 |
| 用户问题 | 谁在何种情境下要完成什么进展，现有替代是什么？ | 问题假设 |
| 产品与体验 | 最小价值承诺与“不做清单”是什么？ | 产品楔子 |
| 市场与业务 | 替代、触达、支付和拒绝信号是什么？ | 市场地图/支付假设 |
| 技术与模型边界 | 质量、成本、速度、数据与回滚是否可承受？ | 模型适配卡（如适用） |
| 逆向与风险 | 如何失败，谁的激励会使判断失真？ | 反证/停止条件 |
| 实验与校准 | 哪个实验能改变决定，预测是否被结果验证？ | 实验卡/校准记录 |

五线假设卡仍然是核心压缩工具：用户、市场、业务、产品、技术。结果、风险和学习让它从一次分析变成闭环。

## 模型能力边界：不选“最强”，选“最适配”

涉及模型、Agent、RAG 或生成式能力时，必须先做小样本真实输入评测：

```mermaid
flowchart LR
    T["用户任务与可接受错误"] --> S["5–15 条真实/脱敏样本"]
    S --> C["质量 · 延迟 · 单次成本 · 数据边界"]
    C --> D{"是否通过阈值？"}
    D -->|是| M["小范围采用与监控"]
    D -->|否| F["规则/人工/更小模型/停止"]
```

模型输出不能是评判自身正确性的唯一证据；没有质量阈值、数据边界和降级路径，就只能 `Explore` 或 `Validate`，不能直接全面接入。

## 决策透镜：复用框架，不伪装真人

本项目复用 [女娲.skill](https://github.com/alchaincyf/nuwa-skill) 生态中 MIT 许可的公开框架。人物名称只用于指代可追溯的心智模型与启发式，不是人物本人意见，也不能替代真实用户或市场证据。

| 透镜 | 用于什么 | 它强迫你回答什么 |
| --- | --- | --- |
| [Paul Graham](https://github.com/alchaincyf/paul-graham-skill) | 用户与首轮验证 | 用户现在怎样解决问题？ |
| [张一鸣](https://github.com/alchaincyf/zhang-yiming-skill) | 市场、信息效率与长期机会 | 结构性信息差和分发路径在哪？ |
| [芒格](https://github.com/alchaincyf/munger-skill) | 反方、激励与偏误 | 如果结论错了，最可能错在哪？ |
| [塔勒布](https://github.com/alchaincyf/taleb-skill) | 下行与可逆性 | 最坏结果能否承受和回滚？ |
| [费曼](https://github.com/alchaincyf/feynman-skill) | 证据、实验与复盘 | 这是真验证，还是术语和形式？ |
| [乔布斯](https://github.com/alchaincyf/steve-jobs-skill) | 楔子、聚焦与体验 | 哪些好主意必须明确不做？ |

默认不调用透镜，最多选两个互补透镜；高置信建议必须经过芒格反方检查，不可逆风险必须经过塔勒布检查。

## 知识库：让案例变成训练数据，而不是聊天存档

```mermaid
flowchart TB
    R["决策记录\n当时信息与选择"] --> K["案例索引"]
    E["证据卡\n来源、日期、范围、时效"] --> K
    X["实验卡\n阈值与杀死条件"] --> K
    C["校准记录\n预测、实际、更新启发式"] --> K
    K --> N["下一次更快、更准的判断"]
```

推荐把已确认的真实案例保存在私有飞书知识库，按 `草稿 → 验证中 → 已关闭` 管理。只有明确说“沉淀到飞书”时 skill 才会准备写入；真实案例、客户信息、飞书链接和未公开研究绝不自动进入 GitHub。

```mermaid
flowchart LR
    A["Codex\n当前训练与决策草稿"] -->|"明确授权"| B["飞书\n私有案例、证据与复盘"]
    A -->|"脱敏通用方法论"| C["GitHub\n公开 skill 与模板"]
    B -. "绝不自动同步真实内容" .-> C
```

## 一次训练前后

| 只靠直觉 | 使用本 skill 后 |
| --- | --- |
| “我觉得 AI 自动报价有用，先做。” | “自由职业设计师在提交报价时是否频繁、痛苦且愿意切换？7 天访谈 5 人；若多数认为模板足够则停止。” |
| “没有竞品，所以机会很大。” | “尚未发现直接竞品证据；先查手工、Excel、Notion、咨询和不做等替代方案。” |
| “接最强模型，体验最好。” | “用 5–15 条脱敏真实输入比较质量、延迟、成本和错误；达不到阈值则先用规则/人工路径。” |

## 安装与使用

```bash
git clone https://github.com/liuanye9-lab/early-product-decision-skill.git
cp -R early-product-decision-skill/early-product-decision "${CODEX_HOME:-$HOME/.codex}/skills/"
```

快速检查：

```text
用前期决策 skill 快速检查：我想做一个面向独立开发者的 AI 竞品情报工具。只找最大未知和 7 天内能证伪的下一步。
```

模型边界：

```text
用前期决策 skill 评估这个 AI 功能是否该使用模型。生成模型适配卡，用脱敏真实样本定义质量、成本、延迟、数据边界和降级路径。
```

复盘：

```text
用前期决策 skill 复盘这个实验：我原本预测 60% 概率在两周内获得 3 名预约用户，实际只有 1 名。请生成校准记录并更新下一条启发式。
```

## 参考

- [女娲.skill](https://github.com/alchaincyf/nuwa-skill)
- [PM Skills](https://github.com/product-on-purpose/pm-skills)
- [Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills)
- [Opportunity Solution Tree](https://product-on-purpose.github.io/pm-skills/skills/define/define-opportunity-tree/)
- [From Calibration to Collaboration](https://arxiv.org/abs/2506.07461)
- [Interview-Informed Generative Agents for Product Discovery](https://arxiv.org/abs/2603.29890)

## License

[MIT](LICENSE)
