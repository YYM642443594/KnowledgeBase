---
title: ApplicationSoftware 水质监测 App 三平台接入与双页签改造
created: 2026-11-28
updated: 2026-11-28
tags: [uni-app, 前端, JavaScript, 协议]
source: 原创
---

# ApplicationSoftware 水质监测 App 三平台接入与双页签改造

## 概述

记录 gitee `ApplicationSoftware` 仓库（uni-app Vue2 工程 `HBuilderX/HBuildTestDemo`）从「单页 OneNET Demo」改造为「微信式双页签 App」的方案、三平台（OneNET / 阿里云 IoT / 巴法云）App 端 HTTP 接入要点与 PC 端验证结论。设备端五云接入见 [ESP8266 五云平台协议](../../ESP/ESP-8266/Cloud_Protocol.md)（本文只讲 App 侧）。

## 正文

### 改造后结构

- **页面**（`pages.json` tabBar，文字版无图标）：`pages/index/index.vue` 监控页（温度/PH/浊度卡片 + 两路控制开关 + 连接状态行）、`pages/setting/setting.vue` 设置页（平台单选 + 凭据表单 + 测试连接 + 恢复默认）。
- **utils 分层**：`config.js` 默认配置 → `store.js`（uni storage `app_settings` 持久化 + 深合并）→ `platform/onenet|aliyun|bemfa.js` 三平台模块（统一 `fetchSensorData(cfg)` / `sendControl(cfg, idx, on)` 接口）→ `crypto.js` 纯 JS SHA1/HMAC-SHA1/Base64/percentEncode（替代原 `key.js` 的 `require('crypto')`，兼容 H5/App/小程序）。
- 监控页 `onShow` 比对设置指纹变化才重连轮询；`onHide/onUnload` 清定时器。

### 三平台 App 端接入要点

| 平台 | 查数据 | 下发控制 | 签名/鉴权要点 |
|------|--------|----------|----------------|
| OneNET | GET `iot-api.heclouds.com/thingmodel/query-device-property`，header `authorization: token` | POST `.../thingmodel/set-device-property`，body `{product_id, device_name, params:{id:1/0}}` | token：`sign=base64(HMAC-SHA1(base64decode(access_key), et\nsha1\nuserid/{uid}\n{version}))`，**密钥必须先 base64 解码**；`version=2022-05-01` 实测被接受 |
| 阿里云 | RPC GET `iot.{region}.aliyuncs.com`，`Action=QueryDevicePropertyStatus`，响应在 `Data.List.PropertyStatusInfo[]`（`Identifier`/`Value` 大写驼峰） | `Action=SetDeviceProperty`，`Items={"id":1}`（JSON 字符串参数） | RPC V1：参数按 key 排序拼接 → 待签串 `GET&%2F&<RFC3986(规范化串)>` → `base64(HMAC-SHA1(secret+'&', 待签串))`；`Timestamp` 必须UTC `yyyy-MM-ddTHH:mm:ssZ`，`SignatureNonce` 每次唯一 |
| 巴法云 | GET `apis.bemfa.com/va/getmsg?uid&topic&type&num=1` → `data[0].msg` | GET `apis.bemfa.com/va/sendMessage?uid&topic&type&msg=on/off` | uid 即私钥无签名；**TCP 主题与 MQTT 主题不互通**，`type`（1=MQTT/3=TCP）必须与控制台建主题一致 |

- 数据标识符匹配：OneNET 默认按返回顺序兜底（第 3/2/1 项=温度/PH/浊度，原 demo 顺序），阿里云按设置页标识符匹配；巴法消息兼容纯数值、带单位文本（正则取第一个数）、单主题 JSON 三种。
- 控制回读：OneNET/阿里云从同一属性列表按控制标识符同步开关态；巴法读控制主题保留消息比对 on/off。

### 顺手修复的两个存量 bug

1. **`index.vue` 里 `this.token ***`**：一段凭据占位符 `***` 留在了源码里，整个 `<script>` 语法错误，脚本根本无法解析——即原 Demo 实际上完全跑不起来，不只是「连不上」。
2. **`onShow` 里 `setInterval` 叠加**：每次 onShow 新增一个 3s 定时器且从不清除，页签反复切换后同秒并发多次请求；改造后统一 `startPolling/stopPolling` 管理。

### 验证方法与结果（PC 端 Node）

方法：写 Node 脚本以 `global.uni = { request }` 垫片（https 实现）直接 require 工程内 CommonJS 模块（utils 模块内部用相对 require，天然 Node 可测）跑向量与真实请求；Vue 文件仅抽出 `<script>` 块做 `node --check` 语法检查（`export default` 临时替换为 `module.exports =`）。

- 纯 JS 加密：RFC 2202 向量 + 随机二进制长/短密钥全对拍 Node 原生 crypto 一致；Base64 对拍一致。
- OneNET token：纯 JS 与 Node crypto 双实现对拍一致；**真实 API 调用 code=0 鉴权通过**（demo 设备当前无属性数据，返回空列表）。
- 阿里云：假 AccessKey 实调返回 `InvalidAccessKeyId.NotFound`——请求格式（规范化/编码/时间戳）已通过平台校验层；**真实凭据下 Items 下发格式待实测**。
- 巴法云：假 uid 实调返回标准 `code=40004`（私钥或主题错误）——接口与参数格式正确；真实 uid 待实测。

### 踩坑记录

- **测试向量别背**：验证脚本初版凭记忆写 RFC 2202 期望值，TC1/TC2「失败」实为期望值错（TC1 尾段实为 `8ef146be00`）；随机对拍用 `randomBytes().toString('latin1')` 再过 UTF-8 编码器，二进制 >0x7F 字节被二次编码造成假失败——二进制密钥/消息应直接传字节数组。
- **JS 的 `encodeURIComponent` 本就把 `+` 编为 `%2B`**：常见阿里云 percentEncode 里的 `replace('+','%20')` 在 JS 侧是无操作保险（防其他语言 urlencode 习惯），别误以为它把字面 `+` 变空格。
- **Vue2 数组下标赋值不触发渲染**：开关状态 `this.controls[i] = v` 必须 `this.$set(this.controls, i, v)`，否则 UI 不同步。
- 每次全量轮询前先判 `fetching` 防重入；巴法云一次轮询 = 3 数据主题 + 2 控制主题共 5 个 GET，间隔不宜低于 3s。

## 总结

App 已完成三平台接入与双页签改造（提交 `3877449`），加密与 OneNET 链路经实测/对拍验证；阿里云、巴法云为格式级验证，待真实凭据在真机走通完整读写。后续可补 tabBar 图标、按标识符自动发现物模型属性、历史曲线页。

## 参考

- 巴法云设备接口官方文档：<https://cloud.bemfa.com/docs/src/api_device.html>
- OneNET 物模型 API（仓库内 demo 所用）：`iot-api.heclouds.com/thingmodel/*`
- 本仓库 README（凭据获取指引）：gitee `YYM642443594/ApplicationSoftware` 根目录
