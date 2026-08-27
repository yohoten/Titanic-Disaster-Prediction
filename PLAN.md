# 项目实施计划（PLAN）

本文档规划「泰坦尼克号生存预测」竞赛的完整实施路径，从数据探索到最终提交。每个阶段都可独立验证，完成后在对应 checkbox 打勾。

---

## 阶段 0：环境与数据准备 ✅

- [x] 初始化 Git 仓库，建立目录结构
- [x] 下载 `train.csv` / `test.csv` / `gender_submission.csv`
- [x] 编写主 Notebook 骨架并导入数据
- [x] 补全 `requirements.txt`（numpy / pandas / matplotlib / seaborn / scikit-learn）

---

## 阶段 1：数据探索分析（EDA）✅

**目标**：理解数据结构、缺失分布与各特征和存活率的关系，为特征工程提供依据。

- [x] 查看数据规模、字段类型与基本信息（`train.info()` / `train.describe()`）
- [x] 计算各字段缺失值统计（重点关注 `Age` ~177、`Cabin` ~687、`Embarked` 2 条）
- [x] 观察目标变量分布（`Survived` 的整体存活率）
- [x] 分特征做存活率分析：
  - [x] `Pclass`：舱位等级与存活率的关系
  - [x] `Sex`：性别差异（女性存活率显著更高）
  - [x] `Age`：年龄分布与存活率（儿童 / 成人）
  - [x] `SibSp` / `Parch`：同行亲属数量
  - [x] `Fare`：票价分布
  - [x] `Embarked`：登船港口
- [x] 可视化输出（条形图、直方图、箱线图、相关热力图）

---

## 阶段 2：数据清洗 ✅

- [x] 缺失值处理：
  - [x] `Age`：用分组中位数填充（按 `Pclass` + `Sex`），或基于特征预测填充
  - [x] `Embarked`：用众数（S）填充
  - [x] `Fare`：用中位数填充
  - [x] `Cabin`：缺失比例过高，转为「有无客舱号」的 0/1 特征或直接丢弃
- [x] 类型转换：将 `Sex`、`Embarked` 等类别变量编码

---

## 阶段 3：特征工程 ✅

- [x] 基础类别编码：
  - [x] `Sex` → 0/1
  - [x] `Embarked` → One-Hot 或 Label Encoding
  - [x] `Pclass` → One-Hot
- [x] 从 `Name` 提取：
  - [x] 称谓 `Title`（Mr / Mrs / Miss / Master / 其他）
  - [x] 是否带亲属同行（结合 `SibSp` / `Parch`）
- [x] 组合/衍生特征：
  - [x] `FamilySize` = `SibSp` + `Parch` + 1
  - [x] `IsAlone` = 是否独自出行
  - [x] `Fare` 分箱 / 对数变换
  - [x] `Age` 分箱（儿童 / 青年 / 中年 / 老年）
  - [x] `Cabin` 首字母（甲板区域）作为类别特征
- [x] 特征筛选与标准化（数值特征做 StandardScaler）

---

## 阶段 4：建模与评估 🚧

- [-] 划分训练/验证集（`train_test_split`，分层抽样）
- [-] 建立交叉验证框架（如 `StratifiedKFold`，5 折）
- [-] 训练基准模型：
  - [ ] 逻辑回归（Logistic Regression）
  - [ ] 决策树（Decision Tree）
  - [ ] 随机森林（Random Forest）
  - [ ] 梯度提升（Gradient Boosting / XGBoost）
  - [ ] 支持向量机（SVM）
- [ ] 评估指标：以 Accuracy 为主，同时观察精确率 / 召回率 / AUC / 混淆矩阵
- [ ] 记录各模型验证集准确率并横向对比

---

## 阶段 5：调优与集成

- [ ] 网格搜索 / 随机搜索调参（`GridSearchCV` / `RandomizedSearchCV`）
- [ ] 特征重要性分析，去除低贡献特征
- [ ] 模型集成：
  - [ ] Voting（软投票 / 硬投票）
  - [ ] Stacking / Blending
- [ ] 对比单模型与集成模型的提升幅度

---

## 阶段 6：生成提交文件

- [ ] 用测试集 `test.csv` 做同样的清洗与特征工程
- [ ] 预测 `Survived` 概率并转成 0/1
- [ ] 生成 `submission.csv`（`PassengerId` + `Survived`，418 行）
- [ ] 校验格式（两列、418 行、无多余列）
- [ ] 上传 Kaggle 获取分数

---

## 阶段 7：复盘与优化（迭代）

- [ ] 记录基准分：`gender_submission.csv`（全按性别预测，约 0.76555）
- [ ] 对比每轮改进对应的分数变化
- [ ] 参考竞赛讨论区 / 高分 Notebook，尝试新特征与调参
- [ ] 整理最终结果与经验总结，更新 README 进度

---

## 里程碑预期

| 里程碑 | 说明 | 参考准确率（CV） |
| --- | --- | --- |
| 基准线 | 全按性别预测 / 逻辑回归 | ~0.76 - 0.79 |
| 特征工程后 | 加入称谓、家庭等特征 | ~0.80 - 0.82 |
| 集成调优后 | 集成模型 + 调参 | ~0.82+（可挑战榜单 Top 10%） |

> 以上准确率仅为经验参考，实际结果以本地验证与 Kaggle 评分为准。
