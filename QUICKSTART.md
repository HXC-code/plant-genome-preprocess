# Quickstart

## 1. 确认实验根

代码目录应与数据目录同级：

```text
D:\lab-task\
├── 01_data\
├── 02_processed_data\
├── 03_code\
├── 04_wgdi\
└── 06_reports\
```

```powershell
cd D:\lab-task\03_code
python -m pip install -e ".[gbff]"
python -m pgci_preprocess --version
```

## 2. 先审计

```powershell
python scripts\preprocess_complete_species.py
```

审计不会写入四件套。

## 3. 跑一个物种

```powershell
python scripts\preprocess_complete_species.py `
  --species 3168 `
  --process
```

检查：

```text
02_processed_data/<中文目>_<拉丁目>/<缩写>/
├── <缩写>.pep
├── <缩写>.cds
├── <缩写>.new.gff
├── <缩写>.lens
└── <缩写>.qc.json
```

## 4. 再跑批量

```powershell
python scripts\preprocess_complete_species.py --process
```

## 5. 自比对与 Ks

```powershell
python scripts\run_wgd_parallel.py --dry-run
python scripts\run_wgd_parallel.py --stage all --workers 4 --threads 3
```

结果写入：

```text
04_wgdi/<中文目>_<拉丁目>/<缩写>/
```

## 6. 更新代码后

```powershell
python -m pytest -q
python -m ruff check src tests scripts tools
python -m mypy src --ignore-missing-imports
```

## 常用诊断

```powershell
python scripts\preprocess_complete_species.py --check-names
python scripts\preprocess_complete_species.py --tool-check
python -m pgci_preprocess toolchain --json
python -m pgci_preprocess misnamed-data --root D:\lab-task\01_data
```
