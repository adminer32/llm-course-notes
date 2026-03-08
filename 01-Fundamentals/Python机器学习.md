# 1.2 Python 机器学习

> Python 是机器学习首选语言

---

## 🐍 Python 基础

### 必须掌握

| 主题 | 描述 |
|------|------|
| 语法 | 变量、数据类型、控制流 |
| 函数 | def、参数、返回值 |
| 面向对象 | 类、继承、封装 |
| 错误处理 | try/except |

---

## 📊 数据科学库

### NumPy - 数值计算

```python
import numpy as np

# 创建数组
arr = np.array([1, 2, 3])

# 矩阵运算
matrix = np.array([[1, 2], [3, 4]])
result = np.dot(matrix, matrix.T)

# 数学函数
np.sin(arr), np.exp(arr), np.log(arr)
```

### Pandas - 数据处理

```python
import pandas as pd

# 读取数据
df = pd.read_csv('data.csv')

# 数据选择
df['column']          # 列
df.iloc[0:10]        # 行
df[df['age'] > 30]   # 条件筛选

# 统计
df.describe()
df.mean(), df.sum()
```

### Matplotlib/Seaborn - 可视化

```python
import matplotlib.pyplot as plt
import seaborn as sns

plt.plot(x, y)
sns.histplot(data)
```

---

## 🔧 数据预处理

| 步骤 | 描述 |
|------|------|
| 特征缩放 | 归一化、标准化 |
| 缺失值处理 | 删除、填充 |
| 异常值检测 | IQR、Z-score |
| 编码 | One-hot、Label |
| 数据集划分 | 训练/验证/测试 |

---

## 🤖 机器学习库

### Scikit-learn

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.ensemble import RandomForestClassifier

# 划分数据
X_train, X_test, y_train, y_test = train_test_split(X, y)

# 训练模型
model = LinearRegression()
model.fit(X_train, y_train)

# 预测
predictions = model.predict(X_test)
```

### 常用算法

| 算法 | 类型 | 用途 |
|------|------|------|
| Linear Regression | 回归 | 预测连续值 |
| Logistic Regression | 分类 | 二分类 |
| Decision Tree | 分类/回归 | 规则学习 |
| Random Forest | 分类/回归 | 集成学习 |
| K-NN | 分类 | 最近邻 |
| K-means | 聚类 | 无监督分组 |
| PCA | 降维 | 特征压缩 |

---

## 📚 推荐资源

- [Real Python](https://realpython.com/) - 全面教程
- [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/) - 免费电子书
- [freeCodeCamp - Learn Python](https://www.youtube.com/watch?v=rfscVS0vtbw) - 视频教程
