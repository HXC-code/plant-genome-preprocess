# Contributing

## Source of truth

- 库实现：`src/pgci_preprocess/`
- 稳定入口：`scripts/`
- 测试：`tests/`
- 工具：`tools/`
- 兼容入口：`compat/`

不要在仓库根新增 `pipeline/`、`preprocess/`、`extra_stages/` 或
`skill-packages/`。

## Change rules

1. 直接修改现有源文件，不新增 `xxx_fix.py` 或 `patch_*.py`。
2. 新行为必须配测试。
3. 路径从目录标记推导，不新增固定层级的 `parents[N]`。
4. 原始数据只读；派生数据写入 `02_processed_data`、`04_wgdi` 或
   `06_reports`。
5. 旧入口只维护兼容性，新功能进入 `src/` 和 `scripts/`。
6. 发布候选必须通过 `VALIDATION.md`。

## Checks

```powershell
python -m pytest -q
python -m ruff check src tests scripts tools
python -m mypy src --ignore-missing-imports
```
