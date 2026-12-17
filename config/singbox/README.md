本仓库规则只作为视频演示用途，考虑到兼容性，通用性，不能满足所有人的需求，请fork到自己仓库根据自己实际情况进行修改，参考频道相关教程。

注意：1.13版本以后，官方内核 客户端配置文件在官方支持 proxy-providers之前，统一使用 substore远程脚本 进行填充，因尽可能做到通用，可能参数并不完美，根据自己情况进行调整。  

1.12X版本：客户端配置适配momo，也包含手机和裸核，outbound填充用的有专用后端，substore脚本填充、以及reF1nd支持订阅的版本。  
1.13X版本：客户端配置适配 官方内核，momo，reF1nd版内核  
1.14X版本：客户端配置适配 官方内核（mini为纯自建节点专用），momo，reF1nd版内核，linux/windows/iphone/macos等不同版本，VPS为自建节点服务端+客户端配套配置

`config/singbox/1.14X/macos.json` 是 macOS SFM 模板，`iphone.json` 保留给
iPhone。两者共用 TUN、DNS 和分流主体；macOS 额外在全局 STUN/QUIC 拒绝规则
之前，把 Tailscale app 或 network extension 的 TCP/UDP 流量默认路由到
`Tailscale直连`，避免控制平面、DERP、peer relay 和 WireGuard data plane
被 sniff 后的 `stun`/`quic` 规则拒绝，或落入代理/漏网之鱼。这样大陆公网 IP
的 peer relay 节点也不会因为不在规则集内而绕到新加坡再回大陆。

macOS SFM 没有 Linux `auto_redirect` 的 `bypass` 等价能力，因此这不是
内核级 bypass，也不能保证保留 Tailscale 原 socket 的源端口/NAT mapping；
它是当前平台能做到的最小干预。部署后可用 `tailscale netcheck` 和
`tailscale ping` 验证。

Tailscale app 本身也会请求身份提供商返回的头像地址。该请求不是控制平面或
Tailscale 数据面，在大陆直连可能超时；因此 1.14X 各模板都在靠前位置显式把
Google 图片域名 `googleusercontent.com` 指向 `Google`，把 GitHub 图片域名
`githubusercontent.com` 指向 `Github`。`linux_mini.json` 没有这两个 selector，
统一指向 `默认代理`。规则顺序保证这些头像请求不会被 macOS/Linux 的 Tailscale
进程直连规则或 Windows 的桥接规则截走，其余 Tailscale 流量仍保持直连。若换用
其他身份提供商导致头像不显示，应把其 `ProfilePicURL` 域名加到相应直连/桥接
规则之前。

Tailscale 登录页 `login.tailscale.com` 及 Google OAuth 流量来自浏览器，不会
命中 `process_name` 规则，仍按普通域名规则走代理：`login.tailscale.com`
显式指向 `默认代理`，Google 域名沿用 `geosite-google -> Google`。这样
`tailscaled` 或 network extension 的控制平面直连，而浏览器登录链路仍可走
代理。

iPhone 不支持 `process_name`，且 iOS 同时只能启用一个 VPN 配置，因此
`iphone.json` 不包含 macOS 的 Tailscale 进程规则；它保留 `.ts.net`、
Tailscale 虚拟网段和 `.tailscale.com`/`.tailscale.net` 的直连规则。
Sub-Store 侧需要分别使用这两个模板路径，本仓库不自动判断客户端类型。

Linux 单核心、systemd、Tailscale Serve WebUI 和 Sub-Store 定时更新方案见
`config/singbox/1.14X/linux/README.md`。

testing版本，跟随官方测试版本，可能不会那么的及时。
