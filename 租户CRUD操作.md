# 租户CRUD操作

> **本文引用的文件**   
> - [models.py](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py)
> - [services.py](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py)
> - [middleware.py](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py)
> - [modules.py](https://github.com/lscmxlb/mall/blob/dev/back/tenants/modules.py)
> - [admin.py](https://github.com/lscmxlb/mall/blob/dev/back/tenants/admin.py)
> - [apps.py](https://github.com/lscmxlb/mall/blob/dev/back/tenants/apps.py)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与扩展性](#性能与扩展性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：API接口规范与错误处理](#附录api接口规范与错误处理)

## 引言
本文件聚焦于“租户”在控制平面的完整生命周期管理，包括创建、查询、更新和删除的实现思路与边界。仓库中已实现的核心能力集中在 Django 的 `tenants` 应用内：数据模型、服务层方法、域名解析与数据库切换中间件、模块开关映射等。需要特别说明的是：当前代码库并未暴露统一的 RESTful “租户 CRUD API”，也没有前端表单页面；实际的租户创建流程通过服务方法和命令行命令完成，状态变更通过服务方法完成，列表展示可通过 Django Admin 或平台控制台扩展。

因此，本文对“createTenant API”“表单验证规则”“成功反馈机制”“懒加载分页”“批量操作与撤销”等内容，将基于现有后端能力给出可落地的设计建议，并明确哪些是已有实现、哪些是待实现内容。

## 项目结构
`tenants` 应用采用“模型 + 服务 + 中间件”的分层组织方式：
- 模型层定义租户、域名绑定、订阅、产品模块及租户模块开关。
- 服务层提供域名解析、数据库切换、租户开通、模块开关判断、状态变更等原子能力。
- 中间件负责按域名路由到对应租户库，并在非 active 状态下拦截请求。
- 模块路径映射为“按模块开关拦截”提供依据。

```mermaid
graph TB
    A["请求进入<br/>Django 中间件链"] --> B["TenantRoutingMiddleware<br/>域名解析与租户库切换"]
    B --> C{"租户存在？"}
    C -->|否| D["回退基础连接<br/>返回响应"]
    C -->|是| E{"状态=active？"}
    E -->|否| F["直接返回拦截响应<br/>503/410"]
    E -->|是| G["ModuleSwitchMiddleware<br/>按模块开关拦截"]
    G --> H["业务视图/控制器"]
```

图示来源
- [middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)

章节来源
- [apps.py:1-6](https://github.com/lscmxlb/mall/blob/dev/back/tenants/apps.py#L1-L6)
- [middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [modules.py:1-33](https://github.com/lscmxlb/mall/blob/dev/back/tenants/modules.py#L1-L33)

## 核心组件
本节梳理与租户 CRUD 最相关的模型与服务方法，并说明它们如何支撑“增删改查”。

### 数据模型
- Tenant：租户主记录，包含编码、名称、状态、数据库名、微信小程序配置、时间戳等。
- DomainBinding：域名绑定，用于按域名解析租户，支持主域名标记与校验状态。
- Subscription：订阅记录，按年计费，关联租户与计费域名。
- ModuleRegistry：产品模块注册表，决定默认是否开启。
- TenantModule：租户级模块覆盖开关，唯一约束保证同一租户同一模块只有一条覆盖。

```mermaid
erDiagram
  TENANT {
    string code PK
    string name
    string status
    string db_name
    string wx_appid
    text wx_secret_encrypted
    datetime created_at
    datetime updated_at
  }

  DOMAIN_BINDING {
    int id PK
    string domain UK
    boolean is_primary
    boolean verified
    datetime created_at
    string tenant_code FK
  }

  SUBSCRIPTION {
    int id PK
    string domain
    date start_date
    date end_date
    decimal amount
    string status
    datetime created_at
    string tenant_code FK
  }

  MODULE_REGISTRY {
    string code PK
    string name
    text description
    boolean is_default_enabled
    int sort
    datetime created_at
  }

  TENANT_MODULE {
    int id PK
    boolean enabled
    datetime updated_at
    string tenant_code FK
    string module_code FK
  }

  TENANT ||--o{ DOMAIN_BINDING : "domains"
  TENANT ||--o{ SUBSCRIPTION : "subscriptions"
  TENANT ||--o{ TENANT_MODULE : "tenant_modules"
  MODULE_REGISTRY ||--o{ TENANT_MODULE : "tenant_modules"
```

图示来源
- [models.py:1-126](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py#L1-L126)

章节来源
- [models.py:1-126](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py#L1-L126)

### 关键服务方法
- resolve_tenant(domain)：按域名解析租户，带缓存。
- activate_tenant(tenant) / reset_tenant_connection() / activate_control_plane()：租户库与控制库切换。
- migrate_tenant(tenant)：幂等执行租户库迁移，迁移期间暂停审计信号。
- provision_tenant(code, name, domain, db_name, admin_username, admin_password)：幂等开通租户，建库、迁移、创建管理员账号、绑定域名、置为 active。
- set_tenant_status(tenant, status)：变更租户状态并清除域名路由缓存。
- module_enabled(tenant, code) / enabled_module_codes(tenant)：计算租户启用的模块集合。

```mermaid
flowchart TD
    Start(["调用 provision_tenant"]) --> CheckDomain["规范化域名并检查占用"]
    CheckDomain --> GetOrCreate["get_or_create 租户记录"]
    GetOrCreate --> Migrate["migrate_tenant 执行租户库迁移"]
    Migrate --> CreateAdmin["创建或复用管理员账号"]
    CreateAdmin --> BindDomain["绑定域名（若提供）"]
    BindDomain --> SetActive["确保状态为 active"]
    SetActive --> InvalidateCache["清除域名解析缓存"]
    InvalidateCache --> End(["返回 (tenant, notes)"])
```

图示来源
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)

章节来源
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)

## 架构总览
下图展示一次典型的“域名访问 → 租户识别 → 数据库切换 → 模块开关校验 → 业务逻辑”的流程，以及它与租户 CRUD 的关系。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant MW as "TenantRoutingMiddleware"
    participant SVC as "tenants.services"
    participant DB as "数据库"
    participant ModMW as "ModuleSwitchMiddleware"
    participant Biz as "业务视图"

    Client->>MW: HTTP 请求
    MW->>SVC: resolve_tenant(domain)
    SVC->>DB: 查询域名绑定
    DB-->>SVC: 租户或空
    alt 未绑定
        MW->>DB: reset_tenant_connection()
        MW-->>Client: 基础连接响应
    else 已绑定且 active
        MW->>SVC: activate_tenant(tenant)
        MW->>ModMW: 继续中间件链
        ModMW->>SVC: module_for_path + module_enabled
        ModMW->>Biz: 允许访问
        Biz-->>Client: 业务响应
    else 非 active
        MW-->>Client: 503/410 拦截响应
    end
```

图示来源
- [middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)
- [modules.py:1-33](https://github.com/lscmxlb/mall/blob/dev/back/tenants/modules.py#L1-L33)

## 详细组件分析

### 一、租户创建
#### 1. 创建入口
- 当前仓库没有独立的 RESTful “租户创建 API”。
- 实际创建由 `provision_tenant` 提供：幂等建记录、建库、迁移、创建管理员账号、绑定域名、置为 active。
- 也可通过 Django Admin 后台创建 `Tenant` 与 `DomainBinding`，但不会自动执行迁移与管理员初始化。

#### 2. 幂等性与注意事项
- 如果租户已存在，则复用已有记录。
- 域名被其他租户占用时抛出异常，避免冲突。
- 迁移期间暂停审计信号，避免多步建表顺序问题污染事务。

#### 3. 成功反馈
- 返回 `(tenant, notes)`，notes 中包含新建/已存在、管理员账号信息、域名绑定信息等日志式说明。
- 若前端要封装 createTenant API，建议把 notes 作为 success message 或 audit trail 字段返回。

章节来源
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)

### 二、租户查询
#### 1. 控制平面查询
- 控制平面（`/console/`）走控制库，中间件会切换到控制库，不解析域名。
- 列表、详情、统计等可在控制台视图中直接查询 `Tenant`。

#### 2. 租户平面查询
- 业务请求按域名解析租户后，使用租户库连接查询租户相关数据。
- 模块开关会影响某些 API 是否可用。

章节来源
- [middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [models.py:1-126](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py#L1-L126)

### 三、租户更新
#### 1. 状态更新
- 使用 `set_tenant_status` 更新租户状态，同时清除域名解析缓存。
- 支持状态：开通中、正常、已停服、已归档。

#### 2. 域名与小程序配置
- 域名绑定通过 `DomainBinding` 维护。
- 微信小程序 Secret 通过加密字段存储，并提供解密属性与配置判断。

章节来源
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)
- [models.py:1-126](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py#L1-L126)

### 四、租户删除
- 当前仓库没有显式的“删除租户”服务方法。
- 由于 `DomainBinding`、`Subscription`、`TenantModule` 均外键关联 `Tenant` 并使用级联删除，删除 `Tenant` 时会级联清理关联数据。
- 生产环境建议先软停用（设置为已停服或已归档），再执行物理删除，避免误删。

章节来源
- [models.py:1-126](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py#L1-L126)

### 五、createTenant API 的设计建议
虽然仓库未提供该 API，但可基于现有服务方法设计如下：

- 方法：POST /console/api/tenants
- 请求体字段：
  - code：必填，唯一，slug 格式。
  - name：可选，默认为 code。
  - domain：可选，域名需未被其他租户占用。
  - db_name：可选，未指定时自动生成 sqlite 文件名。
  - admin_username：可选，未指定时生成用户名。
  - admin_password：可选，未指定时生成随机密码。
- 成功响应：
  - 返回租户对象与 notes。
  - 成功状态码 201。
- 失败处理：
  - 域名冲突：400 或 409，提示域名已被占用。
  - 参数校验失败：400。
  - 内部错误：500。

```mermaid
sequenceDiagram
    participant FE as "前端表单"
    participant API as "createTenant API"
    participant SVC as "provision_tenant"
    participant DB as "数据库"

    FE->>API: 提交租户表单
    API->>API: 校验必填字段与格式
    API->>SVC: 调用 provision_tenant
    SVC->>DB: 建记录/建库/迁移/创建管理员/绑定域名
    DB-->>SVC: 成功
    SVC-->>API: (tenant, notes)
    API-->>FE: 201 + 租户信息 + notes
```

图示来源
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)

章节来源
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)

### 六、表单验证规则建议
- code：必填；长度限制；仅允许 slug 字符。
- name：可选；最大长度限制。
- domain：可选；合法域名；唯一性校验；小写去尾点。
- db_name：可选；符合文件系统命名约定；sqlite 下应为相对路径或绝对路径。
- admin_username：可选；唯一性约束。
- admin_password：可选；最小长度与安全策略。

章节来源
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)
- [models.py:1-126](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py#L1-L126)

### 七、成功反馈机制
- 后端返回 notes 数组，描述每一步结果。
- 前端可将其转换为 Toast、步骤日志或审计消息。
- 管理员账号首次创建时，应安全地展示或下发初始密码。

章节来源
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)

### 八、租户列表的懒加载、分页与状态筛选
当前仓库未提供前端租户列表页面，但可基于 Django ORM 与 Admin 能力设计：

- 懒加载：
  - 前端滚动到底部时再请求下一页。
  - 后端支持 page/page_size 或 cursor 分页。
- 分页：
  - 建议使用 Django Paginator 或 DRF 分页。
  - 返回 total、page、pageSize、data。
- 状态筛选：
  - 支持按 Status 过滤：开通中、正常、已停服、已归档。
  - 支持按 code/name/db_name 模糊搜索。

```mermaid
flowchart TD
    LoadMore["用户滚动触底"] --> Request["请求 /console/api/tenants?page=&size=&status="]
    Request --> Filter["后端按状态与关键词过滤"]
    Filter --> Paginate["分页查询"]
    Paginate --> Append["前端追加到列表"]
    Append --> Done["结束"]
```

章节来源
- [models.py:1-126](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py#L1-L126)
- [admin.py:1-30](https://github.com/lscmxlb/mall/blob/dev/back/tenants/admin.py#L1-L30)

### 九、状态切换确认对话框、批量操作与撤销机制
- 确认对话框：
  - 前端在切换状态前弹出确认框，显示当前状态、目标状态及影响说明。
- 批量操作：
  - 后端可提供批量更新接口，如 PUT /console/api/tenants/batch-status。
  - 服务端需逐个校验、记录 notes，并支持部分成功返回。
- 撤销机制：
  - 建议引入操作快照或审计日志，支持短时撤销。
  - 对于状态类操作，可设置“宽限期”：例如从 active 改为 suspended 后允许短时间恢复。

章节来源
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)
- [models.py:1-126](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py#L1-L126)

## 依赖关系分析

```mermaid
graph LR
    Models["tenants.models"] --> Services["tenants.services"]
    Modules["tenants.modules"] --> Middleware["tenants.middleware"]
    Services --> Middleware
    Middleware --> Models
    AdminUI["Django Admin"] --> Models
```

图示来源
- [models.py:1-126](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py#L1-L126)
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)
- [middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [modules.py:1-33](https://github.com/lscmxlb/mall/blob/dev/back/tenants/modules.py#L1-L33)
- [admin.py:1-30](https://github.com/lscmxlb/mall/blob/dev/back/tenants/admin.py#L1-L30)

章节来源
- [models.py:1-126](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py#L1-L126)
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)
- [middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [modules.py:1-33](https://github.com/lscmxlb/mall/blob/dev/back/tenants/modules.py#L1-L33)
- [admin.py:1-30](https://github.com/lscmxlb/mall/blob/dev/back/tenants/admin.py#L1-L30)

## 性能与扩展性
- 域名解析缓存：
  - 使用进程内缓存存储域名到租户的映射，TTL 可配置。
  - 域名变更后清除对应 key。
- 数据库连接切换：
  - 使用上下文管理器临时切换租户库，避免共享 settings.DATABASES。
  - 控制平面与租户平面分离，减少跨库查询。
- 模块开关：
  - 无缓存，即时生效；适合频繁调整的场景。
- 可扩展点：
  - 增加租户配额、资源限制。
  - 增加租户级审计与操作日志。
  - 增加软删除与回收站。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 域名解析不到租户：
  - 检查域名是否正确绑定。
  - 检查缓存 TTL 与缓存失效逻辑。
- 请求被 503/410 拦截：
  - 检查租户状态是否为 active。
  - 非 active 状态会直接返回拦截响应。
- 模块访问 403：
  - 检查模块路径映射是否正确。
  - 检查租户是否启用该模块。
- 迁移失败：
  - 迁移期间会暂停审计信号，但仍需关注迁移脚本本身。
  - 确保控制库与租户库连接正确。

章节来源
- [middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [modules.py:1-33](https://github.com/lscmxlb/mall/blob/dev/back/tenants/modules.py#L1-L33)
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)

## 结论
仓库中的 `tenants` 应用已经提供了完整的租户数据模型、域名解析、租户库切换、租户开通与状态管理等核心能力。尽管没有现成的 RESTful 租户 CRUD API 与前端表单，但基于现有服务方法可以很容易地封装出稳定、幂等、可审计的租户管理接口。建议在控制台新增租户管理页面，统一调用后端服务方法，并补充懒加载分页、状态筛选、批量操作与撤销机制。

[本节为总结性内容，不直接分析具体文件]

## 附录：API接口规范与错误处理

### 1. 租户创建接口
- URL：POST /console/api/tenants
- 请求体：
  - code：必填，slug。
  - name：可选。
  - domain：可选。
  - db_name：可选。
  - admin_username：可选。
  - admin_password：可选。
- 成功响应：201，返回租户信息与 notes。
- 错误响应：
  - 400：参数校验失败。
  - 409：域名冲突。
  - 500：内部错误。

章节来源
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)

### 2. 租户状态切换接口
- URL：PATCH /console/api/tenants/{code}/status
- 请求体：status
- 成功响应：200，返回更新后的租户。
- 错误响应：
  - 400：非法状态值。
  - 404：租户不存在。
  - 500：内部错误。

章节来源
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)

### 3. 租户列表接口
- URL：GET /console/api/tenants
- 查询参数：
  - page：页码。
  - page_size：每页数量。
  - status：状态筛选。
  - keyword：按 code/name 搜索。
- 成功响应：200，返回分页结果。
- 错误响应：
  - 400：参数非法。
  - 500：内部错误。

章节来源
- [models.py:1-126](https://github.com/lscmxlb/mall/blob/dev/back/tenants/models.py#L1-L126)
- [admin.py:1-30](https://github.com/lscmxlb/mall/blob/dev/back/tenants/admin.py#L1-L30)

### 4. 错误处理策略
- 输入校验失败：统一返回 400，包含字段级错误信息。
- 业务冲突：返回 409，携带冲突资源标识。
- 权限不足：返回 403，携带原因。
- 系统异常：返回 500，附带 trace_id 便于排查。
- 租户状态拦截：503/410，携带租户编码与状态。

章节来源
- [middleware.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/tenants/middleware.py#L1-L85)
- [services.py:1-226](https://github.com/lscmxlb/mall/blob/dev/back/tenants/services.py#L1-L226)