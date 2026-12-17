# Django 项目结构

> **本文引用的文件**   
> - [settings.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py)
> - [urls.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py)
> - [db_routers.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/db_routers.py)
> - [middleware.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/middleware.py)
> - [tenants_middleware.py](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py)
> - [tenants_models.py](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py)
> - [tenants_services.py](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py)
> - [tenants_modules.py](https://github.com/lscmxlb/mall/blob/dev/back/tenants/modules.py)
> - [manage.py](https://github.com/lscmxlb/mall/blob/dev/back/manage.py)
> - [requirements.txt](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt)
> - [users_views.py](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py)
> - [orders_models.py](https://github.com/lscmxlb/mall/blob/dev/back/orders/models.py)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可扩展性](#性能与可扩展性)
8. [故障排查指南](#故障排查指南)
9. [最佳实践](#最佳实践)
10. [结论](#结论)

## 引言
本项目是一个基于 Django 的电商后台平台，采用“控制平面 + 租户平面”的双数据库架构，结合多租户中间件、模块开关和 REST framework，实现多租户隔离、域名路由、权限校验与业务应用模块化。后端位于 `mall/back`，前端管理界面与 H5 客户端分别位于 `mall/admin` 与 `mall/front`、`mall/uniapp`。

项目以 `django_project` 为 Django 配置与应用入口，将各业务能力拆分为独立 Django app（如 users、roles、orders、products、merchants 等），并通过主路由聚合暴露 REST API；通过 tenants 模块实现多租户域名解析、租户库切换与模块开关控制；通过自定义数据库路由器将控制平面数据与租户平面数据分离。

## 项目结构
整体目录按“平台框架 + 业务应用 + 前端工程”划分：

```mermaid
graph TB
    root["mall"] --> back["back（Django 后端）"]
    root --> admin["admin（React 管理端）"]
    root --> front["front（H5 管理端）"]
    root --> uniapp["uniapp（移动端）"]
    back --> django_project["django_project（Django 配置与中间件）"]
    back --> apps["业务应用（users、orders、products...）"]
    back --> tenants["tenants（多租户能力）"]
    back --> audit["audit（审计日志）"]
    back --> service_plugins["service_plugins（服务插件）"]
```

关键组织原则：
- `django_project`：集中放置 `settings.py`、`urls.py`、数据库路由器、全局中间件、ASGI/WSGI 入口。
- `back/<app>`：每个业务领域一个 Django app，包含 `models.py`、`views.py`、`serializers.py`、`urls.py` 等。
- `tenants`：多租户模型、中间件、服务方法与模块注册表。
- `audit`：审计日志中间件与信号钩子。
- `service_plugins`：外部第三方服务适配层（短信、支付、签名等）。

**图表来源**
- [settings.py:37-105](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L37-L105)
- [urls.py:27-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L27-L117)

**章节来源**
- [manage.py:1-22](https://github.com/lscmxlb/mall/blob/dev/back/manage.py#L1-L22)
- [settings.py:37-105](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L37-L105)
- [urls.py:27-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L27-L117)

## 核心组件
本节聚焦项目的关键基础设施组件：配置、路由、数据库路由器、多租户中间件、模块开关、REST framework 与安全中间件。

- **配置中心**：`django_project/settings.py` 定义应用列表、中间件顺序、双数据库、REST framework、会话与缓存、CORS、CSRF、静态与媒体文件路径等。
- **路由系统**：`django_project/urls.py` 聚合所有业务模块的 URL，提供根接口、管理后台、认证、用户、订单、商品、商户、工作流、工具、数据可视化等入口。
- **数据库路由器**：`django_project/db_routers.py` 的 `ControlPlaneRouter` 控制 control 库与 default 库之间的读写与迁移策略。
- **多租户中间件**：`tenants/middleware.py` 的 `TenantRoutingMiddleware` 负责域名解析、租户状态拦截、租户库切换；`ModuleSwitchMiddleware` 根据模块注册表拦截未开通模块的请求。
- **模块注册表**：`tenants/modules.py` 维护路径前缀到模块码的映射，供模块开关使用。
- **租户服务**：`tenants/services.py` 提供域名解析、连接切换、临时上下文、租户开通、模块启用判断等能力。
- **全局安全中间件**：`django_project/middleware.py` 提供全局 API 权限校验、安全头与输入校验扩展点。

**章节来源**
- [settings.py:37-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L37-L240)
- [urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)
- [db_routers.py:1-32](https://github.com/lscmxlb/mall/blob/dev/back/django_project/db_routers.py#L1-L32)
- [tenants_middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [tenants_modules.py:1-33](https://github.com/lscmxlb/mall/blob/dev/back/tenants/modules.py#L1-L33)
- [tenants_services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)
- [middleware.py:1-13](https://github.com/lscmxlb/mall/blob/dev/back/django_project/middleware.py#L1-L13)

## 架构总览
下图展示请求从进入 WSGI 到处理的核心流程，包括中间件链、路由分发、多租户库切换与数据库路由。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant WSGI as "WSGI 应用"
    participant MW as "Django 中间件链"
    participant TenantMW as "租户中间件"
    participant Router as "URL 路由器"
    participant View as "业务视图"
    participant DB as "数据库连接"
    participant AppDB as "控制库/租户库"

    Client->>WSGI: HTTP 请求
    WSGI->>MW: 依次执行中间件
    MW->>TenantMW: 域名解析与租户状态检查
    alt /console/ 平台控制台
        TenantMW->>DB: 切换到 control 库
        TenantMW-->>Client: 返回平台响应
    else 普通租户请求
        TenantMW->>DB: 切换到租户库
        TenantMW->>View: 继续处理
    end
    MW->>Router: 匹配 URL 前缀
    Router->>View: 调用具体视图
    View->>DB: ORM 查询/写入
    DB->>AppDB: 由 ControlPlaneRouter 选择库
    AppDB-->>DB: 返回结果
    DB-->>View: ORM 对象
    View-->>Client: JSON 响应
```

**图表来源**
- [settings.py:64-105](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L64-L105)
- [tenants_middleware.py:23-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L23-L85)
- [urls.py:27-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L27-L117)
- [db_routers.py:9-32](https://github.com/lscmxlb/mall/blob/dev/back/django_project/db_routers.py#L9-L32)

## 详细组件分析

### 配置中心 settings.py
`settings.py` 是 Django 项目的核心配置入口，承担以下职责：

- **应用安装**：通过 `INSTALLED_APPS` 注册平台基础应用、业务应用与插件层。
- **中间件链**：通过 `MIDDLEWARE` 注册 CORS、安全、租户路由、模块开关、会话、通用中间件、CSRF、认证、消息、点击劫持、审计日志与全局 API 权限与安全校验。
- **URL 根配置**：`ROOT_URLCONF` 指向 `django_project.urls`。
- **模板与 WSGI**：配置模板引擎、WSGI 入口。
- **数据库配置**：定义 `default`（租户平面）与 `control`（控制平面）两个数据库，并设置 `CONTROL_DB_ALIAS`、`TENANT_DB_ALIAS`、`TENANT_HOST_CACHE_TTL`。
- **测试环境开关**：`TESTING` 与 `TENANT_ROUTING_ENABLED` 控制测试环境下是否启用域名路由中间件。
- **数据库路由器**：`DATABASE_ROUTERS` 指定 `ControlPlaneRouter`。
- **REST framework**：默认认证类、权限类、分页类与页大小。
- **会话与缓存**：使用 signed cookies 存储会话，LocMemCache 作为默认缓存。
- **CORS 与 CSRF**：允许 Vite 开发服务器来源，生产可收紧。
- **国际化与时区**：中文时区、开启本地化。
- **静态与媒体文件**：配置静态资源与媒体文件根目录。

```mermaid
flowchart TD
    Start(["加载 settings.py"]) --> Apps["注册 INSTALLED_APPS"]
    Apps --> Middleware["注册 MIDDLEWARE"]
    Middleware --> URLs["设置 ROOT_URLCONF"]
    URLs --> DBs["配置 DATABASES 与控制/租户别名"]
    DBs --> Router["配置 DATABASE_ROUTERS"]
    Router --> DRF["配置 REST_FRAMEWORK"]
    DRF --> Session["配置 SESSION 与 CACHES"]
    Session --> CORS["配置 CORS 与 CSRF"]
    CORS --> Static["配置 STATIC/MEDIA"]
    Static --> End(["完成初始化"])
```

**图表来源**
- [settings.py:37-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L37-L240)

**章节来源**
- [settings.py:37-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L37-L240)

### 路由系统 urls.py
`urls.py` 作为主路由聚合器，将所有业务模块的 URL 挂载到统一前缀下，并提供根接口与管理后台入口：

- **根接口**：`index` 返回可用端点清单，便于调试与集成测试。
- **业务模块前缀**：例如 `/api/products/`、`/api/orders/`、`/api/merchants/`、`/workflow/`、`/tools/`、`/api/data-visualization/` 等。
- **认证与用户**：`/auth/` 集成 REST framework 认证页面，`/api/auth/` 对接认证模块，`/api/users/` 聚合用户相关路由。
- **多版本与扩展路由**：部分模块存在多个路由文件（如 `orders.urls_p1`、`orders.urls_p2`、`products.urls_p1`、`products.urls_p2`），用于分阶段或分场景扩展。
- **媒体文件**：在 DEBUG 模式下自动挂载媒体文件访问。

```mermaid
graph LR
    Root["根路由"] --> Admin["/admin/"]
    Root --> Auth["/auth/ 与 /api/auth/"]
    Root --> Users["/api/users/"]
    Root --> Roles["/api/roles/"]
    Root --> Audit["/api/audit/"]
    Root --> Products["/api/products/"]
    Root --> Orders["/api/orders/"]
    Root --> Batch["/api/batch/"]
    Root --> Workflow["/workflow/ 与 /api/workflow/"]
    Root --> Tools["/tools/ 与 /api/tools/"]
    Root --> DataViz["/api/data-visualization/"]
    Root --> Merchants["/api/merchants/ 与 /api/merchant/"]
    Root --> Media["/api/media/"]
    Root --> Settlement["/api/settlement/"]
    Root --> Reviews["/api/reviews/"]
    Root --> Cart["/api/cart/"]
    Root --> Brand["/api/brand/"]
    Root --> Warehouse["/api/warehouse/"]
    Root --> Express["/api/express/"]
    Root --> Notifications["/api/notifications/"]
    Root --> Plugins["/api/plugins/"]
    Root --> ServicePlugins["/api/service-plugins/"]
    Root --> Console["/console/api/"]
```

**图表来源**
- [urls.py:27-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L27-L117)

**章节来源**
- [urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)

### 数据库路由器 ControlPlaneRouter
`ControlPlaneRouter` 实现控制平面与租户平面的数据库隔离：

- **控制平面应用**：`tenants`、`console`、`service_plugins` 固定读写 control 库。
- **共享应用**：`roles`、`auth`、`contenttypes`、`authtoken` 不强制路由，运行时跟随 default；仅在 migrate 时允许在两库建表。
- **读写路由**：`db_for_read` 与 `db_for_write` 对控制平面应用返回 control 库，否则返回 None（跟随默认）。
- **迁移策略**：`allow_migrate` 确保 control 库只迁移控制平面与共享应用，tenant 库不迁移控制平面应用。

```mermaid
classDiagram
    class ControlPlaneRouter {
        +db_for_read(model, hints) string
        +db_for_write(model, hints) string
        +allow_migrate(db, app_label, model_name, hints) bool
    }
    class Settings {
        +CONTROL_DB_ALIAS
        +TENANT_DB_ALIAS
    }
    ControlPlaneRouter --> Settings : "读取别名配置"
```

**图表来源**
- [db_routers.py:1-32](https://github.com/lscmxlb/mall/blob/dev/back/django_project/db_routers.py#L1-L32)
- [settings.py:112-132](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L112-L132)

**章节来源**
- [db_routers.py:1-32](https://github.com/lscmxlb/mall/blob/dev/back/django_project/db_routers.py#L1-L32)
- [settings.py:112-132](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L112-L132)

### 多租户中间件与模块开关
多租户中间件与模块开关共同构成平台访问控制与租户隔离的核心：

- **TenantRoutingMiddleware**：
  - 检测 `TENANT_ROUTING_ENABLED`，测试环境跳过域名解析。
  - `/console/` 平台控制台请求直接切换到 control 库，并暂停审计信号。
  - 其他请求按域名解析租户，若租户未绑定则恢复基础连接；若租户已激活则切换到租户库；若处于开通中、停服或归档状态则返回错误响应。
- **ModuleSwitchMiddleware**：
  - 在租户存在的前提下，根据请求路径判断所属模块。
  - 若模块未开通，返回 403 禁止访问。
- **模块注册表**：
  - `MODULE_PATH_PREFIXES` 将路径前缀映射到模块码（如 mall、store、warehouse、media、purchase、production、finance）。
  - `module_for_path` 根据请求路径返回模块码，未映射视为平台基础能力。

```mermaid
flowchart TD
    Request["接收请求"] --> CheckConsole{"是否 /console/ ?"}
    CheckConsole -->|是| ActivateControl["切换到 control 库"]
    ActivateControl --> SuspendAudit["暂停审计信号"]
    SuspendAudit --> HandleConsole["处理平台控制台请求"]
    CheckConsole -->|否| ResolveDomain["解析域名"]
    ResolveDomain --> TenantFound{"找到租户？"}
    TenantFound -->|否| ResetConn["恢复基础连接"]
    ResetConn --> Continue["继续处理"]
    TenantFound -->|是| StatusCheck{"租户状态"}
    StatusCheck -->|active| ActivateTenant["切换到租户库"]
    ActivateTenant --> ModuleCheck["模块开关检查"]
    StatusCheck -->|provisioning/suspended/archived| BlockResponse["返回 503/410"]
    ModuleCheck --> Allowed{"模块已开通？"}
    Allowed -->|是| Continue
    Allowed -->|否| Forbidden["返回 403"]
```

**图表来源**
- [tenants_middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [tenants_modules.py:1-33](https://github.com/lscmxlb/mall/blob/dev/back/tenants/modules.py#L1-L33)

**章节来源**
- [tenants_middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [tenants_modules.py:1-33](https://github.com/lscmxlb/mall/blob/dev/back/tenants/modules.py#L1-L33)

### 租户服务与域名解析
`tenants/services.py` 提供多租户相关的服务方法：

- **域名解析**：`resolve_tenant` 按域名查找租户，使用缓存提升性能。
- **连接切换**：`activate_tenant`、`reset_tenant_connection`、`activate_control_plane` 在进程内切换默认数据库连接。
- **临时上下文**：`control_plane_db`、`tenant_db` 提供上下文管理器，在执行特定操作期间临时切换连接并在退出时恢复。
- **租户开通**：`provision_tenant` 幂等地创建租户、建库迁移、管理员账号与域名绑定。
- **模块开关**：`module_enabled`、`enabled_module_codes` 计算租户当前启用的模块集合。
- **状态变更**：`set_tenant_status` 修改租户状态并清除路由缓存。

```mermaid
sequenceDiagram
    participant MW as "TenantRoutingMiddleware"
    participant Services as "tenants.services"
    participant Cache as "缓存"
    participant DB as "连接池"

    MW->>Services: resolve_tenant(domain)
    Services->>Cache: 获取 host→tenant 缓存
    alt 命中缓存
        Cache-->>Services: tenant 或 False
    else 未命中
        Services->>DB: 查询 DomainBinding
        DB-->>Services: 返回租户
        Services->>Cache: 写入缓存 TTL
    end
    Services-->>MW: 返回租户
    MW->>Services: activate_tenant(tenant)
    Services->>DB: 关闭并重建默认连接
```

**图表来源**
- [tenants_services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)

**章节来源**
- [tenants_services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)

### 租户模型与模块注册
`tenants/models.py` 定义了多租户的核心实体：

- **Tenant**：租户编码、名称、状态、租户库名、微信配置、时间戳。
- **DomainBinding**：域名与租户关联，支持主域名标识与验证状态。
- **Subscription**：订阅记录，包含计费域名、有效期与金额。
- **ModuleRegistry**：产品模块定义，支持默认排序与排序字段。
- **TenantModule**：租户级模块开关覆盖，唯一约束保证同一租户同一模块仅一条记录。

```mermaid
erDiagram
  TENANT {
    int id PK
    string code UK
    string name
    enum status
    string db_name UK
    string wx_appid
    text wx_secret_encrypted
    timestamp created_at
    timestamp updated_at
  }

  DOMAIN_BINDING {
    int id PK
    int tenant_id FK
    string domain UK
    boolean is_primary
    boolean verified
    timestamp created_at
  }

  SUBSCRIPTION {
    int id PK
    int tenant_id FK
    string domain
    date start_date
    date end_date
    decimal amount
    enum status
    timestamp created_at
  }

  MODULE_REGISTRY {
    int id PK
    string code UK
    string name
    text description
    boolean is_default_enabled
    int sort
    timestamp created_at
  }

  TENANT_MODULE {
    int id PK
    int tenant_id FK
    int module_id FK
    boolean enabled
    timestamp updated_at
  }

  TENANT ||--o{ DOMAIN_BINDING : has
  TENANT ||--o{ SUBSCRIPTION : has
  TENANT ||--o{ TENANT_MODULE : has
  MODULE_REGISTRY ||--o{ TENANT_MODULE : defines
```

**图表来源**
- [tenants_models.py:1-126](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py#L1-L126)

**章节来源**
- [tenants_models.py:1-126](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py#L1-L126)

### REST 示例与业务模型
以用户与订单为例，说明业务应用的结构与多租户下的数据隔离方式：

- **用户视图**：`users/views.py` 提供用户列表、创建、详情、更新、删除等 REST 接口，并使用 DRF 序列化器与权限装饰器。
- **订单模型**：`orders/models.py` 定义销售渠道、订单核心字段（状态、类型、金额、支付方式、备注等），体现电商领域建模思路。

```mermaid
classDiagram
    class UserViews {
        +user_list(request) Response
        +user_create(request) Response
        +user_detail(request, pk) Response
        +user_update(request, pk) Response
        +user_delete(request, pk) Response
    }
    class Order {
        +channel
        +merchant
        +parent_order
        +order_number
        +status
        +order_type
        +total_amount
        +discount_amount
        +final_amount
        +payment_method
        +notes
        +merchant_remark
        +created_at
        +updated_at
    }
    UserViews --> Order : "业务交互示例"
```

**图表来源**
- [users_views.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L1-L76)
- [orders_models.py:1-80](https://github.com/lscmxlb/mall/blob/dev/back/orders/models.py#L1-L80)

**章节来源**
- [users_views.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L1-L76)
- [orders_models.py:1-80](https://github.com/lscmxlb/mall/blob/dev/back/orders/models.py#L1-L80)

## 依赖关系分析
项目的关键依赖包括 Django、DRF、CORS、dotenv、Redis、pytest、Selenium 与阿里云短信 SDK。这些依赖在 `requirements.txt` 中声明，支撑后端运行、跨域、环境变量加载、缓存、测试与短信服务。

```mermaid
graph TB
    Django["Django"] --> DRF["djangorestframework"]
    Django --> CORS["django-cors-headers"]
    Django --> DotEnv["python-dotenv"]
    Django --> Redis["redis"]
    Django --> Pytest["pytest"]
    Django --> Selenium["selenium"]
    Django --> AliSMS["alibabacloud-dysmsapi20170525"]
```

**图表来源**
- [requirements.txt:1-22](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt#L1-L22)

**章节来源**
- [requirements.txt:1-22](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt#L1-L22)

## 性能与可扩展性
- **域名解析缓存**：`resolve_tenant` 使用 LocMemCache 缓存域名到租户的映射，TTL 可通过 `TENANT_HOST_CACHE_TTL` 调整，降低控制库查询压力。
- **连接复用与切换**：`activate_tenant` 与 `reset_tenant_connection` 在进程内关闭并重绑连接，避免频繁打开新连接；上下文管理器确保切换后恢复。
- **模块开关无缓存**：当前模块开关查询直接访问数据库，适合高频变更但规模较小的场景；如需更高性能可引入缓存并按租户维度失效。
- **双库迁移**：`allow_migrate` 控制迁移范围，避免在租户库误迁控制平面表，保障迁移效率与正确性。
- **可扩展点**：
  - 新增业务模块：在 `settings.INSTALLED_APPS` 注册 app，在 `urls.py` 添加路由，在 `tenants.modules.MODULE_PATH_PREFIXES` 增加路径映射，在 `tenants.models.ModuleRegistry` 与 `TenantModule` 中维护模块开关。
  - 新增数据库：可在 `settings.DATABASES` 中添加新库别名，并通过 `ControlPlaneRouter.allow_migrate` 扩展迁移策略。
  - 新增中间件：在 `settings.MIDDLEWARE` 中插入，注意执行顺序（如租户中间件需在模块开关之前）。

[本节为通用建议，无需列出章节来源]

## 故障排查指南
- **测试环境无法解析租户**：确认 `TESTING` 与 `TENANT_ROUTING_ENABLED` 的设置；测试请求应走 default 库，避免触发控制库限制。
- **控制台请求写审计失败**：`/console/` 会暂停审计信号，避免控制库缺少审计表导致事务回滚；后续需考虑审计表双平面化。
- **模块未开通返回 403**：检查 `tenants.modules.MODULE_PATH_PREFIXES` 是否包含该路径前缀，以及 `TenantModule.enabled` 是否为 True。
- **域名变更后仍访问旧租户**：清理 `TENANT_HOST_CACHE_TTL` 对应的缓存键，或等待 TTL 过期；也可调用 `invalidate_tenant_cache` 主动失效。
- **租户库连接异常**：检查 `tenants.services.activate_tenant` 是否正确重绑连接，确认 `TENANT_DB_ALIAS` 与 `CONTROL_DB_ALIAS` 配置无误。
- **媒体文件无法访问**：DEBUG 模式下会自动挂载媒体文件；生产环境需配置 Web 服务器代理或 CDN。

**章节来源**
- [tenants_middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [tenants_services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)
- [settings.py:112-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L112-L240)

## 最佳实践
- **项目初始化**：
  - 通过 `manage.py` 管理命令启动，确保 `DJANGO_SETTINGS_MODULE=django_project.settings`。
  - 使用 `.env` 或环境变量注入密钥、调试开关与允许主机列表。
  - 首次运行执行迁移：`python manage.py migrate`；控制平面与租户平面迁移由路由器与 `migrate_tenant` 协同控制。
- **应用创建与组织**：
  - 每个业务领域新建 Django app，包含 `models.py`、`views.py`、`serializers.py`、`urls.py`。
  - 在 `settings.INSTALLED_APPS` 注册新 app。
  - 在 `urls.py` 挂载模块路由，遵循 `/api/<domain>/` 前缀约定。
  - 如模块需要开关控制，更新 `tenants.modules.MODULE_PATH_PREFIXES` 与 `tenants.models.ModuleRegistry`。
- **多租户设计**：
  - 使用域名作为租户识别依据，域名与租户在 `DomainBinding` 中绑定。
  - 租户库名在 `Tenant.db_name` 中定义，SQLite 下为相对 BASE_DIR 的文件名。
  - 控制平面与租户平面通过 `ControlPlaneRouter` 隔离，避免跨库数据泄漏。
- **安全与权限**：
  - 使用 DRF 的 `IsAuthenticated` 与 Token/Session 认证。
  - 全局 API 权限中间件可作为兜底校验，但建议优先在视图层使用权限装饰器。
  - 开启 CSRF 保护，必要时放宽 Vite 开发服务器的受信任来源。
- **测试与自动化**：
  - 使用 pytest 进行单元测试与集成测试。
  - 测试环境关闭域名路由中间件，避免控制库访问问题。
  - 利用 `suspend_audit()` 在测试或迁移过程中暂停审计信号，避免无关副作用。

[本节为通用建议，无需列出章节来源]

## 结论
该项目通过 Django 的多应用结构与多租户中间件实现了清晰的控制平面与租户平面分离，配合数据库路由器、模块开关与 REST framework，形成可扩展、可隔离、可治理的电商后台平台。建议在新增功能时遵循既有模式：注册应用、挂载路由、维护模块开关、使用上下文切换数据库连接，并在测试环境中谨慎处理域名解析与审计信号。

[本节为总结内容，无需列出章节来源]