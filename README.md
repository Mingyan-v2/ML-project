# ML\-Sweetpd Model \(Molecular Sweetness logSw Prediction Model\)

# 分子甜度 logSw 机器学习预测模型

## Project Introduction

This project constructs a molecular sweetness prediction model based on molecular SMILES structures\. It firstly calculates **9 conventional molecular descriptors** via RDKit, and additionally introduces three newly\-reported academic features to obtain a total of **12 molecular descriptors**\. Machine learning regression algorithms are applied to predict the molecular sweetness/solubility index **logSw**\. The workflow realizes full\-process data preprocessing, model comparison, result visualization and model interpretability analysis\.

Experimental results show that descriptor\-based models outperform fingerprint\-based models in sweetness prediction\. Supplementing three advanced features does not significantly improve model performance\. Overall, the regression model can effectively predict molecular sweetness properties\.

## 项目简介

本项目基于分子 SMILES 结构构建分子甜度预测模型，首先利用 RDKit 计算 **9 个常规分子描述符**，并额外引入近年学术界推荐的3个特征，共计 **12 维分子描述符**。通过机器学习回归算法对分子甜度/溶解度指标 **logSw** 进行预测，实现完整的数据预处理、模型对比、结果可视化与模型可解释性分析。

实验结果表明：基于分子描述符的模型预测效果优于分子指纹模型；新增三个前沿特征后模型预测性能无明显提升；总体而言，回归模型能够较好地实现分子甜度的有效预测。

## Data Source

The dataset **SweetpredDB** is publicly available from the paper: *Machine learning models to predict sweetness of molecules*, Computers in Biology and Medicine, 2023\. Open\-source dataset repository:[https://github\.com/cosylabiiit/SweetpredDB](https://github.com/cosylabiiit/SweetpredDB)\. All data used in this project are imported from public open resources for academic research\.

## 数据来源

本项目所用数据集源自公开学术论文《Machine learning models to predict sweetness of molecules》（Computers in Biology and Medicine, 2023），开源数据集仓库：[https://github\.com/cosylabiiit/SweetpredDB](https://github.com/cosylabiiit/SweetpredDB)。项目所有数据均从公开开源资源外部导入，仅用于学术研究。

## Environment Dependencies

This project is developed based on Python 3\.8\+, supporting cheminformatics calculation and machine learning regression analysis\.

```Plain Text
pandas, numpy, matplotlib, seaborn
scikit-learn, scipy, joblib
rdkit, shap, lazypredict
```

## 运行环境

本项目基于 Python 3\.8 及以上版本开发，支持化学信息学计算与机器学习回归分析。

```Plain Text
数据分析：pandas, numpy, scipy
数据可视化：matplotlib, seaborn
机器学习：scikit-learn, lazypredict
分子计算：rdkit
模型可解释性：shap
模型保存：joblib
```

## Main Functions

- Automated calculation of 12 molecular descriptors \(9 basic \+ 3 enhanced academic features\)

- Data cleaning and preprocessing \(invalid SMILES elimination and missing value filling\)

- Batch automatic comparison of mainstream machine learning regression models

- Independent modeling based on Morgan molecular fingerprint

- Model evaluation with R² and RMSE, learning curve analysis

- T\-SNE dimensionality reduction visualization for descriptors and fingerprints

- SHAP feature importance and model interpretability analysis

- Normality test of logSw dataset distribution

- Automatic saving of optimal model and preprocessing information

## 主要功能

- 自动计算12维分子描述符（9个基础特征\+3个前沿增强特征）

- 数据清洗与预处理（剔除无效SMILES、缺失值填充）

- 主流机器学习回归模型全自动批量对比筛选

- 基于Morgan分子指纹的独立建模训练

- R²、RMSE模型性能评估与学习曲线分析

- 分子描述符与分子指纹双体系T\-SNE降维可视化

- SHAP特征重要性与模型可解释性分析

- logSw数据集正态性检验分析

- 最优模型与预处理信息自动保存

## Molecular Descriptors

**Basic Descriptors:** MW, logP, NumHDonors, NumHAcceptors, TPSA, RotatableBonds, NumAromaticRings, NumStereocenters, HallKierAlpha

**Enhanced Academic Descriptors:** FractionCSP3, TPSA\_Efficiency, Halogen\_Count

## 分子特征

**基础特征：**分子量、脂水分配系数、氢键供体数量、氢键受体数量、拓扑极性表面积、可旋转键数量、芳香环数量、立体中心数量、Hall\-Kier分子形状指数

**新增研究特征：**脂肪族碳比例、比表面积效率、卤素原子数量

## Model Introduction

This project adopts dual modeling strategies: molecular descriptor modeling and Morgan fingerprint modeling\. LazyRegressor is used for batch screening of mainstream regression algorithms, and RandomForestRegressor is selected as the optimal model for molecular sweetness prediction\.

## 模型说明

本项目采用双建模策略：分子描述符建模 \+ 分子指纹建模。通过LazyRegressor批量筛选主流回归算法，最终选用随机森林回归模型作为最优模型完成分子甜度预测任务。

## Model Evaluation Metrics

- **R² \(Coefficient of Determination\)**: Evaluate model fitting degree, the closer to 1, the better the fitting effect\.

- **RMSE \(Root Mean Square Error\)**: Evaluate model prediction error, the smaller the value, the higher the prediction accuracy\.

## 模型评价指标

- **决定系数 R²**：衡量模型拟合程度，越接近1拟合效果越优

- **均方根误差 RMSE**：衡量模型预测误差，数值越小预测精度越高

## Usage

1\. Place the cleaned dataset `SweetpredDB_cleaned.csv` in the project root directory\.

2\. Run the Jupyter Notebook code cell by cell\.

3\. Automatically complete feature calculation, model training, visualization and model saving\.

## 使用方法

1\. 将清洗后的数据集 `SweetpredDB_cleaned.csv` 放置项目根目录；

2\. 逐单元格运行Jupyter Notebook代码；

3\. 程序自动完成特征计算、模型训练、可视化绘图与模型保存。

## Output Results

All experimental results are automatically saved in the project root directory:

- `logSw_distribution_Hist_KDE.png` – Histogram \+ KDE distribution of logSw

- `tsne_descriptors_vs_fingerprint.png` – T\-SNE visualization comparison

- `gbr_model.pkl` – Saved optimal training model

- `preprocessing_info.pkl` – Saved data preprocessing configuration

## 输出内容

所有实验结果自动保存至项目根目录：

- `logSw_distribution_Hist_KDE.png` – logSw数据直方图与核密度分布图

- `tsne_descriptors_vs_fingerprint.png` – 分子描述符与指纹T\-SNE降维对比图

- `gbr_model.pkl` – 训练完成的最优模型文件

- `preprocessing_info.pkl` – 数据预处理配置保存文件

## Project Structure

```Plain Text
./
├── SweetpredDB_cleaned.csv   # Cleaned molecular sweetness dataset
├── ML-Sweetpd.ipynb                # Full modeling code
├── README.md                 # Project introduction
├── *.png                     # Visualization result figures
└── *.pkl                     # Model and preprocessing files
```

## 项目结构

```Plain Text
./
├── SweetpredDB_cleaned.csv   # 清洗后的分子甜度数据集
├── ML-Sweetpd.ipynb                # 完整建模代码
├── README.md                 # 项目说明文档
├── 各类.png 可视化图片        # 所有实验结果图
└── 各类.pkl 模型文件          # 模型与预处理配置文件
```

## License

This project is for academic research only\. All datasets are imported from public open\-source resources and are only used for learning and scientific research\.

## 声明

本项目仅供学术科研学习使用。所有数据均来源于公开开源资源，仅用于学习与科研，禁止商用。

