---
tags:
  - requirement
title:
developer: hugo
qa:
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

<!-- 只列变更清单（新增 / 修改 / 废弃的接口与消息），详细契约写在 §5 Interface Specification -->

## 4.6 Non-functional

<!-- 性能与容量 / 并发、幂等、事务边界 / 新旧数据与版本兼容 / 数据安全 -->

## 4.7 Dependencies

<!-- 上下游系统、团队、前端联动 -->

# 5. Interface Specification

<!-- 与其他微服务、前端的交互对接文档，可直接发给对接方。每个接口 / 消息一个条目，按 5.3 / 5.4 的骨架填写；不涉及的小节写“无”，整章不涉及写“无对外接口变更” -->

## 5.1 Interface Overview

| # | Type | Name / Path / Topic | Provider → Consumer | Change | Status | Section |
|---|---|---|---|---|---|---|
| 1 | HTTP / MQ / RPC |  |  | New / Modified / Deprecated | Draft / Agreed / Integrated |  |

## 5.2 Conventions

<!-- 所有接口共用的约定；与团队现有规范一致时写“遵循现有规范”并给出链接 -->

- **Base URL / Environments**: SIT / UAT / PROD
- **Authentication**:
- **Common Headers**:
- **Response Envelope**:
- **Common Error Codes**:
- **Data Formats**: 时间格式与时区 / 金额与精度 / 枚举 / 分页 / 字符编码
- **Versioning & Compatibility**: 新增字段向后兼容，删改字段需提前通知对接方

## 5.3 HTTP APIs

### 5.3.1 <Interface Name>

| Item | Value |
|---|---|
| Method & Path | `POST /xxx-api/...` |
| Provider → Consumer |  |
| Auth |  |
| Idempotent | Yes / No（幂等键：） |
| Timeout / Rate Limit |  |

**Request**

| Field | Location | Type | Required | Description | Example |
|---|---|---|---|---|---|
|  | header / path / query / body |  | Y / N |  |  |

```json
{}
```

**Response**

| Field | Type | Required | Description | Example |
|---|---|---|---|---|
|  |  |  |  |  |

```json
{}
```

**Error Codes**

| Code | HTTP Status | Meaning | Consumer Handling |
|---|---|---|---|
|  |  |  |  |

**Notes**: 调用时机 / 重试策略 / 兼容性说明

## 5.4 Messages (MQ / Kafka)

### 5.4.1 <Topic>

| Item | Value |
|---|---|
| Topic |  |
| Producer → Consumer (Group) |  |
| Message Key / Ordering |  |
| Delivery Semantics | At-least-once（消费方需幂等） |
| Headers |  |

**Payload**

| Field | Type | Required | Description | Example |
|---|---|---|---|---|
|  |  |  |  |  |

```json
{}
```

**Consumer Handling**: 幂等键 / 重试与死信 / 失败处理

## 5.5 Front-end Interaction

<!-- 页面 / 功能 → 调用接口、字段与枚举的展示映射、权限码、错误提示文案 -->

| Page / Feature | API | Field / Enum Mapping | Permission | Error Prompt |
|---|---|---|---|---|
|  |  |  |  |  |

## 5.6 Integration & Sign-off

| Counterparty | Team / Contact | Environment | Integration Date | Status |
|---|---|---|---|---|
|  |  |  |  | Pending / In Progress / Passed |

## 5.7 Change History

| Date | Change | Notified |
|---|---|---|
|  |  |  |

# 6. Impact
## 6.1 Data
## 6.2 Processing
## 6.3 Upstream / Downstream & Operations

# 7. Risks

| Risk | Likelihood / Impact | Mitigation |
|---|---|---|
|  |  |  |

# 8. Testing Plan
## 8.1 Unit

<!-- 变更类覆盖率 ≥ 60% -->

## 8.2 Integration / UAT
## 8.3 Regression

# 9. Rollout Plan
## 9.1 Steps
## 9.2 Post-release Verification & Monitoring

# 10. Rollback Plan

<!-- 触发条件 / 代码回滚 / 数据回滚 -->

# Appendix
