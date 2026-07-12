# 前期决策 skill · 产品思维练兵场

当 AI 让“把东西做出来”变得更快，最稀缺的能力变成：在动手前判断什么值得做、先验证什么、什么时候应该停。

这是一个面向 AI 独立开发者与 Vibe Coder 的产品思维训练 skill。它不卖“某位大佬的口吻”，也不替你生成一份看起来完整的 PRD；它让每个真实想法经历用户、市场、业务、产品、技术五条线的检验，并留下可复盘的决定。

```mermaid
flowchart LR
    I["真实想法"] --> U["用户真相"]
    U --> M["市场与替代方案"]
    M --> B["业务与付费"]
    B --> P["产品楔子"]
    P --> T["技术现实"]
    T --> A["反方与风险检查"]
    A --> D{"行动决定"}
    D --> E["Explore"]
    D --> V["Validate"]
    D --> S["Build Small"]
    D --> X["Stop/Pivot"]
    E --> R["复盘校准"]
    V --> R
    S --> R
    X --> R
```

## 解决什么问题

Vibe coding 把实现门槛降低了，但它不会自动回答：

- 谁真的需要这个，而不是礼貌地说“挺有意思”？
- 已有产品、手工流程、模板或“不做”是不是更好的替代？
- 谁为价值付费，付费意愿如何被拒绝或证明？
- 差异化是口号，还是可验证的产品楔子？
- 这条技术路线是否可逆、可维护、可负担且安全？

## 三层边界

```mermaid
flowchart TB
    C["Codex：训练与决策\n五线假设、反方、实验"]
    F["飞书：私有知识沉淀\n确认后的案例、证据、复盘"]
    G["GitHub：公开方法论\nskill、匿名化示例、README"]
    C -->|"仅在明确授权后"| F
    C -->|"脱敏后"| G
    F -. "绝不自动同步真实案例" .-> G
```

## 20 分钟训练冲刺

| 时间 | 做什么 | 产出 |
| --- | --- | --- |
| 0–2 分钟 | 界定选择、时间和投入边界 | 决策问题 |
| 2–7 分钟 | 写五线假设卡 | 五条可推翻的主张 |
| 7–11 分钟 | 标注证据与最大未知 | 最小验证动作 |
| 11–14 分钟 | 选择一副思考透镜 | 一条框架类比 |
| 14–17 分钟 | 反方教练 | 反证与杀死条件 |
| 17–20 分钟 | 选择行动 | 结论、负责人、复查触发器 |

## 决策透镜：复用框架，不伪装真人

本项目复用 [女娲.skill](https://github.com/alchaincyf/nuwa-skill) 生态中 MIT 许可的开源思维框架。人物名称只用于指代公开、可追溯的心智模型与启发式；它们不是人物本人意见，也不能替代市场证据。

```mermaid
flowchart LR
    Q["最大未知项"] --> PG["Paul Graham\n用户与验证"]
    Q --> ZY["张一鸣\n市场与产品"]
    Q --> MU["芒格\n反方检查"]
    Q --> TA["塔勒布\n风险与可逆性"]
    Q --> FE["费曼\n证据与复盘"]
    Q --> SJ["乔布斯\n体验与聚焦"]
    MU --> OUT["可证伪行动"]
    TA --> OUT
```

| 透镜 | 何时使用 | 它强迫你回答什么 |
| --- | --- | --- |
| [Paul Graham](https://github.com/alchaincyf/paul-graham-skill) | 用户、首轮验证、市场切口不清楚 | 真实用户现在在怎样解决问题？ |
| [张一鸣](https://github.com/alchaincyf/zhang-yiming-skill) | 中国/海外市场、信息效率、长期机会 | 这个机会的结构性信息差是什么？ |
| [芒格](https://github.com/alchaincyf/munger-skill) | 所有高置信建议 | 如果结论错了，激励和偏误在哪里？ |
| [塔勒布](https://github.com/alchaincyf/taleb-skill) | 不可逆技术、成本、隐私或安全 | 最坏情况下会不会出局，能否限制下行？ |
| [费曼](https://github.com/alchaincyf/feynman-skill) | 证据薄弱、实验、复盘 | 这是命名，还是已被现实验证？ |
| [乔布斯](https://github.com/alchaincyf/steve-jobs-skill) | 产品楔子和体验取舍 | 哪些好主意必须说不？ |

## 一次训练前后

| 只靠直觉 | 使用本 skill 后 |
| --- | --- |
| “我觉得 AI 自动报价很有用，先做出来。” | “自由职业设计师在提交报价时是否频繁、痛苦且愿意改变现有流程？7 天访谈 5 人；若多数认为模板够用则停止。” |
| “没有竞品，所以机会很大。” | “尚未发现直接竞品证据；先查手工、Excel、Notion、咨询和不做等替代方案。” |
| “先接最强模型，体验最好。” | “模型能力、成本、延迟、数据边界和可维护性是否匹配？先做匿名化小样本比较和可逆试验。” |

## 飞书知识沉淀

当且仅当用户说“沉淀到飞书”时，skill 才会保存案例。推荐结构：

```text
产品思维训练营
├── 方法论｜决策透镜库
├── 案例库｜产品决策记录
├── 证据库｜市场与竞品
├── 复盘库｜判断校准
└── 首页｜训练看板
```

每个案例从 `草稿` → `验证中` → `已关闭`。真实案例、客户信息、飞书链接和未公开研究绝不自动推送到本仓库。

## 安装

```bash
git clone https://github.com/liuanye9-lab/early-product-decision-skill.git
cp -R early-product-decision-skill/early-product-decision "${CODEX_HOME:-$HOME/.codex}/skills/"
```

然后这样开始：

```text
用前期决策 skill 训练这个想法：我想为独立开发者做一个自动报价工具。请用五线假设卡，找出最大未知项，做芒格反方检查，并设计一个 7 天内能证伪的验证。
```

## 安全边界

- 证据不足时选择验证，不用总分或自信语气替代事实。
- 对外部事实给来源；对推断标注为推断。
- `Build Small` 是最小可证伪实验，不是缩小版完整产品。
- 高额资金、法律、医疗、金融、隐私、安全和不可逆决定需要人工确认。
- 复盘判断质量时，区分当时的信息质量与后来结果。

## 参考与致谢

- [女娲.skill](https://github.com/alchaincyf/nuwa-skill)
- [PM Skills](https://github.com/product-on-purpose/pm-skills)
- [Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills)
- [From Calibration to Collaboration](https://arxiv.org/abs/2506.07461)
- [Uncertainty-Aware Planning](https://arxiv.org/abs/2402.03271)
- [Vibe Coding: Programming Through Conversation with AI](https://www.microsoft.com/en-us/research/publication/vibe-coding-programming-through-conversation-with-artificial-intelligence/)

## License

[MIT](LICENSE)
