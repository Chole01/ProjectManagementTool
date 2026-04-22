# ProjectManage 项目管理工具 — 开发文档

> 版本: v0.1.0-draft
> 更新日期: 2026-04-22

---

## 目录

1. [项目概述](#1-项目概述)
2. [系统架构](#2-系统架构)
3. [技术栈](#3-技术栈)
4. [账户体系与权限系统](#4-账户体系与权限系统)
5. [数据库设计](#5-数据库设计)
6. [API 接口设计](#6-api-接口设计)
7. [文件同步引擎](#7-文件同步引擎)
8. [桌面客户端设计](#8-桌面客户端设计)
9. [Web 管理端设计](#9-web-管理端设计)
10. [安全设计](#10-安全设计)
11. [部署方案](#11-部署方案)
12. [开发规范](#12-开发规范)
13. [实施阶段](#13-实施阶段)

---

## 1. 项目概述

### 1.1 产品定位

一款面向企业的项目管理工具，核心解决两个问题:

- **项目文件协作**: 项目文件在本地和云端同步，支持多人协作编辑，类似 OneDrive + Git 的混合模式。
- **项目信息管理**: 记录项目甲方、金额、进度等业务数据，支持领导查看全局、项目经理维护明细。

### 1.2 核心功能清单

| 模块 | 功能 | 说明 |
|------|------|------|
| 账户体系 | 注册/登录/角色管理 | 支持多角色，RBAC 权限控制 |
| 项目管理 | 项目创建/编辑/归档 | 领导创建项目，分配成员 |
| 成员管理 | 分配/移除项目成员 | 领导和项目经理可操作 |
| 文件同步 | 自动同步 + 手动同步 | OneDrive 式自动 + Git 式手动，可切换 |
| 版本控制 | 快照/历史/回滚 | 每次同步生成快照，支持文件级回滚 |
| 项目元数据 | 甲方/金额/进度/里程碑 | 项目经理编辑，领导查看 |
| 数据看板 | 项目总览/统计报表 | 领导通过 Web 端查看全局数据 |
| 消息通知 | 变更通知/到期提醒 | WebSocket 实时推送 + 站内信 |

### 1.3 用户角色总览

| 角色 | 使用端 | 核心操作 |
|------|--------|---------|
| 超级管理员 | Web 端 | 系统配置，用户管理 |
| 领导 | Web 端 | 查看所有项目，分配成员，查看报表 |
| 项目经理 | Web 端 + 桌面客户端 | 编辑项目信息，管理文件，管理成员 |
| 项目组员 | 桌面客户端为主 | 编辑本地文件，同步到云端 |
| 只读成员 | Web 端 / 桌面客户端 | 查看项目文件和信息 |

---

## 2. 系统架构

### 2.1 整体架构图

```
┌────────────────────────────────────────────────────────────────┐
│                          客户端层                                │
│                                                                │
│  ┌────────────────────┐          ┌───────────────────────────┐ │
│  │    Web 管理端        │          │    桌面客户端 (Electron)    │ │
│  │    (Vue 3 SPA)      │          │                           │ │
│  │                     │          │  ┌──────────┐             │ │
│  │  领导: 项目总览/分配  │          │  │ 文件监控   │ FSWatcher  │ │
│  │  经理: 信息编辑/文件  │          │  │ (守护进程) │             │ │
│  │  组员: 文件在线浏览   │          │  └─────┬────┘             │ │
│  │                     │          │        ▼                  │ │
│  │                     │          │  ┌──────────┐             │ │
│  │                     │          │  │ 同步引擎   │             │ │
│  │                     │          │  │ 自动/手动  │             │ │
│  │                     │          │  └─────┬────┘             │ │
│  │                     │          │        │                  │ │
│  │                     │          │  系统托盘 [☁] 状态常驻      │ │
│  └────────┬───────────┘          └────────┬──────────────────┘ │
└───────────┼────────────────────────────────┼───────────────────┘
            │         HTTPS                  │  HTTPS + WebSocket
            ▼                                ▼
┌────────────────────────────────────────────────────────────────┐
│                        API 网关层                                │
│                  Nginx (反向代理/负载均衡/TLS)                     │
└────────────────────────────┬───────────────────────────────────┘
                             │
┌────────────────────────────▼───────────────────────────────────┐
│                        服务层 (Java)                             │
│                                                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │ 认证服务  │  │ 项目管理  │  │ 同步服务  │  │ 通知服务       │  │
│  │          │  │ 服务     │  │          │  │ (WebSocket)   │  │
│  │ 登录注册  │  │ CRUD     │  │ 文件上传  │  │ 实时变更推送   │  │
│  │ JWT签发  │  │ 成员管理  │  │ 版本快照  │  │ 到期提醒      │  │
│  │ 权限校验  │  │ 元数据   │  │ 冲突检测  │  │               │  │
│  └──────────┘  └──────────┘  └──────────┘  └───────────────┘  │
└────────────────────────────┬───────────────────────────────────┘
                             │
┌────────────────────────────▼───────────────────────────────────┐
│                         数据层                                   │
│                                                                │
│  ┌────────────┐  ┌────────────────┐  ┌──────────────────────┐  │
│  │ PostgreSQL  │  │ NAS 文件存储    │  │ Redis                │  │
│  │ 用户/项目   │  │ 按哈希去重      │  │ 会话缓存              │  │
│  │ 成员/快照   │  │ 分块读写        │  │ 文件锁               │  │
│  │ 活动日志   │  │                 │  │ WebSocket 连接管理    │  │
│  └────────────┘  └────────────────┘  └──────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

### 2.2 模块职责划分

| 模块 | 职责 | 进程形态 |
|------|------|---------|
| Web 管理端 | 项目信息管理、成员分配、数据看板 | 浏览器 SPA |
| 桌面客户端 | 文件自动/手动同步、本地文件管理 | Electron 应用 (常驻后台) |
| API 网关 | TLS 终结、路由转发、限流 | Nginx 进程 |
| 认证服务 | 用户认证、JWT 签发与校验、RBAC | Java 服务 (与主服务同进程) |
| 项目管理服务 | 项目 CRUD、成员管理、元数据管理 | Java 服务 (与主服务同进程) |
| 同步服务 | 文件上传下载、快照生成、冲突检测 | Java 服务 (与主服务同进程) |
| 通知服务 | WebSocket 长连接、实时变更推送 | Java 服务 (与主服务同进程) |
| PostgreSQL | 结构化数据持久化 | 独立进程 |
| NAS 文件存储 | 文件内容存储 | NFS/SMB 挂载 / 本地磁盘 |
| Redis | 缓存、分布式锁、会话管理 | 独立进程 |

> 初期所有 Java 服务合并为单体应用 (monolith)，通过模块(module)或包(package)隔离，后期按需拆分微服务。

### 2.3 扩展性架构设计

系统预留以下扩展机制，确保后续新增功能时无需修改核心代码：

#### 事件驱动 (Spring Event)

核心业务操作完成后发布事件，新功能通过订阅事件实现零侵入扩展：

```
ProjectCreatedEvent      → 项目创建后（可用于自动发邮件、初始化目录）
MemberAddedEvent         → 成员添加后（可用于发送邀请通知）
MemberRemovedEvent       → 成员移除后（可用于清理权限缓存）
FileSyncedEvent          → 文件同步后（可用于触发备份、病毒扫描）
MilestoneCompletedEvent  → 里程碑完成后（可用于发送进度报告）
```

#### 插件化模块目录

```
server/src/main/java/com/pm/server/
├── core/                  ← 核心稳定功能（认证、项目、成员、权限）
│   ├── auth/
│   ├── project/
│   └── user/
└── plugin/                ← 后续新功能模块，独立包结构
    ├── report/            ← 例如：自定义报表模块
    ├── workflow/          ← 例如：审批流模块
    ├── notify/            ← 例如：企业微信/钉钉通知模块
    └── export/            ← 例如：高级数据导出模块
```

新模块只需在 `plugin/` 下创建独立包，使用 `@Component` 或 `@Configuration` 即可被 Spring 自动扫描加载。

#### 前端动态菜单

路由和菜单不再硬编码，改为登录后从后端获取：

```
GET /api/v1/auth/menus
响应: [
    { "path": "/dashboard", "name": "数据看板", "icon": "TrendCharts", "roles": ["super_admin", "leader"] },
    { "path": "/projects", "name": "项目管理", "icon": "Folder" },
    { "path": "/admin/field-templates", "name": "字段配置", "icon": "Setting", "roles": ["super_admin"] }
    // 后续新增模块的菜单，后端直接配置即可
]
```

新增功能模块时，前端无需修改路由文件，后端增加菜单配置后前端自动渲染。

#### API 版本控制

当前所有接口以 `/api/v1/` 为前缀。后续出现破坏性变更时，通过 `/api/v2/` 发布新版本，老客户端保持兼容。

#### 多租户预留（可选）

`users` 和 `projects` 表预留 `tenant_id` 字段，阶段一默认写死为 1，后期如需多组织隔离，只需启用该字段并补充数据范围过滤。

---

## 3. 技术栈

### 3.1 技术选型

| 层级 | 选型 | 版本要求 | 选型理由 |
|------|------|---------|---------|
| **后端语言** | Java | >= 17 | 生态成熟，企业级标准，团队熟悉，适合长期维护 |
| **后端框架** | Spring Boot | >= 3.2 | 企业级标准，生态完善，开箱即用 |
| **数据库** | PostgreSQL | >= 15 | 支持 JSONB、全文检索，数据完整性好 |
| **文件存储** | NAS (NFS/SMB) | — | 企业内网文件服务器，通过挂载直接读写；支持大文件分块 |
| **缓存** | Redis | >= 7.0 | 会话管理、分布式锁、消息发布订阅 |
| **前端框架** | Vue 3 + TypeScript | >= 3.4 | 组合式 API，类型安全，国内生态好 |
| **UI 组件库** | Element Plus | >= 2.6 | 与 Vue 3 配套，企业后台组件齐全 |
| **桌面客户端** | Electron + Vue 3 | >= 28 | 跨平台，可复用 Vue 组件 |
| **ORM** | MyBatis-Plus | >= 3.5 | 国内主流，代码生成器强大，学习成本低 |
| **API 文档** | SpringDoc OpenAPI | — | 从注解自动生成 API 文档 |
| **容器化** | Docker + Docker Compose | — | 标准化开发与部署环境 |

### 3.2 项目目录结构

```
ProjectManage/
├── server/                          # 后端 Java 服务 (Spring Boot)
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/pm/server/
│   │   │   │   ├── ProjectManageApplication.java   # 入口
│   │   │   │   ├── config/                         # 配置类 (JWT、CORS、NAS)
│   │   │   │   ├── controller/                     # HTTP 控制器
│   │   │   │   │   ├── AuthController.java
│   │   │   │   │   ├── UserController.java
│   │   │   │   │   ├── ProjectController.java
│   │   │   │   │   ├── MemberController.java
│   │   │   │   │   ├── SyncController.java
│   │   │   │   │   └── NotificationController.java
│   │   │   │   ├── service/                        # 业务逻辑
│   │   │   │   ├── mapper/                         # MyBatis-Plus Mapper
│   │   │   │   ├── entity/                         # 数据模型 (MyBatis-Plus)
│   │   │   │   ├── dto/                            # 数据传输对象
│   │   │   │   ├── vo/                             # 视图对象
│   │   │   │   ├── common/                         # 公共工具 (统一响应、异常处理)
│   │   │   │   ├── websocket/                      # WebSocket 管理
│   │   │   │   └── plugin/                         # 插件化扩展模块预留
│   │   │   │       ├── report/                     # 例如：自定义报表
│   │   │   │       ├── workflow/                   # 例如：审批流
│   │   │   │       └── notify/                     # 例如：第三方通知
│   │   │   └── resources/
│   │   │       ├── application.yml                 # 配置文件
│   │   │       └── mapper/                         # XML 映射文件
│   │   └── test/                                   # 单元测试
│   ├── pom.xml (或 build.gradle)                   # 依赖管理
│   └── Dockerfile
│
├── web/                             # Web 管理端 (Vue 3)
│   ├── src/
│   │   ├── api/                     # API 请求封装
│   │   ├── views/
│   │   │   ├── auth/                # 登录页
│   │   │   ├── dashboard/           # 总览面板
│   │   │   ├── project/             # 项目列表/详情
│   │   │   ├── member/              # 成员管理
│   │   │   └── admin/               # 系统管理
│   │   ├── components/              # 公共组件
│   │   ├── stores/                  # Pinia 状态管理
│   │   ├── router/                  # 路由 (含权限守卫)
│   │   └── utils/
│   ├── package.json
│   └── vite.config.ts
│
├── desktop/                         # 桌面客户端 (Electron + Vue 3)
│   ├── src/
│   │   ├── main/                    # Electron 主进程
│   │   │   ├── index.ts             # 入口
│   │   │   ├── tray.ts              # 系统托盘
│   │   │   ├── watcher.ts           # 文件监控 (FSWatcher)
│   │   │   ├── sync-engine.ts       # 同步引擎
│   │   │   ├── sync-queue.ts        # 同步队列
│   │   │   └── ipc.ts               # 主进程 ⇄ 渲染进程通信
│   │   └── renderer/                # Electron 渲染进程 (Vue)
│   │       ├── views/
│   │       └── components/
│   ├── package.json
│   └── electron-builder.yml
│
├── cli/                             # CLI 命令行工具 (Java + Picocli)
│   ├── src/main/java/com/pm/cli/
│   │   ├── CliApplication.java
│   │   ├── command/
│   │   │   ├── LoginCommand.java
│   │   │   ├── CloneCommand.java
│   │   │   ├── PullCommand.java
│   │   │   ├── PushCommand.java
│   │   │   ├── StatusCommand.java
│   │   │   └── LogCommand.java
│   │   └── service/                  # CLI 业务逻辑
│   ├── pom.xml
│   └── Dockerfile
│
├── docker-compose.yml               # 本地开发环境
├── docker-compose.prod.yml          # 生产部署
├── Makefile                         # 常用命令
└── DEVELOPMENT.md                   # 本文档
```

---

## 4. 账户体系与权限系统

### 4.1 认证方案

采用 **JWT (JSON Web Token)** 双 token 机制:

```
登录流程:
  客户端 POST /api/auth/login { username, password }
       │
       ▼
  服务端校验密码 (bcrypt 比对)
       │
       ▼
  签发两个 token:
  ┌─────────────────────────────────────────────────┐
  │ access_token                                    │
  │   有效期: 30 分钟                                │
  │   载荷: { user_id, username, global_role, exp }  │
  │   用途: 请求 API 时放在 Authorization header     │
  └─────────────────────────────────────────────────┘
  ┌─────────────────────────────────────────────────┐
  │ refresh_token                                   │
  │   有效期: 7 天                                   │
  │   载荷: { user_id, token_version, exp }          │
  │   用途: access_token 过期后用于换取新 token        │
  │   存储: 仅存于 HttpOnly Cookie (Web)             │
  │         或本地加密存储 (桌面客户端)                │
  └─────────────────────────────────────────────────┘

Token 刷新流程:
  access_token 过期 → 客户端自动用 refresh_token 请求 /api/auth/refresh
  → 服务端校验 refresh_token → 签发新的 access_token
  → 如果 refresh_token 也过期 → 要求重新登录
```

### 4.2 RBAC 权限模型

```
权限检查分为两层:

  第一层: 全局角色 (global_role)
    用户表中的 role 字段
    决定系统级操作权限 (如: 能否创建项目、能否管理用户)

  第二层: 项目角色 (project_role)
    project_members 表中的 role 字段
    决定该用户在具体项目中的操作权限

  请求到达时的鉴权流程:
    ① JWT 中间件校验 access_token → 解出 user_id, global_role
    ② 路由中间件检查 global_role 是否满足该接口的全局权限要求
    ③ 如果是项目相关接口 → 查 project_members 表，检查 project_role
    ④ 全部通过 → 放行请求
```

### 4.3 权限矩阵

以下表格定义每个角色对每个操作的权限:

```
操作                    超管    领导    项目经理      组员    只读
──────────────────────────────────────────────────────────────
系统设置                 ✓       ✗       ✗           ✗       ✗
用户管理(增删改)          ✓       ✗       ✗           ✗       ✗
创建项目                 ✓       ✓       ✗           ✗       ✗
删除/归档项目             ✓       ✓       ✗           ✗       ✗
查看所有项目列表          ✓       ✓       ✗           ✗       ✗
查看所属项目             ✓       ✓       ✓           ✓       ✓
修改项目元数据            ✓       ✓       ✓(本项目)    ✗       ✗
分配/移除项目成员         ✓       ✓       ✓(本项目)    ✗       ✗
上传/修改/删除文件        ✓       ✓       ✓(本项目)    ✓(本项目) ✗
下载/查看文件             ✓       ✓       ✓           ✓       ✓
查看版本历史             ✓       ✓       ✓           ✓       ✓
回滚文件版本             ✓       ✓       ✓(本项目)    ✗       ✗
锁定/解锁文件            ✓       ✓       ✓(本项目)    ✓(自己锁) ✗
```

> 备注: "(本项目)" 表示仅在该用户所属的项目中有此权限。

---

## 5. 数据库设计

### 5.1 ER 关系图

```
users ──1:N──▶ project_members ◀──N:1── projects
                                          │
                                          ├──1:1──▶ project_details
                                          ├──1:N──▶ project_milestones
                                          ├──1:N──▶ project_activities
                                          ├──1:N──▶ snapshots
                                          └──1:N──▶ file_locks
                                                      │
snapshots ──1:N──▶ snapshot_files ──N:1──▶ blobs      │
                                                      │
users ─────────────────────────────────────────────────┘
```

### 5.2 表结构定义

#### users — 用户表

```sql
CREATE TABLE users (
    id            BIGSERIAL PRIMARY KEY,
    username      VARCHAR(64)  NOT NULL UNIQUE,         -- 登录用户名
    password_hash VARCHAR(255) NOT NULL,                 -- bcrypt 哈希
    real_name     VARCHAR(64)  NOT NULL,                 -- 真实姓名
    email         VARCHAR(128) DEFAULT '',               -- 邮箱
    phone         VARCHAR(20)  DEFAULT '',               -- 手机号
    avatar_url    VARCHAR(512) DEFAULT '',               -- 头像地址
    global_role   VARCHAR(20)  NOT NULL DEFAULT 'member',-- super_admin / leader / member
    status        VARCHAR(20)  NOT NULL DEFAULT 'active',-- active / disabled
    tenant_id     BIGINT       NOT NULL DEFAULT 1,        -- 多租户预留，阶段一默认写死为 1
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_global_role ON users(global_role);
CREATE INDEX idx_users_status ON users(status);
```

#### projects — 项目表

```sql
CREATE TABLE projects (
    id            BIGSERIAL PRIMARY KEY,
    name          VARCHAR(200) NOT NULL,                 -- 项目名称
    description   TEXT         DEFAULT '',               -- 项目描述
    status        VARCHAR(20)  NOT NULL DEFAULT 'active',-- draft / active / paused / completed / archived
    created_by    BIGINT       NOT NULL REFERENCES users(id),
    tenant_id     BIGINT       NOT NULL DEFAULT 1,        -- 多租户预留，阶段一默认写死为 1
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_projects_status ON projects(status);
CREATE INDEX idx_projects_created_by ON projects(created_by);
CREATE INDEX idx_projects_tenant ON projects(tenant_id);
```

#### project_details — 项目详情 (元数据)

```sql
CREATE TABLE project_details (
    project_id      BIGINT PRIMARY KEY REFERENCES projects(id) ON DELETE CASCADE,
    client_name     VARCHAR(200) DEFAULT '',              -- 甲方名称
    client_contact  VARCHAR(100) DEFAULT '',              -- 甲方联系人
    client_phone    VARCHAR(20)  DEFAULT '',              -- 甲方电话
    client_address  VARCHAR(500) DEFAULT '',              -- 甲方地址
    contract_amount BIGINT       DEFAULT 0,               -- 合同金额 (单位: 分)
    paid_amount     BIGINT       DEFAULT 0,               -- 已付金额 (单位: 分)
    start_date      DATE,                                 -- 项目开始日期
    end_date        DATE,                                 -- 计划结束日期
    actual_end_date DATE,                                 -- 实际结束日期
    progress        SMALLINT     DEFAULT 0 CHECK (progress BETWEEN 0 AND 100), -- 进度 0~100
    priority        VARCHAR(10)  DEFAULT 'medium',        -- low / medium / high / urgent
    tags            JSONB        DEFAULT '[]',            -- 标签数组, 如 ["市政","设计"]
    custom_fields   JSONB        DEFAULT '{}',            -- 自定义扩展字段
    remarks         TEXT         DEFAULT '',              -- 备注
    updated_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_by      BIGINT       REFERENCES users(id)
);
```

#### project_members — 项目成员关系表

```sql
CREATE TABLE project_members (
    id           BIGSERIAL PRIMARY KEY,
    project_id   BIGINT      NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    user_id      BIGINT      NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    project_role VARCHAR(20) NOT NULL DEFAULT 'member',  -- manager / member / readonly
    joined_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    UNIQUE(project_id, user_id)
);

CREATE INDEX idx_pm_project_id ON project_members(project_id);
CREATE INDEX idx_pm_user_id ON project_members(user_id);
```

#### project_milestones — 项目里程碑

```sql
CREATE TABLE project_milestones (
    id           BIGSERIAL PRIMARY KEY,
    project_id   BIGINT       NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    title        VARCHAR(200) NOT NULL,
    description  TEXT         DEFAULT '',
    due_date     DATE,
    status       VARCHAR(20)  NOT NULL DEFAULT 'pending', -- pending / completed
    completed_at TIMESTAMPTZ,
    sort_order   INT          DEFAULT 0,
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_milestones_project ON project_milestones(project_id);
```

#### project_activities — 项目活动日志

```sql
CREATE TABLE project_activities (
    id          BIGSERIAL PRIMARY KEY,
    project_id  BIGINT      NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    user_id     BIGINT      NOT NULL REFERENCES users(id),
    action      VARCHAR(50) NOT NULL,  -- 见下方 action 枚举
    detail      JSONB       DEFAULT '{}',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- action 枚举值:
--   file_push        文件推送
--   file_delete      文件删除
--   file_rollback    文件回滚
--   member_added     添加成员
--   member_removed   移除成员
--   member_role_changed  成员角色变更
--   detail_updated   项目信息更新
--   status_changed   项目状态变更
--   milestone_created   里程碑创建
--   milestone_completed 里程碑完成
--   snapshot_created    快照创建

CREATE INDEX idx_activities_project ON project_activities(project_id, created_at DESC);
CREATE INDEX idx_activities_user ON project_activities(user_id);
```

#### snapshots — 文件快照

```sql
CREATE TABLE snapshots (
    id          BIGSERIAL PRIMARY KEY,
    project_id  BIGINT       NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    parent_id   BIGINT       REFERENCES snapshots(id),   -- 父快照 (版本链)
    author_id   BIGINT       NOT NULL REFERENCES users(id),
    message     VARCHAR(500) DEFAULT '',                  -- 快照说明
    snapshot_type VARCHAR(20) NOT NULL DEFAULT 'manual',  -- manual / auto
    file_count  INT          DEFAULT 0,                   -- 本次快照包含的文件总数
    total_size  BIGINT       DEFAULT 0,                   -- 总大小 (字节)
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_snapshots_project ON snapshots(project_id, created_at DESC);
```

#### snapshot_files — 快照文件清单

```sql
CREATE TABLE snapshot_files (
    id          BIGSERIAL PRIMARY KEY,
    snapshot_id BIGINT       NOT NULL REFERENCES snapshots(id) ON DELETE CASCADE,
    file_path   VARCHAR(1000) NOT NULL,                   -- 相对项目根目录的路径
    blob_hash   VARCHAR(64)  NOT NULL,                    -- 文件内容 SHA-256
    file_size   BIGINT       NOT NULL DEFAULT 0,
    action      VARCHAR(10)  NOT NULL DEFAULT 'keep',     -- added / modified / deleted / keep

    UNIQUE(snapshot_id, file_path)
);

CREATE INDEX idx_sf_snapshot ON snapshot_files(snapshot_id);
CREATE INDEX idx_sf_blob ON snapshot_files(blob_hash);
```

#### blobs — 文件内容对象 (元数据)

```sql
CREATE TABLE blobs (
    hash         VARCHAR(64) PRIMARY KEY,                 -- SHA-256 哈希 (唯一标识)
    storage_path VARCHAR(500) NOT NULL,                   -- NAS 上的绝对路径
    size         BIGINT      NOT NULL,
    mime_type    VARCHAR(100) DEFAULT 'application/octet-stream',
    ref_count    INT          NOT NULL DEFAULT 1,         -- 引用计数 (用于垃圾回收)
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
```

#### file_locks — 文件锁

```sql
CREATE TABLE file_locks (
    id          BIGSERIAL PRIMARY KEY,
    project_id  BIGINT        NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    file_path   VARCHAR(1000) NOT NULL,
    locked_by   BIGINT        NOT NULL REFERENCES users(id),
    locked_at   TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    expires_at  TIMESTAMPTZ,                              -- 锁过期时间 (防死锁)

    UNIQUE(project_id, file_path)
);
```

#### project_field_templates — 项目动态字段模板

```sql
CREATE TABLE project_field_templates (
    id            BIGSERIAL PRIMARY KEY,
    field_key     VARCHAR(64)  NOT NULL,                 -- 字段标识 (英文，如 contract_type)
    field_label   VARCHAR(100) NOT NULL,                 -- 显示名称 (中文，如 "合同类型")
    field_type    VARCHAR(20)  NOT NULL,                 -- text / number / date / select / textarea / money
    field_options JSONB        DEFAULT NULL,             -- 下拉选项 ["设计", "施工", "监理"]
    default_value TEXT         DEFAULT '',               -- 默认值
    is_required   BOOLEAN      NOT NULL DEFAULT FALSE,   -- 是否必填
    sort_order    INT          NOT NULL DEFAULT 0,       -- 显示排序
    is_enabled    BOOLEAN      NOT NULL DEFAULT TRUE,    -- 是否启用
    created_by    BIGINT       NOT NULL REFERENCES users(id),
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),

    UNIQUE(field_key)
);

CREATE INDEX idx_pft_enabled ON project_field_templates(is_enabled);
CREATE INDEX idx_pft_sort ON project_field_templates(sort_order);
```

> 说明: 系统管理员在 Web 端维护字段模板，所有项目的详情页自动渲染这些字段。
> `project_details.custom_fields` 存储实际值: `{ "contract_type": "设计", "region": "城东片区" }`

### 5.3 NAS 文件存储结构

```
NAS 挂载路径 (服务端配置):
  /mnt/pm-storage/

存储路径规则:
  blobs/{hash前2位}/{hash前4位}/{完整hash}

示例:
  /mnt/pm-storage/blobs/a1/a1b2/a1b2c3d4e5f6...   → 某个 docx 文件的内容
  /mnt/pm-storage/blobs/d4/d4e5/d4e5f6a7b8c9...   → 某个 xlsx 文件的内容

说明:
  - 文件内容按 SHA-256 哈希存储，天然去重
  - 两级目录前缀防止单目录下文件过多
  - 不同项目、不同版本的相同文件只存一份
  - 服务端通过 NFS/SMB 挂载 NAS，直接进行文件读写
  - 大文件分块上传时，先写入临时目录，合并后再移入 blobs
```

---

## 6. API 接口设计

### 6.1 通用约定

```
基础路径: /api/v1
认证方式: Authorization: Bearer <access_token>
请求格式: JSON (Content-Type: application/json)
文件上传: multipart/form-data

通用响应格式:
{
    "code": 0,          // 0=成功, 非0=错误码
    "message": "ok",    // 错误时为错误描述
    "data": { ... }     // 业务数据
}

分页参数:
  ?page=1&page_size=20

分页响应:
{
    "code": 0,
    "data": {
        "list": [...],
        "total": 100,
        "page": 1,
        "page_size": 20
    }
}
```

### 6.2 认证模块

```
POST   /api/v1/auth/login
  请求: { "username": "zhangsan", "password": "xxx" }
  响应: { "access_token": "...", "expires_in": 1800, "user": {...} }
  说明: 登录，返回 JWT。refresh_token 通过 Set-Cookie 返回。

POST   /api/v1/auth/refresh
  请求: (自动携带 refresh_token cookie)
  响应: { "access_token": "...", "expires_in": 1800 }
  说明: 刷新 access_token。

POST   /api/v1/auth/logout
  说明: 登出，清除 refresh_token cookie，服务端可选吊销 token。

GET    /api/v1/auth/me
  响应: 当前登录用户信息 (id, username, real_name, global_role, ...)

GET    /api/v1/auth/menus
  响应: 当前用户可见的菜单列表 [{ path, name, icon, roles }]
  说明: 前端据此动态渲染侧边栏菜单。新增功能模块时，后端配置菜单即可，前端无需改代码。
```

### 6.3 用户管理模块 (需要 super_admin 权限)

```
GET    /api/v1/users
  参数: ?keyword=&role=&status=&page=&page_size=
  说明: 用户列表，支持按姓名/角色/状态筛选。

POST   /api/v1/users
  请求: { "username", "password", "real_name", "email", "phone", "global_role" }
  说明: 创建用户。

GET    /api/v1/users/:id
  说明: 获取单个用户详情。

PUT    /api/v1/users/:id
  请求: { "real_name", "email", "phone", "global_role", "status" }
  说明: 更新用户信息。

PUT    /api/v1/users/:id/password
  请求: { "new_password" }
  说明: 重置用户密码 (管理员操作)。

GET    /api/v1/users/search
  参数: ?keyword=张
  说明: 搜索用户 (添加项目成员时的候选列表)。需要 leader 或 super_admin 权限。
```

### 6.4 项目管理模块

```
GET    /api/v1/projects
  参数: ?status=&keyword=&page=&page_size=
  说明: 项目列表。
        - super_admin / leader: 返回所有项目
        - 其他角色: 返回自己参与的项目

POST   /api/v1/projects
  请求: {
      "name": "XX市政工程",
      "description": "...",
      "detail": {
          "client_name": "XX市住建局",
          "contract_amount": 38000000,
          "start_date": "2026-05-01",
          "end_date": "2026-12-31",
          "priority": "high"
      }
  }
  权限: super_admin / leader
  说明: 创建项目，同时创建 project_details 记录。

GET    /api/v1/projects/:id
  响应: 项目基本信息 + 项目详情 + 成员列表 + 最新快照摘要
  权限: 项目成员 / leader / super_admin

PUT    /api/v1/projects/:id
  请求: { "name", "description", "status" }
  权限: super_admin / leader

PUT    /api/v1/projects/:id/detail
  请求: { "client_name", "contract_amount", "progress", "priority", ... }
  权限: super_admin / leader / 本项目 manager
  说明: 更新项目元数据 (甲方、金额、进度等)。

DELETE /api/v1/projects/:id
  权限: super_admin / leader
  说明: 归档项目 (软删除，status 改为 archived)。
```

### 6.5 项目成员模块

```
GET    /api/v1/projects/:id/members
  响应: 成员列表 [{ user_id, username, real_name, project_role, joined_at }, ...]
  权限: 项目成员 / leader / super_admin

POST   /api/v1/projects/:id/members
  请求: { "user_id": 5, "project_role": "member" }
  权限: super_admin / leader / 本项目 manager
  说明: 添加项目成员。添加后:
        - 该用户在 Web 端可看到此项目
        - 该用户的桌面客户端会收到 WebSocket 通知，可同步此项目

PUT    /api/v1/projects/:id/members/:user_id
  请求: { "project_role": "readonly" }
  权限: super_admin / leader / 本项目 manager
  说明: 修改成员在此项目中的角色。

DELETE /api/v1/projects/:id/members/:user_id
  权限: super_admin / leader / 本项目 manager
  说明: 移除成员。移除后:
        - 该用户失去此项目的访问权限
        - 桌面客户端收到通知，停止同步 (本地文件保留但无法再推送)
```

### 6.6 文件同步模块

```
GET    /api/v1/sync/:project_id/snapshot/latest
  响应: 最新快照信息 { snapshot_id, file_count, files: [...], created_at }
  说明: 客户端 pull 时先获取最新快照，与本地基准对比。

GET    /api/v1/sync/:project_id/snapshot/:snapshot_id
  响应: 指定快照的完整文件清单。

GET    /api/v1/sync/:project_id/snapshots
  参数: ?page=&page_size=
  响应: 快照历史列表 (按时间倒序)。

POST   /api/v1/sync/:project_id/push
  请求: {
      "base_snapshot_id": 15,           // 客户端当前基准快照
      "message": "更新了设计方案",        // 快照说明 (手动模式)
      "snapshot_type": "manual",         // manual / auto
      "changes": [
          { "path": "方案/总体方案.docx", "action": "modified", "hash": "a1b2c3...", "size": 204800 },
          { "path": "报价/报价V3.xlsx",  "action": "added",    "hash": "d4e5f6...", "size": 51200  },
          { "path": "旧文件/废弃.doc",   "action": "deleted" }
      ]
  }
  响应 (成功): { "snapshot_id": 16, "created_at": "..." }
  响应 (冲突): { "code": 40901, "conflicts": [{ "path": "方案/总体方案.docx", "server_hash": "x7y8z9..." }] }
  说明:
    - 服务端检查 base_snapshot_id 是否为当前最新快照
    - 如果不是，对比变更文件是否与新快照有重叠 → 有则返回冲突
    - 无冲突则创建新快照
    - 文件内容需提前通过 blob 上传接口上传

POST   /api/v1/sync/:project_id/push/resolve
  请求: {
      "base_snapshot_id": 15,
      "conflicts": [
          { "path": "方案/总体方案.docx", "resolution": "keep_local" }
          // resolution: keep_local / keep_remote / keep_both
      ],
      "changes": [...]
  }
  说明: 冲突解决后重新推送。

GET    /api/v1/sync/:project_id/pull
  参数: ?base_snapshot_id=15
  响应: {
      "latest_snapshot_id": 18,
      "changes": [
          { "path": "新增文件.docx", "action": "added", "hash": "...", "size": ... },
          { "path": "修改文件.xlsx", "action": "modified", "hash": "...", "size": ... },
          ...
      ]
  }
  说明: 返回从 base_snapshot_id 到最新快照之间的文件变更差异。

POST   /api/v1/sync/:project_id/blob/upload
  请求: multipart/form-data, 字段: file, hash
  说明: 上传文件内容到 NAS。
        - 服务端先检查该 hash 是否已存在 (秒传)
        - 不存在则写入 NAS 的 blobs 目录
        - 返回: { "hash": "a1b2c3...", "exists": false }

POST   /api/v1/sync/:project_id/blob/upload/chunk
  请求: multipart/form-data, 字段: file, hash, chunk_index, total_chunks, upload_id
  说明: 分块上传 (文件 > 50MB 时使用)。服务端将分块写入 NAS 临时目录。

POST   /api/v1/sync/:project_id/blob/upload/complete
  请求: { "upload_id": "...", "hash": "...", "total_chunks": 10 }
  说明: 分块上传完成，服务端从 NAS 临时目录合并文件，校验 SHA-256 后移入 blobs。

GET    /api/v1/sync/:project_id/blob/:hash
  说明: 从 NAS 读取文件内容 (按哈希)。返回文件二进制流。

POST   /api/v1/sync/:project_id/lock
  请求: { "file_path": "报价/报价V3.xlsx" }
  说明: 锁定文件，其他人无法修改。锁定有效期默认 24 小时。

DELETE /api/v1/sync/:project_id/lock
  请求: { "file_path": "报价/报价V3.xlsx" }
  说明: 解锁文件。仅锁定者/项目经理/管理员可解锁。

GET    /api/v1/sync/:project_id/locks
  说明: 获取当前项目的所有文件锁列表。
```

### 6.7 里程碑模块

```
GET    /api/v1/projects/:id/milestones
  响应: 里程碑列表。

POST   /api/v1/projects/:id/milestones
  请求: { "title", "description", "due_date" }
  权限: super_admin / leader / 本项目 manager

PUT    /api/v1/projects/:id/milestones/:mid
  请求: { "title", "description", "due_date", "status" }

DELETE /api/v1/projects/:id/milestones/:mid
```

### 6.8 活动日志模块

```
GET    /api/v1/projects/:id/activities
  参数: ?action=&user_id=&page=&page_size=
  响应: 活动日志列表 (时间倒序)。

GET    /api/v1/dashboard/activities
  参数: ?page=&page_size=
  权限: leader / super_admin
  说明: 全局活动流 (跨项目，用于领导看板)。
```

### 6.9 数据看板模块

```
GET    /api/v1/dashboard/stats
  权限: leader / super_admin
  响应: {
      "project_count": { "total": 23, "active": 12, "completed": 8, "paused": 0, "overdue": 3 },
      "total_contract_amount": 245000000,
      "total_paid_amount": 180000000,
      "recent_activities": [...]
  }

GET    /api/v1/dashboard/projects
  参数: ?status=&sort_by=progress&order=asc&page=&page_size=
  权限: leader / super_admin
  说明: 领导用的项目列表 (带详情摘要，可按进度/金额/时间排序)。
```

### 6.10 WebSocket 通知

```
连接: ws(s)://domain/api/v1/ws?token=<access_token>

服务端推送的消息类型:

{
    "type": "file_changed",            // 项目文件有变更 (其他人 push 了)
    "project_id": 5,
    "data": {
        "snapshot_id": 18,
        "author": "张三",
        "changed_files": ["方案/总体方案.docx", "报价/报价V3.xlsx"]
    }
}

{
    "type": "member_added",            // 你被加入了新项目
    "project_id": 8,
    "data": {
        "project_name": "CBD规划项目",
        "role": "member"
    }
}

{
    "type": "member_removed",          // 你被移出了项目
    "project_id": 8,
    "data": { "project_name": "CBD规划项目" }
}

{
    "type": "project_updated",         // 项目信息有更新
    "project_id": 5,
    "data": { "field": "progress", "old_value": 70, "new_value": 85 }
}

{
    "type": "file_locked",             // 文件被锁定
    "project_id": 5,
    "data": { "file_path": "报价/报价V3.xlsx", "locked_by": "李四" }
}

{
    "type": "file_unlocked",           // 文件被解锁
    "project_id": 5,
    "data": { "file_path": "报价/报价V3.xlsx" }
}
```

### 6.11 动态字段管理模块 (需要 super_admin 权限)

```
GET    /api/v1/field-templates
  响应: 字段模板列表 [{ id, field_key, field_label, field_type, field_options, ... }]
  说明: 获取所有已启用的字段模板，前端据此渲染表单。

POST   /api/v1/field-templates
  请求: {
      "field_key": "contract_type",
      "field_label": "合同类型",
      "field_type": "select",
      "field_options": ["设计", "施工", "监理", "咨询"],
      "default_value": "设计",
      "is_required": true,
      "sort_order": 10
  }
  说明: 创建字段模板。field_key 全局唯一。

PUT    /api/v1/field-templates/:id
  请求: { "field_label", "field_options", "default_value", "is_required", "sort_order", "is_enabled" }
  说明: 修改字段模板。修改后所有项目的详情页自动生效。

DELETE /api/v1/field-templates/:id
  说明: 删除字段模板 (硬删除)。已存在项目中的该字段数据保留在 custom_fields JSONB 中，但不再显示。

PUT    /api/v1/field-templates/:id/sort
  请求: { "sort_order": 5 }
  说明: 调整字段排序。
```

> 动态字段渲染流程:
>  1. 前端加载项目详情页时，先 GET /api/v1/field-templates 获取字段模板
>  2. 根据 field_type 渲染对应组件 (Element Plus 的 Input/Select/DatePicker 等)
>  3. 从 project_details.custom_fields 中回填值
>  4. 保存时，将动态字段值合并回 custom_fields，随 PUT /api/v1/projects/:id/detail 一起提交

---

## 7. 文件同步引擎

### 7.1 同步模式

系统支持两种同步模式，用户可在桌面客户端中切换:

| 特性 | 自动同步模式 (默认) | 手动同步模式 |
|------|-------------------|-------------|
| **触发方式** | 文件保存后自动检测上传 | 用户主动点击同步 / `pm push` |
| **适用场景** | 日常编辑，实时备份 | 大批量修改，统一提交 |
| **版本记录** | 自动聚合快照 (30分钟窗口) | 每次 push 生成一个快照 |
| **冲突处理** | 实时检测，立即提示 | push 时集中检测 |
| **离线支持** | 变更队列缓存，联网后自动续传 | 联网后手动 push |

### 7.2 自动同步流程

```
[文件变更检测]
      │
      ▼
① FSWatcher 监听项目文件夹
   检测到 create / modify / delete 事件
      │
      ▼
② 过滤忽略文件
   跳过 .pm/ 目录、临时文件 (~$*、*.tmp)、.DS_Store 等
   (规则写在 .pm/ignore 文件中)
      │
      ▼
③ 计算文件 SHA-256 哈希
   与本地索引 (.pm/file_index.json) 对比
   确认文件内容是否真的变更 (排除仅修改时间变化的情况)
      │
      ▼
④ 防抖等待 (Debounce)
   10 秒内无新变更 → 进入上传流程
   10 秒内有新变更 → 重置计时器
   (避免用户频繁保存时重复上传)
      │
      ▼
⑤ 加入上传队列 (SyncQueue)
   ┌────────────────────────┐
   │ 队列:                   │
   │  • 方案.docx   [待上传]  │
   │  • 报价.xlsx   [上传中]  │
   │  • 合同.pdf    [已完成]  │
   └────────────────────────┘
   逐个上传到云端 (先上传 blob，再通知服务端)
      │
      ▼
⑥ 快照聚合 (Snapshot Aggregation)
   30分钟窗口内的所有变更 → 合并为一个自动快照
   快照说明: "自动保存 — 2026/04/22 15:00~15:30"
   包含: 方案.docx(修改), 报价.xlsx(新增) ...
      │
      ▼
⑦ 更新本地基准
   更新 .pm/snapshot_base.json 为最新快照
   更新 .pm/file_index.json 文件哈希索引
```

### 7.3 云端下行同步 (其他人的变更 → 本地)

```
① 桌面客户端通过 WebSocket 监听 file_changed 事件
② 收到通知后，调用 GET /api/v1/sync/:project_id/pull 获取差异
③ 检查本地是否有未同步的修改与云端变更重叠
   ├── 无冲突 → 静默下载新文件，更新本地
   └── 有冲突 → 弹出桌面通知:
       ┌──────────────────────────────────────────┐
       │ ⚠ 文件冲突                               │
       │ "报价/报价V3.xlsx" 被张三修改了，           │
       │ 但你本地也有未同步的修改。                  │
       │                                          │
       │ [保留本地版本]  [使用云端版本]  [两者都保留]  │
       └──────────────────────────────────────────┘
④ 更新本地基准快照
```

### 7.4 冲突检测算法

```java
// 伪代码: push 时的冲突检测逻辑

public List<Conflict> checkConflicts(Long projectId, Long baseSnapshotId, List<Change> changes) {
    Snapshot latestSnapshot = getLatestSnapshot(projectId);

    // 如果客户端基准就是最新快照，不可能有冲突
    if (baseSnapshotId.equals(latestSnapshot.getId())) {
        return Collections.emptyList();
    }

    // 获取从 base 到 latest 之间所有被修改的文件路径
    Map<String, SnapshotFile> serverChangedFiles =
        getChangedFilesBetween(baseSnapshotId, latestSnapshot.getId());

    // 对比客户端要推送的变更
    List<Conflict> conflicts = new ArrayList<>();
    for (Change change : changes) {
        SnapshotFile serverChange = serverChangedFiles.get(change.getPath());
        if (serverChange != null) {
            // 同一文件在服务端也被改了 → 冲突
            conflicts.add(Conflict.builder()
                .path(change.getPath())
                .localHash(change.getHash())
                .serverHash(serverChange.getBlobHash())
                .build());
        }
    }
    return conflicts;
}
```

### 7.5 本地元数据结构

每个同步项目本地根目录下有一个 `.pm/` 隐藏文件夹:

```
项目文件夹/
├── .pm/
│   ├── config.json          # 同步配置
│   ├── snapshot_base.json   # 当前基准快照
│   ├── file_index.json      # 本地文件哈希索引
│   ├── sync_queue.json      # 未完成的上传队列 (断点续传)
│   └── ignore               # 忽略规则
├── (项目文件...)
```

**config.json**:
```json
{
    "project_id": 5,
    "project_name": "XX市政工程",
    "server_url": "https://pm.company.com",
    "sync_mode": "auto",
    "auto_sync_debounce_sec": 10,
    "auto_snapshot_interval_min": 30,
    "chunk_size_mb": 10,
    "chunk_threshold_mb": 50
}
```

**snapshot_base.json**:
```json
{
    "snapshot_id": 15,
    "created_at": "2026-04-22T14:00:00Z",
    "files": {
        "设计方案/总体方案.docx": { "hash": "a1b2c3...", "size": 204800 },
        "报价单/报价V2.xlsx":   { "hash": "d4e5f6...", "size": 51200 }
    }
}
```

**file_index.json**:
```json
{
    "设计方案/总体方案.docx": { "hash": "a1b2c3...", "mtime": "2026-04-22T14:30:00Z", "size": 204800 },
    "报价单/报价V2.xlsx":   { "hash": "x7y8z9...", "mtime": "2026-04-22T15:10:00Z", "size": 55000 }
}
```

> 对比 snapshot_base 和 file_index 即可得出本地哪些文件有变更。

**ignore** (语法同 .gitignore):
```
# 系统文件
.DS_Store
Thumbs.db
desktop.ini

# Office 临时文件
~$*
~*.tmp
*.tmp

# 编辑器临时文件
*.swp
*.swo
*~

# 自定义忽略
/输出目录/
/个人笔记/
```

### 7.6 大文件分块上传

```
触发条件: 文件大小 > 50MB (可配置)

流程:
  ① 客户端计算完整文件 SHA-256
  ② 检查服务端是否已有该 hash (秒传)
     → 已存在: 跳过上传，直接引用
     → 不存在: 进入分块上传

  ③ POST /blob/upload/chunk (循环)
     每块大小: 10MB (可配置)
     请求: { upload_id, chunk_index, total_chunks, file块数据 }
     ┌─────────────────────────────────────────────┐
     │  100MB 文件                                  │
     │  chunk_0 (10MB) → 上传 → ✓                  │
     │  chunk_1 (10MB) → 上传 → ✓                  │
     │  chunk_2 (10MB) → 上传 → ✓                  │
     │  chunk_3 (10MB) → 上传 → ✗ 断网             │
     │  ... (恢复后从 chunk_3 续传)                  │
     │  chunk_9 (10MB) → 上传 → ✓                  │
     └─────────────────────────────────────────────┘

  ④ POST /blob/upload/complete
     服务端合并所有分块，校验整体 SHA-256
     → 校验通过: 写入 NAS 的 blobs 目录
     → 校验失败: 返回错误，客户端重传

断点续传:
  - 客户端在 .pm/sync_queue.json 中记录每个分块的上传状态
  - 下次启动或恢复网络后，从未完成的分块继续
```

---

## 8. 桌面客户端设计

### 8.1 进程架构

```
Electron 应用
├── 主进程 (Main Process)
│   ├── tray.ts           系统托盘管理
│   ├── watcher.ts        文件监控服务 (chokidar/FSWatcher)
│   ├── sync-engine.ts    同步引擎 (调度上传/下载)
│   ├── sync-queue.ts     同步队列 (排队、重试、断点续传)
│   ├── ws-client.ts      WebSocket 客户端 (接收云端通知)
│   ├── hash.ts           SHA-256 哈希计算 (worker thread)
│   └── ipc.ts            主进程 ⇄ 渲染进程 IPC 通信
│
└── 渲染进程 (Renderer Process — Vue 3)
    ├── 登录页
    ├── 项目列表
    ├── 同步状态面板
    ├── 冲突处理对话框
    └── 设置页
```

### 8.2 系统托盘

```
托盘图标状态:
  [☁]   全部已同步 (蓝色)
  [☁↑]  上传中 (动画)
  [☁↓]  下载中 (动画)
  [☁!]  有冲突 (橙色)
  [☁✗]  离线/未连接 (灰色)

左键点击 → 弹出同步面板:
┌──────────────────────────────────────┐
│  ProjectManager              — □ ×  │
│  ────────────────────────────────── │
│  ✓ 所有文件已同步    上次: 15:30     │
│                                      │
│  我的项目:                            │
│  📁 XX市政工程       ✓ 已同步        │
│  📁 产业园项目       ↑ 同步中 (2)    │
│  📁 CBD规划项目      ✓ 已同步        │
│                                      │
│  [打开同步文件夹]    [暂停同步]       │
│  ────────────────────────────────── │
│  ⚙ 设置    🌐 打开Web端    退出      │
└──────────────────────────────────────┘

右键点击 → 快捷菜单:
┌────────────────────────┐
│  ● 自动同步             │  ← 当前选中
│  ○ 手动同步             │
│  ───────────────────── │
│  暂停所有同步            │
│  立即同步全部            │
│  ───────────────────── │
│  打开同步文件夹          │
│  打开Web管理端           │
│  设置...                │
│  ───────────────────── │
│  退出                   │
└────────────────────────┘
```

### 8.3 核心交互流程

**首次使用:**
```
① 安装并启动桌面客户端
② 弹出登录窗口 → 输入服务器地址 + 用户名密码 → 登录
③ 选择本地同步根目录 (如 D:\项目文件)
④ 客户端自动拉取该用户所属项目列表
⑤ 用户选择要同步到本地的项目 (或全部同步)
⑥ 客户端在同步目录下创建项目文件夹并下载文件:
   D:\项目文件\
   ├── XX市政工程\
   │   ├── .pm\
   │   ├── 设计方案\
   │   └── ...
   └── 产业园项目\
       ├── .pm\
       └── ...
⑦ 开始后台监控和自动同步
```

**日常使用:**
```
① 客户端随系统启动，常驻托盘
② 用户用本地软件 (Word/Excel/CAD 等) 编辑项目文件
③ 保存后:
   自动模式 → 10秒后自动上传
   手动模式 → 等待用户点击「同步」
④ 托盘图标显示同步进度
⑤ 其他人的变更通过 WebSocket 通知后自动下载
⑥ 有冲突时弹出桌面通知
```

### 8.4 设置页

```
┌──────────────────────────────────────────┐
│  设置                                     │
│  ────────────────────────────────────── │
│                                          │
│  账号信息                                 │
│    服务器: https://pm.company.com        │
│    用户名: zhangsan                      │
│    [退出登录]                             │
│                                          │
│  同步设置                                 │
│    同步根目录: D:\项目文件  [更改]         │
│    同步模式:   ● 自动  ○ 手动             │
│    防抖延迟:   [10] 秒                    │
│    快照聚合间隔: [30] 分钟                │
│                                          │
│  网络设置                                 │
│    分块上传阈值: [50] MB                  │
│    分块大小:     [10] MB                  │
│    最大并发上传:  [3]                      │
│                                          │
│  开机启动                                 │
│    ☑ 开机自动启动                         │
│    ☑ 启动时最小化到托盘                    │
│                                          │
│                    [保存设置]              │
└──────────────────────────────────────────┘
```

---

## 9. Web 管理端设计

### 9.1 页面路由结构

```
/login                              登录页

/dashboard                          总览面板 (领导首页)
/dashboard/activities               全局活动流

/projects                           项目列表
/projects/:id                       项目详情
/projects/:id/files                 项目文件浏览
/projects/:id/files/history         文件版本历史
/projects/:id/members               项目成员管理
/projects/:id/milestones            里程碑管理
/projects/:id/activities            项目活动日志

/admin/users                        用户管理 (超管)
/admin/settings                     系统设置 (超管)
```

### 9.2 领导视图 — 项目总览面板

```
┌──────────────────────────────────────────────────────────┐
│  [Logo] ProjectManager     [项目总览] [数据报表]   🔔  头像▼ │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  项目统计                                      [+ 新建项目] │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐  │
│  │ 进行中    │ │ 已完成    │ │ 已延期    │ │ 总合同额    │  │
│  │    12    │ │    8     │ │    3     │ │  ¥2,450万  │  │
│  └──────────┘ └──────────┘ └──────────┘ └────────────┘  │
│                                                          │
│  ⚠ 需关注的项目                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │ 老城改造项目  即将到期(剩7天) 进度60%  [查看详情]    │  │
│  │ 河道治理项目  已延期3天      进度45%  [查看详情]    │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  最近动态                                                 │
│  ┌────────────────────────────────────────────────────┐  │
│  │ ● 张三 推送了文件到 [XX市政工程]         2分钟前     │  │
│  │ ● 李四 更新了 [产业园项目] 进度至 85%    1小时前     │  │
│  │ ● 王五 被添加到 [CBD规划项目]            今天 09:30  │  │
│  │ ● 赵六 完成了 [河道治理] 里程碑"初设评审" 昨天 16:00 │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

### 9.3 领导视图 — 项目列表

```
┌──────────────────────────────────────────────────────────────────┐
│  所有项目                                                         │
│  [状态 ▼] [甲方 ▼] [负责人 ▼] [优先级 ▼] [时间范围 ▼]  🔍 搜索    │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  项目名称        甲方          金额    进度          状态   负责人  │
│  ────────────────────────────────────────────────────────────── │
│  XX市政工程      XX市住建局     ¥380万  ████████░░ 75%  进行中  张三 │
│  产业园项目      XX集团        ¥520万  █████████░ 85%  进行中  李四 │
│  CBD规划项目     XX开发区      ¥200万  ████░░░░░░ 40%  进行中  王五 │
│  老城改造项目    XX区政府      ¥650万  ██████░░░░ 60%  ⚠延期  赵六 │
│  旧城区调查      XX市规划院    ¥120万  ██████████ 100% 已完成  张三 │
│                                                                  │
│  [点击项目名称 → 进入详情]      [每行右侧: ⚙管理成员]               │
│                                                                  │
│  共 23 个项目    [导出Excel]                      < 1  2  3 >     │
└──────────────────────────────────────────────────────────────────┘
```

### 9.4 项目详情页

```
┌──────────────────────────────────────────────────────────┐
│  ← 返回    XX市政工程                        [编辑] [归档] │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  [基本信息]  [文件]  [成员]  [里程碑]  [活动日志]          │
│                                                          │
│  ┌─ 基本信息 ──────────────────────────────────────────┐ │
│  │                                                     │ │
│  │  项目状态: 🟢 进行中          优先级: 🔴 高           │ │
│  │  甲    方: XX市住建局         联系人: 王主任          │ │
│  │  合同金额: ¥3,800,000        已付款: ¥2,000,000     │ │
│  │  开始时间: 2026-03-01        计划结束: 2026-09-30   │ │
│  │                                                     │ │
│  │  项目进度:                                           │ │
│  │  ████████████████████░░░░░░ 75%                     │ │
│  │                                                     │ │
│  │  标签: [市政] [设计] [重点项目]                       │ │
│  │                                                     │ │
│  │  ── 动态字段 (管理员可配置) ──                         │ │
│  │  合同类型: 设计               所属片区: 城东片区        │ │
│  │  立项编号: 2026-A001          资金来源: 财政拨款        │ │
│  │                                                     │ │
│  │  备注: 需在9月底前完成全部设计文件交付                 │ │
│  │                                                     │ │
│  └─────────────────────────────────────────────────────┘ │
│                                                          │
│  ┌─ 里程碑 ────────────────────────────────────────────┐ │
│  │  ✓ 合同签订         2026-03-01   已完成              │ │
│  │  ✓ 方案评审         2026-04-15   已完成              │ │
│  │  ○ 初步设计完成     2026-06-30   进行中              │ │
│  │  ○ 施工图交付       2026-09-30   待开始              │ │
│  └─────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

### 9.5 项目成员管理页

```
┌──────────────────────────────────────────────────────────┐
│  ← 返回    XX市政工程 > 成员管理              [+ 添加成员] │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  项目经理                                                 │
│  ┌────────────────────────────────────────────────────┐  │
│  │  👤 张三 (zhangsan)    项目经理    2026-03-01 加入  │  │
│  │                                       [更换经理]   │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  项目组员                                                 │
│  ┌────────────────────────────────────────────────────┐  │
│  │  姓名        角色      加入时间       操作          │  │
│  │  李四        组员      2026-03-01    [改角色][移除] │  │
│  │  王五        组员      2026-03-15    [改角色][移除] │  │
│  │  赵六        只读      2026-04-01    [改角色][移除] │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  [+ 添加成员] 弹窗:                                       │
│  ┌────────────────────────────────────┐                  │
│  │  搜索员工: [🔍 输入姓名或工号     ]  │                  │
│  │                                    │                  │
│  │  ☐ 刘七   设计部                   │                  │
│  │  ☐ 陈八   工程部                   │                  │
│  │  ☐ 周九   造价部                   │                  │
│  │                                    │                  │
│  │  角色: [组员 ▼]                     │                  │
│  │                                    │                  │
│  │            [取消]  [确认添加]        │                  │
│  └────────────────────────────────────┘                  │
└──────────────────────────────────────────────────────────┘
```

### 9.6 文件浏览器 (Web 端在线查看)

```
┌──────────────────────────────────────────────────────────┐
│  ← 返回    XX市政工程 > 文件                              │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  当前快照: #15 (张三, 2026-04-22 14:30)  [查看历史版本 ▼] │
│                                                          │
│  📁 设计方案/                                             │
│     📄 总体方案.docx         204KB   04-22 14:30  [下载]  │
│     📄 详细设计.docx         380KB   04-20 10:15  [下载]  │
│  📁 报价单/                                               │
│     📄 报价V3.xlsx           51KB    04-22 15:10  [下载]  │
│     📄 报价V2.xlsx (旧)      48KB    04-18 09:00  [下载]  │
│  📁 合同/                                                 │
│     📄 主合同.pdf            1.0MB   04-01 11:00  [下载]  │
│  📁 图纸/                                                 │
│     📄 总平面图.dwg          12MB    04-15 16:30  [下载]  │
│                                                          │
│  共 6 个文件, 合计 13.7MB                                  │
│                                                          │
│  [点击文件名 → 查看该文件的版本历史]                        │
│  [点击下载 → 下载该文件当前版本]                            │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### 9.7 动态字段配置页 (仅 super_admin)

```
┌──────────────────────────────────────────────────────────┐
│  系统设置 > 项目字段管理                          [+ 添加字段] │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  显示名称      字段标识        类型      必填   排序   状态   │
│  ──────────────────────────────────────────────────────  │
│  合同类型      contract_type   下拉       ✓      1    启用   │
│  所属片区      region          文本       ✗      2    启用   │
│  立项编号      project_code    文本       ✓      3    启用   │
│  资金来源      fund_source     下拉       ✗      4    启用   │
│  立项日期      start_date      日期       ✗      5    禁用   │
│                                                          │
│  [编辑] [删除] [上移] [下移]                               │
│                                                          │
│  [+ 添加字段] 弹窗:                                       │
│  ┌────────────────────────────────────┐                  │
│  │  显示名称: [合同类型                ] │                  │
│  │  字段标识: [contract_type           ] │                  │
│  │  字段类型: [下拉 ▼]                   │                  │
│  │  下拉选项: [设计, 施工, 监理]         │                  │
│  │  默认值  : [设计                      ] │                  │
│  │  是否必填: ☑                          │                  │
│  │  排序    : [10                        ] │                  │
│  │                                      │                  │
│  │            [取消]  [保存]              │                  │
│  └────────────────────────────────────┘                  │
└──────────────────────────────────────────────────────────┘
```

> 字段类型支持: text(单行文本) / textarea(多行文本) / number(数字) / money(金额) /
>               date(日期) / select(下拉选择)
> 保存后，所有项目的详情页自动按新模板渲染。

### 9.8 路由权限守卫

```typescript
// router/index.ts (伪代码)

const routes = [
    { path: '/login', component: Login, meta: { public: true } },

    // 领导/管理员页面
    { path: '/dashboard', component: Dashboard, meta: { roles: ['super_admin', 'leader'] } },

    // 项目页面 (所有已登录用户，具体数据由后端按权限过滤)
    { path: '/projects', component: ProjectList },
    { path: '/projects/:id', component: ProjectDetail },

    // 管理员页面
    { path: '/admin/users', component: UserManage, meta: { roles: ['super_admin'] } },
]

// 全局前置守卫
router.beforeEach((to, from, next) => {
    if (to.meta.public) return next()
    if (!isLoggedIn()) return next('/login')
    if (to.meta.roles && !to.meta.roles.includes(currentUser.globalRole)) return next('/403')
    next()
})
```

---

## 10. 安全设计

### 10.1 安全清单

| 威胁 | 防护措施 | 实现方式 |
|------|---------|---------|
| **密码泄露** | 密码哈希存储 | bcrypt (cost=12) 或 argon2id |
| **中间人攻击** | 全链路加密 | Nginx 强制 HTTPS，HSTS 头 |
| **JWT 被盗** | 短有效期 + 刷新机制 | access_token 30min，refresh_token 7天 |
| **XSS 攻击** | 输入过滤 + CSP | Vue 自动转义 + Content-Security-Policy |
| **CSRF 攻击** | SameSite Cookie + Token | refresh_token 设 SameSite=Strict |
| **暴力破解** | 登录限流 + 账号锁定 | 同一用户 5分钟内失败5次 → 锁定15分钟 |
| **文件篡改** | 完整性校验 | 上传/下载均校验 SHA-256 |
| **越权访问** | RBAC + 项目成员校验 | 每个 API 请求均校验全局角色 + 项目角色 |
| **SQL 注入** | ORM 参数化查询 | GORM 内置防注入 |
| **敏感数据泄露** | 日志脱敏 + 传输加密 | 密码/token 不入日志 |
| **文件路径穿越** | 路径校验 | 禁止 `..` 和绝对路径，白名单字符 |

### 10.2 操作审计

所有关键操作记录到 `project_activities` 表:

```
审计记录包含:
  - 操作人 (user_id)
  - 操作类型 (action)
  - 操作对象 (project_id + detail)
  - 操作时间 (created_at)
  - 客户端 IP (可扩展)

必须审计的操作:
  - 登录/登出
  - 用户创建/修改/禁用
  - 项目创建/修改/删除
  - 成员添加/移除/角色变更
  - 文件推送/删除/回滚
  - 文件锁定/解锁
```

---

## 11. 部署方案

### 11.1 开发环境 (Docker Compose)

```yaml
# docker-compose.yml

services:
  server:
    build: ./server
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATASOURCE_HOST=postgres
      - SPRING_REDIS_HOST=redis
      - NAS_STORAGE_PATH=/mnt/pm-storage
    volumes:
      - pm_storage:/mnt/pm-storage
    depends_on:
      - postgres
      - redis

  web:
    build: ./web
    ports:
      - "3000:80"

  postgres:
    image: postgres:15
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_DB=projectmanage
      - POSTGRES_USER=pm
      - POSTGRES_PASSWORD=pm_dev_password
    volumes:
      - pg_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  pg_data:
  pm_storage:
```

### 11.2 生产环境

```
推荐配置 (中小团队 50人以内):

  服务器: 2核4G 云服务器 × 1 台 (初期)
  存储:   企业 NAS (NFS/SMB 挂载)，或使用独立磁盘模拟 NAS 路径
  数据库: PostgreSQL (可用云数据库 RDS)
  缓存:   Redis (可用云 Redis)
  域名:   pm.company.com (需备案 + SSL 证书)

部署架构:
  Nginx (:443)
    ├── /          → Web 前端静态文件
    ├── /api/      → Java 后端服务 (:8080)
    └── /api/v1/ws → Java WebSocket (:8080)

  NAS 挂载:
    服务端容器/进程挂载 NAS 到 /mnt/pm-storage
    所有文件读写均通过本地文件系统操作

扩展方向:
  - 后端服务水平扩展 (多实例 + Nginx 负载均衡，多实例共享同一 NAS)
  - 数据库读写分离
  - NAS 升级为企业级存储阵列
  - Redis 哨兵/集群
```

### 11.3 Nginx 配置示例

```nginx
server {
    listen 443 ssl http2;
    server_name pm.company.com;

    ssl_certificate     /etc/nginx/ssl/pm.crt;
    ssl_certificate_key /etc/nginx/ssl/pm.key;

    # Web 前端
    location / {
        root /var/www/pm-web;
        try_files $uri $uri/ /index.html;
    }

    # API 请求
    location /api/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 文件上传大小限制
        client_max_body_size 500m;
    }

    # WebSocket
    location /api/v1/ws {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 86400;
    }
}
```

---

## 12. 开发规范

### 12.1 Git 分支策略

```
main            稳定发布分支
  └── develop   开发主分支
       ├── feature/auth          功能分支: 认证模块
       ├── feature/project-crud  功能分支: 项目管理
       ├── feature/sync-engine   功能分支: 同步引擎
       └── fix/xxx               修复分支
```

### 12.2 后端代码规范

```
- 使用 Checkstyle + SpotBugs 进行代码检查
- 错误处理: 通过全局异常处理器 (@RestControllerAdvice) 统一返回错误响应
- 日志: 使用 SLF4J + Logback，区分 info/warn/error 级别
- 配置: 通过 application.yml + 环境变量，不硬编码敏感信息
- 数据库: 使用 Flyway 管理表结构变更，不手动改表
- 测试: 核心业务逻辑需编写 JUnit 单元测试，同步引擎需集成测试
```

### 12.3 前端代码规范

```
- 使用 ESLint + Prettier 格式化
- 组件命名: PascalCase (ProjectList.vue)
- API 请求: 统一封装在 src/api/ 下，使用 axios 实例
- 状态管理: Pinia，按模块拆分 store
- 类型安全: 所有 API 响应定义 TypeScript 接口
- 路由守卫: 统一处理认证和权限检查
- 动态菜单: 路由从后端获取，新增模块无需修改前端路由文件
```

---

## 13. 实施阶段

> 说明: 本计划按"无 NAS 也可启动"的原则编排。前两个阶段为纯信息管理系统，完全不依赖文件存储；第三、四阶段使用 Docker volume 模拟 NAS (`/mnt/pm-storage`) 进行开发，等采购真实 NAS 后仅修改挂载配置即可。

---

### 阶段一: 基础框架 + 账户权限体系（2-3 周）

**目标**: 能登录、能管理用户、权限生效

```
后端:
  - 项目脚手架搭建 (Spring Boot + MyBatis-Plus + PostgreSQL + Redis)
  - Flyway 数据库迁移脚本
  - JWT 双 token 认证 (登录/登出/刷新)
  - RBAC 权限拦截器 + 注解控制
  - 用户管理 CRUD API

前端 (Web):
  - Vue 3 + Vite + Element Plus 项目搭建
  - 登录页 + 路由守卫 + Pinia 状态管理
  - 用户管理页 (仅超管可见)

交付: Web 端可登录，超管可增删用户，不同角色看到不同菜单
```

---

### 阶段二: 项目信息管理 + 动态字段（2-3 周）

**目标**: 能立项、能编辑项目信息、动态字段可配置

```
后端:
  - 项目 CRUD API (创建/编辑/归档/列表/详情)
  - project_details 元数据 API
  - 项目成员管理 API (添加/移除/改角色)
  - 动态字段模板 CRUD API (field_templates)
  - 里程碑 CRUD API
  - 活动日志记录
  - 领导看板统计 API

前端 (Web):
  - 领导总览面板 (项目统计 + 动态列表)
  - 项目列表页 (按角色区分视图)
  - 项目详情页 (信息编辑、动态字段渲染、成员管理、里程碑)
  - 动态字段配置页 (仅超管)
  - 活动日志展示

交付:
  - 领导可在 Web 端立项、分配成员
  - 超管可配置动态字段模板
  - 项目经理可编辑项目信息 (含动态字段值)
```

---

### 阶段三: 文件同步后端（2-3 周）

**目标**: 文件能上传、能下载、能生成快照

```
环境准备 (模拟 NAS):
  - Docker volume 挂载本地目录到 /mnt/pm-storage，模拟 NAS 路径

后端:
  - SHA-256 文件哈希计算 + 秒传判断
  - 单文件 / 分块上传 API，写入本地磁盘 (blobs/ 目录)
  - 文件下载 API (按 hash 读取)
  - 快照管理 (创建/查询/历史对比)
  - 冲突检测逻辑
  - 文件锁 API
  - WebSocket 通知服务框架

前端 (Web):
  - 文件浏览器 (在线查看文件树)
  - 文件版本历史查看
  - 文件下载

CLI (Java + Picocli):
  - pm login / clone / pull / push / status / log 命令

交付:
  - Web 端可浏览项目文件、下载历史版本
  - 命令行可同步项目文件
  - 后端可接收上传并生成快照
```

---

### 阶段四: 桌面客户端（2-3 周）

**目标**: 本地文件修改后自动/手动同步到服务端

```
桌面端 (Electron + Vue 3):
  - Electron 主进程 + 渲染进程项目搭建
  - 登录窗口 + 项目列表 + 设置页
  - 系统托盘常驻 (同步状态图标)
  - 文件监控服务 (chokidar FSWatcher)
  - 同步引擎 (自动模式: 防抖上传 / 手动模式: 用户触发)
  - 同步队列 + 断点续传
  - WebSocket 客户端 (接收云端变更通知)
  - 冲突处理对话框 (保留本地/使用云端/两者保留)

交付: 桌面客户端可监控本地文件夹，自动/手动同步文件到服务端
```

---

### 阶段五: 接入真实 NAS + 系统完善（1-2 周）

**目标**: 接入生产环境 NAS，系统达到可交付状态

```
基础设施:
  - 将开发环境的 Docker volume 替换为真实 NAS (NFS/SMB 挂载)
  - 调整 application.yml 中的 NAS 路径和权限配置
  - Nginx + SSL 生产部署

功能完善:
  - WebSocket 实时通知完整打通 (文件变更、成员变动等)
  - 桌面通知 (到期提醒、冲突提醒)
  - 数据导出 Excel
  - 性能优化 (数据库索引、接口缓存)
  - 安全加固 (限流、审计日志完善)

测试:
  - 单元测试 + 集成测试补全
  - 大文件分块上传压力测试
  - 多客户端并发同步测试
  - 端到端验收测试

交付: 完整可用的项目管理 + 文件同步系统，可部署上线
```
