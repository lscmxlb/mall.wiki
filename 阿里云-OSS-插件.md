# 阿里云 OSS 插件

> **本文引用的文件**   
> - [aliyunoss.py](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/aliyunoss.py)
> - [aliyun_oss.py](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/adapters/aliyun_oss.py)
> - [protocol.py](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/protocol.py)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性考虑](#性能与可靠性考虑)
8. [配置参数说明](#配置参数说明)
9. [常见问题与排错](#常见问题与排错)
10. [结论](#结论)

## 引言
本文面向需要接入或维护阿里云对象存储（OSS）上传能力的后端开发者，围绕仓库中“阿里云 OSS 插件”的实现进行完整解析。重点覆盖：
- OSS V1 签名算法（HMAC-SHA1）的生成过程；
- Authorization 请求头构造；
- PUT Object 操作的 HTTP 请求构建与 endpoint 规范化；
- 网络异常捕获、HTTPError 处理与服务端错误码处理；
- URL 生成规则与对象访问权限最佳实践；
- 适配器双凭证模式（平台共享 / 租户自有）及调试回退机制；
- 配置项说明和常见上传错误的排查方案。

## 项目结构
本次文档涉及的核心代码位于 `back/service_plugins` 目录下，采用“协议 + 底层 SDK + 适配器”的分层组织方式：
- `protocol.py`：定义插件协议、基类、注册机制与通用错误类型；
- `aliyunoss.py`：封装 OSS V1 直连上传逻辑，实现签名、请求构造与异常转换；
- `adapters/aliyun_oss.py`：OSS 插件适配器，负责凭证选择、对象键命名、调试模式与业务入口；
- 上层业务通过适配器调用上传能力，不直接感知底层 OSS 细节。

```mermaid
graph TB
    A["业务服务<br/>content/views.py"] --> B["适配器 AliyunOssAdapter<br/>adapters/aliyun_oss.py"]
    B --> C["OSS 直连客户端 put_object<br/>service_plugins/aliyunoss.py"]
    C --> D["urllib.request.urlopen<br/>Python 标准库"]
    D --> E["阿里云 OSS 服务端"]
```

**图表来源**
- [aliyun_oss.py:28-85](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/adapters/aliyun_oss.py#L28-L85)
- [aliyunoss.py:1-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/aliyunoss.py#L1-L72)

**章节来源**
- [aliyunoss.py:1-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/aliyunoss.py#L1-L72)
- [aliyun_oss.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/adapters/aliyun_oss.py#L1-L85)
- [protocol.py:1-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/protocol.py#L1-L72)

## 核心组件
本插件由三个关键模块组成：

| 组件 | 职责 | 关键行为 |
|---|---|---|
| `AliyunOssAdapter` | 适配器入口 | 接收 `upload` 动作，校验参数，选择凭证模式，生成对象键，并调用底层上传 |
| `put_object` | OSS 直连上传 | 构造 OSS V1 签名、PUT 请求、发送请求、统一异常转 `ServicePluginError` |
| `ServicePluginError` | 插件业务错误 | 所有配置缺失、上游拒绝等错误均抛此异常，上层统一转为 400 |

**章节来源**
- [aliyun_oss.py:28-85](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/adapters/aliyun_oss.py#L28-L85)
- [aliyunoss.py:1-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/aliyunoss.py#L1-L72)
- [protocol.py:16-22](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/protocol.py#L16-L22)

## 架构总览
从业务调用到 OSS 返回的整体流程如下：

```mermaid
sequenceDiagram
    participant Caller as "业务服务"
    participant Adapter as "AliyunOssAdapter"
    participant Client as "put_object"
    participant Network as "urlopen"
    participant OSS as "阿里云 OSS"

    Caller->>Adapter: invoke("upload", payload, config)
    Adapter->>Adapter: 校验 filename/content/content_type
    Adapter->>Adapter: 选择凭证模式并组装 key
    Adapter->>Client: put_object(access_key_id, access_key_secret, bucket, endpoint, key, content, content_type)
    Client->>Client: 计算 HMAC-SHA1 签名
    Client->>Network: 发起 PUT 请求
    Network->>OSS: 发送带 Authorization 的请求
    OSS-->>Network: 返回状态码与响应头
    Network-->>Client: 返回响应或抛出 HTTPError
    Client-->>Adapter: 返回 {url, etag} 或抛出 ServicePluginError
    Adapter-->>Caller: 返回 {key, url, etag}
```

**图表来源**
- [aliyun_oss.py:28-85](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/adapters/aliyun_oss.py#L28-L85)
- [aliyunoss.py:20-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/aliyunoss.py#L20-L72)

## 详细组件分析

### 阿里云 OSS 直连客户端 `put_object`
该函数是 OSS V1 签名上传的唯一出口，负责：
- endpoint 规范化；
- 对象 URL 构造；
- 字符串签名字符串构造；
- HMAC-SHA1 签名生成；
- Authorization 请求头设置；
- 网络请求与异常统一处理；
- 成功结果提取。

#### 签名算法与 Authorization 构造
签名流程如下：
1. 使用 RFC 2822 格式生成 UTC 时间戳，放入 `Date` 请求头；
2. 构造规范资源 `/bucket/key`；
3. 拼接待签名字符串：`方法\n内容类型\n日期\n规范资源`；
4. 使用 `access_key_secret` 作为密钥，对字符串进行 HMAC-SHA1 计算；
5. 对签名结果进行 Base64 编码；
6. 设置 `Authorization: OSS access_key_id:signature`。

```mermaid
flowchart TD
    Start(["进入 put_object"]) --> BuildDate["生成 Date 时间戳"]
    BuildDate --> BuildResource["构造 canonical_resource = /bucket/key"]
    BuildResource --> BuildString["拼接 string_to_sign<br/>method\\ncontent_type\\ndate\\ncanonical_resource"]
    BuildString --> ComputeHmac["hmac.new(secret, message, sha1)"]
    ComputeHmac --> Base64["Base64 编码签名"]
    Base64 --> SetAuth["构造 Authorization: OSS access_key_id:signature"]
    SetAuth --> SendRequest["发起 PUT 请求"]
    SendRequest --> CheckStatus{"HTTP 状态为 200/201 ?"}
    CheckStatus -->|否| RaiseError["抛出 ServicePluginError"]
    CheckStatus -->|是| ExtractHeaders["提取 ETag、x-oss-request-id"]
    ExtractHeaders --> ReturnResult(["返回 url、etag、request_id"])
```

**图表来源**
- [aliyunoss.py:20-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/aliyunoss.py#L20-L72)

#### endpoint 规范化与 URL 生成
endpoint 规范化函数会：
- 去除首尾空白；
- 去除末尾斜杠；
- 去掉 `https://` 或 `http://` 前缀；
- 若 host 不以 `bucket.` 开头，则自动补全为 `bucket.endpoint`；
- 最终 URL 以 HTTPS 形式拼接，并对 key 进行 URL 编码。

这意味着：
- 如果 endpoint 已经是 `bucket.example.com`，不会重复添加 bucket；
- 如果 endpoint 是 `example.com`，会自动拼接成 `bucket.example.com`；
- key 中的特殊字符会被安全编码，避免路径损坏。

#### HTTP 请求与超时
- 使用 Python 标准库 `urllib.request.Request` 构造请求；
- 方法固定为 `PUT`；
- 请求体为原始字节数据；
- 设置 `Date`、`Content-Type`、`Authorization` 三个关键请求头；
- 全局超时时间为 15 秒。

#### 网络异常与错误处理
该函数对两类异常做了明确区分：

| 异常类型 | 触发场景 | 处理方式 |
|---|---|---|
| `HTTPError` | 服务端返回非成功状态码 | 尝试读取响应体前 200 字节作为 detail，包装为 `ServicePluginError`，并保留原始异常 |
| 其他异常 | 连接失败、DNS 解析失败、超时、SSL 错误等 | 包装为 `ServicePluginError`，包含原始异常信息 |
| 非 200/201 状态码 | 正常响应但状态码不是 200 或 201 | 同样抛出 `ServicePluginError` |

这种设计确保：
- 上层调用方无需区分网络层异常与业务异常；
- 所有上传失败都统一以 `ServicePluginError` 向上抛出；
- 前端或 API 层可将该异常映射为 400 错误。

**章节来源**
- [aliyunoss.py:1-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/aliyunoss.py#L1-L72)
- [protocol.py:16-22](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/protocol.py#L16-L22)

### 适配器 `AliyunOssAdapter`
适配器是业务侧与 OSS 直连客户端之间的桥梁，承担以下职责：

#### 动作分发
- 仅支持 `upload` 操作；
- 不支持的动作会抛出 `ServicePluginError`。

#### 对象键生成策略
对象键由三部分构成：
1. 前缀：优先使用租户配置的 `path_prefix`；
2. 随机标识：使用 UUID hex 值；
3. 后缀：保留原文件名扩展名。

文件名会经过清洗：
- 反斜杠替换为正斜杠；
- 只取最后一段文件名；
- 移除不安全字符；
- 去除首尾点号；
- 最大长度限制为 120；
- 若清洗后为空，则回退为 `upload`。

#### 双凭证模式
适配器根据租户的凭证模式决定使用哪组配置：

| 凭证模式 | 配置来源 | 默认对象前缀 |
|---|---|---|
| 平台提供者 | 平台共享配置 | `tenants/<租户编码>/` |
| 租户自有 | 租户独立配置 | 空前缀 |

未配置凭证时，会抛出 `ServicePluginError`，提示缺少 `access_key_id`、`access_key_secret`、`bucket` 或 `endpoint`。

#### 调试与测试回退
当运行在 DEBUG 或 TESTING 环境时，适配器启用确定性 mock：
- 不发起真实网络请求；
- 对象键以 `mock_oss_` 前缀标记；
- 返回 URL 前缀为 `https://mock.oss.local/`；
- 返回结果中包含 `debug: True`。

生产环境中，即使缺少适配器也会拒绝执行，防止误用。

```mermaid
classDiagram
    class PluginAdapter {
        +string code
        +invoke(tenant_plugin, action, payload, config)
        +callback(tenant_plugin, request)
        +reconcile(tenant_plugin)
    }

    class AliyunOssAdapter {
        +string code = "aliyun_oss"
        +invoke(tenant_plugin, action, payload, config)
        -_prefix(tenant_plugin, config)
        -_storage(tenant_plugin, config)
        -_upload(tenant_plugin, payload, config)
    }

    class ServicePluginError

    class aliyunoss_put_object {
        +put_object(access_key_id, access_key_secret, bucket, endpoint, key, content, content_type)
    }

    PluginAdapter <|-- AliyunOssAdapter
    AliyunOssAdapter --> aliyunoss_put_object : "调用"
    AliyunOssAdapter --> ServicePluginError : "抛出"
```

**图表来源**
- [protocol.py:16-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/protocol.py#L16-L72)
- [aliyun_oss.py:28-85](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/adapters/aliyun_oss.py#L28-L85)
- [aliyunoss.py:20-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/aliyunoss.py#L20-L72)

**章节来源**
- [aliyun_oss.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/adapters/aliyun_oss.py#L1-L85)
- [protocol.py:16-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/protocol.py#L16-L72)

## 依赖关系分析
该插件的依赖层次清晰，耦合度低：

```mermaid
graph LR
    P["protocol.py<br/>ServicePluginError / PluginAdapter"] --> A["adapters/aliyun_oss.py<br/>AliyunOssAdapter"]
    P --> O["aliyunoss.py<br/>put_object"]
    A --> O
    O --> U["urllib.request<br/>Request / urlopen"]
    O --> H["hashlib / hmac / base64<br/>签名计算"]
```

- `aliyunoss.py` 只依赖标准库和 `ServicePluginError`；
- `aliyun_oss.py` 依赖协议层、模型枚举以及 `aliyunoss.py`；
- 业务层只需知道适配器接口，无需关心签名细节；
- 未发现循环依赖。

**图表来源**
- [aliyunoss.py:1-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/aliyunoss.py#L1-L72)
- [aliyun_oss.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/adapters/aliyun_oss.py#L1-L85)
- [protocol.py:1-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/protocol.py#L1-L72)

**章节来源**
- [aliyunoss.py:1-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/aliyunoss.py#L1-L72)
- [aliyun_oss.py:1-85](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/adapters/aliyun_oss.py#L1-L85)
- [protocol.py:1-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/protocol.py#L1-L72)

## 性能与可靠性考虑

### 性能特征
- 单次上传为同步阻塞调用；
- 使用 Python 标准库，无额外第三方依赖；
- 网络超时统一为 15 秒；
- 对象键采用 UUID 随机化，适合高并发写入不同对象；
- 文件名清洗会引入正则匹配和字符串处理，但输入规模通常很小，开销可忽略。

### 可靠性建议
- 建议在业务层增加重试机制，对可重试的网络异常进行有限次重试；
- 对大文件上传建议分片或流式上传，避免一次性加载到内存；
- 应监控 OSS 返回的 `x-oss-request-id`，便于问题追踪；
- 建议在生产环境关闭 DEBUG 模式，避免 mock URL 被误用。

[本节为通用指导，不直接分析具体源码]

## 配置参数说明

### 适配器配置项
| 参数 | 是否必填 | 说明 | 示例或默认行为 |
|---|---:|---|---|
| `access_key_id` | 是 | 阿里云 AccessKey ID | 从平台配置或租户配置读取 |
| `access_key_secret` | 是 | 阿里云 AccessKey Secret | 用于 HMAC-SHA1 签名 |
| `bucket` | 是 | OSS Bucket 名称 | 必须与 endpoint 配合 |
| `endpoint` | 是 | OSS 访问域名或 Endpoint | 会自动补全 `bucket.` 前缀 |
| `path_prefix` | 否 | 对象键前缀 | 平台模式缺省为 `tenants/<租户编码>/` |

### 上传载荷字段
| 字段 | 类型 | 是否必填 | 说明 |
|---|---|---:|---|
| `filename` | 字符串 | 是 | 原始文件名，会进行清洗和扩展名保留 |
| `content` | 字节数组 | 是 | 要上传的二进制数据 |
| `content_type` | 字符串 | 否 | 内容类型，缺省为 `application/octet-stream` |

### 返回值
| 字段 | 类型 | 说明 |
|---|---|---|
| `key` | 字符串 | 对象在 OSS 中的键 |
| `url` | 字符串 | 对象的 HTTPS 访问地址 |
| `etag` | 字符串 | OSS 返回的实体标签，已去除引号 |
| `debug` | 布尔值 | 是否为调试 mock 模式 |

**章节来源**
- [aliyun_oss.py:28-85](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/adapters/aliyun_oss.py#L28-L85)
- [aliyunoss.py:20-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/aliyunoss.py#L20-L72)

## 常见问题与排错

### 1. 上传失败：凭证未配置
**现象**：抛出插件业务错误，提示存储凭证未配置。  
**原因**：`access_key_id`、`access_key_secret`、`bucket` 或 `endpoint` 至少有一个为空。  
**处理**：
- 检查平台配置或租户配置是否完整；
- 确认凭证模式是否正确；
- 确认 endpoint 与 bucket 对应。

**章节来源**
- [aliyun_oss.py:63-72](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/adapters/aliyun_oss.py#L63-L72)

### 2. 上传失败：HTTP 状态码异常
**现象**：抛出 `ServicePluginError`，包含 HTTP 状态码和部分响应体。  
**可能原因**：
- 签名不正确；
- AccessKey 无效或被禁用；
- Bucket 不存在；
- 权限不足；
- 请求体大小超限。

**处理**：
- 核对 `access_key_id` 和 `access_key_secret`；
- 核对 bucket 名称与 endpoint；
- 查看 OSS 控制台权限策略；
- 检查文件大小和内容类型。

**章节来源**
- [aliyunoss.py:44-66](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/aliyunoss.py#L44-L66)

### 3. 上传失败：网络连接异常
**现象**：抛出 `ServicePluginError`，包含原始异常信息。  
**可能原因**：
- DNS 解析失败；
- 网络不可达；
- SSL 证书问题；
- 代理配置错误；
- 超时。

**处理**：
- 检查服务器外网连通性；
- 检查防火墙和代理设置；
- 检查 endpoint 是否可解析；
- 适当调整业务层重试策略。

**章节来源**
- [aliyunoss.py:57-66](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/aliyunoss.py#L57-L66)

### 4. 调试模式下返回 mock URL
**现象**：返回的 URL 前缀为 `https://mock.oss.local/`，且 `debug` 为真。  
**原因**：当前运行环境启用了 DEBUG 或 TESTING。  
**处理**：
- 生产环境确保关闭 DEBUG；
- 测试环境可接受 mock URL；
- 不要将 mock URL 暴露给外部用户。

**章节来源**
- [aliyun_oss.py:45-61](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/adapters/aliyun_oss.py#L45-L61)

### 5. 文件名被修改
**现象**：上传后的文件名与原始文件名不一致。  
**原因**：文件名会进行清洗，去除不安全字符、截断长度、保留扩展名。  
**处理**：
- 上传前传入规范的中文或英文文件名；
- 如需保留原始文件名，可在业务层单独记录；
- 避免使用极端特殊字符。

**章节来源**
- [aliyun_oss.py:20-33](https://github.com/lscmxlb/mall/blob/dev/back/service_plugins/adapters/aliyun_oss.py#L20-L33)

### 6. URL 访问权限控制最佳实践
当前实现生成的 URL 是标准的 OSS 对象地址，是否可直接公开访问取决于 OSS Bucket 的权限策略：
- 若 Bucket 为私有读写，则访问时需要签名 URL 或临时授权；
- 若 Bucket 允许公共读，则可直接访问；
- 建议结合业务需求设置最小权限原则；
- 对于敏感文件，建议使用服务端签名下载或临时令牌；
- 不应将 `access_key_secret` 泄露到前端。

[本节为通用安全建议，不直接分析具体源码]

## 结论
本项目的阿里云 OSS 插件实现简洁、边界清晰：
- 底层 `put_object` 专注签名、请求构造与异常转换；
- 适配器 `AliyunOssAdapter` 专注凭证选择、对象键策略和调试模式；
- 协议层提供统一的插件抽象和业务错误类型；
- 整体不引入第三方依赖，便于维护和审计。

在实际使用中，建议重点关注：
- 正确配置凭证和 endpoint；
- 理解签名失败与网络异常的差异；
- 合理设置 Bucket 权限；
- 在生产环境关闭调试回退；
- 对大文件和弱网场景补充重试与监控。