# EvoSemantic To do List

> 使用方式：按当前 Sprint 推进；每个任务完成后勾选；每个季度末只看 Go/No-go 节点决定是否进入下一阶段。
> 优先级规则：先保证数据与 gene m                              apping 可复现，再推进 macrogene、prototype、OT、UEIS；任何高 UEIS 结论都必须同时通过 QC-risk 和 bootstrap 稳定性检查。

## 当前主线

- [ ] Q1：数据标准化、protein embedding、macrogene matrix v0、prototype v0、至少一个 baseline。
- [ ] Q2：prototype graph、partial/fused GW-OT、UEIS v0、negative controls、relationship map v0。
- [ ] Q3：系统 benchmark、ablation、参数敏感性、bootstrap、Phase 2 中等距离验证。
- [ ] Q4：远缘物种应用故事、软件封装、论文初稿、GitHub release。

---

# 第一季度：数据管线、protein embedding、macrogene 与 prototype v0

## Sprint 1，W1-W2：基础设施与数据审计

### 项目管理与工程基础

- [ ] 创建 GitHub 仓库，建立 `main`、`dev`、`feature/*` 分支。

- [ ] 建立标准项目目录结构：

    - [ ] `data_raw/`

    - [ ] `data_processed/`

    - [ ] `metadata/`

    - [ ] `protein_embeddings/`

    - [ ] `macrogenes/`

    - [ ] `models/`

    - [ ] `benchmarks/`

    - [ ] `figures/`

    - [ ] `notebooks/`

    - [ ] `evosemantic/`

    
- [ ] 建立统一配置文件系统，例如 `config.yaml`。

- [ ] 配置日志管理系统，例如 `mlflow`、`wandb` 或本地 `.jsonl` logging。

- [ ] 建立 Conda / Mamba 环境文件。

- [ ] 建立 Docker 或 Singularity 基础镜像。


### 数据审计

- [ ] 建立 `dataset_manifest.tsv`。

- 对每个数据集记录以下信息：

    - species

    - taxonomy

    - tissue / brain region

    - developmental stage

    - adult / juvenile / embryo

    - scRNA-seq or snRNA-seq

    - sequencing platform

    - sample / donor number

    - cell number

    - gene ID type

    - annotation source

    - protein FASTA source

    - orthology source

    - license

    - intended usage: benchmark / application / held-out

    
- [ ] 明确 Phase 1 数据集：人、猕猴、小鼠。

- [ ] 明确 Phase 2 数据集：哺乳类、鸟类、爬行类或两栖类。

- [ ] 明确 Phase 3 数据集：包含鱼类或 WGD 相关谱系。

- [ ] 排除脑区、年龄、技术条件极端不匹配的数据，避免第一版 benchmark 被数据偏差主导。


### 数据 QC

- [ ] 统一读取 `.h5ad` / `.rds`。

- [ ] 转换为标准 AnnData 格式。

- [ ] 统一 gene ID。

- [ ] 统一 cell metadata 字段。

- 运行基础 QC：

    - n_genes

    - total_counts

    - mitochondrial percentage

    - ribosomal percentage

    - doublet detection

    
- [ ] 使用 Scrublet 或 DoubletFinder 检测 doublets。

- [ ] 输出每个数据集的 QC summary report。

- [ ] 生成每个数据集的 QC violin plot / scatter plot。


---

## Sprint 2，W3-W4：protein FASTA、gene ID mapping 与 baseline 提前部署

### protein FASTA 审计

- [ ] 下载或整理每个物种的 protein FASTA。

- [ ] 统一 gene ID 与 protein ID 的映射关系。

- [ ] 处理一基因多 isoform 问题：

    - [ ] canonical isoform 优先；

    - [ ] 没有 canonical 时选择 longest isoform；

    - [ ] 记录选择规则。

    
- [ ] 去除异常短蛋白。

- [ ] 标记 fragment protein。

- [ ] 标记重复 protein sequence。

- [ ] 输出 protein FASTA QC report。


### gene mapping 审计

- [ ] 统计表达矩阵基因中能匹配到 protein 的比例。

- [ ] 统计表达矩阵基因中能匹配到 orthogroup 的比例。

- [ ] 统计 expression gene、protein gene、orthogroup gene 的交集和差集。

- [ ] 输出每个物种的 mapping completeness table。

- [ ] 对低覆盖物种进行人工检查。


### protein embedding

- [ ] 编写 ESM-2 / ESMC 批处理脚本。

- [ ] 支持 GPU batch inference。

- [ ] 支持断点续跑。

- [ ] 支持 embedding cache。

- [ ] 输出每个 gene/protein 的 embedding。

- [ ] 记录 embedding model version。

- [ ] 保存为 `.npy` / `.h5` / `.zarr` 格式。


### baseline 提前部署

- [ ] 建立 1:1 ortholog baseline。

- [ ] 建立 1:1 ortholog + PCA/UMAP baseline。

- [ ] 建立 1:1 ortholog + Harmony/scVI/Scanorama baseline。

- [ ] 部署 SATURN 或 CAME 至少一个强 baseline。

- [ ] 确保 baseline 与 EvoSemantic 使用同一批细胞和同一套 metadata。

- [ ] 输出早期 baseline UMAP。

- [ ] 输出早期 species mixing 和 cell-type conservation 指标。


---

## Sprint 3，W5-W6：多证据 gene semantic graph 与 macrogene v0

### gene semantic graph

- [ ] 构建 protein embedding similarity graph。

- [ ] 加入 orthogroup membership。

- [ ] 加入 sequence similarity。

- [ ] 可选加入 synteny 信息。

- [ ] 加入物种内 coexpression network。

- [ ] 归一化不同边权来源。

- [ ] 建立 heterogeneous gene graph。

- [ ] 输出 graph edge table。

- [ ] 输出 graph statistics。


### macrogene 构建

- [ ] 实现图聚类或矩阵分解方法。

- [ ] 支持不同 K 值：

    - [ ] K = 500

    - [ ] K = 1000

    - [ ] K = 2000

    - [ ] K = 4000

    
- [ ] 输出 gene-to-macrogene 权重矩阵。

- [ ] 输出 macrogene expression matrix。

- [ ] 检查每个 macrogene 的物种覆盖度。

- [ ] 检查每个 macrogene 是否被单一物种垄断。

- [ ] 检查每个 macrogene 是否被少数高表达基因垄断。

- [ ] 输出 top contributing genes。

- [ ] 输出 macrogene 功能富集初步结果。


### macrogene 质量评估

- [ ] 检查经典 marker gene 是否能在 macrogene 空间中保留。

- [ ] 比较 1:1 ortholog matrix 与 macrogene matrix 的表达信息保留度。

- [ ] 比较不同 K 值下 major cell class separation。

- [ ] 输出 macrogene QC report。


---

## Sprint 4，W7-W8：MAE/VAE 表征学习骨架

### 模型基础

- [ ] 搭建 PyTorch 数据加载器。

- [ ] 支持 AnnData 输入。

- [ ] 支持 macrogene matrix 输入。

- [ ] 支持物种特异 input layer。

- [ ] 支持共享 latent layer。

- [ ] 支持 decoder 重建。

- [ ] 支持 latent dimension 设置，例如 30 / 50 / 100。


### masked macrogene prediction

- [ ] 实现 random macrogene masking。

- [ ] 测试 mask ratio：

    - [ ] 10%

    - [ ] 30%

    - [ ] 50%

    
- [ ] 实现 reconstruction loss。

- [ ] 实现 masked prediction loss。

- [ ] 检查 loss 是否稳定下降。

- [ ] 输出训练曲线。


### 技术协变量建模

- 记录技术协变量：

    - dataset

    - platform

    - sc/sn

    - sequencing depth

    - donor

    - brain region

    
- [ ] 区分可校正协变量与高度共线协变量。

- [ ] 对与 species 完全共线的协变量不做强制 adversarial removal。

- [ ] 优先实现 conditional covariate modeling。

- [ ] 对 adversarial training 设置为 optional 模块。


---

## Sprint 5，W9-W10：prototype v0 与无监督聚类

### prototype extraction

- [ ] 在 latent space 中进行 Leiden / Louvain 多分辨率聚类。

- [ ] 生成初始 prototype center。

- 记录每个 prototype 的：

    - cell number

    - donor coverage

    - dataset coverage

    - brain region coverage

    - top macrogenes

    - top genes

    
- [ ] 测试不同 prototype resolution。

- [ ] 输出 prototype summary table。


### deep clustering optional

- [ ] 测试 DEC / SCAN-like clustering。

- [ ] 与 Leiden prototype 对比。

- [ ] 不把 deep clustering 作为 Q1 必需项。

- [ ] 若 deep clustering 不稳定，优先使用 Leiden prototype 进入 Q2。


---

## Sprint 6，W11-W12：Q1 里程碑审计

### Q1 Go/No-go 标准

- [ ] 人、猕猴、小鼠数据完成标准化。

- [ ] 每个物种 gene-to-protein mapping 覆盖率达到可接受水平。

- [ ] macrogene matrix 可稳定生成。

- [ ] 至少两个 K 值的 macrogene 结果完成初步比较。

- [ ] major cell class marker 在 macrogene 空间中仍可解释。

- [ ] prototype 不被单一 dataset 或单一 donor 完全主导。

- [ ] 1:1 ortholog baseline 跑通。

- [ ] SATURN 或 CAME 至少一个 baseline 跑通。

- [ ] 完成 Q1 审计报告。


### 若 Q1 未通过

- [ ] 暂停 MAE/VAE 优化。

- [ ] 优先修复 gene mapping 和 macrogene 构建。

- [ ] 暂缓 Phase 2 数据进入模型训练。


---

# 第二季度：offline OT、partial/fused GW-OT、UEIS 与拒识能力

## Sprint 7，W13-W14：prototype graph 与 balanced GW-OT

### prototype graph

- [ ] 构建物种内部 prototype feature matrix。

- [ ] 构建 prototype-prototype distance matrix。

- [ ] 构建 kNN prototype graph。

- [ ] 计算 prototype 内部拓扑距离。

- [ ] 计算 feature distance。

- [ ] 计算 structure distance。

- [ ] 输出 prototype graph object。


### balanced GW-OT

- [ ] 使用 POT 实现 balanced GW-OT。

- [ ] 输入两个物种的 prototype graph。

- [ ] 输出 transfer matrix `Gamma`。

- [ ] 输出 prototype matching table。

- [ ] 输出 maximum transport probability。

- [ ] 输出 matching entropy。

- [ ] 检查保守大类是否具有高匹配概率。


---

## Sprint 8，W15-W16：partial / unbalanced OT

### partial OT

- [ ] 实现 partial mass matching。

- [ ] 允许部分 prototype 不被匹配。

- [ ] 测试不同 transported mass ratio。

- [ ] 输出 unmatched mass。

- [ ] 检查 unmatched prototype 的生物学含义。


### unbalanced OT

- [ ] 实现 marginal relaxation。

- [ ] 测试不同 relaxation penalty。

- [ ] 比较 balanced、partial、unbalanced 三类 OT。

- [ ] 选择默认 OT 设置。


### fused GW-OT

- [ ] 融合 feature cost 与 structure cost。

- [ ] 测试 fused weight：

    - [ ] 0.25

    - [ ] 0.5

    - [ ] 0.75

    
- [ ] 输出 fused GW matching result。

- [ ] 检查 feature-only 和 structure-aware 结果差异。


---

## Sprint 9，W17-W18：UEIS v0 与统计校准

### UEIS v0

- [ ] 定义 UEIS 初始公式。

- UEIS 组成项包括：

    - maximum transport probability

    - transport entropy

    - nearest prototype distance

    - unmatched mass

    - neighborhood support

    - donor/sample robustness

    
- [ ] 输出 cell-level UEIS。

- [ ] 输出 prototype-level UEIS。

- [ ] 不使用固定阈值 0.85。

- [ ] 使用 empirical background 或 top percentile 筛选高 UEIS。


### null distribution

- [ ] 构建 permutation null。

- [ ] 构建 random prototype null。

- [ ] 构建 within-species split null。

- [ ] 构建 deletion null。

- [ ] 输出 UEIS empirical p-value。

- [ ] 输出 FDR-adjusted high UEIS prototypes。


---

## Sprint 10，W19-W20：negative controls 与拒识验证

### deletion controls

- [ ] 人为删除某物种中的 major cell class。

- [ ] 人为删除某物种中的 neuronal subtype。

- [ ] 测试被删除对应状态是否被标记为 unmatched/high UEIS。

- [ ] 测试其他保守细胞是否仍能正常对齐。


### non-match controls

- [ ] 混入不匹配脑区。

- [ ] 混入不同发育阶段数据。

- [ ] 混入非神经组织。

- [ ] 检查模型是否拒绝错误对齐。

- [ ] 输出 over-integration defense report。


### QC-risk controls

- [ ] 标记低细胞数 prototype。

- [ ] 标记低 donor coverage prototype。

- [ ] 标记单一 dataset dominated prototype。

- [ ] 高 UEIS 且 QC-risk 高的 prototype 不直接解释为演化创新。


---

## Sprint 11，W21-W22：relationship map v0

### network construction

- [ ] 构建 prototype-level relationship map。

- [ ] 节点表示 prototype。

- [ ] 边表示 OT matching probability。

- [ ] 节点颜色表示 UEIS。

- [ ] 节点大小表示 cell number 或 donor coverage。

- [ ] 节点形状表示 species 或 taxonomy group。

- [ ] 边粗细表示 matching confidence。

- [ ] 输出 conserved / ambiguous / divergent prototype 分类。


### summary table

- [ ] 输出 conserved prototype table。

- [ ] 输出 ambiguous prototype table。

- [ ] 输出 divergent candidate table。

- 每个 prototype 记录：

    - species

    - predicted cell class

    - top genes

    - top macrogenes

    - best matched prototype

    - max transport probability

    - entropy

    - UEIS

    - QC risk

    - donor coverage

    - region coverage

    

---

## Sprint 12，W23-W24：Q2 代码整理与里程碑审计

### API 初版

- [ ] 封装 `EvoSemantic` 主类。

- [ ] 实现 `.fit_macrogenes()`。

- [ ] 实现 `.extract_prototypes()`。

- [ ] 实现 `.compute_ot()`。

- [ ] 实现 `.compute_ueis()`。

- [ ] 实现 `.plot_relationship_map()`。

- [ ] 实现 `.save()` 和 `.load()`。

- [ ] 保存 checkpoint。

- [ ] 保存所有中间结果。


### Q2 Go/No-go 标准

- [ ] offline OT 跑通。

- [ ] partial/unbalanced OT 跑通。

- [ ] UEIS v0 可计算。

- [ ] deletion control 中被删除对应状态可被识别为 high UEIS。

- [ ] 保守细胞大类不会大面积误判为 high UEIS。

- [ ] relationship map 可解释。

- [ ] 完成 Q2 审计报告。


### 若 Q2 未通过

- [ ] 暂缓远缘物种扩展。

- [ ] 优先修复 OT 和 UEIS。

- [ ] 不进入大规模 WGD application。


---

# 第三季度：benchmark、ablation、参数敏感性与中等距离验证

## Sprint 13，W25-W26：benchmark 环境与指标体系

### benchmark environment

- [ ] 建立统一 benchmark container。

- [ ] 固定输入数据版本。

- [ ] 固定随机种子。

- [ ] 固定评估脚本。

- [ ] 记录所有方法运行时间和内存。

- [ ] 记录失败方法和失败原因。


### benchmark methods

- [ ] 1:1 ortholog + PCA/UMAP。

- [ ] 1:1 ortholog + Harmony/scVI/Scanorama。

- [ ] SATURN。

- [ ] CAME。

- [ ] SAMap。

- [ ] LIGER 或其他可选方法。

- [ ] EvoSemantic。


### benchmark metrics

- [ ] species mixing。

- [ ] batch ASW。

- [ ] iLISI。

- [ ] kBET。

- [ ] cell-type ASW。

- [ ] NMI。

- [ ] ARI。

- [ ] marker conservation。

- [ ] within-species neighborhood preservation。

- [ ] non-match detection AUROC。

- [ ] over-integration control score。

- [ ] UEIS stability。


---

## Sprint 14，W27-W28：Phase 1 近缘物种 benchmark

### 人-猕猴-小鼠 benchmark

- [ ] 在 Phase 1 数据上运行 EvoSemantic。

- [ ] 在 Phase 1 数据上运行所有 baseline。

- [ ] 比较 major cell class conservation。

- [ ] 比较 neuronal subtype conservation。

- [ ] 比较 species mixing。

- [ ] 比较 biological conservation。

- [ ] 比较 over-integration control。

- [ ] 输出 Phase 1 scorecard。


### 结果解释

- [ ] 不要求所有 label transfer 指标超过有监督方法。

- [ ] 重点证明：

    - [ ] 保守细胞大类可稳定对齐；

    - [ ] 不匹配细胞状态不会被强行对齐；

    - [ ] UEIS 能识别 non-match；

    - [ ] macrogene 不降低生物可解释性。

    

---

## Sprint 15，W29-W30：ablation study

### gene feature ablation

- [ ] 1:1 ortholog only。

- [ ] PLM-only macrogene。

- [ ] orthogroup-only macrogene。

- [ ] PLM + orthogroup。

- [ ] PLM + orthogroup + coexpression。

- [ ] 比较不同 gene semantic 方案。


### model ablation

- [ ] no MAE。

- [ ] MAE only。

- [ ] VAE only。

- [ ] MAE/VAE + prototype。

- [ ] cell-level alignment。

- [ ] prototype-level alignment。


### OT ablation

- [ ] balanced GW-OT。

- [ ] partial GW-OT。

- [ ] unbalanced GW-OT。

- [ ] fused balanced GW-OT。

- [ ] fused partial/unbalanced GW-OT。

- [ ] 比较 non-match detection 和 over-integration control。


### UEIS ablation

- [ ] entropy only。

- [ ] nearest distance only。

- [ ] unmatched mass only。

- [ ] full UEIS。

- [ ] 比较 UEIS stability 和 biological interpretability。


---

## Sprint 16，W31-W32：参数敏感性分析

### macrogene sensitivity

- [ ] K = 500。

- [ ] K = 1000。

- [ ] K = 2000。

- [ ] K = 4000。

- [ ] 比较 marker preservation。

- [ ] 比较 cell-type conservation。

- [ ] 比较 UEIS ranking stability。


### prototype sensitivity

- [ ] Leiden resolution sensitivity。

- [ ] prototype number sensitivity。

- [ ] minimum prototype cell number sensitivity。

- [ ] donor coverage threshold sensitivity。


### model sensitivity

- [ ] latent dimension 30 / 50 / 100。

- [ ] mask ratio 10% / 30% / 50%。

- [ ] reconstruction weight。

- [ ] masked prediction weight。

- [ ] optional adversarial weight。


### OT sensitivity

- [ ] transported mass ratio。

- [ ] marginal relaxation penalty。

- [ ] fused GW feature/structure weight。

- [ ] entropy regularization。

- [ ] random seed stability。


---

## Sprint 17，W33-W34：Phase 2 中等距离验证

### 数据输入

- [ ] 选择哺乳类-鸟类-爬行类/两栖类组合。

- [ ] 优先选择脑区尽量可比的数据。

- [ ] 标记 whole brain vs forebrain vs cortex 的不匹配风险。

- [ ] 生成 Phase 2 macrogene matrix。

- [ ] 提取 Phase 2 prototypes。

- [ ] 运行 partial/fused OT。

- [ ] 计算 UEIS。


### 验证目标

- [ ] 保守神经元和胶质细胞是否能稳定对应。

- [ ] 模糊对应是否集中在演化距离较大或脑区不完全对应的细胞状态。

- [ ] 高 UEIS 是否具有样本稳健性。

- [ ] 高 UEIS 是否不是低质量、低细胞数或单一数据集驱动。


---

## Sprint 18，W35-W36：bootstrap、鲁棒性与 Q3 审计

### bootstrap stability

- [ ] 对细胞进行 bootstrap。

- [ ] 对 donor 进行 bootstrap。

- [ ] 对 prototype 进行 bootstrap。

- [ ] 对 macrogene 构建进行 seed sensitivity。

- [ ] 重复运行至少 20-50 次关键实验。

- [ ] 计算 UEIS confidence interval。

- [ ] 计算 prototype matching stability。


### Q3 Go/No-go 标准

- [ ] benchmark scorecard 完成。

- [ ] 至少完成 4 组关键 ablation。

- [ ] 参数敏感性分析完成。

- [ ] UEIS 在 bootstrap 下具有稳定排名。

- [ ] Phase 2 中等距离验证可解释。

- [ ] 明确 Q4 application story。

- [ ] 完成 Q3 审计报告。


### 若 Q3 未通过

- [ ] Q4 不进行全脊椎动物扩展。

- [ ] 聚焦方法学 benchmark 文章。

- [ ] 生物应用降级为初步案例。


---

# 第四季度：远缘物种扩展、应用故事、软件与论文

## Sprint 19，W37-W38：确定主 application story

### application story selection

- 比较三个候选主线：

    - 硬骨鱼 WGD 后 paralog-driven cell-state divergence；

    - 羊膜动物前脑细胞状态保守与分歧；

    - 哺乳动物皮层神经元亚型与非哺乳类前脑对应关系。

    
- [ ] 根据数据质量、UEIS 稳定性、文献支撑和图表潜力选择一个主故事。

- [ ] 明确主故事中的物种集合。

- [ ] 明确主故事中的细胞类型或脑区范围。

- [ ] 明确主故事中的 positive controls 和 negative controls。


### Phase 3 数据准备

- [ ] 准备远缘物种数据。

- [ ] 明确哪些物种进入主分析。

- [ ] 哪些物种作为 supplementary analysis。

- [ ] 哪些物种因数据质量不足排除。

- [ ] 输出 Phase 3 data audit report。


---

## Sprint 20，W39-W40：远缘物种运行与高 UEIS 候选筛选

### large-scale run

- [ ] 生成 Phase 3 macrogene matrix。

- [ ] 提取 Phase 3 prototypes。

- [ ] 运行 partial/fused OT。

- [ ] 计算 UEIS。

- [ ] 构建 relationship map。

- [ ] 输出 high UEIS candidate table。


### high UEIS filtering

- [ ] 不使用固定 UEIS 阈值。

- [ ] 使用 empirical null 或 top percentile。

- [ ] 排除低细胞数 prototype。

- [ ] 排除低 donor coverage prototype。

- [ ] 排除单一 dataset dominated prototype。

- [ ] 排除明显 QC-risk prototype。

- [ ] 保留稳定高分候选。


---

## Sprint 21，W41-W42：生物学机制分析

### marker 与 macrogene 分析

- [ ] 对高 UEIS prototype 进行 marker gene 分析。

- [ ] 提取高贡献 macrogenes。

- [ ] 提取高贡献 protein semantic gene families。

- [ ] 检查是否存在 paralog enrichment。

- [ ] 检查是否存在 WGD/ohnolog 相关信号。

- [ ] 检查是否存在 clade-specific expansion。


### pathway 与 GRN

- [ ] 对候选原型进行 GO / KEGG / Reactome 富集。

- [ ] 构建 coexpression module。

- [ ] 可选构建 GRN。

- [ ] 分析 TF / target module。

- [ ] 分析 paralog subfunctionalization 或 neofunctionalization 候选机制。


### 文献验证

- [ ] 系统检索候选细胞状态是否已有报道。

- [ ] 检查候选 marker 是否与已知脑区、细胞类型或发育程序相关。

- [ ] 明确哪些结果是已知复现，哪些是新假说。

- 使用谨慎表述：

    - candidate divergent state；

    - putative lineage-specific state；

    - candidate paralog-associated cell-state divergence；

    - 不直接写成 proven evolutionary innovation。

    

---

## Sprint 22，W43-W44：软件封装 v1.0

### package structure

- [ ] 整理 Python 包结构。

- [ ] 编写 `pyproject.toml`。

- [ ] 整理依赖版本。

- [ ] 提供 Conda environment。

- [ ] 提供 Docker/Singularity environment。

- [ ] 整理命令行接口。

- [ ] 整理 Python API。


### API

- [ ] `EvoSemantic.fit_macrogenes()`

- [ ] `EvoSemantic.extract_prototypes()`

- [ ] `EvoSemantic.compute_ot()`

- [ ] `EvoSemantic.compute_ueis()`

- [ ] `EvoSemantic.plot_relationship_map()`

- [ ] `EvoSemantic.export_results()`


### reproducibility

- [ ] 固定 random seed。

- [ ] 保存 config。

- [ ] 保存 intermediate files。

- [ ] 保存 model checkpoint。

- [ ] 保存 benchmark results。

- [ ] 保存 figure source data。


---

## Sprint 23，W45-W46：文档、教程与图表

### documentation

- [ ] 完成 README。

- [ ] 完成 installation guide。

- [ ] 完成 quick start。

- [ ] 完成 input data format。

- [ ] 完成 output explanation。

- [ ] 完成 FAQ。

- [ ] 完成 citation 信息。

- [ ] 完成 license。


### notebooks

- [ ] Notebook 1：人-鼠/人-猕猴小型示例。

- [ ] Notebook 2：UEIS 与 relationship map 示例。

- [ ] 可选 Notebook 3：application story 复现。


### figures

- [ ] Figure 1：EvoSemantic 方法架构图。

- [ ] Figure 2：macrogene 构建与质量评估。

- [ ] Figure 3：prototype-level partial/fused OT 与拒识机制。

- [ ] Figure 4：benchmark 与 ablation。

- [ ] Figure 5：negative controls 与 over-integration control。

- [ ] Figure 6：application story。

- [ ] Extended Data：参数敏感性、bootstrap、数据审计、更多物种结果。


---

## Sprint 24，W47-W48：论文初稿与 release

### manuscript

- [ ] 完成 Abstract。

- [ ] 完成 Introduction。

- [ ] 完成 Results：

    - [ ] method overview；

    - [ ] macrogene validation；

    - [ ] benchmark；

    - [ ] ablation；

    - [ ] negative controls；

    - [ ] application story。

    
- [ ] 完成 Discussion。

- [ ] 完成 Methods。

- [ ] 完成 Supplementary Methods。

- [ ] 完成 figure legends。

- [ ] 完成 supplementary tables。

- [ ] 完成 code availability。

- [ ] 完成 data availability。


### release

- [ ] GitHub v1.0 release。

- [ ] release tag。

- [ ] Zenodo DOI，若数据许可允许。

- [ ] 上传 processed demo data。

- [ ] 上传 source data for figures。

- [ ] 整理 issue template。

- [ ] 整理 contribution guide。


### Q4 年终交付

- [ ] EvoSemantic v1.0。

- [ ] 完整 benchmark。

- [ ] 一个主 application story。

- [ ] manuscript draft 或 preprint。

- [ ] 可复现代码和教程。

- [ ] 若时间允许，完成正式投稿。


---

# 五、团队分工建议

## 1. Data Team

负责数据下载、QC、metadata 标准化、gene ID mapping、protein FASTA 审计、dataset manifest。

主要交付：

- [ ] `dataset_manifest.tsv`
- [ ] processed h5ad
- [ ] mapping report
- [ ] QC report

## 2. Gene Semantic Team

负责 protein embedding、orthogroup、coexpression network、gene semantic graph、macrogene matrix。

主要交付：

- [ ] protein embedding cache
- [ ] gene semantic graph
- [ ] gene-to-macrogene matrix
- [ ] macrogene QC report

## 3. Model Team

负责 MAE/VAE、prototype 提取、技术协变量建模、checkpoint、模型训练。

主要交付：

- [ ] latent embedding
- [ ] prototype table
- [ ] prototype marker table
- [ ] model checkpoint

## 4. OT & UEIS Team

负责 prototype graph、partial/fused GW-OT、UEIS、relationship map。

主要交付：

- [ ] transfer matrix
- [ ] conserved/ambiguous/divergent prototype table
- [ ] UEIS score
- [ ] relationship map

## 5. Benchmark Team

负责 baseline 部署、scIB/custom metrics、ablation、参数敏感性、negative controls。

主要交付：

- [ ] benchmark scorecard
- [ ] ablation report
- [ ] sensitivity report
- [ ] over-integration control report

## 6. Biology Team

负责 high UEIS 原型解释、marker、paralog、WGD、pathway、GRN、文献验证。

主要交付：

- [ ] candidate state table
- [ ] paralog/macrogene analysis
- [ ] pathway analysis
- [ ] application story figure

## 7. Software & Writing Team

负责代码封装、README、Notebook、图表、论文。

主要交付：

- [ ] Python package
- [ ] tutorials
- [ ] figures
- [ ] manuscript

---

# 六、关键 Go/No-go 节点

## M3 节点

必须完成：

- [ ] Phase 1 数据标准化；

- [ ] protein embedding；

- [ ] macrogene matrix v0；

- [ ] prototype v0；

- [ ] 至少一个 baseline 跑通；

- [ ] major cell class 在 macrogene 空间中可解释。


未通过则暂停 OT 扩展，优先修复 gene semantic 与数据标准化。

---

## M6 节点

必须完成：

- [ ] offline partial/fused OT；

- [ ] UEIS v0；

- [ ] deletion negative control；

- [ ] conserved/ambiguous/divergent prototype 分类；

- [ ] relationship map v0。


未通过则不进入大规模远缘物种，优先修复 OT 和 UEIS。

---

## M9 节点

必须完成：

- [ ] 系统 benchmark；

- [ ] ablation；

- [ ] 参数敏感性；

- [ ] bootstrap stability；

- [ ] Phase 2 中等距离验证；

- [ ] 明确 Q4 主 application story。


未通过则 Q4 聚焦方法学论文，不做全脊椎动物大规模扩展。

---

## M12 节点

必须完成：

- [ ] EvoSemantic v1.0；

- [ ] benchmark figures；

- [ ] method figures；

- [ ] application story；

- [ ] manuscript draft；

- [ ] GitHub release。


冲刺完成：

- [ ] preprint；

- [ ] Zenodo；

- [ ] 正式投稿。