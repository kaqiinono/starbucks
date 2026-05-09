# 审计日志获取指南

## 概述

NewMind AI Hub 内置了完整的审计日志系统，记录所有关键业务操作（登录、数据同步、模型调用、项目管理、支付等）。日志同时落地到两处存储：

| 存储位置 | 用途 |
|---|---|
| **PostgreSQL 数据库**（`AuditLog` 表） | API 查询、管理后台展示、按条件过滤 |
| **本地 JSONL 文件**（每日滚动） | SIEM / 日志采集平台（Filebeat、Fluentd、Vector 等）对接 |

---

## 一、通过 API 获取审计日志

所有接口均需在请求头携带有效的 JWT Token：

```
Authorization: Bearer <your_token>
```

### 1.1 按项目查询（普通用户）

查询当前用户指定项目的审计日志。

**接口**：`GET /api/v1/audit/projects/:projectId`

**权限**：已登录用户（只能查看自己拥有的项目）

**查询参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `action` | string | 按操作类型过滤，多个用逗号分隔，例如 `MODEL_CALL,TOOL_CALL` |
| `resourceType` | string | 按资源类型过滤，多个用逗号分隔 |
| `resourceId` | string | 按具体资源 ID 精确过滤 |
| `startDate` | string (ISO 8601) | 时间范围起点，例如 `2026-01-01T00:00:00Z` |
| `endDate` | string (ISO 8601) | 时间范围终点 |
| `limit` | number | 每页条数，默认 `100`，最大 `500` |
| `offset` | number | 分页偏移，默认 `0` |

**响应示例**：

```json
{
  "logs": [
    {
      "id": "clxxxxxx",
      "action": "MODEL_CALL",
      "resourceType": "MODEL",
      "resourceId": "gpt-4o",
      "projectId": "proj_xxx",
      "userId": "user_xxx",
      "metadata": { "model": "gpt-4o", "tokens": 1024 },
      "ipAddress": "192.168.1.1",
      "userAgent": "NewMind AI/1.0",
      "createdAt": "2026-04-27T03:00:00.000Z",
      "User": {
        "id": "user_xxx",
        "email": "user@example.com",
        "username": "Alice"
      }
    }
  ],
  "pagination": {
    "total": 328,
    "offset": 0,
    "limit": 100
  }
}
```

**请求示例**：

```bash
curl "https://your-hub-domain/api/v1/audit/projects/proj_xxx?action=MODEL_CALL&startDate=2026-04-01T00:00:00Z&limit=50" \
  -H "Authorization: Bearer <token>"
```

---

### 1.2 全局查询（管理员专属）

查询所有用户、所有项目的审计日志，包含无项目上下文的认证类事件（`projectId` 为 `null`）。

**接口**：`GET /api/v1/audit/admin/logs`

**权限**：`ADMIN` 角色

**查询参数**（在 1.1 基础上额外支持）：

| 参数 | 类型 | 说明 |
|---|---|---|
| `userId` | string | 按用户 ID 精确过滤 |
| `email` | string | 按邮箱模糊过滤（不区分大小写，当 `userId` 同时存在时被忽略） |

**请求示例**：

```bash
# 查询某用户最近的登录事件
curl "https://your-hub-domain/api/v1/audit/admin/logs?action=LOGIN_SUCCESS,LOGIN_FAILURE&email=user@example.com&limit=20" \
  -H "Authorization: Bearer <admin_token>"
```

---

## 二、通过 API 导出审计日志

支持将审计日志导出为 **JSON** 或 **CSV** 文件。

> **前提条件**：服务端环境变量 `AUDIT_EXPORT_ENABLED=true`（默认已开启）。若该值为 `false`，导出接口将返回 `403`。

### 2.1 按项目导出

**接口**：`POST /api/v1/audit/projects/:projectId/export`

**权限**：项目 owner

**请求体（JSON）**：

```json
{
  "format": "csv",
  "startDate": "2026-01-01T00:00:00Z",
  "endDate": "2026-04-30T23:59:59Z"
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `format` | `"json"` \| `"csv"` | 导出格式，默认 `json` |
| `startDate` | string (ISO 8601) | 可选，时间范围起点 |
| `endDate` | string (ISO 8601) | 可选，时间范围终点 |

**请求示例**：

```bash
# 导出为 CSV
curl -X POST "https://your-hub-domain/api/v1/audit/projects/proj_xxx/export" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"format":"csv","startDate":"2026-04-01T00:00:00Z"}' \
  -o audit-log.csv
```

### 2.2 全局导出（管理员专属）

**接口**：`POST /api/v1/audit/admin/export`

**权限**：`ADMIN` 角色

导出全平台所有日志，参数与 2.1 相同，响应的 CSV 额外包含 `Project ID` 列。

```bash
curl -X POST "https://your-hub-domain/api/v1/audit/admin/export" \
  -H "Authorization: Bearer <admin_token>" \
  -H "Content-Type: application/json" \
  -d '{"format":"json"}' \
  -o audit-global.json
```

---

## 三、通过本地 JSONL 文件获取（SIEM 对接）

Hub 在写入数据库的同时，会将每条审计记录以 JSON Lines 格式追加到本地磁盘文件，供 SIEM 日志采集平台（如 Filebeat、Fluentd、Vector）实时消费。

### 3.1 文件路径

| 配置方式 | 路径 |
|---|---|
| 默认路径（未设置环境变量时） | `<hub_root>/logs/audit/audit-YYYY-MM-DD.jsonl` |
| 自定义路径 | 设置环境变量 `AUDIT_LOG_DIR=/your/custom/path` |

文件按 **UTC 日期**每天滚动，命名规则为 `audit-2026-04-27.jsonl`。

### 3.2 文件格式（每行一条 JSON）

```json
{"timestamp":"2026-04-27T03:00:00.000Z","userId":"user_xxx","action":"MODEL_CALL","resourceType":"MODEL","resourceId":"gpt-4o","projectId":"proj_xxx","metadata":{"tokens":1024},"ipAddress":"192.168.1.1","userAgent":"NewMind AI/1.0"}
```

### 3.3 文件保留策略

| 配置 | 说明 |
|---|---|
| 默认保留天数 | **90 天** |
| 自定义保留天数 | 设置环境变量 `AUDIT_LOG_RETENTION_DAYS=<天数>` |

Hub 启动后会自动运行清理任务，每 24 小时扫描一次，删除超过保留期的 `.jsonl` 文件。

### 3.4 Filebeat 配置参考

```yaml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /path/to/hub/logs/audit/audit-*.jsonl
    json.keys_under_root: true
    json.add_error_key: true

output.elasticsearch:
  hosts: ["https://your-es-host:9200"]
  index: "newmind-audit-%{+yyyy.MM.dd}"
```

---

## 四、审计事件类型参考

### 操作类型（`action` 字段）

| 类别 | 值 | 说明 |
|---|---|---|
| **认证** | `REGISTER` | 用户注册 |
| | `LOGIN_SUCCESS` / `LOGIN_FAILURE` | 登录成功 / 失败 |
| | `LOGOUT` | 登出 |
| | `TOKEN_REFRESH` | Token 刷新 |
| | `SSO_LOGIN_SUCCESS` / `SSO_LOGIN_FAILURE` | SSO 登录成功 / 失败 |
| | `PASSWORD_RESET_REQUESTED` / `PASSWORD_RESET_COMPLETED` | 密码重置请求 / 完成 |
| **项目** | `PROJECT_CREATED` / `PROJECT_UPDATED` / `PROJECT_DELETED` | 项目增删改 |
| **数据同步** | `SYNC_PUSH` / `SYNC_PULL` | 数据推送 / 拉取 |
| **系统提示词** | `SYSTEM_PROMPT_SET` / `SYSTEM_PROMPT_CLEARED` | 系统提示词设置 / 清除 |
| **管理员** | `ADMIN_LIST_USERS` / `ADMIN_VIEW_USER_STATS` / `ADMIN_VIEW_STATS` | 管理员查看用户/统计 |
| **模型调用** | `MODEL_CALL` | LLM 模型调用 |
| **工具调用** | `TOOL_CALL` / `TOOL_QUOTA_EXCEEDED` | 工具调用 / 配额超限 |
| **Token/余额** | `TOKEN_ADDED` / `TOKEN_DEDUCTED` | Token 增加 / 扣减 |
| | `USD_TOPUP` / `USD_CHARGED` | USD 充值 / 扣费 |
| **支付** | `PAYMENT_CHECKOUT_CREATED` / `SUBSCRIPTION_CHECKOUT_CREATED` | 支付会话创建 |
| **License** | `LICENSE_ACTIVATED` / `LICENSE_DEACTIVATED` | License 激活 / 停用 |
| **自定义模型** | `CUSTOM_MODEL_CREATED` / `CUSTOM_MODEL_UPDATED` / `CUSTOM_MODEL_DELETED` | 自定义模型管理 |
| **数据治理** | `ACCOUNT_DELETED` / `DATA_EXPORT` | 账号删除 / 数据导出 |
| **审计导出** | `AUDIT_EXPORT` | 审计日志导出操作本身 |

### 资源类型（`resourceType` 字段）

`AUTH` / `PROJECT` / `SYNC` / `SYSTEM_PROMPT` / `ADMIN` / `PAYMENT` / `USER` / `LICENSE` / `MODEL` / `TOOL` / `TOKEN` / `BALANCE` / `CUSTOM_MODEL`

---

## 五、环境变量汇总

| 变量名 | 默认值 | 说明 |
|---|---|---|
| `AUDIT_LOG_DIR` | `<hub_root>/logs/audit` | 本地 JSONL 文件存储目录 |
| `AUDIT_LOG_RETENTION_DAYS` | `90` | 本地文件保留天数 |
| `AUDIT_EXPORT_ENABLED` | `true` | 是否开启 API 导出功能 |
