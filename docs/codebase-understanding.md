# Logseq 代码库理解

本文档记录对 Logseq 代码库的理解和关键机制，便于后续开发和维护。

## 目录

- [核心架构](#核心架构)
- [关键机制](#关键机制)
- [开发流程](#开发流程)
- [常见问题](#常见问题)
- [代码导航](#代码导航)

---

## 核心架构

### 技术栈

- **前端框架**: ClojureScript + React (Rum)
- **构建工具**: Shadow CLJS
- **数据库**: Datascript (内存数据库)
- **开发服务器**: 自定义 Node.js 服务器 (`scripts/dev-server.js`)

### 目录结构

- `src/main/frontend/` - 前端核心代码
- `src/electron/` - Electron 桌面应用代码
- `static/` - 构建输出目录
- `resources/` - 静态资源
- `scripts/` - 开发脚本

---

## 关键机制

### 1. 输入与保存机制

#### 防抖（Debounce）机制

Logseq 使用防抖机制优化输入性能，**不会**在每次输入字符时都触发保存。

**实现位置**: `src/main/frontend/handler/editor.cljs:1852-1869`

**工作原理**:
- 每次输入都会更新 UI 状态
- 清除之前的定时器，设置新的 500ms 定时器
- 只有在**停止输入 500ms 后**才会触发保存

**流程示例**:
```
输入 T → 设置 500ms 定时器
输入 h → 清除旧定时器，设置新 500ms 定时器
输入 i → 清除旧定时器，设置新 500ms 定时器
输入 s → 清除旧定时器，设置新 500ms 定时器
停止输入 500ms → 触发一次保存流程
```

#### 保存流程

保存时会触发以下操作（按顺序）:

1. **计算路径引用** (`pipeline.cljs:93`)
   - 分析内容中的块引用和页面链接
   - 建立索引关系

2. **保存到数据库** (`editor.cljs:359`)
   - 将内容写入 Datascript 数据库
   - 更新块实体

3. **刷新 React 组件** (`react.cljs:351`)
   - 刷新最近页面列表 (`:kv :recent/pages`)
   - 刷新当前页面块列表 (`:frontend.db.react/page-blocks`)
   - 刷新自定义查询（NOW、NEXT、scheduled-deadline 等）

4. **重新绑定快捷键** (`shortcut/core.cljs:184`)
   - 根据内容变化更新快捷键上下文

### 2. 响应式查询系统

**位置**: `src/main/frontend/db/react.cljs`

- 使用 Datascript 的响应式查询机制
- 当数据库事务发生时，自动刷新相关查询结果
- 支持自定义查询和键值查询

### 3. 文件系统监听

**位置**: `src/main/frontend/fs/watcher_handler.cljs`

- 监听文件变化（添加、修改、删除）
- 自动重新加载 `custom.css`
- 同步文件系统与数据库状态

### 4. 图谱存储机制

#### 双层存储架构

Logseq 使用双层存储架构来管理图谱数据：

1. **实际数据目录**（源数据）
   - 用户通过"打开文件夹"选择的目录
   - 存储所有 Markdown/Org 文件、配置文件等
   - 这是唯一的数据源，可备份和同步

2. **缓存目录**（性能优化）
   - 桌面版：`~/.logseq/graphs/` 目录下的 `.transit` 文件
   - Web 版：浏览器的 IndexedDB
   - 存储序列化的 Datascript 数据库，用于快速启动

**关键文件**:
- `src/main/frontend/db/persist.cljs` - 图谱持久化操作
- `src/electron/electron/handler.cljs:220-296` - Electron 缓存管理
- `src/main/frontend/idb.cljs` - IndexedDB 操作（Web 版）

#### 路径编码机制

图谱路径在缓存文件名中被编码：

**编码规则** (`src/electron/electron/handler.cljs:206-211`):
- `/` → `++`
- `:` → `+3A+`

**解码规则** (`src/electron/electron/handler.cljs:213-218`):
- `++` → `/`
- `+3A+` → `:`

**示例**:
```
实际路径: /Users/daihua/Library/Mobile Documents/iCloud~com~logseq~logseq/Documents/alexpersonalNew20241028
repo-url: logseq_local_/Users/daihua/Library/Mobile Documents/iCloud~com~logseq~logseq/Documents/alexpersonalNew20241028
缓存文件名: logseq_local_++Users++daihua++Library++Mobile++Documents++iCloud~com~logseq~logseq++Documents++alexpersonalNew20241028.transit
```

#### 如何记住上次打开的图谱

程序通过 **localStorage** 记住上次打开的图谱：

1. **保存机制** (`src/main/frontend/state.cljs:844-850`):
   - 当用户打开图谱时，调用 `set-current-repo!`
   - 将 repo-url 保存到 localStorage 的 `:git/current-repo` 键

2. **恢复机制** (`src/main/frontend/state.cljs:25-28`):
   - 应用启动时从 localStorage 读取 `:git/current-repo`
   - 从 repo-url 提取实际目录路径（`config/get-repo-dir`）
   - 如果缓存存在，快速恢复；如果不存在，从实际目录重新解析

3. **localStorage 存储位置**:
   - **Electron 桌面版**:
     - macOS: `~/Library/Application Support/Logseq/Local Storage/leveldb/`
     - Windows: `%APPDATA%\Logseq\Local Storage\leveldb\`
     - Linux: `~/.config/Logseq/Local Storage/leveldb/`
   - **Web 版**: 浏览器的用户数据目录（按浏览器不同）

**关键点**:
- 即使删除缓存文件，程序仍能知道上次打开的目录（通过 localStorage）
- 缓存文件缺失时，程序会从实际数据目录重新解析文件重建数据库
- 缓存是性能优化，不是数据源；实际数据目录才是唯一的数据源

#### 桌面版 vs Web 版的存储差异

**桌面版（Electron）**:
- 缓存：`~/.logseq/graphs/` 目录下的 `.transit` 文件
- 实际数据：用户选择的目录（可以是 iCloud 等）
- 使用文件系统 API

**Web 版**:
- 缓存：IndexedDB（`src/main/frontend/idb.cljs`）
- 实际数据：通过 File System Access API 访问（需要用户授权）
- 受浏览器安全模型限制

**为什么不同**:
- 桌面版有完整文件系统访问权限，适合文件存储
- Web 版受浏览器安全限制，只能使用 IndexedDB 和 File System Access API
- 这是基于平台能力的合理设计，不是缺陷

---

## 开发流程

### 在 Windows 和 macOS 上运行开发版

Logseq 支持在同一套源代码下在 Windows 和 macOS 上运行开发版，无需构建发行版。

#### 命令区别

- **`yarn watch`**: Web 版开发
  - 编译 ClojureScript（`:app` 和 `:electron`）
  - 启动开发服务器（`http://localhost:3001`）
  - 用于浏览器开发

- **`yarn electron-watch`**: Electron 桌面版开发
  - 编译 ClojureScript（`:app` 和 `:electron`）
  - 使用 Electron 特定配置（`asset-path: "./js"`）
  - **不启动**开发服务器
  - 用于桌面应用开发

#### 运行步骤

**Electron 桌面版开发**（Windows 和 macOS 通用）:

1. **终端 1 - 启动编译监听**:
   ```bash
   yarn electron-watch
   ```
   等待看到 `Build Completed.` 消息

2. **终端 2 - 启动 Electron 应用**:
   ```bash
   yarn dev-electron-app
   ```

**Web 版开发**:

```bash
yarn watch
```
然后访问 `http://localhost:3001`

#### 注意事项

- Electron 窗口默认设置为 `show: false`，会在 `ready-to-show` 事件触发时自动显示
- 如果窗口未显示，检查 Dock（macOS）或任务栏（Windows）中的 Logseq 图标
- 开发版使用 `static/` 目录作为资源目录
- 代码修改后会自动重新编译，需要手动重启 Electron 应用

### 开发服务器

**位置**: `scripts/dev-server.js`

**功能**:
- 处理 MIME 类型（特别是 `.mjs` 文件）
- 正确解码 URL 编码的路径（如 `Inter%20(web)` → `Inter (web)`）
- 提供静态文件服务

**关键修复**: 添加了 `decodeURIComponent` 来处理带空格的字体文件路径

### 字体文件处理

**位置**: `gulpfile.js:82-83`

- 从 `node_modules/inter-ui/Inter (web)/` 复制字体文件到 `static/css/Inter (web)/`
- CSS 文件 (`inter.css`) 使用相对路径引用字体

---

## 常见问题

### 问题 1: 字体文件 404 错误

**症状**: 控制台出现 `GET http://localhost:3001/css/Inter%20(web)/Inter-Regular.woff2 404` 错误

**原因**: 开发服务器未正确解码 URL 编码的路径

**解决方案**: 在 `scripts/dev-server.js` 的 `handleRequest` 函数中添加 URL 解码:
```javascript
filePath = decodeURIComponent(filePath);
```

**相关文件**:
- `scripts/dev-server.js:76-86`
- `gulpfile.js:82-83`
- `static/css/inter.css`

### 问题 2: 控制台日志过多

**症状**: 输入时控制台出现大量性能日志

**说明**: 这是开发模式的正常行为，用于性能分析
- `refresh!` - React 组件刷新时间
- `Compute path refs` - 路径引用计算时间
- `Save block` - 块保存时间

**注意**: 这些日志在开发模式下有助于性能优化，生产构建中会被禁用

---

## 代码导航

### 核心文件

| 功能 | 文件路径 | 说明 |
|------|---------|------|
| 输入处理 | `src/main/frontend/handler/editor.cljs` | 处理用户输入和保存逻辑 |
| 响应式查询 | `src/main/frontend/db/react.cljs` | 响应式查询系统 |
| 路径引用计算 | `src/main/frontend/modules/outliner/pipeline.cljs` | 计算块之间的引用关系 |
| 快捷键管理 | `src/main/frontend/modules/shortcut/core.cljs` | 快捷键绑定和处理 |
| 文件监听 | `src/main/frontend/fs/watcher_handler.cljs` | 文件系统变化监听 |
| 图谱持久化 | `src/main/frontend/db/persist.cljs` | 图谱缓存保存和恢复 |
| 图谱配置 | `src/main/frontend/config.cljs` | 图谱路径处理、repo-url 转换 |
| Electron 缓存 | `src/electron/electron/handler.cljs` | 桌面版缓存文件管理 |
| IndexedDB | `src/main/frontend/idb.cljs` | Web 版数据存储 |
| 开发服务器 | `scripts/dev-server.js` | 开发环境 HTTP 服务器 |
| 构建配置 | `gulpfile.js` | 资源复制和构建任务 |
| Electron 窗口 | `src/electron/electron/window.cljs` | 窗口创建和显示逻辑 |

### 开发命令

| 命令 | 用途 | 说明 |
|------|------|------|
| `yarn watch` | Web 版开发 | 编译代码 + 启动开发服务器 |
| `yarn electron-watch` | Electron 开发 | 仅编译代码（不启动服务器） |
| `yarn dev-electron-app` | 启动 Electron | 运行开发版桌面应用 |

### 关键函数

- `edit-box-on-change!` - 输入框变化处理（防抖）
- `save-current-block!` - 保存当前块
- `refresh!` - 刷新响应式查询
- `compute-block-path-refs` - 计算路径引用
- `set-current-repo!` - 设置当前图谱并保存到 localStorage
- `get-repo-dir` - 从 repo-url 提取实际目录路径
- `sanitize-graph-name` / `graph-name->path` - 路径编码/解码
- `restore-graph!` - 从缓存恢复数据库

---

## 待补充内容

- [ ] 数据库事务流程
- [ ] 插件系统架构
- [ ] 渲染机制
- [ ] 性能优化策略
- [ ] 其他常见问题

## 存储相关

### 重要目录位置总结

| 类型 | 位置 | 说明 |
|------|------|------|
| 缓存目录（桌面版） | `~/.logseq/graphs/` | 序列化的数据库缓存（.transit 文件） |
| 实际数据目录 | 用户选择的目录 | Markdown/Org 文件、配置文件等 |
| localStorage（桌面版） | `~/Library/Application Support/Logseq/Local Storage/leveldb/` (macOS) | 存储 repo-url 等应用状态 |
| IndexedDB（Web 版） | 浏览器用户数据目录 | Web 版的图谱缓存 |
| 搜索索引 | `<userData>/search/` | 全文搜索索引 |

### 数据恢复策略

1. **缓存文件缺失**:
   - 从 localStorage 读取 repo-url
   - 从 repo-url 提取实际目录路径
   - 从实际目录重新解析文件重建数据库

2. **localStorage 缺失**:
   - 无法自动恢复上次打开的图谱
   - 需要用户重新选择目录

3. **实际数据目录缺失**:
   - 程序会检测并提示用户
   - 缓存文件无法单独使用（需要实际数据）

---

*最后更新: 2025-01-XX*

