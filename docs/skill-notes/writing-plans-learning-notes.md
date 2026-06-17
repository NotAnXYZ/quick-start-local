# writing-plans 技能学习笔记

> 来源：`skills/superpowers/superpowers/5.1.0/skills/writing-plans`
>
> 本文按实际使用流程整理，并在每一节标注对应原文位置。每节最后的“启发”用于迁移到自己写 skill 或提示词。

## 1. 判断是否该进入写计划模式

原文位置：`writing-plans/SKILL.md` lines 1-4, 8-19

`writing-plans` 的触发条件是：已经有 spec 或需求，并且这是一个多步骤任务，需要在写代码前先产出实现计划。

它不是用来探索模糊想法的，也不是用来直接实现代码的。它处在“需求已经相对明确”和“开始编码”之间：

```text
模糊想法 -> 澄清需求 -> 写实现计划 -> 按计划执行 -> 验证交付
```

这个技能的核心目标是把需求变成可交接、可执行、可验证的工程任务序列。

**启发：**

写 skill 或提示词时，第一件事应该是定义触发条件，而不是直接描述流程。触发条件越具体，模型越知道什么时候该使用它。

例如：

```text
Use when the user has a concrete requirement for a multi-step implementation task, before writing code.
```

比下面这种更可靠：

```text
Use for planning.
```

后者太泛，模型很难判断边界。

## 2. 开场声明当前工作模式

原文位置：`writing-plans/SKILL.md` line 14

原文要求在开始时声明：

```text
I'm using the writing-plans skill to create the implementation plan.
```

这句话的作用不是礼貌说明，而是建立工作模式。它告诉模型和用户：接下来不是闲聊，不是解释概念，也不是直接写代码，而是进入“实现计划生成”模式。

有了模式声明，后续输出更容易保持稳定，不会中途跑偏到实现细节或泛泛建议。

**启发：**

你自己写提示词时，可以给任务增加“模式声明”。例如：

```text
现在进入实现计划模式：只输出可执行计划，不写业务代码。
```

或者：

```text
现在进入代码审查模式：优先列出风险、证据和文件位置，再给总结。
```

模式声明可以降低模型误解任务类型的概率。

## 3. 明确计划的保存位置

原文位置：`writing-plans/SKILL.md` lines 18-19

原文要求计划默认保存到：

```text
docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md
```

如果用户指定了保存位置，则用户要求优先。

这说明计划不是一次性聊天回复，而是项目资产。保存成文档后，它可以被后续会话、其他 agent 或人工工程师继续执行。

保存文档的价值包括：

- 可以中断后恢复；
- 可以作为任务 checklist；
- 可以交给 subagent 执行；
- 可以被 code review；
- 可以作为实现过程记录。

**启发：**

如果你的 skill 会产生复杂中间成果，最好指定输出路径。例如：

```text
审查报告保存到 docs/reviews/
迁移计划保存到 docs/migrations/
提示词实验记录保存到 docs/prompts/
```

固定输出路径能让流程更可恢复、可复用。

## 4. 先做范围检查

原文位置：`writing-plans/SKILL.md` lines 21-23

原文要求先检查 spec 是否覆盖多个独立子系统。如果是，就应该建议拆分成多个计划，每个计划对应一个可独立完成、可独立测试的软件增量。

例如，一个需求同时包含：

```text
用户登录系统
后台权限模型
移动端 UI
历史数据迁移
运维监控面板
```

这些内容可能不应该塞进同一份计划。更好的做法是拆成多个子计划，让每份计划都有清晰边界。

判断标准可以是：

```text
这份计划完成后，能不能独立产生可工作的、可测试的软件？
```

如果答案是否定的，说明范围可能太大或边界不清。

**启发：**

写 skill 时，不要只写“怎么做”，还要写“什么时候应该停下来或拆分”。例如：

```text
如果任务包含多个互不依赖的系统，先建议拆分，不要直接输出一个巨型计划。
```

这类范围门槛可以防止模型把复杂任务压成不可执行的大块。

## 5. 先设计文件结构，再拆任务

原文位置：`writing-plans/SKILL.md` lines 25-34

原文要求：在定义任务之前，先列出哪些文件会被创建或修改，以及每个文件负责什么。

这是整个技能里非常关键的步骤。因为文件结构会决定任务结构。如果文件职责不清，后面的任务拆分也会混乱。

一个好的文件结构说明应该类似：

```markdown
## File Structure

- `src/main/java/com/example/user/UserService.java`
  - 负责用户注册和登录业务逻辑。

- `src/main/java/com/example/user/UserController.java`
  - 负责暴露 HTTP API。

- `src/test/java/com/example/user/UserServiceTest.java`
  - 覆盖 service 层业务规则。

- `src/test/java/com/example/user/UserControllerTest.java`
  - 覆盖接口请求、响应和状态码。
```

原文还强调几个设计原则：

- 文件要有清晰边界和接口；
- 每个文件最好只有一个明确职责；
- 文件不要过大，最好能被人和模型一次性放进上下文理解；
- 经常一起变化的文件应该放在一起；
- 在已有代码库中要遵循现有模式，不要随意大重构。

**启发：**

写流程型提示词时，可以要求模型先输出“结构清单”，再输出步骤。例如：

```text
在写步骤前，先列出涉及的文件、模块、数据结构和每个单元的职责。
```

这会迫使模型先做架构分解，而不是边写边猜。

## 6. 把任务拆到 2-5 分钟一个动作

原文位置：`writing-plans/SKILL.md` lines 36-43

原文要求每一步都是一个 2-5 分钟能完成的小动作。

推荐节奏是：

```text
写失败测试
运行测试确认失败
写最小实现
运行测试确认通过
提交
```

这体现了三个工程原则：

- TDD：先测试，再实现；
- 短反馈：每一步都能快速验证；
- 小提交：每个增量都能独立保存和回滚。

坏例子：

```markdown
Task 1: 实现完整用户注册功能
```

好例子：

```markdown
Task 1: 拒绝空邮箱注册
Task 2: 拒绝重复邮箱注册
Task 3: 成功创建用户记录
Task 4: 返回注册接口响应
```

每个任务都应该是一个可验证的小增量。

**启发：**

不要在提示词里只写“分步骤”。要定义步骤粒度：

```text
每一步必须是 2-5 分钟内可完成的单一动作，并且有明确验证方式。
```

“分步骤”太宽泛，“每一步一个动作 + 可验证”才可执行。

## 7. 使用固定的计划文档头部

原文位置：`writing-plans/SKILL.md` lines 45-61

原文要求每份计划都必须以固定 header 开始：

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

---
```

这个头部有几个作用：

- `Goal` 让执行者知道最终目标；
- `Architecture` 让执行者知道整体方案；
- `Tech Stack` 让执行者知道技术环境；
- agentic worker 提示说明执行计划时应该使用哪个后续技能；
- checkbox 语法让计划可以被逐项追踪。

**启发：**

当你写 skill 时，可以规定固定输出骨架。固定骨架可以让模型输出更稳定，也方便后续自动执行或人工检查。

例如：

```markdown
# [Task Name]

**Goal:**
**Inputs:**
**Outputs:**
**Constraints:**
**Validation:**
```

固定结构比“请写得清楚一些”更可靠。

## 8. 每个任务都要声明涉及文件

原文位置：`writing-plans/SKILL.md` lines 63-72

原文任务结构要求每个任务都写：

```markdown
**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`
```

这一步很重要，因为它让执行者不用重新搜索影响范围，也迫使计划作者提前想清楚每个任务会影响哪里。

如果一个任务无法列出具体文件，通常说明任务还没有拆清楚。

**启发：**

你可以在自己的提示词里要求每个步骤都声明：

```text
读取什么
修改什么
产出什么
如何验证
```

这比笼统要求“详细一点”更有效。

## 9. 第一步写失败测试

原文位置：`writing-plans/SKILL.md` lines 73-79

原文要求任务第一步是写失败测试，并且要给出完整测试代码。

示例结构：

````markdown
- [ ] **Step 1: Write the failing test**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```
````

这里的重点不是“提到测试”，而是测试代码必须具体、完整、可执行。

不能写：

```markdown
添加相关测试。
```

因为这句话无法直接执行。

**启发：**

如果你希望模型产出稳定的工程步骤，要要求它给完整内容，而不是抽象意图：

```text
凡是涉及代码修改或测试的步骤，必须给出完整代码块，不能只描述意图。
```

## 10. 运行测试确认失败

原文位置：`writing-plans/SKILL.md` lines 81-84

写完失败测试后，下一步不是实现，而是运行测试确认它真的失败。

原文结构：

```markdown
Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"
```

这个步骤证明测试确实覆盖了缺失行为。如果测试一开始就通过，可能说明：

- 功能已经存在；
- 测试写错了；
- 测试没有覆盖目标行为。

**启发：**

很多提示词只要求“写测试”，但没有要求“验证测试失败”。你可以加上：

```text
每个失败测试步骤都必须包含运行命令和预期失败原因。
```

这能减少“测试看起来存在，但实际无效”的情况。

## 11. 写最小实现

原文位置：`writing-plans/SKILL.md` lines 86-91

确认测试失败后，再写让它通过的最小实现。

原文示例：

```python
def function(input):
    return expected
```

这里强调的是“minimal implementation”。不要在当前任务里顺手实现未被测试覆盖的功能。

例如当前任务只测试“空邮箱应被拒绝”，就不要顺手设计完整用户体系、事件总线、审计日志。

**启发：**

写 skill 时可以加入最小实现约束：

```text
实现步骤只能满足当前测试，不要加入当前任务未验证的能力。
```

这可以减少模型过度设计和范围蔓延。

## 12. 再运行测试确认通过

原文位置：`writing-plans/SKILL.md` lines 93-96

实现后必须再次运行测试，并写出预期结果：

```markdown
Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS
```

这一步让每个任务都有完成证据。没有验证步骤的计划，只说明“打算做什么”，不能证明“已经做成什么”。

**启发：**

好的 skill 应该要求每个任务都有验收标准：

```text
每个任务结束前必须有一个可执行验证命令和明确通过标准。
```

模型最容易省略验证，所以验证要写成硬要求。

## 13. 每个任务结束都提交

原文位置：`writing-plans/SKILL.md` lines 98-103

原文要求每个任务结束后提交：

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```

频繁提交的意义是让每个通过验证的小增量都有保存点。后续如果出现问题，可以定位到具体任务，也更容易回滚。

**启发：**

如果你的 skill 不是代码场景，也可以设计类似的“稳定检查点”：

```text
保存版本
导出结果
记录日志
生成快照
更新 checklist
```

关键是每个阶段结束后都有可恢复、可审查的状态。

## 14. 禁止占位符和空泛步骤

原文位置：`writing-plans/SKILL.md` lines 106-114

原文明确禁止这些写法：

```text
TBD
TODO
implement later
fill in details
Add appropriate error handling
add validation
handle edge cases
Write tests for the above
Similar to Task N
```

这些都是计划失败，因为它们把真正的思考推迟给执行者。

例如，“处理边界情况”应该改成：

```text
边界情况 A：输入为空字符串，返回 400
边界情况 B：邮箱重复，返回 409
边界情况 C：密码少于 8 位，返回 400
```

并分别给出测试、实现和验证命令。

**启发：**

写 skill 时，列出禁止写法非常有用。不要只写“要具体”，要给反例：

```text
不要写“处理异常”。必须列出异常类型、触发条件、期望结果和验证方式。
```

模型对明确禁令和坏例子通常更敏感。

## 15. 记住四条硬性要求

原文位置：`writing-plans/SKILL.md` lines 116-120

原文的 Remember 部分可以概括为四条硬要求：

- 精确文件路径；
- 每个改代码步骤都要给完整代码；
- 精确命令和预期输出；
- DRY、YAGNI、TDD、频繁提交。

这些要求共同服务于一个目标：让计划不是“方向建议”，而是“可执行说明书”。

**启发：**

你写自己的 skill 时，可以在最后加入一个短小的“硬要求列表”。数量不要太多，3-5 条最有效。

例如：

```text
Always:
- use exact file paths
- include runnable commands
- state expected output
- avoid placeholders
```

这种清单能在模型生成长文时提供稳定约束。

## 16. 完成后做自我审查

原文位置：`writing-plans/SKILL.md` lines 122-132

计划写完后，原文要求作者自己做一次 self-review，而不是派 subagent。

自检包括三项：

1. **Spec coverage**
   检查 spec 的每个要求是否都能对应到某个任务。

2. **Placeholder scan**
   搜索是否还有 TODO、TBD、泛泛而谈的步骤。

3. **Type consistency**
   检查类型、函数名、方法名、属性名是否前后一致。

例如前面定义的是：

```text
clearFullLayers()
```

后面不能突然写成：

```text
clearLayers()
```

如果发现问题，要直接修正计划。

**启发：**

任何复杂输出型 skill 都应该有完成前检查。一个有效的 self-review checklist 可以是：

```text
完成前检查：
- 是否覆盖所有用户需求？
- 是否还有 TODO 或泛泛描述？
- 是否每步都有输入、输出和验证？
- 命名是否前后一致？
```

模型很容易在长输出里出现前后不一致，自检能减少这类错误。

## 17. 计划完成后交接执行方式

原文位置：`writing-plans/SKILL.md` lines 134-152

原文要求保存计划后，给用户两个执行选项：

```text
1. Subagent-Driven (recommended)
2. Inline Execution
```

如果选择 Subagent-Driven，需要使用：

```text
superpowers:subagent-driven-development
```

如果选择 Inline Execution，需要使用：

```text
superpowers:executing-plans
```

这个设计把“写计划”和“执行计划”明确分开。`writing-plans` 不试图包办整个生命周期，而是在边界处把任务交给更合适的后续技能。

**启发：**

好的 skill 不一定要覆盖所有阶段。你可以明确写：

```text
本 skill 只负责生成计划；执行时切换到 X。
本 skill 只负责诊断；修复时使用 Y。
本 skill 只负责设计；实现时使用 Z。
```

这样能防止一个 skill 变成无所不包的大杂烩。

## 18. 抽象成可复用的流程骨架

原文位置：综合 `writing-plans/SKILL.md` lines 8-152

`writing-plans` 的整体流程可以抽象成：

```text
1. 判断触发条件
2. 声明当前模式
3. 确定保存位置
4. 检查任务范围
5. 设计文件结构
6. 拆成 2-5 分钟的小步骤
7. 使用固定计划头部
8. 每个任务声明文件
9. 写失败测试
10. 运行确认失败
11. 写最小实现
12. 运行确认通过
13. 提交
14. 禁止占位符
15. 自我审查
16. 交接执行方式
```

这个流程的本质是：把复杂需求转换成低风险、短反馈、可验证、可交接的工程任务序列。

**启发：**

你写自己的流程型 skill 时，可以套用这个骨架：

```markdown
## When to Use

## Mode Declaration

## Scope Check

## Output Location

## Required Structure

## Step Format

## Forbidden Shortcuts

## Validation

## Handoff
```

这套结构适合任何需要稳定产出的场景，比如代码审查、迁移计划、需求拆解、提示词评估、测试设计等。

## 19. 自己写 skill 时可以直接借鉴的模板

原文位置：从 `writing-plans/SKILL.md` 的结构迁移总结，主要对应 lines 1-152

下面是可复用模板：

```markdown
---
name: your-skill-name
description: Use when [具体触发条件，不要只写功能简介]
---

# Your Skill Name

## Overview

一句话说明这个 skill 解决什么问题，以及核心原则。

## Scope Check

在继续前判断任务是否适合本 skill。
如果不适合，应该拆分、转交或先澄清。

## Output Location

说明产物保存在哪里。
如果用户指定位置，用户指定优先。

## Required Structure

说明最终输出必须包含哪些部分。

## Step Format

定义每个步骤必须长什么样。
最好给一个完整示例。

## Forbidden Shortcuts

列出禁止写法，例如 TODO、TBD、泛泛而谈、缺少验证等。

## Validation

完成前必须检查哪些内容。

## Handoff

完成后下一步是什么。
需要用户选择，还是自动进入下一个流程。
```

**启发：**

一个好 skill 不只是“知识说明”，而是一套可执行流程。它应该告诉模型：

- 什么时候用；
- 从哪里开始；
- 中途怎么判断；
- 输出长什么样；
- 什么写法禁止；
- 怎么验证完成；
- 下一步交给谁。

## 20. 最终总结

原文位置：综合 `writing-plans/SKILL.md` lines 8-152

`writing-plans` 最值得学习的地方，不是它会“写计划”，而是它把写计划变成了一个严格的工程流程：

```text
先判范围
再定结构
再拆小步
每步测试
每步验证
禁止占位
最后自检
明确交接
```

如果把这个思想迁移到写 skill 或提示词，就是：

```text
不要只要求模型“做得更好”。
要给它明确触发条件、固定流程、输出格式、禁止事项和完成前检查。
```

这也是 `writing-plans` 这个技能最核心的可迁移价值。
