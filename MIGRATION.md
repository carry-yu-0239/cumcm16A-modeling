# 从当前cumcm16A仓库迁移

本方案适用于：建模手先在GitHub上fork论文主仓库，再把fork重构为独立建模工作区。

## 1. 建议仓库关系

```text
论文主仓库：carry-yu-0239/cumcm16A
        ↑
        │ 只接收 08_handoff/
        │
建模手fork：<modeler>/cumcm16A-modeling
```

建议将fork重命名为 `cumcm16A-modeling`，并保留与上游仓库的fork关系。

## 2. 现有文件迁移映射

| 当前路径 | 新路径 | 说明 |
|---|---|---|
| `problem/original_problem/*` | `00_problem/source/*` | 原题、图片和附件，只读 |
| `problem/problem_notes/*` | `00_problem/notes/archive/*` | 保留原有讨论记录，不作为最高优先级事实 |
| `data/raw/*` | `data/raw/*` | 保持原始数据只读 |
| `data/processed/*` | `data/processed/*` | 仅保留仍有复现价值的处理后数据 |
| `model_cards/q*.md` | 不直接迁移 | 空文件可由新流程的决策文件和最终规格替代 |
| `src/q*/*` | `03_experiments/`或`04_src/` | 按“候选原型/正式代码”重新分类 |
| `outputs/q*/*` | `03_experiments/`或`06_results/` | 按是否由正式代码生成重新分类 |
| `paper/main.tex` | 不迁移到建模主流程 | 论文主模板仍由论文仓库维护 |
| `paper/figures/*` | `06_results/q*/figures/` | 仅迁移能追溯到代码的图 |
| `paper/tables/*` | `06_results/q*/tables/` | 仅迁移能追溯到代码的表 |
| `docs/open_questions.md` | `00_problem/notes/open_questions.md` | 转换为带状态的未决问题表 |
| `docs/results_ledger.md` | `06_results/`与`08_handoff/` | 结果来源改由正式结果和交付清单管理 |

## 3. 推荐迁移顺序

1. 在GitHub创建fork并重命名；
2. 本地克隆fork；
3. 复制本脚手架到仓库根目录；
4. 按上表移动原题和附件；
5. 不急于迁移旧实验，先判断其是否可复现；
6. 填写 `facts.md`、`conventions.md` 和 `open_questions.md`；
7. 填写三问brief；
8. 更新 `PROJECT_STATE.md`；
9. 提交一次仓库重构；
10. 推送后再让ChatGPT Web重新阅读新仓库。

## 4. 首次提交建议

```text
docs: restructure fork as modeling workspace
```

## 5. 不建议的做法

- 不要把论文主仓库的完整LaTeX模板继续放在建模工作流中心；
- 不要把候选实验和最终结果混在同一个outputs目录；
- 不要依赖ChatGPT记住上一次会话未写入仓库的结论；
- 不要把所有历史文件一次性认定为正式成果；
- 不要让论文手直接从实验目录挑图和数字。
