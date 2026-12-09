# 小智 ESP32 Server 全模块 —— Unraid 模板方式部署指南

> 适用项目：`xinnan-tech/xiaozhi-esp32-server`（全模块：Server + 智控台 + MySQL + Redis）
> 部署环境：Unraid（x86），通过自定义 Docker 模板安装，不依赖 docker-compose
> 整理日期：2026-12-10

---

## 一、方案概述

### 1.1 为什么用模板方式

Unraid 的 Docker 管理基于「模板（XML）」，原生不支持 `docker-compose.yml`。官方提供的 `docker-compose_all.yml` 定义了 4 个服务，需要拆成 4 个 Unraid 自定义模板，放到 `/boot/config/plugins/dockerMan/templates-user/` 后在 Docker 页面添加。

### 1.2 为什么选 Host 网络（关键决策）

| 方案 | 容器互访方式 | 优点 | 缺点 |
|------|-------------|------|------|
| **Host（推荐）** | 全部用 `127.0.0.1:端口` | 配置简单，无容器名解析问题 | 端口直接占用宿主机，需注意冲突 |
| Bridge（默认） | 容器名互访 | 端口隔离 | Unraid 默认 bridge 无内嵌 DNS，容器名解析失败，需额外建自定义网络 |

官方 compose 把 4 个容器放进同一个自定义网络，靠容器名互访（如 `xiaozhi-esp32-server-web:8002`）。Unraid 默认 bridge 不具备该能力，照搬会连不上。因此本方案统一用 **host 网络**，互访地址全部写 `127.0.0.1`。

### 1.3 端口占用速查

| 端口 | 服务 | 说明 |
|------|------|------|
| 3306 | MySQL | 数据库 |
| 6379 | Redis | 缓存 |
| 8002 | 智控台 web | manager-api + manager-web，设备 OTA 接口 |
| 8000 | Server | WebSocket 接口 |
| 8003 | Server | 视觉分析 HTTP 接口 |

> 以上端口直接占用宿主机。若 Unraid 上已有 MySQL/Redis 等服务占用 3306/6379，须先解决冲突。
> Unraid 自身占用 80/443，与本方案不冲突。

---

## 二、前置准备

### 2.1 环境与镜像要求

- **架构**：官方镜像从 `0.8.2` 起**仅支持 x86**。Unraid 主流为 x86，无问题；若跑在 ARM 设备上，需自行编译 arm64 镜像。
- **镜像源**：模板使用南大镜像 `ghcr.nju.edu.cn/xinnan-tech/xiaozhi-esp32-server`，国内可拉取；拉不到时改为 `ghcr.io/xinnan-tech/...`（需科学上网）。

### 2.2 宿主机目录规划

SSH 登录 Unraid 执行：

```bash
mkdir -p /mnt/user/appdata/xiaozhi/{data,uploadfile,mysql,redis,models/SenseVoiceSmall}
```

最终结构：

```
/mnt/user/appdata/xiaozhi/
├── data/
│   └── .config.yaml          # server 配置（隐藏文件）
├── uploadfile/               # 智控台上传文件
├── mysql/                    # 数据库数据
├── redis/                    # 缓存数据（可选持久化）
└── models/
    └── SenseVoiceSmall/
        └── model.pt          # 语音识别模型
```

### 2.3 下载语音识别模型

默认使用 `SenseVoiceSmall` 做语音转文字，需单独下载 `model.pt` 并放到：

```
/mnt/user/appdata/xiaozhi/models/SenseVoiceSmall/model.pt
```

下载渠道（任选其一）：
- 阿里魔搭：`https://modelscope.cn/models/iic/SenseVoiceSmall/resolve/master/model.pt`
- 百度网盘：提取码 `qvna`

---

## 三、模板文件说明

| 文件 | 容器名 | 作用 | 关键配置 |
|------|--------|------|---------|
| `01-xiaozhi-db.xml` | `xiaozhi-esp32-server-db` | MySQL | 库 `xiaozhi_esp32_server`，root 密码 `123456`，挂载 `mysql/` |
| `02-xiaozhi-redis.xml` | `xiaozhi-esp32-server-redis` | Redis | 无密码，挂载 `redis/` |
| `03-xiaozhi-web.xml` | `xiaozhi-esp32-server-web` | 智控台 | 连库/连 Redis 地址均用 `127.0.0.1`，挂载 `uploadfile/` |
| `04-xiaozhi-server.xml` | `xiaozhi-esp32-server` | 主服务 | 挂载 `data/` 与 `model.pt`，ExtraParams 加 `--security-opt seccomp=unconfined` |
| `05-config.yaml.example` | — | 配置示例 | 复制到 `data/.config.yaml` 后填写 secret |

web 容器的关键环境变量（模板已内置）：

```properties
SPRING_DATASOURCE_DRUID_URL=jdbc:mysql://127.0.0.1:3306/xiaozhi_esp32_server?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai&nullCatalogMeansCurrent=true&connectTimeout=30000&socketTimeout=30000&autoReconnect=true&failOverReadOnly=false&maxReconnects=10
SPRING_DATASOURCE_DRUID_USERNAME=root
SPRING_DATASOURCE_DRUID_PASSWORD=123456
SPRING_DATA_REDIS_HOST=127.0.0.1
SPRING_DATA_REDIS_PASSWORD=
SPRING_DATA_REDIS_PORT=6379
```

> 注意：XML 中 `&` 必须转义为 `&amp;`，模板里已处理，手工编辑时别改错。

---

## 四、部署步骤

### 步骤 1：放置模板

把 4 个 XML 拷贝到 Unraid 的：

```
/boot/config/plugins/dockerMan/templates-user/
```

进入 `Docker` 页面 → `添加容器` → 模板下拉即可看到。若未刷新，重启 Docker 服务。

### 步骤 2：按序添加容器

严格按以下顺序添加并启动：

1. `01-db`（MySQL）
2. `02-redis`（Redis）
3. `03-web`（智控台）
4. `04-server`（主服务，最后加，先加也没关系但要最后配 `.config.yaml`）

前三个起来后，浏览器打开：

```
http://Unraid的IP:8002
```

注册第一个用户 —— 第一个用户即超级管理员，后续用户为普通用户。

### 步骤 3：三件重要的事

**① 填写 server.secret**

智控台顶部菜单 `参数管理` → 第一条 `server.secret` → 复制参数值 → 填入宿主机：

```
/mnt/user/appdata/xiaozhi/data/.config.yaml
```

用 `05-config.yaml.example` 复制改名（文件名前面有点，是隐藏文件），核心内容：

```yaml
manager-api:
  url: http://127.0.0.1:8002/xiaozhi
  secret: 粘贴server.secret的值
```

> host 网络下 `url` 保持 `127.0.0.1`，**不要**改成容器名（那是 bridge/compose 的写法）。

**② 配置大语言模型**

智控台 `模型配置` → 左侧 `大语言模型` → 第一条 `智谱AI` → `修改` → 填入智谱 AI 的 API 密钥 → 保存。

**③ 填写接口地址**

智控台 `参数管理`：

| 参数编码 | 值 | 说明 |
|---------|----|------|
| `server.websocket` | `ws://Unraid的IP:8000/xiaozhi/v1/` | websocket 地址 |
| `server.ota` | `http://Unraid的IP:8002/xiaozhi/ota/` | OTA 升级地址 |

> 这里必须用**局域网 IP**，不能用 `127.0.0.1`，否则 ESP32 设备连不上。

`vision_explain`（视觉分析地址）如需使用，在 `.config.yaml` 里设为 `http://Unraid的IP:8003/mcp/vision/explain`，否则留默认由系统自动生成。

### 步骤 4：重启并验证

```bash
# 在 Unraid Docker 页面重启 server 容器，或 SSH：
docker restart xiaozhi-esp32-server
docker logs -f xiaozhi-esp32-server
```

看到如下日志即成功：

```
[...] - INFO - Websocket地址是 ws://xxx:8000/xiaozhi/v1/
[...] - INFO - =======上面的地址是websocket协议地址，请勿用浏览器访问=======
```

智控台启动成功的日志标志（`docker logs xiaozhi-esp32-server-web`）：

```
INFO  xiaozhi.AdminApplication - Started AdminApplication in 16.057 seconds
http://localhost:8002/xiaozhi/doc.html
```

---

## 五、ESP32 设备配置

两个接口写入设备：

- OTA：`http://Unraid的IP:8002/xiaozhi/ota/`
- WebSocket：`ws://Unraid的IP:8000/xiaozhi/v1/`

固件二选一：
1. 自行编译 ESP32 固件（官方文档 `firmware-build.md`）
2. 使用虾哥编译好的 1.6.1 以上版本固件，配置自定义服务器（`firmware-setting.md`）

---

## 六、风险提示与常见坑

| 现象 | 原因 | 处理 |
|------|------|------|
| web 容器连不上数据库 | 3306 被占用，或地址写成容器名 | 确认 host 网络下用 `127.0.0.1:3306`，检查端口占用 |
| server 连不上智控台 | `.config.yaml` 的 `url` 写成容器名 | 改为 `http://127.0.0.1:8002/xiaozhi` |
| ESP32 连不上 | `server.websocket`/`server.ota` 用了 `127.0.0.1` | 改成 Unraid 局域网 IP |
| 镜像拉取失败 | GHCR 源不通 | 换 `ghcr.io/xinnan-tech/...` |
| 升级后设备失联 | `server.secret` 重新生成 | 重新复制 secret 填进 `.config.yaml` 并重启 server |
| ARM 设备无法运行 | 官方镜像仅 x86 | 自行编译 arm64 镜像 |
| 识别结果出现韩文/日文 | 模型或音频问题 | 见官方 FAQ.md |

---

## 七、生产环境建议（prod）

- **改默认密码**：MySQL root 密码 `123456` 仅用于测试；生产环境改强密码，并同步修改 web 容器的 `SPRING_DATASOURCE_DRUID_PASSWORD` 与模板。
- **公网访问**：用 Nginx Proxy Manager 反向代理 8002/8000/8003，配合 SSL 域名；WebSocket 反代需开启 Upgrade 头。
- **数据备份**：定期备份 `/mnt/user/appdata/xiaozhi/`（含数据库、`data/`、模型）。
- **最小暴露**：3306/6379 用 host 网络会暴露在局域网，必要时用防火墙限制来源 IP。
- **密钥安全**：`server.secret` 与智谱 API 密钥不要外泄，不写入公开仓库。

> dev 测试环境可直接用本文档默认值快速跑通；prod 至少完成上述「改密码 + 备份 + 反代」三项。

---

## 附录 A：官方参考

- 全模块部署文档：`https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/docs/Deployment_all.md`
- 问题排查：`docs/FAQ.md`

## 附录 B：文件清单

```
unraid-templates/
├── 01-xiaozhi-db.xml
├── 02-xiaozhi-redis.xml
├── 03-xiaozhi-web.xml
├── 04-xiaozhi-server.xml
├── 05-config.yaml.example
└── Unraid部署指南.md   ← 本文档
```
