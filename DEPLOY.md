# Dify 平台自部署指南

本文档说明如何在本地部署 [Dify](https://github.com/langgenius/dify) 开源平台，作为上层智能体应用的运行环境。

> 上层应用的导入与配置见仓库根目录 [README.md](README.md)。

---

## 一、环境要求

| 项目 | 最低要求 | 说明 |
|---|---|---|
| 操作系统 | Windows 10/11、macOS、Linux | Windows 需开启 WSL2 |
| CPU | 2 核 | — |
| 内存 | **8 GB** | 实测 8GB 可行，但需关闭其他大内存应用 |
| 磁盘 | 20 GB | 镜像约 13GB |
| Docker | Desktop 4.x + Compose ≥ 2.35.0 | WSL2 后端 |
| 网络 | 可访问 Docker Hub | 受限网络需配置镜像加速 |

### Windows 前置准备

```powershell
# 1. 启用虚拟化组件（需管理员权限 + 重启）
dism /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
dism /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart

# 2. 重启后安装 WSL2
wsl --install --no-distribution
wsl --set-default-version 2
```

配置 `%USERPROFILE%\.wslconfig` 限制 WSL 内存，避免拖垮宿主机：

```ini
memory=4GB
processors=4
swap=2GB
```

---

## 二、部署步骤

### 2.1 获取源码

```bash
git clone https://github.com/langgenius/dify.git
```

若 `git clone` 连接被重置（国内常见），改用 zip 下载：

```bash
curl -L -o dify.zip https://codeload.github.com/langgenius/dify/zip/refs/heads/main
unzip dify.zip && mv dify-main dify
```

### 2.2 配置环境变量

```bash
cd dify/docker
cp .env.example .env

# 生成本地沙箱鉴权令牌（必填）
echo "DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN=$(openssl rand -hex 32)" >> .env
```

Windows PowerShell 生成方式：

```powershell
$token = -join ((48..57)+(97..122) | Get-Random -Count 64 | ForEach-Object {[char]$_})
Add-Content .env "DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN=$token"
```

### 2.3 启动服务

```bash
docker compose up -d
```

首次启动会拉取 12+ 个镜像，国内网络建议先配置镜像加速，否则可能中断：

```jsonc
// Docker Desktop → Settings → Docker Engine
{
  "registry-mirrors": ["https://docker.m.daocloud.io", "https://docker.1panel.live"]
}
```

> **镜像加速的变通方案**：若加速源也不稳定，可逐个拉取后改名：
> ```bash
> docker pull docker.m.daocloud.io/library/redis:6-alpine
> docker tag  docker.m.daocloud.io/library/redis:6-alpine redis:6-alpine
> ```
> 全部镜像就位后 `docker compose up -d` 即可，不会触发拉取。

### 2.4 验证

```bash
docker compose ps --all     # 期望 15 个容器，api 状态为 healthy
```

| 服务 | 端口 | 说明 |
|---|---|---|
| nginx | 80 / 443 | 统一入口 |
| api | 5001（容器内） | 后端 API |
| plugin_daemon | 5003 | 插件运行时 |

浏览器打开 `http://localhost/install` 创建管理员账号，完成后进入控制台。

---

## 三、常见问题

### 1. `docker compose up` 卡在某镜像拉取

配置 registry-mirrors，或按 2.3 的变通方案手动拉取改名。

### 2. API 容器 `health: unhealthy`

查看日志定位：

```bash
docker logs docker-api-1 --tail 50
```

常见原因：数据库迁移未完成、内存不足导致 gunicorn 启动慢（等待 2-3 分钟即可）。

### 3. 文档上传后报 `TypeError: Fill() takes no arguments`

**这是 openpyxl 解析 Excel 样式表失败**，常见于部分在线协作工具导出的 `.xlsx`。

解决：用 Excel 打开后「另存为」一次重写样式，或直接上传已转成纯文本的分段文件（推荐，见根目录 README 的分段策略）。

### 4. 知识库无法选择「高质量」索引

需要先配置 **text-embedding 类型**的模型。仅有 LLM 模型时，Dify 会限制为经济型（纯关键词）索引。

路径：设置 → 模型供应商 → OpenAI-API-compatible → 添加模型 → 类型选「文本嵌入」。

### 5. 局域网内其他设备无法访问

确认防火墙放行 80 端口，访问 `http://<宿主机局域网IP>/`。

---

## 四、日常运维

```bash
cd dify/docker

docker compose ps            # 查看状态
docker compose logs -f api   # 跟踪日志
docker compose stop          # 停止（数据保留）
docker compose start         # 启动
docker compose down          # 停止并移除容器（数据仍在 volume）
```

**数据位置**：

| 数据 | 路径 |
|---|---|
| 知识库向量 | weaviate 容器 volume |
| 元数据 | db_postgres 容器 volume |
| 应用与上传文件 | `docker/volumes/app/storage/` |
| 配置 | `docker/.env` |

> ⚠️ `docker/volumes/app/storage/.dify_secret_key` 是加密密钥，备份 Dify 时务必包含，否则已存凭据无法解密。
