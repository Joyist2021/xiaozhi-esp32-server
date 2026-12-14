# Unraid Docker 模板部署指南（小智 ESP32 Server）

本指南手把手把 `/home/dsh/unraid/xiaozhi-unraid-templates/` 里的 4 个 Unraid Docker 模板装到 Unraid 上并跑通。全程按实测可用的**云端 ASR** 方案（不下载 893M 本地模型，11G 内存机器也能稳跑）。

---

## 0. 这套模板会创建什么

| 容器 | 作用 | 对外端口 |
|---|---|---|
| `xiaozhi-esp32-server-db` | MySQL 数据库 | 无（仅容器网络内） |
| `xiaozhi-esp32-server-redis` | Redis 缓存 | 无（仅容器网络内） |
| `xiaozhi-esp32-server-web` | 智控台（管理界面 + OTA 接口） | 8002 |
| `xiaozhi-esp32-server` | 小智服务端（WebSocket，设备连接用） | 8000（WS）、8003（视觉，可选） |

四者通过自定义网络 `xiaozhi-net` 用容器名互相访问。

---

## 1. 部署前准备（Unraid 终端或 SSH）

### 1.1 建目录

```bash
mkdir -p /mnt/user/appdata/xiaozhi/{data,uploadfile,mysql/data}
```

### 1.2 建自定义网络

```bash
docker network create xiaozhi-net
```

> Unraid 默认 bridge 不保证容器名解析，必须建这条网络。

### 1.3 放 `.config.yaml`

```bash
wget -O /mnt/user/appdata/xiaozhi/data/.config.yaml \
  https://raw.githubusercontent.com/xinnan-tech/xiaozhi-esp32-server/refs/heads/main/main/xiaozhi-server/config_from_api.yaml
```

### 1.4 放模板文件

把 4 个 XML 复制到 Unraid 的用户模板目录：

```bash
cp /home/dsh/unraid/xiaozhi-unraid-templates/my-*.xml \
  /boot/config/plugins/dockerMan/templates-user/
```

（如果你是从别的机器传文件，用 SCP / U 盘 / Unraid 的 `User Shares` 都行，目标就是 `/boot/config/plugins/dockerMan/templates-user/`。）

---

## 2. 图形界面安装容器

进 Unraid Web 界面 → **Docker** 页 → 确保 Docker 服务已启用（Settings → Docker → Enable Docker = Yes，Apply）。

点 **Add Container**，Template 下拉框选对应模板，依次添加 4 个容器：

1. **先 `my-xiaozhi-db.xml`** → 容器名保持 `xiaozhi-esp32-server-db`
2. **`my-xiaozhi-redis.xml`** → 容器名 `xiaozhi-esp32-server-redis`
3. **`my-xiaozhi-web.xml`** → 容器名 `xiaozhi-esp32-server-web`
4. **`my-xiaozhi-server.xml`** → 容器名 `xiaozhi-esp32-server`

每个容器添加时注意：

- **Network** 下拉框选 `xiaozhi-net`（不是默认的 bridge / host）。
- 端口、路径、环境变量模板里已填好，一般不用改。
- db 的 root 密码、web 的 `SPRING_DATASOURCE_DRUID_PASSWORD` 默认都是 `123456`，两处要一致；改成别的也行，但要同步。
- server 模板里 `HF_HUB_OFFLINE=1`、`--memory=3g` 已设，别动。

> **启动顺序**：db → redis → web → server。等 db 显示 healthy 再启 web。

---

## 3. 初始化配置（智控台）

### 3.1 注册管理员

浏览器打开 `http://Unraid主机IP:8002` → 注册第一个用户（超级管理员）。

### 3.2 填 server.secret

1. 顶部 **参数管理** → 搜 `server.secret` → 复制其参数值。
2. 编辑 `/mnt/user/appdata/xiaozhi/data/.config.yaml`：

```yaml
manager-api:
  url: http://xiaozhi-esp32-server-web:8002/xiaozhi
  secret: 刚才复制的值
```

> 是容器名地址，不是 `127.0.0.1`。

### 3.3 配云端 ASR（语音识别）

**模型配置 → 语音识别（ASR）** → 新增一个云端 ASR 并**设为当前使用**（不要选 FunASR 本地）：

- 推荐豆包 `DoubaoStreamASRV2`：火山引擎控制台申请 API Key
- 或阿里云百炼 Paraformer（`AliyunBLStreamASR`）：<https://bailian.console.aliyun.com/#/api-key>

### 3.4 配 LLM（大语言模型）

**模型配置 → 大语言模型** → 第一条「智谱AI」→ 填入 API 密钥并保存。确认 Key 有效、有额度（否则识别得出文字但不回复）。

### 3.5 重启 server 并验证

```bash
docker restart xiaozhi-esp32-server
docker logs --tail 40 xiaozhi-esp32-server
```

**成功标志**（缺一不可）：

```
初始化组件: asr成功 ASR_DoubaoStreamASRV2
Websocket地址是 ...
server listening on 0.0.0.0:8000
```

且**没有** `Loading pretrained params`（那表示又走本地模型了）。

### 3.6 配 OTA / WebSocket 参数

回到智控台 **参数管理**：

- `server.ota` = `http://Unraid主机IP:8002/xiaozhi/ota/`
- `server.websocket`：
  - 仅局域网：`ws://Unraid主机IP:8000/xiaozhi/v1/`
  - 内外网都要：分号拼接，外网在前
    ```
    wss://你的公网域名:端口/xiaozhi/v1/;ws://192.168.2.16:8000/xiaozhi/v1/
    ```

保存后 `docker restart xiaozhi-esp32-server`。

验证：浏览器打开 OTA 地址，应显示 `OTA接口运行正常，websocket集群数量：N`（N = 配了几个地址）。

> ⚠️ 用 `wss://` 时，前置反代必须把 `/xiaozhi/v1/` 的 WebSocket 升级头（`Upgrade: websocket` / `Connection: Upgrade`）透传到后端 8000，否则外网设备连不上。

---

## 4. ESP32 烧录

设备固件里填两个地址：

- **OTA**：`http://Unraid主机IP:8002/xiaozhi/ota/`（外网用公网域名/反代地址）
- **WebSocket**：`ws://Unraid主机IP:8000/xiaozhi/v1/`（外网用 `wss://公网域名:端口/xiaozhi/v1/`）

烧录后上电，设备会自动拉 OTA 拿到 websocket 地址并连接。说一句话测试：能识别出文字、有语音回复，即全链路打通。

---

## 5. 验收清单

- [ ] 四个容器都是 `Up` 状态，db 显示 healthy
- [ ] 智控台 `http://IP:8002` 能登录
- [ ] 参数管理里 `server.secret`、`server.websocket`、`server.ota` 都已填
- [ ] server 日志出现 `asr成功 ASR_xxx`、`server listening on 0.0.0.0:8000`，无 `Loading pretrained params`
- [ ] OTA 页面显示 `websocket集群数量 ≥ 1`
- [ ] ESP32 上电能对话（内外网按配置各测一次）

---

## 6. 日常运维

```bash
# 查看状态
docker ps --format '{{.Names}}\t{{.Status}}\t{{.Ports}}' | grep xiaozhi-esp32-

# 看日志
docker logs -f xiaozhi-esp32-server

# 重启（改参数/换配置后）
docker restart xiaozhi-esp32-server

# 只看最近错误
docker logs --tail 100 xiaozhi-esp32-server 2>&1 | grep -Ei 'error|exception|fail'
```

> 改智控台里的参数或模型配置后，一般 `docker restart xiaozhi-esp32-server` 即生效；若 OTA 仍返回旧值，把 web 容器也重启一次再重启 server。

---

## 7. 常见故障速查

| 现象 | 原因 / 处理 |
|---|---|
| 整机假死、Web UI 打不开 | 走了本地 `model.pt`，内存吃满。去掉 model.pt 挂载，改用云端 ASR（本指南默认方案） |
| 日志停在 `vad成功` 不动 | 本地模型首次加载约 28 分钟属正常；云端 ASR 应在数秒完成，超过 1 分钟说明 ASR 没选成云端 |
| 设备报「缺少websocket地址」 | `server.websocket` 是 `null`，按 3.6 配置后重启 server |
| OTA 正常但外网连不上 | wss 反代没透传 WebSocket 升级头，或公网端口没放行 |
| 日志里 websocket 地址是 `172.17.x.x` | 那是容器内网 IP，不能用；对外一律填宿主机 IP |
| 8003 端口被占用 | 8003 是可选视觉接口，删掉 server 模板里的 8003 映射即可，不影响主链路 |
| 智控台能开、server 连不上 manager-api | `.config.yaml` 的 `url` 没写容器名地址，或 `secret` 没填 |
| web 容器起不来 | 查 db 是否 healthy、密码是否与 db 一致、四个容器是否都在 `xiaozhi-net` |

---

更详细的技术背景与踩坑记录见同目录 [README.md](/home/dsh/unraid/xiaozhi-unraid-templates/README.md)。
