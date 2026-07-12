# 前期决策 skill

在开发真正开始前，把“我觉得这个值得做”变成一份可审计、可证伪、可复查的行动决定。

它适用于产品想法去留、功能优先级、目标用户选择、商业模式与技术路线取舍。它不替你生成完整 PRD，也不靠一个看似精确的总分替你拍板。

```mermaid
flowchart LR
    A["界定真实决策"] --> B["提取会改变行动的假设"]
    B --> C["分级证据与未知项"]
    C --> D["选择最高信息价值的下一问或验证"]
    D --> E["反证、失败预演、杀死条件"]
    E --> F{"硬门槛判断"}
    F --> G["Explore"]
    F --> H["Validate"]
    F --> I["Build Small"]
    F --> J["Stop/Pivot"]
    G --> K["记录复查触发器"]
    H --> K
    I --> K
    J --> K
```

## 它如何帮助决策

1. 先界定选择、时限、资源上限与不可逆后果。
2. 只保留会改变行动的假设：用户、需求、替代方案、成本、可维护性。
3. 将每个判断标为已观察、用户陈述、外部来源、合理推断或未知。
4. 优先做成本最低、最快、且结果会改变决定的验证。
5. 预先写下最强反证与杀死条件。
6. 用硬门槛输出 Explore、Validate、Build Small 或 Stop/Pivot。

## 安装

将目录复制进 Codex skills 目录：

```bash
git clone https://github.com/liuanye9-lab/early-product-decision-skill.git
cp -R early-product-decision-skill/early-product-decision "${CODEX_HOME:-$HOME/.codex}/skills/"
```

随后可直接说：

```text
用前期决策 skill 帮我判断这个产品想法，下一步该验证、构建、停止还是转向。
```

## 三个触发示例

```text
我想做给自由职业设计师的自动报价工具，但还没有访谈。该不该开发？
```

```text
已有 30 个活跃用户的排班工具，只能在 AI 排班和 CSV 导出中做一个。帮我决定。
```

```text
一人维护的预约产品要加 AI 助手。应该直接接第三方 API，还是先做规则引导？
```

## 输出是什么样

```markdown
**推荐：** Validate
**决策问题：** 是否在两周内投入自动报价工具的开发？

| 判断 | 当前结论 | 证据等级 | 未知/反证 |
| --- | --- | --- | --- |
| 目标用户 | 自由职业设计师可能受益 | 用户陈述 | 还没有访谈或行为证据 |
| 需求 | 报价可能耗时 | 合理推断 | 不知道频率、成本与现有替代方案 |

**下一步：** 在 7 天内访谈 5 位近期提交过报价的目标用户。
**杀死条件：** 若大多数受访者认为现有模板低频且无痛，停止该方向。
```

完整的输出模板与结论硬门槛见 [decision-record.md](early-product-decision/references/decision-record.md)。

## 重要边界

- “没有竞品证据”不等于“没有竞品”。
- 模型的自我批评不是事实验证；重要外部事实要有来源或明确标为待验证。
- 高额资金、法律、医疗、金融、隐私、安全和不可逆决策必须升级为人工确认。
- `Build Small` 指最小可证伪实验，不等于先做一个小型完整产品。

## 方法来源

该 skill 将实践框架和 LLM 可靠性研究组合为一个轻量决策闭环：

- [From Calibration to Collaboration: LLM Uncertainty Quantification Should Be More Human-Centered](https://arxiv.org/abs/2506.07461)
- [Uncertainty of Thoughts: Uncertainty-Aware Planning](https://arxiv.org/abs/2402.03271)
- [Can Large Language Models Really Improve by Self-critiquing Their Own Plans?](https://arxiv.org/abs/2310.08118)
- [PM Skills](https://github.com/phuryn/pm-skills)
- [Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills)

## License

[MIT](LICENSE)
