
# Causal Inference Final Project: High Cholesterol & Cardiovascular Disease
课程：因果推断与因果学习 STAT50026.01
学生：金力铖 学号：23307110134

## 项目简介
本项目使用公开心血管临床横断面数据集，完整完成因果推断标准全流程：
1. 数据预处理：异常血压剔除、年龄/BMI变量构造、1%双边缩尾
2. DAG有向无环图构建，基于后门准则筛选最小充分混杂调整集
3. 两种因果估计方法：Logistic回归后门调整、IPW逆概率加权计算ATE
4. 稳健性检验：E-value未观测混杂敏感性分析、四大因果识别假设验证
5. 全套可视化：DAG图、分组患病率柱状图、协变量分布、倾向得分分布图

## 环境依赖
Python 3.9+
LaTeX 编译引擎：XeLaTeX

### Python 依赖
pandas, numpy, matplotlib, networkx, scikit-learn, statsmodels

## 复现流程
### 1. 数据与代码复现图表&回归结果
```bash
# 安装依赖
pip install -r requirements.txt
# 1. 数据清洗
python code/01_data_clean.py
# 2. 描述统计与基础可视化
python code/02_describe_plot.py
# 3. 因果建模 Logistic + IPW + E-value
python code/04_causal_model.py
