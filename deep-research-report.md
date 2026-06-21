# 基于 Tauri 与 SQLite 的桌面应用实施蓝图

## Executive Summary

这份方案把你的需求收敛为一个**离线优先、可逐步增强、适合中小型桌面应用**的技术蓝图：前端采用 **Vue 3 + TypeScript + Vite**，桌面壳与系统能力由 **Tauri** 承担，业务规则、数据库访问、导入导出、同步编排与安全边界尽量放在 Rust 侧，通过 **IPC（Inter-Process Communication）** 的 `command` 做请求/响应，通过 `event` 做状态广播，通过 `channel` 做大数据量或流式传输；日志、文件选择、受限文件系统访问、密钥保管分别使用官方插件。Tauri 官方文档明确指出：它是一个使用 Rust 工具链与系统 WebView 构建桌面应用的组合式工具包，前端与 Rust 后端通过消息传递桥接；命令适合参数化调用，事件适合生命周期/状态通知，而流式数据更推荐使用 channel。citeturn33view0turn34view4turn32view3turn32view4

数据库层建议以 **SQLite + `STRICT` 表 + `PRAGMA foreign_keys=ON` + `WAL`（Write-Ahead Logging）** 为基线。原因很直接：SQLite 官方文档说明外键约束默认**不自动启用**，需要显式打开；`WAL` 模式通常具有更好的并发读写表现，读者不会阻塞写者、写者也通常不会阻塞读者；同时 SQLite 的 `ALTER TABLE` 能力有限，复杂结构演进常常需要“新表—拷贝数据—重命名”的迁移方式，因此从第一天就把迁移纳入工程主线，比事后补救更稳妥。`STRICT` 表能部分缓解 SQLite 动态类型带来的“列声明与真实入值不一致”问题。citeturn28view2turn11view1turn11view2turn11view3turn11view5

在前端框架选择上，我推荐 **Vue 3**。React 官方把自己定位为“用于 Web 与原生用户界面的库”，强调组件化，但也明确说明 React 本身**不规定**路由与数据获取方式；Vue 官方则强调自己是**渐进式框架**，支持从简单页面增强到完整应用的渐进采纳，并把 **SFC（Single-File Component）** 作为构建完整应用时的推荐写法；Svelte 官方强调其核心优势是**编译式**，把声明式组件编译为运行时代码。针对你这个“中小型桌面应用 + 表单/列表/设置/导入导出 + 需要大模型逐步生成代码”的场景，Vue 的 SFC 组织方式、模板可读性与渐进式心智负担更平衡；如果团队已经深度 React 化，也完全可以平移到 React，Rust 与数据库层几乎不变。citeturn15view0turn16view0turn16view1turn16view7turn16view3

你上传的需求文档实际上已经不是“空白当前逻辑”：它包含了较明确的业务对象与流程，例如用户成长、任务/奇遇、商店/兑换、排行榜、社交/帮派、事件/时间线等。因此，下文虽然按“通用中小型桌面应用”来组织，但数据库与模块边界会采用**通用核心表 + 领域专表可扩展**的方式；如果你的实际产品就是该文档对应项目，那么只需要把通用 `records` 拆成更细的业务表即可。fileciteturn0file0

### 建议栈总览

| 维度 | 推荐选择 | 说明 |
|---|---|---|
| 桌面框架 | Tauri 2 | Rust + 系统 WebView；命令、事件、插件能力完整 |
| 前端 | Vue 3 + TypeScript + Vite | 推荐；如果团队已有 React 体系，可替换为 React |
| 数据库 | SQLite | 本地单文件数据库，适合桌面离线优先 |
| 密钥/密文 | Stronghold | 适合保存数据库密钥、刷新令牌、导出签名密钥 |
| 日志 | Tauri Log 插件 | 同时输出到终端、WebView 控制台、文件 |
| 文件操作 | Dialog + File System 插件 | 导入/导出、备份、选择目录 |
| 测试 | Rust 单元/集成 + Vitest + Tauri WebDriver | 分层覆盖逻辑、前端、桌面端到端 |
| 发布 | GitHub Actions + tauri-action | 多平台构建与发布流水线 |

上表中的插件能力、测试能力与流水线能力，都有对应的官方支持页面和示例。citeturn12view0turn12view2turn12view3turn14view0turn12view4turn22view0

## 项目目标与功能分层

### 需求边界与假设

下面这些项目前提，你没有明确指定，我统一标记为“未指定”，并给出默认假设，避免大模型后续生成代码时失焦。

| 项 | 状态 | 默认假设 |
|---|---|---|
| 项目代号 | 未指定 | 以下文档临时用 `desktop-app` 代称 |
| UI 组件库 | 未指定 | 先用原生组件/少量自建组件，后续再引入 |
| 包管理器 | 未指定 | 以下命令统一以 `pnpm` 为例，`npm/yarn/bun` 可等价替换 |
| 业务领域实体最终名称 | 未指定 | 先用通用 `records / tags / sync_outbox`；若按你上传 PRD 落地，再拆分为更细领域表fileciteturn0file0 |
| 本地同步目标 | 未指定 | 当前版本按“本地数据库与导入/导出包、备份快照之间的同步”处理，不默认做云同步 |
| 多用户模式 | 未指定 | 默认支持“单设备多账号”，但只允许单活动会话 |
| 附件管理 | 未指定 | 当前版本只做结构化数据与 CSV/JSON 文件导入导出 |
| 加密强度要求 | 未指定 | 默认做密码散列 + 秘钥保管；整库加密列为可选增强 |

### 功能清单

| 层级 | 功能 | 关键交互 | 核心实体 |
|---|---|---|---|
| 必选 | 本地用户认证 | 登录、登出、会话恢复、修改密码 | `app_users`、`user_sessions` |
| 必选 | 数据记录 | 新建、编辑、软删除、批量状态更新 | `records`、`tags`、`record_tags` |
| 必选 | 数据查询 | 列表、筛选、排序、分页、关键词搜索 | `records` |
| 必选 | 导入导出 | CSV/JSON 导入、模板导出、失败回执 | `import_jobs`、`export_jobs` |
| 必选 | 设置 | 应用级设置、用户级偏好、主题/语言/路径 | `app_settings`、`user_settings` |
| 必选 | 本地同步编排 | 记录变更、生成待同步队列、手动同步、冲突提示 | `sync_outbox` |
| 必选 | 日志与审计 | 操作审计、错误日志、导入导出日志 | `audit_logs` |
| 可选 | 附件管理 | 文件挂载、预览、导入关联 | `attachments` 或文件目录 |
| 可选 | 多窗口 | 主窗口、导入窗口、日志窗口、设置窗口 | Window labels |
| 可选 | 高级搜索 | 保存筛选器、全文检索、搜索历史 | `saved_filters`、FTS 扩展 |
| 可选 | 自动备份 | 启动备份、退出备份、定时备份 | `backups` |
| 未来扩展 | 云同步 | 远端 API、差量同步、设备冲突解决 | `sync_runs`、远程接口 |
| 未来扩展 | 权限/角色 | 角色、资源权限、审计策略 | `roles`、`permissions` |
| 未来扩展 | 插件化业务域 | 领域模块独立装载 | feature modules |

### 关键交互流程

**本地认证流**建议采用“用户名/密码 → Rust 命令校验 → 签发本地会话 → 前端拿到用户摘要”的路径，而不是让前端直接接触数据库。Tauri 的 `invoke` 命令天然适合这种有参调用与返回结果的场景；如果命令返回 `Result`，前端得到的是 resolved/rejected Promise，这正好契合登录错误、密码错误、账户禁用等本地认证分支。citeturn32view0turn32view1turn32view3

**数据记录流**建议采用“列表页 → 筛选条件本地状态 → 命令查询 → 小批量分页回传 → 详情页命令更新 → 记录入 `sync_outbox`”的模型。Tauri 官方明确提醒：命令返回值会经序列化到前端，因此不适合把超大文件或超大结果集整包返回；大列表查询要分页，大附件读取要用 channel 或 ArrayBuffer 响应。citeturn32view0turn31view3

**导入导出流**建议拆成两个阶段：先用 `dialog`/`fs` 选择文件与目标目录，再由 Rust 后端执行解析、校验、写库或写出。进度通知用 `event`，大文件流或分块处理用 `channel`。这是因为 Tauri 官方文档明确指出：事件没有强类型保障、载荷是 JSON 字符串，不适合大消息与高吞吐；而 channel 正是推荐的流式传输机制。citeturn32view4turn31view3turn12view3

**设置与本地同步流**建议区分两类状态：关键业务配置进入 SQLite，可查询、可备份、可迁移；少量 UI 偏好或临时键值，可放入官方 Store 插件，因为它本质上就是持久化键值存储。同步部分则建议把每次业务变更写入 `sync_outbox`，先把“本地一致性”做扎实，再决定是否对接云端。citeturn13view0

## Tauri 架构与通信设计

### 前端框架选择

| 方案 | 官方定位 | 更适合什么 | 对本项目的判断 |
|---|---|---|---|
| React | React 官方把自己定义为“用于 Web 和原生用户界面的库”，强调组件组合；但也明确说 React 本身不规定路由与数据获取方式。citeturn15view0 | 团队已深度 React 化；已有组件资产 | **可用**，但工程约束需要自己补齐 |
| Vue | Vue 官方强调自己是“渐进式框架”，支持从简单增强到完整应用，并推荐在完整应用中使用 `SFC`（Single-File Component）。citeturn16view0turn16view1turn16view7 | 中小型业务桌面、表单与列表密集型应用 | **推荐**，组织清晰、渐进成本低 |
| Svelte | Svelte 官方强调编译式架构：把声明式组件编译为运行时代码。citeturn16view3 | 希望前端层尽量轻、代码简洁 | **可选**，但团队/生态熟悉度要确认 |

**结论：推荐 Vue 3。**  
不是因为 React 或 Svelte 不好，而是因为这个项目更像“高密度业务界面 + 本地桌面能力 + 需要稳定分层 + 适合让大模型按模块吐代码”。Vue 的 `SFC` 更适合把页面、表单、表格、弹窗与组合式状态集中在单文件内管理；Rust/Tauri/SQLite 层保持不变，后续如果要平移到 React/Svelte，只需要替换 `src/` 前端目录，不必推翻 `src-tauri/`。这一结论主要是工程推荐，但其官方能力边界来自上述框架文档。citeturn15view0turn16view0turn16view1turn16view3

### 推荐目录结构

```text
desktop-app/
├─ src/
│  ├─ app/
│  │  ├─ router/
│  │  ├─ layouts/
│  │  └─ providers/
│  ├─ features/
│  │  ├─ auth/
│  │  ├─ records/
│  │  ├─ import-export/
│  │  ├─ settings/
│  │  └─ sync/
│  ├─ shared/
│  │  ├─ api/
│  │  ├─ components/
│  │  ├─ types/
│  │  └─ utils/
│  └─ main.ts
├─ src-tauri/
│  ├─ capabilities/
│  │  └─ default.json
│  ├─ migrations/
│  │  ├─ 0001_init.sql
│  │  └─ 0002_sync.sql
│  ├─ src/
│  │  ├─ commands/
│  │  │  ├─ auth.rs
│  │  │  ├─ records.rs
│  │  │  ├─ import_export.rs
│  │  │  ├─ settings.rs
│  │  │  └─ sync.rs
│  │  ├─ db/
│  │  │  ├─ mod.rs
│  │  │  ├─ migrations.rs
│  │  │  └─ repositories/
│  │  ├─ services/
│  │  ├─ errors.rs
│  │  ├─ state.rs
│  │  └─ lib.rs
│  ├─ tauri.conf.json
│  └─ Cargo.toml
└─ .github/workflows/
```

### 项目架构图

```mermaid
flowchart LR
  UI[Vue 3 Frontend]
  API[前端 Service 层]
  IPC[IPC 边界\nCommands / Events / Channels]
  CORE[Tauri Rust Core]
  CMD[Commands]
  SVC[应用服务层]
  REPO[Repository 数据访问层]
  DB[(SQLite)]
  PLUGINS[官方插件\nDialog / FS / Log / Stronghold / Store]
  FILES[导入导出文件\n备份目录]
  CAP[Capabilities 权限]

  UI --> API --> IPC --> CORE
  CORE --> CMD --> SVC --> REPO --> DB
  CORE --> PLUGINS
  PLUGINS --> FILES
  CAP --> CORE
  CORE -->|event/channel| UI
```

### 通信方式选型

Tauri 的 IPC（Inter-Process Communication）本质上是安全消息传递。官方文档把 **Commands**、**Events** 作为两种主要原语：`command` 更像有类型的函数调用，适合前端发请求、Rust 返回结果；`event` 是 fire-and-forget 的单向消息，适合生命周期与状态变化通知；而当数据量变大、高吞吐、需要流式反馈时，官方明确推荐使用 **channel**。citeturn34view4turn32view4turn31view3

在本项目里，建议采用下面这张矩阵，而不是“所有东西都用命令”或“所有东西都用事件”：

| 场景 | 推荐机制 | 原因 |
|---|---|---|
| 登录、查询、保存、删除 | `command` | 有输入、有返回值、有错误分支 |
| 同步开始/结束、导入进度、全局提醒 | `event` | 一对多广播更自然 |
| 大文件导入、导出进度、分块读取 | `channel` | 官方推荐流式数据通道 |
| 系统级能力扩展 | `plugin` | 复用官方能力并纳入权限体系 |

### 前后端调用示例

前端调用 Rust 命令时，参数通过 JSON 对象传入，返回值经 Promise 返回；这与 Tauri 官方 `invoke` 模式一致。citeturn32view0turn32view3

```ts
// src/features/records/api.ts
import { invoke } from '@tauri-apps/api/core';
import { listen } from '@tauri-apps/api/event';

export interface RecordInput {
  title: string;
  category: string;
  content: string;
  tags: string[];
}

export interface RecordDto {
  id: string;
  ownerUserId: string;
  title: string;
  category: string;
  content: string;
  status: 'draft' | 'active' | 'archived';
  createdAt: string;
  updatedAt: string;
}

export interface SyncProgress {
  stage: string;
  current: number;
  total: number;
}

export async function createRecord(input: RecordInput): Promise<RecordDto> {
  return invoke<RecordDto>('create_record', { input });
}

export async function subscribeSyncProgress(
  handler: (payload: SyncProgress) => void,
) {
  const unlisten = await listen<SyncProgress>('sync-progress', (event) => {
    handler(event.payload);
  });
  return unlisten;
}
```

Rust 侧建议把“命令层”和“数据库访问层”分开：命令只做输入输出适配、错误映射与状态广播；真正的业务校验和写库逻辑进 service/repository。Tauri 官方也建议命令错误返回 `Result`，并说明复杂错误类型可用 `thiserror` 建模，再由 `serde::Serialize` 控制序列化形式。citeturn32view1turn32view2turn18view5turn18view4

```rust
// src-tauri/src/errors.rs
use serde::Serialize;
use thiserror::Error;

#[derive(Debug, Error)]
pub enum AppError {
    #[error("validation failed: {0}")]
    Validation(String),
    #[error("database error: {0}")]
    Database(String),
    #[error("unauthorized")]
    Unauthorized,
}

#[derive(Debug, Serialize)]
#[serde(tag = "kind", content = "message", rename_all = "camelCase")]
pub enum AppErrorDto {
    Validation(String),
    Database(String),
    Unauthorized,
}

impl From<AppError> for AppErrorDto {
    fn from(value: AppError) -> Self {
        match value {
            AppError::Validation(msg) => Self::Validation(msg),
            AppError::Database(msg) => Self::Database(msg),
            AppError::Unauthorized => Self::Unauthorized,
        }
    }
}
```

```rust
// src-tauri/src/commands/records.rs
use serde::{Deserialize, Serialize};
use tauri::{Emitter, State};

use crate::{errors::{AppError, AppErrorDto}, state::AppState};

#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct CreateRecordInput {
    pub current_user_id: String,
    pub title: String,
    pub category: String,
    pub content: String,
    pub tags: Vec<String>,
}

#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct RecordDto {
    pub id: String,
    pub owner_user_id: String,
    pub title: String,
    pub category: String,
    pub content: String,
    pub status: String,
    pub created_at: String,
    pub updated_at: String,
}

#[tauri::command]
pub fn create_record(
    app: tauri::AppHandle,
    state: State<'_, AppState>,
    input: CreateRecordInput,
) -> Result<RecordDto, AppErrorDto> {
    let record = crate::db::repositories::records::create(&state, input)
        .map_err(AppErrorDto::from)?;

    app.emit("record-changed", &record)
        .map_err(|e| AppErrorDto::from(AppError::Database(e.to_string())))?;

    Ok(record)
}
```

### 能力控制与插件策略

Tauri 的安全模型里，**capabilities（能力）** 与插件权限非常关键。官方文档强调：插件命令默认是阻断的，需要在 `capabilities` 中显式给窗口授权；文件系统插件也通过不同 scope 精确限制可读写目录。对业务桌面应用而言，这意味着你不应该让所有窗口、所有前端代码无差别拥有完整文件读写或密钥访问权限。citeturn35view1turn13view3turn8view3

```json
// src-tauri/capabilities/default.json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "main-capability",
  "description": "Main window capability",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "dialog:default",
    "log:default",
    "stronghold:default",
    "fs:create-app-specific-dirs",
    "fs:scope-appdata-recursive",
    "fs:allow-read-file",
    "fs:allow-write-file",
    "fs:allow-read-dir"
  ]
}
```

一个很重要的工程判断是：**不要把“前端直接执行 SQL”作为主路径**。官方 SQL 插件确实能把 SQLite/MySQL/PostgreSQL 暴露给前端，甚至用权限区分 `load`、`select`、`execute`；但对有认证、审计、导入导出和同步语义的业务应用来说，让前端持有任意 SQL 执行能力，会削弱业务约束与安全边界。更稳妥的方式是：前端只调用领域命令，Rust 侧统一落库。这个结论是基于官方插件权限模型做出的工程推断。citeturn7view1turn7view2turn8view3

## SQLite 模式与数据迁移设计

### 设计原则

这个项目的数据库基线建议固定为以下四条：

1. **每次连接都执行 `PRAGMA foreign_keys=ON`**。SQLite 官方 FAQ 明确说明外键支持默认不启用。citeturn28view2  
2. **启用 `WAL` 模式**。SQLite 官方说明 `WAL` 在多数场景下更快，并提供更好的并发性。citeturn11view0turn11view1  
3. **业务表尽量使用 `STRICT`**，减少动态类型带来的脏数据。SQLite 官方 `CREATE TABLE` 文档说明可以用 `STRICT` 做更严格的类型检查。citeturn11view5  
4. **把复杂迁移视为重建表操作**。因为 SQLite 的 `ALTER TABLE` 只支持有限子集，复杂结构调整经常要走“创建新表—迁移数据—替换旧表”路径。citeturn11view3turn28view2

### 数据库 ER 图

```mermaid
erDiagram
  APP_USERS ||--o{ USER_SESSIONS : owns
  APP_USERS ||--o{ RECORDS : creates
  APP_USERS ||--o{ USER_SETTINGS : owns
  APP_USERS ||--o{ IMPORT_JOBS : runs
  APP_USERS ||--o{ EXPORT_JOBS : runs
  APP_USERS ||--o{ SYNC_OUTBOX : owns
  APP_USERS ||--o{ AUDIT_LOGS : acts

  RECORDS ||--o{ RECORD_TAGS : has
  TAGS ||--o{ RECORD_TAGS : maps

  APP_USERS {
    text id PK
    text username UK
    text password_hash
    text display_name
    integer is_active
    text created_at
    text updated_at
  }

  USER_SESSIONS {
    text id PK
    text user_id FK
    text token_hash UK
    text expires_at
    text revoked_at
    text created_at
  }

  RECORDS {
    text id PK
    text owner_user_id FK
    text title
    text category
    text content
    text status
    integer version
    text created_at
    text updated_at
    text deleted_at
  }

  TAGS {
    text id PK
    text owner_user_id FK
    text name
    text created_at
  }

  RECORD_TAGS {
    text record_id FK
    text tag_id FK
  }

  APP_SETTINGS {
    text key PK
    text value_json
    text updated_at
  }

  USER_SETTINGS {
    text user_id FK
    text key
    text value_json
    text updated_at
  }

  IMPORT_JOBS {
    text id PK
    text user_id FK
    text source_path
    text file_type
    text status
    integer total_rows
    integer success_rows
    integer failed_rows
    text error_report_path
    text created_at
    text finished_at
  }

  EXPORT_JOBS {
    text id PK
    text user_id FK
    text target_path
    text format
    text status
    integer total_rows
    text created_at
    text finished_at
  }

  SYNC_OUTBOX {
    text id PK
    text user_id FK
    text entity_type
    text entity_id
    text operation
    text payload_json
    text status
    integer retry_count
    text last_error
    text created_at
    text updated_at
  }

  AUDIT_LOGS {
    text id PK
    text user_id FK
    text action
    text entity_type
    text entity_id
    text detail_json
    text created_at
  }
```

### 建表 SQL

下面这套 SQL 是**通用核心模型**。如果你的实际业务沿用上传 PRD 对应的领域对象，那么你可以保留这套公共基座，再把 `records` 细分成任务、事件、货币流水、商城订单、排行榜快照等专表。fileciteturn0file0

```sql
PRAGMA foreign_keys = ON;
PRAGMA journal_mode = WAL;

CREATE TABLE IF NOT EXISTS app_users (
  id              TEXT PRIMARY KEY NOT NULL,
  username        TEXT NOT NULL UNIQUE,
  password_hash   TEXT NOT NULL,
  display_name    TEXT NOT NULL,
  is_active       INTEGER NOT NULL DEFAULT 1 CHECK (is_active IN (0, 1)),
  created_at      TEXT NOT NULL,
  updated_at      TEXT NOT NULL
) STRICT;

CREATE TABLE IF NOT EXISTS user_sessions (
  id              TEXT PRIMARY KEY NOT NULL,
  user_id         TEXT NOT NULL,
  token_hash      TEXT NOT NULL UNIQUE,
  expires_at      TEXT NOT NULL,
  revoked_at      TEXT,
  created_at      TEXT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES app_users(id) ON DELETE CASCADE
) STRICT;

CREATE TABLE IF NOT EXISTS records (
  id              TEXT PRIMARY KEY NOT NULL,
  owner_user_id   TEXT NOT NULL,
  title           TEXT NOT NULL,
  category        TEXT NOT NULL,
  content         TEXT NOT NULL,
  status          TEXT NOT NULL CHECK (status IN ('draft', 'active', 'archived')),
  version         INTEGER NOT NULL DEFAULT 1,
  created_at      TEXT NOT NULL,
  updated_at      TEXT NOT NULL,
  deleted_at      TEXT,
  FOREIGN KEY (owner_user_id) REFERENCES app_users(id) ON DELETE CASCADE
) STRICT;

CREATE TABLE IF NOT EXISTS tags (
  id              TEXT PRIMARY KEY NOT NULL,
  owner_user_id   TEXT NOT NULL,
  name            TEXT NOT NULL,
  created_at      TEXT NOT NULL,
  FOREIGN KEY (owner_user_id) REFERENCES app_users(id) ON DELETE CASCADE,
  UNIQUE (owner_user_id, name)
) STRICT;

CREATE TABLE IF NOT EXISTS record_tags (
  record_id       TEXT NOT NULL,
  tag_id          TEXT NOT NULL,
  PRIMARY KEY (record_id, tag_id),
  FOREIGN KEY (record_id) REFERENCES records(id) ON DELETE CASCADE,
  FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
) STRICT;

CREATE TABLE IF NOT EXISTS app_settings (
  key             TEXT PRIMARY KEY NOT NULL,
  value_json      TEXT NOT NULL,
  updated_at      TEXT NOT NULL
) STRICT;

CREATE TABLE IF NOT EXISTS user_settings (
  user_id         TEXT NOT NULL,
  key             TEXT NOT NULL,
  value_json      TEXT NOT NULL,
  updated_at      TEXT NOT NULL,
  PRIMARY KEY (user_id, key),
  FOREIGN KEY (user_id) REFERENCES app_users(id) ON DELETE CASCADE
) STRICT;

CREATE TABLE IF NOT EXISTS import_jobs (
  id                TEXT PRIMARY KEY NOT NULL,
  user_id           TEXT NOT NULL,
  source_path       TEXT NOT NULL,
  file_type         TEXT NOT NULL CHECK (file_type IN ('csv', 'json')),
  status            TEXT NOT NULL CHECK (status IN ('pending', 'running', 'done', 'failed')),
  total_rows        INTEGER NOT NULL DEFAULT 0,
  success_rows      INTEGER NOT NULL DEFAULT 0,
  failed_rows       INTEGER NOT NULL DEFAULT 0,
  error_report_path TEXT,
  created_at        TEXT NOT NULL,
  finished_at       TEXT,
  FOREIGN KEY (user_id) REFERENCES app_users(id) ON DELETE CASCADE
) STRICT;

CREATE TABLE IF NOT EXISTS export_jobs (
  id              TEXT PRIMARY KEY NOT NULL,
  user_id         TEXT NOT NULL,
  target_path     TEXT NOT NULL,
  format          TEXT NOT NULL CHECK (format IN ('csv', 'json')),
  status          TEXT NOT NULL CHECK (status IN ('pending', 'running', 'done', 'failed')),
  total_rows      INTEGER NOT NULL DEFAULT 0,
  created_at      TEXT NOT NULL,
  finished_at     TEXT,
  FOREIGN KEY (user_id) REFERENCES app_users(id) ON DELETE CASCADE
) STRICT;

CREATE TABLE IF NOT EXISTS sync_outbox (
  id              TEXT PRIMARY KEY NOT NULL,
  user_id         TEXT NOT NULL,
  entity_type     TEXT NOT NULL,
  entity_id       TEXT NOT NULL,
  operation       TEXT NOT NULL CHECK (operation IN ('create', 'update', 'delete')),
  payload_json    TEXT NOT NULL,
  status          TEXT NOT NULL CHECK (status IN ('pending', 'running', 'done', 'failed')),
  retry_count     INTEGER NOT NULL DEFAULT 0,
  last_error      TEXT,
  created_at      TEXT NOT NULL,
  updated_at      TEXT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES app_users(id) ON DELETE CASCADE
) STRICT;

CREATE TABLE IF NOT EXISTS audit_logs (
  id              TEXT PRIMARY KEY NOT NULL,
  user_id         TEXT,
  action          TEXT NOT NULL,
  entity_type     TEXT,
  entity_id       TEXT,
  detail_json     TEXT NOT NULL,
  created_at      TEXT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES app_users(id) ON DELETE SET NULL
) STRICT;

CREATE INDEX IF NOT EXISTS idx_sessions_user_expires
  ON user_sessions(user_id, expires_at);

CREATE INDEX IF NOT EXISTS idx_records_owner_updated
  ON records(owner_user_id, updated_at DESC);

CREATE INDEX IF NOT EXISTS idx_records_owner_status
  ON records(owner_user_id, status);

CREATE INDEX IF NOT EXISTS idx_import_jobs_user_status
  ON import_jobs(user_id, status, created_at DESC);

CREATE INDEX IF NOT EXISTS idx_export_jobs_user_status
  ON export_jobs(user_id, status, created_at DESC);

CREATE INDEX IF NOT EXISTS idx_sync_outbox_status_created
  ON sync_outbox(status, created_at);

CREATE INDEX IF NOT EXISTS idx_audit_logs_created
  ON audit_logs(created_at DESC);
```

### 示例 CRUD

```sql
-- Create
INSERT INTO records (
  id, owner_user_id, title, category, content, status, version, created_at, updated_at
) VALUES (
  :id, :owner_user_id, :title, :category, :content, 'draft', 1, :now, :now
);

-- Read list
SELECT id, title, category, status, created_at, updated_at
FROM records
WHERE owner_user_id = :owner_user_id
  AND deleted_at IS NULL
  AND (:status IS NULL OR status = :status)
ORDER BY updated_at DESC
LIMIT :limit OFFSET :offset;

-- Update with optimistic lock
UPDATE records
SET title = :title,
    category = :category,
    content = :content,
    status = :status,
    version = version + 1,
    updated_at = :now
WHERE id = :id
  AND version = :version
  AND deleted_at IS NULL;

-- Soft delete
UPDATE records
SET deleted_at = :now,
    updated_at = :now,
    version = version + 1
WHERE id = :id
  AND deleted_at IS NULL;
```

### Rust 数据访问示例

`rusqlite` 官方文档把自己定义为“SQLite 在 Rust 中的一个易用包装层”，非常适合桌面应用做显式 SQL 与仓储层封装。citeturn26view0

```rust
// src-tauri/src/db/repositories/records.rs
use rusqlite::{params, Connection};
use crate::commands::records::{CreateRecordInput, RecordDto};
use crate::errors::AppError;
use crate::state::AppState;

pub fn create(state: &AppState, input: CreateRecordInput) -> Result<RecordDto, AppError> {
    if input.title.trim().is_empty() {
        return Err(AppError::Validation("title is required".into()));
    }

    let now = chrono::Utc::now().to_rfc3339();
    let id = ulid::Ulid::new().to_string();

    let conn = state.db.lock().map_err(|_| AppError::Database("db lock poisoned".into()))?;
    insert_record(&conn, &id, &input, &now)?;

    Ok(RecordDto {
        id,
        owner_user_id: input.current_user_id,
        title: input.title,
        category: input.category,
        content: input.content,
        status: "draft".into(),
        created_at: now.clone(),
        updated_at: now,
    })
}

fn insert_record(
    conn: &Connection,
    id: &str,
    input: &CreateRecordInput,
    now: &str,
) -> Result<(), AppError> {
    conn.execute(
        r#"
        INSERT INTO records (
          id, owner_user_id, title, category, content, status, version, created_at, updated_at
        ) VALUES (?1, ?2, ?3, ?4, ?5, 'draft', 1, ?6, ?6)
        "#,
        params![id, input.current_user_id, input.title, input.category, input.content, now],
    )
    .map_err(|e| AppError::Database(e.to_string()))?;

    Ok(())
}
```

### 迁移策略

迁移建议采用**顺序 SQL 文件 + `schema_migrations` 表 + 启动时自动执行**。原因有两层：一是 SQLite 的结构变更能力有限；二是迁移必须成为“应用启动的一部分”，否则导入、发布、热修复都容易出现版本错配。SQLite 官方 FAQ 与 `ALTER TABLE` 文档都支持这个判断。citeturn11view3turn28view2

```rust
// src-tauri/src/db/migrations.rs
use rusqlite::{params, Connection};

const MIGRATIONS: &[(i64, &str, &str)] = &[
    (1, "init", include_str!("../migrations/0001_init.sql")),
    (2, "sync", include_str!("../migrations/0002_sync.sql")),
];

pub fn run_migrations(conn: &Connection) -> rusqlite::Result<()> {
    conn.execute_batch(
        r#"
        PRAGMA foreign_keys = ON;
        CREATE TABLE IF NOT EXISTS schema_migrations (
          version     INTEGER PRIMARY KEY NOT NULL,
          name        TEXT NOT NULL,
          applied_at  TEXT NOT NULL
        ) STRICT;
        "#
    )?;

    for (version, name, sql) in MIGRATIONS {
        let applied = conn.query_row(
            "SELECT EXISTS(SELECT 1 FROM schema_migrations WHERE version = ?1)",
            params![version],
            |row| row.get::<_, i64>(0),
        )?;

        if applied == 0 {
            let tx = conn.unchecked_transaction()?;
            tx.execute_batch(sql)?;
            tx.execute(
                "INSERT INTO schema_migrations(version, name, applied_at) VALUES (?1, ?2, datetime('now'))",
                params![version, name],
            )?;
            tx.commit()?;
        }
    }

    Ok(())
}
```

### 加密与多用户隔离

SQLite 官方文档没有给出一套“原生整库加密”的标准工作流；如果你确实需要**整库加密**，更现实的选择是 SQLCipher。SQLCipher 官方文档说明它基于 SQLite，并通过 `PRAGMA key`、`PRAGMA rekey` 等机制提供数据库级加密能力。citeturn27view0

对这个项目，我建议采用分层安全：

- **默认方案**：用户密码做安全散列；数据库文件放在应用私有目录；敏感密钥不落 SQLite 明文。Stronghold 官方插件就是为“保存 secrets and keys”设计的，并可用 Argon2 初始化口令派生。citeturn37view0
- **增强方案**：数据库用 SQLCipher，解锁口令或派生后的主密钥放入 Stronghold。citeturn27view0turn37view0
- **多用户隔离方案**：  
  - 轻量方案：共享一套数据库，用 `owner_user_id` 隔离数据；  
  - 强隔离方案：每个用户一个独立 `.db` 文件，路径按 `app_local_data_dir/{user_id}/app.db` 分层保存。  
  前者更适合“单设备多账号”，后者更适合合规或导入导出隔离需求。

## 分步骤实现清单

### 分步骤实现表

下表按“便于大模型逐步生成代码”的原则拆分；时间是**单个熟悉 Tauri/Rust 的工程师粗略估算**，仅作排期参考。

| 小任务 | 预期产出 | 关键命令/文件 | 优先级 | 估时 |
|---|---|---|---|---|
| 项目初始化 | 前端工程 + `src-tauri/` 基础目录 | `pnpm create tauri-app`（示例）/ `src-tauri/tauri.conf.json` | 高 | 0.5 天 |
| 建立目录骨架 | `features/`、`commands/`、`db/`、`services/` 空骨架 | 目录创建与占位文件 | 高 | 0.5 天 |
| 配置官方插件 | `dialog/fs/log/stronghold` 插件接入 | `pnpm tauri add log`、`pnpm tauri add dialog`、`pnpm tauri add fs`、`pnpm tauri add stronghold`citeturn35view0turn12view3turn37view0 | 高 | 0.5 天 |
| 配置能力文件 | `capabilities/default.json` 生效 | `src-tauri/capabilities/default.json` | 高 | 0.5 天 |
| 建立数据库与迁移 | `schema_migrations` + 初始 SQL + 启动迁移 | `migrations/*.sql`、`migrations.rs` | 高 | 1 天 |
| 认证模块 | 登录/登出/会话恢复/改密 | `commands/auth.rs`、`services/auth.rs` | 高 | 1.5 天 |
| 数据记录模块 | 列表、详情、创建、编辑、软删除 | `commands/records.rs`、`repositories/records.rs` | 高 | 2 天 |
| 查询与筛选 | 分页、排序、筛选器、搜索栏 | `features/records/pages/*` | 高 | 1 天 |
| 导入导出模块 | 选择文件、解析、回执、导出 | `commands/import_export.rs` | 中 | 2 天 |
| 设置模块 | 应用设置、用户偏好、主题 | `commands/settings.rs`、设置页 | 中 | 1 天 |
| 本地同步模块 | `sync_outbox`、同步按钮、冲突提示 | `commands/sync.rs` | 中 | 1.5 天 |
| 日志与审计 | 文件日志、审计日志、错误提示 | `log` 配置、`audit_logs` | 中 | 1 天 |
| 自动化测试 | Rust/Vitest/E2E 样例跑通 | `cargo test`、`pnpm test`、WebDriver | 高 | 2 天 |
| 打包与发布 | GitHub Actions、多平台产物 | `.github/workflows/release.yml` | 高 | 1.5 天 |

### 建议的逐步交付顺序

最稳妥的顺序不是先堆页面，而是先把**基础骨架 → 数据库 → 认证 → CRUD → 导入导出 → 设置与同步 → 测试与打包**跑通。原因在于：Tauri 的命令边界、能力文件、数据库迁移、插件授权一旦早期定型，后续让大模型持续生成代码时，漂移会显著变小。Tauri 官方对命令、事件、插件权限和测试/分发工作流都给出了稳定文档，这种“先接口契约、后页面堆叠”的实施方式更贴近其工程模型。citeturn32view0turn35view1turn14view0turn14view3

### `lib.rs` 启动模板

```rust
// src-tauri/src/lib.rs
mod commands;
mod db;
mod errors;
mod state;

use tauri_plugin_log::{Target, TargetKind};

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    let app_state = state::AppState::new().expect("failed to init app state");

    tauri::Builder::default()
        .manage(app_state)
        .plugin(
            tauri_plugin_log::Builder::new()
                .target(Target::new(TargetKind::Stdout))
                .target(Target::new(TargetKind::Webview))
                .target(Target::new(TargetKind::LogDir { file_name: Some("app".into()) }))
                .build(),
        )
        .plugin(tauri_plugin_dialog::init())
        .plugin(tauri_plugin_fs::init())
        .setup(|app| {
            crate::state::init_stronghold(app)?;
            crate::state::run_db_migrations(app)?;
            Ok(())
        })
        .invoke_handler(tauri::generate_handler![
            commands::auth::login,
            commands::auth::logout,
            commands::records::create_record,
            commands::records::list_records,
            commands::settings::save_user_settings,
            commands::sync::run_local_sync,
        ])
        .run(tauri::generate_context!())
        .expect("error while running app");
}
```

Tauri 的日志插件既可以把日志转发到终端，也能输出到 WebView 控制台，还能持久化到平台推荐日志目录；而且插件命令默认受能力系统控制。上面的配置正是把这三类目标一起启用。citeturn35view0turn35view1turn35view2

### 测试用例示例

Rust 官方文档把测试分为 **单元测试** 与 **集成测试** 两大类：单元测试通常位于 `src` 中，测试局部模块；集成测试位于顶层 `tests/` 目录，像外部调用者一样只通过公共接口测试。Tauri 官方还补充了 mock runtime 单元/集成测试与基于 WebDriver 的端到端测试。citeturn20view0turn14view0

```rust
// src-tauri/src/db/repositories/records.rs
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn create_record_should_fail_when_title_is_empty() {
        // arrange / act / assert
        // 使用临时数据库连接，断言 Validation 错误
    }
}
```

```rust
// src-tauri/tests/migrations_test.rs
#[test]
fn all_migrations_should_apply_on_empty_db() {
    // 1. 创建临时 SQLite 文件
    // 2. 运行 run_migrations()
    // 3. 断言 schema_migrations 版本正确
    // 4. 执行 PRAGMA foreign_key_check / quick_check
}
```

Vitest 官方说明它是“由 Vite 驱动的下一代测试框架”，非常适合前端单元/组件测试；它默认识别 `.test.` 与 `.spec.` 文件名。citeturn21view0

```ts
// src/features/records/api.test.ts
import { describe, expect, it, vi } from 'vitest';
import * as tauriCore from '@tauri-apps/api/core';
import { createRecord } from './api';

describe('createRecord', () => {
  it('should invoke tauri command with camelCase payload', async () => {
    const spy = vi.spyOn(tauriCore, 'invoke').mockResolvedValue({
      id: '01HX...',
      ownerUserId: 'u_1',
      title: 'hello',
      category: 'note',
      content: 'world',
      status: 'draft',
      createdAt: '2026-06-21T00:00:00Z',
      updatedAt: '2026-06-21T00:00:00Z',
    });

    await createRecord({
      title: 'hello',
      category: 'note',
      content: 'world',
      tags: [],
    });

    expect(spy).toHaveBeenCalledWith('create_record', {
      input: {
        title: 'hello',
        category: 'note',
        content: 'world',
        tags: [],
      },
    });
  });
});
```

对于真正的桌面端到端测试，优先建议 **Tauri WebDriver**。官方说明：Tauri 支持使用 mock runtime 做单元/集成测试，也支持基于 WebDriver 协议的 E2E；但 macOS 不提供桌面 WebDriver 客户端，因此桌面 E2E 在 Windows/Linux 更直接。citeturn14view0

## 质量保障、发布与常见问题

### 错误处理与日志

Rust 官方《The Rust Programming Language》一书强调：可恢复错误应该用 `Result` 建模，错误可以向上层传播；`anyhow` 文档也明确建议在应用代码中通过 `Context` 增加排障上下文；`thiserror` 提供 `derive(Error)`，适合定义结构化业务错误。对本项目而言，最佳实践是：**仓储层返回原始数据库/IO 错误，服务层加业务语义，命令层最终序列化为前端可消费的错误对象**。citeturn17view0turn18view4turn18view5turn32view1turn32view2

日志方面，Tauri 官方日志插件支持写终端、WebView 控制台和文件目录。建议生产环境至少开两个目标：  
- `LogDir` 文件日志，便于回溯用户现场；  
- `Webview` 控制台日志，便于开发调试。  
同时把前端 `console` 统一转接到日志插件，做到一套日志链路。citeturn35view1turn35view2

### 备份与数据迁移

SQLite FAQ 明确指出：删除大量数据后，数据库文件**不会自动缩小**；如果要缩小文件，需要 `VACUUM`。同时，`integrity_check` 与 `quick_check` 可以用于完整性检查，`foreign_key_check` 用于发现外键错误。citeturn28view2turn11view4

因此建议建立三类维护操作：

| 操作 | 触发时机 | 建议实现 |
|---|---|---|
| 快照备份 | 退出前、手动点击、升级前 | 复制数据库文件到备份目录，并记录元数据 |
| 迁移前备份 | 每次 schema 升级前 | 自动生成带时间戳备份 |
| 完整性检查 | 启动后空闲、设置页手动触发 | 运行 `PRAGMA quick_check;` 与 `PRAGMA foreign_key_check;` |

如果你启用了 `WAL` 模式，备份流程需要把 checkpoint/文件复制策略设计清楚；不要只凭“复制主库文件”想当然。SQLite 官方文档说明 `WAL` 文件会在检查点后复用，而不是每次提交后自动被截断。citeturn11view4

### 自动化测试与 CI/CD

GitHub Actions 官方支持 matrix 策略；Tauri 官方的 GitHub 发布流水线与 WebDriver CI 示例都显示：多平台构建和多平台测试最适合用 matrix 组织。`tauri-action` 官方 README 也明确说明它可以把 Tauri 应用构建为 macOS、Linux、Windows 原生二进制，并可选上传到 GitHub Release。citeturn22view0turn22view1turn14view3turn38view0

下面给一份**适合本项目的 GitHub Actions 示例**：先跑 Rust + 前端测试，再构建多平台发布。

```yaml
name: release

on:
  workflow_dispatch:
  push:
    tags:
      - "v*"

jobs:
  test:
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4

      - name: Install Linux deps
        run: |
          sudo apt-get update
          sudo apt-get install -y libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: pnpm

      - name: Setup pnpm
        run: corepack enable

      - name: Install frontend deps
        run: pnpm install --frozen-lockfile

      - name: Setup Rust
        uses: dtolnay/rust-toolchain@stable

      - name: Rust cache
        uses: swatinem/rust-cache@v2
        with:
          workspaces: src-tauri

      - name: Rust tests
        run: cargo test --manifest-path src-tauri/Cargo.toml

      - name: Frontend tests
        run: pnpm test --run

  publish:
    needs: test
    permissions:
      contents: write
    strategy:
      fail-fast: false
      matrix:
        include:
          - platform: macos-latest
            args: --target aarch64-apple-darwin
          - platform: macos-latest
            args: --target x86_64-apple-darwin
          - platform: ubuntu-22.04
            args: ""
          - platform: windows-latest
            args: ""
    runs-on: ${{ matrix.platform }}

    steps:
      - uses: actions/checkout@v4

      - name: Install Linux deps
        if: matrix.platform == 'ubuntu-22.04'
        run: |
          sudo apt-get update
          sudo apt-get install -y libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: pnpm

      - name: Setup pnpm
        run: corepack enable

      - name: Install frontend deps
        run: pnpm install --frozen-lockfile

      - name: Setup Rust
        uses: dtolnay/rust-toolchain@stable
        with:
          targets: ${{ matrix.platform == 'macos-latest' && 'aarch64-apple-darwin,x86_64-apple-darwin' || '' }}

      - name: Rust cache
        uses: swatinem/rust-cache@v2
        with:
          workspaces: src-tauri

      - name: Build and release
        uses: tauri-apps/tauri-action@v0
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tagName: ${{ github.ref_name }}
          releaseName: "Desktop App ${{ github.ref_name }}"
          releaseDraft: false
          prerelease: false
          args: ${{ matrix.args }}
```

### 性能与安全建议

Tauri 官方明确说明：**重活应优先放异步命令**，否则同步命令会在主线程执行导致 UI 卡顿；事件不适合大消息与高吞吐；流式数据用 channel。SQLite 官方则说明 `WAL` 提供更好的并发性，但检查点策略会影响读写平衡。结合两边文档，性能优化的优先顺序建议如下：citeturn32view2turn32view4turn31view3turn11view2

| 维度 | 建议 |
|---|---|
| 命令执行 | 导入、导出、批量同步、复杂搜索放异步/后台任务 |
| 查询设计 | 只回传列表页需要的字段；大结果集分页 |
| 数据传递 | 大附件和大导出不要走普通 JSON 返回 |
| 数据库 | 热路径字段建索引；写多读多场景启用 WAL |
| 同步 | 先本地写库，再异步处理 outbox，避免 UI 阻塞 |

安全方面，最关键的不是“再加多少库”，而是**缩小能力面**。Tauri 官方能力系统、文件系统 scope、Stronghold 密钥保管和日志插件权限模型，都在提醒同一件事：桌面应用的前端不是天然可信边界。citeturn8view3turn13view3turn37view0turn35view1

建议落地如下：

| 类别 | 建议 |
|---|---|
| 本地密钥 | 不放 SQLite 明文；放 Stronghold |
| 文件权限 | 只授权 `AppData/AppLocalData` 与导入导出目录 |
| 命令边界 | 前端只调领域命令，不给任意 SQL |
| 依赖审计 | Rust 侧跑 `cargo audit`；Node 侧跑 `npm audit` 或 `pnpm audit` |
| 审计日志 | 登录、删除、导入、导出、同步失败全部记录 |

`cargo-audit` 官方说明它会审计 RustSec 公告库中的漏洞；npm 官方 `npm audit` 文档说明它会向 registry 提交依赖描述并返回已知漏洞报告。citeturn29view0turn29view1turn30view0

### 跨平台打包建议

Tauri 官方分发文档已经把三大桌面平台的核心差异说得很清楚：

- **Windows**：可产出 `.msi` 或 `-setup.exe`；`.msi` 只能在 Windows 机器上构建，跨平台更常见的是 NSIS；安装器默认会处理 WebView2 缺失问题。citeturn23view0turn39view0turn39view2
- **macOS**：标准产物是 `.app`，对外分发常用 `.dmg`；DMG 的默认安装体验就是“把应用拖到 Applications 文件夹”。citeturn25view2turn25view3
- **Linux**：常见产物是 `.deb`、`.rpm`、`.AppImage`；Tauri 官方特别提醒 glibc 与 WebKitGTK 版本兼容性，因此应该在你希望支持的**最老基线系统**上构建，例如 Ubuntu 22.04 / Debian 12。citeturn24view2turn24view3turn24view4

### 常见问题与解决方案清单

| 问题 | 常见原因 | 解决方案 |
|---|---|---|
| 登录成功但下次启动丢会话 | 只保留了前端内存状态 | 把会话摘要存 SQLite/Store，敏感令牌哈希化 |
| 外键约束不生效 | 忘记 `PRAGMA foreign_keys=ON` | 每次连接初始化都执行该 PRAGMAciteturn28view2 |
| 删除很多数据后文件不变小 | SQLite 复用空闲页，不自动缩小文件 | 做维护时执行 `VACUUM`，并在设置页提供“整理数据库”按钮citeturn28view2 |
| 导入大文件卡 UI | 用同步命令 + 大 JSON 返回 | 改异步命令，进度走 `event/channel`citeturn32view2turn31view3 |
| Windows 用户安装失败 | WebView2 不存在或版本不足 | 配置合适的 `webviewInstallMode`；必要时设置 `minimumWebview2Version`citeturn39view2turn39view3 |
| macOS 打包后缺少权限弹窗说明 | 未配置 `Info.plist` / entitlements | 在 `src-tauri/Info.plist` 和 `Entitlements.plist` 中显式声明citeturn25view2 |
| Linux 包在旧机器上跑不起来 | 构建基础系统太新，glibc 要求过高 | 在 Ubuntu 22.04 / Debian 12 基线构建citeturn24view2turn24view3turn24view4 |
| GUI 应用里调用系统命令找不到 PATH | macOS / Linux GUI 默认不继承 shell dotfiles | 避免依赖 shell PATH，必要时显式配置或修复路径环境citeturn24view3turn25view2 |
| 插件 API 在前端不可用 | capabilities 未授权 | 检查 `capabilities/default.json` 是否声明对应权限citeturn35view1turn37view0 |

### 开放问题与限制

这份方案已经足够让大模型按模块逐步生成代码，但仍有几项**确实未指定**，会影响最终落地细节：

| 项 | 当前处理 | 后续影响 |
|---|---|---|
| 实际领域模型是否就是你上传 PRD 对应项目 | 先按通用核心表设计 | 若是，需要把 `records` 进一步拆成专门业务表 |
| 同步是否未来上云 | 当前只做本地 outbox 与导入导出同步 | 会影响 `sync_outbox` 字段、冲突策略与认证模型 |
| 是否需要整库加密 | 当前列为可选增强 | 会影响 SQLite 发行包、构建链与备份恢复 |
| 是否需要多窗口/托盘 | 当前列为可选 | 会影响 capabilities 粒度与事件路由 |
| 是否要求企业签名/商店分发 | 当前未展开 | 会影响 macOS notarization、Windows 签名与 CI 密钥管理 |

如果你后续直接让大模型开始写代码，最合理的起点不是页面，而是这四个交付物：  
**`src-tauri/src/lib.rs`、`migrations/0001_init.sql`、`commands/auth.rs`、`commands/records.rs`**。把这四个文件先做实，后面的设置、导入导出、同步、测试和发布几乎都能沿着同一架构自然长出来。