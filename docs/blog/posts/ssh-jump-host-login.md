---
date: 2026-12-26
authors:
  - ramonmi
categories:
  - Linux
tags:
  - SSH
  - 跳板机
  - ProxyJump
  - 超算
---

# 通过 SSH 跳板机登录内网服务器

目标服务器如果只允许内网访问，可以先连接一台本机可达、且能够访问目标服务器的跳板机，再通过它建立到目标服务器的 SSH 连接。配置好 SSH 别名后，日常只需运行 `ssh example-server`，也可以将同一别名用于 VS Code Remote-SSH、`scp` 和 `rsync`。

本文用跳板机地址 `203.0.113.10`、目标服务器地址 `198.51.100.20` 和用户名 `ramonmi` 举例。这两个 IP 都是文档示例地址，请替换为实际地址；目标服务器地址可以是跳板机所在内网可访问的地址。

<!-- more -->

## 连接路径

SSH 客户端先与跳板机建立连接，再通过跳板机访问目标服务器的 SSH 端口。目标服务器不需要直接暴露给本机网络：

``` mermaid
flowchart LR
    A[本机 SSH 客户端] -->|SSH| B[跳板机 203.0.113.10]
    B -->|内网 SSH| C[目标服务器 198.51.100.20]
```

开始前确认：本机能通过 SSH 连接跳板机；跳板机能访问目标服务器的 SSH 端口；你分别拥有两台机器上的登录账号。若跳板机需要连接校园网或 VPN 才能访问目标服务器，应先在跳板机上完成连接，并保持跳板机在线。

## 准备 SSH 密钥

建议在**本机**为跳板机和目标服务器各生成一把密钥。私钥留在本机，分别将对应的公钥加入跳板机和目标服务器的 `~/.ssh/authorized_keys`：

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_bastion -C "ramonmi@example-bastion"
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_server -C "ramonmi@example-server"
```

生成时可以设置私钥口令；配置好 SSH agent 后，通常不必每次重复输入。若跳板机或目标服务器当前只允许密码登录，可先用密码完成公钥安装；若没有初始密码登录权限，请让管理员安装对应的 `.pub` 公钥。

Linux、macOS 和 WSL 上可以在 SSH 配置完成后运行：

```bash
ssh-copy-id -i ~/.ssh/id_ed25519_bastion.pub ramonmi@203.0.113.10
ssh-copy-id -i ~/.ssh/id_ed25519_server.pub example-server
```

第一条命令直接连接跳板机安装公钥；第二条通过下面任一 SSH 配置方案到达目标服务器。Windows 环境若没有 `ssh-copy-id`，可用其他安全方式把 `.pub` 文件内容追加到各自的 `~/.ssh/authorized_keys`。Linux 服务器上的 `~/.ssh` 权限应为 `700`，`authorized_keys` 权限应为 `600`。

## 配置 SSH 别名和跳板机

在本机的 `~/.ssh/config` 中选择一种配置。Windows OpenSSH、Linux、macOS 和 WSL 都使用各自用户目录下的 `.ssh/config`。

=== "ProxyJump：两个 Host"

    分别为跳板机和目标服务器定义别名，目标服务器的 `ProxyJump` 指向跳板机别名：

    ```sshconfig
    Host example-bastion
        HostName 203.0.113.10
        User ramonmi
        Port 22
        IdentityFile ~/.ssh/id_ed25519_bastion
        IdentitiesOnly yes

    Host example-server
        HostName 198.51.100.20
        User ramonmi
        Port 22
        IdentityFile ~/.ssh/id_ed25519_server
        IdentitiesOnly yes
        ProxyJump example-bastion
    ```

    `example-bastion` 是跳板机别名，`example-server` 是目标服务器别名。

=== "ProxyCommand：单个 Host"

    如果不想单独定义跳板机 Host，可以只配置目标服务器，并在 `ProxyCommand` 中直接填写跳板机地址、用户名和跳板机私钥：

    ```sshconfig
    Host example-server
        HostName 198.51.100.20
        User ramonmi
        Port 22
        IdentityFile ~/.ssh/id_ed25519_server
        IdentitiesOnly yes
        ProxyCommand ssh -W %h:%p -i ~/.ssh/id_ed25519_bastion -o IdentitiesOnly=yes ramonmi@203.0.113.10
    ```

    这里目标服务器仍使用 `IdentityFile` 指定目标密钥；`ProxyCommand` 中的 `-i` 指定跳板机密钥。若跳板机 SSH 端口不是 `22`，在跳板机地址前加入 `-p <跳板机端口>`。

将 `HostName`、`User`、`Port` 和密钥路径换成实际配置。目标地址应填写**跳板机能够访问的地址**，可以是内网 IP 或内网 DNS 名称。两种配置都创建了 `example-server` 目标别名，因此登录和文件传输命令相同。

更多字段说明见 [OpenSSH `ssh_config` 手册](https://man.openbsd.org/ssh_config#ProxyJump)。

## 登录和传输文件

通过跳板机登录目标服务器：

```bash
ssh example-server
```

若选择 `ProxyJump` 方案，也可以先运行 `ssh example-bastion` 单独测试跳板机连接。

首次连接时会提示确认主机密钥指纹。核对管理员提供的指纹后再确认；如果已记录的主机密钥突然变化，应先核实原因，不要直接删除检查记录后重试。

`scp` 和 `rsync` 可以直接使用目标服务器别名，SSH 会自动沿 `ProxyJump` 路由：

```bash
scp ./result.dat example-server:~/work/
scp example-server:~/work/result.dat ./
rsync -avhP ./results/ example-server:~/work/results/
```

VS Code Remote-SSH 也可以选择 `example-server`，无需再单独填写跳板参数。

## Windows 电脑作为跳板机

如果用个人 Windows 电脑或办公电脑作跳板机，需要先在那台电脑上启用 OpenSSH Server，并允许 SSH 服务通过防火墙；本机的 SSH 客户端还必须能访问它的 SSH 端口。跳板机电脑需要保持开机，并处于能够连接目标服务器的网络或 VPN 中。

在本机的 `~/.ssh/config` 中，为这个 Windows 跳板机填写它的示例地址、Windows SSH 用户名和专用密钥；`example-server` 仍配置 `ProxyJump` 指向该跳板别名。不要把本机私钥复制到跳板机上。

## 排查连接问题

- **连不上跳板机**：检查跳板机地址、端口、防火墙和本机网络；用 `ssh -v example-bastion` 查看连接阶段的错误。
- **跳板机可登录，目标服务器不可达**：确认跳板机所在网络或 VPN 已连接，目标地址从跳板机可达，并且目标 SSH 服务允许来自跳板机的连接。
- **提示公钥认证失败**：检查两台机器的 `authorized_keys` 是否分别加入了正确公钥，以及 `IdentityFile` 是否对应各自私钥。私钥不要上传到服务器。
- **首次连接或主机密钥变化**：首次连接按可信渠道核对指纹；已记录的指纹变化时先联系管理员确认目标地址或主机是否更换。

跳板机只提供 SSH 网络入口，不会自动授予目标服务器权限。仍需遵守跳板机、目标服务器和所在网络的访问规则。
