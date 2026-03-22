# Label Studio 项目文档

## 1. 项目定位

Label Studio 是一个开源数据标注平台，支持文本、图片、音频、视频、时序数据等多种数据类型的标注、任务管理、导入导出、云存储接入和机器学习预标注。

这个仓库并不只是一个简单的 Django 后端，而是一个完整的全栈系统，主要由以下几部分组成：

- Python 后端：基于 Django 5.1 + Django REST Framework，负责用户、组织、项目、任务、标注、权限、导入导出、存储、ML 集成等业务。
- React 前端：位于 `web/`，基于 Nx 管理的 monorepo，包含主应用、标注编辑器、数据管理器、共享 UI 库。
- 构建与部署体系：支持 Poetry、Docker、Docker Compose、Nginx、uWSGI。
- 扩展机制：通过 settings 中的 `load_func()` 钩子、特性开关、存储适配层、FSM 状态机和 ML Backend 实现可扩展。

从代码形态看，这个仓库同时承担了：

- 社区版产品主仓库
- Python 包发布仓库
- 前端 monorepo
- 官方文档站内容仓库

## 2. 技术栈概览

### 2.1 后端

- Python `>=3.10,<4`
- Django `5.1.x`
- Django REST Framework `3.15.x`
- drf-spectacular：OpenAPI 文档生成
- django-rq + rq：异步任务队列
- PostgreSQL / SQLite / MySQL：数据库支持
- boto3 / google-cloud-storage / azure-storage-blob：对象存储集成
- sentry-sdk：错误追踪
- pydantic：FSM 与部分结构化数据校验

### 2.2 前端

- React `18`
- Nx monorepo
- Webpack
- TypeScript + JavaScript 混合
- MobX / MobX-State-Tree：标注编辑器和数据管理器状态管理
- TanStack Query：主应用请求状态管理
- Tailwind + 自研 UI 库 `@humansignal/ui`
- Cypress / Jest：前端测试

### 2.3 部署与运行

- Poetry：Python 依赖管理
- Yarn：前端依赖管理
- Docker 多阶段构建
- Nginx：静态资源和反向代理
- uWSGI：生产环境 Python 应用服务
- Docker Compose：本地或简单部署编排

## 3. 仓库结构

### 3.1 顶层目录

- `label_studio/`：后端 Django 主代码。
- `web/`：前端 monorepo。
- `docs/`：官方文档站源码。
- `deploy/`：容器启动脚本、Nginx、uWSGI 等部署配置。
- `scripts/`：辅助脚本。
- `tools/`：代码检查或构建相关工具。
- `images/`：README、示例等静态图片资源。

### 3.2 后端核心目录

- `label_studio/core/`：全局设置、URL、基础视图、中间件、工具函数、静态资源管理。
- `label_studio/users/`：用户模型、注册登录、用户配置。
- `label_studio/organizations/`：组织与成员体系。
- `label_studio/projects/`：项目模型、项目设置、任务分发逻辑、项目汇总。
- `label_studio/tasks/`：任务、标注、草稿、预测、任务锁。
- `label_studio/data_import/`：任务与预测导入。
- `label_studio/data_export/`：导出快照与格式转换。
- `label_studio/data_manager/`：数据管理器后端 API，支持筛选、视图、批量动作。
- `label_studio/io_storages/`：S3/GCS/Azure/本地/Redis 存储接入。
- `label_studio/ml/`：外部 ML Backend 集成。
- `label_studio/webhooks/`：Webhook 事件投递。
- `label_studio/fsm/`：有限状态机框架。
- `label_studio/labels_manager/`：标签关联与标签管理能力。
- `label_studio/jwt_auth/`：JWT/Token 认证兼容层。

### 3.3 前端核心目录

- `web/apps/labelstudio/`：主前端应用。
- `web/libs/editor/`：标注编辑器库，负责核心标注体验。
- `web/libs/datamanager/`：数据管理器前端。
- `web/libs/ui/`：共享 UI 组件库。
- `web/libs/core/`：共享前端基础工具与 provider。
- `web/libs/app-common/`：主应用复用组件。
- `web/apps/labelstudio-e2e/`：主应用端到端测试。
- `web/apps/playground/`：前端试验场/演示环境。

## 4. 系统总体架构

可以把整个系统理解为“四层结构”：

1. 展示层
   React 主应用、标注编辑器、数据管理器、Django 模板页共同组成 UI。
2. 业务接口层
   Django URL + DRF APIView / GenericAPIView / ViewSet 暴露 REST API。
3. 领域模型层
   Project、Task、Annotation、Prediction、Storage、MLBackend、View 等模型承载核心业务。
4. 基础设施层
   数据库、对象存储、RQ 队列、静态资源构建、Nginx/uWSGI、Docker。

### 4.1 前后端集成方式

这个项目不是传统“前后端完全分离”的纯 SPA 结构，而是 Django 主导路由入口，前端逐步接管页面渲染：

- 根路由由 Django `core.urls` 接入。
- `core.views.main()` 会根据登录状态跳转到项目页或登录页。
- Django 同时提供：
  - `/react-app/`：主 React 应用静态资源
  - `/label-studio-frontend/`：编辑器资源
  - `/dm/`：Data Manager 资源
  - `/static/`：静态文件
- 在开启 `FRONTEND_HMR` 时，Webpack Dev Server 可与 Django 联调。

### 4.2 社区版与企业版的代码组织特点

仓库内保留了大量“扩展点”而不是直接写死逻辑，典型表现有：

- `load_func(settings.XXX)`：运行时注入 mixin、hook、权限、流程函数。
- Feature Flags：控制新旧逻辑切换。
- FSM：提供统一状态流转框架。
- 许多注释显式区分 OSS / Enterprise 行为。

这意味着当前仓库是“社区版主干 + 企业版可覆盖点”的结构。

## 5. 启动入口与运行机制

### 5.1 Python 启动入口

Python 包入口是：

- `pyproject.toml` 中的 `label-studio = "label_studio.server:main"`

核心启动流程在 `label_studio/server.py`：

- 设置 Django 环境变量
- 初始化 WSGI 应用
- 检查数据库迁移是否完成
- 必要时执行 `migrate`
- 初始化默认用户/项目
- 启动 Django `runserver`

### 5.2 Django 管理入口

- `label_studio/manage.py`

默认设置模块：

- `core.settings.label_studio`

### 5.3 Docker 启动入口

- `deploy/docker-entrypoint.sh`

根据命令不同走三类模式：

- `nginx`：启动 Nginx 容器逻辑
- `label-studio-uwsgi`：启动 uWSGI
- 默认 `label-studio`：直接执行应用命令

在真正启动前，会执行 `deploy/docker-entrypoint.d/` 下的脚本，例如：

- 等待数据库
- 执行迁移
- 配置 Nginx
- 权限检查

## 6. 后端配置体系

### 6.1 配置文件

- `label_studio/core/settings/base.py`：基础配置
- `label_studio/core/settings/label_studio.py`：运行配置，默认社区版使用

### 6.2 数据库

支持三种数据库：

- PostgreSQL
- MySQL
- SQLite

默认逻辑：

- `base.py` 中 `DATABASES_ALL['default']` 指向 PostgreSQL
- `label_studio.py` 会根据环境变量 `DJANGO_DB` 决定实际数据库
- 本地开发常走 SQLite
- `docker-compose.yml` 中默认走 PostgreSQL

### 6.3 静态与媒体文件

- `STATIC_ROOT = label_studio/core/static_build`
- `MEDIA_ROOT = <BASE_DATA_DIR>/media`
- 默认数据目录来自 `get_data_dir()`，通常映射到 `./mydata` 或容器内 `/label-studio/data`

### 6.4 异步任务与 Redis

代码中大量地方通过 `core.redis.start_job_async_or_sync()` 启动作业。

这个设计很关键：

- 如果 Redis 可用且 `REDIS_ENABLED` 打开，任务入 RQ 队列异步执行。
- 如果 Redis 不可用，则直接同步执行函数。

也就是说，社区版代码在“无 Redis”场景下仍然能运行，只是很多任务会退化成同步执行。

### 6.5 Feature Flags

社区版默认特点：

- `FEATURE_FLAGS_DEFAULT_VALUE = True`
- `FEATURE_FLAGS_FROM_FILE = True`
- 默认从 `label_studio/feature_flags.json` 读取

这使得代码中很多受 flag 控制的能力在社区版里默认都是开启态或可通过本地文件控制。

## 7. 路由与 API 组织

### 7.1 总路由

总路由在 `label_studio/core/urls.py`，主要接入：

- 组织
- 项目
- 导入
- 数据管理器
- 导出
- 用户
- 任务
- 存储
- ML
- Webhook
- FSM
- JWT Auth
- Session Policy
- OpenAPI 文档

### 7.2 API 风格

项目大部分接口采用 DRF 泛型视图：

- `ListCreateAPIView`
- `RetrieveUpdateDestroyAPIView`
- `APIView`
- `ModelViewSet`

典型 API 分组如下：

- `/api/projects/`
- `/api/tasks/`
- `/api/annotations/`
- `/api/drafts/`
- `/api/import/`
- `/api/dm/`
- `/api/ml/`
- `/api/storages/...`
- `/api/webhooks/...`
- `/api/fsm/...`

同时使用 drf-spectacular 自动生成：

- `/docs/api/schema/`
- `/docs/api/schema/swagger-ui/`
- `/docs/api/schema/redoc/`

## 8. 核心领域模型

这是理解项目最重要的一部分。

### 8.1 主要实体

- `Organization`：组织
- `User`：用户
- `Project`：项目
- `Task`：任务
- `Annotation`：标注结果
- `AnnotationDraft`：草稿
- `Prediction`：模型预测
- `FileUpload`：上传文件
- `Export` / `ConvertedFormat`：导出快照及转换结果
- `MLBackend`：外部机器学习服务连接
- `View`：数据管理器视图
- `StorageInfo` / ImportStorage / ExportStorage：外部存储

### 8.2 核心关系

```mermaid
erDiagram
    ORGANIZATION ||--o{ USER : contains
    ORGANIZATION ||--o{ PROJECT : owns
    USER ||--o{ PROJECT : creates
    PROJECT ||--o{ TASK : contains
    PROJECT ||--o{ ANNOTATION : aggregates
    PROJECT ||--o{ PREDICTION : aggregates
    TASK ||--o{ ANNOTATION : has
    TASK ||--o{ ANNOTATION_DRAFT : has
    TASK ||--o{ PREDICTION : has
    PROJECT ||--o{ FILE_UPLOAD : imports
    PROJECT ||--o{ EXPORT : exports
    PROJECT ||--o{ ML_BACKEND : connects
    PROJECT ||--o{ VIEW : defines
```

### 8.3 用户与组织

`users.models.User` 是自定义用户模型，关键字段包括：

- `email`：登录主键
- `active_organization`
- `custom_hotkeys`
- `avatar`
- `last_activity`

`organizations.models.Organization` 管理组织本身，`OrganizationMember` 负责成员关系和软删除。

### 8.4 项目

`projects.models.Project` 是系统最核心的领域对象，负责承载：

- 标注配置 `label_config`
- 项目说明与指令
- 采样策略 `sampling`
- 最大标注数 `maximum_annotations`
- 模型版本 `model_version`
- 是否显示预测、历史、跳过按钮等标注行为配置
- 与 Organization、Task、Annotation、Prediction、Storage、MLBackend 的聚合关系

项目还负责很多“规则入口”：

- 谁能拿到下一个任务
- 是否允许跳过
- 是否触发训练
- 是否展示预标注
- 统计信息如何汇总

### 8.5 任务

`tasks.models.Task` 代表待标注样本，关键字段：

- `data`：实际任务数据
- `meta`：额外元信息
- `project`
- `is_labeled`
- `overlap`
- `total_annotations`
- `total_predictions`
- `file_upload`
- `inner_id`

Task 还负责：

- 锁机制 `TaskLock`
- 资源 URI 解析
- 判断当前任务是否已被占用
- 维护与存储、标注、预测之间的关系

### 8.6 标注与草稿

`Annotation` 表示正式标注结果，关键字段：

- `result`
- `task`
- `project`
- `completed_by`
- `was_cancelled`
- `ground_truth`
- `lead_time`
- `parent_prediction`
- `parent_annotation`

`AnnotationDraft` 表示未正式提交的草稿，支持：

- 暂存
- 推迟处理
- 与正式标注互转

### 8.7 预测

`Prediction` 表示模型生成的预测结果，来源可能是：

- 外部 ML Backend
- 批量导入的离线预测
- 其他模型运行机制

预测与正式标注的区别是：

- 预测是建议
- 标注是人工确认后的正式结果

## 9. 核心业务流程

### 9.1 创建项目

典型链路：

1. 前端创建项目页填写名称、模板或标签配置。
2. 请求 `POST /api/projects/`。
3. 后端创建 `Project`，挂到当前用户的 `active_organization` 下。
4. 项目保存后可继续导入数据、配置存储、接入 ML Backend。

前端对应页面在：

- `web/apps/labelstudio/src/pages/CreateProject/`

### 9.2 导入任务

入口接口：

- `POST /api/projects/<id>/import`
- `POST /api/projects/<id>/tasks/bulk/`

支持方式：

- 直接提交 JSON 数据
- 上传 JSON/CSV/TSV/TXT 文件
- 提交远程 URL

处理流程：

1. `data_import.api.ImportAPI` 接收请求。
2. `load_tasks()` 解析输入。
3. 如果有预标注字段，转成 `predictions` 结构。
4. 根据项目 `label_config` 做校验。
5. 同步或异步写入 Task / Prediction / Annotation。
6. 更新项目计数器、汇总字段和状态。
7. 触发 Webhook。

`FileUpload` 模型承担上传文件的落盘与内容解析职责，内置：

- CSV 分隔符自动检测
- JSON 流式读取
- 纯文本转任务

### 9.3 获取下一个任务

入口接口：

- `GET /api/projects/<id>/next/`

关键逻辑在：

- `projects/functions/next_task.py`

任务分发并不是简单 `order by id limit 1`，而是带有复杂业务规则，包含：

- 是否是手动分配任务
- 当前用户是否已有锁定任务
- Ground Truth 优先
- Overlap 策略
- 低一致性任务优先
- 随机采样 / 顺序采样 / 不确定性采样
- 跳过队列策略

这部分是项目里最值得重点阅读的业务代码之一。

### 9.4 提交标注

典型链路：

1. 前端编辑器提交结果。
2. 后端创建或更新 `Annotation`。
3. 任务 `updated_at`、`updated_by` 等字段同步更新。
4. 更新任务计数与 `is_labeled`。
5. 必要时更新项目统计和 FSM 状态。
6. 若配置了存储自动导出、Webhook、训练触发，则继续派生动作。

### 9.5 数据管理器筛选与批处理

后端入口：

- `data_manager.api`

前端入口：

- `web/apps/labelstudio/src/pages/DataManager/`
- `web/libs/datamanager/`

核心能力包括：

- 保存视图 `View`
- 过滤器 `Filter` / `FilterGroup`
- 排序
- 选中项批处理
- 预测评估
- 批量动作执行

Data Manager 是项目里“运营与审核工作台”的核心，而不是简单列表页。

### 9.6 导出

分两类：

- 直接导出 `ExportAPI`
- 导出快照与格式转换 `Export` / `ConvertedFormat`

导出流程：

1. 拉取目标任务与关联标注、预测。
2. 使用 `ExportDataSerializer` 序列化。
3. `label-studio-sdk` 的 `Converter` 转成目标格式。
4. 生成文件或 zip。
5. 持久化导出记录。

支持“下载资源文件”这一能力，说明导出不只是导出 JSON，也可能把原始图片、音频等一起打包。

### 9.7 外部存储同步与资源代理

`io_storages/` 提供：

- 导入存储：从外部存储同步任务到项目
- 导出存储：把标注结果回写到外部存储

支持：

- S3
- GCS
- Azure Blob
- Local Files
- Redis

资源访问有两种模式：

- Presign 跳转
- 服务端代理流式转发

代理逻辑在 `io_storages/proxy_api.py`，包含：

- Range 请求裁剪
- 限时流式传输
- ETag 与缓存控制
- 权限检查

这一层是大文件、多媒体任务和云存储集成的关键基础设施。

### 9.8 机器学习集成

`ml/` 并不实现模型本身，而是对接外部 ML Backend 服务。

主要能力：

- 检查连接状态
- 拉取模型元信息
- 发起训练
- 生成预测
- 交互式预标注

核心模型：

- `MLBackend`
- `MLBackendPredictionJob`
- `MLBackendTrainJob`

核心接口：

- `GET/POST /api/ml`
- `GET/PATCH/DELETE /api/ml/<id>`
- `POST /api/ml/<id>/train`
- `POST /api/ml/<id>/predict`

### 9.9 Webhook

`webhooks/` 支持在以下事件触发回调：

- 项目创建、更新、删除
- 任务创建、删除
- 标注创建、更新、删除
- 标签关联变化

Webhook 支持：

- 组织级
- 项目级
- 自定义 Header
- 全量 payload 或动作级 payload

## 10. FSM 状态机框架

`label_studio/fsm/` 是一个独立度很高的通用能力层，不只是当前项目的小工具。

它提供：

- 状态模型注册
- 状态枚举注册
- 迁移注册
- 状态查询
- 状态历史
- 手工触发迁移 API

当前项目中，FSM 主要用于：

- Project
- Task
- Annotation
- TaskLock
- AnnotationDraft

这说明系统希望把“对象当前状态”和“状态流转历史”从普通字段中剥离出来，形成统一的状态演进框架。

## 11. 权限模型

权限定义集中在：

- `label_studio/core/permissions.py`

特点：

- 使用 `rules` 库
- 权限名统一建模，如 `projects.view`、`tasks.create`、`annotations.change`
- 视图层通过 `ViewClassPermission` 指定不同 HTTP 方法对应的权限

在社区版里，底层权限默认较为宽松：

- `make_perm(permission_name, rules.is_authenticated)`

也就是说，已登录用户默认拥有这些权限，真正更细粒度的控制很多通过对象级校验和企业版扩展来补充。

## 12. 前端架构

## 12.1 主应用 `web/apps/labelstudio`

主应用负责：

- 路由组织
- 页面装配
- 各种 Provider 初始化
- 与后端 API 集成
- 项目页、设置页、组织页、导出页等业务页面

启动入口：

- `src/main.tsx`
- `src/app/App.jsx`

在 `App.jsx` 中可以看到主应用装配了：

- Router
- AuthProvider
- AppStoreProvider
- ApiProvider
- ConfigProvider
- RoutesProvider
- ProjectProvider
- QueryClientProvider
- JotaiProvider
- ToastProvider

这是前端“壳层”。

### 12.2 标注编辑器 `web/libs/editor`

这是项目最核心的前端库之一，负责真正的标注交互。

特点：

- 可独立运行
- 内部使用 MobX-State-Tree
- 支持大量标注类型与多媒体交互
- 提供 standalone 示例与集成测试

其定位更像“可嵌入式标注引擎”。

### 12.3 数据管理器 `web/libs/datamanager`

负责任务浏览、筛选、列表/网格管理、批量操作等。

可理解为：

- 面向管理者和审核者的数据工作台前端

### 12.4 共享 UI 与基础库

- `web/libs/ui`：设计系统与通用组件
- `web/libs/core`：共享 hooks、provider、工具
- `web/libs/app-common`：主应用通用业务块

### 12.5 页面组织

主应用页面位于：

- `web/apps/labelstudio/src/pages/`

主要页面分组：

- `Projects`
- `CreateProject`
- `DataManager`
- `Settings`
- `Organization`
- `ExportPage`
- `WebhookPage`
- `Home`

## 13. 前端构建体系

前端由 Nx 管理，统一入口在：

- `web/package.json`
- `web/nx.json`
- `web/webpack.config.js`

构建特点：

- 主应用、编辑器、数据管理器统一在 monorepo 内维护
- 使用 Webpack 做产物输出
- 通过 alias 将 `@humansignal/ui`、`@humansignal/core` 等本地库映射进主应用
- 支持 HMR 开发模式
- 生产构建时生成 `dist/apps/labelstudio`、`dist/libs/editor`、`dist/libs/datamanager`

前端最终产物会被打包进 Python 发布包与 Docker 镜像。

## 14. 测试体系

### 14.1 后端测试

后端测试主要在各 app 的 `tests/` 目录中，使用：

- pytest
- pytest-django
- tavern
- factory-boy
- moto

示例：

- `label_studio/tasks/tests`
- `label_studio/io_storages/tests`
- `label_studio/fsm/tests`
- `label_studio/users/tests`

### 14.2 前端测试

前端使用：

- Jest：单元测试
- Cypress：E2E / 集成测试

重点测试目标：

- 主应用 `labelstudio`
- 编辑器 `editor`
- Data Manager

## 15. 构建、运行与常用命令

### 15.1 后端本地开发

```bash
poetry install
python label_studio/manage.py migrate
python label_studio/manage.py collectstatic
python label_studio/manage.py runserver
```

或使用 Makefile：

```bash
make run-dev
```

### 15.2 前端开发

```bash
cd web
yarn install --frozen-lockfile
yarn dev
```

常用命令：

- `yarn ls:dev`
- `yarn ls:watch`
- `yarn lsf:watch`
- `yarn dm:watch`
- `yarn test:unit`
- `yarn test:e2e`

### 15.3 Docker 运行

```bash
docker compose up
```

默认栈：

- nginx
- app
- db

### 15.4 生产镜像构建

`Dockerfile` 采用多阶段构建：

1. 构建前端
2. 生成前端版本文件
3. 构建 Python 虚拟环境
4. 生成 Python 版本文件
5. 组装生产镜像

## 16. 关键扩展点

这是接手二开时最有价值的一部分。

### 16.1 settings 注入点

代码里大量使用 `load_func(settings.XXX)`，意味着可以通过 settings 覆盖：

- 用户、项目、任务、组织 mixin
- 权限判断
- 状态迁移行为
- 统计逻辑
- 导入导出流程
- 项目创建组织逻辑

### 16.2 Feature Flags

适合做：

- 灰度发布
- 新旧逻辑切换
- 性能优化试验
- 临时 kill switch

### 16.3 存储扩展

如果要新增一个外部存储，最合理的切入点是：

- 参考 `s3/`、`gcs/`、`azure_blob/`
- 实现 ImportStorage / ExportStorage 相关能力
- 接入相应 serializer、api、schema、form_layout

### 16.4 状态机扩展

如果系统里新增需要严格状态流转的实体，可以：

- 注册状态枚举
- 注册状态模型
- 注册 transition
- 复用 `StateManager`

### 16.5 ML Backend 扩展

该仓库不鼓励直接在主项目里硬编码模型逻辑，更推荐：

- 按 SDK 协议实现外部 ML Backend 服务
- 通过 HTTP 与 Label Studio 对接

## 17. 阅读代码的建议顺序

如果你是第一次接手这个项目，建议按下面顺序阅读：

1. `README.md`
2. `pyproject.toml`
3. `label_studio/core/settings/base.py`
4. `label_studio/core/urls.py`
5. `label_studio/projects/models.py`
6. `label_studio/tasks/models.py`
7. `label_studio/projects/functions/next_task.py`
8. `label_studio/data_import/api.py`
9. `label_studio/data_export/api.py`
10. `label_studio/io_storages/README.md`
11. `label_studio/ml/models.py`
12. `label_studio/fsm/README.md`
13. `web/README.md`
14. `web/apps/labelstudio/src/app/App.jsx`
15. `web/libs/editor/`
16. `web/libs/datamanager/`

这样能先建立“系统骨架”，再去理解细节。

## 18. 对项目的整体判断

这个项目的工程特征非常明确：

- 业务域复杂，不是简单 CRUD
- 前后端耦合较深，但边界清晰
- 兼顾产品交付、开源发布、企业扩展和文档站维护
- 核心复杂度集中在任务分发、标注数据结构、导入导出、云存储代理、状态机和前端标注编辑器

它的优势是：

- 功能完整
- 扩展点丰富
- 前后端分层较成熟
- 对多媒体和标注场景支持深入

它的阅读难点是：

- 历史包袱和兼容逻辑较多
- Feature Flag 分支很多
- 社区版与企业版共存式设计增加了理解成本
- 前端同时存在 React 新结构与历史组件风格

## 19. 本文档适用范围

本文档基于当前仓库代码阅读整理，重点覆盖：

- 社区版主仓库结构
- 核心后端业务模型
- 前端主应用与核心库
- 导入导出、存储、ML、FSM 等主链路

不重点展开的内容包括：

- 文档站构建细节
- 每个标签组件的逐个实现
- 企业版专有能力的完整行为
- 每个 API 字段级别说明

如果后续需要，我可以继续在这份文档基础上补两类内容：

- “按模块逐文件讲解”的源码导读版
- “按二次开发场景”整理的扩展开发手册版
