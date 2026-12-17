# 服务层与 API 封装

> **本文引用的文件**   
> - [apiClient.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts)
> - [authService.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/authService.ts)
> - [secureApi.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/secureApi.ts)
> - [consoleApi.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/consoleApi.ts)
> - [merchantConsoleApi.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/merchantConsoleApi.ts)
> - [systemMonitoringService.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/systemMonitoringService.ts)
> - [apiManagementService.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiManagementService.ts)
> - [index.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/index.ts)
> - [auth.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts)
> - [sessionManager.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/sessionManager.ts)
> - [csrf.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts)
> - [securityUtils.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/securityUtils.ts)
> - [authDebug.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/authDebug.ts)
> - [apiData.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/mock/apiData.ts)
> - [maintenanceData.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/mock/maintenanceData.ts)
> - [systemMonitoringData.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/mock/systemMonitoringData.ts)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录：API 扩展与测试示例](#附录api-扩展与测试示例)

## 简介
本文件聚焦于 React 管理后台的服务层与 API 封装，覆盖以下关键主题：
- HTTP 客户端 apiClient 的请求封装、拦截器式处理、响应解析与错误处理。
- 认证服务与令牌管理：会话 Cookie、CSRF Token、控制台 Token、自动刷新与安全传输。
- 控制台 API 与商户控制台 API 的接口规范、参数校验与数据转换。
- API 版本管理、Mock 数据支持及调试工具使用。
- API 调用最佳实践、性能优化技巧与常见问题排查。
- API 服务扩展示例与测试策略。

## 项目结构
管理端前端位于 `admin/src`，其中与服务层和 API 封装直接相关的目录包括：
- `services`：HTTP 客户端、业务 API 封装、平台控制台与商户控制台 API、系统监控与运维服务。
- `utils`：认证工具、会话管理、CSRF Token 获取、安全工具（XSS 防护等）、调试工具。
- `mock`：用于开发与演示的 Mock 数据。

```mermaid
graph TB
    subgraph "服务层"
        AC["apiClient.ts<br/>基础 HTTP 客户端"]
        AS["authService.ts<br/>登录/登出/用户状态"]
        SA["secureApi.ts<br/>安全封装"]
        CA["consoleApi.ts<br/>控制台 API"]
        MCA["merchantConsoleApi.ts<br/>商户控制台 API"]
        SMS["systemMonitoringService.ts<br/>系统监控服务"]
        AMS["apiManagementService.ts<br/>API 管理服务（Mock）"]
    end

    subgraph "工具层"
        UT_AUTH["auth.ts<br/>认证工具"]
        UT_SESSION["sessionManager.ts<br/>会话管理"]
        UT_CSRF["csrf.ts<br/>CSRF Token"]
        UT_SEC["securityUtils.ts<br/>安全工具"]
        UT_DEBUG["authDebug.ts<br/>认证调试"]
    end

    subgraph "Mock 数据"
        M_API["apiData.ts"]
        M_MAINT["maintenanceData.ts"]
        M_SYSMON["systemMonitoringData.ts"]
    end

    AC --> UT_CSRF
    AC --> UT_AUTH
    AS --> AC
    SA --> AC
    CA --> UT_AUTH
    MCA --> AC
    SMS --> AC
    AMS --> M_API
    SMS --> M_SYSMON
```

**图表来源**
- [apiClient.ts:1-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L1-L118)
- [authService.ts:1-30](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/authService.ts#L1-L30)
- [secureApi.ts:1-47](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/secureApi.ts#L1-L47)
- [consoleApi.ts:1-361](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/consoleApi.ts#L1-L361)
- [merchantConsoleApi.ts:1-19](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/merchantConsoleApi.ts#L1-L19)
- [systemMonitoringService.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/systemMonitoringService.ts#L1-L200)
- [apiManagementService.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiManagementService.ts#L1-L200)
- [auth.ts:1-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L1-L74)
- [sessionManager.ts:1-110](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/sessionManager.ts#L1-L110)
- [csrf.ts:1-31](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L1-L31)
- [securityUtils.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/securityUtils.ts#L1-L200)
- [authDebug.ts:1-91](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/authDebug.ts#L1-L91)
- [apiData.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/mock/apiData.ts#L1-L200)
- [maintenanceData.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/mock/maintenanceData.ts#L1-L200)
- [systemMonitoringData.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/mock/systemMonitoringData.ts#L1-L200)

**章节来源**
- [apiClient.ts:1-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L1-L118)
- [consoleApi.ts:1-361](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/consoleApi.ts#L1-L361)
- [merchantConsoleApi.ts:1-19](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/merchantConsoleApi.ts#L1-L19)

## 核心组件
本节概述服务层的关键模块及其职责：
- apiClient：基于 XMLHttpRequest 的基础 HTTP 客户端，提供 get/post/put/delete 方法，统一处理 CSRF、401/403/5xx 错误、表单与 JSON 数据发送。
- authService：基于 apiClient 的认证服务，封装登录、登出、当前用户查询与认证状态检查。
- secureApi：在 apiClient 之上增加 XSS 防护与可选响应清洗，适合需要严格安全的场景。
- consoleApi：平台控制台 API，独立于 /api 的 Session 认证，使用本地存储的 Token 进行认证，包含租户、域名、订阅、插件等管理能力。
- merchantConsoleApi：商户控制台 API，面向 /api/merchant/*，由后端保证行级数据隔离。
- systemMonitoringService：系统监控服务，封装健康检查、指标、告警与维护任务接口。
- apiManagementService：API 管理与 Mock 数据服务，用于开发阶段模拟 API 元数据、规格与健康信息。

**章节来源**
- [apiClient.ts:1-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L1-L118)
- [authService.ts:1-30](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/authService.ts#L1-L30)
- [secureApi.ts:1-47](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/secureApi.ts#L1-L47)
- [consoleApi.ts:1-361](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/consoleApi.ts#L1-L361)
- [merchantConsoleApi.ts:1-19](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/merchantConsoleApi.ts#L1-L19)
- [systemMonitoringService.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/systemMonitoringService.ts#L1-L200)
- [apiManagementService.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiManagementService.ts#L1-L200)

## 架构总览
下图展示了请求从页面到后端的完整流程，以及不同认证方式与错误处理路径：

```mermaid
sequenceDiagram
    participant UI as "页面组件"
    participant SVC as "业务服务<br/>authService/monitoring"
    participant SEC as "安全封装<br/>secureApi"
    participant CLI as "HTTP 客户端<br/>apiClient"
    participant UTIL as "工具<br/>csrf/auth"
    participant BE as "后端 API"

    UI->>SVC: 调用业务方法
    SVC->>CLI: GET/POST/PUT/DELETE
    CLI->>UTIL: 读取 CSRF Token
    CLI->>BE: 发起带凭据的请求
    BE-->>CLI: 返回状态码与数据
    CLI->>UTIL: 401 触发 handleAuthError
    CLI-->>SVC: 成功响应或抛出错误
    SVC-->>UI: 业务结果或异常
    Note over CLI,BE: 非 FormData 时设置 application/json
    Note over CLI,UTIL: X-CSRFToken 在写操作中添加
```

**图表来源**
- [apiClient.ts:1-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L1-L118)
- [auth.ts:1-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L1-L74)
- [csrf.ts:1-31](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L1-L31)
- [authService.ts:1-30](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/authService.ts#L1-L30)
- [systemMonitoringService.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/systemMonitoringService.ts#L1-L200)

## 详细组件分析

### HTTP 客户端 apiClient
- 功能要点：
  - 提供统一的 base URL `/api`。
  - 封装 XMLHttpRequest，支持 GET/POST/PUT/DELETE。
  - 自动设置 Content-Type；当 body 为 FormData 时不强制 JSON。
  - 在 POST/PUT/DELETE 等非读操作中添加 X-CSRFToken。
  - 统一处理 401（调用 handleAuthError）、403（含 CSRF 失败提示）、5xx、其他 4xx。
  - 网络错误与超时分别拒绝 Promise，并记录日志。
  - 内置 authApi 快捷方法：login/logout/getCurrentUser/checkSession。

```mermaid
flowchart TD
    Start(["请求入口"]) --> BuildURL["拼接 baseURL + url<br/>GET 时附加查询参数"]
    BuildURL --> SetHeaders["设置 Content-Type<br/>非 FormData 时为 application/json"]
    SetHeaders --> AddCSRF{"是否为写操作?"}
    AddCSRF -->|是| ReadCSRF["读取 CSRF Token"]
    AddCSRF -->|否| SendReq["发送请求"]
    ReadCSRF --> SetCSRFHeader["设置 X-CSRFToken"]
    SetCSRFHeader --> SendReq
    SendReq --> OnReady["onreadystatechange"]
    OnReady --> Parse["尝试解析 JSON"]
    Parse --> StatusCheck{"状态码判断"}
    StatusCheck -->|401| Handle401["handleAuthError<br/>reject('Unauthorized')"]
    StatusCheck -->|403| Handle403["CSRF 失败提示<br/>reject(错误信息)"]
    StatusCheck -->|>=500| Handle500["reject('Internal Server Error')"]
    StatusCheck -->|>=400| HandleOther4xx["reject(错误信息)"]
    StatusCheck -->|2xx| Resolve["resolve({data,status})"]
    Handle401 --> End(["结束"])
    Handle403 --> End
    Handle500 --> End
    HandleOther4xx --> End
    Resolve --> End
```

**图表来源**
- [apiClient.ts:1-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L1-L118)
- [csrf.ts:1-31](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L1-L31)
- [auth.ts:1-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L1-L74)

**章节来源**
- [apiClient.ts:1-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L1-L118)

### 认证服务与令牌管理
- 会话认证（/api）：
  - 使用 Django Session Cookie（sessionid），通过 document.cookie 检测是否登录。
  - 登出通过后端接口清除服务端会话，前端清理 localStorage 中的用户信息。
  - CSRF Token 优先从 meta 标签读取，其次从 cookie 中读取 csrftoken。
  - 401 错误会触发全局认证处理：提示“登录已过期”、清空本地用户信息并跳转到 /login。
- 控制台 Token（/console/api）：
  - 使用独立的 localStorage 键保存 token、用户信息与权限键。
  - 所有请求携带 Authorization: Token <token>。
  - 401 时清理控制台会话并跳转 /platform/login。
- 安全传输协议：
  - 生产环境建议使用 HTTPS，确保 Cookie 配置 HttpOnly、Secure、SameSite。
  - 写操作必须携带 CSRF Token，避免跨站请求伪造。

```mermaid
stateDiagram-v2
    [*] --> 未登录
    未登录 --> 已登录 : "登录后设置 sessionid Cookie"
    已登录 --> 已登录 : "活动事件重置会话计时"
    已登录 --> 会话警告 : "剩余 5 分钟过期"
    会话警告 --> 已登录 : "继续操作"
    会话警告 --> 已登出 : "超时自动登出"
    已登出 --> 未登录 : "清理本地用户信息并跳转登录页"
```

**图表来源**
- [sessionManager.ts:1-110](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/sessionManager.ts#L1-L110)
- [auth.ts:1-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L1-L74)
- [csrf.ts:1-31](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L1-L31)

**章节来源**
- [authService.ts:1-30](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/authService.ts#L1-L30)
- [auth.ts:1-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L1-L74)
- [sessionManager.ts:1-110](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/sessionManager.ts#L1-L110)
- [csrf.ts:1-31](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L1-L31)
- [consoleApi.ts:201-361](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/consoleApi.ts#L201-L361)

### 控制台 API 与商户控制台 API
- 控制台 API（/console/api）：
  - 独立认证：使用 localStorage 中的控制台 Token。
  - 主要能力：菜单与权限、仪表盘统计、租户管理、域名管理、订阅管理、服务插件管理。
  - 参数校验：例如租户列表支持 status 与 q 查询参数；创建租户要求 code 必填；切换模块需 module 与 enabled。
  - 数据转换：返回对象包含 results 与 count，或特定业务字段如 tenant、plugin、platform_config_ready。
- 商户控制台 API（/api/merchant/*）：
  - 复用 Session 认证，由后端保障行级数据隔离。
  - 主要能力：商品上架/下架、订单确认与发货、结算单查询与详情。
  - 参数校验：例如 shelf 状态仅允许 on_sale 或 off_sale；shipOrder 可携带 remark。

```mermaid
classDiagram
    class ConsoleAuth {
        +getToken()
        +getUser()
        +getPermissionKeys()
        +setSession(payload)
        +setPermissionKeys(keys)
        +clear()
    }

    class ConsoleApi {
        +login(username,password)
        +logout()
        +currentUser()
        +myMenus()
        +dashboard()
        +tenants(params)
        +createTenant(payload)
        +toggleTenantModule(code,module,enabled)
        +modules()
        +domains()
        +createDomain(payload)
        +deleteDomain(id)
        +subscriptions()
        +createSubscription(payload)
        +servicePlugins()
        +servicePluginDetail(code)
        +setPluginPlatformConfig(code,payload)
        +tenantServicePlugins(code)
        +tenantPluginAction(code,payload)
        +setTenantPluginConfig(code,payload)
    }

    class MerchantConsoleApi {
        +products(params)
        +setShelf(id,status)
        +orders(params)
        +confirmOrder(id)
        +shipOrder(id,remark)
        +settlements(params)
        +settlementDetail(id)
    }

    ConsoleApi --> ConsoleAuth : "使用控制台 Token"
    MerchantConsoleApi --> ConsoleAuth : "不直接使用"
```

**图表来源**
- [consoleApi.ts:1-361](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/consoleApi.ts#L1-L361)
- [merchantConsoleApi.ts:1-19](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/merchantConsoleApi.ts#L1-L19)

**章节来源**
- [consoleApi.ts:1-361](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/consoleApi.ts#L1-L361)
- [merchantConsoleApi.ts:1-19](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/merchantConsoleApi.ts#L1-L19)

### 安全封装 secureApi
- 功能要点：
  - 对请求体进行 HTML 转义，防止 XSS。
  - 可选对响应数据进行清洗。
  - 统一分发到 apiClient 的 get/post/put/delete。
- 适用场景：
  - 需要额外安全控制的敏感接口，如内容编辑、插件配置等。

```mermaid
flowchart TD
    Entry(["secureFetch 入口"]) --> SanitizeBody["若 body 为对象则进行 HTML 转义"]
    SanitizeBody --> Dispatch{"根据 method 分发"}
    Dispatch --> Get["apiClient.get(url)"]
    Dispatch --> Post["apiClient.post(url,body)"]
    Dispatch --> Put["apiClient.put(url,body)"]
    Dispatch --> Delete["apiClient.delete(url)"]
    Get --> MaybeSanitizeRes{"是否清洗响应?"}
    Post --> MaybeSanitizeRes
    Put --> MaybeSanitizeRes
    Delete --> MaybeSanitizeRes
    MaybeSanitizeRes -->|是| EscapeRes["escapeHtmlObject(data)"]
    MaybeSanitizeRes -->|否| ReturnData["返回 data"]
    EscapeRes --> ReturnData
```

**图表来源**
- [secureApi.ts:1-47](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/secureApi.ts#L1-L47)
- [securityUtils.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/securityUtils.ts#L1-L200)
- [apiClient.ts:1-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L1-L118)

**章节来源**
- [secureApi.ts:1-47](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/secureApi.ts#L1-L47)
- [securityUtils.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/securityUtils.ts#L1-L200)

### 系统监控服务
- 功能要点：
  - 封装健康检查、历史指标、告警配置与维护任务的增删改查。
  - 基于 apiClient 调用 /api/v1/system/* 系列接口。
  - 类型定义明确：SystemHealth、HealthMetric、AlertConfig、MaintenanceTask。
- 注意：
  - 该服务依赖 AxiosResponse 类型，但底层使用的是 apiClient（XMLHttpRequest），需注意类型与返回值结构的匹配。

**章节来源**
- [systemMonitoringService.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/systemMonitoringService.ts#L1-L200)

### API 管理服务与 Mock 数据
- apiManagementService：
  - 提供 API 端点、规格、系统健康、维护任务等 Mock 数据与方法。
  - 用于开发阶段演示 API 管理能力，无需真实后端。
- Mock 数据：
  - apiData.ts：API 端点与 OpenAPI 风格规范的示例数据。
  - maintenanceData.ts：维护任务、类别、优先级、状态、重复周期等选项。
  - systemMonitoringData.ts：系统健康指标、服务器状态、数据库与缓存指标、网络指标、资源使用历史与健康检查结果。

**章节来源**
- [apiManagementService.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiManagementService.ts#L1-L200)
- [apiData.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/mock/apiData.ts#L1-L200)
- [maintenanceData.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/mock/maintenanceData.ts#L1-L200)
- [systemMonitoringData.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/mock/systemMonitoringData.ts#L1-L200)

## 依赖关系分析
服务层内部依赖关系如下：
- apiClient 依赖 utils/csrf 与 utils/auth。
- authService 依赖 apiClient。
- secureApi 依赖 securityUtils 与 apiClient。
- consoleApi 使用本地存储的 Token 与权限键，并在 401 时清理会话。
- merchantConsoleApi 依赖 apiClient。
- systemMonitoringService 依赖 apiClient。
- apiManagementService 依赖 types 与 mock 数据。

```mermaid
graph LR
    AC["apiClient.ts"] --> CSRF["csrf.ts"]
    AC --> AUTH["auth.ts"]
    AS["authService.ts"] --> AC
    SA["secureApi.ts"] --> SEC["securityUtils.ts"]
    SA --> AC
    CA["consoleApi.ts"] --> AUTH
    MCA["merchantConsoleApi.ts"] --> AC
    SMS["systemMonitoringService.ts"] --> AC
    AMS["apiManagementService.ts"] --> MOCK["mock/apiData.ts"]
```

**图表来源**
- [apiClient.ts:1-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L1-L118)
- [csrf.ts:1-31](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L1-L31)
- [auth.ts:1-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L1-L74)
- [secureApi.ts:1-47](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/secureApi.ts#L1-L47)
- [securityUtils.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/securityUtils.ts#L1-L200)
- [consoleApi.ts:1-361](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/consoleApi.ts#L1-L361)
- [merchantConsoleApi.ts:1-19](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/merchantConsoleApi.ts#L1-L19)
- [systemMonitoringService.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/systemMonitoringService.ts#L1-L200)
- [apiManagementService.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiManagementService.ts#L1-L200)
- [apiData.ts:1-200](https://github.com/lscmxlb/mall/blob/dev/admin/src/mock/apiData.ts#L1-L200)

**章节来源**
- [index.ts:1-3](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/index.ts#L1-L3)

## 性能考虑
- 减少不必要的数据清洗：secureApi 的响应清洗仅在必要时启用，避免额外的遍历与转义开销。
- 合并请求与分页：控制台与商户控制台的列表接口建议结合分页与过滤参数，减少往返次数。
- 缓存菜单与权限：控制台菜单树与权限键可缓存至 localStorage，减少频繁请求。
- 避免重复鉴权：在应用启动时一次性获取当前用户与权限，后续路由与页面按需校验。
- 使用条件渲染与懒加载：对大型表格与图表采用虚拟滚动与按需加载。
- 监控指标采集频率：系统监控服务的指标拉取应合理设置间隔，避免频繁请求导致后端压力。

[本节为通用性能建议，不涉及具体代码片段]

## 故障排除指南
常见认证问题：
- CSRF 验证失败：
  - 检查 meta 标签是否存在 csrf-token。
  - 检查是否对写操作添加了 X-CSRFToken。
  - 查看 403 响应中的 detail 是否包含 CSRF 相关提示。
- 401 未授权：
  - 检查 sessionid Cookie 是否存在。
  - 控制台 Token 是否失效；如失效将清理本地存储并跳转平台登录页。
- 会话超时：
  - 检查会话管理器是否初始化；活动事件是否能重置计时器。
  - 确认本地用户信息是否被正确清理并跳转登录页。

调试工具：
- 认证调试：
  - 使用 authDebug 检查 Cookie、Meta CSRF、localStorage 用户信息与当前用户 API 连通性。
  - 可开启详细日志以观察认证相关事件变化。

**章节来源**
- [auth.ts:1-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L1-L74)
- [csrf.ts:1-31](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L1-L31)
- [sessionManager.ts:1-110](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/sessionManager.ts#L1-L110)
- [authDebug.ts:1-91](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/authDebug.ts#L1-L91)

## 结论
本服务层与 API 封装通过统一的 HTTP 客户端、清晰的认证机制、安全封装与完善的工具链，为管理后台提供了稳定可扩展的前端基础设施。控制台 API 与商户控制台 API 遵循一致的接口设计原则，便于后续扩展与维护。结合 Mock 数据与调试工具，开发效率与可观测性得到显著提升。建议在新增业务接口时沿用现有模式，保持参数校验、错误处理与安全策略的一致性。

[本节为总结性内容，不涉及具体代码片段]

## 附录：API 扩展与测试示例

### API 服务扩展示例
- 新增业务 API 服务：
  - 在 services 目录下创建新的服务文件，例如 orderService.ts。
  - 使用 apiClient 封装 get/post/put/delete，统一处理错误与参数。
  - 如需安全控制，可使用 secureApi 或在其基础上扩展。
  - 对于控制台相关能力，参考 consoleApi.ts 的模式，使用独立的 Token 认证。
  - 对于商户控制台能力，参考 merchantConsoleApi.ts 的模式，复用 Session 认证。
- 参数校验与数据转换：
  - 在服务层对入参进行必要校验（类型、必填、枚举）。
  - 对返回数据进行必要的转换，使视图层消费更简单。
- 类型定义：
  - 在 types 目录下定义请求与响应类型，增强类型安全与可读性。

[本节为概念性指导，不涉及具体代码片段]

### 测试策略
- 单元测试：
  - 对服务层的纯函数与数据处理逻辑编写单元测试，覆盖边界情况。
  - 使用 Jest 或 Vitest 等框架，对参数校验、数据转换进行断言。
- 集成测试：
  - 使用 Mock 数据替代真实后端，验证服务层与 UI 的交互。
  - 针对认证流程编写集成测试，覆盖登录、登出、会话超时与 401 重定向。
- 端到端测试：
  - 使用 Playwright 或 Cypress 对关键业务流程进行端到端测试。
  - 验证控制台与商户控制台的关键路径，如租户创建、商品上架、订单确认。
- 回归测试：
  - 在持续集成流程中运行测试套件，确保新增功能不影响既有行为。

[本节为概念性指导，不涉及具体代码片段]