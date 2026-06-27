# Memos Code Wiki

## 目录

1. [项目概述](#项目概述)
2. [整体架构](#整体架构)
3. [后端架构详解](#后端架构详解)
4. [前端架构详解](#前端架构详解)
5. [数据库与存储层](#数据库与存储层)
6. [API 协议与代码生成](#api-协议与代码生成)
7. [认证与安全机制](#认证与安全机制)
8. [核心模块详解](#核心模块详解)
9. [项目运行与开发](#项目运行与开发)
10. [依赖关系](#依赖关系)

---

## 项目概述

**Memos** 是一个开源、轻量级的自托管笔记应用。用户可以轻松捕捉和分享想法，支持 Markdown 编辑、标签、附件、搜索等功能。

### 技术栈

| 层级 | 技术 |
|------|------|
| 后端 | Go 1.26.2, Echo v5, Connect RPC, gRPC-Gateway, Protocol Buffers |
| 前端 | React 19, TypeScript 6, Vite 8, Tailwind CSS v4, React Query v5 |
| 数据库 | SQLite, MySQL, PostgreSQL |
| 构建工具 | Buf (Proto), Cobra/Viper (CLI) |

### 项目仓库位置

- 主入口: [cmd/memos/main.go](file:///workspace/cmd/memos/main.go)
- 服务器核心: [server/server.go](file:///workspace/server/server.go)
- 前端入口: [web/src/main.tsx](file:///workspace/web/src/main.tsx)

---

## 整体架构

### 架构图

```
┌─────────────────────────────────────────────────────────────┐
│                        客户端 (Browser)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  React UI    │  │ Connect RPC  │  │ React Query Cache│  │
│  └──────────────┘  └──────┬───────┘  └──────────────────┘  │
└────────────────────────────┼────────────────────────────────┘
                             │ HTTP/HTTPS
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                   Echo HTTP Server (Go)                       │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                    Router Layer                           │ │
│  │  ┌──────────┐ ┌──────────┐ ┌─────────┐ ┌────────────┐ │ │
│  │  │ gRPC-GW  │ │ Connect  │ │ File    │ │ Frontend   │ │ │
│  │  │ /api/v1  │ │ Service  │ │ Server  │ │ SPA        │ │ │
│  │  └────┬─────┘ └────┬─────┘ └────┬────┘ └────────────┘ │ │
│  └───────┼────────────┼────────────┼──────────────────────┘ │
│          └──────┬─────┘            │                         │
│                 ▼                  ▼                         │
│  ┌──────────────────────────┐  ┌──────────────┐             │
│  │    Service Layer          │  │  RSS / MCP   │             │
│  │  (Memo/User/Auth/...)    │  │  Routes      │             │
│  └────────────┬─────────────┘  └──────────────┘             │
│               │                                              │
│               ▼                                              │
│  ┌──────────────────────────┐                               │
│  │      Store Layer          │                               │
│  │  (Cache + Driver Interface)│                               │
│  └────────────┬─────────────┘                               │
│               │                                              │
│               ▼                                              │
│  ┌──────────────────────────┐                               │
│  │   Database Drivers        │                               │
│  │  SQLite / MySQL / PG      │                               │
│  └──────────────────────────┘                               │
└─────────────────────────────────────────────────────────────┘
```

### 核心设计原则

1. **API 优先**: 使用 Protocol Buffers 定义 API，同时支持 gRPC、Connect 和 REST(JSON) 三种访问方式
2. **存储抽象**: 通过 `Driver` 接口支持多种数据库后端
3. **缓存层**: Store 层内置内存缓存，减少数据库查询
4. **前后端分离**: 前端 SPA 通过 Connect RPC 与后端通信
5. **迁移系统**: 版本化的数据库迁移，支持增量升级和全新安装

---

## 后端架构详解

### 项目结构

```
server/
├── server.go              # 服务器主入口，Echo 服务器组装
├── cors.go                # CORS 中间件
├── auth/                  # 认证模块 (JWT, PAT)
│   ├── authenticator.go   # 认证器，统一认证逻辑
│   ├── token.go           # Token 生成与解析
│   ├── context.go         # 认证上下文
│   └── extract.go         # Token 提取工具
├── notification/          # 通知模块 (邮件)
├── router/
│   ├── api/v1/            # API v1 服务实现
│   ├── fileserver/        # 文件服务器 (附件/缩略图)
│   ├── frontend/          # 前端 SPA 静态服务
│   ├── mcp/               # MCP (Model Context Protocol) 服务
│   └── rss/               # RSS 订阅
└── runner/                # 后台任务
    ├── memopayload/       # Memo 内容处理
    └── s3presign/         # S3 预签名 URL 刷新
```

### 核心类/组件

#### 1. Server 结构体
[server/server.go](file:///workspace/server/server.go#L31-L42)

```go
type Server struct {
    Secret  string
    Profile *profile.Profile
    Store   *store.Store

    echoServer *echo.Echo
    httpServer *http.Server
    sseHub     *apiv1.SSEHub

    backgroundRunnerCancels []context.CancelFunc
    backgroundRunnerWG      sync.WaitGroup
}
```

**职责**:
- 组装所有 HTTP 路由和中间件
- 管理后台运行器的生命周期
- 处理优雅关闭
- 维护 SSE (Server-Sent Events) Hub

**关键方法**:
- `NewServer()`: 创建并配置服务器，注册所有路由
- `Start()`: 启动 HTTP 服务器和后台任务
- `Shutdown()`: 优雅关闭服务器

#### 2. APIV1Service
[server/router/api/v1/v1.go](file:///workspace/server/router/api/v1/v1.go#L22-L45)

```go
type APIV1Service struct {
    Secret                  string
    Profile                 *profile.Profile
    Store                   *store.Store
    MarkdownService         markdown.Service
    SSEHub                  *SSEHub
    NotificationEmailSender notification.EmailSender
    // ...
}
```

**职责**:
- 实现所有 v1 API 的业务逻辑
- 组合 gRPC-Gateway 和 Connect RPC 两种协议
- 管理 SSE 实时推送
- 限流图片处理并发

**关键方法**:
- `RegisterGateway()`: 注册 gRPC-Gateway 和 Connect 处理器
- 各业务服务方法 (CreateMemo, ListMemos, etc.)

#### 3. Profile 配置
[internal/profile/profile.go](file:///workspace/internal/profile/profile.go#L15-L37)

```go
type Profile struct {
    Demo        bool
    Addr        string
    Port        int
    UNIXSock    string
    Data        string
    DSN         string
    Driver      string
    Version     string
    Commit      string
    InstanceURL string
}
```

**职责**:
- 服务器运行时配置
- 支持命令行参数和环境变量 (MEMOS_ 前缀)
- 数据目录和数据库连接配置

### 请求处理流程

```
HTTP Request
    │
    ▼
Echo Server
    │
    ├─→ /healthz          (健康检查)
    ├─→ /file/*           (文件服务器)
    ├─→ /api/v1/*         (gRPC-Gateway → REST)
    ├─→ /memos.api.v1.*   (Connect RPC)
    ├─→ /rss/*            (RSS 订阅)
    ├─→ /mcp/*            (MCP 服务)
    └─→ /*                (前端 SPA)
            │
            ▼
    Auth Interceptor
            │
            ▼
    Service Method
            │
            ▼
    Store Layer
            │
            ▼
    Database Driver
```

---

## 前端架构详解

### 项目结构

```
web/src/
├── main.tsx               # 应用入口
├── App.tsx                # 根组件
├── connect.ts             # Connect RPC 客户端 + Auth Interceptor
├── auth-state.ts          # Token 存储与跨标签页同步
├── i18n.ts                # 国际化配置
├── index.css              # 全局样式 (Tailwind v4)
├── components/            # UI 组件
│   ├── ui/                # 基础 UI 组件 (Radix + Tailwind)
│   ├── MemoContent/       # Memo 内容渲染
│   ├── MemoActionMenu/    # Memo 操作菜单
│   ├── Settings/          # 设置页面组件
│   └── ...
├── contexts/              # React Context
│   ├── AuthContext.tsx    # 认证状态
│   ├── InstanceContext.tsx # 实例配置
│   ├── MemoFilterContext.tsx # Memo 过滤
│   └── ViewContext.tsx    # 视图状态
├── hooks/                 # React Query Hooks + 自定义 Hooks
│   ├── useMemoQueries.ts  # Memo 相关查询
│   ├── useUserQueries.ts  # 用户相关查询
│   └── ...
├── pages/                 # 页面组件
├── router/                # 路由配置
├── layouts/               # 布局组件
├── lib/                   # 工具库
├── locales/               # 多语言资源 (50+ 语言)
├── themes/                # CSS 主题
├── types/                 # 类型定义
│   └── proto/             # 生成的 Proto 类型
└── utils/                 # 工具函数
```

### 核心组件

#### 1. Connect RPC 客户端
[web/src/connect.ts](file:///workspace/web/src/connect.ts)

**职责**:
- 创建所有 gRPC 服务客户端
- 实现认证拦截器 (自动附加 Bearer Token)
- Token 自动刷新机制
- 并发刷新去重 (tokenRefreshManager)

**服务客户端**:
- `instanceServiceClient` - 实例服务
- `authServiceClient` - 认证服务
- `userServiceClient` - 用户服务
- `memoServiceClient` - Memo 服务
- `attachmentServiceClient` - 附件服务
- `aiServiceClient` - AI 服务
- `shortcutServiceClient` - 快捷方式服务
- `identityProviderServiceClient` - 身份提供商服务

**Token 刷新机制**:
1. 请求前检查 token 是否即将过期，主动刷新
2. 收到 401 时被动刷新并重试
3. 并发刷新去重，避免重复请求
4. 刷新失败时重定向到登录页

#### 2. AuthContext
[web/src/contexts/AuthContext.tsx](file:///workspace/web/src/contexts/AuthContext.tsx)

**职责**:
- 管理当前用户状态
- 初始化认证状态 (启动时刷新 token)
- 登出功能
- 用户设置和快捷方式管理
- 同步 React Query 缓存

#### 3. 路由系统
[web/src/router/index.tsx](file:///workspace/web/src/router/index.tsx)

**路由守卫**:
- `RequireAuthRoute` - 需要登录
- `RequireGuestRoute` - 需要未登录 (访客)
- `LandingRoute` - 落地页 (根据认证状态跳转)

**主要路由**:
| 路径 | 页面 | 权限 |
|------|------|------|
| `/` | Home | Landing |
| `/auth/signin` | 登录 | Guest |
| `/auth/signup` | 注册 | Guest |
| `/auth/callback` | OAuth 回调 | 公开 |
| `/explore` | 探索 | 公开 |
| `/u/:username` | 用户资料 | 公开 |
| `/memos/:uid` | Memo 详情 | 公开 |
| `/archived` | 归档 | Auth |
| `/shortcuts` | 快捷方式 | Auth |
| `/attachments` | 附件库 | Auth |
| `/inbox` | 收件箱 | Auth |
| `/setting` | 设置 | Auth |

### 状态管理架构

```
┌───────────────────────────────────────────────┐
│                  React Query                   │
│  (Server State - 数据缓存/同步/过期)           │
│  - useMemoQueries                              │
│  - useUserQueries                              │
│  - useInstanceQueries                          │
│  - useAttachmentQueries                        │
└─────────────┬─────────────────────────────────┘
              │
┌─────────────▼─────────────────────────────────┐
│               React Context                    │
│  (UI State - 跨组件共享状态)                   │
│  - AuthContext (当前用户/设置)                 │
│  - InstanceContext (实例配置)                  │
│  - MemoFilterContext (过滤条件)                │
│  - ViewContext (视图模式)                      │
└─────────────┬─────────────────────────────────┘
              │
┌─────────────▼─────────────────────────────────┐
│            Component State                     │
│  (Local State - 组件内部状态)                  │
│  - useState / useReducer                       │
└───────────────────────────────────────────────┘
```

---

## 数据库与存储层

### Store 层架构

```
┌─────────────────────────────────┐
│          Store (Facade)          │
│  - 业务逻辑封装                   │
│  - 缓存管理 (instance/user/...)  │
│  - 迁移编排                       │
└──────────────┬──────────────────┘
               │
┌──────────────▼──────────────────┐
│        Driver Interface          │
│  (store/driver.go)              │
│  - CRUD 接口定义                 │
│  - 所有数据库驱动的契约           │
└──────┬─────────┬─────────┬──────┘
       │         │         │
   ┌───▼──┐  ┌──▼───┐  ┌──▼────┐
   │SQLite│  │MySQL │  │Postgres│
   └──────┘  └──────┘  └───────┘
```

### 核心数据模型

#### 1. Memo (笔记)
[store/memo.go](file:///workspace/store/memo.go#L35-L55)

```go
type Memo struct {
    ID          int32          // 系统生成 ID
    UID         string         // 用户可见 UID
    RowStatus   RowStatus      // 行状态 (Normal/Archived)
    CreatorID   int32          // 创建者 ID
    CreatedTs   int64          // 创建时间戳
    UpdatedTs   int64          // 更新时间戳
    Content     string         // Markdown 内容
    Visibility  Visibility     // 可见性 (Public/Protected/Private)
    Pinned      bool           // 是否置顶
    Payload     *storepb.MemoPayload // 扩展 payload
    ParentUID   *string        // 父 Memo UID (评论)
}
```

#### 2. User (用户)
[store/user.go](file:///workspace/store/user.go)

**字段**: ID, UID, Username, RowStatus, Email, Nickname, AvatarURL, Description, PasswordHash, CreatedTs, UpdatedTs, Role

#### 3. Attachment (附件)
[store/attachment.go](file:///workspace/store/attachment.go)

**字段**: ID, UID, CreatorID, CreatedTs, Filename, Size, Type, StorageType, Reference, Payload

#### 4. 其他模型
- **MemoRelation**: Memo 间关系 (引用/评论)
- **Reaction**: 表情反应
- **MemoShare**: 分享链接
- **Inbox**: 收件箱消息
- **IdentityProvider**: SSO 身份提供商
- **UserIdentity**: 用户身份关联
- **InstanceSetting**: 实例设置
- **UserSetting**: 用户设置

### 数据库驱动

#### SQLite 驱动
[store/db/sqlite/sqlite.go](file:///workspace/store/db/sqlite/sqlite.go)

**特性**:
- 使用 `modernc.org/sqlite` 纯 Go 实现
- WAL 日志模式
- 自定义函数: `UNICODE_LOWER`, `REGEXP`
- 禁用外键约束 (应用层维护)
- 忙超时 10 秒

#### MySQL / PostgreSQL 驱动
- 位置: [store/db/mysql/](file:///workspace/store/db/mysql/), [store/db/postgres/](file:///workspace/store/db/postgres/)
- 各自实现 `Driver` 接口

### 迁移系统

[store/migrator.go](file:///workspace/store/migrator.go)

#### 迁移流程

```
启动
  │
  ▼
preMigrate: 检查 DB 是否已初始化
  │
  ├─ 未初始化 → 应用 LATEST.sql (全新安装)
  │
  └─ 已初始化 → 检查最低升级版本
                  │
                  ▼
             Migrate: 应用增量迁移
                  │
                  ├─ 获取当前 schema 版本
                  ├─ 获取目标 schema 版本
                  ├─ 按版本顺序应用迁移文件
                  └─ 更新 schema 版本
```

#### 迁移文件结构
```
store/migration/
├── sqlite/
│   ├── LATEST.sql          # 完整 schema (新安装)
│   ├── 0.22/
│   │   ├── 00__xxx.sql
│   │   └── 01__yyy.sql
│   └── ...
├── mysql/
│   └── ...
└── postgres/
    └── ...
```

#### 命名规范
- 格式: `{版本号}/{序号}__{描述}.sql`
- 示例: `0.22/00__memo_tags.sql`
- 按字典序排序后依次执行

### 缓存机制

[store/cache/cache.go](file:///workspace/store/cache/cache.go)

**缓存配置**:
- 默认 TTL: 10 分钟
- 清理间隔: 5 分钟
- 最大条目: 1000

**已缓存对象**:
- `instanceSettingCache` - 实例设置
- `userCache` - 用户信息
- `userSettingCache` - 用户设置

---

## API 协议与代码生成

### Proto 文件结构

```
proto/
├── api/v1/                 # 公共 API 定义
│   ├── common.proto        # 通用消息
│   ├── memo_service.proto  # Memo 服务
│   ├── user_service.proto  # 用户服务
│   ├── auth_service.proto  # 认证服务
│   ├── attachment_service.proto
│   ├── ai_service.proto
│   ├── shortcut_service.proto
│   ├── idp_service.proto
│   └── instance_service.proto
├── store/                  # 存储层消息
│   ├── memo.proto
│   ├── user_setting.proto
│   ├── instance_setting.proto
│   └── ...
└── gen/                    # 生成的代码
    ├── api/v1/            # Go 生成代码
    ├── store/             # Store 层生成代码
    └── openapi.yaml       # OpenAPI 规范
```

### 代码生成配置

[proto/buf.gen.yaml](file:///workspace/proto/buf.gen.yaml)

**生成的输出**:

| 插件 | 输出 | 用途 |
|------|------|------|
| protocolbuffers/go | `proto/gen/` | Go Protobuf 消息 |
| grpc/go | `proto/gen/` | Go gRPC 服务 |
| connectrpc/go | `proto/gen/` | Go Connect 服务 |
| grpc-ecosystem/gateway | `proto/gen/` | gRPC-Gateway (REST) |
| google-gnostic-openapi | `proto/gen/openapi.yaml` | OpenAPI 文档 |
| bufbuild/es | `web/src/types/proto/` | TypeScript 类型 + 客户端 |

### API 服务概览

#### MemoService
[proto/api/v1/memo_service.proto](file:///workspace/proto/api/v1/memo_service.proto)

| 方法 | HTTP 方法 | 路径 | 描述 |
|------|-----------|------|------|
| CreateMemo | POST | /api/v1/memos | 创建 Memo |
| ListMemos | GET | /api/v1/memos | 列出 Memo (分页/过滤) |
| GetMemo | GET | /api/v1/memos/{uid} | 获取单个 Memo |
| UpdateMemo | PATCH | /api/v1/memos/{uid} | 更新 Memo |
| DeleteMemo | DELETE | /api/v1/memos/{uid} | 删除 Memo |
| SetMemoAttachments | PATCH | /api/v1/memos/{uid}/attachments | 设置附件 |
| ListMemoAttachments | GET | /api/v1/memos/{uid}/attachments | 列出附件 |
| SetMemoRelations | PATCH | /api/v1/memos/{uid}/relations | 设置关系 |
| CreateMemoComment | POST | /api/v1/memos/{uid}/comments | 创建评论 |
| ListMemoComments | GET | /api/v1/memos/{uid}/comments | 列出评论 |
| UpsertMemoReaction | POST | /api/v1/memos/{uid}/reactions | 添加反应 |

### CEL 过滤引擎

[internal/filter/](file:///workspace/internal/filter/)

**用途**: 支持复杂的 Memo 过滤表达式

**示例过滤表达式**:
```
content.contains("hello") && tags in ["work", "important"]
created_ts > 1704067200
visibility == "PUBLIC"
```

---

## 认证与安全机制

### 认证方式

[server/auth/token.go](file:///workspace/server/auth/token.go)

#### 1. JWT Access Token (访问令牌)
- **有效期**: 15 分钟
- **算法**: HS256
- **验证方式**: 无状态 (签名验证)
- **受众**: `user.access-token`
- **签发者**: `memos`

**Claims**:
```go
type AccessTokenClaims struct {
    Type     string // "access"
    Role     string // 用户角色
    Status   string // 用户状态
    Username string // 用户名
    jwt.RegisteredClaims
}
```

#### 2. JWT Refresh Token (刷新令牌)
- **有效期**: 30 天
- **存储**: HTTP-only Cookie (`memos_refresh`)
- **验证方式**: 数据库校验 (支持撤销)
- **受众**: `user.refresh-token`
- **Token ID**: 用于数据库查找和撤销

#### 3. Personal Access Token (PAT)
- **前缀**: `memos_pat_`
- **存储**: 数据库中存 SHA-256 哈希
- **用途**: 程序化 API 访问
- **特性**: 可设置过期时间，记录最后使用时间

### 认证流程

#### 登录流程
```
用户提交用户名/密码
    │
    ▼
验证密码哈希
    │
    ├─ 失败 → 返回 401
    │
    └─ 成功
        │
        ├─ 生成 Access Token (15min)
        ├─ 生成 Refresh Token (30天, 存入DB)
        ├─ 设置 Refresh Token Cookie
        └─ 返回 Access Token
```

#### API 请求认证
```
HTTP 请求 (带 Authorization: Bearer <token>)
    │
    ▼
Auth Interceptor
    │
    ├─ 是 PAT? → 查数据库验证哈希
    │
    └─ 是 Access Token? → 验证 JWT 签名
            │
            ├─ 有效 → 注入用户上下文
            └─ 无效/过期 → 返回 401
```

#### Token 刷新流程
```
前端检测到 token 即将过期 / 收到 401
    │
    ▼
发送刷新请求 (带 refresh cookie)
    │
    ▼
后端验证 refresh token
    │
    ├─ 有效 → 生成新 access token 返回
    └─ 无效/已撤销 → 返回 401
```

### ACL 配置

[server/router/api/v1/acl_config.go](file:///workspace/server/router/api/v1/acl_config.go)

**公开方法** (无需认证):
- `GetInstanceProfile`
- `GetInstanceStat`
- `ListMemos` (返回范围受可见性限制)
- `GetMemo` (返回范围受可见性限制)
- `AuthService` 相关方法
- 等等...

### CORS 策略

[server/cors.go](file:///workspace/server/cors.go)

- 支持配置允许的源
- 支持凭证 (Credentials)
- 常见的允许方法和头

---

## 核心模块详解

### SSE 实时推送

[server/router/api/v1/sse_hub.go](file:///workspace/server/router/api/v1/sse_hub.go)

**用途**: 实时通知前端 Memo 变更

**架构**:
- `SSEHub`: 中心 Hub，管理所有连接
- 每个客户端一个长连接
- Memo 创建/更新/删除时广播事件

**事件类型**:
- Memo 创建 / 更新 / 删除
- 反应变更
- 收件箱消息

### Markdown 处理

[internal/markdown/](file:///workspace/internal/markdown/)

**组件**:
- **Parser**: 基于 goldmark 的 Markdown 解析
- **Extensions**:
  - Tag 扩展 (`#tag`)
  - Mention 扩展 (`@user`)
- **Renderer**: 自定义渲染器

### AI 集成

[internal/ai/](file:///workspace/internal/ai/)

**能力**:
- **STT (语音转文本)**: OpenAI Whisper
- **AudioLLM**: Gemini (语音直接输入)
- **AI 服务**: 内容生成、总结等

### 文件服务器

[server/router/fileserver/](file:///workspace/server/router/fileserver/)

**特性**:
- 附件文件服务
- 缩略图生成
- Range 请求支持 (视频/音频)
- 访问控制

### 存储后端

[internal/storage/s3/](file:///workspace/internal/storage/s3/)

- 支持 S3 兼容存储
- 预签名 URL (定期刷新)
- 本地文件系统也支持

### MCP 服务

[server/router/mcp/](file:///workspace/server/router/mcp/)

**用途**: Model Context Protocol 支持，让 AI 助手可以通过标准协议访问 Memos 数据

**功能**:
- OpenAPI 转 MCP 工具适配
- 请求验证
- 结果格式化

### 后台任务 Runner

[server/runner/](file:///workspace/server/runner/)

**任务**:
- `s3presign`: 定期刷新 S3 预签名 URL
- `memopayload`: Memo 内容异步处理

---

## 项目运行与开发

### 环境要求

**后端**:
- Go 1.26.2+

**前端**:
- Node 24+
- pnpm 11.0.1

**数据库** (任选其一):
- SQLite (默认，零配置)
- MySQL 5.7+
- PostgreSQL 12+

### 快速开始

#### 1. 后端开发

```bash
# 运行后端开发服务器
go run ./cmd/memos --port 8081

# 运行所有 Go 测试
go test ./...

# Store 层测试 (含数据库驱动)
go test -v ./store/...

# 带竞态检测
go test -v -race ./server/...

# Go lint
golangci-lint run
golangci-lint run --fix
```

#### 2. 前端开发

```bash
# 安装依赖
cd web && pnpm install

# 启动开发服务器 (端口 3001, 代理 API 到 8081)
cd web && pnpm dev

# 类型检查 + lint
cd web && pnpm lint

# 单元测试
cd web && pnpm test

# 生产构建
cd web && pnpm build

# 构建 SPA 到 server 目录
cd web && pnpm release
```

#### 3. Proto 代码生成

```bash
# 安装 buf (如果没有)
# 生成 Go + TypeScript + OpenAPI
cd proto && buf generate

# Lint proto 文件
cd proto && buf lint

# 格式化 proto 文件
cd proto && buf format -w
```

### 配置方式

#### 命令行参数
```bash
memos --port 8081 --data ./data --driver sqlite
```

#### 环境变量 (MEMOS_ 前缀)
```bash
MEMOS_PORT=8081
MEMOS_DATA=./data
MEMOS_DRIVER=sqlite
MEMOS_DSN=memos_prod.db
```

#### 支持的配置项

| 参数 | 环境变量 | 默认值 | 说明 |
|------|----------|--------|------|
| `--port` | `MEMOS_PORT` | 8081 | 服务端口 |
| `--addr` | `MEMOS_ADDR` | "" | 绑定地址 |
| `--data` | `MEMOS_DATA` | "." | 数据目录 |
| `--driver` | `MEMOS_DRIVER` | sqlite | 数据库驱动 |
| `--dsn` | `MEMOS_DSN` | - | 数据库 DSN |
| `--demo` | `MEMOS_DEMO` | false | Demo 模式 |
| `--instance-url` | `MEMOS_INSTANCE_URL` | - | 实例 URL |

### Docker 部署

[scripts/Dockerfile](file:///workspace/scripts/Dockerfile)

```bash
# 使用 docker-compose
docker-compose -f scripts/compose.yaml up -d
```

### 目录约定

| 目录 | 用途 |
|------|------|
| `cmd/memos/` | CLI 入口 |
| `server/` | HTTP 服务器和路由 |
| `store/` | 数据存储层 |
| `internal/` | 内部包 (不对外) |
| `proto/` | Protocol Buffers 定义 |
| `web/` | 前端 SPA |
| `scripts/` | 部署脚本 |
| `docs/` | 设计文档 |

---

## 依赖关系

### 后端主要依赖

| 依赖 | 用途 |
|------|------|
| `github.com/labstack/echo/v5` | HTTP 框架 |
| `connectrpc.com/connect` | Connect RPC |
| `google.golang.org/grpc` | gRPC |
| `github.com/grpc-ecosystem/grpc-gateway/v2` | gRPC → REST 网关 |
| `github.com/golang-jwt/jwt/v5` | JWT 认证 |
| `github.com/pkg/errors` | 错误包装 |
| `github.com/spf13/cobra` | CLI 框架 |
| `github.com/spf13/viper` | 配置管理 |
| `github.com/google/cel-go` | CEL 表达式过滤 |
| `github.com/yuin/goldmark` | Markdown 解析 |
| `modernc.org/sqlite` | SQLite 纯 Go 驱动 |
| `github.com/aws/aws-sdk-go-v2` | S3 存储 |
| `github.com/modelcontextprotocol/go-sdk` | MCP 协议 |

### 前端主要依赖

| 依赖 | 用途 |
|------|------|
| `react` / `react-dom` | UI 框架 v19 |
| `react-router-dom` | 路由 v7 |
| `@tanstack/react-query` | 服务端状态管理 v5 |
| `@connectrpc/connect` / `connect-web` | Connect RPC 客户端 |
| `@radix-ui/react-*` | 无样式 UI 组件库 |
| `tailwindcss` | CSS 框架 v4 |
| `@tiptap/react` | 富文本编辑器 |
| `react-markdown` | Markdown 渲染 |
| `i18next` / `react-i18next` | 国际化 |
| `dayjs` | 日期处理 |
| `lucide-react` | 图标库 |
| `vite` | 构建工具 v8 |
| `typescript` | 类型系统 v6 |
| `vitest` | 测试框架 |
| `@biomejs/biome` | Lint / 格式化 |

---

## 开发规范

### Go 规范

- 错误包装使用 `errors.Wrap(err, "context")`
- 服务错误使用 `status.Errorf(codes.X, "message")`
- 导入分组: 标准库 → 第三方 → 项目内部
- 导出标识符必须有文档注释
- 避免包级可变状态

### 前端规范

- 使用 `@/` 绝对导入
- 2 空格缩进，双引号，分号
- 服务端数据放 React Query hooks
- UI 状态放 contexts 或组件 state
- 使用 Tailwind v4 工具类
- 复用 Radix 组件

### 数据库规范

- Schema 变更必须添加三种数据库的迁移
- 更新对应驱动的 `LATEST.sql`
- 迁移文件保持幂等
- 新安装 SQL 与增量迁移等价

### Proto 规范

- 不要手动编辑生成的文件
- 修改 `.proto` 后运行 `buf generate`
- 字段变更保持向后兼容
- 公开 API 端点添加到 ACL 配置

---

*文档生成时间: 2026-06-27*
*基于 Memos 项目代码库分析*
