# API 接口文档

> **本文引用的文件**   
> - [urls.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py)
> - [authentication/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/authentication/urls.py)
> - [authentication/views.py](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py)
> - [users/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/users/urls.py)
> - [users/views.py](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py)
> - [products/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/products/urls.py)
> - [products/views.py](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py)
> - [orders/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/orders/urls.py)
> - [orders/views.py](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py)
> - [workflow/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/workflow/urls.py)
> - [workflow/urls_api.py](https://github.com/lscmxlb/mall/blob/dev/back/workflow/urls_api.py)
> - [workflow/urls_approval.py](https://github.com/lscmxlb/mall/blob/dev/back/workflow/urls_approval.py)
> - [roles/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/roles/urls.py)
> - [audit/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/audit/urls.py)
> - [articles/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/articles/urls.py)
> - [cart/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/cart/urls.py)
> - [coupon/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/coupon/urls.py)
> - [brand/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/brand/urls.py)
> - [warehouse/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/warehouse/urls.py)
> - [express/urls.py](https://github.com/lscmxlb/mall/blob/dev/back/express/urls.py)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细接口参考](#详细接口参考)
6. [依赖关系分析](#依赖关系分析)
7. [性能与扩展性](#性能与扩展性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
本文件是 mall 后端系统的 RESTful API 接口参考，面向 API 消费者和集成开发者。内容覆盖认证机制、用户管理、商品管理、订单处理、购物车、优惠券、品牌、仓储、物流、文章、审计日志、角色权限以及工作流审批等模块的接口规范。文档基于后端 URL 路由与视图实现进行归纳，说明每个端点的 HTTP 方法、URL 模式、请求参数、响应格式、认证要求、状态码和业务语义，并提供典型使用场景。

系统根路径 `/` 返回可用端点清单，包括 admin、users、roles、audit、articles、products、orders、batch、workflow、tools、api-management、data-visualization、merchants、merchant-console、media、settlement、reviews、cart、aftersale、admin-panel、dashboard、brand、warehouse、express、notifications、diy、form、plugins、appnav、storage、finance、service-plugins 等入口。

**章节来源**
- [urls.py:5-107](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L5-L107)

## 项目结构
后端采用 Django + DRF 的多应用模块化结构，按业务领域划分 app：authentication、users、roles、audit、articles、products、orders、cart、coupon、brand、warehouse、express、workflow 等。主路由 `django_project/urls.py` 将各子应用的 URL 挂载到统一前缀下，例如：
- `/api/auth/*`：认证相关
- `/api/users/*`：用户管理
- `/api/products/*`：商品管理
- `/api/orders/*`：订单、支付、退款、合同
- `/workflow/*` 与 `/api/workflow/*`：工作流审批
- `/api/roles/*`：角色与菜单
- `/api/audit/*`：操作审计日志
- `/api/cart/*`：购物车（由 cart app 直接挂载）
- `/api/coupons/*`：优惠券
- `/api/brand/*`：品牌
- `/api/warehouse/*`：仓储
- `/api/express/*`：快递

```mermaid
graph TB
    Root["Django 主路由<br/>/"] --> Auth["/api/auth/*"]
    Root --> Users["/api/users/*"]
    Root --> Products["/api/products/*"]
    Root --> Orders["/api/orders/*"]
    Root --> Workflow["/workflow/*"]
    Root --> ApiWorkflow["/api/workflow/*"]
    Root --> Roles["/api/roles/*"]
    Root --> Audit["/api/audit/*"]
    Root --> Articles["/api/articles/*"]
    Root --> Cart["/api/cart/*"]
    Root --> Coupons["/api/coupons/*"]
    Root --> Brand["/api/brand/*"]
    Root --> Warehouse["/api/warehouse/*"]
    Root --> Express["/api/express/*"]
```

**图表来源**
- [urls.py:20-107](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L20-L107)

**章节来源**
- [urls.py:1-117](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L1-L117)

## 核心组件
- 认证中心：提供账号密码登录、微信一键登录、短信验证码登录、会话检查、CSRF token 获取、当前用户信息查询。
- 用户管理：用户注册、查询、更新、删除。
- 商品管理：商品列表、详情、创建、更新、删除、商城上架/下架、图片管理、分类。
- 订单管理：渠道、下单、预览、流转、支付、退款、电子合同。
- 工作流：流程定义、策略、任务提交与审批。
- 辅助能力：角色菜单、审计日志、文章与评论、购物车、优惠券、品牌、仓储、物流。

**章节来源**
- [authentication/views.py:1-178](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L1-L178)
- [users/views.py:1-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L1-L76)
- [products/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L1-L200)
- [orders/views.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L1-L200)

## 架构总览
API 层遵循“路由 → 视图 → 序列化器/服务 → 模型”的分层方式。认证通过 TokenAuthentication 或 SessionAuthentication；部分公开端点允许匿名访问。订单与商品存在业务状态机与权限控制，如仅已发布且在售的商品对非管理员可见；订单支持买家、商户、平台侧多维访问控制。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant Router as "Django 路由"
    participant View as "DRF 视图"
    participant Ser as "序列化器/服务"
    participant DB as "数据库"

    Client->>Router: "HTTP 请求"
    Router->>View: "匹配 URL 并调用视图"
    View->>Ser: "校验数据并执行业务逻辑"
    Ser->>DB: "读写实体"
    DB-->>Ser: "数据结果"
    Ser-->>View: "序列化数据"
    View-->>Client: "JSON 响应"
```

**图表来源**
- [urls.py:20-107](https://github.com/lscmxlb/mall/blob/dev/back/django_project/urls.py#L20-L107)
- [authentication/views.py:12-178](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L12-L178)
- [users/views.py:8-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L8-L76)
- [products/views.py:12-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L12-L200)
- [orders/views.py:12-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L12-L200)

## 详细接口参考

### 全局约定
- 基础地址：根据部署环境确定，常见为 `http(s)://host/api/...`。
- 数据格式：请求与响应默认 JSON。
- 分页：多数列表接口支持 `page`、`page_size`。
- 认证：未特别说明时，需携带有效 Token 或处于已登录会话。
- 错误响应：通常为 `{message|error}` 字段；成功响应可能包含业务对象或确认信息。

**章节来源**
- [authentication/views.py:12-110](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L12-L110)
- [products/views.py:12-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L12-L200)
- [orders/views.py:12-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L12-L200)

### 认证接口
- 账号密码登录
  - 方法：POST
  - URL：`/api/auth/login/`
  - 请求体：`username`、`password`
  - 响应：用户基本信息、`session_key`、`token`
  - 状态码：200 成功；400 格式错误或缺少字段；401 用户名或密码错误
- 登出
  - 方法：POST
  - URL：`/api/auth/logout/`
  - 响应：登出成功消息
- 当前用户信息
  - 方法：GET
  - URL：`/api/auth/user/`
  - 认证：Token 或 Session
  - 响应：当前用户信息
- 登录状态检查
  - 方法：GET
  - URL：`/api/auth/status/`
  - 响应：`authenticated`、`username`；未登录返回 401
- 会话有效性检查
  - 方法：GET
  - URL：`/api/auth/check-session/`
  - 响应：`valid`
- CSRF 获取
  - 方法：GET
  - URL：`/api/auth/csrf/`
  - 响应：设置 CSRF Cookie
- 微信小程序一键登录
  - 方法：POST
  - URL：`/api/auth/wechat/login/`
  - 请求体：`code`
  - 响应：`token`、`is_new_user`、`user`
  - 状态码：200 成功；400 缺少 code 或未识别租户；502 微信回调失败
- 短信验证码发送
  - 方法：POST
  - URL：`/api/auth/sms/send/`
  - 用途：发送验证码
- 短信验证码登录
  - 方法：POST
  - URL：`/api/auth/sms/login/`
  - 用途：通过手机号与验证码登录

**章节来源**
- [authentication/urls.py:1-17](https://github.com/lscmxlb/mall/blob/dev/back/authentication/urls.py#L1-L17)
- [authentication/views.py:12-178](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L12-L178)

### 用户管理接口
- 用户列表
  - 方法：GET
  - URL：`/api/users/`
  - 响应：用户列表
- 创建用户（注册）
  - 方法：POST
  - URL：`/api/users/create/`
  - 认证：无需登录
  - 响应：注册用户信息；201 创建成功；400 校验失败
- 用户详情
  - 方法：GET
  - URL：`/api/users/<id>/`
  - 响应：用户信息；404 不存在
- 更新用户
  - 方法：PUT/PATCH
  - URL：`/api/users/<id>/update/`
  - 响应：更新后用户信息；400 校验失败；404 不存在
- 删除用户
  - 方法：DELETE
  - URL：`/api/users/<id>/delete/`
  - 响应：204 删除成功

**章节来源**
- [users/urls.py:1-10](https://github.com/lscmxlb/mall/blob/dev/back/users/urls.py#L1-L10)
- [users/views.py:8-76](https://github.com/lscmxlb/mall/blob/dev/back/users/views.py#L8-L76)

### 商品管理接口
- 商品列表
  - 方法：GET
  - URL：`/api/products/`
  - 查询参数：
    - `q` 或 `title`：标题或摘要模糊搜索
    - `category_id`：分类筛选
    - `merchant_id`：归属商户筛选，支持 `self`
    - `min_price`、`max_price`：价格区间（按 SKU 价）
    - `ordering`：排序键，支持 `price`、`sales`，可加 `-` 倒序
    - `page`、`page_size`：分页
  - 响应：`count`、`page`、`page_size`、`results`
  - 权限：公开端仅展示已发布且在售商品；staff 可按状态筛选
- 创建商品
  - 方法：POST
  - URL：`/api/products/create/`
  - 响应：201 创建成功；400 校验失败
- 商品详情
  - 方法：GET
  - URL：`/api/products/<id>/`
  - 权限：公开端仅可见已发布且在售商品；404 不满足条件
- 更新商品
  - 方法：PUT/PATCH
  - URL：`/api/products/<id>/update/`
  - 响应：更新后商品信息；400 校验失败；404 不存在
- 删除商品
  - 方法：DELETE
  - URL：`/api/products/<id>/delete/`
  - 响应：204 删除成功；400 被订单或 SKU 引用不可删
- 商城上架
  - 方法：POST
  - URL：`/api/products/<id>/listing/on-sale/`
  - 前置：商品必须已发布
  - 响应：`listing_status`
- 商城下架
  - 方法：POST
  - URL：`/api/products/<id>/listing/off-sale/`
  - 响应：`listing_status`
- 更新商城 listing
  - 方法：PUT/PATCH
  - URL：`/api/products/<id>/listing/`
  - 字段：`is_featured`、`sort_order`
- 商品分类
  - 方法：GET
  - URL：`/api/products/categories/`
- 商品图片管理
  - 列表：`/api/products/<product_id>/images/`
  - 新增：`/api/products/<product_id>/images/create/`
  - 更新：`/api/products/<product_id>/images/<image_id>/update/`
  - 删除：`/api/products/<product_id>/images/<image_id>/delete/`

**章节来源**
- [products/urls.py:1-18](https://github.com/lscmxlb/mall/blob/dev/back/products/urls.py#L1-L18)
- [products/views.py:12-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L12-L200)

### 订单接口
- 销售渠道
  - 方法：GET
  - URL：`/api/orders/channels/`
  - 查询参数：`is_active`
  - 响应：`results`、`count`
- 订单列表
  - 方法：GET
  - URL：`/api/orders/`
  - 查询参数：`status`、`merchant`、`channel`、`page`、`page_size`
  - 权限：非管理员只能查看本人订单；拥有商户身份可查看所属商户订单
- 创建订单
  - 方法：POST
  - URL：`/api/orders/create/`
  - 认证：需要登录
  - 响应：201 创建成功；400 校验失败
- 订单预览
  - 方法：POST
  - URL：`/api/orders/preview/`
  - 用途：计算总价、库存校验，不创建订单
  - 请求体：`items[]`，每项含 `product_id`、`sku_id`、`quantity`；可选 `coupon_user_id`
  - 响应：汇总金额与明细，或错误提示
- 订单详情
  - 方法：GET
  - URL：`/api/orders/<id>/`
  - 权限：支持买家、商户、平台侧权限判断
- 订单状态流转
  - 方法：POST
  - URL：`/api/orders/<id>/transition/`
- 确认订单
  - 方法：POST
  - URL：`/api/orders/<id>/confirm/`
- 完成订单
  - 方法：POST
  - URL：/api/orders/<id>/complete/
- 取消订单
  - 方法：POST
  - URL：`/api/orders/<id>/cancel/`
- 兼容旧路由
  - 更新：`/api/orders/<id>/update/`
  - 删除：`/api/orders/<id>/delete/`
- 订单项
  - 列表：`/api/orders/<order_id>/items/` 或 `/api/orders/<order_id>/details/`
  - 新增：`/api/orders/<order_id>/items/create/`
- 订单日志
  - 列表：`/api/orders/<order_id>/logs/`
  - 新增：`/api/orders/<order_id>/logs/create/`
- 支付
  - 支付列表：`/api/orders/payments/`
  - 创建支付：`/api/orders/payments/create/`
  - 支付方式列表：`/api/orders/pay-channels/`
  - 订单支付：`/api/orders/<order_id>/pay/`
  - 支付同步：`/api/orders/<order_id>/pay/sync/`
- 电子合同
  - 详情：`/api/orders/<order_id>/contract/`
  - 创建：`/api/orders/<order_id>/contract/create/`
  - 同步：`/api/orders/<order_id>/contract/sync/`
  - 撤销：`/api/orders/<order_id>/contract/revoke/`
- 退款
  - 列表：`/api/orders/refunds/`
  - 创建：`/api/orders/refunds/create/`
  - 详情：`/api/orders/refunds/<id>/`
  - 审批：`/api/orders/refunds/<id>/approve/`
  - 拒绝：`/api/orders/refunds/<id>/reject/`
  - 订单关联退款：`/api/orders/<order_id>/refunds/`

**章节来源**
- [orders/urls.py:1-48](https://github.com/lscmxlb/mall/blob/dev/back/orders/urls.py#L1-L48)
- [orders/views.py:12-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L12-L200)

### 工作流接口
工作流分为三类入口：
- 传统审批流程管理：`/workflow/`
- 新版流程与记录查询：`/api/workflow/`
- 审批策略与任务审批：`/api/workflow/`

- 流程定义
  - 列表：`/workflow/flows/`
  - 详情：`/workflow/flows/<id>/`
  - 创建：`/workflow/flows/create/`
- 流程记录
  - 列表：`/workflow/records/`
  - 详情：`/workflow/records/<id>/`
- 提交审批
  - 方法：POST
  - URL：`/workflow/submit/<content_type_id>/<object_id>/`
- 审批操作
  - 通过：`/workflow/approve/<record_id>/`
  - 拒绝：`/workflow/reject/<record_id>/`
- 新版流程与记录查询
  - 流程列表：`/api/workflow/processes/`
  - 流程详情：`/api/workflow/processes/<id>/`
  - 记录列表：`/api/workflow/records/`
  - 记录详情：`/api/workflow/records/<id>/`
- 审批策略
  - 列表：`/api/workflow/approval-policies/`
  - 创建：`/api/workflow/approval-policies/create/`
  - 详情：`/api/workflow/approval-policies/<id>/`
  - 更新：`/api/workflow/approval-policies/<id>/update/`
  - 删除：`/api/workflow/approval-policies/<id>/delete/`
- 审批任务
  - 列表：`/api/workflow/approvals/`
  - 详情：`/api/workflow/approvals/<id>/`
  - 通过：`/api/workflow/approvals/<id>/approve/`
  - 拒绝：`/api/workflow/approvals/<id>/reject/`
- 审批流配置
  - 列表：`/api/workflow/flows/`
  - 创建：`/api/workflow/flows/create/`
  - 更新：`/api/workflow/flows/<id>/update/`
  - 删除：`/api/workflow/flows/<id>/delete/`

**章节来源**
- [workflow/urls.py:1-22](https://github.com/lscmxlb/mall/blob/dev/back/workflow/urls.py#L1-L22)
- [workflow/urls_api.py:1-14](https://github.com/lscmxlb/mall/blob/dev/back/workflow/urls_api.py#L1-L14)
- [workflow/urls_approval.py:1-20](https://github.com/lscmxlb/mall/blob/dev/back/workflow/urls_approval.py#L1-L20)

### 角色与菜单接口
- 角色列表：`/api/roles/`
- 创建角色：`/api/roles/create/`
- 菜单列表：`/api/roles/menus/`
- 我的菜单树：`/api/roles/menus/mine/`
- 用户角色
  - 分配：`/api/roles/user/<user_id>/roles/`
  - 更新：`/api/roles/user/<user_id>/roles/update/`
- 角色详情：`/api/roles/<id>/`
- 更新角色：`/api/roles/<id>/update/`
- 删除角色：`/api/roles/<id>/delete/`
- 角色菜单
  - 列表：`/api/roles/<id>/menus/`
  - 更新：`/api/roles/<id>/menus/update/`

**章节来源**
- [roles/urls.py:1-17](https://github.com/lscmxlb/mall/blob/dev/back/roles/urls.py#L1-L17)

### 审计日志接口
- 日志列表：`/api/audit/logs/`
- 日志详情：`/api/audit/logs/<id>/`

**章节来源**
- [audit/urls.py:1-7](https://github.com/lscmxlb/mall/blob/dev/back/audit/urls.py#L1-L7)

### 文章与评论接口
- 文章列表：`/api/articles/`
- 创建文章：`/api/articles/create/`
- 文章详情：`/api/articles/<id>/`
- 更新文章：`/api/articles/<id>/update/`
- 删除文章：`/api/articles/<id>/delete/`
- 文章评论
  - 列表：`/api/articles/<article_id>/comments/`
  - 新增：`/api/articles/<article_id>/comments/create/`

**章节来源**
- [articles/urls.py:1-12](https://github.com/lscmxlb/mall/blob/dev/back/articles/urls.py#L1-L12)

### 购物车接口
- 购物车列表：`/api/cart/items/`
- 加入购物车：`/api/cart/add/`
- 更新购物车项：`/api/cart/update/`
- 移除购物车项：`/api/cart/remove/`
- 批量移除：`/api/cart/remove_batch/`
- 清空购物车：`/api/cart/clear/`
- 购物车计数：`/api/cart/count/`

**章节来源**
- [cart/urls.py:1-12](https://github.com/lscmxlb/mall/blob/dev/back/cart/urls.py#L1-L12)

### 优惠券接口
- 可领取券列表：`/api/coupons/`
- 领券：`/api/coupons/<coupon_id>/claim/`
- 我的券列表：`/api/coupons/my/`
- 优惠计算：`/api/coupons/<coupon_user_id>/calculate/`
- 管理端
  - 列表：`/api/coupons/admin/list/`
  - 创建：`/api/coupons/admin/create/`
  - 更新：`/api/coupons/admin/<id>/update/`
  - 删除：`/api/coupons/admin/<id>/delete/`
  - 使用日志：`/api/coupons/admin/usage-logs/`

**章节来源**
- [coupon/urls.py:1-16](https://github.com/lscmxlb/mall/blob/dev/back/coupon/urls.py#L1-L16)

### 品牌接口
- 品牌分类
  - 列表：`/api/brand/categories/`
  - 创建：`/api/brand/categories/create/`
- 品牌管理
  - 列表：`/api/brand/list/`
  - 创建：`/api/brand/create/`
  - 更新：`/api/brand/<id>/update/`
  - 删除：`/api/brand/<id>/delete/`

**章节来源**
- [brand/urls.py:1-13](https://github.com/lscmxlb/mall/blob/dev/back/brand/urls.py#L1-L13)

### 仓储接口
- 仓库管理
  - 列表：`/api/warehouse/list/`
  - 创建：`/api/warehouse/create/`
  - 更新：`/api/warehouse/<id>/update/`
- 仓库商品
  - 列表：`/api/warehouse/goods/`
  - 更新：`/api/warehouse/goods/<id>/update/`
  - 调整库存：`/api/warehouse/goods/adjust/`
- 库存变动
  - 列表：`/api/warehouse/movements/`

**章节来源**
- [warehouse/urls.py:1-15](https://github.com/lscmxlb/mall/blob/dev/back/warehouse/urls.py#L1-L15)

### 快递接口
- 快递列表（公开）：`/api/express/list/`
- 管理端
  - 列表：`/api/express/admin/list/`
  - 创建：`/api/express/admin/create/`
  - 更新：`/api/express/admin/<id>/update/`
  - 删除：`/api/express/admin/<id>/delete/`

**章节来源**
- [express/urls.py:1-12](https://github.com/lscmxlb/mall/blob/dev/back/express/urls.py#L1-L12)

## 依赖关系分析
- 认证依赖：
  - DRF 的 TokenAuthentication 与 SessionAuthentication
  - Django 的 authenticate、login、logout
  - 微信小程序登录依赖外部微信接口（code2session），并通过 WechatBinding 表绑定 openid
- 商品依赖：
  - listings 服务用于商城 listing 管理与上下架
  - ProductImage 与 MediaFile 关联媒体资源
- 订单依赖：
  - orders.services 提供状态转换、支付、退款、合同等业务流程
  - roles.services.has_permission 提供权限判断
  - warehouse.services.available_stock 提供库存校验
- 工作流依赖：
  - workflow.views_* 提供流程、策略与审批任务视图
  - workflow.urls_* 将不同职责的路由聚合到统一命名空间

```mermaid
graph LR
    Auth["认证模块"] --> Orders["订单模块"]
    Products["商品模块"] --> Orders
    Products --> Cart["购物车模块"]
    Products --> Coupon["优惠券模块"]
    Orders --> Payment["支付与合同"]
    Orders --> Refund["退款"]
    Workflow["工作流模块"] --> Orders
    Roles["角色与菜单"] --> Auth
    Audit["审计日志"] --> Orders
```

**图表来源**
- [authentication/views.py:12-178](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L12-L178)
- [products/views.py:12-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L12-L200)
- [orders/views.py:12-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L12-L200)
- [workflow/urls_api.py:1-14](https://github.com/lscmxlb/mall/blob/dev/back/workflow/urls_api.py#L1-L14)

**章节来源**
- [authentication/views.py:12-178](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L12-L178)
- [products/views.py:12-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L12-L200)
- [orders/views.py:12-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L12-L200)

## 性能与扩展性
- 列表分页：商品、订单等列表接口支持 `page`、`page_size`，避免一次性返回大量数据。
- 预加载优化：商品列表使用 select_related/prefetch_related 减少 N+1 查询；订单详情预加载子单、支付、退款等。
- 状态过滤与排序：商品列表支持按状态、价格、销量排序；订单列表支持按状态、商户、渠道筛选。
- 幂等性：商品上下架接口为幂等；工作流审批与订单状态流转建议客户端做好重试保护。
- 扩展点：
  - 多版本路由：产品与订单存在多个 urls_p1、urls_p2、urls_p5 等，便于分阶段演进与灰度发布。
  - 服务插件：service_plugins 提供外部回调与租户平面入口，便于接入第三方能力。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 认证问题
  - 401 未认证：检查是否携带有效 Token 或处于已登录会话；可通过 `/api/auth/status/` 检查。
  - 400 请求格式错误：检查 JSON 字段名称与必填项；微信登录需传入 `code`。
- 商品问题
  - 404 产品不存在：非管理员仅可见已发布且在售商品；若返回 404，请检查商品状态与商城 listing。
  - 400 删除失败：商品被订单或 SKU 引用时需先归档或解绑。
- 订单问题
  - 404 订单不存在：检查权限，非管理员只能查看本人订单；商户只能查看所属商户订单。
  - 400 下单失败：检查商品状态、规格选择、库存可用性；可使用预览接口定位问题。
- 工作流问题
  - 提交审批失败：检查 content_type_id 与 object_id 是否正确；审批策略与流程是否配置。
- 审计日志
  - 无法查看日志：检查用户是否具有相应权限；审计日志通常用于合规与追溯。

**章节来源**
- [authentication/views.py:12-110](https://github.com/lscmxlb/mall/blob/dev/back/authentication/views.py#L12-L110)
- [products/views.py:12-200](https://github.com/lscmxlb/mall/blob/dev/back/products/views.py#L12-L200)
- [orders/views.py:12-200](https://github.com/lscmxlb/mall/blob/dev/back/orders/views.py#L12-L200)

## 结论
本 API 文档以 Django + DRF 的实际路由与视图为依据，系统化梳理了认证、用户、商品、订单、工作流及若干支撑模块的接口规范。集成方应优先从认证开始，获取 Token 或建立会话，再按模块顺序调用对应端点。对于商品与订单等强业务接口，建议结合预览、状态流转与权限规则进行测试与调试。

[本节为总结性内容，不直接分析具体文件]