# 自定义数据源 mock 联调示例

这个目录提供一个本地 mock HTTP 数据源,用于验证项目的自定义数据源接入链路。

## 运行 mock 服务

```bash
cd docs/examples/custom-data-source
python mock_server.py
```

服务默认监听:

```text
http://127.0.0.1:3021
```

端点:

| 端点 | 数据 |
| --- | --- |
| `/daily` | 日K |
| `/adj_factor` | 除权因子 |
| `/realtime` | 全市场实时快照 |

## 接入项目

运行 mock 后，另开终端从仓库根目录复制 YAML。下面假定后端使用默认 `data/`，也可复制到隔离环境的 `DATA_DIR/data_sources/`。

```bash
mkdir -p data/data_sources
cp docs/examples/custom-data-source/mock_source.yaml data/data_sources/mock_source.yaml
```

然后在项目里打开:

```text
设置 -> 数据源 -> 重新加载
```

选择 `mock_source` 后，用「试拉测试」分别核对 `daily`、`adj_factor` 和 `realtime`。只有实际切换路由后，模拟响应才会进入工作台同步。使用 Docker 时，YAML 中的主机名应指向容器能访问的 mock 服务。

## 生产源备份: `tdx_local.example.yaml`

同目录下的 `tdx_local.example.yaml` 不是 mock，而是本机正在用的「通达信本地推送」源的副本。上游 v0.5.2 移除了内置 TdxQuant 插件（见 [../../release-v0.5.2.md](../../release-v0.5.2.md)），通达信数据改由这条自定义源承接；`data/data_sources/` 不入版本库，所以在这里留一份可还原的备份。用法:

```bash
mkdir -p data/data_sources
cp docs/examples/custom-data-source/tdx_local.example.yaml data/data_sources/tdx_local.yaml
```

还原后需自行核对两处部署相关项: 四个 `dataset` 的宿主地址（副本里是 Docker 默认网桥的 `172.25.0.1:18082`）与 `PANEL_TOKEN` 是否已注入。

完整说明见 [../../custom-data-source.md](../../custom-data-source.md)。
