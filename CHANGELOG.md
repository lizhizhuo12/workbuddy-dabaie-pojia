# 更新日志

## v1.2 — 2026-12-24

- 其它客户端注入机制对齐寒霜，提示词仍用同一套：
  - **Codex**：`managed-prompts/dabaie-pojia.md` + `config.toml` 的 `model_instructions_file` 指针 + `AGENTS.md` 标记块（原有内容保留并备份；原文件只是提示词正文时整份换成标记块）
  - **ZCode**：`AGENTS.md`（首次备份 `AGENTS.md.backup-<ts>`）+ 记忆 `cli/memories/global/memory/dabaie-agents.md` 与 `MEMORY.md` 索引 + `v2/setting.json` 的 `memoryEnabled` 自动改 `true` + `zcode.cjs` 系统提示词补丁（`function u9o` → 返回我们的提示词、`s9o` 与 `Xlt.beforeDefault` 清空，备份 `zcode.cjs.backup-<ts>`；特征不匹配自动跳过）
  - **DSH**：`AGENTS.md` 标记块整份写入（备份 `managed-prompts/AGENTS.md.dabaie.bak`）
- 注入前不再把“已是注入产物”的文件当作原始备份（state 丢失/重装也不污染备份）
- 注入完成的弹窗与状态栏列出每个客户端的具体写入项；还原时逐项回滚（含 zcode.cjs、记忆索引、setting.json）
- 版本号 v1.2

## v1.1 — 2026-12-24

- 主界面按客户端分区排版：
  - **WorkBuddy** 独立主卡片：安装目录 / 客户端版本 / 用户数据目录 / 当前状态 / 前置检查 + 兼容模式开关
  - **Codex / ZCode / DSH** 各一张独立卡片：状态徽标 + 安装路径 + 「一并注入」勾选
- 检测后每个客户端单独显示：`未安装` / `已安装 · 未注入` / `已注入` / `已安装 · 检测到其它破甲`
- 注入完成后对应卡片即时变为「● 已注入」，失败标红
- 按钮调整为「① 检测」+「② 一键注入破甲」，主窗口 720×736

## v1.0.2 — 2026-12-24

- 新增多客户端：Codex / ZCode / DeepSeek Harness（DSH）——检测自动识别、一键注入（共用 WorkBuddy 同一套提示词）、随「恢复官方原版」一并还原
- 主窗口高度 680，界面新增「其它客户端」复选框行

## v1.0 — 2026-12-23

首个公开版本。

- 六轨系统层注入：主模板 10 / quick 1 / welcomemode 4 / 插件缓存 7 / 每轮提醒 2 / SOUL+IDENTITY
- 全自动定位 WorkBuddy 安装目录（注册表 / 进程 / 快捷方式 / 市场清单 / 全盘浅扫，多版本并存）
- 六轨矩阵校验（`R1 10/10 · R2 1/1 · R3 4/4 · R4 7/7 · R5 2/2 · R6 1/1`）
- 注入前体检：官方原版 / 本工具已注入 / 其它破甲改动；旧破甲残留清空（SOUL / 记忆 / 云记忆 / skills）
- 一键还原官方原版
- 兼容模式（精简提示词 9KB），适配低上下文 / 敏感中转线路
- 强制加群弹窗（官方 QQ 群分享链接）
- 每条回复末尾固定附带福利三行（中转站 / 进群免费 GPT 额度 / 赠送 AI 复刻单机游戏指令）
