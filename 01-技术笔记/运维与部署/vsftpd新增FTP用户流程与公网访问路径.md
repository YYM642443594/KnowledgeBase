---
title: vsftpd新增FTP用户流程与公网访问路径
created: 2026-12-07
updated: 2026-12-07
tags: [Linux, vsftpd, FTP, 运维, 网络]
source: 原创
---

# vsftpd新增FTP用户流程与公网访问路径

## 概述

给系统账号认证的 vsftpd 新增 FTP 用户的完整流程，以及本次踩到的三个坑（`/etc/shells`、目录遍历权限、curl 验证方式）；末尾附该服务器的对外访问路径选型（局域网 / Tailscale / 公网 IP / IPv6）。适用场景：多用户 FTP 共享盘管理、内网服务对外可达性评估。

## 现架构要点

`/etc/vsftpd.conf` 关键配置：

- 系统账号认证（`local_enable=YES`），禁匿名；
- 所有用户 chroot 到共享目录：`chroot_local_user=YES` + `local_root=<共享盘目录>` + `allow_writeable_chroot=YES`；
- 被动模式端口 `pasv_min_port=40000 ~ pasv_max_port=40100`；
- 无 TLS（明文协议）——只适合可信内网。

## 新增 FTP 用户三步流程

```bash
# 1. 建系统账号（shell 用 nologin，仅 FTP 可登录、不能 SSH）
sudo useradd -M -d <共享目录> -s /usr/sbin/nologin <用户名>
# 2. /etc/shells 必须包含该 shell（见坑①）
echo /usr/sbin/nologin | sudo tee -a /etc/shells
# 3. 设密码
echo '<用户名>:<密码>' | sudo chpasswd
```

验证（不用客户端软件，一条 curl 全搞定）：

```bash
# 列目录 = 登录+读通过
curl -sS ftp://127.0.0.1/ --user <用户名>:<密码>
# 上传/下载/删除回环 = 写权限通过
curl -sS -T 本地文件 ftp://127.0.0.1/ --user ...
curl -sS ftp://127.0.0.1/<文件名> --user ...
curl -sS -Q "-DELE /<文件名>" ftp://127.0.0.1/ --user ...
```

## 三个坑

### 坑① /etc/shells 缺 nologin → 530 Login incorrect

`/etc/pam.d/vsftpd` 默认带 `auth required pam_shells.so`：用户 shell 不在 `/etc/shells` 里就直接拒绝，报 530。新用户先检查 `grep nologin /etc/shells`。

### 坑② 磁盘根目录 700 → 500 OOPS: cannot change directory

认证通过后卡在 `500 OOPS: cannot change directory:<共享目录>`：路径上某一层目录对其他用户没有进入（x）权限。修复：

```bash
chmod g+x,o+x <磁盘根目录>   # 例如 700 → 711
```

只加 **x（遍历）不加 r（列目录）**：其他用户能穿过这层进共享目录，但无法浏览磁盘根上还有别的什么，暴露最小。共享盘目录本身保持 777 由服务策略管控。

### 坑③ curl 测 FTP 时退出码和报错都看不见

- 管道后 `$?` 是管道**末端命令**的退出码（`curl ... | head` 后 `$?` 永远是 head 的 0），要看 `${PIPESTATUS[0]}`；
- `-s` 会把错误一起吞掉，诊断必须用 `-sS -v` 看真实 FTP 对话（220/331/530/500 一目了然）。

## 对外访问路径选型

| 通道 | 地址形态 | 可达性 | 评价 |
|------|----------|--------|------|
| 局域网 | 内网 IP:21 | 同网段即达 | 日常使用 |
| Tailscale | 100.x.x.x（tailnet 地址） | 仅 tailnet 内设备；朋友经节点分享后可连 | **推荐**：100.64.0.0/10 不在公网路由，公网任何人连不到；流量走 WireGuard 端到端加密，明文 FTP 套壳后反而更安全；被动端口 tailnet 内默认全通 |
| 公网 IPv4 | 运营商出口 IP | 需路由器端口映射；先确认路由器 WAN IP == 出口 IP（若 WAN 是 100.x/10.x = CGNAT，映射无效） | 明文 FTP + 弱密码，**勿暴露** |
| 公网 IPv6 | 240e::/64 前缀（电信） | 出口实测可达；入站取决于路由器 v6 防火墙 | 真公网但地址不稳：带 `mngtmpaddr` 标记的才稳定、隐私临时地址每小时轮换、整个前缀随重新拨号变化，对外用必须配 DDNS |

> 判断本机 IPv6 哪个地址稳定：`ip -6 addr show scope global`，`mngtmpaddr` 的是稳定地址，同网卡另一个是轮换的隐私地址；v6 出口连通性用 `ping6 -c2 2400:3200::1`（阿里 DNS 公网 v6）验证，绕开 DNS 污染干扰。

## 总结

- 系统账号认证的 vsftpd 加用户 = 「建账号 + 补 /etc/shells + 设密码」三步，坑都在权限与验证环节；
- 对外分享选 Tailscale（可控、加密、零路由器改动），公网映射仅限换掉明文协议与弱密码之后；
- 密码不入库：本文不记录任何真实口令。

## 参考

- 相关文档：[2026-12-07-服务器瞬断死机排查与电源看护](../../03-问题排查/2026-12-07-服务器瞬断死机排查与电源看护.md)（同一台服务器的死机排查与看护部署）
