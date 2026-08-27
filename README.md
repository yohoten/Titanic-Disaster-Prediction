# Titanic - Machine Learning from Disaster

使用机器学习预测泰坦尼克号沉船事故中乘客是否存活（Kaggle 经典入门竞赛）。

> 这是 Kaggle 上历史最悠久、最适合新手入门的二分类竞赛。目标是根据乘客的姓名、年龄、性别、舱位等级等信息，预测每位乘客是否在 1912 年 4 月 15 日的沉船事故中幸存。

---

## 项目背景

1912 年 4 月 15 日，号称「永不沉没」的 RMS 泰坦尼克号在处女航中撞上冰山沉没。船上 2224 名乘客与船员中，有 1502 人不幸遇难。虽然幸存与否存在一定的运气成分，但数据显示某些人群的存活率明显更高（例如女性、儿童、头等舱乘客）。

本竞赛要求构建一个预测模型，回答这样一个问题：**「什么样的人更有可能存活？」**

| 项目信息 | 说明 |
| --- | --- |
| 竞赛类型 | Getting Started（入门赛，滚动排行榜） |
| 任务类型 | 二分类（Tabular） |
| 评估指标 | Accuracy（预测正确率） |
| 数据规模 | 训练集 891 条，测试集 418 条 |
| 提交格式 | `PassengerId, Survived` 两列，418 行 + 表头 |
| 竞赛链接 | <https://www.kaggle.com/c/titanic> |

---

## 目录结构

```
Titanic - Machine Learning from Disaster/
├── data/
│   ├── train.csv              # 训练集（含 Survived 标签，891 条）
│   ├── test.csv               # 测试集（无标签，418 条）
│   └── gender_submission.csv  # 示例提交文件（基准：全部按性别预测）
├── sorce/                     # 源码目录（预留，待补充脚本）
├── titanic-machine-learning-from-disaster.ipynb   # 主分析/建模 Notebook
├── OverView.md                # Kaggle 竞赛原始说明（描述/评估/FAQ）
├── PLAN.md                    # 项目实施计划
└── README.md                  # 本文件
```

---

## 数据字典

### 训练集 `train.csv` 字段

| 字段 | 类型 | 说明 | 缺失情况（训练集） |
| --- | --- | --- | --- |
| `PassengerId` | int | 乘客编号 | 无 |
| `Survived` | int | **目标变量**：0 = 遇难，1 = 幸存 | 无 |
| `Pclass` | int | 舱位等级：1 / 2 / 3（一等/二等/三等舱） | 无 |
| `Name` | str | 姓名（可提取称谓、家族等特征） | 无 |
| `Sex` | str | 性别：male / female | 无 |
| `Age` | float | 年龄 | 约 177 条 |
| `SibSp` | int | 同行的兄弟姐妹 / 配偶数量 | 无 |
| `Parch` | int | 同行的父母 / 子女数量 | 无 |
| `Ticket` | str | 船票号 | 无 |
| `Fare` | float | 票价 | 少量 |
| `Cabin` | str | 客舱号（缺失严重） | 约 687 条 |
| `Embarked` | str | 登船港口：C = 瑟堡，Q = 皇后镇，S = 南安普顿 | 2 条 |

> 测试集 `test.csv` 结构与训练集相同，但**不含** `Survived` 列。

---

## 环境准备

```bash
# 1. 克隆仓库
git clone <repo-url> && cd Titanic-Machine-Learning-from-Disaster

# 2. 创建虚拟环境（推荐）
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

# 3. 安装依赖
pip install -r requirements.txt
```

> 如需在 Kaggle Notebook 环境运行，数据路径需改为 `/kaggle/input/titanic/`（Notebook 中已预留注释）。

---

## 快速开始

1. 打开主 Notebook：

   ```bash
   jupyter notebook titanic-machine-learning-from-disaster.ipynb
   ```

2. 按顺序执行各 cell，完成「数据探索 → 特征工程 → 建模 → 预测」流程。
3. 最终生成 `submission.csv`（含 `PassengerId` 与 `Survived` 两列），上传至 [Kaggle 提交页](https://www.kaggle.com/c/titanic/submit) 获取 Accuracy 分数。

---

## 当前进度

- [x] 阶段 0：项目初始化、数据下载
- [x] 阶段 1：数据探索分析（EDA）
- [x] 阶段 2：数据清洗
- [x] 阶段 3：特征工程
- [-] 阶段 4：模型训练与评估（进行中）
- [ ] 阶段 5：调优与集成
- [ ] 阶段 6：生成提交文件并提交

> 详细的分步计划见 [PLAN.md](./PLAN.md)。

---

## 评估指标与提交格式

- **指标**：Accuracy = 正确预测的乘客占比。
- **提交文件**：CSV，418 行 + 1 行表头，仅含两列：

  ```csv
  PassengerId,Survived
  892,0
  893,1
  894,0
  ```

---

## 参考资源

- [Alexis Cook's Titanic Tutorial](https://www.kaggle.com/alexisbcook/titanic-tutorial)
- [Starter Notebook（TensorFlow Decision Forests）](https://www.kaggle.com/code/gusthema/titanic-competition-w-tensorflow-decision-forests)
- [竞赛讨论区](https://www.kaggle.com/c/titanic/discussion)
- [Kaggle 竞赛数据页](https://www.kaggle.com/c/titanic/data)

## 引用

> Will Cukierski. Titanic - Machine Learning from Disaster. <https://kaggle.com/competitions/titanic>, 2012. Kaggle.
