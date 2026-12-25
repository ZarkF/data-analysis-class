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
| EXP08 | PySpark 集群节点检查（按要求不提交 ipynb） | [exp08_spark_check.py](exp08_spark_check.py) |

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

## EXP08 说明（PySpark 集群节点检查）

按要求 **不提交 `.ipynb` 文件**。现场检查代码完整保存在 [exp08_spark_check.py](exp08_spark_check.py)，与实验 PDF 中唯一的 Python 代码框内容完全一致：连接 `spark://spark-master:7077`，轮询 `/executors` 接口等待 2 个 Executor 注册，展示 2 个 Executor 和 1 个 Driver 信息，并通过两条 `assert` 校验数量后 `spark.stop()`。

现场运行步骤（课程提供的 Dev Container）：
1. 进入开发容器，确认 Python 环境已安装 `pyspark`、`findspark`、`requests`（未安装则执行 `pip install pyspark findspark requests`）。
2. 打开 Jupyter，新建一个代码框，将 `exp08_spark_check.py` 的全部内容粘贴进去运行；也可在容器终端直接执行 `python exp08_spark_check.py`。
3. 预期输出：2 个非 Driver 的 Executor（本次实测 Host 分别为 `spark-worker-2:...`、`spark-worker-1:...`，各 2 核）和 1 个 Driver（`localhost:...`），`Number of executors (不含 Driver): 2`、`Executor/Driver 记录总数: 3`，两条断言无报错退出。
4. 若本机已转发 8080 端口，浏览器打开 <http://localhost:8080/>，在 Spark Master Web UI 的 Workers 列表核对 2 个 `ALIVE` 的 Worker 节点。

本仓库另附一套可直接复现的 Dev Container 配置（`apache/spark:3.5.3`：1 个 `spark-master` + 2 个 Worker `spark-worker-1`/`spark-worker-2` + 预装 `pyspark`、`findspark`、`requests` 的 `dev` 开发容器），使用说明见 [exp08_devcontainer/README.md](exp08_devcontainer/README.md)。

### 本次真实运行验证记录

由于本机 Windows 无 Docker/WSL 权限，本次在本机直接用 Apache Spark 3.5.10 的 Standalone Master/Worker 启动类真实启动了 **1 个 Master 进程（`spark-master:7077`）+ 2 个独立 Worker JVM 进程（`spark-worker-1`、`spark-worker-2`）**，并在 Driver 进程中**原样执行** `exp08_spark_check.py`（未修改代码），运行退出码为 `0`，两条断言全部通过。完整标准输出见 [exp08_run_output.txt](exp08_run_output.txt)。

核心输出：

```text
[等待中] 已注册 Executor 数: 2 / 期望: 2

Cluster Information:
- Number of executors (不含 Driver): 2
- Executor/Driver 记录总数: 3

Executor 0:
- ID: 1
- Host: spark-worker-2:56485
- Active: True
- Memory Used: 0 / 455501414
- Cores: 2

Executor 1:
- ID: 0
- Host: spark-worker-1:56486
- Active: True
- Memory Used: 0 / 455501414
- Cores: 2

Driver:
- Host: localhost:52741
- Cores: 0
```

Spark Master Web UI（<http://localhost:8080/>）截图：Workers 列表中 `spark-worker-1:7078`、`spark-worker-2:7079` 两个节点均为 `ALIVE`，`CheckWorkerCount` 应用正在运行（Cores 4 Total, 4 Used）：

![EXP08 Spark Master Web UI（运行中，2 个 Worker ALIVE）](exp08_master_ui.png)

`spark.stop()` 后的完成态（`FINISHED`）：![EXP08 完成态](exp08_master_ui_finished.png)
