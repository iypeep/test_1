# ⏳ OMP: Fix omp waiting for first event（OMP session 01a2c0c9）
- Session ID: `01a2c0c9-c655-70cb-8136-bcc15afca588`
- Workspace: `C:\Users\100550934\AppData\Local\Temp`
- Raw session: `01a2c0c9-c655-70cb-8136-bcc15afca588.jsonl`
- 时间范围: 2026-12-29 07:52 ~ 2026-12-29 08:13 UTC

---

## 👤 用户

你好, 请问我的对话" ◠ 200 · waiting for the first event 42s"是什么问题, 请你修复

## 🐳 助手

.

> 工具调用：bash, bash

## 🐳 助手

.

> 工具调用：read, read

## 🐳 助手

.

> 工具调用：bash, bash

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval, eval

## 🐳 助手

.

> 工具调用：eval, eval

## 🐳 助手

.

> 工具调用：eval, eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval, eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval, eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval, eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：wait

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：wait

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：wait

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：wait

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：read, eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

.

> 工具调用：eval

## 🐳 助手

查完了。先说结论：**那行字不是 omp 崩了，也不是会话坏了，而是请求已经拿到 DeepSeek 的 HTTP 200、但在等第一个 SSE 事件（第一个 token）**。`42s` 是它已经等了 42 秒。根因在 DeepSeek 侧（尤其是**上下文里带图片**的请求），不在本机。

## 证据

**会话记录（`~/.omp/agent/sessions/-tmp/*.jsonl`）**

| 会话 | 上下文图片 | 实际首 token 时间 |
|---|---|---|
| `确认气缸是否为亚德客`（你那个窗口，15:57:38 被手动中断） | 3 张 webp | 15:58:50 那条请求 **295.8s** 才回（16:03:52） |
| `DSH: 修复 DSH Tauri 无法启动` | 1 张 png | 66s / 106.6s / 112.7s / 53.4s 多次 |
| `OA: Create OA repair form for Y7000P` | 5 张 | **464.6s**、43.6s、22.8s |
| 本会话（无图） | 0 张 | 基本 1.5–2.1s |

- 15:23–15:27 那波是 `ECONNRESET: The socket connection was closed unexpectedly`，每次挂 **~15.7s**，连续 5–7 次后 omp 自动重试恢复（`retryRecovery: recovered`）。那个 `Interrupted by user` 是 15:57:38 手动打的，不是程序错误。
- **用同一把 key 直连 DeepSeek 复现**（`api.deepseek.com`，证书是 TrustAsia 正经证书，没被中间人）：纯文本 30k tokens **1.2s**、小请求 **0.3s**；1 张图 0.6–3.6s；但 **5 张图 + 40k tokens = 15.6s / 120s 两次**，**2 张图 + 30k = 超过 90s 没回**，同提示命中缓存后 1.4s。→ 带图请求首包时间极端不稳定，15~16s 左右还容易被重置触发重试。
- 顺带：本机 `UniAccessAgent.exe`（联软准入）长期 ~100% CPU、`TQClient` ~59%，omp 有 7 个 bun 进程（3 个主会话 + 子 agent）共用一个 DeepSeek key，UI 日志里有一堆 `ui.loop-blocked`。这会让界面更卡，但不是首 token 慢的主因；出网走的是手机 USB 共享（以太网 8，metric 50）。

## 怎么修

最直接的一条，在「确认气缸是否为亚德客」那个会话输入（图片剔除，不发 LLM 调用、保留全部文字）：

```
/shake images
```

然后重新发你那条消息。也可以用 `/compact` 或新开会话。以后长会话里截图用完就 `/shake images` 一次，不带图的会话实测 1–2 秒回。

两件事说明一下：
- 刚才屏幕是锁着的（`computer.windows()` 提示 locked），我没法替你往那个终端里敲命令，所以这条需要你在那个窗口里执行；我没有改任何文件或配置。
- DeepSeek 返回错误时 omp 本来就会自动重试（15:23 那波就是这么恢复的），看到 `waiting for the first event` 时先别急着 Ctrl+C；超过 ~1 分钟还不动，就 `/shake images` 或重开一局。
