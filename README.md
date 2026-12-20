# Amphibolite — Traceformer 安全（V1.0）

- `traceformer/amphibolite.py` — 三层安全（规则 + n-gram 线性 + n-gram MLP），`score = max(m1, m2)`，阈值 0.25；`diagnose()` / `repair()`
- `traceformer/review.py` · `traceformer/guard.py` — 审查与守卫（DocumentReviewer / GuardPipeline / AtomicLock）
- `tools/train_amphibolite.py` · `tools/redteam_amphibolite.py` — 训练 + 红队

红队 133 条 → 漏 0（0.0%）；正常 C4 最大分 0.162（阈值 0.25）。

---

**主仓库**: https://github.com/Ansel-official/traceformer · **论文**: [Traceformer V1.0 论文](https://github.com/Ansel-official/traceformer/blob/main/docs/42-paper-v1.0.md) · **站点**: https://ansel-official.github.io/traceformer/

MIT License · © 2026 Ansel (Ansel-official)
