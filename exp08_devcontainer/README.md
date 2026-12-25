# EXP08 Dev Container 环境（1 Master + 2 Workers + 开发容器）

本目录提供与实验要求一致的 Spark Standalone 开发容器环境，集群包含 2 个 Worker 节点（`spark-worker-1`、`spark-worker-2`）、1 个 Master（`spark-master`）和 1 个开发容器（Driver 在开发容器中运行）。按实验要求不提交 `.ipynb` 文件。

## 方式一：使用 VS Code Dev Containers（图形界面）

1. 安装并启动 Docker Desktop，安装 VS Code 扩展 **Dev Containers**。
2. 在 VS Code 中通过 `F1` -> `Dev Containers: Open Configuration File...` 或直接打开 `exp08_devcontainer/.devcontainer/devcontainer.json`，选择 **Reopen in Container**（若提示选择配置路径，指向本目录下的 `.devcontainer/devcontainer.json`）。
   - 若 VS Code 默认在仓库根目录找 `.devcontainer`，也可在仓库根目录终端直接执行 `docker compose -f exp08_devcontainer/docker-compose.yml up -d --build`，然后用 VS Code 的 **Dev Containers: Attach to Running Container...** 附加到 `dev` 容器（`exp08_devcontainer-dev-1`）。
3. 进入容器后，把 [`../exp08_spark_check.py`](../exp08_spark_check.py) 的全部代码粘贴进一个 Jupyter Notebook 代码框运行，或在容器终端直接执行：

   ```bash
   python /workspace/exp08_spark_check.py
   ```

4. 本机浏览器打开 <http://localhost:8080/>，在 Spark Master Web UI 的 Workers 列表确认 2 个 `ALIVE` Worker（`spark-worker-1`、`spark-worker-2`）。
5. 用完关闭：在 `exp08_devcontainer` 目录执行 `docker compose down`。

## 方式二：纯命令行 Docker Compose

在本目录（`exp08_devcontainer/`）下执行：

```bash
docker compose up -d --build
docker compose exec dev python /workspace/exp08_spark_check.py
docker compose down
```

运行前如需在课程提供的容器内手动安装依赖：

```bash
pip install pyspark findspark requests
```
