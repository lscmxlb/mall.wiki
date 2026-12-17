# HTTP 客户端封装

> **本文引用的文件**   
> - [apiClient.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts)
> - [csrf.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts)
> - [auth.ts](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与优化](#性能与优化)
8. [常见问题排查](#常见问题排查)
9. [结论](#结论)

## 简介
本文面向前端开发者，系统化梳理 mall 项目中基于原生 XMLHttpRequest 的 HTTP 客户端实现。重点说明请求拦截、响应拦截、错误处理、令牌注入、超时与取消、响应标准化等机制，并给出可落地的扩展建议：如何增加重试策略、令牌刷新、全局配置与多实例支持。

需要特别说明的是：当前仓库中的 HTTP 客户端并非基于 axios，而是使用浏览器原生 `XMLHttpRequest` 封装；同时未提供内置的重试机制与 axios 风格的 cancel token。本文在“现状”与“演进建议”之间做了明确区分。

## 项目结构
该 HTTP 客户端位于管理后台子应用 admin 中，围绕以下三个文件组织：
- `admin/src/services/apiClient.ts`：HTTP 客户端封装，提供基础请求方法、认证相关 API 以及统一的响应包装。
- `admin/src/utils/csrf.ts`：CSRF Token 获取与注入辅助函数。
- `admin/src/utils/auth.ts`：认证状态、权限检查、认证错误处理与本地用户信息存取。

```mermaid
graph TB
  subgraph "管理后台"
    A["apiClient.ts<br/>HTTP 客户端封装"]
    B["csrf.ts<br/>CSRF Token 工具"]
    C["auth.ts<br/>认证与权限工具"]
  end

  A --> B
  A --> C
```

**图表来源**
- [apiClient.ts:1-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L1-L118)
- [csrf.ts:1-31](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L1-L31)
- [auth.ts:1-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L1-L74)

**章节来源**
- [apiClient.ts:1-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L1-L118)
- [csrf.ts:1-31](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L1-L31)
- [auth.ts:1-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L1-L74)

## 核心组件
- 统一基地址与响应类型
  - 通过常量定义后端接口前缀，便于集中维护。
  - 所有成功响应被包装为包含数据与状态的统一对象。
- 通用请求函数
  - 基于 `XMLHttpRequest` 发起请求，自动设置 `Content-Type`、携带 CSRF Token、处理表单数据与非表单数据。
  - 对网络错误、超时、业务错误码进行统一处理。
- 标准 HTTP 方法封装
  - 提供 get、post、put、delete 四个常用方法。
  - GET 参数以查询字符串形式拼接。
- 认证相关 API
  - 提供登录、登出、获取当前用户、检查会话等便捷方法。

**章节来源**
- [apiClient.ts:5-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L5-L118)

## 架构总览
下图展示一次典型请求的生命周期：从调用方进入 apiClient，经过请求头设置、CSRF Token 注入、发送请求，到响应解析、错误分类与最终返回。

```mermaid
sequenceDiagram
  participant Caller as "调用方"
  participant Client as "apiClient.ts"
  participant CSRF as "csrf.ts"
  participant Auth as "auth.ts"
  participant XHR as "XMLHttpRequest"
  participant Server as "后端服务"

  Caller->>Client: "get/post/put/delete(url, body)"
  Client->>Client: "拼接完整URL、准备请求体"
  Client->>CSRF: "读取CSRF Token"
  CSRF-->>Client: "返回Token或空值"
  Client->>XHR: "open + setHeader + send"
  XHR-->>Server: "HTTP 请求"
  Server-->>XHR: "HTTP 响应"
  XHR-->>Client: "readyState=4，触发回调"
  Client->>Client: "JSON解析、状态码判断"
  alt "401"
    Client->>Auth: "handleAuthError"
    Auth-->>Client: "提示并跳转登录页"
    Client-->>Caller: "拒绝Promise"
  else "403/4xx/5xx"
    Client-->>Caller: "拒绝Promise（错误消息）"
  else "2xx/3xx"
    Client-->>Caller: "resolve({data,status})"
  end
```

**图表来源**
- [apiClient.ts:12-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L12-L118)
- [csrf.ts:1-31](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L1-L31)
- [auth.ts:58-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L58-L74)

## 详细组件分析

### apiClient.ts：HTTP 客户端核心
- 模块职责
  - 暴露基础 URL、API 方法与认证 API。
  - 统一处理请求头、请求体序列化、CSRF 注入、错误分类与响应标准化。
- 关键设计点
  - 非表单请求默认设置 JSON 内容类型；FormData 自动跳过该头部。
  - 非幂等方法（POST、PUT、PATCH 等）尝试注入 CSRF Token。
  - 响应按状态码分支：401 走认证流程，403/4xx/5xx 直接拒绝，2xx/3xx 返回标准化对象。
  - 网络异常与超时分别记录日志并拒绝 Promise。
- 数据类型
  - 成功响应类型为包含 data 与 status 的对象。
- 局限性与改进点
  - 未实现重试、令牌刷新、取消请求等高级特性。
  - 错误消息来自后端字段优先顺序：message、error、detail，若均不存在则回退到状态文本。

```mermaid
flowchart TD
  Start(["进入request"]) --> BuildUrl["拼接完整URL"]
  BuildUrl --> PrepareBody{"是否为FormData?"}
  PrepareBody -->|是| SetNoJson["不设置application/json"]
  PrepareBody -->|否| SetJson["设置Content-Type为application/json"]
  SetNoJson --> InjectCSRF["非GET/HEAD/OPTIONS时注入X-CSRFToken"]
  SetJson --> InjectCSRF
  InjectCSRF --> Send["发送请求"]
  Send --> Wait["等待readyState=4"]
  Wait --> Parse["尝试JSON.parse响应体"]
  Parse --> CheckStatus{"status"}
  CheckStatus -->|401| HandleAuth["调用handleAuthError并拒绝"]
  CheckStatus -->|403| Reject403["根据detail/message拒绝"]
  CheckStatus -->|>=500| Reject500["拒绝Internal Server Error"]
  CheckStatus -->|>=400且<500| Reject4xx["拒绝业务错误"]
  CheckStatus -->|2xx/3xx| Resolve["返回{data,status}"]
```

**图表来源**
- [apiClient.ts:12-96](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L12-L96)

**章节来源**
- [apiClient.ts:12-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L12-L118)

### csrf.ts：CSRF Token 工具
- 功能要点
  - 优先从页面 meta 标签中读取 Django 标准 CSRF Token。
  - 其次从 cookie 中解析 csrftoken 字段。
  - 提供通用方法将 CSRF Token 注入到任意 Headers 对象。
- 与 apiClient.ts 的关系
  - apiClient 在非 GET/HEAD/OPTIONS 请求中主动读取 CSRF Token 并通过 `setRequestHeader` 注入。
  - 当后端返回 403 且 detail 包含 CSRF 关键字时，ui 层会提示刷新页面重试。

```mermaid
flowchart TD
  GetToken["getCSRFToken()"] --> MetaCheck{"存在meta[name=csrf-token]?"}
  MetaCheck -->|是| FromMeta["返回meta.content"]
  MetaCheck -->|否| CookieScan["遍历document.cookie"]
  CookieScan --> FoundCookie{"找到csrftoken?"}
  FoundCookie -->|是| FromCookie["解码并返回"]
  FoundCookie -->|否| NullReturn["返回null"]
```

**图表来源**
- [csrf.ts:3-20](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L3-L20)

**章节来源**
- [csrf.ts:1-31](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L1-L31)

### auth.ts：认证与权限工具
- 功能要点
  - 判断是否已登录、清除本地用户数据、读写本地用户信息与权限。
  - handleAuthError 统一处理 401/403：提示用户、清理本地状态、跳转到登录页或提示无权限。
- 与 apiClient.ts 的关系
  - 401 响应直接调用 handleAuthError，实现跨请求的统一鉴权失败体验。

```mermaid
flowchart TD
  HandleError["handleAuthError(error)"] --> Check401{"消息包含Unauthorized或status=401?"}
  Check401 -->|是| ClearAndRedirect["清除本地数据并跳转/login"]
  Check401 -->|否| Check403{"status=403?"}
  Check403 -->|是| ShowForbidden["提示无权限"]
  Check403 -->|否| Ignore["忽略或交由上层处理"]
```

**图表来源**
- [auth.ts:58-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L58-L74)

**章节来源**
- [auth.ts:1-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L1-L74)

## 依赖关系分析
- apiClient.ts 依赖 csrf.ts 获取 CSRF Token。
- apiClient.ts 依赖 auth.ts 处理 401 认证失败。
- 两者共同依赖浏览器运行时（XMLHttpRequest、document.cookie、localStorage）。

```mermaid
graph LR
  Client["apiClient.ts"] --> CSRF["csrf.ts"]
  Client --> Auth["auth.ts"]
```

**图表来源**
- [apiClient.ts:1-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L1-L118)
- [csrf.ts:1-31](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L1-L31)
- [auth.ts:1-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L1-L74)

**章节来源**
- [apiClient.ts:1-118](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L1-L118)
- [csrf.ts:1-31](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L1-L31)
- [auth.ts:1-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L1-L74)

## 性能与优化
当前实现没有内置缓存、重试、并发控制或取消能力。以下为可在现有基础上逐步优化的方向：
- 响应缓存
  - 对 GET 请求增加内存缓存，结合 URL 与查询参数作为键，避免重复请求。
- 重试策略
  - 针对网络抖动与 5xx 错误实施指数退避重试，限制最大重试次数与重试间隔。
- 取消请求
  - 引入 AbortController 替代原生 XHR，支持在路由切换或组件卸载时取消未完成请求。
- 批量请求与合并
  - 高频短请求可使用微任务队列合并，减少请求风暴。
- 超时与心跳
  - 为长轮询或大文件上传增加细粒度超时控制与进度上报。
- 日志与监控
  - 在请求开始/结束埋点，统计成功率、耗时与失败原因分布。

[本节为通用性能建议，不直接分析具体代码文件]

## 常见问题排查

- 问题：401 登录后仍频繁出现未授权
  - 可能原因：CSRF Token 缺失或过期；Session 已失效；跨域未携带凭据。
  - 排查步骤：
    - 确认页面存在正确 CSRF meta 标签或 cookie。
    - 检查后端是否要求 X-CSRFToken 头。
    - 检查跨域配置与 withCredentials 行为。
  - 相关实现位置：
    - [apiClient.ts:12-96](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L12-L96)
    - [csrf.ts:3-20](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L3-L20)
    - [auth.ts:58-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L58-L74)

- 问题：表单上传失败或乱码
  - 可能原因：对 FormData 误设了 application/json 头部。
  - 解决方案：确保 FormData 不走 JSON 序列化与 Content-Type 设置。
  - 相关实现位置：
    - [apiClient.ts:12-40](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L12-L40)

- 问题：请求超时导致用户体验差
  - 现状：存在 ontimeout 处理但无自动重试。
  - 建议：为不同接口设置差异化超时时间，并对可重试错误做指数退避重试。
  - 相关实现位置：
    - [apiClient.ts:78-96](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L78-L96)

- 问题：后端错误消息不明确
  - 现状：错误消息优先取 message、error、detail，最后回退到状态文本。
  - 建议：在后端统一错误响应结构，并在前端做错误码映射与本地化文案。
  - 相关实现位置：
    - [apiClient.ts:60-96](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L60-L96)

**章节来源**
- [apiClient.ts:12-96](https://github.com/lscmxlb/mall/blob/dev/admin/src/services/apiClient.ts#L12-L96)
- [csrf.ts:3-20](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/csrf.ts#L3-L20)
- [auth.ts:58-74](https://github.com/lscmxlb/mall/blob/dev/admin/src/utils/auth.ts#L58-L74)

## 结论
当前 HTTP 客户端采用轻量、透明的原生 XHR 封装，具备 CSRF 注入、统一错误处理与响应标准化能力，适合中小型管理后台的快速开发。若需更完善的特性，建议在现有基础上逐步引入缓存、重试、取消、全局配置与多实例支持，从而在不改变业务调用方式的前提下提升稳定性与可观测性。