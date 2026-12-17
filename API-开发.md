# API 开发

> **本文引用的文件**   
> - [mall/back/django_project/settings.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py)
> - [mall/back/django_project/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py)
> - [mall/back/users/views.py](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py)
> - [mall/back/users/serializers.py](https://github.com/lscmxlb/mall/blob/dev/back/users/serializers.py)
> - [mall/back/users/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/users/urls.py)
> - [mall/back/products/views.py](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py)
> - [mall/back/products/serializers.py](https://github.com/lscmxlb/mall/blob/dev/back/products/serializers.py)
> - [mall/back/products/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/products/urls.py)
> - [mall/back/orders/views.py](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py)
> - [mall/back/orders/services.py](https://github.com/lscmxlb/mall/blob/dev/back/orders/services.py)
> - [mall/back/core/services.py](https://github.com/lscmxlb/mall/blob/dev/back/core/services.py)
> - [mall/back/workflow/views_api.py](https://github.com/lscmxlb/mall/blob/dev/back/workflow/views_api.py)
> - [mall/back/data_visualization/views.py](https://github.com/lscmxlb/mall/blob/dev/back/data_visualization/views.py)
> - [mall/back/tools/views_api.py](https://github.com/lscmxlb/mall/blob/dev/back/tools/views_api.py)
> - [mall/back/roles/services.py](https://github.com/lscmxlb/mall/blob/dev/back/roles/services.py)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：API 规范与最佳实践清单](#附录api-规范与最佳实践清单)

## 引言
本指南面向基于 Django REST Framework（DRF）的 RESTful API 开发，结合仓库中的用户、商品、订单、工作流、数据可视化、工具等模块，系统化说明以下主题：
- DRF 序列化器设计模式、视图集使用与函数式视图的最佳实践。
- 服务层职责划分与业务逻辑封装方法。
- API 设计规范：URL 命名约定、HTTP 状态码、错误响应格式。
- 分页、过滤、搜索等通用能力的实现方式。
- API 测试策略与文档、调试工具建议。
- API 安全与性能优化要点。

该仓库采用“多应用 + 多 URL 路由”的组织方式，既有传统的 `@api_view` 函数式视图，也有基于 `viewsets.ModelViewSet` 的视图集；业务逻辑下沉到 `services.py`，并通过中间件、权限服务、缓存与数据库双平面进行工程化支撑。

## 项目结构
后端位于 `mall/back`，以 Django 应用为边界组织代码，根路由由 `django_project/urls.py` 统一分发到各业务应用的 `urls.py`。典型路径包括：
- `/api/users/`：用户管理。
- `/api/products/`：商品管理与商城上架。
- `/api/orders/`：下单、预览、支付、售后、渠道等。
- `/workflow/` 与 `/api/workflow/`：审批流程。
- `/api/data-visualization/`：仪表盘与图表配置。
- `/tools/` 与 `/api/tools/`：定时任务与执行日志。
- `/console/api/`：平台控制台。

```mermaid
graph TB
    Root["根路由<br/>django_project/urls.py"] --> Users["用户模块<br/>users/urls.py, views.py"]
    Root --> Products["商品模块<br/>products/urls.py, views.py"]
    Root --> Orders["订单模块<br/>orders/urls_*.py, views.py, services.py"]
    Root --> Workflow["工作流<br/>workflow/views_api.py"]
    Root --> DataViz["数据可视化<br/>data_visualization/views.py"]
    Root --> Tools["工具与运维<br/>tools/views_api.py"]
    Settings["全局设置<br/>django_project/settings.py"] --> Root
```

**图示来源**
- [mall/back/django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)
- [mall/back/users/urls.py:1-10](https://github.com/lscmxlb/mall/blob/dev/back/users/urls.py#L1-L10)
- [mall/back/products/urls.py:1-18](https://github.com/lscmxlb/mall/blob/dev/back/products/urls.py#L1-L18)

**章节来源**
- [mall/back/django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)

## 核心组件
本节从 API 视角梳理关键能力与对应源码位置。

### 认证与权限
- 全局默认认证类包含 Token 与 Session 两种机制。
- 全局默认权限为已登录用户。
- 角色与菜单权限通过三段式权限键计算并缓存，支持库维度隔离与版本化失效。

**章节来源**
- [mall/back/django_project/settings.py:201-220](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L201-L220)
- [mall/back/roles/services.py:1-220](https://github.com/lscmxlb/mall/blob/dev/back/roles/services.py#L1-L220)

### 序列化器设计模式
- 用户模块提供读序列化和写序列化分离：读取返回扩展字段（如角色名），创建时单独处理密码写入。
- 商品模块按“只读展示”和“写入契约”分离：SkuSerializer/ProductSerializer 用于输出，ProductCreateSerializer/SkuWriteSerializer 用于输入校验与复杂创建逻辑。
- 序列化器中大量使用 `SerializerMethodField` 暴露衍生字段（价格区间、库存、是否推荐、商家信息等）。

**章节来源**
- [mall/back/users/serializers.py:1-45](https://github.com/lscmxlb/mall/blob/dev/back/users/serializers.py#L1-L45)
- [mall/back/products/serializers.py:1-218](https://github.com/lscmxlb/mall/blob/dev/back/products/serializers.py#L1-L218)

### 视图与路由
- 用户模块采用函数式视图，REST 风格资源路由。
- 商品模块同样采用函数式视图，但扩展了“商城上架/下架”“分类/图片”等业务动作。
- 数据可视化模块采用 DRF 视图集，对 Dashboard 等实体提供标准 CRUD，并在 retrieve 中加入字符串转义防护。

**章节来源**
- [mall/back/users/views.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L1-L76)
- [mall/back/users/urls.py:1-10](https://github.com/lscmxlb/mall/blob/dev/back/users/urls.py#L1-L10)
- [mall/back/products/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L200)
- [mall/back/products/urls.py:1-18](https://github.com/lscmxlb/mall/blob/dev/back/products/urls.py#L1-L18)
- [mall/back/data_visualization/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/data_visualization/views.py#L1-L200)

### 服务层与领域逻辑
- 订单服务层集中实现状态机、拆单聚合、库存锁定、结算台账钩子、主单同步等核心业务。
- 统一编号服务在事务内取号，避免并发重复号。
- 权限服务负责 RBAC 权限键集合、数据范围、部门树等计算，并提供版本化缓存。

**章节来源**
- [mall/back/orders/services.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/services.py#L1-L200)
- [mall/back/core/services.py:1-31](https://github.com/lscmxlb/mall/blob/dev/back/core/services.py#L1-L31)
- [mall/back/roles/services.py:1-220](https://github.com/lscmxlb/mall/blob/dev/back/roles/services.py#L1-L220)

## 架构总览
下图展示一次“商品列表查询”的典型请求链路：客户端经根路由进入产品模块，视图层完成过滤、排序、分页后返回序列化结果。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant Root as "根路由<br/>django_project/urls.py"
    participant ProductUrls as "产品路由<br/>products/urls.py"
    participant ProductViews as "产品视图<br/>products/views.py"
    participant DB as "数据库"
    participant Serializer as "序列化器<br/>products/serializers.py"

    Client->>Root: GET /api/products/?q=...&category_id=...
    Root->>ProductUrls: include('products.urls')
    ProductUrls->>ProductViews: product_list(request)
    ProductViews->>DB: 查询商品(含筛选、排序、分页)
    DB-->>ProductViews: 商品查询集
    ProductViews->>Serializer: 序列化商品列表
    Serializer-->>ProductViews: 序列化数据
    ProductViews-->>Client: {count, page, page_size, results}
```

**图示来源**
- [mall/back/django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)
- [mall/back/products/urls.py:1-18](https://github.com/lscmxlb/mall/blob/dev/back/products/urls.py#L1-L18)
- [mall/back/products/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L200)
- [mall/back/products/serializers.py:1-218](https://github.com/lscmxlb/mall/blob/dev/back/products/serializers.py#L1-L218)

## 详细组件分析

### 用户模块 API
用户模块提供用户列表、注册、详情、更新、删除等接口。注册接口允许未登录访问，成功后自动登录并设置会话过期时间。

- URL 设计：
  - 列表：`GET /api/users/`
  - 注册：`POST /api/users/create/`
  - 详情：`GET /api/users/<id>/`
  - 更新：`PUT/PATCH /api/users/<id>/update/`
  - 删除：`DELETE /api/users/<id>/delete/`

- 认证与权限：
  - 列表、详情、更新、删除默认要求已认证。
  - 注册接口开放给未登录用户。

- 错误处理：
  - 不存在返回 404。
  - 参数无效返回 400。
  - 删除成功返回 204。

```mermaid
flowchart TD
    Start(["请求进入用户接口"]) --> Auth{"是否已认证?"}
    Auth -->|否且为注册| Create["调用注册序列化器"]
    Auth -->|是| Action{"操作类型"}
    Create --> Valid{"序列化有效?"}
    Valid -->|是| Save["保存用户并登录"]
    Valid -->|否| Return400["返回400"]
    Save --> Return201["返回201"]
    Action -->|详情| Detail["获取用户或返回404"]
    Action -->|更新| Update["序列化校验并保存"]
    Action -->|删除| Delete["删除用户返回204"]
    Detail --> End(["结束"])
    Update --> End
    Delete --> End
    Return400 --> End
    Return201 --> End
```

**图示来源**
- [mall/back/users/views.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L1-L76)
- [mall/back/users/urls.py:1-10](https://github.com/lscmxlb/mall/blob/dev/back/users/urls.py#L1-L10)

**章节来源**
- [mall/back/users/views.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L1-L76)
- [mall/back/users/urls.py:1-10](https://github.com/lscmxlb/mall/blob/dev/back/users/urls.py#L1-L10)

### 商品模块 API
商品模块提供商品 CRUD、商城上架/下架、分类、图片管理等能力。商品列表支持标题搜索、分类筛选、商家筛选、价格区间筛选、排序与分页。

- URL 设计：
  - 列表/创建：`/api/products/`
  - 详情/更新/删除：`/api/products/<id>/`
  - 商城相关：`/api/products/<id>/listing/on-sale/`、`/api/products/<id>/listing/off-sale/`
  - 分类与图片：`/api/products/categories/`、`/api/products/<product_id>/images/...`

- 过滤与搜索：
  - 公开端仅显示已发布且在商城在售的商品；管理员可控制可见状态。
  - 支持 `title`/`q`、`category_id`、`merchant_id`、`min_price`、`max_price`、`ordering`、`page`、`page_size`。

- 序列化器：
  - 输出字段包含 SKU 规格、库存、价格区间、商家信息、是否推荐等。
  - 创建时使用 `ProductCreateSerializer` 校验并生成默认 SKU。

```mermaid
flowchart TD
    ListStart["商品列表请求"] --> BuildQS["构建查询集"]
    BuildQS --> FilterStatus{"是否为管理员?"}
    FilterStatus -->|是| StaffFilter["可选按status过滤"]
    FilterStatus -->|否| PublicFilter["仅published且on_sale"]
    StaffFilter --> Search["按标题/分类/商家/价格过滤"]
    PublicFilter --> Search
    Search --> OrderBy["按price/sales/created_at排序"]
    OrderBy --> Paginate["分页"]
    Paginate --> Serialize["序列化并返回{count,page,page_size,results}"]
```

**图示来源**
- [mall/back/products/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L200)

**章节来源**
- [mall/back/products/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L200)
- [mall/back/products/serializers.py:1-218](https://github.com/lscmxlb/mall/blob/dev/back/products/serializers.py#L1-L218)
- [mall/back/products/urls.py:1-18](https://github.com/lscmxlb/mall/blob/dev/back/products/urls.py#L1-L18)

### 订单模块 API与服务层
订单模块的视图层负责认证、权限、序列化与参数校验；核心业务逻辑集中在服务层：
- 状态机：定义合法状态转移，记录日志与历史，触发结算台账。
- 拆单：购物车含多商家时自动拆分为主单与子单，主单作为聚合容器。
- 库存：下单锁定、支付出库、取消释放、退货回库，统一通过仓储服务落流水。
- 编号：通过统一编号服务在事务内取号，避免重复。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant OrderViews as "订单视图<br/>orders/views.py"
    participant OrderServices as "订单服务层<br/>orders/services.py"
    participant NumberService as "统一编号服务<br/>core/services.py"
    participant Warehouse as "仓储服务"
    participant DB as "数据库"

    Client->>OrderViews: POST /api/orders/ (创建订单)
    OrderViews->>OrderViews: 校验请求体
    OrderViews->>OrderServices: create_order(items, channel, receiver,...)
    OrderServices->>NumberService: next_number('sale_order')
    NumberService->>DB: 事务内取号
    DB-->>NumberService: 唯一订单号
    OrderServices->>OrderServices: 计价、分组、拆单
    OrderServices->>Warehouse: record_movement(sale_lock)
    Warehouse->>DB: 写入库存流水
    OrderServices->>DB: 持久化订单、订单项、日志
    OrderServices-->>OrderViews: 返回订单详情
    OrderViews-->>Client: 201 Created
```

**图示来源**
- [mall/back/orders/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L1-L200)
- [mall/back/orders/services.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/services.py#L1-L200)
- [mall/back/core/services.py:1-31](https://github.com/lscmxlb/mall/blob/dev/back/core/services.py#L1-L31)

**章节来源**
- [mall/back/orders/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L1-L200)
- [mall/back/orders/services.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/services.py#L1-L200)
- [mall/back/core/services.py:1-31](https://github.com/lscmxlb/mall/blob/dev/back/core/services.py#L1-L31)

### 工作流与数据可视化 API
- 工作流 API 提供审批流程与记录的查询，包含权限判断与 403 返回。
- 数据可视化模块使用视图集提供仪表盘、图表配置、指标、规则管理，并对字符串字段做 HTML 转义防护；图表数据查询支持缓存与聚合服务。

```mermaid
classDiagram
    class DashboardViewSet {
        +permission_classes
        +get_queryset()
        +retrieve(request,*args,**kwargs)
        +perform_create(serializer)
        +_escape_strings(data)
    }
    class ChartConfigViewSet {
        +permission_classes
        +get_queryset()
    }
    class DataMetricViewSet {
        +permission_classes
        +get_queryset()
    }
    class VisualizationRuleViewSet {
        +permission_classes
        +get_queryset()
    }
```

**图示来源**
- [mall/back/data_visualization/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/data_visualization/views.py#L1-L200)

**章节来源**
- [mall/back/workflow/views_api.py:1-109](https://github.com/lscmxlb/mall/blob/dev/back/workflow/views_api.py#L1-L109)
- [mall/back/data_visualization/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/data_visualization/views.py#L1-L200)

### 工具与运维 API
工具模块提供定时任务列表、任务详情、执行日志、Worker 状态等管理能力，所有接口均要求认证，并通过权限检查控制访问。

**章节来源**
- [mall/back/tools/views_api.py:1-146](https://github.com/lscmxlb/mall/blob/dev/back/tools/views_api.py#L1-L146)

## 依赖关系分析
- 路由依赖：根路由集中引入各应用路由，便于统一入口与站点索引。
- 视图依赖：
  - 商品视图依赖商品模型、内容媒体、商城 listing 服务。
  - 订单视图依赖订单模型、序列化器、权限服务与订单服务层。
- 服务依赖：
  - 订单服务依赖仓储服务、结算服务、统一编号服务。
  - 权限服务依赖角色、菜单、部门模型，并使用缓存维护权限键与数据范围。
- 全局设置依赖：
  - DRF 认证、权限、分页默认配置。
  - 中间件链包含租户路由、审计日志、全局 API 权限、输入校验与安全中间件。

```mermaid
graph LR
    Settings["settings.py"] --> Middleware["中间件链"]
    Settings --> DRF["DRF 配置"]
    Urls["django_project/urls.py"] --> Apps["各业务应用路由"]
    Apps --> Views["视图层"]
    Views --> Services["服务层"]
    Services --> Models["模型层"]
    Services --> External["仓储/结算/外部网关"]
```

**图示来源**
- [mall/back/django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [mall/back/django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)
- [mall/back/orders/services.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/services.py#L1-L200)

**章节来源**
- [mall/back/django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [mall/back/django_project/urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)

## 性能考虑
- 查询优化：
  - 商品列表使用 `select_related` 与 `prefetch_related` 减少 N+1 查询。
  - 订单列表/详情使用 `select_related` 与 `prefetch_related` 预加载关联对象。
- 缓存：
  - 数据可视化图表数据查询使用缓存，键包含时间范围、过滤器、维度与指标。
  - 权限键与数据范围使用进程级缓存并按库维度隔离，变更时版本号递增使全部缓存失效。
- 分页：
  - DRF 默认启用 `PageNumberPagination`，PAGE_SIZE 为 20；部分自定义列表仍手动分页并返回 `{count, page, page_size, results}`。
- 并发与一致性：
  - 订单状态变更与日志写入在事务中执行。
  - 统一编号服务使用 `select_for_update` 保证并发取号不重复。

[本节为通用性能讨论，不直接分析具体文件]

## 故障排查指南
- 常见 HTTP 状态码：
  - 400：参数无效、业务校验失败（如商品被引用不可删除、无规格商品未提供价格）。
  - 403：权限不足（如查看审批记录、定时任务日志等）。
  - 404：资源不存在（用户、商品、订单等）。
  - 201：创建成功。
  - 204：删除成功。
  - 500：服务器内部错误（部分接口捕获异常返回 500）。
- 调试建议：
  - 查看 DRF 默认错误响应格式，确认前端解析字段。
  - 开启 DEBUG 与 CORS 配置以配合本地前端开发。
  - 使用审计中间件与日志中间件观察请求与权限判断。
  - 对复杂业务（如订单创建）在服务层加日志，定位状态机流转与库存流水。

**章节来源**
- [mall/back/users/views.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L1-L76)
- [mall/back/products/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L200)
- [mall/back/workflow/views_api.py:1-109](https://github.com/lscmxlb/mall/blob/dev/back/workflow/views_api.py#L1-L109)
- [mall/back/tools/views_api.py:1-146](https://github.com/lscmxlb/mall/blob/dev/back/tools/views_api.py#L1-L146)

## 结论
本项目在后端实现了较为完整的 RESTful API 体系：以 Django 应用为边界，根路由统一接入；视图层承担参数校验、权限控制与序列化；服务层封装订单状态机、拆单、库存与结算等核心业务；权限系统通过 RBAC 三段式键与版本化缓存提升性能与一致性。整体架构清晰，适合继续演进为更多视图集与标准化 API 规范。

[本节为总结性内容，不直接分析具体文件]

## 附录：API 规范与最佳实践清单
- URL 命名约定：
  - 使用小写字母与连字符分隔名词，资源路径以 `/api/模块/` 前缀区分。
  - 动词不作为 URL 的一部分，操作通过 HTTP 方法与细粒度资源路径表达（例如 `/listing/on-sale/`、`/listing/off-sale/`）。
- HTTP 方法语义：
  - GET 读取、POST 创建、PUT/PATCH 更新、DELETE 删除。
- HTTP 状态码使用：
  - 200 成功返回数据。
  - 201 创建成功。
  - 204 删除成功。
  - 400 参数或业务校验失败。
  - 403 权限不足。
  - 404 资源不存在。
  - 500 服务器内部错误。
- 错误响应格式：
  - 优先使用 `{'error': '描述'}` 或序列化器错误对象，保持字段稳定。
- 分页、过滤、搜索：
  - 统一使用 `page`、`page_size`；列表返回 `count`、`page`、`page_size`、`results`。
  - 过滤参数建议使用小写下划线命名（如 `category_id`、`merchant_id`、`min_price`、`max_price`）。
  - 搜索可使用 `q` 或 `title`。
- 认证与权限：
  - 默认要求已认证；敏感接口显式声明权限类。
  - 使用三段式权限键与缓存提升性能，变更时统一失效。
- API 版本控制策略：
  - 当前仓库未使用 URL 版本前缀（如 `/api/v1/`）。建议在根路由引入版本化子路由，将新行为迁移至 `/api/v2/`，旧接口保留兼容期。
- 文档与调试：
  - 可使用 DRF 内置 browsable API 与 Swagger/OpenAPI 插件生成文档。
  - 借助站点索引根路由快速查看可用端点。
  - 本地开发阶段启用 CORS 与 CSRF 信任源，便于前后端联调。
- 安全考虑：
  - 对用户输入进行校验与转义（数据可视化模块已在 retrieve 中对字符串进行 HTML 转义）。
  - 使用全局 API 权限中间件与输入校验中间件增强安全性。
  - 生产环境关闭 DEBUG，严格配置 ALLOWED_HOSTS、CORS 白名单与 CSP。
- 性能优化：
  - 使用 `select_related`/`prefetch_related` 减少 N+1。
  - 对高频查询引入缓存（如权限、图表数据）。
  - 使用事务保护关键业务（订单状态、编号生成）。
  - 合理分页与限制单次返回量。

[本节为通用指导，不直接分析具体文件]