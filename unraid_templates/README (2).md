# 小智 ESP32 Server —— Unraid Docker 模板

来源项目：<https://github.com/xinnan-tech/xiaozhi-esp32-server>
官方文档「方式一：Docker 运行全模块」：<https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/docs/Deployment_all.md#方式一docker运行全模块>

本目录把官方 `docker-compose_all.yml` 的 4 个服务逐个改写成 Unraid 的 Docker 模板（XML）。

> ## ⚠️ 先看这里：本机实测结论（强烈推荐云端 ASR）
>
> 在 **11G 内存、无 swap** 的 Unraid 机器上，本地语音识别 `SenseVoiceSmall/model.pt`（约 893M）加载时 torch 峰值要 2–3G，
> 会把内存吃满导致**整机假死**。实测本地模型从开始加载到就绪耗时约 **28 分钟**，普通家用机器不建议走这条路。
>
> **本模板默认按「云端 ASR」配置，不挂载本地 model.pt，也不需要下载 893M 的模型文件。** 实测跑通的组合：
>
> | 环节 | 方案 | 内存占用 |
> |---|---|---|
> | VAD | SileroVAD（本地，几 MB） | 可忽略 |
> | ASR | 云端 API（实测豆包 `DoubaoStreamASRV2`，也支持阿里云百炼等） | 无 |
> | LLM | 智谱 ChatGLM（API） | 无 |
> | TTS | EdgeTTS（免费云） | 无 |
>
> server 容器常驻内存仅几百 M，稳定不掉线。server 模板已加 `--memory=3g` 上限做二次保护。
> （启动时若出现 `WARNING: kernel does not support swap limit ...` 是 Unraid 内核正常提示，不影响运行。）

## 服务与模板对应关系

| 官方 compose 服务 | Unraid 模板文件 | 容器名 | 镜像 | 宿主机端口 |
|---|---|---|---|---|
| `xiaozhi-esp32-server` | `my-xiaozhi-server.xml` | `xiaozhi-esp32-server` | `ghcr.io/xinnan-tech/xiaozhi-esp32-server:server_latest` | 8000 (WS)、8003 (视觉 HTTP，可选) |
| `xiaozhi-esp32-server-web` | `my-xiaozhi-web.xml` | `xiaozhi-esp32-server-web` | `ghcr.io/xinnan-tech/xiaozhi-esp32-server:web_latest` | 8002 (智控台 / OTA) |
| `xiaozhi-esp32-server-db` | `my-xiaozhi-db.xml` | `xiaozhi-esp32-server-db` | `mysql:latest` | 不映射（仅容器内 3306） |
| `xiaozhi-esp32-server-redis` | `my-xiaozhi-redis.xml` | `xiaozhi-esp32-server-redis` | `redis:8.0` | 不映射（仅容器内 6379） |

> 0.8.2 起官方发行镜像只支持 **x86_64**。ARM 平台需按 <https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/docs/docker-build.md> 本地编译，并把模板里的 `Repository` 改成你自己的镜像名。
> 模板默认用 `ghcr.io`，与你已拉好的本地镜像一致，Add Container 时会直接命中本地镜像、不再下载。
> 若 `ghcr.io` 拉取困难，可换成南京大学镜像站 `ghcr.nju.edu.cn/xinnan-tech/xiaozhi-esp32-server:server_latest`（`:web_latest` 同理）；换地址后需要重新拉一次。

## 安装步骤

### 1. 准备宿主机目录

在 Unraid 上执行（路径可按你的 share 调整，但要和模板里的 Host Path 一致）：

```bash
mkdir -p /mnt/user/appdata/xiaozhi/{data,uploadfile,mysql/data}
```

下载 `.config.yaml` 模板并放到 `data` 目录：

```bash
wget -O /mnt/user/appdata/xiaozhi/data/.config.yaml \
  https://raw.githubusercontent.com/xinnan-tech/xiaozhi-esp32-server/refs/heads/main/main/xiaozhi-server/config_from_api.yaml
```

> 【可选，仅本地 ASR 才需要】如果坚持用本地 SenseVoiceSmall，再建模型目录并下载 `model.pt` 到
> `/mnt/user/appdata/xiaozhi/models/SenseVoiceSmall/model.pt`：
> - 魔搭：<https://modelscope.cn/models/iic/SenseVoiceSmall/resolve/master/model.pt>
> - 百度网盘：<https://pan.baidu.com/s/1QlgM58FHhYv1tFnUT_A8Sg> 提取码 `qvna`
>
> **两个关键坑**：① **只挂 `model.pt` 这一个文件**，不要挂整个 `models/SenseVoiceSmall/` 目录
> （目录挂载会覆盖镜像内配套文件，导致 `RuntimeError: model 'models/SenseVoiceSmall' is not registered.`）；
> ② 内存小于 8G / 无 swap 的机器**不要走本地模型**，直接用上文的云端 ASR。要用本地模型时，
> 在 server 模板里把【可选】那条 `model.pt` 路径加上，并去掉 `--memory=3g` 上限（加载需更多内存）。

### 2. 创建共享网络（关键）

compose 里所有服务靠**容器名**互相访问（`xiaozhi-esp32-server-web`、`-db`、`-redis`、`-server`）。Unraid 默认 bridge 网络不保证名称解析，所以用一条用户自定义网络：

```bash
docker network create xiaozhi-net
```

四个模板的 `<Network>` 都已设为 `xiaozhi-net`。添加容器时在 Network 下拉框选中它即可（若下拉框未显示，用 `docker network ls` 确认已创建）。

### 3. 安装模板

把本目录的 4 个 XML 文件复制到：

```
/boot/config/plugins/dockerMan/templates-user/
```

文件名建议保持 `my-*.xml`。然后在 Unraid **Docker** 页面 → **Add Container** → Template 下拉框依次选择并安装。

按以下顺序启动（compose 的 `depends_on` / `healthcheck` 在 Unraid 模板中无法表达，需手动保证）：

1. `xiaozhi-esp32-server-db`
2. `xiaozhi-esp32-server-redis`
3. `xiaozhi-esp32-server-web`
4. `xiaozhi-esp32-server`

### 4. 初始化配置（实测可用配置）

1. 浏览器打开 <http://Unraid主机IP:8002>，注册第一个用户（超级管理员）。
2. 顶部菜单 **参数管理** → 参数编码 `server.secret` → 复制其参数值；编辑
   `/mnt/user/appdata/xiaozhi/data/.config.yaml`：

   ```yaml
   manager-api:
     url: http://xiaozhi-esp32-server-web:8002/xiaozhi
     secret: 你的server.secret值
   ```

   注意是 Docker 网络内的容器名地址，不是 `127.0.0.1`。

3. 顶部菜单 **模型配置 → 语音识别（ASR）**：选一个云端 ASR 并**设为当前使用**（不要选 FunASR 本地）。实测可用 **豆包 `DoubaoStreamASRV2`**（火山引擎控制台申请 API Key）；阿里云百炼 Paraformer（`AliyunBLStreamASR`，<https://bailian.console.aliyun.com/#/api-key>）、通义 `Qwen3ASRFlash` 同样可用。填好 API Key 保存。

4. 顶部菜单 **模型配置 → 大语言模型**：第一条「智谱AI」→ 修改，填入你的 API 密钥并保存（确认有效、有额度，否则识别得出文字但 LLM 不回）。

5. 重启 server 容器让配置生效：

   ```bash
   docker restart xiaozhi-esp32-server
   docker logs --tail 40 xiaozhi-esp32-server
   ```

   成功标志：出现 `初始化组件: asr成功 ASR_DoubaoStreamASRV2`（或所选云端 ASR 名），
   **没有** `Loading pretrained params`，随后出现 `Websocket地址 ...` 和 `server listening on 0.0.0.0:8000`。

6. 回到智控台 **参数管理** 设置：
   - `server.websocket` = `ws://Unraid主机IP:8000/xiaozhi/v1/`
   - `server.ota` = `http://Unraid主机IP:8002/xiaozhi/ota/`

   实测内外网都要用时，用分号把两个地址拼起来（顺序：外网在前、内网在后）：
   ```
   wss://你的公网域名:端口/xiaozhi/v1/;ws://192.168.2.16:8000/xiaozhi/v1/
   ```
   验证：浏览器打开 OTA 地址应显示 `OTA接口运行正常，websocket集群数量：2`。改完参数 `docker restart xiaozhi-esp32-server` 生效。
   ⚠️ 用 `wss://` 时，前置反代必须把 `/xiaozhi/v1/` 的 WebSocket 升级请求（`Upgrade: websocket` / `Connection: Upgrade`）透传到后端 8000，否则外网设备拿到地址也连不上。

## ESP32 烧录地址

- OTA：`http://Unraid主机IP:8002/xiaozhi/ota/`（外网用公网域名/反代地址）
- WebSocket：`ws://Unraid主机IP:8000/xiaozhi/v1/`（外网用 `wss://公网域名:端口/xiaozhi/v1/`）

## 不使用自定义网络的替代方案

若不想建 `xiaozhi-net`，可把 4 个容器都设为 `host` 网络，并把所有容器名引用改成 `127.0.0.1`：

- web 容器：`XIAOZHI_SHARED_MCP_BASE_URL=http://127.0.0.1:8003`
- web 容器：`SPRING_DATASOURCE_DRUID_URL=jdbc:mysql://127.0.0.1:3306/...`
- web 容器：`SPRING_DATA_REDIS_HOST=127.0.0.1`
- `.config.yaml`：`url: http://127.0.0.1:8002/xiaozhi`

此方案的 MySQL/Redis 会监听宿主机网络，注意端口冲突与安全。

## 常见问题

- **server 启动后日志停在 `初始化组件: vad成功`、迟迟不出 WebSocket 地址**：若用本地模型，不是卡死。SenseVoiceSmall 的 `model.pt`（约 893M）首次加载极慢，实测约 **28 分钟**，期间日志长时间静默。耐心等，切勿 `docker restart`（会清空进度重来）。日志出现 `server listening on 0.0.0.0:8000` 才是真正就绪。**若用云端 ASR，这一步应在数秒内完成；超过 1 分钟仍停在 vad，检查智控台 ASR 是否真的选了云端。**
- **整机假死 / Unraid Web UI 打不开**：本地 `model.pt` 加载把内存吃满（无 swap 机器必现）。改用云端 ASR，去掉 model.pt 挂载即可根治。
- **日志里的 WebSocket 地址是 `ws://172.17.x.x:8000/...`（容器内网 IP）**：设备连不上，属正常。容器名/内网 IP 只在容器网络内部有效，对外必须用宿主机 IP。以日志出现 `server listening` 为准，参数 `server.websocket` / `server.ota` 统一填宿主机 IP（如 `192.168.2.16`），不要用日志里打印的 172.17 地址。
- **设备报「OTA接口不正常，缺少websocket地址，请登录智控台，在参数管理找到【server.websocket】配置」**：`server.websocket` 还是 `null`，按上文步骤 6 配置，保存后 `docker restart xiaozhi-esp32-server`，刷新 OTA 页面应显示 `websocket集群数量：N`。
- **OTA 正常但外网设备连不上**：检查 `server.websocket` 里的 `wss://` 地址是否被反代正确转发了 WebSocket 升级头，以及公网端口是否放行。
- **智控台能开、server 报连不上 manager-api**：九成是 `.config.yaml` 的 `url` 没写成容器名地址，或 `secret` 没填。
- **8003 端口冲突**：`docker ps` 查占用者（`ss -ltnp | grep 8003`）。8003 只是视觉分析 HTTP 接口（可选功能），设备连的是 8000；冲突时删掉 server 模板里的 8003 端口映射即可，核心链路不受影响。
- **server 日志里 vision_explain 地址不对**：Docker 部署下需在智控台/`.config.yaml` 把视觉分析地址改成局域网可访问的地址。
- **web 容器起不来**：检查 MySQL 是否 healthy、root 密码是否与 `-db` 一致、`xiaozhi-net` 是否四个容器都加入。
- **日志查看**：`docker logs -f xiaozhi-esp32-server`
