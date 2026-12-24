# data-analysis-class

《数据分析》课程作业仓库

- 学号：20234080121
- 姓名：曾凯锋
- GitHub：[@ZarKF](https://github.com/ZarKF)

## 作业列表

| 编号 | 内容 | 文件 |
| --- | --- | --- |
| HW01 | Data Types, Functions and Conditionals | [20234080121_曾凯锋_hw01.ipynb](20234080121_曾凯锋_hw01.ipynb) |
| EXP01 | Python基础与数据处理入门 | [20234080121_曾凯锋_exp01.ipynb](20234080121_曾凯锋_exp01.ipynb) |
| HW03 | NumPy、Matplotlib 与 pandas | [20234080121_曾凯锋_hw03.ipynb](20234080121_曾凯锋_hw03.ipynb) |
| EXP03 | 正则表达式与网络结构化数据 | [20234080121_曾凯锋_exp03.ipynb](20234080121_曾凯锋_exp03.ipynb) |
| HW04 | 正则表达式与结构化网页数据 | [20234080121_曾凯锋_hw04.ipynb](20234080121_曾凯锋_hw04.ipynb) |
| HW05 | UNIX/Linux 命令与文件处理 | [20234080121_曾凯锋_hw05.ipynb](20234080121_曾凯锋_hw05.ipynb) |
| HW06 | SQL / sqlite3（Chinook 数据库） | [20234080121_曾凯锋_hw06.ipynb](20234080121_曾凯锋_hw06.ipynb) |
| EXP06 | Numba CUDA 图像卷积性能比较 | [20234080121_曾凯锋_exp06.ipynb](20234080121_曾凯锋_exp06.ipynb) |
| HW07 | 图数据库：Northwind 从 RDBMS 迁移到 Neo4j 与 Cypher 查询 | [20234080121_曾凯锋_hw07.ipynb](20234080121_曾凯锋_hw07.ipynb) |
| EXP07 | PyTorch CUDA 与 TensorBoard 观察 FashionMNIST 训练（按要求不提交 ipynb） | [exp07_fashionmnist.py](exp07_fashionmnist.py) |

数据文件（HW03 提交附件）：[Iris.csv](Iris.csv) / [iris_corrected.csv](iris_corrected.csv)

数据文件（HW06 提交附件）：[Chinook_Sqlite.sqlite](Chinook_Sqlite.sqlite)（笔记本中以相对路径引用）

## HW07 说明（Northwind + Neo4j）

- Notebook：[20234080121_曾凯锋_hw07.ipynb](20234080121_曾凯锋_hw07.ipynb)
- 原始数据：`data_hw07/` 下的 6 个 CSV（`products`、`categories`、`suppliers`、`customers`、`orders`、`order-details`）。Notebook 运行时会自动清洗生成 `data_hw07/cleaned/` 下带标准引号、缺失值为空的 CSV。
- **数据清洗说明**：原始 `orders.csv` 有 176 行地址含未加引号的逗号、`suppliers.csv` 有 9 行公司名/地址含逗号，直接 `LOAD CSV` 会错列；Notebook 先按字段位置/联系人头衔锚点还原并用标准 CSV 格式重新输出，再将 `NULL` 转为空值，最后用 `LOAD CSV` 导入并建模。
- 连接配置（环境变量）：`NEO4J_URI`（默认 `bolt://localhost:7687`）、`NEO4J_USER`（默认 `neo4j`）、`NEO4J_PASSWORD`（默认 `password123`，改成自己的密码即可）、`NEO4J_IMPORT_DIR`（可选，Neo4j `import` 目录绝对路径）。本地运行时 Notebook 会优先尝试绝对 `file:///` URI，受限时自动从 `SHOW SETTINGS` 读取 `server.directories.import` 并复制清洗后的 CSV。
- 图模型：
  - 节点：`Product`(77)、`Category`(8)、`Supplier`(29)、`Customer`(91)、`Order`(830)
  - 关系：`Product -[:PART_OF]-> Category`(77)、`Supplier -[:SUPPLIES]-> Product`(77)、`Customer -[:PURCHASED]-> Order`(830)、`Order -[:ORDERS {quantity, unitPrice, discount}]-> Product`(2155)
  - 索引：`productID`、`categoryID`、`supplierID`、`customerID`、`orderID` 共 5 个属性索引
- 验证结果：已在真实 Neo4j 2025.10.1 上完整执行 Notebook，9 组测试（节点/关系数量与方向、索引在线状态与数据类型、5 道查询与独立 CSV 基准对照）全部通过，Notebook 内已保存输出和图表。

## EXP07 说明（现场 GPU 检查）

按要求 **不提交 `.ipynb` 文件**；完整单单元代码保存在 [exp07_fashionmnist.py](exp07_fashionmnist.py)，与实验 PDF 中的代码一致。

现场操作步骤：
1. 在支持 CUDA 的 PyTorch / torchvision / tensorboard 环境（本机使用 `exp01` conda 环境，PyTorch `2.5.1+cu121`）中打开 Jupyter Notebook。
2. 将 `exp07_fashionmnist.py` 中的代码整段粘贴进一个代码框运行（首次在干净环境运行会自动下载 FashionMNIST；若官方 HTTPS 超时，可从 `http://fashion-mnist.s3-website.eu-central-1.amazonaws.com/` 下载 4 个 `.gz` 解压到 `data/FashionMNIST/raw/`）。
3. 另开终端在项目根目录运行 `tensorboard --logdir runs`，浏览器打开 `http://localhost:6006/#scalars`（建议 Smoothing 设为 0），核对 `Loss/train` 和 `Accuracy/test` 曲线。
4. 本仓库已附真实运行生成的 TensorBoard 日志 `runs/exp07_20261224_143426/` 和运行输出 `exp07_run_output.txt`，老师现场也可直接用 `tensorboard --logdir runs` 查看这组曲线。

本机 RTX 4050 Laptop GPU（PyTorch CUDA 12.1）真实运行结果：

| Epoch | train loss | test accuracy |
| --- | --- | --- |
| 1 | 0.6761 | 82.45% |
| 2 | 0.4571 | 83.62% |
| 3 | 0.4169 | 84.25% |
| 4 | 0.3915 | 85.08% |
| 5 | 0.3702 | 85.95% |

![EXP07 TensorBoard 曲线](exp07_tensorboard.png)
