---
title: InvenTree PCB物料管理系统部署
created: 2026-12-09
updated: 2026-12-09
tags: [InvenTree, 库存管理, 自托管, systemd, PCB]
source: 原创
---

# InvenTree PCB物料管理系统部署

## 概述

本文记录在本机（Ubuntu 22.04，192.168.1.137，3.6G 内存笔记本服务器）裸装部署 InvenTree 1.5.0 开源元器件物料管理系统的完整方案：SQLite 单机库 + gunicorn + django-q2 后台任务 + systemd 用户服务托管。用途：PCB 元器件拍照建档、库位二维码扫码出入库登记。

## 正文

### 架构与目录布局

- **部署形态**：裸装（非 Docker，内存受限机器不跑容器全家桶），源码锁定 1.5.0 稳定版
- **访问**：局域网 `http://192.168.1.137:18080`，远程可走 Tailscale
- **凭据**：管理员账号密码存于 `/home/yym/inventree/admin_credentials.txt`（chmod 600，不入库不入记忆）

```
/home/yym/inventree/
├── config.yaml          # 主配置（INVENTREE_CONFIG_FILE 指向它）
├── admin_credentials.txt
├── data/db.sqlite3      # 数据库
├── media/               # 上传的物料照片
├── static/              # collectstatic 产物
├── backup/              # 备份
├── log/                 # web/worker 日志
└── src/                 # git clone 的源码（tag 1.5.0）
    ├── env/             # python3.12 venv
    └── src/backend/InvenTree/   # manage.py 所在（服务 WorkingDirectory）
```

### 安装步骤精要

1. **Python 版本**：Ubuntu 22.04 自带 3.10 太老，InvenTree 1.5.0 钉死依赖（如 pint==0.25.3）要求 ≥3.11。走 deadsnakes PPA 装 python3.12：
   ```bash
   sudo add-apt-repository -y ppa:deadsnakes/ppa
   sudo apt-get install -y python3.12 python3.12-venv python3.12-dev poppler-utils webp gettext
   ```
2. **源码克隆**：GitHub 有 DNS 劫持，走 gh-proxy 镜像：
   ```bash
   git clone --depth 1 --branch 1.5.0 https://gh-proxy.com/https://github.com/inventree/InvenTree.git src
   ```
3. **依赖安装**：venv 后必须把 `env/bin` 放 PATH 最前再跑 invoke（见踩坑 1），PyPI 走清华镜像：
   ```bash
   python3.12 -m venv env
   export PATH=$PWD/env/bin:$PATH
   PIP_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple invoke install
   ```
4. **前端**：不在弱机上编译 React，直接拉官方预编译包（可直连；失败时 URL 前缀加 `https://gh-proxy.com/` 走镜像）：
   ```bash
   invoke frontend-download --tag 1.5.0
   # 兜底: curl -o /tmp/frontend-build.zip https://gh-proxy.com/https://github.com/inventree/inventree/releases/download/1.5.0/frontend-build.zip && invoke frontend-download --file /tmp/frontend-build.zip
   ```
5. **初始化**：`manage.py collectplugins` → `migrate` → `collectstatic --noinput` → `createsuperuser --noinput`（配 `DJANGO_SUPERUSER_*` 环境变量）

### config.yaml 关键字段（1.5 版）

```yaml
secret_key: <python secrets 生成>
debug: false
database: {ENGINE: django.db.backends.sqlite3, NAME: /home/yym/inventree/data/db.sqlite3}
media_root: /home/yym/inventree/media
static_root: /home/yym/inventree/static
backup_dir: /home/yym/inventree/backup
allowed_hosts: ['*']
site_url: http://192.168.1.137:18080   # 1.5 强制要求，缺失直接拒启动（CSRF 硬校验）
language: zh-hans                       # 简体中文代码是 zh-hans，不是 zh-cn（zh-cn 不被识别回退英文）
time_zone: Asia/Shanghai
```

配置文件定位优先级：`INVENTREE_CONFIG_FILE` 环境变量 > backend 目录 > 默认目录。**务必用显式环境变量**，否则 invoke 会自动在 `src/config/` 建一份全注释默认配置把自定义配置顶掉。

### systemd 用户服务

`~/.config/systemd/user/` 两个单元（照搬 svnserve 的模式）：

- `inventree-web.service`：gunicorn `-b 0.0.0.0:18080 --workers 1 --timeout 120`，Environment 需带 `INVENTREE_CONFIG_FILE` 和 `PATH=env/bin:...`
- `inventree-worker.service`：`python manage.py qcluster`，额外加 `INVENTREE_BACKGROUND_WORKERS=1`

```bash
systemctl --user daemon-reload
systemctl --user enable --now inventree-web.service inventree-worker.service
journalctl --user -u inventree-web -f        # 或看 /home/yym/inventree/log/
```

### 日常使用流程（拍照建档 + 扫码出入库）

1. 建分类（电阻/电容/MCU/接插件…）→ 建库位（如"抽屉A-1"），打印系统生成的库位二维码贴上
2. 新建物料时手机浏览器直接拍照上传（照片存本地 media/，不出门）；正规渠道物料可用内置条码扫描识别包装上的 Code128 型号
3. 出入库：扫物料/库位二维码 → 出库/入库 → 填数量，全程留痕（谁/何时/数量）
4. BOM：KiCad 插件可直接同步设计 BOM 对库存

### 界面语言切换（登录后全英文时）

语言三级来源：**用户资料 profile.language（服务端，登录时强制同步）> 服务器默认 default_locale > 英语兜底**。首次加载存在竞态：语言数据未返回时前端按英语渲染并写入浏览器本地，导致即使服务器配了 zh-hans 也显示英文。

**根治方法（推荐）**：服务端直接设用户资料语言字段，用户刷新页面即生效：
```bash
cd /home/yym/inventree/src/src/backend/InvenTree
PATH=/home/yym/inventree/src/env/bin:$PATH INVENTREE_CONFIG_FILE=/home/yym/inventree/config.yaml \
python3 manage.py shell -c "
from django.contrib.auth.models import User
u = User.objects.get(username='yym')
u.profile.language = 'zh-hans'; u.profile.save()"
```

**界面手动法（备用）**：右上角头像菜单 → **User Settings**（三个设置入口里的第一个）→ **Account** 页签 → **Display Settings** 卡片 → Language 下拉选「中文（简体）」。注意 1.5 版部署包中该下拉框可能不显示，遇此情况用上面的根治法。

### 关键点（踩坑记录）

- **venv PATH 坑**：`tasks.py` 裸调 `pip3`，不激活 venv（PATH 不含 env/bin）时会装进系统 Python 3.10，表现为报 pint 等 Requires-Python >=3.11 错误。所有 invoke/manage.py 命令都要 `export PATH=env/bin:$PATH`
- **管道假成功坑**：`invoke install | tail` 会让退出码恒 0，判断成败要用 `REAL_EXIT=${PIPESTATUS[0]}` 或看产物大小（venv 装完应 ~400M+）
- **内存现状**：gunicorn 单 worker + qcluster 主从共 ~1.25G（qcluster 实际会 fork 多个子进程，与 workers=1 配置不完全一致，属 django-q2 内部行为，功能正常）；系统靠 12G swap 兜底
- **后端翻译**：需 `gettext` 包（msgfmt）后跑 `manage.py compilemessages`；网页前端界面语言打包自带不受影响

## 总结

系统已上线：局域网 18080 端口可访问，双 systemd 用户服务开机自启。后续计划：打印库位二维码标签、批量导入已有物料清单（CSV）、需要外网时挂 Tailscale。

## 参考

- [InvenTree 官方文档](https://docs.inventree.org/)
- [InvenTree Bare Metal 安装文档](https://docs.inventree.org/start/bare_prod/)
- [InvenTree GitHub 仓库](https://github.com/inventree/InvenTree)
