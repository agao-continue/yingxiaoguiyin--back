# 营销归因 — 项目说明与文档索引

本仓库为**营销活动归因**相关的技术笔记与面试问答整理，用于归档架构思路、性能优化和常见追问。**不含可运行的前后端工程源码**；若后续接入代码，建议在仓库根目录增加 `backend/`、`frontend/`（或 `services/`、`web/`）并与本文档并列。

## 目录结构

| 路径 | 内容 |
|------|------|
| [docs/architecture.md](docs/architecture.md) | 业务背景、微服务模块划分、技术栈、指标处理分工 |
| [docs/performance.md](docs/performance.md) | 索引与 SQL、缓存、大文件导出、预计算与可选方向 |
| [docs/challenges.md](docs/challenges.md) | 需求复杂度、复用设计、导出与内存等难点简述 |
| [docs/interview.md](docs/interview.md) | 高频技术问答（精简版） |

## 阅读建议

1. 先读 `architecture.md` 建立整体图景，再读 `performance.md` 对应“做过优化”的细节。
2. `interview.md` 可与自身经历对齐后删减，避免背稿感。

## 与原稿的对应关系

历史上根目录下的散文件已合并进 `docs/`，避免重复与口径不一致；若你从备份里找回单文件，以 `docs/` 中当前版本为准。
