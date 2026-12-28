# CONTEXT — ii3lack 简历站点领域词表

> 由 improve-codebase-architecture / domain-modeling 维护。
> **唯一内容基准：README.md**——站点展示必须与 README 逐字一致；改内容先改 README，再同步站点。

## 领域词（简历域）

| 词 | 含义 | 数据常量 |
| --- | --- | --- |
| 核心能力 | 4 条能力主张（医疗设备全链路集成 / 跨端全栈开发 / 从 0 到上线的独立交付 / AI 工作流搭建与落地） | `CAPABILITIES`（title + desc） |
| 技术栈 | 7 组技能标签（前端与终端 / 后端 / 设备与系统集成 / 工程化 / 数据与部署 / AI 应用探索 / AI 工作流） | `SKILLS`（group + items） |
| 工作经历 | 杭州捍尔目 + 东方通信（实习期两项目：票据编辑器 / JS-SDK） | `EXPERIENCE`（company/role/period/points） |
| 项目精选 | 6 个项目：验光处方 HDDU（⭐）/ 渠道订单 ERP / 社区筛查（⭐）/ 学生艺术展 / 票据编辑器 / 蒙眼旅人 | `PROJECTS`（name/subtitle/stack/featured/background/approach/result/role/link） |
| 正在探索 | study-agent（AI 应用探索）+ AI 工作流 3 项 | `EXPLORING` |
| 获奖与教育 | 5 项奖学金/奖项 + 教育信息 | `AWARDS` / `EDUCATION` |

## 架构词（/codebase-design 词汇）

- **数据层**（`page.tsx` 顶部常量）：唯一内容层，站点组件的共同来源。
- **EDUCATION 常量**：教育信息唯一来源。

## 已知决策

- spec 的"不加新数据文件"决策已重开（2026-08-07）：数据层现为独立模块 `src/app/resume-data.ts`（仍是单一数据层，README 为唯一内容基准）；`page.tsx` 只负责渲染。
- 字体已自托管（`@fontsource/fraunces` + `ibm-plex-sans` + `jetbrains-mono`），构建零网络拉取（解决 Google Fonts 离线超时）。

- 包管理器已从 pnpm 迁到 bun（2026-08-07）：本地与 CI 均为 `bun install --frozen-lockfile` + `bun run build`；`bun.lock` 为唯一锁文件。
- 本轮简历更新（2026-12-28）：仅更新 README 卡片（意向 / 指标）、本地全文简历 `.scratch/resume-update/resume-full.md`（不入库）、PDF（`resume.pdf`，gitignore）与平台文案；**站点数据层本轮未同步**，与 README 暂时不一致（站点仍为旧文案：Agent应用工程师 / 近5年 / 3院点），下次同步。全文简历内容基准暂为 resume-full.md；定位裁决：AI 全栈为主（求职意向），Agent 研究进简介 + 探索区；年限口径 5 年开发 / 4 年全栈（2021.10 终端起 / 2023.01 全栈起）；院点 4 个运营 + 多院点待部署 + 商业化合作意向。

## 技术栈校准决策（2026-08-10，DT-N1~N13）

- **删除**：Node.js（后端无真实 Node 服务）、蓝牙、gevent（同事栈）。
- **新增**：工程化组（monorepo + 测试驱动）、Redis 队列、pynput/pywin32、GuzzleHttp/OSS、Arco Design、react-grid-layout/@antv/data-set、GetX/dio/shelf/flutter_dotenv。
- **改写**：Vue（不带版本括号）、设备协议（USB/TCP-IP/WebSocket）、AI 工作流去内部术语、vibe coding→AI 辅助开发。
- **归属纪律**：gevent/SQLAlchemy/httpx/tenacity/screening-python-backend 均为团队/同事，不列个人技能；DrissionPage 保留（用户在 `heroeyes-python-projects/channel` 用过）。
- 完整决策见 `.scratch/resume-update/03-techstack-grill-decisions.md`。
