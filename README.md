# Skills for Code & Architecture Review

给 **Codex** 和 **Claude Code** 的工程 Skills，重点回答两个问题。

- **这次修改会在哪里出错？** 找出可触发的缺陷、回归和缺失的验证证据。
- **下次修改会更难吗？** 判断职责是否分散、依赖是否扩大，以及旧实现能否安全退出。

适用于个人项目和团队仓库。三个 Skill 独立使用，无须配置 MR、CI 或额外服务。

## 一键安装

准备 Git、Node.js 和 npx。以下命令使用 [Skills CLI](https://github.com/vercel-labs/skills)，固定到已验证的 CLI 版本。建议使用 Node.js 22。全局安装会对所有项目生效，非交互模式可能覆盖同名 Skill，已有自定义版本请先备份。

**同时安装到 Codex 和 Claude Code**，默认选两个审查 Skill。

```sh
npx -y skills@1.12.2 add XiaoHeng999/skills --skill code-review architecture-review -a codex claude-code -g -y
```

**只用 Codex**

```sh
npx -y skills@1.12.2 add XiaoHeng999/skills --skill code-review architecture-review -a codex -g -y
```

**只用 Claude Code**

```sh
npx -y skills@1.12.2 add XiaoHeng999/skills --skill code-review architecture-review -a claude-code -g -y
```

**可选：加装开发与验证辅助**

```sh
npx -y skills@1.12.2 add XiaoHeng999/skills --skill implement-verify -a codex claude-code -g -y
```

只在一个项目使用时，在项目根目录执行对应命令并去掉 `-g`。需要交互确认时去掉末尾的 `-y`。更新本套 Skills 可重新执行相同命令。

安装后打开新会话。在 [Codex](https://developers.openai.com/codex/skills/) 中输入 `$`，在 [Claude Code](https://code.claude.com/docs/en/skills) 中输入 `/`，确认能看到对应名称。若列表有同名项，检查用户级和项目级安装是否重复。

## 选哪个 Skill

| 你想判断什么 | Codex | Claude Code |
|---|---|---|
| 当前交付有没有可触发的错误 | `$code-review` | `/code-review` |
| 当前结构能否支撑后续变化 | `$architecture-review` | `/architecture-review` |
| 实现前如何划清范围，完成后如何举证 | `$implement-verify` | `/implement-verify` |

例如在 Codex 中审查本地代码：

```text
$code-review 审查当前工作区，包含新增文件。对照“删除后不能再搜到文档”的要求，
优先报告可复现的问题，区分测试缺口和实际缺陷。只审查，不改代码。
```

在 Claude Code 中评估架构：

```text
/architecture-review 评估文档删除和后台解析之间的状态归属。
如果下个版本加入回收站，哪些地方必须一起改？哪些结构可以保持现状？
```

只看代码风险时用第一个。变更涉及跨模块职责、持久化格式或迁移时，再从架构角度独立判断。无需每次顺序运行全部技能。

## 为什么拆成这三种判断

假设文档被删除后，一个先前启动的解析任务完成了，并把状态写回“可用”。

**[代码审查](skills/code-review/SKILL.md)** 关注这次交付。旧任务能否覆盖删除状态？搜索接口能否读到这条记录？如果条件更新已经阻止覆盖，就应撤回这个疑点。缺少并发测试可以是验证缺口，但不足以证明文档会重新出现。

**[架构审查](skills/architecture-review/SKILL.md)** 关注下一次变化。假如 API、后台任务和搜索服务各自解释“已删除”，增加恢复功能时能否确保语义一致？即使当前功能正确，也值得指出有证据的维护成本。若现有边界足够清楚，可以建议保持现状。

**[实现与验证](skills/implement-verify/SKILL.md)** 供开发时选用。先明确允许修改的范围，再选择能区分正确与错误实现的证据。这个例子可以用“启动解析 → 删除文档 → 解析完成”验证最终可见性。只要求规划时保持只读。

## 渐进式披露

入口只保留判断目标、职责边界和选读条件。遇到具体疑点，再读取对应参考文件。参考资料提供思考方向，工具选择、分析顺序和报告篇幅由任务决定。

| 入口 | 按需选读 |
|---|---|
| code-review | [行为与回归](skills/code-review/references/behavior.md) · [失败与时序](skills/code-review/references/failure.md) · [验证证据](skills/code-review/references/evidence.md) |
| architecture-review | [责任边界](skills/architecture-review/references/ownership.md) · [演进成本](skills/architecture-review/references/evolution.md) · [兼容与退出](skills/architecture-review/references/retirement.md) |
| implement-verify | [变更边界](skills/implement-verify/references/scope.md) · [验证方向](skills/implement-verify/references/proof.md) |

## 怎么接入现有工作流

| 场景 | 优先看什么 |
|---|---|
| 个人从零开发 | 用真实样例验证首个用户动作。没有历史版本时，指出当前缺陷，不推断是哪次修改引入。 |
| 个人维护旧项目 | 用同一输入比较新旧行为，区分工作区、暂存区和未跟踪文件，关注本地数据能否保留。 |
| 团队从零开发 | 先对齐跨模块接口和验收条件，让其他成员能复现首条业务链路。 |
| 团队维护旧项目 | 将 Issue、MR/PR 差异、调用方和对应版本的 CI 结果放在一起看。复审时确认旧反例消失，并检查新增影响。 |

项目里的业务规则、测试和发布要求仍由项目维护。AI Code Review 负责提出可核实的风险，CI 执行确定性检查，负责人结合证据做合并与发布决定。源分支通过测试不等于合并结果已经验证。本仓库只提供判断指南，不会自动读写远端 MR、批准合并或触发部署。

## 来源与许可

设计参考 [lencx/skills 的 coding-protocol 与 keel](https://github.com/lencx/skills/tree/b848e124111be50a795cc961558247e7751825e2)，围绕实现验证、当前风险和长期演进重新组织。保留上游 [MIT 许可](LICENSE)。
