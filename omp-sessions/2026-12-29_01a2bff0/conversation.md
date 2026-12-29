# 备份飞书 DB 并查图片（OMP session 01a2bff0）
- Session ID: `01a2bff0-f923-7222-aed7-54b8492594a6`
- Workspace: `C:\Users\100550934\AppData\Local\Temp`
- Raw session: `01a2bff0-f923-7222-aed7-54b8492594a6.jsonl`
- 时间范围: 2026-12-29 03:56 ~ 2026-12-29 05:55 UTC

---

## 👤 用户

[图片 ×1]
帮我备份飞书的db到github云端, 然后看你备份的.db有没有这张图片

## 🐳 助手

.

> 工具调用：read, read

## 🐳 助手

.

> 工具调用：bash, bash

## 🐳 助手

.

> 工具调用：read, read, bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash, read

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

接下来我会用带用户名的凭据重新查询 GitHub 仓库列表，同时删掉之前遗留的临时令牌文件。

> 工具调用：bash

## 🐳 助手

.

> 工具调用：bash, read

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

接下来我会运行一个 Python 脚本：先把 20261229 备份快照按原始字节复制进本地 git 仓库并额外写入 .gitattributes/README，同时逐文件核对 sha256，为随后提交并推送到刚建好的私有仓库做准备。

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

备份已完成，图片检查也有结果。

## 1. GitHub 云备份

- 仓库：`iypeep/feishu-db-backup`（**private**，新建）
- 快照：`snapshots/20261229/`，54 个 `*.db / *.db-wal / *.db-shm` + `manifest.json`，共 **216.9 MB**（今天 12:00 新备份，`messages.db` 等文件源码和备份 sha256 完全一致）
- 提交：`64bd233` → `main`，远端 61/61 个 blob 与本地 `git ls-tree` 逐项比对，0 不一致
- 同时把备份脚本 `backup_feishu_db.py` / `install-task.ps1` / `config.json` 放进了仓库根目录，算自包含
- `.gitattributes` 写了 `* -text` + binary，换行不会被改；**keyspec 没进仓库**（解密时按 salt 从运行中飞书进程内存重新取）
- 后续每天新快照要手动挂到 `snapshots/YYYYMMDD/` 再推，或者我再加个定时推送

## 2. 备份的 .db 里有没有这张图片

**有这条图片消息，但没有原图字节。**

我在备份的 `messages.db` 里查到了这条消息（就是截图里 10:32 廖咸盛发的那条）：

| 字段 | 值 |
|---|---|
| message id | `7724548183132487913` |
| chat | `7137465950399365353`（ME工程内部交流群） |
| 时间 | 2026-12-29 10:32:05 |
| 发件人 | 廖咸盛（from_id `7153441710398243049`） |
| type_ | 2（富文本，含图片） |
| content blob | 1107 B |
| image_key | `img_v3_0218r_cf1501dc-e465-4144-ae4a-ff396100f2io` |

具体拆分：

- `messages.db` 的 content 里**内嵌了一张 402 字节的 WEBP 缩略图**（241×20，VP8 数据就在 protobuf 里），加上 image_key、urls 等元数据
- `resource.db` 的 `resources` 表有 4 行索引：主图 `size=64740`、MIDDLE `9444`、THUMB/THUMB_WEBP 为空；`path` 指向 `sdk_storage\8d912...\resources\images\img_v3_...jpg`，`crypto` 只有 52 字节（密钥/校验元数据，不是图）
- **原图不在任何 .db 里**：真正的 1408×117 JPEG（64740 字节，就是加班表那张条图）在磁盘 `%APPDATA%\LarkShell-ka-kahq\sdk_storage\8d912b5378f843bdbaebee246eba9fe6\resources\images\img_v3_0218r_cf1501dc-e465-4144-ae4a-ff396100f2io.jpg`，而这次 db 备份只拷 `*.db*`，快照和 GitHub 仓库里都没有它
- 如果你说的"这张图片"是指你贴的**整个窗口截图**，那更不在 db 里，db 里只有上面那条消息和 402B 小缩略图

要的话我可以把 `resources\images\` 下的原图补进仓库，或者顺手把原图从本地拷出来给你看。

## 👤 用户

把原图补进去，然后以后每天都自动增量备份一次到云端。

## 🐳 助手

.

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：read, bash

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：read

## 🐳 助手

.

> 工具调用：write

## 🐳 助手

.

> 工具调用：write

## 🐳 助手

.

> 工具调用：write

## 🐳 助手

.

> 工具调用：bash

## 🐳 助手

.

> 工具调用：wait

## 🐳 助手

.

> 工具调用：wait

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

搞定了，原图已补进仓库，每日自动增量同步也已启用并验证过。

## 1. 原图补进去了

仓库 `iypeep/feishu-db-backup` 新增 `resources/images/`，把飞书缓存的原图 563 个文件（228MB）全部收录，包括你要找的这张：

- `resources/images/img_v3_0218r_cf1501dc-e465-4144-ae4a-ff396100f2io.jpg`（64740 B，1408×117，就是那张加班表原图）
- 远端 blob sha `97a4e220...` 与本地文件字节 sha1 完全一致，627 个 blob 逐项比对 0 不一致

## 2. 每日自动增量同步

- 新脚本 `E:\Desktop\闲置\feishu-db-backup\cloud_sync_feishu_db.py`
  - 先跑 `backup_feishu_db.py` 生成当天 raw 快照（db + wal + shm）
  - 镜像到仓库 `snapshots/latest/`：只重写 sha256 变化的文件，**覆盖式滚动目录**，历史版本留在 git 里（`git log` 每天一个 commit，`git show <commit>:snapshots/latest/...` 可回取任意一天）
  - `resources/images/` 按文件名**只增不删**，新图片自动补进来
  - 有变化才 `git commit` + `git push`，push 失败重试 3 次，全程写 `logs/cloud_sync.log`
- 计划任务 **`FeishuDBCloudSync`**：每天 **12:30**（原 12:00/18:00 本地备份任务保留），错过开机补跑、`pythonw` 无窗口
- 配套 `install-cloud-task.ps1`（`-Install` / `-Status` / `-Remove`），README 也更新了

## 3. 验证结果

| 检查 | 结果 |
|---|---|
| 首次同步（600 files / 含 563 图） | `650296b` 已推，耗时 535s |
| 定时任务实测运行 | `schtasks /run` → `LastTaskResult=0`，commit `6b478a2` 推送成功 |
| 增量能力 | 期间新落盘 4 张图自动只加这 4 张；无变化时跳过提交 |
| 当前远端/本地 | `619d4f8` 一致，工作区干净 |
| 任务下次运行 | 2026-12-30 12:30 |

小提醒：`snapshots/latest/` 每天覆盖，昨天的版本靠 git 历史保留；keyspec 依旧不进仓库，恢复时从运行中飞书内存取。
