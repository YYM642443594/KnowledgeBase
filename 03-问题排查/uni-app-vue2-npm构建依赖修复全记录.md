---
title: uni-app-vue2 npm构建依赖修复全记录
created: 2026-11-29
updated: 2026-11-29
tags: [uni-app, npm, 排查, 工具链]
source: 原创
---

# uni-app-vue2 npm构建依赖修复全记录

## 现象

uni-app vue2 项目（HBuildTestDemo）绕开 HBuilderX 用 npm CLI 构建 H5，构建链完全断裂，症状轮换出现：

- `TypeError: Invalid Version: `（空版本号）——npm 安装快速失败
- 大量 `Cannot find module 'X'` 轮换出现：webpack、launch-editor、shell-quote、copy-webpack-plugin/package.json、glob-parent、babel-plugin-import、url-loader、i18n、webpack-uni-pages-loader/package.json……
- `Module parse failed: Export 'recyclableRender' is not defined`——编译产物缺变量声明
- `TypeError: Expected a string`——uni error-reporting 处理器在 pathToRegexp(undefined) 二次崩溃，吞掉真实错误（exit=7）
- `命令行太长`——cmd.exe 参数超长（semver 范围数组被展开进命令行）

## 原因（多层叠加）

1. **npm 多实例并发互杀**：网关反复重启杀死前台 npm，重试产生多实例互抢锁 → 半截包（package.json 在、main 文件缺）+ 损坏锁文件（空版本条目、条目缺失）。
2. **--no-save 模式的 extraneous 清理**：`npm install <pkg>` 的 ideal tree 不含历史手动包，reconcile（removed 19/15/188）反复清掉散装手装包——修一个被清两个，永不收敛。
3. **uni-template-compiler 版本戳不匹配**：裸稳定版 2.0.0 与插件 3061 戳的编译产物不一致，缺 `recyclableRender` 声明而 pages-loader 无条件 `export {...recyclableRender...}`。
4. **CLI 模式 UNI_CLI_CONTEXT 时序**：uni error-reporting 的 uncaughtException 处理器对 `pathToRegexp(process.env.UNI_CLI_CONTEXT=undefined)` 调 v1 escape-string-regexp（非字符串直接 throw），二次崩溃吞掉原始异常。
5. **PowerShell 5.1 无 BOM UTF-8 .ps1**：中文注释被按 GBK 误读破坏引号 → 整脚本解析失败（0 个命令执行）。
6. **cmd.exe ^ 转义**：`npm view "pkg@^5.0.0"` 的 ^ 被吞 → 范围丢失 → 返回全量版本列表（逗号串）→ 数组展开进命令行 → `命令行太长`。
7. **node_modules 内嵌 .git 残留**：模板克隆的隐藏 .git 未被 Get-ChildItem（不带 -Force）显示 → git 记为 gitlink（160000）未入库真实文件。

## 解决方案（最终形态）

1. **依赖全量钉死进 package.json devDependencies**（约 70 个精确版本）：webpack@4.46.0 工具链 + @dcloudio 3061 戳全家桶 + postcss@7.0.36 顶层钉死 + 手动包全部转正。改动依赖永远先改 package.json 再 `npm install`，绝不用 `--no-save` 散装安装。
2. **删除损坏锁文件后单次裸 `npm install` 收敛**（added 31 removed 1 changed 4，树稳定不再互删）。
3. **两个 node_modules 补丁（脚本化，npm install 后必须重新应用）**：
   - `patch-errreport.js`：uni error-reporting 的 unhandledRejection/uncaughtException 处理器改为打印原始异常并退出（不再走遥测上报路径，真实错误完整暴露）。
   - `patch-templateloader.js`：uni 魔改 vue-loader 的 templateLoader 在 export 行前补 `var recyclableRender/var components` 声明（编译器不生成时避免 Export not defined；var 重复声明合法，编译器已生成时无害）。
4. **postcss 双版本布局**：顶层 postcss@7.0.36（uni 插件/postcss-import@12/autoprefixer@9 用）+ css-loader 内嵌 postcss@8.5.6（css-loader@5 用）。`repair-all.ps1` 自动检查修复此布局。
5. **@dcloudio 全家桶钉同一戳**（2.0.2-3061420221215001，npmmirror 证实各包均有此戳）。
6. **静态服务 serve-h5.js**（SPA fallback）分离进程跑 8123 端口。
7. **诊断手段沉淀**：verify.js（main 入口级完整性校验：package.json 可解析 + main/exports/index.d.ts 候选存在性，@types 包按 .d.ts 判定、exports 风格包按 exports 字段判定）；compute-missing.js + fetch-missing.ps1（锁对账 + 批量 tarball 补齐，跳过 fsevents/parcel 非 win32 平台包）；repair-loop.js（构建 → 解析 Cannot find module → 按锁版本或最新稳定版 tarball 补装 → 重试，最多 15 轮）。
8. **抗中断执行**：全部长任务走 `Start-Process` 分离进程 + 日志轮询（网关重启杀 exec 会话进程树但杀不死分离进程）。

## 预防措施

1. 依赖改动永远写进 package.json 再 npm install；绝不用 --no-save 装包；绝不并行多个 npm 实例。
2. 构建脚本与长安装一律分离进程（Start-Process + 日志轮询），防运行环境重启中断。
3. .ps1 脚本用纯 ASCII 或 UTF-8 BOM（PowerShell 5.1 对无 BOM UTF-8 按 ANSI 解析）。
4. 完整性校验查 main 入口而非仅 package.json 存在性；@types 包按 index.d.ts 判定；exports 风格包按 exports 字段判定。
5. node_modules 补丁脚本化并在工具 README 声明 npm install 后必须重新应用。
6. git 添加目录前检查内嵌 .git（gitlink 陷阱：`git status` 显示 `160000 tools/xxx` 即为命中）。
7. PowerShell 杀进程时过滤串不得出现在自身命令行（会自杀会话），排除 `$PID`。

## 成果

- 构建成功 exit=0（DONE Build complete，dist/build/h5 就绪），产物 index.html 内容正确（uni-app H5 页面）。
- 静态服务 http://localhost:8123 HTTP 200（SPA fallback）。
- 工具链入库 `tools/h5-preview/`（app/package.json 钉定清单 + 12 个可复用脚本 + README 用法说明 + app/.gitignore）。

## 参考

- uni-preset-vue 官方模板（vue2 CLI 依赖基线）：https://github.com/dcloudio/uni-preset-vue
- npmmirror 镜像（@dcloudio 各包版本戳查询）：https://registry.npmmirror.com/@dcloudio/uni-cli-shared
- 巴法云 HTTP API（预览端数据源之一）：https://cloud.bemfa.com/docs/src/api_device.html
