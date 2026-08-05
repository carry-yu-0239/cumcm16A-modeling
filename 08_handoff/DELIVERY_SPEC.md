# 建模成果交付规范

## 1. 交付接口

论文主仓库只接收 `08_handoff/` 中的内容，不应从 `03_experiments/` 或其他临时目录挑选结果。

每个问题建立独立交付包：

```text
08_handoff/q1/
08_handoff/q2/
08_handoff/q3/
```

## 2. 每问必需文件

```text
q*/
├─ README.md
├─ model_spec.md
├─ assumptions.md
├─ reproduction.md
├─ result_summary.md
├─ validation_report.md
├─ limitations.md
├─ source_manifest.md
├─ code/
├─ data/
├─ figures/
├─ tables/
└─ latex/
   ├─ method.tex
   ├─ results.tex
   ├─ figures.tex
   ├─ symbols.tex
   └─ tables/
```

## 3. 文件职责

### `README.md`

说明本交付包回答了什么问题、推荐阅读顺序和关键结论。

### `model_spec.md`

包含最终模型的对象、变量、方程、约束、边界条件、算法和参数。

### `assumptions.md`

区分：

- 题面事实；
- 团队统一口径；
- 正式建模假设；
- 尚未解决的限制。

### `reproduction.md`

必须包含：

- 软件与版本；
- 依赖安装方式；
- 完整运行命令；
- 输入文件；
- 输出文件；
- 预计的关键校验值。

### `result_summary.md`

列出每个核心数值、单位、对应结果文件、对应图表和论文解释。

### `validation_report.md`

必须是 `05_validation/q*/report.md` 的正式快照，且状态为 `passed`。

### `limitations.md`

说明模型未考虑的因素、适用范围和结果解释边界。

### `source_manifest.md`

记录：

- 建模仓库地址；
- 交付对应的Git提交；
- 正式代码来源；
- 正式结果来源；
- 每个文件的用途。

### `code/`

包含复现本问结果所需的正式代码快照，不能只给链接。

### `data/`

包含论文手需要读取或复核的最终机器可读结果，不重复打包无关中间数据。

### `figures/`

包含论文使用的最终图。建议同时提供适合打印的PDF/SVG和预览用PNG。

### `tables/`

同时提供CSV和必要的LaTeX表格。

### `latex/`

只包含可以嵌入论文主仓库的片段，不包含整套论文模板。

## 4. 交付前检查

交付前必须确认：

- `02_models/q*/decision.md` 状态为 `accepted`；
- `05_validation/q*/report.md` 状态为 `passed`；
- 正式结果由 `04_src/q*/` 重新生成；
- LaTeX中的数字与CSV一致；
- 图表与结果文件一致；
- 没有把候选实验误装入交付包；
- 所有路径均为相对路径；
- 论文手无需阅读聊天记录即可使用交付物。
