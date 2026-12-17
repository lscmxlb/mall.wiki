# 业务 API 服务

> **本文引用的文件**   
> - [mall/back/django_project/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py)
> - [mall/back/django_project/settings.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py)
> - [mall/back/console/views.py](https://github.com/lscmxlb/mall/blob/dev/back/console/views.py)
> - [mall/back/authentication/views.py](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py)
> - [mall/back/users/views.py](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py)
> - [mall/back/products/views.py](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py)
> - [mall/back/orders/views.py](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py)
> - [mall/back/content/views.py](https://github.com/lscmxlb/mall/blob/dev/back/content/views.py)
> - [mall/back/storage/views.py](https://github.com/lscmxlb/mall/blob/dev/back/storage/views.py)
> - [mall/back/workflow/views.py](https://github.com/lscmxlb/mall/blob/dev/back/workflow/views.py)
> - [mall/back/merchants/views.py](https://github.com/lscmxlb/mall/blob/dev/back/merchants/views.py)
> - [mall/back/merchants/console_views.py](https://github.com/lscmxlb/mall/blob/dev/back/merchants/console_views.py)
> - [mall/back/batch/views.py](https://github.com/lscmxlb/mall/blob/dev/back/batch/views.py)
> - [mall/back/notifications/views.py](https://github.com/lscmxlb/mall/blob/dev/back/notifications/views.py)
> - [mall/back/roles/services.py](https://github.com/lscmxlb/mall/blob/dev/back/roles/services.py)
> - [mall/back/users/serializers.py](https://github.com/lscmxlb/mall/blob/dev/back/users/serializers.py)
> - [mall/back/products/serializers.py](https://github.com/lscmxlb/mall/blob/dev/back/products/serializers.py)
> - [mall/back/orders/serializers.py](https://github.com/lscmxlb/mall/blob/dev/back/orders/serializers.py)
> - [mall/back/content/storage_gateway.py](https://github.com/lscmxlb/mall/blob/dev/back/content/storage_gateway.py)
> - [mall/back/django_project/middleware/security.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/middleware/security.py)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与扩展建议](#性能与扩展建议)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
本文件面向后端业务 API 服务，围绕以下四类接口展开：
- 控制台 API：平台控制平面租户、域名、模块、订阅等管理。
- 商户控制台 API：入驻商工作台，覆盖商品、订单、结算单的行级隔离操作。
- 安全与认证 API：用户登录、登出、Token、微信小程序一键登录、CSRF 与状态检查。
- 系统服务：统一封装的分页查询、批量操作、文件上传、通知日志、审批流程等能力。

文档说明各业务域的统一封装规范、参数校验规则、数据转换逻辑，并给出分页、批量、文件上传和实时通知等高级功能的实现模式与扩展建议。

## 项目结构
Django 应用通过根 URLconf 将业务模块挂载到 `/api/*`、`/console/api/*`、`/workflow/*`、`/tools/*` 等命名空间；REST Framework 提供统一的认证、权限、分页与序列化基础能力。

```mermaid
graph TB
    Root["根 URL 配置<br/>mall/back/django_project/urls.py"] --> Auth["认证与安全<br/>authentication/views.py"]
    Root --> Console["控制台 API<br/>console/views.py"]
    Root --> Users["用户 API<br/>users/views.py"]
    Root --> Products["商品 API<br/>products/views.py"]
    Root --> Orders["订单 API<br/>orders/views.py"]
    Root --> Content["内容与媒体<br/>content/views.py"]
    Root --> Storage["存储元数据<br/>storage/views.py"]
    Root --> Merchants["入驻商 API<br/>merchants/views.py"]
    Root --> MerchantConsole["商户控制台<br/>merchants/console_views.py"]
    Root --> Batch["批量操作<br/>batch/views.py"]
    Root --> Notifications["通知日志<br/>notifications/views.py"]
    Root --> Workflow["工作流与审批<br/>workflow/views.py"]

    Settings["全局设置与中间件<br/>django_project/settings.py"] --> Root
    Security["安全中间件<br/>django_project/middleware/security.py"] --> Root
```

**图表来源**
- [mall/back/django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)
- [mall/back/django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)

**章节来源**
- [mall/back/django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)
- [mall/back/django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)

## 核心组件
- 认证与安全
  - 用户会话 + Token 双通道认证；小程序走微信 code2session 自动建号并签发 Token。
  - 控制台 API 仅接受 Token 认证，拒绝会话跨平面认证。
- 权限模型
  - 三段式权限键（如 `platform:*`、`merchant:*`、`mall:*`），结合角色、菜单、数据范围缓存。
- 统一响应
  - REST Framework Response 返回标准 JSON；分页列表统一包含 count/page/page_size/results。
- 输入校验
  - 序列化器负责字段校验；中间层对 XSS、危险扩展名、JSON 载荷进行基础过滤。
- 文件上传
  - 内容网关优先调用对象存储插件，未启用时回退本地磁盘，按租户分目录。

**章节来源**
- [mall/back/authentication/views.py:1-178](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L1-L178)
- [mall/back/console/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/console/views.py#L1-L200)
- [mall/back/roles/services.py:1-160](https://github.com/lscmxlb/mall/blob/dev/back/roles/services.py#L1-L160)
- [mall/back/content/storage_gateway.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/content/storage_gateway.py#L1-L76)
- [mall/back/django_project/middleware/security.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/django_project/middleware/security.py#L1-L200)

## 架构总览
API 请求进入 Django 后依次经过全局中间件栈：CORS、安全头、租户路由、审计、全局 API 权限、输入校验等，再进入具体业务视图。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant Django as "Django 应用"
    participant Middleware as "全局中间件"
    participant Router as "URL 路由"
    participant View as "业务视图"
    participant Service as "领域服务/ORM"

    Client->>Django: HTTP 请求
    Django->>Middleware: 执行中间件链
    Middleware-->>Django: 通过或拦截
    Django->>Router: 匹配 /api/* 或 /console/api/*
    Router->>View: 调用对应视图函数
    View->>Service: 校验参数、执行业务逻辑
    Service-->>View: 返回数据或异常
    View-->>Client: 标准 JSON 响应
```

**图表来源**
- [mall/back/django_project/settings.py:40-120](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L40-L120)
- [mall/back/django_project/urls.py:40-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L40-L117)

## 详细组件分析

### 控制台 API（平台控制平面）
控制台 API 挂载于 `/console/api/`，用于租户、域名、模块注册表、订阅等平台的管控面管理。其设计要点如下：
- 认证：强制使用 TokenAuthentication，拒绝 Session 混用，避免租户会话污染控制平面。
- 权限：沿用三段式权限键，例如 `platform:tenant:view`、`platform:tenant:create`。
- 租户生命周期：支持创建、状态切换、微信小程序凭证配置等。
- 仪表盘统计：聚合租户数量、活跃订阅、域名与模块数等指标。

```mermaid
flowchart TD
    Start(["控制台登录"]) --> Validate["校验用户名和密码"]
    Validate --> AuthOK{"认证成功？"}
    AuthOK -- "否" --> Error["返回 401/403"]
    AuthOK -- "是" --> IssueToken["签发 Token 并返回用户信息"]
    IssueToken --> Next["后续请求携带 Token"]
    Next --> PermissionCheck["三段式权限校验"]
    PermissionCheck --> TenantOps["租户 CRUD 与状态管理"]
    TenantOps --> Dashboard["仪表盘统计数据"]
```

**图表来源**
- [mall/back/console/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/console/views.py#L1-L200)

**章节来源**
- [mall/back/console/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/console/views.py#L1-L200)

### 商户控制台 API（入驻商工作台）
商户控制台 API 挂载于 `/api/merchant/`，为入驻商提供“我的商品”“我的订单”“我的结算单”等操作。关键特性：
- 权限：使用 `merchant:*` 三段式键，由 merchant_owner 角色授予。
- 行级数据隔离：所有查询以 `user.owned_merchants` 作为过滤条件。
- 状态保护：停用或待审核的入驻商只读不可写。
- 商品上架/下架：调用商城 listing 服务，幂等更新状态。
- 订单履约：确认、发货等状态机跳转受限于当前商户上下文。

```mermaid
flowchart TD
    Enter(["进入商户控制台"]) --> Scope["计算 owned_merchant_ids"]
    Scope --> FilterQuery["按 owned_merchant_ids 过滤资源"]
    FilterQuery --> CheckStatus{"商户状态已批准？"}
    CheckStatus -- "否" --> Forbidden["返回 403 不可操作"]
    CheckStatus -- "是" --> BusinessOp["执行商品/订单/结算单操作"]
    BusinessOp --> Return["返回分页结果或操作结果"]
```

**图表来源**
- [mall/back/merchants/console_views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/merchants/console_views.py#L1-L200)

**章节来源**
- [mall/back/merchants/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/merchants/views.py#L1-L200)
- [mall/back/merchants/console_views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/merchants/console_views.py#L1-L200)

### 安全与认证 API
认证与安全 API 提供：
- 用户登录：返回会话 key 与 Token，适用于浏览器与小程序。
- 登出：销毁会话。
- 当前用户信息：支持 Token 或 Session 认证。
- 登录状态检查：`/api/auth/status/`。
- CSRF Cookie：`/api/auth/csrf/`。
- 微信小程序一键登录：根据 code 获取 openid，首次自动建号，再次复用用户，签发 Token。

```mermaid
sequenceDiagram
    participant Frontend as "前端/H5/小程序"
    participant Auth as "认证视图"
    participant DB as "数据库"
    participant Wechat as "微信接口(可选)"

    Frontend->>Auth: POST /api/auth/login/
    Auth->>DB: 验证用户名密码
    DB-->>Auth: 用户对象
    Auth->>Frontend: 返回 session_key 与 token

    Frontend->>Auth: POST /api/auth/wechat/login/
    Auth->>Wechat: code2session(code, tenant)
    Wechat-->>Auth: {openid, unionid, session_key}
    Auth->>DB: 查找或创建绑定用户
    DB-->>Auth: 用户/绑定记录
    Auth->>Frontend: 返回 token 与用户信息
```

**图表来源**
- [mall/back/authentication/views.py:1-178](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L1-L178)

**章节来源**
- [mall/back/authentication/views.py:1-178](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L1-L178)

### 用户 API
用户 API 提供基本的用户注册、详情查询、更新与删除。特点：
- 注册接口允许未登录用户访问，成功后自动建立会话。
- 详情、更新、删除需要已认证用户。
- 序列化器包含角色名称展示。

```mermaid
flowchart TD
    Reg["注册 POST /api/users/"] --> Valid["序列化器校验"]
    Valid --> Save["保存用户并设置密码"]
    Save --> Login["自动登录并返回用户信息"]
    Detail["GET /api/users/{id}/"] --> Find["查询用户"]
    Find --> Serialize["序列化返回"]
    Update["PUT/PATCH /api/users/{id}/"] --> Partial["部分更新校验"]
    Delete["DELETE /api/users/{id}/"] --> Remove["删除用户"]
```

**图表来源**
- [mall/back/users/views.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L1-L76)
- [mall/back/users/serializers.py:1-45](https://github.com/lscmxlb/mall/blob/dev/back/users/serializers.py#L1-L45)

**章节来源**
- [mall/back/users/views.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L1-L76)
- [mall/back/users/serializers.py:1-45](https://github.com/lscmxlb/mall/blob/dev/back/users/serializers.py#L1-L45)

### 商品 API
商品 API 提供公开与后台的商品查询、详情、创建、更新、删除以及商城上下架操作。
- 公开端：仅展示已发布且在商城在售的商品。
- Staff 端：可按 status 筛选、排序与分页。
- SKU 维度：价格与库存基于 SKU 聚合，支持最低价/最高价、销量排序。
- 商城 Listing：调用 listings 服务完成上架/下架，幂等处理。

```mermaid
flowchart TD
    List["GET /api/products/"] --> Filter["状态/分类/价格/商户/排序"]
    Filter --> Page["分页切片"]
    Page --> Serialize["序列化商品与 SKU 信息"]

    Create["POST /api/products/"] --> Validate["SKU 与规格校验"]
    Validate --> Save["创建商品并关联分类/标签/图片"]

    OnSale["POST /api/products/{id}/listing/on_sale/"] --> Shelf["set_shelf_status('on_sale')"]
    OffSale["POST /api/products/{id}/listing/off_sale/"] --> UnShelf["set_shelf_status('off_sale')"]
```

**图表来源**
- [mall/back/products/views.py:1-180](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L180)
- [mall/back/products/serializers.py:1-160](https://github.com/lscmxlb/mall/blob/dev/back/products/serializers.py#L1-L160)

**章节来源**
- [mall/back/products/views.py:1-180](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L180)
- [mall/back/products/serializers.py:1-160](https://github.com/lscmxlb/mall/blob/dev/back/products/serializers.py#L1-L160)

### 订单 API
订单 API 提供渠道管理、订单列表、详情、创建、预览、支付与售后相关接口。关键特性：
- 行级访问控制：超管、平台侧权限键、买家本人、主理商户账号均可读取；操作需具备相应权限键。
- 拆单：主单聚合子单商品与状态；商户/管理端可见子单。
- 订单预览：计算总价、校验库存与优惠券门槛，不创建订单。
- 序列化：OrderListSerializer 与 OrderDetailSerializer 聚合商家、渠道、支付、退款、合同、收货地址等信息。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant OrderView as "订单视图"
    participant Serializer as "订单序列化器"
    participant Services as "订单服务"
    participant Warehouse as "仓库服务"

    Client->>OrderView: GET /api/orders/?page&page_size&status
    OrderView->>OrderView: 行级权限过滤
    OrderView->>Serializer: 序列化为列表
    Serializer-->>Client: 分页结果

    Client->>OrderView: POST /api/orders/preview/
    OrderView->>Warehouse: available_stock(sku)
    Warehouse-->>OrderView: 可用库存
    OrderView->>OrderView: 计算总额与优惠券折扣
    OrderView-->>Client: 预览结果或错误集合

    Client->>OrderView: POST /api/orders/
    OrderView->>Services: 创建订单并锁定库存
    Services-->>OrderView: 返回订单详情
    OrderView-->>Client: 201 订单详情
```

**图表来源**
- [mall/back/orders/views.py:1-220](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L1-L220)
- [mall/back/orders/serializers.py:1-180](https://github.com/lscmxlb/mall/blob/dev/back/orders/serializers.py#L1-L180)

**章节来源**
- [mall/back/orders/views.py:1-220](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L1-L220)
- [mall/back/orders/serializers.py:1-180](https://github.com/lscmxlb/mall/blob/dev/back/orders/serializers.py#L1-L180)

### 内容与文件上传
内容 API 提供分类树、标签管理与媒体文件上传。文件上传采用存储网关：
- 优先调用阿里云 OSS 插件，返回 external_url 与 storage_key。
- 未启用插件时回退本地存储，按租户编码分目录。
- 限制文件大小与类型，空文件与超大文件直接拒绝。

```mermaid
flowchart TD
    Upload["POST /api/content/media/upload/"] --> ValidateFile["校验文件存在/大小/类型"]
    ValidateFile --> PluginCheck{"OSS 插件启用？"}
    PluginCheck -- "是" --> CallPlugin["调用 service_plugins.upload"]
    CallPlugin --> StoreMedia["写入 MediaFile(external_url/storage_key)"]
    PluginCheck -- "否" --> LocalStore["本地存储 MEDIA_ROOT/tenants/<code>/..."]
    LocalStore --> StoreMedia
    StoreMedia --> Return["返回媒体元数据"]
```

**图表来源**
- [mall/back/content/views.py:1-203](https://github.com/lscmxlb/mall/blob/dev/back/content/views.py#L1-L203)
- [mall/back/content/storage_gateway.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/content/storage_gateway.py#L1-L76)

**章节来源**
- [mall/back/content/views.py:1-203](https://github.com/lscmxlb/mall/blob/dev/back/content/views.py#L1-L203)
- [mall/back/content/storage_gateway.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/content/storage_gateway.py#L1-L76)

### 存储元数据 API
存储元数据 API 提供文件的增删查，主要用于管理端查看存储类型与记录。注意：
- 该视图与 content.views.media_upload 的职责不同：前者管理 File 模型元数据，后者上传媒体并持久化文件。
- 所有操作需管理员权限。

**章节来源**
- [mall/back/storage/views.py:1-40](https://github.com/lscmxlb/mall/blob/dev/back/storage/views.py#L1-L40)

### 工作流与审批
工作流 API 提供审批流程与记录的查询，以及提交审批的流程入口。关键点：
- 流程列表与详情：返回启用的流程定义。
- 记录列表与详情：按内容类型与对象 ID 追踪审批状态。
- 提交审批：校验是否已有记录，创建 ApprovalRecord 与 Assignment，并写入日志。

```mermaid
flowchart TD
    Submit["POST /workflow/submit_for_approval/"] --> ValidateCT["校验 ContentType 与 Object"]
    ValidateCT --> CheckExisting{"是否存在审批记录？"}
    CheckExisting -- "是" --> Conflict["返回 400 冲突"]
    CheckExisting -- "否" --> CreateFlow["选择默认流程"]
    CreateFlow --> CreateRecord["创建 ApprovalRecord"]
    CreateRecord --> CreateAssignment["创建第一个节点分配"]
    CreateAssignment --> LogAction["写入 ApprovalLog"]
    LogAction --> Success["返回成功"]
```

**图表来源**
- [mall/back/workflow/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/workflow/views.py#L1-L200)

**章节来源**
- [mall/back/workflow/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/workflow/views.py#L1-L200)

### 批量操作
批量操作 API 支持对多个对象执行删除、启用、禁用等动作，并记录每条操作的执行结果：
- 支持模型映射：products、articles、orders、users。
- 逐条处理并记录成功/失败，便于审计与重试。
- 操作类型与模型需在白名单内，否则拒绝。

```mermaid
flowchart TD
    Execute["POST /api/batch/execute/"] --> ValidateType["校验 operation_type/model_name/object_ids"]
    ValidateType --> MapModel["映射模型与 ContentType"]
    MapModel --> CreateOp["创建 BatchOperation"]
    CreateOp --> Loop["遍历 object_ids"]
    Loop --> DoOp["delete/enable/disable"]
    DoOp --> RecordItem["记录 BatchOperationItem 状态"]
    RecordItem --> Aggregate["汇总成功/失败计数"]
    Aggregate --> Return["返回批量操作结果"]
```

**图表来源**
- [mall/back/batch/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/batch/views.py#L1-L200)

**章节来源**
- [mall/back/batch/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/batch/views.py#L1-L200)

### 通知日志
通知日志 API 提供短信与邮件发送日志的查询，支持按手机号/邮箱与状态筛选，并分页返回。

**章节来源**
- [mall/back/notifications/views.py:1-52](https://github.com/lscmxlb/mall/blob/dev/back/notifications/views.py#L1-L52)

## 依赖关系分析
- 全局设置
  - REST Framework 默认认证类为 Token 与 Session，默认权限 IsAuthenticated，默认分页 PageNumberPagination，默认页大小 20。
  - 中间件链包括 CORS、Security、TenantRouting、ModuleSwitch、Session、Common、Csrf、Auth、Messages、XFrameOptions、Audit Logging、GlobalAPIPermission、Security、InputValidation。
- 权限与数据范围
  - roles.services 提供权限键计算、菜单展开、数据范围档位、部门子树等能力，并通过缓存加速。
- 业务依赖
  - products 依赖 listings 与 warehouse 服务。
  - orders 依赖 services、warehouse 与 payment/refund 模型。
  - content 依赖 storage_gateway 与 service_plugins。

```mermaid
graph LR
    Settings["settings.py"] --> DRF["REST Framework 配置"]
    Settings --> Middleware["中间件链"]
    Roles["roles/services.py"] --> Views["各业务视图"]
    Products["products/views.py"] --> Listings["listings/services.py"]
    Products --> Warehouse["warehouse/services.py"]
    Orders["orders/views.py"] --> OrderServices["orders/services.py"]
    Orders --> Warehouse
    Content["content/views.py"] --> StorageGateway["content/storage_gateway.py"]
    StorageGateway --> ServicePlugins["service_plugins"]
```

**图表来源**
- [mall/back/django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [mall/back/roles/services.py:1-160](https://github.com/lscmxlb/mall/blob/dev/back/roles/services.py#L1-L160)
- [mall/back/products/views.py:1-180](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L180)
- [mall/back/orders/views.py:1-220](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L1-L220)
- [mall/back/content/storage_gateway.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/content/storage_gateway.py#L1-L76)

**章节来源**
- [mall/back/django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [mall/back/roles/services.py:1-160](https://github.com/lscmxlb/mall/blob/dev/back/roles/services.py#L1-L160)

## 性能与扩展建议
- 分页与查询优化
  - 所有列表接口应返回分页结构；使用 select_related/prefetch_related 减少 N+1 查询。
  - 对高频筛选字段建立索引；复杂排序与聚合考虑物化视图或异步报表。
- 缓存策略
  - 权限键与菜单使用版本化缓存，变更时整体失效，避免越权。
  - 热点商品、分类、标签可引入 Redis 缓存。
- 并发与事务
  - 下单、支付、退款等敏感操作使用事务包裹，确保一致性。
  - 批量操作建议改为任务队列异步执行，避免长事务阻塞。
- 文件上传
  - 生产环境优先启用对象存储插件；限制并发上传与最大连接数。
  - 对大文件采用分片上传与断点续传。
- 安全加固
  - 生产环境关闭 DEBUG，严格配置 ALLOWED_HOSTS、SECRET_KEY。
  - 开启 CSP、X-Content-Type-Options、X-Frame-Options 等安全头。
  - 对所有外部输入做长度与类型校验，避免注入与 XSS。
- 扩展开发模板
  - 新增 API 遵循：URL 路由 -> 视图函数 -> 序列化器 -> 领域服务 -> ORM/第三方服务。
  - 统一返回格式：成功返回数据体，失败返回带 message/error 的标准错误体。
  - 权限校验使用三段式键，配合 require_permission 装饰器。
  - 分页统一使用 page/page_size/results/count。

[本节为通用指导，无需特定源码引用]

## 故障排查指南
- 认证失败
  - 控制台 API 仅接受 Token；若返回无权限，检查 Token 是否正确携带且具备 platform:* 权限。
  - 小程序登录失败：检查 code 有效性、租户 wx_appid/wx_secret 是否配置。
- 权限不足
  - 检查用户的角色与菜单 permission_key 是否授予；必要时调用 invalidate_permissions 刷新缓存。
- 订单不可见
  - 非超管与非商户运营只能查看自己的订单；商户账户需拥有对应商户的主理权限。
- 文件上传失败
  - 检查文件大小、类型与 OSS 插件配置；未启用插件时确认本地存储路径权限。
- 批量操作部分失败
  - 查看 BatchOperationItem 的错误消息，定位失败对象与原因；必要时单独重试。

**章节来源**
- [mall/back/console/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/console/views.py#L1-L200)
- [mall/back/authentication/views.py:1-178](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L1-L178)
- [mall/back/roles/services.py:1-160](https://github.com/lscmxlb/mall/blob/dev/back/roles/services.py#L1-L160)
- [mall/back/orders/views.py:1-220](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L1-L220)
- [mall/back/content/storage_gateway.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/content/storage_gateway.py#L1-L76)
- [mall/back/batch/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/batch/views.py#L1-L200)

## 结论
本项目以 Django + REST Framework 为基础，构建了平台控制台、商户工作台、认证安全、订单与商品、内容与存储、工作流与审批、批量操作与通知日志等业务 API。其统一封装体现在：
- 三段式权限键与角色菜单缓存；
- 统一分页结构与序列化器契约；
- 行级数据隔离与状态机约束；
- 文件上传的对象存储优先与本地降级；
- 全局中间件的安全防护与输入校验。

在生产环境中，应进一步强化缓存、任务队列、对象存储与监控告警，保证高可用与可扩展性。