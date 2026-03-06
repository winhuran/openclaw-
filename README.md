# Windows 11 安装 OpenClaw 完整指南

本教程提供在 Windows 11 WSL 环境下安装和配置 OpenClaw 的完整流程，涵盖从环境初始化到国内 API 配置到接入飞书的全部步骤。

## 目录

- [一、WSL 安装与网络配置](#一wsl-安装与网络配置)
- [二、WSL 环境下安装 OpenClaw](#二wsl-环境下安装-openclaw)
- [三、国内 API 配置](#三国内-api-配置)
- [四、局域网访问配置](#四局域网访问配置)
- [五、常见问题](#五常见问题)

---

## 一、WSL 安装与网络配置

微软在 Windows 11 中极大地简化了安装流程，通过单一命令即可完成核心组件的启用。

### 1.1 WSL 版本说明

WSL（适用于 Linux 的 Windows 子系统）目前有两个主要版本：

- **WSL 1**：早期版本，采用系统调用转换层
- **WSL 2**：最新版本，运行完整的 Linux 内核，性能更佳

**强烈建议使用 WSL 2**，因为它提供了完整的内核支持和更好的性能。

### 1.2 一键安装 WSL

在具有管理员权限的 PowerShell 或 Windows 终端中，执行以下命令：

```powershell
wsl --install
```

此操作将自动执行以下逻辑：

1. **启用虚拟机平台（Virtual Machine Platform）** - WSL 2 的底层虚拟化技术
2. **启用适用于 Linux 的 Windows 子系统** - WSL 核心组件
3. **下载并安装最新的 Linux 内核** - WSL 2 需要的完整内核
4. **默认下载并安装 Ubuntu 发行版** - 主流的 Linux 发行版

安装完成后，必须**重启计算机**以使 Hyper-V 管理程序生效。

### 1.3 验证安装状态

重启后，通过以下命令验证状态：

```powershell
wsl --status
wsl --version
```

**预期输出示例**：

```
WSL 版本: 2.0.xxxx.0
内核版本: 5.15.xxxx
WSLg 版本: 1.0.xxxx
MSRDC 版本: 1.3.xxxx
Direct3D 版本: 1.611.xxxx
DXCore 版本: 10.0.xxxx
Windows 版本: 10.0.22631.xxxx
```

分析结果应确认当前 WSL 版本为 2.0 以上。

### 1.4 现有 WSL 用户更新

如果系统中已存在旧版 WSL，建议运行以下命令更新：

```powershell
wsl --update
```

此命令将下载并安装最新的 Linux 内核，确保镜像网络模式所需的内核组件已就绪。

### 1.5 安装ubuntu

如果系统中已存在旧版 WSL，建议运行以下命令更新：

```powershell
wsl --list --online 
```

```powershell
wsl --install Ubuntu 
```
此命令将下载并安装最新的 Linux 内核，确保镜像网络模式所需的内核组件已就绪。
### 1.6 Ubuntu 初始化配置

首次启动 Ubuntu 时，系统会提示创建 UNIX 用户名和密码：

```
Installing, this may take a few minutes...
Please create a default UNIX user account. The username and password must not match your Windows username.
New UNIX username: max
New password:123
Retype password:123
```

此账户拥有 `sudo` 权限，是后续执行安装操作的核心身份。

### 1.6 系统更新与软件源配置
配置阿里云镜像源，然后执行系统更新(直接复制下面一整段一次性执行)：
```bash
运行
sudo cp /etc/apt/sources.list{,.bak} && sudo tee /etc/apt/sources.list <<-'EOF'
deb https://mirrors.aliyun.com/ubuntu/ noble main restricted universe multiverse
deb https://mirrors.aliyun.com/ubuntu/ noble-security main restricted universe multiverse
deb https://mirrors.aliyun.com/ubuntu/ noble-updates main restricted universe multiverse
deb https://mirrors.aliyun.com/ubuntu/ noble-backports main restricted universe multiverse
EOF && sudo apt update && sudo apt upgrade -y
```


```bash
# 更新软件包索引
sudo apt update

# 升级已安装的软件包
sudo apt upgrade -y

# 安装常用工具
sudo apt install -y curl wget git
```

---

## 二、WSL 网络配置

理解 WSL 网络架构对于 OpenClaw 的局域网访问和 VPN 兼容性至关重要。

### 2.1 配置.wslconfig 文件

在 Windows 用户目录下创建或修改 `.wslconfig` 文件。

**步骤 1**：打开文件资源管理器，导航到以下路径：

```
C:\Users\<您的用户名>\
```

**步骤 2**：如果文件不存在，创建名为 `.wslconfig` 的新文件（注意前面的点号）。

**步骤 3**：使用记事本打开文件，添加以下配置：

```ini
[wsl2]
# 启用镜像网络模式 - 这是最重要的配置
networkingMode=mirrored
# 启用 DNS 隧道，防止 VPN 环境下域名解析失效
dnsTunneling=true
# 强制 WSL 使用 Windows 的 HTTP 代理设置
autoProxy=true
# 启用集成防火墙支持
firewall=true

[experimental]
# 自动回收闲置内存，优化性能
autoMemoryReclaim=gradual
# 支持主机回环地址访问
hostAddressLoopback=true
```

**步骤 4**：保存文件。

**步骤 5**：在 Windows 终端中执行以下命令以应用配置：

```powershell
wsl --shutdown
```

**步骤 6**：等待十秒以确保虚拟机彻底关闭，然后重新启动 Ubuntu。

**验证配置**：

进入 WSL 后，执行以下命令验证网络模式：

# 测试与局域网的连通性
ping 192.168.1.1
```

### 2.4 防火墙与安全策略调整

在镜像模式下，WSL2 应用将直接暴露在 Windows 防火墙规则中。为了确保 OpenClaw 的网络端口能够被正确访问，需要配置 Windows 防火墙规则。

**步骤 1**：以管理员身份打开 PowerShell

在开始菜单中搜索 "PowerShell"，右键选择"以管理员身份运行"。

**步骤 2**：配置防火墙规则

在镜像模式下，WSL2 应用将直接暴露在 Windows 防火墙规则中。以下提供两种配置方法：

#### 方法一：标准防火墙命令（推荐用于 WSL2）

对于 WSL2 镜像网络模式，推荐使用标准的 Windows 防火墙命令：

```powershell
# 创建入站防火墙规则，允许 OpenClaw 服务端口
New-NetFirewallRule -DisplayName "OpenClaw-Service" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18789

# 验证规则是否创建成功
Get-NetFirewallRule -DisplayName "OpenClaw-Service" | Format-Table
```

---

## 三、WSL 环境下安装 OpenClaw

### 3.1 安装基础工具

```bash
sudo apt install -y curl wget git
```

### 3.3 安装 Opencode 工具

Opencode 用于简化后续的复杂配置过程：

```bash
curl -fsSL https://opencode.ai/install | bash
```

验证安装：

```bash
which opencode
opencode --version
```
### 3.4 opencode 工具配置

详见视频

### 3.5 安装 OpenClaw 官方脚本

使用官方提供的一键安装脚本进行部署：

```bash
curl -fsSL https://molt.bot/install.sh | bash
```

### 3.5 运行初始化向导

安装完成后，运行初始化向导完成基本配置：

```bash
openclaw onboard --install-daemon
```

按照向导提示完成配置：
- 选择安全选项（理解风险）
- 配置工作区目录
- 设置 Gateway 认证方式
- 其他基本配置
- 飞书聊天工具暂时跳过

### 3.6 验证安装

```bash
which openclaw
openclaw --version
openclaw gateway status
```

### 3.7 打开openclaw
```bash
openclaw dashboard
```
---

## 四、国内 API 配置

本章节帮助已安装 OpenClaw 的用户快速将 LLM API 替换为国内版本，支持 MiniMax 和智谱（GLM）两个主流国内 API。
核心是利用opencode给openclaw设置可用模型，请提前准备好api-key

### 4.1 前置条件检查

检查 OpenClaw 是否已安装：

```bash
which openclaw
ps aux | grep openclaw
openclaw --version
```

### 4.2 获取 API Key

根据你要使用的 API 服务，前往对应平台获取 API Key：

| 服务商 | 控制台地址 | API Key 获取位置 |
|--------|-----------|------------------|
| MiniMax | https://www.minimaxi.com | 控制台 → API Keys |
| 智谱 AI | https://bigmodel.cn | 控制台 → API Keys |

### 4.3 开始配置打开opencode

```bash
opencode
```
给opencode输入以下内容
```bash
帮我配置国内MINIMAX-m2.5API，参考:https://github.com/spoto-team/openclaw-minimax-guide  我的key是：(此处替换为你的key)
```


### 4.6 重启与验证

配置修改后，需要重启 Gateway 使配置生效：

```bash
openclaw gateway restart
```

验证模型列表：

```bash
openclaw models list
```

---

## 五、局域网访问配置

本章节帮助用户配置 OpenClaw Web UI，使其可以通过局域网访问。

### 5.1 获取本机局域网 IP

```bash
ip addr show | grep -E "inet " | awk '{print $2}' | cut -d'/' -f1 | grep -v "^127"
```

### 5.2 编辑配置文件

```bash
nano ~/.openclaw/openclaw.json
```

### 5.3 修改 Gateway 配置

将 `bind` 值从 `loopback` 改为 `lan`，并添加 `controlUi` 配置：

```json
{
  "gateway": {
    "port": 18789,
    "mode": "local",
    "bind": "lan",
    "auth": {
      "mode": "token",
      "token": "your_token_here"
    },
    "controlUi": {
      "allowInsecureAuth": true
    }
  }
}
```

### 5.4 重启 Gateway

```bash
openclaw gateway restart
openclaw gateway status
```

### 5.5 访问 Web UI

根据你的局域网 IP，访问地址为：`http://<你的局域网IP>:18789/`

---
## 六、飞书配置
此章节不含命令，请详见视频

## 七、常见问题

### Q1: Gateway 启动失败

**解决方案**:
```bash
cat ~/.openclaw/openclaw.json | jq
tail -f ~/.openclaw/logs/gateway.log
cp ~/.openclaw/openclaw.json.backup ~/.openclaw/openclaw.json
openclaw gateway restart
```

### Q2: 局域网无法访问

**解决方案**:
```bash
sudo ufw status
sudo ufw allow 18789/tcp
openclaw gateway status
grep '"bind"' ~/.openclaw/openclaw.json
```

### Q3: 模型未显示在列表中

**解决方案**:
1. 检查 JSON 语法是否正确
2. 确认 provider 名称与模型引用一致
3. 确认 API key 有效且有访问权限
4. 重启 Gateway：`openclaw gateway restart`

### Q4: 认证失败 (HTTP 401)

**解决方案**:
1. 验证 API key 格式是否正确
2. 确认 API key 未过期
3. 检查 API key 是否有访问所用 API 的权限

### Q5: 镜像模式不生效

**解决方案**:
1. 确认已执行 `wsl --shutdown` 并等待 8 秒后重新启动
2. 检查 `.wslconfig` 文件路径是否正确
3. 确认 WSL 版本为 2.0 以上
4. 更新 WSL 内核：`wsl --update`

### Q6: 防火墙规则创建失败

**问题表现**：运行 `New-NetFirewallHyperVRule` 或 `Set-NetFirewallHyperVVMSetting` 时报错。

**解决方案**:
1. 确认以管理员身份运行 PowerShell
2. 检查 Hyper-V 服务是否正在运行
3. **VMCreatorId 错误**：如果使用 Hyper-V 防火墙命令报错，可能是因为硬编码的 GUID 不存在于当前系统。请改用标准防火墙命令：
   ```powershell
   # 推荐：使用标准防火墙命令（适用于 WSL2）
   New-NetFirewallRule -DisplayName "OpenClaw-Service" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18789
   ```
4. **动态获取 VMCreatorId**（仅当需要使用 Hyper-V 防火墙时）：
   ```powershell
   # 获取系统所有 VM 创建者
   Get-NetFirewallHyperVVMCreator

   # 使用动态获取的 GUID 配置
   Get-NetFirewallHyperVVMCreator | ForEach-Object {
       Set-NetFirewallHyperVVMSetting -Name $_.Name -DefaultInboundAction Allow
   }
   ```

---

## 相关资源

- [OpenClaw 官方文档](https://docs.clawd.bot)
- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [MiniMax 官网](https://www.minimaxi.com)
- [智谱 AI 官网](https://bigmodel.cn)
- [Opencode 官网](https://opencode.ai)

---

**注意**：请妥善保管您的 API Key 和 Token，定期检查系统安全。
