# Hermes Desktop 构建产物分析（任务 02 交付物）

> 统一项目路径：`D:\tmp\RuyiHermesAgent`
> 范围：**只读**分析。不修改文件，不把不存在的 `dist`/`release` 描述为已构建。
> 实测状态（任务执行时）：`apps/desktop/dist`、`apps/desktop/release`、`apps/desktop/build` **均不存在**；`apps/desktop/node_modules` 存在（依赖已装）。`package.json` 的 `main` 指向 `dist/electron-main.mjs`（尚未生成）。

---

## 1. 目录地图（apps/desktop）

| 路径 | 类别 | 说明 |
|---|---|---|
| `apps/desktop/src/` | **源码** | React 渲染进程（TS/TSX）：main.tsx、app/、hermes.ts、store/、lib/… |
| `apps/desktop/electron/` | **源码** | Electron 主进程（TS）：main.ts、preload.ts、backend-command.ts、update-*.ts…（含 *.test.ts） |
| `apps/desktop/scripts/` | **源码/工具** | 构建与开发脚本（.mjs/.ts）：bundle-electron-main、run-electron-builder、before-pack、notarize、各类 measure/profile 脚本、*.test.mjs |
| `apps/desktop/assets/` | **源码（静态资源）** | 应用图标：icon.icns / icon.ico / icon.png（被 electron-builder `icon` 引用，打包进产物） |
| `apps/desktop/public/` | **源码（静态资源）** | 渲染进程公共资源：hermes.png、apple-touch-icon.png、ds-assets/、hermes-frames/、nous-girl.jpg（被 `files` 打包进 asar） |
| `apps/desktop/pr-assets/` | **源码（资源）** | PR/发布用截图与素材，不参与运行时 |
| `apps/desktop/index.html` | **源码** | Vite 渲染进程 HTML 入口 |
| `apps/desktop/vite.config.ts` | **源码** | Vite 配置（renderer 构建 + dev server :5174） |
| `apps/desktop/tsconfig.json` / `tsconfig.electron.json` | **源码（配置）** | TS 配置 |
| `apps/desktop/eslint.config.mjs` / `.prettierrc` / `components.json` | **源码（配置）** | Lint/格式化/组件配置 |
| `apps/desktop/README.md` / `DESIGN.md` | **源码（文档）** | 文档 |
| `apps/desktop/package.json` | **源码（配置）** | 脚本与依赖清单（见第 3 节） |
| `apps/desktop/node_modules/` | **依赖（第三方）** | 已安装；来自仓库根 `npm install`（workspace 链接 apps/desktop、web、apps/shared）。**非源码、非产物** |
| `apps/desktop/dist/` | **构建产物（缺失）** | 由 `build` 生成：renderer（vite build）+ `electron-main.mjs`/`electron-preload.js`（esbuild）。**当前不存在** |
| `apps/desktop/build/` | **开发/中间产物（缺失）** | 被 `.gitignore` 忽略（`apps/desktop/build/`）；当前不存在 |
| `apps/desktop/release/` | **发布产物（缺失）** | electron-builder 输出目录（`build.directories.output: "release"`）。**当前不存在** |
| `apps/desktop/demo/` | **运行时产物（忽略）** | 录制 demo 的 `*.txt` 输出，`.gitignore` 忽略 |

### apps/shared（被 desktop 与 web 共用的框架无关客户端）
- `apps/shared/src/index.ts`、`json-rpc-gateway.ts`、`websocket-url.ts` — **源码**
- 在 desktop 的 `package.json` 中以 `"@hermes/shared": "file:../shared"` 链接；vite 别名 `@hermes/shared` → `../shared/src`。**本身不产生独立产物**，被 desktop 的 renderer bundle 内联。

---

## 2. 脚本 → 产物映射（package.json scripts）

| 脚本 | 命令链 | 输入 | 输出（产物） | 产物类别 |
|---|---|---|---|---|
| `dev` | `concurrently dev:renderer + dev:electron` | src/、electron/ | 无文件产物；Vite dev server(:5174) + 内存中 bundle 的 electron 主进程 | **开发模式**（不落盘 dist） |
| `dev:renderer` | `assert-root-install` → `vite --port 5174` | src/ | 内存 HMR 服务；无 dist | 开发产物（临时） |
| `dev:electron` | `wait-on :5174` → `bundle-electron-main.mjs --dev` → `electron .` | electron/*.ts | 内存 dev bundle（不写 dist，除非显式）；运行 electron | 开发模式 |
| `build` | `assert-root-install` → `write-build-stamp` → `tsc -b` → `vite build` → `bundle-electron-main.mjs` → `stage-native-deps` | src/、electron/、shared/ | `dist/`（renderer + `electron-main.mjs` + `electron-preload.js`）+ `build/install-stamp.json` | **构建产物** |
| `postbuild` | `assert-dist-built.mjs` | — | 校验 dist 已生成（断言，不产文件） | 校验 |
| `pack` | `build` + `builder --dir` | dist/ | `release/` 下**未打包**的 app 目录（无安装器） | **发布产物（unpacked）** |
| `dist` | `build` + `builder` | dist/ | `release/` 下按当前平台默认 target 的安装器 | **发布产物** |
| `dist:win` | `build` + `builder --win` | dist/ | `release/Hermes-<ver>-win-<arch>.<ext>`（nsis/msi，见 build.win） | **发布产物（Windows）** |
| `dist:win:nsis` / `dist:win:msi` | `build` + `builder --win nsis|msi` | dist/ | 对应 NSIS / MSI 安装器 | 发布产物 |
| `dist:mac` / `dist:linux` | 同构（--mac / --linux） | dist/ | macOS（dmg/zip）/ Linux（AppImage/deb/rpm） | 发布产物 |
| `start` | `build` + `electron .` | dist/ | 运行已构建的 app（不生成安装器） | 运行已构建产物 |
| `typecheck` | `tsc -p . --noEmit` | src/、electron/ | 无文件 | 校验 |
| `lint` / `lint:fix` / `fmt` / `fix` | eslint / prettier | src/、electron/ | 无文件（可能改写源码） | 校验/格式化 |
| `test:ui` | `vitest run --environment jsdom` | src/ | 无文件 | 测试 |
| `test:desktop*` | `scripts/test-desktop.mjs` / `node --test electron/*.test.ts` | electron/、scripts/ | 无文件 | 测试 |
| `preview` | `vite preview :4174` | dist/（需先 build） | 预览已构建 renderer | 开发/预览 |

**关键结论**
- `dev` / `dev:*`：**不产生** `dist/` 或 `release/`，仅内存 + dev server。
- `build`：唯一生成 `dist/` 的脚本（renderer + electron 主进程 bundle + 原生依赖暂存）。
- `pack` / `dist*`：在 `build` 之后由 electron-builder 把 `dist/` 打包进 `release/`。**当前 `dist/` 与 `release/` 都不存在**，说明尚未执行过 `build`/`dist`。

---

## 3. 关键配置（package.json）

- `"main": "dist/electron-main.mjs"` — 打包后入口，**当前文件不存在**（需先 `build`）。
- `"build"`（electron-builder 配置）：
  - `directories.output: "release"` — 发布产物输出目录。
  - `files: ["dist/**", "assets/**", "public/**", "package.json"]` — 进 asar 的内容（均为源码或 build 产物）。
  - `extraResources`: `build/install-stamp.json`、`assets/icon.ico` — 不进 asar，作为资源附带。
  - `asar: true`，`asarUnpack: ["**/*.node", "**/prebuilds/**", "dist/**"]` — 原生模块与 dist 解包到外部。
  - `win.target: ["nsis","msi"]`；`mac.target: ["dmg","zip"]`；`linux.target: ["AppImage","deb","rpm"]`。
  - `beforeBuild/beforePack/afterPack/afterSign` 钩子指向 `scripts/*.mjs`。
- `engines.node`: `^20.19.0 || >=22.12.0`；`electron`: `40.10.2`；`electron-builder`: `^26.8.1`。
- 依赖：`@hermes/shared` 以 `file:../shared` 链接（workspace 本地包，非 npm 发布）。

---

## 4. 缓存目录与清理边界

| 目录/文件 | 性质 | 清理边界 |
|---|---|---|
| `apps/desktop/node_modules/` | 第三方依赖（workspace 安装） | 可删；由根 `npm install` 重建。**不属于源码或产物** |
| `apps/desktop/dist/` | 构建产物 | 可安全删除（下次 `build` 重建）；被 `.gitignore` 忽略 |
| `apps/desktop/build/` | 中间/安装戳 | 被 `.gitignore` 忽略；可删 |
| `apps/desktop/release/` | 发布产物 | 被 `.gitignore` 忽略；可删（重跑 `dist` 重建） |
| `apps/desktop/*.tsbuildinfo` | TS 增量编译缓存 | 被 `.gitignore` 忽略；可删 |
| `apps/desktop/demo/` | 运行时录制输出 | 被 `.gitignore` 忽略 |
| `apps/desktop/scripts/share-codes.txt` | 脚本本地输出 | 被 `scripts/.gitignore` 忽略 |

**根 `.gitignore` 相关条目**（确认这些目录不会进版本库）：
```
apps/desktop/build/
apps/desktop/dist/
apps/desktop/release/
apps/desktop/*.tsbuildinfo
apps/desktop/demo/
```

> 注意：`assets/`、`public/`、`src/`、`electron/`、`scripts/`、`index.html`、`vite.config.ts`、`package.json` 等**均进版本库**（源码），不应被清理。

---

## 5. 任务 02 验收清单

- [x] 已区分四类：源码（src/electron/scripts/assets/public/index.html/vite.config.ts/package.json）、开发产物（dev server 内存态，无落盘）、构建产物（dist/，缺失）、发布产物（release/，缺失）。
- [x] 已确认 `dist/`、`release/`、`build/` 当前**均不存在**（实测 `if exist` 为 NO），未将其描述为已构建。
- [x] 已追踪 `dev` → 仅内存/ dev server；`build` → 生成 `dist/`；`pack`/`dist:win` → 经 electron-builder 生成 `release/`。
- [x] 已记录 `package.json` 关键配置：`main: dist/electron-main.mjs`、`build.directories.output: release`、`files`/`extraResources`/`asar`/`win.target`。
- [x] 已列出缓存目录与清理边界（node_modules/dist/build/release/tsbuildinfo/demo 均可删且被 gitignore；源码不可清）。
- [x] 已说明 `apps/shared` 为共用源码，被 desktop renderer 内联，无独立产物。

---

*生成方式：基于 `apps/desktop/package.json`、`vite.config.ts`、`scripts/bundle-electron-main.mjs`、`scripts/.gitignore`、根 `.gitignore` 及目录实测（`if exist` 检查）。未运行任何构建/安装命令，未修改文件。*