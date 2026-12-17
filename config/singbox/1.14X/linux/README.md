# Linux 单核心运行方案

目标是在 headless Linux 上只运行一个 sing-box 核心，由 systemd 管理 TUN，
并让 macOS 通过 Tailscale 访问本地 WebUI。不要同时让 Linux GUI 和 systemd
实例管理 TUN。

```text
Sub-Store (macOS 或 NAS)
        |
        | HTTPS / Tailscale
        v
systemd timer -> /var/lib/sing-box/config.json
        |
        v
systemd sing-box.service -> TUN + DNS + API
        |
        | 127.0.0.1:9090 / 127.0.0.1:9095
        v
tailscale serve -> macOS 浏览器
```

## 为什么使用这个方案

- `/etc/sing-box` 只放 root 只读的 unit 和环境变量；sing-box 的配置、UI、
  cache 全部放在运行用户可写的 `/var/lib/sing-box`。
- `services.api` 和 Clash API 只监听回环地址。Tailscale Serve 负责 TLS 和
  tailnet 访问控制，不需要在公网防火墙开放 9090/9095。
- Sub-Store 更新由 systemd timer 下载、`sing-box check`、原子替换并重启，
  不依赖 Linux GUI 的 profile/cache 权限。
- Linux TUN 使用 `gvisor`、排除 `tailscale0` 和 Tailscale 地址，并在
  `auto_redirect` 的 pre-match 中 bypass Tailscale 虚拟网段和
  `tailscaled` 自身的 underlay 流量。

## 文件

- `sing-box.service`: 唯一的 sing-box 系统服务。
- `sing-box-update.service` / `sing-box-update.timer`: 定时拉取 Sub-Store。
- `update-config.sh`: 下载、校验、原子替换并在启动失败时回滚。

## 安装

以下命令假设 Arch Linux 的 sing-box 已安装到 `/usr/bin/sing-box`，并且仓库
已检出到当前目录。

```bash
sudo useradd --system --home-dir /var/lib/sing-box \
  --shell /usr/sbin/nologin sing-box 2>/dev/null || true

sudo install -d -o sing-box -g sing-box -m 0700 \
  /var/lib/sing-box \
  /var/lib/sing-box/dashboard \
  /var/lib/sing-box/ui
sudo install -d -m 0755 /etc/sing-box
sudo install -d -m 0755 /usr/local/libexec

sudo install -m 0755 update-config.sh \
  /usr/local/libexec/sing-box-update-config
sudo install -m 0644 sing-box.service \
  sing-box-update.service \
  sing-box-update.timer \
  /etc/systemd/system/
```

创建 `/etc/sing-box/substore.env`，URL 必须使用 Sub-Store 输出的 sing-box
订阅地址：

```bash
SUB_STORE_URL='https://你的-sub-store-地址/你的订阅'
SING_BOX_CONFIG=/var/lib/sing-box/config.json
```

设置权限并执行首次更新：

```bash
sudo chmod 0600 /etc/sing-box/substore.env
sudo systemctl daemon-reload
sudo systemctl start sing-box-update.service
sudo systemctl enable --now sing-box.service sing-box-update.timer
```

首次拉取失败时不要启用服务，先检查：

```bash
sudo journalctl -u sing-box-update.service -b --no-pager
sudo /usr/bin/sing-box check -c /var/lib/sing-box/config.json
```

## macOS 远程 WebUI

先确认 Linux 主机已加入 tailnet，然后只发布回环端口：

```bash
sudo tailscale serve --bg --https=9095 http://127.0.0.1:9095
sudo tailscale serve --bg --https=9090 http://127.0.0.1:9090
sudo tailscale serve status
```

在 macOS 打开：

```text
Clash API / Zashboard:
https://<linux-host>.<tailnet>.ts.net:9095/ui/

sing-box dashboard:
https://<linux-host>.<tailnet>.ts.net:9090/dashboard/
```

当前模板中的管理 secret 是 `passwd`，两个 API 保持一致。部署前应同时修改
`linux.json` 或 `linux_mini.json` 里的两处 `secret`，重新由 Sub-Store 渲染，
再在 Zashboard 中填写同一个 Bearer secret。

日常操作可以全部在 Zashboard 中完成：

- `Proxies`：切换默认代理、地区手动组和地区自动组。
- `Connections`：查看连接命中的规则和 outbound。
- `Logs`：查看运行日志；需要定位规则时临时把模板的 `log.level` 改为 `debug`。
- `Config`：确认当前配置；实际配置仍以 Sub-Store 定时更新结果为准。

## Tailscale 与 SSH 行为

1.14X Linux 模板包含六层 Tailscale 保护：

```text
DNS: .ts.net -> tailscale（显式查询 100.100.100.100）
Route: .ts.net -> resolve via tailscale，再按 IP 路由到 Tailscale直连
TUN: route_exclude_address + exclude_interface tailscale0
Route: 100.64.0.0/10 和 fd7a:115c:a1e0::/48 在 pre-match bypass
Route: process_name=tailscaled/.tailscaled-wrapped 在 pre-match bypass，其他上下文走直连
Route: UDP 40000 peer relay 兜底在 pre-match bypass，其他上下文走直连
```

如果 Tailscale 接口不是 `tailscale0`，同时修改模板中的 `exclude_interface`
和 `Tailscale直连` 的 `bind_interface`。
如果使用了自定义 MagicDNS 后缀，把该后缀加入 DNS 规则的 `domain_suffix`。

`Tailscale直连` 只适用于发往 Tailscale 虚拟地址的流量。`tailscaled` 建立
控制平面连接、WireGuard、连接 DERP 或使用 peer relay 时，实际 socket 的
目的地址是公网 IPv4/IPv6，不会匹配 `100.64.0.0/10`。如果没有单独的进程
规则，这些 UDP 包会被 sniff 成 `stun`/`quic` 后拒绝，其他 underlay 流量
则会命中 final。

Nix 包会用 shell wrapper 启动守护进程，`/proc/<pid>/exe` 的 basename 可能是
`.tailscaled-wrapped`，此时单靠 `tailscaled` 匹配不到。模板因此同时匹配
`tailscaled` 和 `.tailscaled-wrapped`，不绑定发行版安装路径，Arch、
Debian 等发行版只要守护进程 basename 是 `tailscaled` 也能命中。模板还在
sniff/reject 之前加一条仅针对 UDP 40000 的 peer relay 兜底。这样即使
“漏网之鱼”切换到代理，peer relay 的 underlay 也不会被带进代理出口。

`bypass` 规则必须同时指定 `outbound`。sing-box 文档明确说明：不带
`outbound` 的 `bypass` 只在 `auto_redirect` 的 pre-match 阶段生效；对于
非 `auto_redirect` 连接和已经建立的连接，该规则会被跳过。Tailscale 自己
创建的 socket 在 sing-box 重启前就可能已经存在，因此只写
`action: "bypass"` 会让 underlay 重新落到 `final`。写成
`action: "bypass", outbound: "直连"` 后，pre-match 仍然走内核 bypass，
其他上下文按普通 route 规则走 `直连`，两种路径都不会被“漏网之鱼”带走。

如果实际 peer relay 端口不是 40000，按 `sudo ss -unp | grep tailscaled`
的结果修改模板中的端口；不要把整段 public UDP 都改成 bypass。

浏览器登录页 `login.tailscale.com` 不属于 `tailscaled` 进程流量，模板单独
把它指向 `默认代理`，保证 Tailscale 的 Google OAuth 登录链路仍可走代理。

Tailscale app 请求 Google/GitHub 头像时不属于控制平面或 underlay 数据面。
模板在 `tailscaled` bypass 之前把 `googleusercontent.com` 指向 `Google`、
`githubusercontent.com` 指向 `Github`（`linux_mini.json` 指向 `默认代理`），
避免头像请求被进程 bypass 直接带成直连；其他 Tailscale 流量仍按上述规则直连。

进程规则依赖读取 `/proc/<pid>/exe` 和 `/proc/<pid>/fd`。本目录的
`sing-box.service` 以独立的 `sing-box` 用户运行，所以必须保留
`CAP_SYS_PTRACE` 和 `CAP_DAC_READ_SEARCH`，否则 sing-box 只能看到自己
用户创建的 socket，无法识别 root 运行的 `tailscaled`。这两个 capability
会扩大代理进程的权限，只应在接受该 tradeoff 时启用。

mixed inbound 通过系统 HTTP 代理收到 `.ts.net` 域名时，普通 `直连` outbound
会使用 `ali` resolver，可能得到 `NXDOMAIN`。模板因此使用独立的 `tailscale`
DNS server，明确查询 Tailscale 内置解析器 `100.100.100.100`，并通过
`Tailscale直连` 实际发送 DNS 请求。这样不依赖 macOS `local` resolver 是否正确
继承 Tailscale 的 Split DNS，也不要求 systemd-resolved 自己能解析 MagicDNS。
`Tailscale直连` 仍声明 `local` resolver，仅用于避免 DNS transport 把没有
其他参数的 outbound 判定为 empty direct；实际 `.ts.net` 查询由 `tailscale`
DNS server 完成，路由会在连接前把它转换为 IP。

Apple/Windows 图形客户端的系统 HTTP 代理还会通过
`platform.http_proxy.bypass_domain` 让 `.ts.net` 直接绕过本地代理端口。
Apple 使用后缀形式 `.ts.net`；Windows WinINet 使用通配符形式
`*.ts.net`。
sing-box 1.14 没有 `platform.http_proxy.bypass_cidr`；Tailscale IP 段由
`route_exclude_address` 和路由中的 `ip_cidr` 处理。

Linux 模板还会对 TCP 22 在 `auto_redirect` 的 pre-match 阶段直接 bypass。
这样 SSH 不经过 sing-box 的 TUN/direct 用户态路径，避免 banner 交换阶段被
重置；通过 mixed inbound 主动使用代理的 SSH 不会被这条 bypass 规则截获。

如果某些 SSH 必须经过代理，删除下面这条宽规则，并改用明确的 `ip_cidr`
管理网段：

```json
{"network": "tcp", "port": 22, "action": "bypass"}
```

`stack: gvisor` 是 sing-box 1.14 的 SSH 兼容性保险。sing-box 1.15 起
`stack` 已弃用，升级到 1.15 后应删除该字段并使用内核内置 stack。

## 更新与排障

手动触发一次更新：

```bash
sudo systemctl start sing-box-update.service
sudo journalctl -u sing-box-update.service -n 100 --no-pager
```

查看 sing-box 状态和日志：

```bash
systemctl status sing-box.service
sudo journalctl -u sing-box.service -f
ss -lntp | grep -E '9090|9095'
```

确认 Tailscale Serve 没有把端口暴露到公网：

```bash
tailscale serve status
```

如果 WebUI 能打开但无法读取数据，先检查浏览器里填写的 controller 地址和
secret，不要先用 `0.0.0.0` 绑定 API。Tailscale Serve 已经能提供远程访问，
公开监听只会扩大攻击面。

NixOS 可以用 `systemd.services.sing-box`、`systemd.timers.sing-box-update`
和 `systemd.tmpfiles.rules` 表达同一结构；关键约束仍是单核心、
`/var/lib/sing-box` 可写、API 只监听回环地址。
