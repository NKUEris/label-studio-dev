# Label Studio 二次开发操作手册

## 1. 文档目标

这份手册面向“接手现有 Label Studio 仓库并进行二次开发”的场景，重点不是介绍产品功能，而是帮助开发者尽快完成下面这些工作：

- 在本地稳定跑起项目
- 理解仓库结构和核心入口
- 明确后端、前端、编辑器、数据管理器分别应该改哪里
- 知道新增接口、新增页面、改业务逻辑、改样式、接第三方存储或模型时应该走什么路径
- 知道怎么测试、怎么排查、怎么避免把项目改坏

本文档基于当前仓库源码整理，适合以下两类角色：

- 新接手项目的开发者
- 已能运行项目，但准备做深度定制开发的开发者

## 2. 项目整体认知

这个仓库不是单一 Django 项目，也不是纯 React 项目，而是一个完整的全栈应用，包含四层：

- Python 后端：Django + Django REST Framework，负责用户、组织、项目、任务、标注、导入导出、权限、存储和 ML 接入
- Web 前端：React 主应用，负责项目管理、设置页、首页、组织页、项目列表等管理界面
- Editor 子库：标注编辑器，负责图片、文本、音频、视频、时序等具体标注交互
- Data Manager 子库：数据浏览、过滤、批量操作、任务列表和相关管理界面

从仓库形态看，它同时承担：

- 社区版主仓库
- Python 包发布仓库
- 前端 monorepo
- 官方文档内容仓库的一部分

因此做二开时，最重要的第一原则是：

**先分清自己在改哪一层，再动手。**

## 3. 仓库结构速览

### 3.1 根目录关键内容

- `label_studio/`
  - Django 后端主代码
- `web/`
  - React/Nx 前端 monorepo
- `docker-compose.yml`
  - 本地容器化运行入口
- `Dockerfile`
  - 镜像构建入口
- `pyproject.toml`
  - Python 依赖和 Poetry 配置
- `PROJECT_DOCUMENTATION.zh-CN.md`
  - 项目总览文档
- `SECONDARY_DEVELOPMENT_MANUAL.zh-CN.md`
  - 当前这份二开手册

### 3.2 后端目录重点

- `label_studio/core/`
  - Django 基础设施、全局设置、全局路由、模板、特性开关、工具函数
- `label_studio/users/`
  - 用户、登录注册、账户相关
- `label_studio/organizations/`
  - 组织、多租户相关逻辑
- `label_studio/projects/`
  - 项目管理
- `label_studio/tasks/`
  - 任务、标注、预测核心逻辑
- `label_studio/data_import/`
  - 导入
- `label_studio/data_export/`
  - 导出
- `label_studio/data_manager/`
  - 数据管理后端 API
- `label_studio/io_storages/`
  - 本地文件、S3、GCS、Azure 等存储接入
- `label_studio/ml/`
  - ML backend 相关
- `label_studio/fsm/`
  - 状态机逻辑
- `label_studio/webhooks/`
  - Webhook

### 3.3 前端目录重点

- `web/apps/labelstudio/`
  - 主应用
- `web/libs/editor/`
  - 标注编辑器
- `web/libs/datamanager/`
  - 数据管理器
- `web/libs/ui/`
  - 共享 UI 组件
- `web/libs/core/`
  - 前端共享基础能力、工具、feature flags、BEM、hooks

## 4. 运行环境要求

### 4.1 后端

根据 `pyproject.toml`，后端要求：

- Python `>=3.10,<4`
- Poetry

常见依赖特征：

- Django `5.1.x`
- DRF `3.15.x`
- PostgreSQL / SQLite / MySQL 支持
- Redis / RQ 支持
- 云存储 SDK

### 4.2 前端

前端在 `web/` 下独立管理，建议准备：

- Node.js 18+ 或更接近仓库当前构建环境
- Yarn 1.x

Windows 开发建议：

- 优先使用 `yarn.cmd`
- 如果 `yarn` 被 PowerShell 执行策略拦截，不要反复折腾，直接用 `yarn.cmd`
- 如果前端安装非常慢，优先考虑使用更快镜像源，或迁移到 WSL2

## 5. 第一次运行项目

### 5.1 安装后端依赖

```powershell
cd C:\Users\14331\Desktop\label-studio
poetry install
```

### 5.2 安装前端依赖

```powershell
cd C:\Users\14331\Desktop\label-studio\web
yarn.cmd install --frozen-lockfile
```

### 5.3 构建前端产物

推荐先用稳定方式，而不是一开始就上 HMR：

```powershell
cd C:\Users\14331\Desktop\label-studio\web
$env:NODE_ENV="production"
yarn.cmd ls:build
```

### 5.4 初始化数据库并启动 Django

```powershell
cd C:\Users\14331\Desktop\label-studio
$env:DJANGO_DB="sqlite"
$env:DJANGO_SETTINGS_MODULE="core.settings.label_studio"
poetry run python label_studio/manage.py migrate
poetry run python label_studio/manage.py runserver
```

访问：

- `http://127.0.0.1:8080/`

### 5.5 需要前端热更新时再启用 HMR

终端 1：

```powershell
cd C:\Users\14331\Desktop\label-studio
$env:DJANGO_DB="sqlite"
$env:DJANGO_SETTINGS_MODULE="core.settings.label_studio"
$env:FRONTEND_HMR="true"
$env:FRONTEND_HOSTNAME="http://localhost:8010"
poetry run python label_studio/manage.py runserver
```

终端 2：

```powershell
cd C:\Users\14331\Desktop\label-studio\web
$env:NODE_ENV="development"
$env:BUILD_NO_SERVER="true"
$env:FRONTEND_HMR="true"
$env:FRONTEND_HOSTNAME="http://localhost:8010"
$env:DJANGO_HOSTNAME="http://localhost:8080"
yarn.cmd ls:dev
```

注意：

- 正常访问入口仍然是 `http://localhost:8080`
- 不要把 `8010` 当业务主入口

## 6. 关键入口文件

### 6.1 后端入口

- `label_studio/server.py`
  - 命令行启动入口
- `label_studio/manage.py`
  - Django 管理命令入口
- `label_studio/core/settings/base.py`
  - 全局设置
- `label_studio/core/urls.py`
  - 总路由
- `label_studio/core/views.py`
  - 根页面与部分基础接口

### 6.2 前端入口

- `web/apps/labelstudio/src/main.tsx`
  - 主入口
- `web/apps/labelstudio/src/app/App.jsx`
  - 顶层 React App
- `web/apps/labelstudio/src/app/RootPage.jsx`
  - 主界面根壳
- `web/apps/labelstudio/src/providers/RoutesProvider.jsx`
  - 路由映射逻辑
- `web/apps/labelstudio/src/pages/index.js`
  - 页面注册表

### 6.3 页面与交互壳

- `web/apps/labelstudio/src/components/Menubar/Menubar.jsx`
  - 顶栏与侧边菜单
- `web/apps/labelstudio/src/routes/ProjectRoutes.jsx`
  - 页面路由渲染
- `web/apps/labelstudio/src/routes/RouteWithStaticFallback.jsx`
  - 路由回退与静态模板兜底

### 6.4 标注器与数据管理器

- `web/libs/editor/src/`
  - 标注编辑器源码
- `web/libs/datamanager/src/`
  - 数据管理器源码

## 7. 开发前要先理解的运行机制

### 7.1 Django 不只是 API 后端

这个项目不是“Django 提供 API，React 纯前后分离”的结构。  
Django 同时还负责：

- 页面模板
- 注入 `window.APP_SETTINGS`
- 提供 `/react-app/*` 静态资源入口
- 用户登录注册页面

因此前端页面很多时候是“Django 模板 + React 接管”的混合方式。

### 7.2 前端不是单纯 React Router

主应用里存在静态模板内容和异步页面切换逻辑。  
`AsyncPage.jsx` 会：

- 拦截部分链接点击
- 请求 HTML
- 用 `DOMParser` 解析整页
- 替换 head、content、scripts

这意味着：

- 你不能把它当成完全普通的 SPA 思维来改
- 一些页面内容可能来自 Django 模板，不完全来自 React

### 7.3 样式体系是混合的

当前仓库同时存在：

- `.prefix.css`
- BEM 风格类名
- Tailwind 工具类
- 共享 UI 组件样式

改样式前一定要先判断该页面到底依赖哪种体系。

## 8. 二开前的阅读顺序

建议第一次接手时按下面顺序读代码：

1. `label_studio/core/urls.py`
2. `label_studio/core/views.py`
3. `web/apps/labelstudio/src/app/App.jsx`
4. `web/apps/labelstudio/src/providers/RoutesProvider.jsx`
5. `web/apps/labelstudio/src/pages/index.js`
6. 你实际要改的业务 app 或页面

如果你要改项目管理流程，再读：

- `label_studio/projects/`
- `label_studio/tasks/`
- `web/apps/labelstudio/src/pages/Projects/`
- `web/apps/labelstudio/src/pages/Settings/`

如果你要改标注界面，再读：

- `web/libs/editor/src/`

如果你要改任务列表、过滤器、批量操作，再读：

- `web/libs/datamanager/src/`

## 9. 后端二次开发指南

### 9.1 新增接口的一般步骤

推荐路径：

1. 找到最接近的已有接口
2. 复制其结构
3. 修改业务逻辑
4. 保留原有组织隔离、权限、分页、过滤模式
5. 最后补测试

通常你会改这些文件：

- `models.py`
- `serializers.py`
- `api.py` 或 `views.py`
- `urls.py`

### 9.2 新增数据库字段

流程：

1. 改模型
2. 生成迁移
3. 执行迁移
4. 补 serializer
5. 补接口或页面消费逻辑

命令：

```powershell
cd C:\Users\14331\Desktop\label-studio
poetry run python label_studio/manage.py makemigrations
poetry run python label_studio/manage.py migrate
```

### 9.3 常见业务模块应该改哪里

- 改项目逻辑：`label_studio/projects/`
- 改任务和标注：`label_studio/tasks/`
- 改导入：`label_studio/data_import/`
- 改导出：`label_studio/data_export/`
- 改数据管理 API：`label_studio/data_manager/`
- 改存储接入：`label_studio/io_storages/`
- 改用户账户：`label_studio/users/`
- 改组织、多租户：`label_studio/organizations/`
- 改 ML backend 接入：`label_studio/ml/`

### 9.4 权限与组织隔离

这个项目不是单用户脚本，它有组织、多租户、角色权限。  
后端改动时，一定要特别注意：

- 当前用户所属组织
- 当前对象是否属于该组织
- 列表查询是否会把别的组织数据查出来
- Serializer 是否泄漏了本不该暴露的字段

如果只是“接口能返回”，不代表改动是对的。

## 10. 前端二次开发指南

### 10.1 新增普通页面

一般步骤：

1. 在 `web/apps/labelstudio/src/pages/` 下新增页面目录
2. 写页面组件
3. 给组件挂 `title`、`path`、`exact`
4. 在 `web/apps/labelstudio/src/pages/index.js` 注册
5. 如果需要入口，再改菜单

页面对象一般会长这样：

```js
MyPage.title = "My Page";
MyPage.path = "/my-page";
MyPage.exact = true;
```

### 10.2 新增菜单入口

通常改：

- `web/apps/labelstudio/src/components/Menubar/Menubar.jsx`

### 10.3 接后端接口

优先沿用已有 API 调用方式，不要自己在页面里随手写一堆裸 `fetch`。  
主应用里通常通过 provider 和已有 API 包装层调用后端。

### 10.4 改首页、项目页、设置页

常见页面目录：

- `web/apps/labelstudio/src/pages/Home/`
- `web/apps/labelstudio/src/pages/Projects/`
- `web/apps/labelstudio/src/pages/Settings/`
- `web/apps/labelstudio/src/pages/Organization/`

### 10.5 改共享 UI

如果多个页面都能复用，优先考虑放到：

- `web/libs/ui/`
- `web/libs/core/`

### 10.6 改样式前先判断是哪套体系

这个仓库里你可能遇到三种情况：

- 纯 `.prefix.css` + BEM
- Tailwind 工具类
- `@humansignal/ui` 共享组件样式

先确认页面依赖哪套，再改。  
不要一边写 Tailwind 一边去找 `.prefix.css` 不生效的原因。

## 11. Editor 二次开发指南

如果你要改“标注界面本身”，优先去：

- `web/libs/editor/src/`

这里改的是：

- 标注标签
- 区域交互
- 工具条
- 各类数据对象的渲染和选择逻辑

常见目录：

- `web/libs/editor/src/tags/`
- `web/libs/editor/src/regions/`
- `web/libs/editor/src/components/`
- `web/libs/editor/src/mixins/`

适合改这里的需求：

- 新标注控件
- 现有标注控件行为调整
- 区域拖拽、框选、快捷键逻辑
- 不同数据类型对象的交互增强

不适合改这里的需求：

- 项目列表页
- 用户中心
- 组织管理
- 数据导入导出

## 12. Data Manager 二次开发指南

如果你要改任务列表、过滤器、列展示、批量操作，优先去：

- `web/libs/datamanager/src/`

适合改这里的需求：

- 数据表格字段展示
- 过滤器
- 排序
- 批量操作
- 任务列表相关 UI

后端对应逻辑通常在：

- `label_studio/data_manager/`

前后端这两层经常需要一起改。

## 13. 常见二开需求与推荐改法

### 13.1 增加项目自定义字段

推荐改动：

- 后端 `projects/models.py`
- 后端 serializer
- 前端项目创建页 / 项目设置页
- 如需展示，再改项目列表页

### 13.2 增加新的管理页面

推荐改动：

- `web/apps/labelstudio/src/pages/`
- `pages/index.js`
- `Menubar.jsx`

### 13.3 修改导入逻辑

推荐改动：

- `label_studio/data_import/`
- 必要时改创建项目或导入页前端

### 13.4 修改导出格式或导出字段

推荐改动：

- `label_studio/data_export/`

### 13.5 接新的对象存储

推荐改动：

- `label_studio/io_storages/`

### 13.6 接新的模型服务

推荐改动：

- `label_studio/ml/`
- 项目设置中 ML 页面

### 13.7 汉化或改文案

优先改高频页面：

- 首页
- 项目页
- 设置页
- 登录注册页

再考虑 Editor 和 Data Manager。  
因为它们工作量最大。

## 14. 测试与验证

### 14.1 后端测试

```powershell
cd C:\Users\14331\Desktop\label-studio
poetry install --with test
$env:DJANGO_DB="sqlite"
$env:DJANGO_SETTINGS_MODULE="core.settings.label_studio"
poetry run pytest -vv
```

### 14.2 前端测试

```powershell
cd C:\Users\14331\Desktop\label-studio\web
yarn.cmd ls:unit
yarn.cmd dm:unit
yarn.cmd lsf:unit
```

### 14.3 构建验证

改了前端但没有用 HMR 时，务必重新 build：

```powershell
cd C:\Users\14331\Desktop\label-studio\web
$env:NODE_ENV="production"
yarn.cmd ls:build
```

### 14.4 Django 重启

如果 Django 正在运行：

- 在运行终端按 `Ctrl + C`
- 再重新执行 `runserver`

## 15. 常见排障手册

### 15.1 页面改了但浏览器没变化

优先检查：

- 你改的是源码还是 `dist`
- 是否重新执行了 `yarn ls:build`
- Django 是否重启
- 是否启用了 HMR
- 当前页面是否实际上来自 Django 模板而不是 React 页面

### 15.2 访问 8080 页面错乱，但前端 build 成功

优先检查：

- `/react-app/main.css`
- `/react-app/main.js`
- 是否前后端资源版本不一致
- 是否样式类名和运行时类名不匹配
- 是否 Tailwind utilities 实际进入了最终产物

### 15.3 `yarn` 在 Windows 上报环境变量或脚本问题

优先使用：

- `yarn.cmd`

不要先花大量时间纠结 PowerShell 执行策略。

### 15.4 页面本地也很慢

原因通常不是“localhost 慢”，而是：

- 首屏 JS 包体大
- Provider 初始化重
- 混合页面架构导致切页不轻量
- Django 开发服务器本身不快

### 15.5 Django 启动有数据库初始化 warning

只要服务正常启动，这类 warning 不一定阻断开发。  
先分清是 warning、error 还是功能异常，不要把所有启动日志都当根因。

## 16. 开发规范建议

### 16.1 不要一上来大改架构

推荐顺序：

1. 先跑起来
2. 先读清楚一条链路
3. 先完成一个小需求
4. 再考虑抽象和重构

### 16.2 不要把所有逻辑堆到 `core`

优先放入对应业务 app。  
这样后面升级、排障和多人协作都会轻松很多。

### 16.3 优先复用现有模式

新增接口时优先复用现有 serializer / viewset / permission / page 注册方式。  
不要在大型项目里自己创造第四种写法。

### 16.4 每次改完都做最小验证

至少验证：

- 页面能打开
- 关键接口返回正常
- 没有跨组织权限泄漏
- 前端构建通过

## 17. 推荐的日常工作流

### 17.1 新接手第一天

建议完成：

1. 拉代码
2. 安装依赖
3. 跑通前端 build
4. 跑通 Django
5. 打开首页、项目页、设置页
6. 理解路由入口
7. 选一个很小的需求开始练手

### 17.2 每个需求的建议步骤

1. 先定位入口页面或入口接口
2. 顺链路找到后端和前端对应实现
3. 先改最小可行版本
4. 本地验证
5. 补测试
6. 再重构

### 17.3 大需求建议

如果是大需求，不建议一次性全面开改。  
建议拆成：

- 数据模型层
- API 层
- 页面层
- 编辑器层
- 测试层

逐步推进。

## 18. 最后建议

这个仓库可扩展性强，但历史层次也比较多。  
真正高效的二开方式不是“先把所有代码看完”，而是：

- 先理解整体结构
- 明确自己改哪一层
- 顺着最短链路动手
- 每次只解决一个清晰问题

如果后续需要继续细化，建议基于本手册再拆两份子文档：

- 后端二开手册
- 前端二开手册

这样团队协作会更清晰。
