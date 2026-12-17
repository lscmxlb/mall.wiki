# Docker 容器化部署

> **本文引用的文件**   
> - [mall/back/requirements.txt](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt)
> - [mall/back/django_project/settings.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py)
> - [mall/back/django_project/wsgi.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/wsgi.py)
> - [mall/back/django_project/asgi.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/asgi.py)
> - [mall/back/django_project/db_routers.py](https://github.com/lscmxlb/mall/blob/dev/back/django_project/db_routers.py)
> - [mall/front/package.json](https://github.com/lscmxlb/mall/blob/dev/front/package.json)
> - [mall/admin/package.json](https://github.com/lscmxlb/mall/blob/dev/admin/package.json)
> - [mall/.github/workflows/ci.yml](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml)
> - [mall/scripts/dev.sh](https://github.com/lscmxlb/mall/blob/dev/scripts/dev.sh)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与镜像优化](#性能与镜像优化)
8. [服务编排与网络隔离](#服务编排与网络隔离)
9. [数据持久化方案](#数据持久化方案)
10. [生产环境发布与版本管理](#生产环境发布与版本管理)
11. [故障排查指南](#故障排查指南)
12. [结论](#结论)

## 引言
本文件面向仓库中的电商多端系统，提供完整的 Docker 容器化部署方案。当前仓库尚未包含 Dockerfile、docker-compose 或 .dockerignore，因此本文基于现有后端 Django 应用、前端静态资源构建产物以及 CI 流水线，给出可直接落地的多阶段构建、镜像优化和服务编排设计，并说明数据库与缓存的容器化策略、网络隔离和数据持久化实践。

## 项目结构
仓库采用前后端分离架构：
- 后端：Django + Django REST Framework，位于 `mall/back`，使用 WSGI 入口运行。
- 管理后台前端：React + Vite，位于 `mall/admin`，构建后输出静态资源。
- H5 商城前端：React + Vite，位于 `mall/front`，构建后输出静态资源。
- CI：GitHub Actions 负责后端检查测试和前端构建。
- 本地开发脚本：`scripts/dev.sh` 用于一键启动后端与两个前端开发服务器。

```mermaid
graph TB
    subgraph "仓库根"
        back["back<br/>Django 后端"]
        admin["admin<br/>管理后台前端"]
        front["front<br/>H5 商城前端"]
        ci[".github/workflows/ci.yml<br/>CI 流水线"]
        dev["scripts/dev.sh<br/>本地开发脚本"]
    end

    back -->|"WSGI 应用"| wsgi["django_project/wsgi.py"]
    back -->|"配置"| settings["django_project/settings.py"]
    back -->|"双库路由"| db_router["django_project/db_routers.py"]
    admin -->|"Vite 构建"| admin_dist["admin/dist"]
    front -->|"Vite 构建"| front_dist["front/dist"]
    ci -->|"构建与测试"| back
    ci -->|"构建"| admin
    ci -->|"构建"| front
    dev -->|"启动"| back
    dev -->|"启动"| admin
    dev -->|"启动"| front
```

**图表来源**
- [mall/back/django_project/wsgi.py:1-16](https://github.com/lscmxlb/mall/blob/dev/back/django_project/wsgi.py#L1-L16)
- [mall/back/django_project/settings.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L200)
- [mall/back/django_project/db_routers.py:1-32](https://github.com/lscmxlb/mall/blob/dev/back/django_project/db_routers.py#L1-L32)
- [mall/front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)
- [mall/admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)
- [mall/.github/workflows/ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)
- [mall/scripts/dev.sh:1-48](https://github.com/lscmxlb/mall/blob/dev/scripts/dev.sh#L1-L48)

**章节来源**
- [mall/back/django_project/wsgi.py:1-16](https://github.com/lscmxlb/mall/blob/dev/back/django_project/wsgi.py#L1-L16)
- [mall/back/django_project/settings.py:1-200](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L200)
- [mall/back/django_project/db_routers.py:1-32](https://github.com/lscmxlb/mall/blob/dev/back/django_project/db_routers.py#L1-L32)
- [mall/front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)
- [mall/admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)
- [mall/.github/workflows/ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)
- [mall/scripts/dev.sh:1-48](https://github.com/lscmxlb/mall/blob/dev/scripts/dev.sh#L1-L48)

## 核心组件
- Django 后端：
  - WSGI 应用入口暴露 `application`，加载 `django_project.settings`。
  - 设置项包含安全密钥、调试开关、允许的 Host、CORS、CSRF、会话引擎、缓存后端等。
  - 默认数据库为 SQLite，存在 `default` 与 `control` 双平面；通过路由实现控制平面与租户平面读写分离。
- 前端：
  - `admin` 与 `front` 均使用 Vite 构建 TypeScript React 应用，脚本包含 `dev`、`build`、`preview`。
- CI：
  - Python 3.14 安装依赖、执行 Django check 与 pytest，并显式指定测试 App 列表。
  - Node.js 24 构建 `admin` 与 `front`，npm 缓存依赖。

**章节来源**
- [mall/back/django_project/wsgi.py:1-16](https://github.com/lscmxlb/mall/blob/dev/back/django_project/wsgi.py#L1-L16)
- [mall/back/django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [mall/back/django_project/db_routers.py:1-32](https://github.com/lscmxlb/mall/blob/dev/back/django_project/db_routers.py#L1-L32)
- [mall/front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)
- [mall/admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)
- [mall/.github/workflows/ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)

## 架构总览
建议的服务拓扑如下：
- Nginx：反向代理，统一入口，按路径分发到后端 API、管理后台静态资源和 H5 静态资源。
- Django 应用：WSGI 进程，连接 Redis 缓存、MySQL/PostgreSQL 数据库。
- Redis：缓存与会话（可选）。
- MySQL/PostgreSQL：持久化业务数据与控制平面数据。
- 可选：Celery Worker 处理异步任务（当前仓库未显式引入 Celery，但可作为扩展）。

```mermaid
graph TB
    Client["客户端浏览器/小程序/H5"]
    Nginx["Nginx 反向代理"]
    Django["Django 应用<br/>WSGI"]
    AdminFE["管理后台静态资源<br/>admin/dist"]
    FrontFE["H5 商城静态资源<br/>front/dist"]
    Redis["Redis 缓存"]
    DB["数据库<br/>MySQL/PostgreSQL"]

    Client --> Nginx
    Nginx -->|/api/*| Django
    Nginx -->|/admin/*| AdminFE
    Nginx -->|/h5/*| FrontFE
    Django --> Redis
    Django --> DB
```

该图为概念性架构图，不直接映射具体代码文件。

## 详细组件分析

### 后端 Django 应用容器化
- 运行入口：
  - WSGI 应用由 `wsgi.py` 暴露 `application`，适合 gunicorn/uwsgi 运行。
  - ASGI 应用由 `asgi.py` 暴露 `application`，可用于 WebSocket 或特定异步场景。
- 配置与环境变量：
  - `DJANGO_SECRET_KEY`、`DJANGO_DEBUG`、`DJANGO_ALLOWED_HOSTS` 等环境变量驱动行为。
  - `SESSION_ENGINE` 默认为 signed cookies；可切换为 Redis 存储提升横向扩展能力。
  - `CACHES` 默认使用 `LocMemCache`；生产应切换到 Redis 或 Memcached。
- 数据库：
  - 默认 SQLite，不适合生产；应迁移到 MySQL/PostgreSQL。
  - 双平面数据库：`default` 租户平面、`control` 控制平面，由 `db_routers.ControlPlaneRouter` 控制读写。
  - 迁移命令需分别对 `default` 与 `control` 执行。

```mermaid
flowchart TD
    Start(["容器启动"]) --> LoadEnv["加载环境变量<br/>SECRET_KEY/DEBUG/ALLOWED_HOSTS"]
    LoadEnv --> InitSettings["初始化 Django Settings"]
    InitSettings --> CheckDB["选择数据库后端<br/>SQLite/MySQL/PostgreSQL"]
    CheckDB --> Migrate["执行迁移<br/>default 与 control 双库"]
    Migrate --> RunWSGI["启动 WSGI 服务<br/>gunicorn/uwsgi"]
    RunWSGI --> Ready(["服务就绪"])
```

**图表来源**
- [mall/back/django_project/wsgi.py:1-16](https://github.com/lscmxlb/mall/blob/dev/back/django_project/wsgi.py#L1-L16)
- [mall/back/django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [mall/back/django_project/db_routers.py:1-32](https://github.com/lscmxlb/mall/blob/dev/back/django_project/db_routers.py#L1-L32)

**章节来源**
- [mall/back/django_project/wsgi.py:1-16](https://github.com/lscmxlb/mall/blob/dev/back/django_project/wsgi.py#L1-L16)
- [mall/back/django_project/asgi.py:1-16](https://github.com/lscmxlb/mall/blob/dev/back/django_project/asgi.py#L1-L16)
- [mall/back/django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [mall/back/django_project/db_routers.py:1-32](https://github.com/lscmxlb/mall/blob/dev/back/django_project/db_routers.py#L1-L32)

### 前端静态资源构建与托管
- `admin` 与 `front` 均为 Vite + TypeScript + React 应用，构建命令为 `tsc && vite build`。
- 构建产物位于各自 `dist` 目录，适合由 Nginx 直接托管静态资源。
- CI 中已包含 npm 依赖缓存与构建步骤。

```mermaid
sequenceDiagram
    participant Dev as "开发者"
    participant CI as "CI 流水线"
    participant Admin as "admin 前端"
    participant Front as "front 前端"
    participant Nginx as "Nginx"

    Dev->>CI: 推送代码
    CI->>Admin: npm ci + tsc + vite build
    CI->>Front: npm ci + tsc + vite build
    Admin-->>CI: dist 静态资源
    Front-->>CI: dist 静态资源
    CI-->>Nginx: 挂载 dist 目录
    Dev->>Nginx: 访问 /admin/* 与 /h5/*
```

**图表来源**
- [mall/admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)
- [mall/front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)
- [mall/.github/workflows/ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)

**章节来源**
- [mall/admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)
- [mall/front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)
- [mall/.github/workflows/ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)

### 多阶段构建流程设计
建议将构建过程拆分为多个阶段，减少最终镜像体积并提高可重复性：
- 构建阶段一：Node.js 基础镜像，安装前端依赖并构建 `admin` 与 `front` 静态资源。
- 构建阶段二：Python 精简基础镜像，安装 Django 依赖，拷贝静态资源与后端代码。
- 运行阶段三：最小运行时镜像，仅包含 WSGI 服务与必要系统库。

```mermaid
flowchart TD
    A["源码检出"] --> B["阶段一：前端构建<br/>Node.js 镜像"]
    B --> C["产出：admin/dist, front/dist"]
    C --> D["阶段二：后端构建<br/>Python 镜像"]
    D --> E["安装 Django 依赖<br/>收集静态资源"]
    E --> F["阶段三：运行镜像<br/>gunicorn/uwsgi"]
    F --> G["对外暴露端口"]
```

该图展示概念性多阶段构建流程，不直接映射具体 Dockerfile。

### 服务编排与服务发现
建议使用 docker-compose 编排以下服务：
- `web`：Nginx 反向代理。
- `app`：Django WSGI 应用。
- `redis`：缓存服务。
- `db`：MySQL 或 PostgreSQL。
- `nginx-admin`：可选，单独托管管理后台静态资源（也可合并到主 Nginx）。

各服务通过自定义网络通信，外部仅暴露 Nginx 端口。

**章节来源**
- [mall/back/django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [mall/scripts/dev.sh:1-48](https://github.com/lscmxlb/mall/blob/dev/scripts/dev.sh#L1-L48)

## 依赖关系分析
- 后端依赖：
  - Django、DRF、CORS、Redis 客户端、阿里云短信 SDK、微信支付 SDK 等。
- 前端依赖：
  - React、Ant Design、Vite、TypeScript 等。
- CI 依赖：
  - Python 3.14、Node.js 24。

```mermaid
graph LR
    BackReq["back/requirements.txt"] --> Django["Django"]
    BackReq --> DRF["Django REST Framework"]
    BackReq --> CORS["corsheaders"]
    BackReq --> RedisPy["redis"]
    BackReq --> Aliyun["阿里云短信 SDK"]
    BackReq --> WechatPay["微信支付 SDK"]

    AdminPkg["admin/package.json"] --> React["React"]
    AdminPkg --> Antd["Ant Design"]
    AdminPkg --> Vite["Vite"]
    AdminPkg --> TS["TypeScript"]

    FrontPkg["front/package.json"] --> React
    FrontPkg --> Antd
    FrontPkg --> Vite
    FrontPkg --> TS

    CI[".github/workflows/ci.yml"] --> BackReq
    CI --> AdminPkg
    CI --> FrontPkg
```

**图表来源**
- [mall/back/requirements.txt:1-22](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt#L1-L22)
- [mall/admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)
- [mall/front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)
- [mall/.github/workflows/ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)

**章节来源**
- [mall/back/requirements.txt:1-22](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt#L1-L22)
- [mall/admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)
- [mall/front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)
- [mall/.github/workflows/ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)

## 性能与镜像优化
- 使用多阶段构建，将 Node.js 构建环境与 Python 运行时分离，避免最终镜像携带构建工具链。
- 前端静态资源预构建，减少运行时编译开销。
- Python 镜像选择精简基础镜像（如 slim 或 distroless），裁剪非必要系统包。
- 依赖缓存：在 CI 中启用 pip 与 npm 缓存，缩短构建时间。
- 静态文件收集：Django 在生产模式下收集静态资源，由 Nginx 直接托管。
- 会话与缓存：生产环境建议将 `SESSION_ENGINE` 与 `CACHES` 切换为 Redis，支持水平扩展。

[本节为通用指导，不直接分析具体文件]

## 服务编排与网络隔离
推荐 docker-compose 服务定义要点：
- 自定义网络：所有业务服务加入同一网络，外部仅暴露 Nginx 端口。
- 环境变量：
  - `DJANGO_SECRET_KEY`、`DJANGO_DEBUG=0`、`DJANGO_ALLOWED_HOSTS`。
  - 数据库连接参数、Redis 地址。
- 健康检查：
  - Django 应用通过 `/api/health` 或 Django check 命令进行健康探测。
  - Redis 与数据库通过内置健康检查或 TCP 探针。
- 日志与监控：
  - 统一收集容器日志，结合 Prometheus/Grafana 监控关键指标。

```mermaid
graph TB
    Compose["docker-compose"]
    Nginx["Nginx 服务"]
    App["Django 应用"]
    Redis["Redis 服务"]
    DB["数据库服务"]
    Net["自定义网络"]

    Compose --> Nginx
    Compose --> App
    Compose --> Redis
    Compose --> DB
    Nginx --- Net
    App --- Net
    Redis --- Net
    DB --- Net
```

该图为概念性编排图，不直接映射具体 compose 文件。

**章节来源**
- [mall/back/django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [mall/scripts/dev.sh:1-48](https://github.com/lscmxlb/mall/blob/dev/scripts/dev.sh#L1-L48)

## 数据持久化方案
- 数据库持久化：
  - 使用命名卷或绑定挂载数据库数据目录，确保容器重启后数据不丢失。
  - 定期备份数据库文件或使用云数据库快照。
- 静态资源持久化：
  - 管理后台与 H5 静态资源可通过 CI 构建产物挂载至 Nginx，无需持久化。
- 媒体文件持久化：
  - Django `MEDIA_ROOT` 指向本地目录，生产建议接入对象存储（如阿里云 OSS）并通过插件层挂载。
- 缓存持久化：
  - Redis 可使用 AOF/RDB 持久化策略，并将数据目录持久化到卷。

**章节来源**
- [mall/back/django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)

## 生产环境发布与版本管理
- 镜像标签策略：
  - 使用 Git 提交哈希作为镜像标签，保证可追溯性。
  - 同时维护 `latest` 与语义化版本标签，便于回滚。
- 发布流水线：
  - CI 完成测试与构建后，推送镜像到私有镜像仓库。
  - 通过环境变量注入不同环境的配置（开发、测试、生产）。
- 滚动更新与健康检查：
  - 使用 Kubernetes 或编排平台进行滚动更新，配合 readiness/liveness 探针。
- 配置外置：
  - 敏感配置通过密钥管理服务注入，避免硬编码。
  - 非敏感配置通过 ConfigMap 或环境变量管理。

[本节为通用最佳实践，不直接分析具体文件]

## 故障排查指南
- Django 启动失败：
  - 检查 `DJANGO_SECRET_KEY`、`DJANGO_DEBUG`、`DJANGO_ALLOWED_HOSTS` 等环境变量。
  - 确认数据库连接参数正确，双库迁移是否执行成功。
- 前端 404：
  - 确认 Nginx 是否正确代理 `/admin/*` 与 `/h5/*` 到静态资源目录。
  - 检查 CI 是否成功构建 `admin/dist` 与 `front/dist`。
- 缓存与会话问题：
  - 若切换 Redis 缓存，确认 Redis 服务可达且键空间隔离。
  - 检查 `SESSION_ENGINE` 配置是否与目标存储一致。
- 网络连通性：
  - 确认服务在同一自定义网络内，端口未被防火墙拦截。

**章节来源**
- [mall/back/django_project/settings.py:1-240](https://github.com/lscmxlb/mall/blob/dev/back/django_project/settings.py#L1-L240)
- [mall/.github/workflows/ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)

## 结论
本方案基于现有 Django 后端与前端 Vite 构建体系，提出了完整的多阶段构建、镜像优化、服务编排与数据持久化策略。通过 CI 流水线固化构建流程，使用 Nginx 作为统一入口，结合 Redis 与数据库实现可扩展的生产环境。建议在后续迭代中逐步替换 SQLite 为关系型数据库，并引入对象存储与消息队列以支撑更大规模的业务需求。