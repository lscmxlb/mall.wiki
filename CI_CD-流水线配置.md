# CI/CD 流水线配置

> **本文引用的文件**   
> - [ci.yml](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml)
> - [requirements.txt](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt)
> - [run_tests.py](https://github.com/lscmxlb/mall/blob/dev/back/run_tests.py)
> - [pytest.ini](https://github.com/lscmxlb/mall/blob/dev/back/pytest.ini)
> - [admin/package.json](https://github.com/lscmxlb/mall/blob/dev/admin/package.json)
> - [front/package.json](https://github.com/lscmxlb/mall/blob/dev/front/package.json)
> - [uniapp/package.json](https://github.com/lscmxlb/mall/blob/dev/uniapp/package.json)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与质量保障建议](#性能与质量保障建议)
8. [分支策略、代码审查与发布审批](#分支策略代码审查与发布审批)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 简介
本仓库采用 GitHub Actions 实现持续集成（CI），覆盖后端 Django 应用、管理后台前端、H5 移动端以及 uni-app 小程序。当前工作流在 push 和 pull_request 时触发，按模块并行执行：后端安装依赖、运行 Django 检查与 pytest 冒烟测试、执行 Django 内置测试；前端各子工程执行依赖安装、类型检查与构建。文档旨在帮助开发者理解现有流水线行为，并给出可扩展的自动化测试、代码质量检查、安全扫描、部署验证等实践建议。

## 项目结构
仓库包含以下与 CI 直接相关的工程与配置：
- GitHub Actions 工作流定义：`.github/workflows/ci.yml`
- 后端 Python/Django 工程：`back/`，依赖声明位于 `back/requirements.txt`，测试入口包括 `manage.py test`、`python -m pytest` 及辅助脚本 `back/run_tests.py`
- 管理端前端：`admin/`，基于 Vite + React + TypeScript
- 面向用户的前端 H5：`front/`，基于 Vite + React + TypeScript
- 跨端小程序与 H5：`uniapp/`，基于 uni-app + Vue + TypeScript

```mermaid
graph TB
    A["GitHub Actions<br/>工作流 ci.yml"] --> B["后端 back<br/>Django + pytest"]
    A --> C["管理端 admin<br/>Vite + React + TS"]
    A --> D["用户前端 front<br/>Vite + React + TS"]
    A --> E["跨端 uniapp<br/>uni-app + Vue + TS"]
    B --> F["requirements.txt"]
    B --> G["pytest.ini"]
    B --> H["run_tests.py"]
    C --> I["package.json"]
    D --> J["package.json"]
    E --> K["package.json"]
```

**图示来源**
- [ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)
- [requirements.txt:1-22](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt#L1-L22)
- [pytest.ini:1-3](https://github.com/lscmxlb/mall/blob/dev/back/pytest.ini#L1-L3)
- [run_tests.py:1-19](https://github.com/lscmxlb/mall/blob/dev/back/run_tests.py#L1-L19)
- [admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)
- [front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)
- [uniapp/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/uniapp/package.json#L1-L34)

**章节来源**
- [ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)

## 核心组件
- 触发条件与工作集
  - 触发事件：push、pull_request
  - 并发任务：back、admin、uniapp、front 四个独立 job，使用 ubuntu-latest 环境
- 后端 back
  - Python 3.14，通过 pip 缓存加速依赖安装
  - 依赖来源：`back/requirements.txt`
  - 步骤：安装依赖、Django check、pytest 冒烟、Django 多应用测试
- 前端 admin/front
  - Node.js 24，npm 包缓存
  - 步骤：npm ci、vite build（TypeScript 类型错误暂不阻塞）
- 跨端 uniapp
  - Node.js 24，npm 包缓存
  - 步骤：npm ci、类型检查、构建 H5、构建微信小程序

**章节来源**
- [ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)
- [requirements.txt:1-22](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt#L1-L22)
- [admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)
- [front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)
- [uniapp/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/uniapp/package.json#L1-L34)

## 架构总览
下图展示一次 PR 或 push 触发的 CI 流程，四个 job 并行执行；当任一 job 失败时，对应任务状态为失败，便于定位问题模块。

```mermaid
sequenceDiagram
    participant GH as "GitHub"
    participant WF as "工作流 ci.yml"
    participant BACK as "Job: back"
    participant ADMIN as "Job: admin"
    participant FRONT as "Job: front"
    participant UNIAPP as "Job: uniapp"

    GH->>WF: 触发 push/pull_request
    WF->>BACK: 安装依赖 -> Django check -> pytest -> Django test
    WF->>ADMIN: npm ci -> vite build
    WF->>FRONT: npm ci -> vite build
    WF->>UNIAPP: npm ci -> type-check -> build:h5 -> build:mp-weixin
    BACK-->>WF: 返回结果
    ADMIN-->>WF: 返回结果
    FRONT-->>WF: 返回结果
    UNIAPP-->>WF: 返回结果
```

**图示来源**
- [ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)

**章节来源**
- [ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)

## 详细组件分析

### 后端 back：依赖、检查与测试
- 依赖与环境
  - Python 3.14，pip 缓存路径指向 `back/requirements.txt`
  - 依赖清单包含 Django、DRF、Redis、Selenium、阿里云短信与微信支付 SDK 等
- 执行顺序
  1. 安装依赖：`pip install -r requirements.txt`
  2. Django 健康检查：`python manage.py check`
  3. pytest 冒烟测试：`python -m pytest`（依据 `pytest.ini` 中 `tests/smoke` 目录）
  4. Django 测试套件：对多个应用运行 `python manage.py test ...`
- 测试入口补充
  - `back/run_tests.py` 提供以 `workflow.tests` 为例的集中测试入口，可在本地或后续扩展的 CI 阶段调用

```mermaid
flowchart TD
    Start(["开始"]) --> Install["安装 Python 依赖<br/>requirements.txt"]
    Install --> Check["Django check"]
    Check --> Smoke["pytest 冒烟测试<br/>tests/smoke"]
    Smoke --> Suite["Django 多应用测试"]
    Suite --> End(["结束"])
```

**图示来源**
- [ci.yml:10-37](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L10-L37)
- [requirements.txt:1-22](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt#L1-L22)
- [pytest.ini:1-3](https://github.com/lscmxlb/mall/blob/dev/back/pytest.ini#L1-L3)
- [run_tests.py:1-19](https://github.com/lscmxlb/mall/blob/dev/back/run_tests.py#L1-L19)

**章节来源**
- [ci.yml:10-37](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L10-L37)
- [requirements.txt:1-22](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt#L1-L22)
- [pytest.ini:1-3](https://github.com/lscmxlb/mall/blob/dev/back/pytest.ini#L1-L3)
- [run_tests.py:1-19](https://github.com/lscmxlb/mall/blob/dev/back/run_tests.py#L1-L19)

### 管理端 admin：构建与类型检查
- Node.js 24，使用 npm 缓存
- 当前步骤：`npm ci`、`npx vite build`
- 说明：`package.json` 中的 `build` 脚本会先执行 TypeScript 编译再构建，但工作流中直接调用 `vite build`，因此类型错误不会阻塞当前 CI（注释已明确说明）

```mermaid
flowchart TD
    Start(["开始"]) --> NpmCi["npm ci"]
    NpmCi --> Build["vite build"]
    Build --> End(["结束"])
```

**图示来源**
- [ci.yml:39-53](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L39-L53)
- [admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)

**章节来源**
- [ci.yml:39-53](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L39-L53)
- [admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)

### 用户前端 front：构建与类型检查
- Node.js 24，使用 npm 缓存
- 当前步骤：`npm ci`、`npx vite build`
- 说明：同 admin，工作流未显式执行 TypeScript 编译，类型错误暂不阻塞

```mermaid
flowchart TD
    Start(["开始"]) --> NpmCi["npm ci"]
    NpmCi --> Build["vite build"]
    Build --> End(["结束"])
```

**图示来源**
- [ci.yml:67-81](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L67-L81)
- [front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)

**章节来源**
- [ci.yml:67-81](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L67-L81)
- [front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)

### 跨端 uniapp：类型检查与多端构建
- Node.js 24，使用 npm 缓存
- 步骤：`npm ci`、`npm run type-check`、`npm run build:h5`、`npm run build:mp-weixin`
- 产物：H5 与微信小程序构建产物，可用于静态托管或进一步打包

```mermaid
flowchart TD
    Start(["开始"]) --> NpmCi["npm ci"]
    NpmCi --> TypeCheck["类型检查"]
    TypeCheck --> BuildH5["构建 H5"]
    BuildH5 --> BuildMP["构建微信小程序"]
    BuildMP --> End(["结束"])
```

**图示来源**
- [ci.yml:55-65](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L55-L65)
- [uniapp/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/uniapp/package.json#L1-L34)

**章节来源**
- [ci.yml:55-65](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L55-L65)
- [uniapp/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/uniapp/package.json#L1-L34)

## 依赖关系分析
- 外部服务与第三方库
  - 后端依赖 Redis、阿里云短信、微信支付 SDK 等，若 CI 需要访问这些服务，需在工作流中注入环境变量或使用 mock/fixture
- 前端依赖
  - admin/front 均基于 React + TypeScript + Vite，依赖较多 UI 与图表库
  - uniapp 依赖 uni-app 生态工具链
- 依赖缓存
  - 后端使用 pip 缓存，前后端使用 npm 缓存，提升二次构建速度

```mermaid
graph LR
    RQ["requirements.txt"] --> Back["back 工程"]
    PA["admin/package.json"] --> Admin["admin 工程"]
    PF["front/package.json"] --> Front["front 工程"]
    PU["uniapp/package.json"] --> Uniapp["uniapp 工程"]
    Back --> PyTest["pytest / Django Test"]
```

**图示来源**
- [requirements.txt:1-22](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt#L1-L22)
- [admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)
- [front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)
- [uniapp/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/uniapp/package.json#L1-L34)

**章节来源**
- [requirements.txt:1-22](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt#L1-L22)
- [admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)
- [front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)
- [uniapp/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/uniapp/package.json#L1-L34)

## 性能与质量保障建议
- 测试分层
  - 保留现有 pytest 冒烟测试用于快速反馈，将长耗时用例放入 Django 测试套件，并按应用维度拆分 job 或添加矩阵
- 前端类型检查
  - 建议在 admin/front 的工作流中增加显式的 TypeScript 编译步骤，使类型错误尽早暴露
- 构建缓存
  - 复用现有的 pip/npm 缓存策略，必要时引入 GitHub Actions Cache 自定义 key 以区分不同依赖树
- 代码质量与安全
  - 可新增 lint、格式化、单元测试覆盖率、依赖漏洞扫描（如 npm audit、pip-audit）、容器镜像扫描（如适用）
- 性能测试
  - 在后端增加接口基准测试（如 Locust/JMeter），在前端增加关键页面加载性能指标采集
- 部署验证
  - 在预发环境部署后，增加端到端健康检查与冒烟接口探测，确保关键业务流程可用

[本节为通用建议，不直接分析具体文件]

## 分支策略、代码审查与发布审批
- 触发范围
  - 当前工作流对所有 push 与 pull_request 触发，适合主干分支保护与特性分支评审
- 推荐分支模型
  - main：受保护分支，仅允许合并经过至少一名 reviewer 批准的 PR
  - develop：集成分支，日常开发提交至此
  - feature/*：功能分支，从 develop 拉出，PR 回合并入 develop
  - release/*：发布候选分支，从 develop 拉出，完成冻结与回归测试后合并到 main
  - hotfix/*：热修复分支，从 main 拉出，修复后同时合并回 main 与 develop
- 代码审查
  - 启用 PR 要求至少 1 名 Reviewer 批准
  - 设置 required status checks，要求所有 CI job 通过后方可合并
- 发布审批
  - 对 main 分支开启“需要审批才能推送”的保护规则
  - 对生产环境部署动作增加手动审批节点（例如使用 GitHub Environments 与 Required Reviewers）

[本节为通用流程建议，不直接分析具体文件]

## 故障排查指南
- 后端依赖安装失败
  - 检查 Python 版本是否与 `requirements.txt` 兼容；确认网络与镜像源；查看 pip 日志
- Django check 失败
  - 检查数据库连接、环境变量、静态资源与中间件配置；确认 settings 是否能在 CI 环境正确加载
- pytest 冒烟测试失败
  - 确认 `tests/smoke` 下用例所需的外部服务（如 Redis、短信网关）是否可用，或改用 mock/fixture
- Django 测试失败
  - 根据失败的应用名定位相关测试，优先复现最小化用例；必要时临时跳过不稳定用例并记录技术债
- 前端构建失败
  - 确认 Node 版本为 24；清理 node_modules 后重试；检查 TypeScript 与 Vite 配置差异
- uniapp 构建失败
  - 确认微信开发者工具依赖（如需）；检查 platform 参数与脚本命令；查看构建日志输出

**章节来源**
- [ci.yml:1-90](https://github.com/lscmxlb/mall/blob/dev/.github/workflows/ci.yml#L1-L90)
- [requirements.txt:1-22](https://github.com/lscmxlb/mall/blob/dev/back/requirements.txt#L1-L22)
- [pytest.ini:1-3](https://github.com/lscmxlb/mall/blob/dev/back/pytest.ini#L1-L3)
- [admin/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/admin/package.json#L1-L34)
- [front/package.json:1-25](https://github.com/lscmxlb/mall/blob/dev/front/package.json#L1-L25)
- [uniapp/package.json:1-34](https://github.com/lscmxlb/mall/blob/dev/uniapp/package.json#L1-L34)

## 结论
当前 CI 已覆盖后端 Django 工程与三个前端/跨端工程的依赖安装、基础检查与构建。建议在现有基础上逐步增强类型检查、代码质量与安全扫描，完善测试分层与覆盖率统计，并通过分支保护、PR 审查与发布审批机制提升交付质量与安全性。对于对外部服务的依赖，应在 CI 中使用可配置的 mock 或最小可用服务，以保证流水线稳定可重复。