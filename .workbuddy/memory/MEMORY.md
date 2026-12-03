# 项目长期记忆 · 我的待办（Electron 桌面应用）

> 仅记录跨会话仍需遵守的约定与事实；每日进展写在 `YYYY-MM-DD.md`。

## 技术栈与结构

- Electron 31 + 原生 HTML/CSS/JS（无框架）。入口 `src/main.js`，预加载 `src/preload.js`（主窗口）、`src/preload-capsule.js`（桌面胶囊）。
- 数据层 `src/renderer/js/storage.js` 读写 `%APPDATA%/我的待办/data.json`（`createStorage(filePath)` 返回 `{load, save, filePath}`），损坏容错返回空数据。
- 纯逻辑模块必须 **Node / 浏览器双端导出**（`module.exports` + `window.X`），且主进程用到的纯函数放在 `src/*.js`（如 `capsule-math.js`），不依赖 DOM/Electron。
- 主进程模块如需 `electron`，应把 `electron` 作为**可注入参数**（如 `setupAppMenu(options, electron)`），方便 Node 测试。

## 界面

- `src/renderer/index.html` 结构：`.sidebar`（品牌区 → `.nav` → `.sidebar-foot`） + `.main > .main-inner > .page-shell > #view-*`。
- 样式全部集中在 `src/renderer/css/style.css`，采用令牌化设计系统（颜色 / 阴影 / 圆角 / 缓动 / 渐变，`:root` 内定义），新增样式优先复用令牌，勿写死颜色。
- **三套主题**：`<html data-theme="light|dark|glass">`，浅色令牌写在 `:root`（即默认），深色/毛玻璃各自用 `:root[data-theme="dark"|"glass"]` 整块覆盖。逻辑在 `src/renderer/js/theme.js`（双端导出，纯逻辑不持颜色），选中的主题存 `settings.theme`。
  - 组件级令牌（`--check-border` / `--input-bg` / `--card-hairline` / `--mask` / `--ring-*` / `--panel-bg` / `--empty-*` …）是为了消灭"写死颜色"，**新写样式一律用令牌**，否则深色/毛玻璃下会露白。
  - 毛玻璃靠 `body::before` 铺 `--wallpaper`（自带夜空，不依赖桌面），侧栏/卡片用 `backdrop-filter`；`.app` 必须 `position:relative; z-index:1` 压在壁纸层之上。
  - 主题切换器是 `.topbar > .theme-switch`（主区右上角、`.page-shell` 之前），三个视图都常驻；`.page-shell` 的 `min-height` 已按多出的工具条调成 `calc(100vh - 132px)`。

- 胶囊样式独立在 `src/renderer/css/capsule.css`。
- 胶囊窗口只有两态：**收起 184×56**、**展开 312×(62+面板高)**（= 6 内边距 + 胶囊 44 + 6 间距 + 面板 + 6）。布局全部走 `capsule-math.resolveExpanded()`，**不要在外面另写一套坐标**；面板高度由渲染层 `panel.offsetHeight` 实测后随 IPC 上报，主进程不猜高度。
- 窗口展开/收起期间，胶囊在屏幕上的绝对位置必须不变（靠 `body.cap-right` 的 `align-self` 换边 + 主进程算出的 `capsuleInset`）。**任何会移动胶囊的操作（拖拽前）都必须先收起面板**。

## 测试约定（重要）

- `npm test` 跑 `test/all.js`，按顺序 require 各 phase。**异步测试必须导出 Promise**（`module.exports = run`）供 all.js 顺序 await；不要直接 `process.exit()`（会截断后续测试）。
- 渲染层测试：`JSDOM.fromFile(..., {resources:'usable', runScripts:'dangerously'})` + `beforeParse` 注入假 `electronAPI`。
- 主进程测试：`Module._load` 拦截返回伪 `electron`（`FakeBrowserWindow` / 假 `screen` / 假 `ipcMain`），可真实执行 `src/main.js` 做编排验证。
- **保留契约**：`#new-todo`、`#f-title/#f-date/#f-note/#m-save/#m-cancel`、`#todo-search`、`.filter[data-f]`、`.todo-row`、`[data-act="toggle|edit|del"]`、`.cal-cell[data-key]`、`.cal-dot`、`.cal-count`、`#cal-add`、`[data-act="cal-del"]`、`#pomo-time`、`#sw-time`、`#status-bar`、`.nav-item[data-view]` 等 id/class 被测试依赖，改 UI 时不得改名。

## 系统资源面板约定

- 采集逻辑集中在 `src/sysinfo.js`（主进程，全部依赖可注入）；文案格式化在 `src/sysinfo-format.js`（双端导出，渲染层挂 `window.CapsuleFormat`）。**新增展示口径时改 format 文件，不要在 UI 里拼字符串**。
- CPU 必须**两次采样求差值**，首帧无基准一律显示 `--`（注意 `Number(null)===0` 的坑）。
- 磁盘用 `fs.statfsSync`（0 子进程开销）；「只固定硬盘」靠 `fsutil fsinfo drivetype` 判型（中文系统输出是 GBK，需 `TextDecoder('gbk')` 解码；判型失败保守保留盘符）。盘符清单缓存 60s。
- 内存口径用 `os.freemem()`（不含 Windows 待机/缓存），比任务管理器低几个百分点 —— **用户已确认接受**，换取零子进程开销。
- 采集**只在面板展开期间运行**，`capsule:panel {open:false}` / 打开主界面即停止；不要在后台常驻定时器。

## 构建与交付

- 打包用 **`npm run pack:portable`**（离线复用 `node_modules/electron/dist`，产出 `dist/我的待办.exe`）；`npm run build` 需联网拉 GitHub 资源，在本机不可用。
- 重新打包前必须先关闭运行中的实例，否则 dist 被锁（EBUSY）。
- 每次改完功能后重建 exe，phase9 会校验打包产物是否已包含新模块。

## 用户偏好

- 一次只推进一个问题：每个问题先实现、再补对应自动化测试、跑通全绿后再进入下一个，最后统一交给用户验收。
- 用户会用截图反馈 UI 细节，偏好简短确认 + 变更清单（项目符号/表格）。
