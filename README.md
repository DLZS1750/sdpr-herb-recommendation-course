# 中药处方推荐：SDPR课程适配

本项目将 SDPR 的图表示与集合对齐方法适配到课程的症状集合到药物集合推荐任务。模型以课程训练处方构建症状—药物、症状共现和药物共现关系，按逐病例 F1@5 评价。包含 ID 版本和固定名称语义特征的对照版本。

## 数据准备

依照课程要求取得数据，放在 `data/course/`：`train_interactions.csv`、`user_features.csv`、`items.csv`、`symptoms.csv`、`test.csv`。语义对照还需要课程提供的 `features/symptom_bge.npz` 和 `features/herb_bge.npz`。本仓库不包含课程数据或平台预测文件。

## 环境和运行

实验使用 Python 3.8.20、PyTorch 1.8.1+cu111、NumPy 1.19.2、SciPy 1.8.0、scikit-learn 0.23.1。建议建立独立环境，按对应平台安装 PyTorch 和 `requirements.txt`。

在项目根目录执行：

```bash
python experiments/sdpr_course/run.py --data data/course --output outputs/sdpr_id_seed20261214 --device cuda:0 --stage1 120 --stage2 80 --patience 25 --seed 20261214 --split-seed 20261220
```

增加 `--semantic` 运行语义变体；增加 `--hard-neg` 运行困难负例变体。验证集选择阶段和轮数，运行完成后记录本地测试；文件保存在指定输出目录。不要将输出目录设置为已有目录。

全量重训和输出预测（先完成上述开发实验）：

```bash
python experiments/sdpr_course/run.py --data data/course --output outputs/refit --device cuda:0 --seed 20261214 --refit-from outputs/sdpr_id_seed20261214
```

## 实验结果

在训练/验证/本地测试 18,908/4,052/4,052 的固定划分下，ID 版三种子 F1@5 均值分别为 0.22553、0.22510；名称语义版为 0.22201、0.22136。训练集症状条件统计为 0.23608、0.23228。实验设置和来源见课程报告。

## 来源

图编码与集合学习实现基于 Yue 等人的 [SDPR 论文](https://doi.org/10.1109/JBHI.2025.3525507)及[作者代码](https://github.com/ywjawmw/SDPR)，代码快照为 `a778503f6e809e525650238cd1f79c0bf04bf342`。本项目改动包括课程数据适配、训练集构图、逐病例评价、名称语义对照和预测接口。请参照原仓库条款处理第三方代码。
