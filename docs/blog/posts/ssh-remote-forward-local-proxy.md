---
date: 2026-12-26
authors:
  - ramonmi
categories:
  - Linux
tags:
  - SSH
  - 端口转发
  - 代理
  - 超算
---

# 通过 SSH 端口转发使用本机网络代理

服务器或超算节点通常不能直接访问部分外部网络。如果本机已经运行网络代理，并且本机能够通过 SSH 登录服务器，可以用 SSH **远程端口转发**把本机代理端口映射到服务器。服务器上的命令连接转发端口后，流量会沿 SSH 隧道回到本机，再由本机代理转发。

本文以本机 HTTP 代理端口 `7890`、服务器 SSH 地址 `203.0.113.10` 和用户名 `ramonmi` 为例。`203.0.113.10` 是文档示例地址，请替换为实际 SSH 主机地址。示例不包含真实服务器信息。

<!-- more -->

## 连接关系

远程转发使用 `-R` 参数：SSH 客户端在远端服务器上建立监听端口，并将该端口的连接转回本机指定的服务。这里两端都使用 `7890`：

``` mermaid
flowchart LR
    A[服务器程序 / CLIProxyAPI] --> B[服务器 127.0.0.1:7890]
    B --> C[SSH 隧道]
    C --> D[本机 127.0.0.1:7890 网络代理]
    D --> E[外部网络]
```

本机代理需要在 SSH 客户端所在的电脑上运行，并监听本机回环地址或可供 SSH 客户端访问的地址。确认代理类型和端口后再配置转发；下文假设代理接受 HTTP 代理协议。

## 建立 SSH 隧道

下面几种方式任选其一。它们都建立相同方向的远程转发：服务器端监听 `7890`，连接转发回本机代理 `127.0.0.1:7890`。隧道所在的 SSH 会话必须保持连接。

=== "OpenSSH 命令"

    在本机终端运行：

    ```bash
    ssh -N -R 7890:127.0.0.1:7890 ramonmi@203.0.113.10
    ```

    如果 SSH 服务使用非默认端口，可加 `-p`，例如：

    ```bash
    ssh -p 2222 -N -R 7890:127.0.0.1:7890 ramonmi@203.0.113.10
    ```

    `-N` 表示不执行远端命令，只保持隧道连接。关闭终端或 SSH 断开后，转发停止。若本机 `~/.ssh/config` 中已有主机别名，也可以将 `ramonmi@203.0.113.10` 换成别名。

=== "VS Code Remote-SSH"

    在本机 SSH 配置文件 `~/.ssh/config` 的对应主机配置中加入 `RemoteForward`：

    ```sshconfig
    Host example-cluster
        HostName 203.0.113.10
        User ramonmi
        Port 22
        RemoteForward 7890 127.0.0.1:7890
    ```

    将 `HostName` 和 `Port` 换成实际服务器地址和 SSH 端口，然后通过 `example-cluster` 连接。VS Code 的 SSH 连接保持期间，转发有效；断开后转发停止。

=== "Xshell"

    先新建 SSH 会话，在“连接”页选择 SSH 并填写服务器地址和端口。下图标出了会话名称和主机地址输入位置；主机地址使用自己的服务器地址。

    ![Xshell 新建 SSH 会话时的主机地址设置](<https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/Xshell-login.jpg>){ loading=lazy width="900" }

    然后进入“连接 → SSH → 隧道”，点击“添加”，按下表设置远程转发，再连接会话：

    | 设置项 | 值 |
    | --- | --- |
    | 类型 / 方向 | 远程（传入） |
    | 源主机 | `localhost` |
    | 侦听端口 | `7890` |
    | 目标主机 | `localhost` |
    | 目标端口 | `7890` |

    ![Xshell 的 SSH 远程端口转发设置](<https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/Xshell-forward.png>){ loading=lazy width="900" }

    Xshell 会话必须保持连接；关闭或断开会话后转发停止。

=== "MobaXterm"

    打开 **Tools → MobaSSHTunnel (port forwarding)**，点击 **New SSH Tunnel** 并选择 **Remote port forwarding**，按下表填写后保存：

    | 设置项 | 值 |
    | --- | --- |
    | Local server | `localhost` |
    | Local port | `7890` |
    | SSH server | `203.0.113.10`（替换为实际地址） |
    | SSH login | `ramonmi`（替换为实际用户名） |
    | SSH port | `22` |
    | Forwarded port | `7890` |

    ![MobaXterm 的远程端口转发设置](<https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/MobaXterm-forward.png>){ loading=lazy width="900" }

    保存后在隧道列表中启动隧道。下图标出了启动按钮、SSH 登录密钥设置，以及自动启动和自动重连选项：

    ![MobaXterm 隧道列表中的启动、密钥和自动连接设置](<https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/MobaXterm-settings.png>){ loading=lazy width="900" }

    隧道必须保持运行；如需长时间使用，可按本机和集群政策设置自动启动或重连。

=== "ssh-channels-hub"

    [`ssh-channels-hub`](https://github.com/maoXyzt/ssh-channels-hub) 可以读取本机 OpenSSH 配置中的主机别名和登录信息。先在本机 `~/.ssh/config` 中添加主机配置：

    ```sshconfig
    Host example-cluster
        HostName 203.0.113.10
        User ramonmi
        Port 22
    ```

    在 `ssh-channels-hub` 的 `config.toml` 中引用该别名并设置远程转发：

    ```toml
    [[channels]]
    name = "Cluster proxy"
    hostname = "example-cluster"
    direction = "remote->local"
    local = "7890"
    remote = "7890"
    ```

    然后在本机终端用 [`uvx`](../../ai-agents/getting-started/python-environments.md#uv) 启动后台隧道：

    ```bash
    uvx ssh-channels-hub start -D
    ```

    这里的 `local` 是本机代理端口，`remote` 是服务器监听端口。确认隧道已启动后，再在服务器会话或作业脚本中设置代理环境变量。

## 在服务器上设置代理

隧道连通后，在**同一个服务器会话**中设置代理环境变量：

```bash
export http_proxy=http://127.0.0.1:7890
export https_proxy=http://127.0.0.1:7890
export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$https_proxy"
```

这里的 `https_proxy` 值仍以 `http://` 开头，是因为客户端通过 HTTP 代理协议建立连接，再访问 HTTPS 目标。具体变量名是否生效取决于使用的程序。

可以用 `curl` 做连通性检查：

```bash
curl -I https://example.com
```

测试时应选择一个本机代理允许访问的目标。命令成功只能说明这条请求链路可用，不代表所有程序都读取这些环境变量。

## 让 CLIProxyAPI 通过隧道访问上游

如果 CLIProxyAPI 服务运行在服务器上，并希望它发往模型上游的请求使用本机代理，在 CLIProxyAPI 正在使用的 `config.yaml` 中设置全局 `requests.proxy-url`。下面按当前 v8 配置格式举例：

```yaml
config-version: 8

requests:
  proxy-url: "http://127.0.0.1:7890"
```

这里填写的是**服务器侧**的转发端口。确认本机代理协议、`RemoteForward` 远端端口和此处端口一致；如果配置文件已经有 `requests:`，只需把 `proxy-url` 加到该段，不要重复创建顶层键。v8 配置要求根级 `config-version: 8`；如果你使用的是旧布局，请按[官方配置选项中的旧布局说明](https://help.router-for.me/cn/configuration/options)设置，不要为了加代理而直接把旧配置改成 v8。修改后按你的部署方式重启 CLIProxyAPI。

这个设置控制 CLIProxyAPI 发往上游的请求，不是客户端连接 CLIProxyAPI 的地址。全局代理支持 `http`、`https` 和 `socks5`。官方文档也列出了上游 API key 分组的 `proxy-url` 覆盖方式；条目级值设为 `direct` 或 `none` 时，可显式绕过全局代理和环境代理。字段位置和适用范围见 [CLIProxyAPI 官方配置选项](https://help.router-for.me/cn/configuration/options)。

CLIProxyAPI 运行期间，建立 `RemoteForward` 的 SSH 隧道也必须保持连接。隧道断开后，服务器上的 `127.0.0.1:7890` 将不再通向本机代理。

## 在超算上使用时的注意事项

- **转发端口通常只在登录节点可用**：`-R` 默认让 SSH 服务器端口绑定到远端回环地址 `127.0.0.1`。登录节点上的程序可以访问它；计算节点上的作业通常不能访问登录节点的回环地址。如果作业运行在计算节点，需要确认集群网络策略，并在允许的情况下建立适用于计算节点的隧道。
- **作业环境需要单独配置**：交互式登录 shell 中的 `export` 不一定会传给调度器启动的作业。应在作业脚本中设置代理变量，并确保任务运行期间 SSH 隧道仍然连接。
- **隧道要持续运行**：本机休眠、网络切换或 SSH 超时都会中断转发。长任务开始前先确认隧道稳定，并根据集群政策选择合适的 SSH 保活方式。
- **服务端可能禁用转发**：如果连接提示转发失败，服务器的 SSH 配置或集群策略可能不允许远程转发，需要联系管理员确认。
- **不要把监听端口暴露到公网**：默认回环绑定仅供远端本机使用。不要为了让其他机器访问而随意改成对外监听；这会让其他主机可能借用你的本机代理。

## 常见排查

1. 确认本机代理已启动，并且本机程序能通过 `127.0.0.1:7890` 使用它。
2. 确认 SSH 登录没有退出，端口转发参数中的远端端口和本机代理端口填写正确。
3. 在服务器上检查变量：`env | grep -i proxy`；确认命令使用的端口是 `7890`。
4. 如果 `curl` 无法连接，检查 SSH 是否报告远程转发失败，以及服务器是否允许端口转发。
5. 如果登录节点测试成功、计算节点失败，检查作业实际运行节点和集群网络隔离策略。

这种方法无需在服务器上额外安装代理客户端，但代理流量会经过本机和 SSH 连接。使用前应遵守所在网络、服务器和超算平台的访问规定。
