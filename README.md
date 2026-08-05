# CUMCM 2016 A题建模手工作仓库

本仓库是从论文主仓库fork出的独立建模工作区。

它负责完成候选模型、数值实验、正式代码、验证、图表和LaTeX片段；论文主仓库只接收 `08_handoff/` 中的标准交付包。

## 1. 为什么单独建立建模仓库

建模过程天然包含大量不稳定内容：

- 临时假设；
- 多种候选模型；
- 失败的数值实验；
- 反复修改的求解器；
- 大量诊断图和运行日志。

这些内容如果直接进入论文主仓库，会造成：

- 论文手无法区分候选结果和正式结果；
- Codex可能误用旧实验；
- ChatGPT新会话难以恢复项目状态；
- 最终图表、代码和正文难以追溯。

因此，本仓库承担“研究与计算”，主仓库承担“论文整合与提交”。二者通过 `08_handoff/` 连接。

## 2. 核心工作流

本项目不依赖聊天中的“探索模式”或“正式模式”，而是按固定文件检查点推进。

```text
人提出问题方向
    ↓
01_briefs/q*.md
    ↓
ChatGPT Web深入分析并提出候选模型文件
    ↓
02_models/q*/candidates/
    ↓
Codex或本地程序编写原型、运行实验
    ↓
03_experiments/q*/
    ↓
建模手审查实验并锁定方案
    ↓
02_models/q*/decision.md  status: accepted
    ↓
Codex重构正式代码并重新运行
    ↓
04_src/ + 05_validation/ + 06_results/
    ↓
ChatGPT Web审查解释并生成LaTeX文件
    ↓
07_latex/
    ↓
生成标准交付包
    ↓
08_handoff/
    ↓
论文手复制或合并到论文主仓库
```

## 3. 目录结构

```text
.
├─ AGENTS.md                 # 所有参与者必须遵守的规则
├─ README.md                 # 人类入口
├─ PROJECT_STATE.md          # 当前进度摘要，新会话优先阅读
│
├─ 00_problem/
│  ├─ source/                # 原始题目、图片和附件，不修改
│  └─ notes/                 # 事实、统一口径、未决问题
│
├─ data/
│  ├─ raw/                   # 机器可读原始数据，只读
│  └─ processed/             # 代码生成的处理后数据
│
├─ 01_briefs/                # 人提出的粗粒度问题方向
├─ 02_models/                # 候选模型、比较和最终决策
├─ 03_experiments/           # 原型代码、实验结果和失败记录
├─ 04_src/                   # 锁定方案后的正式代码
├─ 05_validation/            # 正式验证报告
├─ 06_results/               # 正式运行产生的图表、表格和数据
├─ 07_latex/                 # 可供论文手引用的LaTeX片段
├─ 08_handoff/               # 对论文主仓库的唯一交付接口
│
├─ prompts/                  # ChatGPT Web和Codex任务模板
├─ scripts/                  # 运行、验证和打包脚本
└─ environment/              # 依赖、软件版本和环境说明
```

## 4. 新建fork后的初始化

建议将建模手的fork重命名为：

```text
cumcm16A-modeling
```

保留原论文仓库为 `upstream`，但建模过程不直接污染论文主仓库。

初始化时完成：

1. 将原题、示意图和附件放入 `00_problem/source/`；
2. 将程序读取的数据副本放入 `data/raw/`；
3. 填写 `00_problem/notes/facts.md`；
4. 填写 `00_problem/notes/conventions.md`；
5. 将尚未解决的题意问题写入 `00_problem/notes/open_questions.md`；
6. 更新 `PROJECT_STATE.md`；
7. 提交并推送，确保ChatGPT Web能够读取最新状态。

## 5. 如何使用ChatGPT Web

ChatGPT Web负责高强度阅读、推导、审查和文件生成，但不直接修改本地Git工作区。

每轮使用方式：

1. 将本地修改提交并推送到GitHub；
2. 在ChatGPT中调用GitHub，并指定本仓库；
3. 要求它先阅读：
   - `AGENTS.md`；
   - `PROJECT_STATE.md`；
   - 与当前问题相关的文件；
4. 明确本轮任务；
5. ChatGPT只返回本轮新增或替换的完整文件；
6. 人工复制文件到本地；
7. 按它给出的命令运行和验证；
8. 修正后提交并推送；
9. 下一轮从新的Git提交继续。

推荐提示词见：

```text
prompts/chatgpt_web_request.md
```

### ChatGPT Web输出应该长什么样

```text
变更摘要

### ADD `02_models/q1/candidates/M01.md`
<完整内容>

### REPLACE `PROJECT_STATE.md`
<完整内容>

本地操作
验证清单
建议提交信息
```

默认要求完整文件，不使用局部diff，避免人工合并时漏改上下文。

## 6. 如何使用Codex

Codex主要承担：

- 建立实验代码；
- 安装依赖；
- 调用数学和数值工具；
- 运行参数扫描；
- 保存日志和图表；
- 重构正式代码；
- 执行验证。

Codex开始工作前必须阅读 `AGENTS.md` 和相关决策文件。

推荐任务模板见：

```text
prompts/codex_task.md
```

Codex可以直接编辑和运行仓库，但不得自行把候选模型升级为最终模型。最终方案必须由建模手在 `02_models/q*/decision.md` 中明确接受。

## 7. 每一问的固定推进顺序

以问题一为例。

### 第一步：方向

填写：

```text
01_briefs/q1.md
```

只需要说明：

- 本问要回答什么；
- 必须输出什么；
- 必须考虑什么；
- 暂时不锁定什么；
- 哪些事情禁止自行猜测。

### 第二步：候选模型

在：

```text
02_models/q1/candidates/
```

建立多个实质不同的候选模型，而不是只更换求解器名称。

### 第三步：实验

每个实验独立编号：

```text
03_experiments/q1/E001_xxx/
03_experiments/q1/E002_xxx/
```

并登记到：

```text
03_experiments/q1/registry.csv
```

### 第四步：人工决策

填写：

```text
02_models/q1/decision.md
```

只有写明：

```yaml
status: accepted
```

才允许进入正式代码。

### 第五步：正式实现

正式代码放入：

```text
04_src/q1/
```

统一入口应当能够重新生成：

```text
06_results/q1/
```

### 第六步：验证

验证结论放入：

```text
05_validation/q1/report.md
```

### 第七步：交付

按照：

```text
08_handoff/DELIVERY_SPEC.md
```

生成：

```text
08_handoff/q1/
```

## 8. 论文手会收到什么

论文手不需要阅读全部实验，只接收每一问的交付包：

```text
08_handoff/q1/
├─ README.md
├─ model_spec.md
├─ assumptions.md
├─ reproduction.md
├─ result_summary.md
├─ validation_report.md
├─ limitations.md
├─ code/
├─ data/
├─ figures/
├─ tables/
└─ latex/
```

交付包必须回答：

- 模型究竟做了什么；
- 变量和公式是什么；
- 参数为什么这样设置；
- 如何运行；
- 结果在哪里；
- 图表说明什么；
- 做了哪些检验；
- 还有哪些局限；
- 论文应引用哪些LaTeX文件。

## 9. Git提交建议

本仓库是独立fork，为降低团队学习成本，允许直接在默认分支进行小步提交。

示例：

```text
brief(q1): define required outputs and modeling boundaries
model(q1): add continuous and discrete chain candidates
exp(q1): compare two equilibrium solvers
model(q1): accept discrete segment formulation
code(q1): implement reproducible final solver
validate(q1): add residual and sensitivity checks
handoff(q1): package final artifacts for paper repo
```

每个提交完成一个明确目的。ChatGPT Web下一轮应以已推送提交为当前状态。

## 10. 当前开始方式

第一次使用时按以下顺序：

1. 完成目录迁移；
2. 填写 `00_problem/notes/`；
3. 填写 `01_briefs/q1.md`；
4. 更新 `PROJECT_STATE.md`；
5. 提交并推送；
6. 使用 `prompts/chatgpt_web_request.md` 让ChatGPT提出候选模型文件；
7. 使用 `prompts/codex_task.md` 让Codex实际建立和运行实验。

## 11. ChatGPT没有读到最新提交时

先检查：

1. 新fork是否已经在ChatGPT的GitHub访问范围内；
2. 本地修改是否已经提交并推送；
3. 提示词是否明确写出仓库全名和最新提交SHA；
4. `PROJECT_STATE.md` 是否已经更新。

新建或刚重构的仓库可能存在GitHub搜索索引延迟。可在GitHub站内搜索：

```text
repo:<owner>/<repo> import
```

用于触发仓库索引，然后在下一次请求中再次明确仓库名和提交SHA。
