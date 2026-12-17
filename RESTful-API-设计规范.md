# RESTful API 设计规范

> **本文引用的文件**   
> - [django_project/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py)
> - [django_project/settings.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py)
> - [django_project/middleware.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/middleware.py)
> - [tenants/middleware.py](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py)
> - [authentication/views.py](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py)
> - [authentication/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/authentication/urls.py)
> - [audit/middleware.py](https://github.com/lscmxlb/mall/blob/dev/back/audit/middleware.py)
> - [audit/models.py](https://github.com/lscmxlb/mall/blob/dev/back/audit/models.py)
> - [roles/permissions.py](https://github.com/lscmxlb/mall/blob/dev/back/roles/permissions.py)
> - [roles/views.py](https://github.com/lscmxlb/mall/blob/dev/back/roles/views.py)
> - [users/views.py](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py)
> - [users/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/users/urls.py)
> - [products/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/products/urls.py)
> - [products/views.py](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py)
> - [orders/views.py](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与限流](#性能与限流)
8. [错误处理规范](#错误处理规范)
9. [版本管理与兼容性](#版本管理与兼容性)
10. [安全与跨域](#安全与跨域)
11. [API 测试与调试](#api-测试与调试)
12. [接口文档生成](#接口文档生成)
13. [结论](#结论)

## 引言
本规范面向 ERP-Mall 后端 Django + DRF 服务，统一说明 RESTful API 的路由组织、请求响应格式、认证授权、参数验证、序列化、审计日志、租户隔离、跨域与安全头、版本策略以及测试调试与监控实践。读者可据此为新增业务模块建立一致的实现模板，确保前后端协作、自动化测试和运维可观测性。

## 项目结构
后端采用 Django 多应用模块化结构，REST API 通过根 URLconf 聚合各子应用的 urls.py，并以 `/api/` 作为对外 API 前缀；部分平台控制台或工作流接口使用独立前缀（如 `/workflow/`、`/tools/`、`/console/api/`）。

```mermaid
graph TB
    Client["客户端<br/>浏览器/H5/小程序"] --> WSGI["Django WSGI"]
    WSGI --> RootURL["根路由 django_project/urls.py"]
    RootURL --> APIPrefix["/api/* 聚合多个业务 app"]
    RootURL --> AuthPrefix["/auth/* 认证入口"]
    RootURL --> WorkflowPrefix["/workflow/* /api/workflow/*"]
    RootURL --> ToolsPrefix["/tools/* /api/tools/*"]
    RootURL --> ConsolePrefix["/console/api/*"]

    subgraph "业务模块"
      Users["users"]
      Products["products"]
      Orders["orders"]
      Roles["roles"]
      Audit["audit"]
      Merchants["merchants"]
      Listings["listings/media"]
    end

    APIPrefix --> Users
    APIPrefix --> Products
    APIPrefix --> Orders
    APIPrefix --> Roles
    APIPrefix --> Audit
    APIPrefix --> Merchants
    APIPrefix --> Listings
```

**图表来源**
- [django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)

**章节来源**
- [django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)

## 核心组件
- 根路由：集中声明所有 API 命名空间，提供站点级索引端点，列出可用 API 集合。
- 认证授权：DRF Token + Session 双认证；基于角色的权限键校验装饰器；用户模型扩展。
- 租户隔离：按域名解析租户并切换数据库连接，模块开关控制功能可见性。
- 审计日志：中间件记录登录登出及操作日志，支持 IP、UA、变更详情等。
- 全局中间件：CORS、CSRF、安全头、输入校验、权限拦截。
- 业务 API：用户、角色菜单、商品、订单等遵循统一的列表/详情/创建/更新/删除模式。

**章节来源**
- [django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)
- [django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [authentication/views.py:1-178](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L1-L178)
- [roles/permissions.py:1-41](https://github.com/lscmxlb/mall/blob/dev/back/roles/permissions.py#L1-L41)
- [tenants/middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [audit/middleware.py:1-109](https://github.com/lscmxlb/mall/blob/dev/back/audit/middleware.py#L1-L109)

## 架构总览
请求进入后依次经过 CORS、安全、会话、CSRF、认证、审计、租户路由、模块开关、全局权限、输入校验等中间件，再落到具体视图函数。认证成功后，视图层负责参数校验、权限判断、数据持久化与序列化返回。

```mermaid
sequenceDiagram
    participant C as "客户端"
    participant MW as "中间件链"
    participant URL as "URL 路由"
    participant V as "视图函数"
    participant S as "序列化器/服务"
    participant DB as "数据库"

    C->>MW: HTTP 请求
    MW->>MW: 鉴权/租户/模块/安全/CORS
    MW->>URL: 匹配路由
    URL->>V: 调用视图
    V->>S: 校验/执行业务
    S->>DB: 读写数据
    DB-->>S: 结果
    S-->>V: 序列化数据
    V-->>C: JSON 响应
```

**图表来源**
- [django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [tenants/middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [audit/middleware.py:1-109](https://github.com/lscmxlb/mall/blob/dev/back/audit/middleware.py#L1-L109)
- [django_project/middleware.py:1-13](https://github.com/lscmxlb/mall/blob/dev/back/django_project/middleware.py#L1-L13)

## 详细组件分析

### 路由组织与版本管理
- 统一前缀：业务 API 统一以 `/api/` 开头，便于网关、限流与统计。
- 命名空间：每个 app 的 urls.py 暴露资源路径，根 urls.py 用 `include` 聚合。
- 历史兼容：同一资源可挂载到多个 urls（如 products 同时包含基础版与 P1/P2 版本），通过不同路径区分演进阶段。
- 平台侧入口：工作流、工具、控制台分别使用 `/workflow/`、`/tools/`、`/console/api/`，避免与租户平面冲突。
- 站点索引：根路径返回可用端点清单，便于前端发现。

建议的版本策略：
- 新能力优先以 v2/v3 子路径发布，例如 `/api/v2/products/`，旧路径保留一段时间并标注弃用。
- 在根索引中维护版本矩阵，明确哪些路径仍受支持。
- 对破坏性变更必须升级版本号，并在迁移期并行支持。

**章节来源**
- [django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)

### 认证与授权机制
- 认证方式：TokenAuthentication 与 SessionAuthentication 并存，适配浏览器与非浏览器客户端。
- 登录流程：
  - 用户名密码登录：返回用户信息、Session Key、Token。
  - 微信小程序一键登录：code2session 绑定 openid，自动建号或复用用户，签发 Token。
  - 手机号验证码登录：短信发送与登录接口已预留。
- 状态检查：提供获取当前用户、登录状态、会话有效性、CSRF Cookie 端点。
- 授权模型：
  - DRF 默认要求认证：IsAuthenticated。
  - 角色权限键：通过 `require_permission(permission_key)` 实现三段式权限键（如 `settings:role:view`），未认证返回 401，无权限返回 403。
  - 资源级访问控制：订单等敏感资源按“超管/本人/商户主理/权限键”组合判断。

```mermaid
sequenceDiagram
    participant FE as "前端"
    participant AUTH as "/api/auth/*"
    participant USER as "用户服务"
    participant TOK as "Token"
    participant RBAC as "权限校验"

    FE->>AUTH: POST /api/auth/login/
    AUTH->>USER: 校验用户名/密码
    USER-->>AUTH: 用户对象
    AUTH->>TOK: 创建或获取 Token
    AUTH-->>FE: {token, session_key, user}

    FE->>RBAC: 携带 Token 调用受保护接口
    RBAC->>RBAC: require_permission(permission_key)
    RBAC-->>FE: 成功或 401/403
```

**图表来源**
- [authentication/views.py:1-178](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L1-L178)
- [authentication/urls.py:1-17](https://github.com/lscmxlb/mall/blob/dev/back/authentication/urls.py#L1-L17)
- [roles/permissions.py:1-41](https://github.com/lscmxlb/mall/blob/dev/back/roles/permissions.py#L1-L41)
- [orders/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L1-L200)

**章节来源**
- [authentication/views.py:1-178](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L1-L178)
- [authentication/urls.py:1-17](https://github.com/lscmxlb/mall/blob/dev/back/authentication/urls.py#L1-L17)
- [roles/permissions.py:1-41](https://github.com/lscmxlb/mall/blob/dev/back/roles/permissions.py#L1-L41)
- [orders/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L1-L200)

### 参数验证与数据序列化
- 视图层校验：使用 DRF Serializer 的 `is_valid()` 与 `save()` 进行字段校验与持久化；非法请求返回 400 与校验错误。
- 资源级校验：如产品下架/上架、库存校验、关联完整性（被引用不可删除）等，失败返回 400 或 404。
- 列表查询：普遍支持分页参数 `page`、`page_size`；DRF 默认分页类与页大小已配置。
- 序列化输出：统一使用 DRF Response 与序列化器 data 属性，保证字段稳定、类型一致。

最佳实践：
- 所有写操作必须通过 Serializer 校验，禁止直接使用 request.data。
- 复杂业务逻辑下沉至 services 层，保持视图薄且易测试。
- 对外字段与内部模型字段解耦，使用 Serializer 控制输出。

**章节来源**
- [users/views.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L1-L76)
- [products/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L200)
- [django_project/settings.py:201-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L201-L240)

### 租户隔离与模块开关
- 域名解析：根据 Host 解析租户，激活对应租户数据库连接；控制台路径不解析域名。
- 租户状态拦截：开通中/停服/归档直接返回 503/410，不触达租户库。
- 模块开关：命中模块路径但未开通时返回 403，开关即时生效。
- 测试环境：关闭域名路由解析，测试请求走 default 库。

```mermaid
flowchart TD
    Start(["进入 TenantRoutingMiddleware"]) --> CheckConsole{"是否 /console/* ?"}
    CheckConsole -->|是| Control["切换到控制库<br/>request.tenant=None"]
    CheckConsole -->|否| Resolve["按域名解析租户"]
    Resolve --> TenantFound{"是否找到租户?"}
    TenantFound -->|否| Reset["重置为默认连接"]
    TenantFound -->|是| StatusCheck{"租户状态"}
    StatusCheck -->|ACTIVE| Activate["激活租户连接"]
    StatusCheck -->|其他| Block["返回 503/410"]
    Activate --> Next["继续请求"]
    Reset --> Next
    Block --> End(["结束"])
    Control --> Next
```

**图表来源**
- [tenants/middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)

**章节来源**
- [tenants/middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)

### 审计日志与可观测性
- 登录/登出：通过信号触发审计记录，包含用户、IP、UA、动作、描述、分类。
- 中间件封装：线程局部存储保存当前请求，异常不影响主流程。
- 日志模型：支持变更快照、级别、索引，便于检索与分析。

```mermaid
classDiagram
    class OperationLog {
        +user
        +timestamp
        +ip_address
        +user_agent
        +content_type
        +object_id
        +action
        +description
        +changes
        +level
        +category
    }

    class LoggingMiddleware {
        +__call__(request)
        +log_user_login()
        +log_user_logout()
        +get_client_ip(request)
    }

    LoggingMiddleware --> OperationLog : "写入审计记录"
```

**图表来源**
- [audit/models.py:1-129](https://github.com/lscmxlb/mall/blob/dev/back/audit/models.py#L1-L129)
- [audit/middleware.py:1-109](https://github.com/lscmxlb/mall/blob/dev/back/audit/middleware.py#L1-L109)

**章节来源**
- [audit/models.py:1-129](https://github.com/lscmxlb/mall/blob/dev/back/audit/models.py#L1-L129)
- [audit/middleware.py:1-109](https://github.com/lscmxlb/mall/blob/dev/back/audit/middleware.py#L1-L109)

### 典型资源 API 设计示例
- 用户 API：列表、创建、详情、更新、删除；注册开放给未登录用户，其余需认证。
- 产品 API：列表支持搜索、分类、价格区间、排序与分页；详情对非员工仅展示在售商品；上架/下架幂等；删除存在外键保护时返回 400。
- 订单 API：按身份过滤（本人/商户/管理员），支持渠道、状态筛选与分页；详情聚合子单；预览计算总价与库存校验。

```mermaid
flowchart TD
    A["产品列表 GET /api/products/"] --> B["过滤: 公开/员工可见性"]
    B --> C["搜索: title/q"]
    C --> D["分类: category_id"]
    D --> E["价格: min_price/max_price"]
    E --> F["排序: ordering"]
    F --> G["分页: page/page_size"]
    G --> H["返回: count/page/page_size/results"]
```

**图表来源**
- [products/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L200)
- [products/urls.py:1-18](https://github.com/lscmxlb/mall/blob/dev/back/products/urls.py#L1-L18)

**章节来源**
- [users/views.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L1-L76)
- [users/urls.py:1-10](https://github.com/lscmxlb/mall/blob/dev/back/users/urls.py#L1-L10)
- [products/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L200)
- [products/urls.py:1-18](https://github.com/lscmxlb/mall/blob/dev/back/products/urls.py#L1-L18)
- [orders/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L1-L200)

## 依赖关系分析
- 认证依赖 DRF 的 Token/Session 认证与自定义用户模型。
- 权限依赖 roles 模块中的 `require_permission` 与 has_permission 服务。
- 租户隔离依赖 tenants 中间件与数据库路由器。
- 审计依赖 audit 中间件与 OperationLog 模型。
- 业务视图依赖各自 models/serializers/services，并通过 DRF 统一输出。

```mermaid
graph LR
    Settings["settings.py"] --> Middleware["中间件链"]
    Middleware --> TenantMW["租户路由"]
    Middleware --> AuditMW["审计日志"]
    Middleware --> GlobalPerm["全局权限"]
    URLs["urls.py"] --> Views["各业务视图"]
    Views --> Auth["认证/授权"]
    Views --> Roles["角色权限"]
    Views --> Models["领域模型"]
    Views --> Serializers["序列化器"]
```

**图表来源**
- [django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)
- [tenants/middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [audit/middleware.py:1-109](https://github.com/lscmxlb/mall/blob/dev/back/audit/middleware.py#L1-L109)
- [roles/permissions.py:1-41](https://github.com/lscmxlb/mall/blob/dev/back/roles/permissions.py#L1-L41)

**章节来源**
- [django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)

## 性能与限流
- 分页：DRF 默认使用 PageNumberPagination，PAGE_SIZE=20，列表接口应始终带分页参数。
- 缓存：默认 LocMemCache，适合开发；生产建议替换为 Redis/Memcached，并结合配置缓存超时。
- 查询优化：产品列表使用 select_related/prefetch_related 减少 N+1；订单详情预取子单、支付、退款。
- 限流：当前未启用 DRF Throttling；建议在网关层或 DRF 配置中添加 IP/用户维度的速率限制，并对写接口更严格。
- 静态与媒体：DEBUG 下启用 staticfiles 托管媒体，生产建议使用 CDN 与对象存储。

建议的限流策略：
- 匿名接口：较低 QPS 上限，防止滥用。
- 认证接口：按用户维度限速，结合角色提高配额。
- 写接口：更低上限，配合令牌桶算法与队列削峰。

**章节来源**
- [django_project/settings.py:201-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L201-L240)
- [products/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L200)
- [orders/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L1-L200)

## 错误处理规范
- 认证失败：401，消息体包含 detail 或 message 字段。
- 权限不足：403，message/detail 指出权限键或原因。
- 资源不存在：404，返回 error 字段。
- 参数错误：400，返回序列化器的 errors 或自定义错误数组。
- 业务约束：400，如商品被引用不可删除、库存不足等。
- 租户状态异常：503/410，detail 说明原因。

统一响应体约定：
- 成功：{...data...}，列表额外包含 count/page/page_size/results。
- 失败：{error|detail|message}，必要时附加字段说明上下文。

**章节来源**
- [roles/permissions.py:1-41](https://github.com/lscmxlb/mall/blob/dev/back/roles/permissions.py#L1-L41)
- [users/views.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L1-L76)
- [products/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L200)
- [tenants/middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)

## 版本管理与兼容性
- 现状：通过在同一资源上挂载多套 urls（如 products.urls_p1、products.urls_p2）承载演进差异。
- 推荐策略：
  - 引入显式版本号路径段，如 /api/v1/...、/api/v2/...，便于网关路由与统计。
  - 对破坏性变更必须升级版本号；非破坏性扩展可在同版本内增加可选字段。
  - 废弃端点通过响应头 X-Deprecated 与 body 字段提示迁移指引。
  - 根索引维护端点清单与版本矩阵，辅助前端动态发现。

向后兼容保证：
- 字段只增不减；删除字段需经弃用期并给出替代字段。
- 枚举值只增不改；新增枚举值需保持旧值语义不变。
- 行为变更需提供开关或灰度发布策略。

**章节来源**
- [django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)

## 安全与跨域
- CSRF：默认开启；为开发环境设置可信来源；登录接口对非浏览器端使用 @csrf_exempt 并通过 Token 认证。
- CORS：允许所有来源用于开发；生产建议精确白名单，并谨慎开启 credentials。
- 安全头：SecurityMiddleware 与 XFrameOptionsMiddleware 启用；DEBUG 下禁用 CSP 以避免与 Vite 冲突。
- 输入校验：全局输入校验中间件（SecurityMiddleware/InputValidationMiddleware）集成于中间件链。
- 全局权限：对 /api/ 路径未认证请求返回 403（注意与 DRF 默认认证叠加时的顺序）。

建议：
- 生产环境严格限定 CORS 白名单与 CSRF 可信来源。
- 对敏感接口启用 HTTPS 与 HSTS。
- 定期扫描并修复潜在注入与越权风险。

**章节来源**
- [django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [django_project/middleware.py:1-13](https://github.com/lscmxlb/mall/blob/dev/back/django_project/middleware.py#L1-L13)

## API 测试与调试
- 本地开发：
  - 使用站点索引端点快速确认可用 API。
  - 通过 /api/auth/csrf/ 获取 CSRF Cookie，再发起表单提交。
  - 使用 /api/auth/status/ 与 /api/auth/check-session/ 验证认证状态。
- 自动化测试：
  - 使用 pytest/Django TestCase 构造请求，覆盖正常路径与边界条件。
  - 针对认证、权限、租户模块开关、分页与搜索编写用例。
  - 利用 audit.OperationLog 断言关键操作的审计记录是否存在。
- 调试技巧：
  - 观察中间件日志与 DRF 错误堆栈。
  - 使用数据库路由器与控制库隔离测试数据。
  - 对慢查询使用 Django Debug Toolbar 或数据库慢查询日志。

**章节来源**
- [django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)
- [authentication/views.py:1-178](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L1-L178)
- [audit/models.py:1-129](https://github.com/lscmxlb/mall/blob/dev/back/audit/models.py#L1-L129)

## 接口文档生成
- 现状：代码中包含大量 docstring 与注释，但未看到自动生成 OpenAPI/Swagger 的配置。
- 建议方案：
  - 引入 drf-spectacular 或 drf-yasg，基于 DRF ViewSet/Serializer 自动生成 OpenAPI 文档。
  - 将文档挂载到 /docs/ 或 /api/docs/，并提供版本选择器。
  - 在 CI 中校验 schema 变更，防止破坏性变更泄漏。
  - 为每个端点补充详细的请求/响应示例、错误码与权限说明。

**章节来源**
- [django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)

## 结论
本规范总结了 ERP-Mall 后端 API 的统一路由、认证授权、参数校验、序列化、审计日志、租户隔离、安全与跨域、版本策略与测试调试方法。建议在后续迭代中引入显式 API 版本路径、标准化错误体、OpenAPI 文档与限流策略，持续提升系统的可维护性、安全性与可观测性。