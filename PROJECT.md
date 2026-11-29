# 项目协作规范：当前状态

项目类型：non-code
项目目标：维护可迁移、可交接的项目协作规范、skill 及模板。
第一阶段成果：V1.0 文件包已入库，经用户确认后通过 PR 进入 main；保护配置已回读核对，首次导入任务已完成真实 PR 合并。
当前阶段：规范 v2.0 已发布，进入试点与项目升级准备
最近更新时间：2026-11-29
来源：ChatGPT 项目“项目协作规范”中的已确认 RC1 及正式 V1.0 文件包。

## 当前重点

1. 选择试点项目升级到 v2.0，验证真实使用流程，补充试点验收证据。
2. 验证 main 执行端拦截（`collab-project-setup` C 节）在真实执行环境中的效果。
3. 收集实际使用中的流程反馈，区分现行规范与改进建议。

## 当前边界与约束

范围为规范、skill、Idea Lab 和通用模板。当前仓库公开（用户已确认），内容不出现私有项目名称；维护者角色暂由协调 Agent 承担，不绑定具体模型；每周整理职责未建立定时任务。

已完成：V1.0 导入 PR #2 获用户对当前版本确认后，于 2026-10-02 Squash Merge，Issue #1 已关闭；main 保护配置已通过 API 回读核对。V2.0 经用户确认后于 2026-11-25 通过 PR #11 Squash Merge，Issue #10 已关闭。

尚无试点接入验收证据，也未通过破坏性直接 push 测试验证平台阻断行为；不宣称接入验收完成。

## Critical Areas

- standards/versions/：已发布规范版本及历史，规则变更须用户确认和新版本处理。
- skills/：skill 正本，改变步骤或判定条件等同修改规范（规范第 9 条）。
- project-template/AGENTS.md 及锁定快照：跨项目执行规则。
- .github/、根 AGENTS.md：本仓库任务入口及合并约束。

## 入口与验证

- 规范：standards/versions/v2.0/STANDARD.md；历史版本 standards/versions/v1.0/STANDARD.md
- 升级说明：standards/versions/v2.0/UPGRADE-v1.0-to-v2.0.md
- skill 正本：skills/README.md
- 使用入口：README.md
- 审查证据：audit/BLIND-REVIEW.md、audit/BLIND-RECHECK.md
- 接入证据：audit/GITHUB-ADOPTION.md
- 静态验证：python3 tools/verify_package.py
- 实时任务进度：https://github.com/gy9037/project-collaboration-standards/issues · https://github.com/gy9037/project-collaboration-standards/pulls
- 历史导入任务与 PR：Issue #1、PR #2；历史状态同步：Issue #3、PR #4；V2.0 发布：Issue #10、PR #11
- 流程反馈：standards/feedback/2026-10-02-post-merge-status.md（待整理，非现行规则）
- DR：standards/decisions/DR-001-精简规范并将执行细节改为skill.md

暂无生产环境或部署。
