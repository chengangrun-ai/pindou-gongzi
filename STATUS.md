# 项目状态与 GitHub 上库清单（2026-12-04）

> 给所有 Agent 看：动任何项目前先读这份，避免重复上传、避免漏项。
> 判断依据是文件夹里现有的东西（有成品、有构建、有交接文档），不是公子口头说的进度；有出入以公子说的为准。

## 一、已上 GitHub 的项目（不要重复上传）

| 本地项目 | GitHub 仓库 | 可见性 | 状态 |
|---|---|---|---|
| 公子视频屋 | gongzi-video-studio | 私有 | 已完成（有 exe 成品） |
| CAMI个人网站 | cami-universe | 公开 | 进行中（线上迭代） |
| 拼豆计划 | pindou-gongzi | 公开 | 进行中（待真图素材） |
| 量化策略 | quant-strategies | 私有 | 进行中（实盘在用） |
| MT账号管理器 | mt-account-manager | 私有 | 基本完成（有 v0.9.12 打包） |
| Obsidian大脑 | obsidian-brain | 私有 | 长期维护（笔记库） |
| 量化回测工程 | quant-backtest | 私有 | 进行中（多轮回测记录） |
| 云栖寺 | yunqisi | 私有 | 进行中（有 dev/dist） |
| GTA6广州版 | gta6-guangzhou | 私有 | 进行中（有 src/tests） |
| 音乐学习网站 | music-learning-site | 私有 | **未完成**（只有下一步提示词，功能未落地） |
| 封面图 | covers | 私有 | 已完成（封面成图 + 提示词） |
| MT5 tick 数据 | mt5-tick-data（Release v20261204） | 私有 | 备份完成/进行中，大文件放 Release |

## 二、跳过的（原因）

- **github-skills**：里面是 `chengangrun-ai`、`pindou-gongzi` 两个仓库的克隆，属于重复，不再上传。
- **Skill好用记录**：目前是空文件夹，没内容可传，等公子补内容。

## 三、上库规则（所有 Agent 遵守）

0. **量化为永久私有**：`quant-strategies` 永不公开，源码/.ex5/参数/set 一律不外流；没完善的项目也保持 Private。禁止把任何私有仓库改成 Public。
1. 先查这份清单，已上库的只做增量更新，**不新建同名仓库**。
2. 大文件（exe/dll/zip/mp4/bin/csv 大数据/venv/node_modules/dist）**不入库**，只留源码与文档；需要备份的大数据单独走 Release 或网盘。
3. 单个文件不得超 100MB；超了走 Release 附件（单文件上限 2GB）。
4. 新项目上库后，回来在第一节表格补一行，并写下次日期。

## 四、未完成 / 待办提醒

- 音乐学习网站：只有提示词，未开工。
- 拼豆计划：等 20 张真图素材。
- 量化策略：实盘在手数、挂单核对两项待定。
- CAMI个人网站：按迭代继续，未收尾。
- 云栖寺、GTA6广州版：原型阶段，未上线。
