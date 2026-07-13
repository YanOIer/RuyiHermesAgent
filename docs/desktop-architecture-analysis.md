# Hermes Desktop 架构分析（任务 01 交付物）

> 统一项目路径：`D:\tmp\RuyiHermesAgent`
> 范围：**只读**分析。不安装依赖、不启动、不构建。
> 边界：本文描述的是 **Electron 桌面链路**，不是 `hermes --tui` 的 Ink 终端链路（两者共享同一个 Python 后端 `tui_gateway`，但渲染进程与启动方式完全不同）。

---

## 1. 架构图

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Electron 主进程 (Node.js)  apps/desktop/electron/main.ts                  │
│  ──────────────────────────────────────────────────────────────────────  │
│  ? 启动/解析 Hermes Python 后端 (spawn `hermes serve`)                     │
│  ? 后端解析: HERMES_DESKTOP_HERMES_ROOT → 托管安装 → PATH `hermes` → 覆盖  │
│  ? 安装/引导 (bootstrap-runner.ts)、自更新 (update-*.ts)                   │
│  ? 注册 ipcMain 处理器 (连接/文件/终端/git/通知/更新…)                      │
│  ? 持有 node-pty 终端、原生窗口、安全存储 (safeStorage)                     │
│        │  contextBridge (preload.ts)                                       │
│        │  window.hermesDesktop.*  (ipcRenderer.invoke / .send / .on)       │
└────────┼───────────────────────────────────────────────────────────────────┘
         │ (渲染进程不可直接访问 Node/Electron API，只能走 hermesDesktop 桥)
         ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  React 渲染进程 (Vite + TS)  apps/desktop/src                              │
│  ──────────────────────────────────────────────────────────────────────  │
│  main.tsx → <App/> (HashRouter) → DesktopController (desktop-controller.tsx)│
│  状态: nanostores ($gatewayState, $activeSessionId, $messages …)           │
│  API 封装: src/hermes.ts (HermesGateway extends JsonRpcGatewayClient)      │
│  视图: chat/ settings/ profiles/ skills/ cron/ messaging/ right-sidebar…   │
│        │  WebSocket (JSON-RPC 2.0)                                         │
│        │  new WebSocket(wsUrl)  ← wsUrl 由主进程经 hermes:gateway:ws-url 提供│
└────────┼───────────────────────────────────────────────────────────────────┘
         │  ws://127.0.0.1:<port>  (headless, 仅 JSON-RPC/WS，无 SPA)
         ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Hermes Python 后端 (headless)  `hermes serve`                            │
│  ──────────────────────────────────────────────────────────────────────  │
│  hermes_cli/subcommands/dashboard.py → cmd_dashboard → start_server       │
│    (headless_backend=True, 导出 HERMES_SERVE_HEADLESS=1, 不构建/挂载 SPA)   │
│  tui_gateway/server.py  (JSON-RPC/WS 网关 + 会话/工具/事件)                │
│    @method("prompt.submit") / "slash.exec" / "command.dispatch" …         │
│        │  AIAgent + 模型工具链 (run_agent.py / model_tools.py / tools/*.py) │
│        ▼                                                                   │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │ 模型工具链: get_tool_definitions → handle_function_call → 各 tool     │  │
│  │ terminal / file / browser / web_search / delegate_task / memory …    │  │
│  │ 调用 LLM API (OpenRouter 等) → 流式 message.delta / tool.* 事件回推   │  │
│  └────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

**关键区分（桌面 vs TUI）**
- 桌面：Electron 主进程 spawn `hermes serve`（headless），React 通过 **WebSocket JSON-RPC** 连接。
- TUI：`hermes --tui` 用 Node(Ink) 通过 **stdio JSON-RPC** 连接同一个 `tui_gateway`。
- 两者后端完全相同（`tui_gateway/server.py`），差异只在传输层（WS vs stdio）与渲染层（React vs Ink）。桌面**不复用** `hermes --tui`，也不打开 web dashboard SPA。

---

## 2. 职责表

| 层 | 真实文件 | 职责 |
|---|---|---|
| Electron 主进程 | `apps/desktop/electron/main.ts` | 应用生命周期、后端 spawn/解析、原生窗口、IPC 路由、安装/更新、安全存储、终端(node-pty)、文件/剪贴板/git 等系统能力 |
| 后端启动路由 | `apps/desktop/electron/backend-command.ts` | 构造 `hermes serve --host 127.0.0.1 --port 0`；对不支持 `serve` 的旧运行时回退到 `dashboard --no-open`（`dashboardFallbackArgs`/`sourceDeclaresServe`） |
| 后端解析/环境 | `apps/desktop/electron/backend-env.ts`, `backend-probes.ts` | 解析 Hermes 运行时位置（ROOT→托管安装→PATH→覆盖），构建后端环境变量 |
| Preload 桥 | `apps/desktop/electron/preload.ts` | `contextBridge.exposeInMainWorld('hermesDesktop', …)`，把 ipcRenderer 调用暴露给渲染进程（唯一受控通道） |
| 共享网关客户端 | `apps/shared/src/json-rpc-gateway.ts` | 框架无关 `JsonRpcGatewayClient`：WebSocket 连接、请求/响应配对、事件分发、重连/超时。**web dashboard 也复用此文件** |
| React 入口 | `apps/desktop/src/main.tsx` | 挂载 React 根（ErrorBoundary/QueryClient/I18n/Theme/HashRouter）；`?win=overlay` 走宠物浮窗分支 |
| 顶层控制器 | `apps/desktop/src/app/desktop-controller.tsx` | 路由 + 全局状态编排（gateway 连接态、会话、消息流、预览/侧栏、轮询 cron/messaging） |
| API 封装 | `apps/desktop/src/hermes.ts` | `HermesGateway extends JsonRpcGatewayClient`；所有 REST/JSON-RPC 调用（sessions/config/skills/cron/profiles/…）经 `window.hermesDesktop.api(...)` |
| Python 后端入口 | `hermes_cli/subcommands/dashboard.py` | 定义 `serve` 与 `dashboard` 子命令，共用 `cmd_dashboard → start_server`；`serve` 设 `headless_backend=True` |
| 网关/会话/工具 | `tui_gateway/server.py` | JSON-RPC 方法注册（`@method`）、会话生命周期、工具回调、事件发射（`message.delta`/`tool.*`/`approval.request`…）、agent 构建与 prompt 提交 |
| 模型工具链 | `run_agent.py`, `model_tools.py`, `toolsets.py`, `tools/*.py` | AIAgent 对话循环、工具发现/分发、各工具实现（terminal/file/browser/web/…） |

---

## 3. 调用链（以“发送一条消息”为例）

1. 用户在 React `composer` 输入并回车 → `use-prompt-actions.ts` 的 `runSlash`/`submit`。
2. 内置命令本地处理；其余文本 → `window.hermesDesktop.api({ path: '/api/...', method:'POST', body:{text} })`（见 `src/hermes.ts` 的 `window.hermesDesktop.api` 封装）。
3. 主进程 `ipcMain` 收到 `hermes:api`，将请求转发到本地 `hermes serve` 后端的 **REST/JSON-RPC** 层（同一网关既提供 WS 也提供 REST）。
4. 后端 `tui_gateway/server.py` 的 `@method("prompt.submit")`（`_run_prompt_submit`）被调用：
   - 取/建 session（`_sess_nowait`），置 `running=True`；
   - `_start_agent_build` 懒构建 AIAgent（首次 prompt 才构建，保持 UI 响应）；
   - 在守护线程 `run_after_agent_ready` 中 `_wait_agent` 后调用 `_run_prompt_submit`；
   - 内部走 `agent.run_conversation` → 调 LLM → 工具调用经 `handle_function_call` → 各 `tools/*.py`；
   - 流式结果通过 `_emit("message.delta"/"tool.start"/"tool.complete"…)` 经 **WebSocket** 回推。
5. React 侧 `JsonRpcGatewayClient.on("message.delta", …)` 收到事件 → 更新 nanostore `$messages` → 组件重渲染。
6. 斜杠命令：`slash.exec` → 后端 `command.dispatch`（解析内置/别名/技能/exec 指令）；技能命令解析为 `{type:"skill", message}` 作为普通 prompt 提交。

> 注意：`prompt.submit` 的 ACK 是“已接收/streaming”，**真正的完成由 `message.complete` 事件** 表示（见 `src/hermes.ts` 注释：`PROMPT_SUBMIT_REQUEST_TIMEOUT_MS = 1_800_000`）。

---

## 4. 关键文件清单（带路径）

- `apps/desktop/electron/main.ts` — 主进程（8609 行，安装/更新/后端/窗口/IPC 总入口）
- `apps/desktop/electron/preload.ts` — 渲染进程?主进程桥（`window.hermesDesktop`）
- `apps/desktop/electron/backend-command.ts` — `serveBackendArgs` / `dashboardFallbackArgs` / `sourceDeclaresServe`
- `apps/desktop/electron/backend-env.ts`, `backend-probes.ts` — 后端解析与探测
- `apps/shared/src/json-rpc-gateway.ts` — `JsonRpcGatewayClient`（WS JSON-RPC，web 与 desktop 共用）
- `apps/shared/src/websocket-url.ts` — WS URL 构造
- `apps/desktop/src/main.tsx` — React 入口
- `apps/desktop/src/app/desktop-controller.tsx` — 顶层控制器（1368 行）
- `apps/desktop/src/hermes.ts` — `HermesGateway` + 全部 API 函数（1208 行）
- `apps/desktop/src/app/session/hooks/use-prompt-actions.ts` — `runSlash` 提交逻辑
- `hermes_cli/subcommands/dashboard.py` — `serve`/`dashboard` 子命令定义
- `tui_gateway/server.py` — 网关/会话/工具/事件（562KB，核心 `@method` 注册）
- `run_agent.py`, `model_tools.py`, `toolsets.py`, `tools/*.py` — 模型工具链

---

## 5. 风险与注意点

1. **后端解析脆弱性**：`backend-command.ts` 对不支持 `serve` 的旧运行时回退 `dashboard --no-open`；若 `HERMES_DESKTOP_HERMES_ROOT`/PATH 指向损坏安装，启动会失败（日志在 `HERMES_HOME/logs/desktop.log`）。
2. **启动爆发调用超时**：`src/hermes.ts` 注释指出，profile 多/远程安装时 `/api/profiles` 等启动期只读调用可能超过默认 15s，已用 `STARTUP_REQUEST_TIMEOUT_MS = 60_000` 缓解（#48504）。
3. **prompt.submit 长轮 ACK**：长 turn 可能数分钟，ACK 超时设为 1800s 以匹配后端 `agent.gateway_timeout`（#55024）；误设短超时会误报“request timed out”。
4. **传输层差异**：桌面用 WS、TUI 用 stdio，但共享 `tui_gateway`；修改网关事件名/JSON-RPC 协议须同时兼容两者（事件名见 `apps/shared/src/json-rpc-gateway.ts` 的 `GatewayEventName`）。
5. **不要混淆链路**：桌面渲染进程是 React，**不是** Ink TUI；不要把 TUI 的 `app.tsx`/`messageLine.tsx` 当成桌面聊天实现。桌面有独立 composer/transcript/斜杠管线（`use-prompt-actions.ts`）。
6. **profile 路由**：`src/hermes.ts` 的 `setApiRequestProfile` 让主进程把调用路由到对应 profile 的后端进程；远程 profile 的 mutation 必须带 `profile` 参数，否则打到本地 primary 会 404/no-op。
7. **安全**：`dashboard.py` 的 `--insecure` 已是 NO-OP；公网绑定仍需认证提供方。桌面默认绑定 `127.0.0.1`。

---

## 6. 任务 02 检查项（前置验收）

- [ ] 已确认桌面链路 = Electron 主进程 + React 渲染进程 + `hermes serve`(headless) + `tui_gateway` + 模型工具链（非 TUI Ink 链路）。
- [ ] 已定位后端启动命令构造：`backend-command.ts` 的 `serveBackendArgs` → `hermes serve --host 127.0.0.1 --port 0`。
- [ ] 已确认渲染进程与 Python 后端之间**仅**通过 WebSocket JSON-RPC（`JsonRpcGatewayClient`）+ 主进程 IPC 桥（`hermesDesktop`）通信。
- [ ] 已确认 `apps/shared` 的网关客户端被 desktop 与 web dashboard 共用（非桌面独有）。
- [ ] 已确认 `prompt.submit` → `_run_prompt_submit` → `agent.run_conversation` → 工具链 → 事件回推 的调用链。
- [ ] 已区分 `message.complete` 事件（真正完成）与 `prompt.submit` ACK（仅接收）。
- [ ] 已记录关键文件真实路径（见第 4 节），可直接用于任务 02 的代码改动。
- [ ] 已识别主要风险（后端解析回退、启动超时、长轮 ACK、传输层兼容、profile 路由、安全绑定）。

---

*生成方式：基于仓库真实文件静态阅读（AGENTS.md、apps/desktop/README.md、electron/*、apps/shared/*、src/*、hermes_cli/subcommands/dashboard.py、tui_gateway/server.py）。未运行任何构建/启动命令。*