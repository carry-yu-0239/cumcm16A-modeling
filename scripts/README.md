# 脚本目录

建议逐步建立：

- `run_q1.*`、`run_q2.*`、`run_q3.*`：生成每问正式结果；
- `validate_q1.*` 等：执行正式验证；
- `build_handoff.*`：从正式代码和结果构建交付包；
- `check_consistency.*`：检查CSV、图表和LaTeX数值一致性。

脚本必须使用相对路径，并在失败时返回非零退出状态。
