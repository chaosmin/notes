---
tags:
  - requirement
title:
developer: hugo
icon: 📥
notion:
repo:
  - 
branch:
mr:
reviewers:
sprint:
start_at: <% tp.date.now("YYYY-MM-DD") %>
complete_at:
release_at:
---
# 0. Release List
## Services

<!-- 发布顺序与依赖，例如：1. service-a → 2. service-b（b 依赖 a 的新接口） -->

## Remote Configuration

```yaml
# No NEW remote config required
```

## SQL Scripts

```sql
-- DDL (before release):
-- No schema changes required.

-- DML (after release):
-- No data changes required.
```

## Other

<!-- Job / MQ topic / 功能开关 / 一次性脚本 / 前端或其他仓库联动发版；没有写“无” -->

---
# 1. Background & Requirement
## Situation
## Core Requirement
## Acceptance Criteria
## Open Questions & Decisions

<!-- 每条标注【待决】或【已决】，已决写明结论；提交前不能有【待决】 -->

# 2. Scope
## In Scope
## Out of Scope

# 3. Current State Analysis

# 4. Design
## 4.1 Overview & Flow
## 4.2 Alternatives Considered
## 4.3 Data Model
## 4.4 Code Changes
## 4.5 API Changes
## 4.6 Non-functional

<!-- 性能与容量 / 并发、幂等、事务边界 / 新旧数据与版本兼容 / 数据安全 -->

## 4.7 Dependencies

<!-- 上下游系统、团队、前端联动 -->

# 5. Impact
## 5.1 Data
## 5.2 Processing
## 5.3 Upstream / Downstream & Operations

# 6. Risks

| Risk | Likelihood / Impact | Mitigation |
|---|---|---|
|  |  |  |

# 7. Testing Plan
## 7.1 Unit

<!-- 变更类覆盖率 ≥ 60% -->

## 7.2 Integration / UAT
## 7.3 Regression

# 8. Rollout Plan
## 8.1 Steps
## 8.2 Post-release Verification & Monitoring

# 9. Rollback Plan

<!-- 触发条件 / 代码回滚 / 数据回滚 -->

# Appendix
