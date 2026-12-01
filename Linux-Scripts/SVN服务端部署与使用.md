---
title: SVN 服务端部署与使用
created: 2026-12-01
updated: 2026-12-01
tags: [Linux, 环境配置, SVN, 版本控制]
source: 原创
---

# SVN 服务端部署与使用

> 本文档为 YYM 常用机专用运维记录，含本机绝对路径。**密码不入库**（仓库公开），只记录存放位置。

## 概述

2026-12-01 在常用机（Ubuntu 22.04，机器名 `YYM`）上用 svnserve 搭建 SVN 服务端，把数据盘 `/mnt/sda1`（软链 `~/sda1`）**整盘做成共享路径**，供 3 台 Windows 电脑经 TortoiseSVN 读写。关键结论：

- Windows 端 checkout 地址：`svn://192.168.1.137/main`（Tailscale 网内任意设备可用 `svn://100.64.205.75/main`）；
- 账号 `yym-1` / `yym-2` / `yym-3`（对应 3 台 Windows），**密码统一，只存本机**：`~/svnrepo/main/conf/passwd`（生效正本）与 `~/svn-setup/passwd-generated.txt`（备忘）；
- 本机数据盘已原地转换为 SVN 工作副本，**原有文件零改动**（只增加 `.svn` 元数据）；
- 排除规则已固化为仓库属性：工具链（esp-idf / espressif / 01.PX4）、`.git`、构建产物、回收站目录、>200MB 大文件均不入库。

## 正文

### 1. 架构与部署位置

| 组件 | 位置 | 说明 |
|------|------|------|
| 仓库 | `/home/yym/svnrepo/main` | FSFS 格式；放系统盘（sdb），与数据盘（sda1）物理分离，数据盘损坏仍有副本 |
| 服务单元 | `~/.config/systemd/user/svnserve.service` | systemd 用户服务；`loginctl` 已开 Linger，开机自启，无需 root |
| 端口 | 3690/tcp | ufw 已放行（`sudo ufw allow 3690/tcp`） |
| 本机工作副本 | `/mnt/sda1`（= `~/sda1`） | r1 起就地转换 |
| 认证文件 | `~/svnrepo/main/conf/passwd` | 明文 `[users]` 段；**改后即生效，无需重启** |
| 导入日志 | `~/svn-setup/import.log` | 首次导入（r1~r14）的完整记录 |

svnserve 实际启动参数（systemd 单元内）：

```ini
[Service]
ExecStart=/usr/bin/svnserve -d --foreground --root /home/yym/svnrepo --log-file /home/yym/svnrepo/svnserve.log
Restart=on-failure
```

`conf/svnserve.conf` 关键配置：`anon-access = none`、`auth-access = write`、`password-db = passwd`、`realm = YYM-SVN`。

### 2. 排除规则（哪些不进仓库）

规则固化在 **r1 仓库根属性**上，对所有客户端（含 TortoiseSVN）自动生效：

- `svn:ignore`（仅根的一级目录）：`espressif`、`esp-idf`、`01.PX4`、`$RECYCLE.BIN`、`.Trash-1000`、`share-hub-tmp`；
- `svn:global-ignores`（全深度继承）：`.git`、`build`、`node_modules`、`__pycache__`、`.venv`、`venv`、`managed_components`、`.pio`、`.pioenvs`、`Debug`、`Release`、`*.o`、`*.obj`、`*.a`、`*.elf`、`*.bin`、`*.hex`、`*.map`、`*.pyc`、`.DS_Store`、`Thumbs.db`、`desktop.ini`；
- 33 个 >200MB 大文件（共 28.8GB，多为安装包与 PX4 编译日志）在其父目录 `svn:ignore` 中逐个列名（r14）。

注意：**忽略规则只在 add 时生效**——文件一旦入库，后改规则不会自动移除，需 `svn rm --keep-local <文件>` 并提交。

### 3. 日常操作

| 场景 | 操作 |
|------|------|
| 本机改动后上传 | `cd ~/sda1 && svn add <新文件> && svn commit -m "说明"` |
| 本机拉取 Windows 提交 | `cd ~/sda1 && svn update`（不会自动同步，需手动或加定时器） |
| Windows 提交/更新 | 右键 → SVN Commit / SVN Update |
| 改密码 / 加账号 | 编辑 `~/svnrepo/main/conf/passwd`，保存即生效 |
| Windows 改账号后连不上 | TortoiseSVN → 设置 → 已保存数据 → 清除"认证数据"，用新账号重登 |
| 服务管理 | `systemctl --user status/restart svnserve` |
| 查看当前 IP | `ip addr`（DHCP 动态，变更后 Windows 端地址随之失效） |

### 4. 踩坑记录

- **先 add 后 propset**：对尚未版本控制的目录 `svn propset svn:ignore` 会**静默失败**。首次导入时因此漏了 3 个安装包（CCS/trae/VSCode，约 1.8GB）进 r13，r14 移除并补规则；r13 历史仍占仓库约 1.8GB，如需回收须 `svnadmin dump/load` 过滤重建；
- **svnserve 启动参数**：只给 `--foreground` 不给 `-d` 会进入单连接 stdin 模式立即退出，systemd 表现为反复重启；常驻写法是 `-d --foreground`；
- **动态 IP**：`192.168.1.137` 为 DHCP 分配，路由器重启可能变化；建议在路由器按有线网卡 MAC `54:ab:3a:62:90:06` 做静态绑定。

### 5. 待办 / 可选项

- 本机定时自动 `svn update`（当前未做，Windows 提交后本机需手动 update）；
- 每周 `svnadmin hotcopy` 自动备份（当前未做）；
- r13 历史压缩回收约 1.8GB（当前未做，系统盘余量充足）。

## 总结

svnserve 用户服务 + 整盘工作副本 + 仓库属性排除规则的组合，实现了"整个数据盘即共享路径"：本机照常用盘，Windows 经 TortoiseSVN 读写，工具链与构建垃圾不污染仓库。后续按需补自动 update 与备份定时任务。

## 参考

- [TortoiseSVN 官网](https://tortoisesvn.net/)
- [svnserve 使用手册（SVN 官方文档）](https://svnbook.red-bean.com/nightly/zh/svn-book.html#svn.serverconfig.svnserve)
