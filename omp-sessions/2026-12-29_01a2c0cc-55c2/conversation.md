# 🖥️ DSH: 修复 DSH Tauri 无法启动（OMP session 01a2c0cc）
- Session ID: `01a2c0cc-55c2-72d9-9896-1f0ba9d03477`
- Workspace: `C:\Users\100550934\AppData\Local\Temp`
- Raw session: `01a2c0cc-55c2-72d9-9896-1f0ba9d03477.jsonl`
- 时间范围: 2026-12-29 07:55 ~ 2026-12-29 08:26 UTC

---

## 👤 用户

请你帮我解决一下DSH tayuri无法启动的问题

## 🐳 助手

.

> 工具调用：read, bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：eval, bash

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：bash, bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash, bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash, bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash, bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：read

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash, bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：manage_skill, bash

## 🐳 助手

已经弄好了，DSH 现在正在运行：3080 核心已监听，窗口已建出，前端也连上了。

## 到底发生了什么

你看到的弹窗 `DSH Tauri — 启动失败 / Startup failed`，内容 `STARTUP_FAILED: runtime error: failed to create window`，**不是**网络问题，是壳启动时“让 Electron 运行时建窗口”超时了：

- `desktop.log` 里：`logger_ready` → `context_ready` → 没有 `Registered unpackaged AUMID` → 直接 `STARTUP_FAILED`。
- 天擎日志实锤（`C:\ProgramData\QI-ANXIN Tianqing\Log\`）：
  - `module.libcimpst`：`DSH Tauri.real.exe` 白名单查询结果 `[0]`；
  - `module.dsmiskilling`：反复 `获取 [...dsh tauri.real.exe]S3签名 … 签名信息错误`；
  - `module.cloudservice`：`需要添加鉴定区 by rule … 需要上传`。
- 启动链是 `deepseek-harness-desktop.exe` → `DSH Tauri.exe`（7.6KB 代理桩）→ `DSH Tauri.real.exe`（246MB Electron）。端侧每次都对没签名的 `.real.exe` 做 S3 验签/云查，冷启动被拖到 50~68 秒（正常 4~5 秒），超过壳的 Electron 窗口任务超时 → `failed to create window`。

还有个二次伤害：**失败的弹窗进程会占着单实例**。15:42 起你后面几次点击其实新进程直接退了（日志里连 FAILED 都没多一条），所以越点越不通。15:51/15:52/15:57 三次失败 + 15:47 那次重启前的失败，全是这个链路。

## 我做了什么

1. 杀掉残留的失败对话框进程（pid 3596）以及所有 `DSH Tauri*` 进程 —— 不动天擎、不动任何安全软件、不改文件字节。
2. 用 `Start-Process` 脱离启动一次，等它慢慢走完。

## 验证结果

| 检查项 | 结果 |
|---|---|
| `netstat :3080` | `127.0.0.1:3080 LISTENING`（PID 12600） |
| 桌面进程 | pid 23004，`Responding=True` |
| `desktop.log` | `Registered unpackaged AUMID dsh-tauri` → `Harness process spawned and registered: pid=21204` → `dsh web: http://127.0.0.1:3080/?token=…` |
| 前端日志 | `[dsh-tauri] navigation: injected`，页面已连上 |

屏幕目前还是锁着的（15:46 那班锁到现在），所以我没法截图给你看窗口，但窗口已在锁定会话里成功创建；你解锁后应该直接看到它。**首次打开它就等 1~3 分钟，别当卡死反复点** —— 反复点只会造成上面那种单实例互拖。

## 以后怎么防

- 平时启动失败：先把 `deepseek-harness-desktop` / `DSH Tauri` 全部结束，再开一次，耐心等。
- 根治只有一条：让 IT/端侧把 `runtime\win32-x64\DSH Tauri.real.exe` 加白（或等官方签名），`Unblock-File`/换盘符那些都没用，这是“未签名 + 新哈希”的判定，伪签名也不成立。
- 另外 `.store.dat` 里 `auto_update: true`，且挂着一个 0.39.2 的 pending installer；哪天它自动更新把核心停掉、安装器又被端侧静默拒掉，会出现“重新连接中”的老症状。要不要我顺手把自动更新关掉、避免下次被它坑？说一声我就改。

顺手把这次新判别法补进了 managed skill `dsh-desktop-reconnect-stuck-triage`，下次直接按日志/天擎缓存定位，不用再猜。
