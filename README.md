# test_1 — 杂项仓库

零散笔记、一次性任务、临时资料的存放处。2026-09-22 做过一次归类整理：根目录只留本索引，
其余文件按主题进目录。

## 目录

| 目录 | 内容 | 状态 |
| --- | --- | --- |
| [`npm-offline/`](npm-offline/README.md) | Hermes 桌面端重建所需的 npm tarball：清单 + 下载/校验脚本 + 本地 registry 服务 + 263 个已校验的 tarball（387.5 MiB） | ✅ 已完成抓取，等接收方 `npm ci` |
| [`hardware/`](hardware/) | [`STM32F407VET6-LQFP100-SMT托盘选型.md`](hardware/STM32F407VET6-LQFP100-SMT托盘选型.md)（JEDEC 华夫盘 / 3D 打印摆放盘 / 回流焊载具）；[`lumenpnp/`](hardware/lumenpnp/README.md)：LumenPnP 贴片机非阻容小批量物料的供料方案 + 打印成本计算脚本与结果 | 参考资料 |
| [`RFID读取评估_2026-10-21/`](RFID读取评估_2026-10-21/README.md) | 7H3AA-PALLET 卡通箱 RFID 读取能力评估：六项要求（3D 放置方式 / 模组手册对比 / 距离 / 增益 / 厂家 / 箱型）+ 8 页汇报 PPT + 实测填表框架（R3–R6 为模型预测，标注清楚） | 报告 + 框架 |
| [`docs/`](docs/) | `omp`（oh-my-pi）斜杠命令速查 v18.2.3 —— 79 个内置命令 | 参考资料 |
| [`omp-sessions/`](omp-sessions/README.md) | OMP 原始会话 JSONL 与 Markdown 导出（截至 2026-12-29 共 23 个会话），供另一台设备 `omp -r` 继续；凭据已脱敏 | 工作记录（公开仓库，注意脱敏） |
| [`notes/`](notes/) | `riscv32-nemu/`：ICS-PA 给 NEMU 加 riscv32 时的反汇编与运行日志 | 调试留档 |
| [`personal/`](personal/) | 个人简历 PDF | 私有资料（注意本仓库为 public） |

## 约定

- 一次性产物可以进本仓库，但请放进上表对应目录，不要再堆根目录。
- 传输类任务（如 npm tarball）请把**清单、脚本、校验报告、产物**放在同一目录，产物 commit 回来，
  对方只靠这一份目录就能复现和核对（见 `npm-offline/`）。
- 二进制/压缩包在 `.gitattributes` 里标了 `binary`：tarball 换个字节 sha512 就不匹配了，
  绝不能让 git 做换行转换。文本文件统一存 LF（`*.ps1` 等 Windows 脚本检出为 CRLF）。

## 整理记录

- 2026-09-22：根目录 9 个文件按主题归入 4 个目录（`npm-offline/`、`hardware/`、`docs/`、`notes/`、`personal/`，用 `git mv` 保留历史）；
  补 `.gitattributes`（换行 + 二进制）；补本索引；
  `npm-offline/README.md` 改写为"任务 + 现状"结构并修正路径；
  新增跨平台下载脚本 `fetch-tarballs.py`（原 PowerShell 脚本保留）；
  完成 263 个 tarball 的抓取与 sha512 校验，产出 `results.tsv`。
- 2026-09-22：新增 `hardware/lumenpnp/` —— 从官方仓库（`opulo-inc/lumenpnp` v4.1.0，`--depth 1` 克隆）
  与 OpenPnP 源码核实后，整理出非阻容 / 小批量物料的供料方案（剪带 / 散料 / 管装 / JEDEC 盘 / 厚料各用什么），
  并给出"买还是打印"的量化依据：新增 `stl-volume.py`（纯标准库，解析二进制 STL 算实体体积与耗材量）
  及其产物 `strip-feeder-print-cost.tsv` —— 官方散料飞达六个规格合计 36.9 g 耗材。
- 2026-10-22：`RFID读取评估_2026-10-21/` 由单一 7z 展开为可浏览文件树 —— 新增 `09_报告/`
  （六项要求版报告 MD/PPTX/PDF + 11 张图 + `_sim` 预测结果 + `_build` 全部生成脚本，含 Blender 3D 场景脚本）
  与 `10_实测框架/`（现场五张 CSV + 填写纪律 + 判定口径）；移除已被取代的旧 7z；文本统一 LF。
- 2026-12-29：`omp-sessions/` 转存 2026-12-26 之后活跃的 23 个 OMP 会话（含刷新 `2026-12-16_01a27ea4`），
  cookie / JWT / API key / 数据库连接串口令统一替换为 `REDACTED`，并新增 `omp-sessions/README.md` 索引。
- 2026-12-29：刷新 `omp-sessions/2026-12-29_01a2c0e8/`（SOUL 拉取、APPEND_SYSTEM 同步、OMP 长期记忆配置、历史对话回溯导入），
  新增 `SUMMARY.md` 工作摘要并按同一脱敏口径重生成 JSONL / `conversation.md` / README。
