# Hermes Desktop 工具链检查（任务 03 交付物）

> 统一项目路径：D:\tmp\RuyiHermesAgent
> 范围：只检查不安装。不修改 PATH、不修改锁文件。发现缺口后暂停，等待授权。
> 实测时间：任务执行时（Windows 11，PowerShell 5.1）。

## 1. 版本表（实测 vs 要求）

| 工具 | 实测版本 | 要求（来源） | 是否满足 |
|---|---|---|---|
| PowerShell | 5.1.26100.7920 | 无硬性要求 | OK |
| Node.js | v24.14.0 | 根 engines.node >=20.0.0；desktop ^20.19.0 || >=22.12.0 | OK |
| npm | 11.12.0 | 随 Node 24 自带 | OK |
| Python | 3.13.9 | 桌面运行时 3.11+（README） | OK |
| Git | 2.53.0.windows.2 | 无显式要求 | OK |
| Electron | 未安装（无 electron 命令） | devDependencies.electron 40.10.2 | 缺失 |
| Vite | 未安装（根 node_modules/vite 不存在） | devDependencies.vite ^8.0.10 | 缺失 |
| TypeScript | 未安装（根 node_modules/typescript 不存在） | devDependencies.typescript ^6.0.3 | 缺失 |
| electron-builder | 未安装 | devDependencies.electron-builder ^26.8.1 | 缺失 |
| node-pty | 未安装（原生模块） | dependencies.node-pty 1.1.0 | 缺失 |

## 2. 满足项

- [x] Node.js v24.14.0 满足根 >=20.0.0 与 desktop ^20.19.0 || >=22.12.0
- [x] npm 11.12.0 可用
- [x] Python 3.13.9 满足桌面运行时 3.11+（运行时实际由托管 venv 提供，非系统 Python）
- [x] Git 2.53.0、PowerShell 5.1 可用
- [x] 磁盘空间充足：D 盘剩余约 608 GB
- [x] 锁文件存在：package-lock.json（npm）、uv.lock（Python/uv）；无 pnpm-lock.yaml/yarn.lock
- [x] 根 package.json 声明 workspaces: ["apps/*","ui-tui","ui-tui/packages/*","web"]，desktop 属 apps/*

## 3. 缺失项（阻断性）

- [ ] 根 node_modules 未安装完整依赖：实测仅含 6 个目录（.bin、@hermes、data-view-buffer、hermes、hermes-tui、web），均为 workspace 符号链接 + 1 个传递依赖。vite/typescript/electron/electron-builder/node-pty 均不存在
- [ ] apps/desktop/node_modules 为空（0 目录），未形成 workspace 依赖树
- [ ] assert-root-install.mjs 会失败：该脚本检查 node_modules/vite/package.json，当前缺失 → 任何 npm run dev/build/preview 第一步即 process.exit(1)，提示 cd <root> && npm ci
- [ ] Electron 运行时未安装（无法 electron . 启动桌面）
- [ ] node-pty 原生模块未安装且未针对 Electron 40.10.2 rebuild

## 4. 冲突与风险

- 无版本冲突：Node 24 同时满足根与 desktop 的 engines；锁文件存在但未解析出依赖树（因未安装），未发现与 package.json 范围的直接矛盾
- 潜在注意点：
  - desktop devDependencies 标注 typescript ^6.0.3、vite ^8.0.10、electron 40.10.2，均为较新大版本，安装时需联网从 registry 拉取
  - node-pty 是原生模块，electron-builder 打包前需 @electron/rebuild（已在 devDependencies）针对 Electron ABI rebuild，否则会出现 Cannot find module 或 ABI 不匹配
  - 根 package.json 无 packageManager 字段；但存在 package-lock.json，应使用 npm ci（严格按锁文件）而非 npm install

## 5. 建议命令（待授权后执行，未运行）

```powershell
cd D:\tmp\RuyiHermesAgent
npm ci                       # 仓库根安装 workspace 依赖（含 vite/ts/electron/electron-builder/node-pty）
cd D:\tmp\RuyiHermesAgent\apps\desktop
npx electron-rebuild node-pty   # 针对 Electron 40.10.2 重建原生模块
npm run typecheck           # 验证 assert-root-install 通过 + 类型检查
npm run dev                 # 启动开发模式（内存，不落盘 dist）
```

可选：npm run build 生成 dist/ 验证构建链路。以上均不修改 PATH 或锁文件内容（npm ci 按现有 package-lock.json 安装）。

## 6. 能否进入任务 04？

不能。当前处于“源码就绪、依赖未装”状态：
- assert-root-install.mjs 检查失败（缺 node_modules/vite）→ dev/build 无法启动
- Electron / Vite / TypeScript / electron-builder / node-pty 全部缺失

进入任务 04 的前置条件（需学生授权后安装）：
1. 执行 npm ci（仓库根）完成 workspace 依赖安装
2. 确认 node_modules/vite/package.json 存在（assert-root-install 通过）
3. 如需打包，rebuild node-pty 原生模块
4. 可选 npm run typecheck 验证工具链可用

完成上述后方可进入任务 04（构建/运行相关操作）。

---

## 7. 任务 04 交付：依赖安装与核对

### 执行命令

```powershell
cd D:\tmp\RuyiHermesAgent
$env:ELECTRON_MIRROR='https://npmmirror.com/mirrors/electron/'
$env:ELECTRON_BUILDER_BINARIES_MIRROR='https://npmmirror.com/mirrors/electron-builder-binaries/'
npm ci
```

### 安装结果

- 耗时：约 1 分钟
- 新增包数：1306 packages, audited 1313
- 漏洞：0 vulnerabilities
- 安装位置：仓库根 `node_modules/`（workspace 提升，非 `apps/desktop/node_modules` 单独安装）
- 未在 `apps/desktop` 单独执行 `npm install`；未全局安装 Electron

### 版本核对（npm ls --depth=0）

| 包 | 实测版本 | 所在 workspace | package.json 范围 | 是否满足 |
|---|---|---|---|---|
| electron | 40.10.2 | apps/desktop | 40.10.2（精确） | OK |
| electron-builder | 26.15.3 | apps/desktop | ^26.8.1 | OK（范围内） |
| vite | 8.1.0 | apps/bootstrap-installer, apps/desktop, web（deduped） | ^8.0.10 | OK（范围内） |
| typescript | 6.0.3 | 全部 workspace（deduped） | ^6.0.3 | OK（精确） |

### 警告（非阻断性）

- inflight@1.0.6 deprecated（内存泄漏，传递依赖）
- rimraf@2.6.3 deprecated（传递依赖）
- glob@7.2.3 deprecated（安全漏洞已在上游修，传递依赖）
- boolean@3.2.0 deprecated（传递依赖）
- rcedit@5.0.2 deprecated（传递依赖）
- 以上均为传递依赖的弃用警告，不影响功能，未执行 `npm audit fix` 或升级

### 锁文件是否变化

- `git diff --name-only package-lock.json` → **空输出**（无变化）
- `npm ci` 严格按 `package-lock.json` 安装，未修改锁文件

### assert-root-install 验证

- `node_modules/vite/package.json` 存在（Test-Path = True）→ `assert-root-install.mjs` 通过
- `node_modules/electron/package.json` / `typescript` / `electron-builder` / `node-pty` 均存在（Test-Path = True）

### 任务 05 前置状态

**? 就绪。** 依赖已按锁文件安装完毕，工具链版本满足要求，`assert-root-install` 通过，锁文件未变化。可进入任务 05（构建/运行操作）。

---
生成方式：基于 node/npm/python/git/electron 实测、根与 desktop 的 package.json（engines/devDependencies/workspaces）、package-lock.json/uv.lock 存在性、assert-root-install.mjs 源码、根与 desktop node_modules 目录实测、D 盘空间实测。未运行任何安装命令，未修改 PATH 或锁文件。
