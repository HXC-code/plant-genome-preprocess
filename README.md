# Plant Genome Preprocess

植物基因组注释规范化、WGDI 四件套生成、物种内 DIAMOND 比对以及
点图/共线性/Ks 批处理工具。

本分支使用扁平代码布局：不再保留 `preprocess/`、`pipeline/code/`、
`extra_stages/` 和重复的 `skill-packages/` 层级。科学数据目录仍按实验室约定保留：

```text
D:\lab-task\
├── 01_data/
├── 02_processed_data/
├── 03_code/                 # 本仓库
├── 04_wgdi/
├── 05_文献/
└── 06_reports/
```

当前代码版本：**3.5.5**

这是一个结构整理分支，不创建新版本标签。

## 能做什么

- 从总表审计原始下载，补齐缺失或无效的 GFF/CDS/PEP/genome 角色。
- 将注释统一为一基因一代表转录本，并生成 WGDI 四件套。
- 处理 GFF3、GTF、GBFF、gzip/bzip2/xz，以及内容和后缀不一致的文件。
- 排除细胞器，按长度或代表基因数严格过滤序列。
- 记录基因映射、染色体映射、拒绝原因、QC 和输入来源。
- 批量执行物种内 DIAMOND、点图、共线性和可选 Ks。
- 对现有产物做断点续跑和内容完整性检查。

## 代码结构

```text
03_code/
├── src/pgci_preprocess/        # 唯一实现源
├── scripts/
│   ├── preprocess_complete_species.py
│   ├── run_wgd_parallel.py
│   ├── run_homology.sh
│   ├── run_all_pipeline.ps1
│   ├── Run-WgdiProduction.ps1
│   └── optional/               # 可选 BLAST/WGDI 运行器
├── tests/                      # 主测试集
├── docs/                       # 架构、迁移和数据契约
├── tools/                      # 配置生成、过滤和安装工具
├── resources/                  # 物种缩写、例外表和排除清单
├── bin/                        # WGDI 启动器
├── compat/                     # 旧命令名兼容入口
├── references/                 # Agent 按需读取的协议细节
├── SKILL.md                    # Agent 执行入口
├── pyproject.toml
├── QUICKSTART.md
└── README.md
```

`vendor/`、`.wgdi_python`、缓存和实验数据不属于发布内容。

### 为什么没有 `pipeline/`

仓库根目录本身就是程序根。旧结构中的：

```text
preprocess/
pipeline/code/src/
pipeline/code/tools/
pipeline/scripts/
pipeline/extra_stages/
pipeline/skill-packages/
```

现在统一为：

```text
scripts/
src/
tools/
scripts/optional/
SKILL.md + references/
```

详见 [docs/MIGRATION.md](docs/MIGRATION.md)。

## 安装

要求 Python 3.11 或更高版本。

```powershell
cd D:\lab-task\03_code
python -m pip install -e ".[gbff]"
```

检查程序：

```powershell
python -m pgci_preprocess --version
python -m pgci_preprocess toolchain --json
```

普通 GFF/FASTA 处置只依赖标准库。GBFF/GTF 转换需要 Biopython。

## 预处理

默认只审计，不修改文件：

```powershell
python scripts\preprocess_complete_species.py
```

补齐缺失或无效四件套：

```powershell
python scripts\preprocess_complete_species.py --process
```

只处理指定物种：

```powershell
python scripts\preprocess_complete_species.py `
  --species 3168,3170 `
  --status not_public `
  --process
```

强制重做：

```powershell
python scripts\preprocess_complete_species.py --process --rerun-all
```

检查名称或外部工具：

```powershell
python scripts\preprocess_complete_species.py --check-names
python scripts\preprocess_complete_species.py --tool-check
```

输出位于：

```text
02_processed_data/<中文目>_<拉丁目>/<缩写>/
├── <缩写>.pep
├── <缩写>.cds
├── <缩写>.new.gff
├── <缩写>.lens
└── <缩写>.qc.json
```

四个核心文件必须成组使用。

## 预处理规则

### 代表转录本

每个基因只保留一个代表转录本：

1. 蛋白最长；
2. 蛋白等长时 CDS 最长；
3. 再按稳定 transcript ID 和 protein ID 排序。

### 序列过滤

非细胞器序列满足任一条件才进入 WGDI：

- 序列长度严格大于 10,000,000 bp；
- 代表基因数严格大于 500。

两个阈值都是严格大于。需要纯染色体级结果时使用
`--exclude-scaffolds`；注释中的染色体标记优先于名称。

### CDS

- GFF `phase` 会参与首段裁剪。
- 未知 strand 的 CDS 行计数后跳过。
- 默认接受可翻译的 5' 部分模型。
- `--require-complete-cds` 只保留有起始密码子和终止密码子的模型。

### 完整性

- GFF 必须是七列简化格式。
- GFF、CDS、PEP 的基因 ID 必须一致。
- lens 长度和基因数必须与 GFF 一致。
- 同一物种不能混用不同组装版本。

## 物种内 DIAMOND + 点图 + Ks

先看计划：

```powershell
python scripts\run_wgd_parallel.py --dry-run
```

运行点图和 Ks：

```powershell
python scripts\run_wgd_parallel.py `
  --stage all `
  --workers 4 `
  --threads 3
```

只跑部分阶段或物种：

```powershell
python scripts\run_wgd_parallel.py --stage dotplot --orders 豆目_Fabales
python scripts\run_wgd_parallel.py --stage ks --codes Ako,Aai
```

| 阶段 | 内容 | 主要结果 |
| --- | --- | --- |
| `dotplot` | DIAMOND 建库、自比对、`wgdi -d` | `<Abbr>.png` |
| `ks` | `-icl`、分片 `-ks`、合并、`-bi`、过滤、`-kp`、`-pf` | `.ks`、`.bi.csv`、`.bi.tf.csv`、`.kp.png`、`.pf.png` |

交付目录：

```text
04_wgdi/<中文目>_<拉丁目>/<缩写>/
```

工作目录：

```text
06_reports/wgdi_work/self/<中文目>_<拉丁目>/<缩写>/
```

已有合格产物默认跳过，使用 `--force` 才重做。

## 物种间同源与旧工作流

新的主线是 `scripts/preprocess_complete_species.py` 与
`scripts/run_wgd_parallel.py`。历史的多阶段同源/WGDI 总控保留在 `compat/`：

```powershell
bash compat/run_homology.sh
powershell -ExecutionPolicy Bypass -File compat\run_all_pipeline.ps1
```

它们用于兼容既有实验，不作为新功能入口。

## 旧命令兼容

旧编号脚本移动到 `compat/`。它们不再作为推荐入口：

```text
compat/0check_data.sh
compat/1run_blast.sh
compat/1run_diamond.sh
compat/2run_pre_wgdi.sh
compat/3blast_to_wgdi.sh
compat/4run_wgdi_different.sh
compat/5run_wgdi_same.sh
compat/6run_wgdi.sh
```

新代码应调用 `src/pgci_preprocess` 或 `scripts/` 中的稳定入口，不继续添加
`xxx_fix.py`、`patch_*.py` 或新的编号脚本。

## Python CLI

安装后可直接使用：

```powershell
python -m pgci_preprocess init-project --project-root D:\plant_project
python -m pgci_preprocess run --project-root D:\plant_project
python -m pgci_preprocess validate --project-root D:\plant_project
python -m pgci_preprocess toolchain --json
python -m pgci_preprocess misnamed-data --root D:\plant_project\data
```

兼容包装：

```powershell
python scripts\preprocess.py --project-root D:\plant_project
python scripts\validate_dataset.py --project-root D:\plant_project
```

## 测试

```powershell
python -m pytest -q
python -m ruff check src tests scripts tools
python -m mypy src --ignore-missing-imports
python -m compileall -q src tools scripts
```

CI 运行 Python 3.11/3.13，并覆盖 Linux 与 Windows。

## Agent Skill

Agent 使用根目录 [SKILL.md](SKILL.md)。按需加载：

- [references/workflow.md](references/workflow.md)
- [references/wgdi-input-contract.md](references/wgdi-input-contract.md)
- [references/validation-rules.md](references/validation-rules.md)

## 文档

- [QUICKSTART.md](QUICKSTART.md)
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [docs/MIGRATION.md](docs/MIGRATION.md)
- [VALIDATION.md](VALIDATION.md)
- [CHANGELOG.md](CHANGELOG.md)

## 授权

见 [LICENSE](LICENSE) 和 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
