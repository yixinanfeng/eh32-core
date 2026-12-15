# EH32 Core

ESP32-S3 N16R8 桌宠固件，基于 ESP-IDF 5.4.x 和 FreeRTOS。Step 2.5 包含 Hermes 串口调度、表情快照、本地待机降级和可选 16 MiB 分区。

从 [EH32 渲染项目 dd970d4](https://github.com/yixinanfeng/eh32-layered-pet/tree/dd970d41a2d96daf05808c770ff91648ef6cf566) 提取构建与测试所需文件，合入 Step 0–2 和 Step 2.5。原始美术与资产生成工具见渲染项目。

- [核心调度](main/core.c) · [接口](main/core.h) · [状态和转场](main/hermes.h)
- [构建、交叉评审及验证结果](docs/core-review.md)
- [Hermes 串口接入](integrations/hermes/README.md)

## 快速验证

```sh
make test
make test-core-platform
python3 integrations/hermes/test_pet.py
```

使用已激活的 ESP-IDF v5.4.5 环境，在仓库根目录执行以下命令生成三组构建。Core 与 Hermes 同时启用的产物位于 `build-step25-matrix/core`。

```sh
sh tools/core/build-matrix.sh build-step25-matrix
```

默认配置运行无屏测速。连接实体屏前需适配 [main/board.c](main/board.c)。新分区的 otadata 与旧 factory 镜像起点重叠，迁移前请核对原设备布局与恢复方案。
