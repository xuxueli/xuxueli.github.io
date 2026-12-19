## 《AI应用开发平台XXL-AI》

[![Actions Status](https://github.com/xuxueli/xxl-ai/workflows/Java%20CI/badge.svg)](https://github.com/xuxueli/xxl-ai/actions)
[![GitHub release](https://img.shields.io/github/release/xuxueli/xxl-ai.svg)](https://github.com/xuxueli/xxl-ai/releases)
[![GitHub stars](https://img.shields.io/github/stars/xuxueli/xxl-ai)](https://github.com/xuxueli/xxl-ai/)
[![License](https://img.shields.io/badge/license-GPLv3-blue.svg)](http://www.gnu.org/licenses/gpl-3.0.html)
[![donate](https://img.shields.io/badge/%24-donate-ff69b4.svg?style=flat-square)](https://www.xuxueli.com/page/donate.html)

[TOCM]

[TOC]

## 一、简介

### 1.1 概述

XXL-AI 是一个「**云本结合**」的 AI Agent 开发平台，提供两种同源同品牌、能力互补的交付形态，可按团队规模与使用场景独立选用，也可组合使用：

> - **云版**：以 Agent 编排为中枢，标准化扩展「MCP + SKILL + RAG」，配套多供应商、空间隔离、RBAC 权限与流式对话等工程化底座，可快速构建并一键发布 Agent。开源、开箱即用，支持集群部署与生产落地。
> - **本地版**：跨平台桌面客户端：面向个人的本地工作台，围绕本机项目目录提供对话、文件读写、终端命令、Git 审核与文件 / 浏览器工具面板等能力；支持多 Agent 编排、知识库、长期记忆，安装即用、离线可用，数据仅落本地 SQLite。

| 项 | 云版（Web 服务端） | 本地版（Desk 桌面端） |
|---|---|---|
| 形态 | B/S Web 应用，浏览器访问 | C/S 桌面应用，一键安装（mac / win / linux） |
| 面向 | 团队——多用户、多业务空间（Tenant） | 个人——单用户本地工作台 |
| 定位 | Agent 编排、一键发布、权限治理 | 本地优先，直接操作本机项目与系统能力 |
| 扩展 | MCP + SKILL + RAG，多供应商，流式对话 | 本地文件 / 终端 / 浏览器面板，三档资源权限 |
| 模块 | `xxl-ai-api` + `xxl-ai-ui` | `xxl-ai-desk` |
| 依赖 | MySQL + Redis + Milvus（可选） | 零依赖（仅本地 SQLite） |

### 1.2 特性

#### 1.2.1 云版

- **Agent 编排与一键发布（核心亮点）**

- 1、Agent 编排：模型 + 系统指令 + 知识库 + MCP + SKILL 组合为 Agent，各类资源均支持多选绑定；
- 2、一键发布：发布后生成 UUID 公开访问地址，管理端可查看该 Agent 的访客对话与消息记录；
- 3、流式对话：SSE 流式输出（思考过程 / 工具调用 / 回复内容），按发生顺序成时间线，基于 Redis Stream 无状态化，支持集群部署与断线 / 刷新续传；

- **MCP + SKILL + RAG，让 Agent 真能干活（标准化扩展）**

- 4、RAG 知识库：知识库 + 文档管理，文档分片向量化入库（Redis/Milvus），对话时检索上下文自动注入；
- 5、MCP 工具：支持远程（Streamable HTTP）与本地（stdio）MCP 服务接入，工具自动装配给 Agent，另附示例 MCP 服务 `xxl-ai-sample`；
- 6、SKILL 技能：以 `SKILL.md` + 文件树沉淀领域知识与脚本，自动物化为 Agent 可执行的技能目录；

- **多供应商与工程化底座，支持稳定上线**

- 7、多模型供应商：统一接入 OpenAI 兼容协议（Deepseek、智谱GLM、Ollama、OpenCode 等），支持供应商与模型两级管理、连通性测试与远程模型导入（区分对话 / 嵌入模型）；
- 8、空间隔离：多业务空间（Tenant）隔离数据，用户按空间授权，管理端与公开端共享权限体系；
- 9、账号安全：基于 XXL-SSO 登录认证，登录态（token）存于 Redis，支持集群部署与 SSO 集成；
- 10、权限管控：基于 RBAC 的菜单 / 按钮级权限，动态菜单下发、零路由改动；
- 11、系统管理：用户、系统配置、审计日志在线管理；
- 12、一键部署：随带 Docker Compose 一键部署栈（mysql + redis + milvus + api + sample）；

- **研发与架构**

- 13、Monorepo + 前后端分离：一套仓库统一托管 后端 API 与 前端 UI，统一版本与依赖管理；开发期前后端独立启动，部署期前端产物内嵌进 API jar 单包单端口发布；
- 14、AI + SKILL 驱动：内置开发 SKILL，AI 编程助手一键加载，按平台规范直生业务代码并落位，显著加速业务开发；
- 15、响应式 UI 与国际化：Vue3 + Element Plus + TypeScript，提供中文 / 英文两种语言；
- 16、可扩展架构：标准分层分包、业务模块自包含，模型 / 对话 / RAG / MCP / SKILL 运行时统一收口支撑层；

#### 1.2.2 本地版

- **本地优先，项目即工作区（核心亮点）**

- 1、安装即用：mac / win / linux 三平台一键安装，零服务依赖，断网也能正常对话；
- 2、数据不出本机：会话、消息与配置只落单文件 SQLite，运行目录可自定义，不连接任何外部数据库；
- 3、项目即工作区：项目 1:1 绑定本地目录、会话归属项目，Agent 直接在本机工程内工作；长期记忆可按项目开启，跨会话沉淀偏好与决策；
- 4、会话不丢：提问发送即落库，完成消息按快照落库，流式草稿定时落库；异常退出后重开会话可恢复到最近一次完整内容；

- **Agent 编排与扩展装配**

- 5、多 Agent 编排：按 Agent 组合系统指令、SKILL、MCP 与内置工具，新建会话即绑定，保存后下一轮生效；
- 6、统一扩展中心：MCP / SKILL / 内置工具集中管理并支持市场发现，未勾选的能力不参与对话；
- 7、运行可靠：模型调用与工具执行跑在独立进程，长任务不阻塞界面；兼容 OpenAI 协议，供应商与模型两级管理；

- **本机执行与安全可控**

- 8、本机直接干活：文件、Git、终端、浏览器统一为右侧 Tab，目录树与命令随会话隔离，浏览器操作带光标与动作反馈；
- 9、三档权限：仅可查看 / 工作区内修改 / 完全权限随会话持久化；越界写入在输入框位置内联审批，敏感目录始终拦截；
- 10、过程可观测：思考 → 工具 → 正文按发生顺序成时间线，工具调用带参数、状态与耗时；状态条汇总 Token 用量与上下文占用；

- **定时任务与个性化**

- 11、定时任务：支持自定义定时任务、定时启动会话，支持会话复用与阻塞策略、立即运行、运行日志、任务超时、并发上限、巡检兜底与保持电脑不休眠；
- 12、品牌与语言：应用名称、Slogan、Logo、会话区背景图与不透明度仅存本机；支持多主题与中英文切换；

### 1.3 下载

#### 文档地址

- [中文文档](https://www.xuxueli.com/xxl-ai/)

#### 源码仓库

| 源码仓库地址                                                                     | Release Download                                            |
|----------------------------------------------------------------------------------|-------------------------------------------------------------|
| [https://github.com/xuxueli/xxl-ai](https://github.com/xuxueli/xxl-ai)       | [Download](https://github.com/xuxueli/xxl-ai/releases)    |

#### 技术交流
- [社区交流](https://www.xuxueli.com/page/community.html)

### 1.4 环境

- Maven：3+
- Jdk：17+
- Mysql：8.0+
- Redis：8.0+
- NodeJs：22+
- Milvus：2.6+（可选：RAG 知识库向量库，缺省使用 Redis）

### 1.5 发展历程

于2026年6月，整合 XXL-BOOT 中的AI插件模块，升级为独立的 AI应用开发平台 XXL-AI。

于2026年9月，发布 1.0.0 版本，提供 Agent 编排、RAG 知识库、MCP 工具、SKILL 技能等核心功能，支持一键发布与流式对话。

## 二、快速入门

### 2.1 云版

#### 2.1.1 环境准备

- 后端：JDK 17+、Maven 3+、MySQL 8.0+、Redis 8.0+、Milvus 2.6+（可选）；
- 前端：Node.js 22+

#### 2.1.2 初始化数据库

下载项目源码并解压，获取 "数据库初始化SQL脚本" 并执行即可。数据库初始化SQL脚本 位置为:

```
/doc/db/
    - tables_xxl_ai.sql      ：数据库初始化SQL脚本
```

#### 2.1.3 源码编译

项目为 Monorepo 仓库，后端服务 与 前端工程 维护在同一个代码仓库中，通过不同目录模块隔离维护。解压源码，按 Maven 格式将源码导入 IDE，使用 Maven 编译即可，源码结构如下：

```
- xxl-ai/
    - xxl-ai-api              ：【前后端分离】后端API服务
    - xxl-ai-ui               ：【前后端分离】前端UI服务
    - xxl-ai-sample           ：示例 MCP 服务（可选）
```

#### 2.1.4 方式一：本地开发（前后端分离）

- 运行形态：前后端分开启动——后端 `xxl-ai-api`（8080）提供 API，前端 `xxl-ai-ui`（3000）提供页面，浏览器访问前端 `http://localhost:3000`。
- 项目说明：前端 `/api` 请求由 Vite 开发代理转发至后端 `8080`；本地开发**不涉及前端产物内嵌**（无需 `sync:dist`），内嵌单包部署见「2.5 方式二」「2.6 方式三」。

##### 步骤一：启动后端服务

后端配置文件地址：

```
/xxl-ai/xxl-ai-api/src/main/resources/application.properties
```

配置内容说明（数据库配置，与 ”2.2 初始化数据库“ 章节初始化的数据库保持一致）：

```
### xxl-ai, datasource。 数据库配置
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/xxl_ai?useUnicode=true&characterEncoding=UTF-8&autoReconnect=true&serverTimezone=Asia/Shanghai
spring.datasource.username=root
spring.datasource.password=root_pwd
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

### xxl-ai, redis。 缓存配置
spring.data.redis.host=localhost
spring.data.redis.port=6379
spring.data.redis.database=0
spring.data.redis.password=

### xxl-ai, rag。向量库实现：redis（缺省）/ milvus；
xxl-ai.rag.store=redis

### xxl-ai, milvus。向量数据库配置（仅 xxl-ai.rag.store=milvus 时使用）
xxl-ai.milvus.uri=http://127.0.0.1:19530
xxl-ai.milvus.username=
xxl-ai.milvus.password=
xxl-ai.milvus.database=default
```

补充说明：
- 后端服务默认端口为 `8080`，可通过 `server.port` 调整；
- 前后端分离项目依赖 Redis，部署前需确保 Redis 服务可用。

后端启动方式：

```
# 编译后端服务（本地开发无需前端产物）
cd /xxl-ai/xxl-ai-api
mvn clean package -Dmaven.test.skip=true

# 启动后服务
mvn spring-boot:run    
```

##### 步骤二：前端环境配置

配置文件地址（按环境区分，位于前端工程根目录）：

```
/xxl-ai/xxl-ai-ui/.env.development   # 开发环境
/xxl-ai/xxl-ai-ui/.env.staging       # 预发布环境
/xxl-ai/xxl-ai-ui/.env.production    # 生产环境
```

配置内容说明（以开发环境 `.env.development` 为例，`.env.production` 见下方说明）：

```
# 前端端口号
VITE_APP_PORT=3000

# 后端API地址（仅开发模式代理目标）
VITE_API_URL=http://localhost:8080
# 后端路由前缀（开发：/api，由 Vite 代理剥离后转发；生产：为空）
VITE_APP_BASE_API='/api'
```

补充说明：
- `VITE_API_URL`：后端 API 服务地址，仅开发模式下由 Vite 代理转发；
- `VITE_APP_BASE_API`：后端路由前缀。开发环境为 `/api`，Vite 代理时剥离后转发至后端；生产环境为空字符串，前端与 API 同源、接口直接走根路径（拍平）；
- 前端采用 **Hash 路由**（`/#/xxx`），hash 段不发送至服务端，故无需服务端 History 回退配置。

##### 步骤三：启动前端项目

开发模式下，进入前端目录，安装依赖并启动即可：

```
# 进入前端目录，安装依赖
cd /xxl-ai/xxl-ai-ui
npm install

# 启动开发服务器（开发期，3000）
npm run dev
```

启动后访问 `http://localhost:3000`，开发服务器会将 `/api` 前缀的请求自动代理至 `VITE_API_URL` 指定的后端服务。

#### 2.1.5 方式二：人工部署（生产部署）

部署期无需单独部署前端：先执行 `npm run build` 构建前端，再执行 `npm run sync:dist`（清理 `xxl-ai-api` 旧静态资源并复制最新产物），然后打包 API jar，`java -jar` 启动即同时提供页面与接口（无需 Nginx，也无需服务端 History 回退）：

```
# 1、构建前端并同步产物到后端静态资源目录
cd xxl-ai-ui && npm install && npm run build && npm run sync:dist && cd ..

# 2、打包含前端的内嵌 jar
mvn clean package

# 3、启动服务（页面与接口同在 8080）
java -jar xxl-ai-api/target/xxl-ai-api-*.jar
```

项目部署完成后，可通过如下地址及账号进行登录。
- 访问地址：http://localhost:8080 （按实际部署配置调整）
- 默认登录账号："admin/123456"

#### 2.1.6 方式三：Docker Compose 一键部署（生产部署）

支持 Docker Compose 一键部署（api 镜像直接打包"已内嵌前端"的 jar，页面与接口同在 8080）：    
（注意：该部署方式依赖本地构建环境，包括 node、npm、java、maven）

```
# 前提：代码clone本部 + 前往仓库目录
git clone https://github.com/xuxueli/xxl-ai.git
cd ./xxl-ai

# 第一步：构建前端并同步产物（npm run build 构建 dist，npm run sync:dist 复制到 xxl-ai-api 静态资源目录）
cd xxl-ai-ui && npm install && npm run build && npm run sync:dist && cd ..

# 第二步：构建后端
mvn clean package

# 第三步：进入 docker 目录（支持自定义 .env 配置，如修改 MYSQL_PATH 配置设置 Mysql 数据持久化目录）
cd ./docker/
cat .env

# 第四步：启动/停止项目
docker compose up -d
docker compose down
```

#### 2.1.7 方式四：Docker 镜像分步骤部署（生产部署）

支持 Docker Compose 分步骤安装方式：先打包 api 镜像/内嵌前端资源，然后再使用 Docker Compose 启动容器：  
（注意：该部署方式不依赖本地构建环境，可跳过“Docker镜像打包”步骤，直接操作“Docker Compose 启动容器”）

- **Docker镜像打包（可选）**：

```
# 第一步：构建前端并同步产物（npm run build 构建 dist，npm run sync:dist 复制到 xxl-ai-api 静态资源目录）
cd ./xxl-ai
cd xxl-ai-ui && npm install && npm run build && npm run sync:dist && cd ..

# 第二步：构建后端
mvn clean package

# 第三步：Image打包（AMD架构）
docker build \
	-t xuxueli/xxl-ai-api:{指定版本} ./xxl-ai-api \
	--platform linux/amd64  
```

- **Docker Compose 启动容器**：

```
# 第一步：进入 docker 目录（支持自定义 .env 配置，如修改 MYSQL_PATH 配置设置 Mysql 数据持久化目录）
cd ./docker/
cat .env

# 第二步：启动/停止项目 （注意：yml中版本需要和上述打包版本一致）
docker compose -f docker-compose-release.yml up -d
docker compose -f docker-compose-release.yml down
```

### 2.2 本地版

#### 2.2.1 安装依赖

```bash
cd ./xxl-ai-desk
npm install                                   # 一次性完成：postinstall 自动下载 Electron 二进制 + 重建原生模块
```

补充说明：
- `postinstall` 已串行执行 `install-electron`（下载 Electron 二进制并写入 `node_modules/electron/path.txt`）、`electron-builder install-app-deps`（重建 better-sqlite3 / node-pty）与 `scripts/fix-node-pty-perms.cjs`。
- 仅当使用 `--ignore-scripts` 安装、或下载失败（`npm run dev` 报 `Electron uninstall`）时，才需补执行：

```bash
npx install-electron                          # 补下载 Electron 二进制（等价于 node node_modules/electron/install.js）
npx electron-builder install-app-deps         # 补重建原生模块
```

#### 2.2.2 开发与构建

```bash
npm run dev                                   # 开发模式（HMR）
npm run type-check                            # 主进程 + 渲染进程类型检查
npm run build                                 # 类型检查 + 三进程构建
npm run pack                                  # 免安装打包（当前平台）

npm run build:mac                             # 打包对应平台安装包
npm run build:win
```

客户端启动顺序：`app.whenReady → 初始化数据库 → 预置供应商 → 注册 IPC → 创建窗口`；单实例锁防止多开争库。

#### 2.2.3 首次使用

1. 首次启动自动预置 **OpenCodeGo / Ollama / Deepseek / 智谱GLM** 四个供应商（与云版种子一致），并默认选中首个；
2. 进入 **设置 → 模型供应商** 新增或修改供应商（详见 3.2.2）；
3. 在 **设置 → 常规** 配置主题 / 语言，在 **设置 → 个性化** 配置名称 / Slogan；
4. 进入 **扩展中心 → Agent** 选择预设 Agent，或新建 Agent 并配置指令 / SKILL / MCP / 内置工具（详见 3.2.3）；
5. 在 **扩展中心 → 长期记忆** 新建项目并选择本地目录，回到对话页选择项目与 Agent 即可开始聊天（详见 3.2.4）。

## 三、操作指南

### 3.1 云版操作指南

> 本章以「从零跑通一个可对话的 Agent」为主线，按 **登录 → 空间 → 供应商/模型 → MCP / SKILL / 知识库 → Agent 编排 → 发布对话** 的顺序，结合界面截图逐步说明。所有管理操作均在管理端完成（开发 `http://localhost:3000`；合并部署 `http://localhost:8080`），默认账号 `admin/123456`。

#### 3.1 操作总览

| 步骤 | 菜单入口 | 操作目标 | 关键产出 |
|---|---|---|---|
| 1 | 登录页 | 登录管理端 | 进入工作台 |
| 2 | 系统管理 → 业务空间 / 用户管理 | 划分空间并授权用户 | 空间隔离生效 |
| 3 | 供应商模型 → 供应商 / 模型 | 接入 OpenAI 兼容供应商 | 可用对话 / 嵌入模型 |
| 4 | MCP工具 | 接入远程 / 本地 MCP 服务 | 可被 Agent 调用的工具 |
| 5 | SKILL技能 | 沉淀领域知识与脚本 | 可被 Agent 执行的技能 |
| 6 | RAG知识库 | 文档向量化入库 | 可检索的知识上下文 |
| 7 | Agent管理 | 编排并发布 Agent | 公开访问 UUID |
| 8 | `/#/chat/{uuid}` | 访客免登录对话 | 流式问答 |

> 依赖关系：步骤 3 的「对话模型」是步骤 7 的必选项，步骤 3 的「嵌入模型」是步骤 6 向量化的前提；步骤 4 / 5 / 6 产出的 MCP / SKILL / 知识库可在步骤 7 中按需多选绑定。**最小可用路径**为「步骤 1 → 3 → 7 → 8」。

#### 3.2 登录与工作台

- 打开管理端，输入账号 / 密码与验证码完成登录；验证码开关由系统配置 `system.login.captcha.enabled` 控制。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_01.png "登录页：账号 / 密码 / 验证码")

- 登录态基于 XXL-SSO 存储于 Redis（key 前缀 `xxl_sso_user:`），支持集群部署共享；登录后默认进入**工作台**（首页）。
- 工作台聚合 Agent 数量、SKILL 数量、MCP 数量、供应商模型数等关键指标，并提供 Agent 会话消息趋势 / 占比图表，便于快速掌握平台资源与用量。
- 顶部导航提供 **空间切换器** 与主题 / 语言等全局设置：管理员可见全部空间，普通用户仅见已授权空间；切换空间后前端请求自动携带 `xxl-space-id` 请求头，业务数据按空间隔离。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_02.png "工作台：资源统计与会话趋势")

#### 3.3 业务空间与用户管理

- 「系统管理 → 业务空间」维护多业务空间（Tenant）。新增时填写空间名称、空间编码、状态与备注；系统内置 `默认空间（default）`。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_03.png "业务空间管理：默认空间")

- 「系统管理 → 用户管理」维护用户账号，可新增 / 修改 / 启停用户，并通过「更多」为用户分配可见空间；普通用户仅能访问已授权空间的数据。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_04.png "用户管理：账号与状态")

#### 3.4 配置供应商与模型

- 「供应商模型 → 供应商」新增供应商，填写：供应商名称、接口地址（OpenAI 兼容 `base_url`）、API 密钥，以及可选的自定义请求 Header（value 支持 `{session}` 占位，用于按会话透传）。列表支持搜索 / 修改 / 删除，勾选记录后可执行「连通测试」。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_05.png "供应商管理：OpenCodeGo / Ollama / Deepseek / 智谱GLM")

- 进入供应商的「模型」（或「供应商模型 → 模型」）查看 / 维护其下模型：可点击「自动导入」拉取远程模型列表批量导入，也可「新增」手工配置。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_06.png "模型管理：对话模型列表（含自动导入）")

- 在弹出的「选择要导入的模型」中输入模型标识过滤、勾选目标模型后「确定」；已导入的模型会标记「已导入」，避免重复导入。
- 模型类型区分 **对话模型 / 嵌入模型**：对话模型用于 Agent 对话，嵌入模型用于知识库向量化。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_07.png "导入模型：勾选远程模型（已导入标记）")

#### 3.5 接入 MCP 工具

- 「MCP工具」新增 MCP 服务：
    - **远程**：协议类型选「远程」（Streamable HTTP），填写服务地址 URL 与 Headers；
    - **本地**：协议类型选「本地」（stdio），填写 `command / args / env / cwd`。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_08.png "MCP工具管理：远程示例 + 本地 Fetch / Filesystem")

- 保存后点击「测试连接」发起连通性测试，可查看服务名称、版本、可用工具数量、耗时及工具清单（名称 / 标题 / 介绍）；测试通过的工具即可在 Agent 中绑定启用。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_09.png "MCP 连通性测试：发现可用工具清单")

#### 3.6 编写 SKILL 技能

- 「SKILL技能」新增技能，填写名称与描述；系统自动播种固定骨架 `SKILL.md` + `scripts/` + `reference/`。
- 支持「上传SKILL」导入本地 Zip：自动解析 `SKILL.md` 的 frontmatter 信息生成SKILL并导入SKILL文件及内容。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_10.png "SKILL技能管理：技能列表与内容管理入口")

- 进入「内容管理」，以 **文件树 + Markdown 编辑器** 维护技能内容，支持新增目录 / 文件、重命名、移动、编辑与预览。
- `SKILL.md` 与 `scripts/`、`reference/` 为固定节点（列表中标记「固定」），禁止删除 / 改名 / 移动；其余内容可自由扩展。技能内容变更会刷新更新时间，Agent 下次使用时自动重新物化到本地技能目录。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_11.png "SKILL内容管理：文件树 + SKILL.md 编辑")

#### 3.7 创建 RAG 知识库

- 「RAG知识库」新增知识库：选择向量化供应商与嵌入模型，设置分片大小 / 重叠 / 检索数量等参数。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_12.png "RAG知识库管理：知识库列表")

- 进入知识库的「文档管理」，可「新增」（粘贴文本）或「上传文档」（txt / md）；勾选文档后执行「向量化」或「全库向量化」写入向量库，状态变为「已向量化」，并展示分片数。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_13.png "知识文档管理：已向量化文档与分片数")

- 点击「向量检索」进行检索测试：输入检索内容，返回命中文档、相似度与命中内容，用于验证分片与召回效果。向量化后的知识库可在 Agent 中绑定，对话时自动检索并注入上下文。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_14.png "向量检索：返回相似度与命中内容")

#### 3.8 创建并发布 Agent

- 「Agent管理」新增 Agent，填写 Agent 名称与介绍；列表展示模型供应商、发布状态与访问 URL。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_15.png "Agent管理：Agent 列表与发布开关")

- 在编辑弹窗中完成 Agent 编排：
    - **系统指令**：定义 Agent 的角色、语气与行为约束；
    - **模型供应商 / 对话模型**：选择 Agent 使用的对话模型（必选）；
    - **关联知识库 / 关联 MCP / 关联 Skill**：均支持多选绑定，运行时自动装配对应的 RAG、工具与技能。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_16.png "Agent 编排：指令 + 模型 + 知识库 / MCP / SKILL 关联")

- 保存后回到列表，打开「发布」开关：系统生成访问 UUID，发布后方可公开访问（未发布 / 停用的 Agent 不可公开访问）。管理端可查看该 Agent 的访客对话与消息记录。

#### 3.9 公开端对话

- 点击「前往Agent」或直接访问公开地址 `/#/chat/{uuid}`（免登录），页面自动创建 / 切换会话；输入问题即时流式返回，支持「新建对话」与历史会话切换。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_17.png "Agent 发布页：免登录对话入口")

- 对话支持 **思考过程折叠展示**（「深度思考」可展开 / 收起）与 **Markdown 实时渲染**；下图为 Agent 自我介绍示例。
- 执行过程按「思考 → 工具 → 正文」时间线展示，工具卡片带参数、状态与耗时；轮次摘要展示完成 / 中断 / 失败 / 截断与用时、步数、Token。
- 消息底部提供时间、复制、删除与（用户提问）编辑；删除用户提问时同步移除其后的助手回复。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_18.png "对话实例：Agent 自我介绍")

- 下图为 Agent 调用 MCP 工具（网页抓取）汇总「今日热点社会新闻」的多工具协作示例。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/img_19.png "对话实例：多工具协作汇总热点新闻")

- 生成中刷新页面或网络中断会自动**断点续传**，不丢失已生成内容。

### 3.2 本地版操作指南

> 本章按 **供应商 → Agent → 项目 → 对话 → 工具面板 → 设置 → 定时任务 → 应用中心 → 个性化** 的顺序说明本地版使用方式。

#### 3.2.1 界面总览

- 左侧**图标栏**（常驻）：首页、定时任务、应用中心、扩展中心、系统设置，以及已启用的应用入口；首页可展开为**会话栏**（项目分组 + 会话列表，可折叠 / 拖拽宽度）；
- 右侧**内容区**：顶栏（标题 / 模型切换）、消息流、输入框（Composer，底部为会话状态信息条）；
- 右侧**工具面板**：文件 / Git / 终端 / 浏览器统一为 Tab，可放大占满正文区、拖拽宽度，状态按会话隔离；
- 新建对话时，输入框下方必须选择**项目**与 **Agent**，并提供示例任务快速上手。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/desk/desk_01.jpg)

#### 3.2.2 配置模型供应商

进入 **设置 → 模型供应商** 新增 / 修改供应商：

- 名称：如 `DeepSeek`；
- 接口地址：OpenAI 兼容端点（如 `https://api.deepseek.com/v1`，裸地址自动补 `/v1`）；
- API Key：本地存储；
- 请求 Header：可选 JSON 对象，value 支持 `{session}` 占位符，对话时替换为当前会话 ID（如 OpenCode 使用 `{"x-opencode-session":"{session}"}`）；
- 模型列表：每行一个模型 ID，如 `deepseek-v4-flash`；可配置模型上下文窗口与模型类型，列表允许为空（后续再补充）；
- 编辑入口为右侧抽屉，名称与接口地址分别校验并去除首尾空格，保存后立即刷新列表。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/desk/desk_02.jpg)

#### 3.2.3 扩展中心与 Agent

**扩展中心**（左侧「扩展中心」入口）包含 **Agent / MCP 工具 / SKILL 技能 / 知识库 / 内置工具 / 长期记忆** 六个子页：

- **Agent**：新建 / 编辑 / 删除 Agent，配置名称、描述、图标、系统指令、知识库、SKILL、MCP 与内置工具分类；首次启动预置通用助手、编程助手、陪伴交流三个 Agent，默认 Agent 不可删除；
- **MCP 工具**：管理远程（Streamable HTTP）/ 本地（stdio）服务，支持连通测试、工具列举与市场发现；
- **SKILL 技能**：管理本地技能，支持目录 / Zip 导入、GitHub 安装与 skills.sh 市场；导入要求 `SKILL.md` 的 `name` 必填、`description` 可空，同名禁止，一个 Zip 可导入多个技能，导入结果通过专用弹框展示成功 / 跳过明细；本地目录 / Zip 导入不做体积与数量限制（在线安装另有阈值）；
- **知识库**：管理知识库与文档，支持新建 / 编辑 / 删除、文档上传 / 编辑 / 下载 / 删除、单文档与全库向量化、向量检测；上传前需选择嵌入供应商与模型，文档名统一不含扩展名；
- **内置工具**：查看客户端内置能力目录（文件 / 终端 / 浏览器 / 人机交互 / 通用），是否启用由 Agent 配置决定；
- **长期记忆**：按项目维度管理跨会话记忆，支持开关、查看 / 编辑与生成时间展示；每轮对话自动注入当前项目的记忆。

会话创建时绑定 Agent，运行时的系统指令、知识库、SKILL、MCP 与内置工具均取自该 Agent；Agent 保存后，绑定会话下一轮立即使用新配置，无需重建会话。知识库需先完成文档向量化，Agent 绑定后每轮提问前自动检索并注入命中片段。

#### 3.2.4 项目与会话

- 侧栏「项目」区与 **扩展中心 → 长期记忆** 均可维护本地项目：项目 1:1 强绑定本地磁盘目录，可新建（目录选择）、重命名、在文件管理器中显示、删除（级联删除会话 / 消息 / 记忆）；
- 项目列表支持**长期记忆**开关与记忆查看：开启后按项目维度沉淀跨会话偏好 / 事实 / 决策，并自动注入后续对话；
- 会话必须归属某项目并绑定 Agent；新建对话需同时选择项目与 Agent，创建后归属不可修改；
- 侧栏按项目分组会话，支持搜索、重命名、删除与排序；首条消息即时生成会话标题；生成中切换会话再切回不丢内容。

#### 3.2.5 对话与资源权限

- 输入框左侧提供 **三档权限选择器**（随会话持久化，默认工作区内修改）：
  - **仅可查看（read-only）**：全局可读；不装配写入 / 命令工具，MCP 只放行显式只读的工具；
  - **工作区内修改（workspace-write）**：全局可读；仅项目目录与系统临时目录可直接写入，其它写入在输入框位置内联展示审批，可选「允许本次 / 本会话允许 / 拒绝」；
  - **完全权限（full-access）**：全局读写；系统目录与用户敏感目录（如 `~/.ssh`）仍由统一拦截机制阻止；
- 危险命令规则库始终生效，不随权限档位放开；
- 输入框「+」可关联项目文件 / 文件夹，仅随下一条消息下发；输入框底部会话状态信息条展示会话统计、Token 用量与上下文占用；
- 助手消息按**片段发生顺序**渲染时间线（思考 → 工具 → 正文交错），思考运行中实时展开、完成后收起；工具调用独立成行，展示动作、参数、状态与耗时，点击可展开入参 / 结果；轮次结束展示耗时摘要；
- 代码块为 GitHub 风格（语言标签 + 复制），接入语法高亮。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/desk/desk_03.jpg)

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/desk/desk_04.jpg)

#### 3.2.6 工具面板（文件 / Git / 终端 / 浏览器）

- 右侧工具面板统一为 Tab，顺序为文件、浏览器、Git、终端；开发者模式追加「会话观测」Tab；
- **文件面板**：项目目录树（懒加载 / 过滤 / 折叠）+ 代码编辑（行号、高亮、`⌘/Ctrl+S` 保存）+ 预览，随本地文件变更自动刷新，支持「打开所在文件夹 / 用指定应用打开」；
- **Git 面板**：查看项目空间 Git 变更、审核与推送；
- **终端面板**：基于 node-pty + xterm，按项目目录启动，支持终端命令行操作；
- **浏览器面板**：内嵌 `webview`，多标签、前进 / 后退 / 刷新、地址栏搜索兜底、系统浏览器打开；工具栏支持常用操作与快捷键；Agent 操作时在页面上叠加虚拟光标与动作提示，实时展示点击、输入、滚动等状态；

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/desk/desk_05.jpg)

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/desk/desk_06.jpg)

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/desk/desk_07.jpg)

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/desk/desk_08.jpg)

#### 3.2.7 设置与运行数据

- **设置 → 常规**：外观 / 主题 / 语言、全局快捷键即时生效；
- **设置 → 个性化**：配置应用名称、Slogan，以及品牌资源（Logo、会话区背景图与背景不透明度），详见 3.2.10；
- **扩展中心 → 长期记忆**：维护项目列表、记忆开关与记忆内容；
- **设置 → 运行设置**：配置 Node / Python 运行环境与开发者模式；
- **应用设置**：已安装应用在「应用中心 → 我的应用」中点击「设置」打开各自配置（如笔记的存储目录与启用开关）；
- **数据目录**：macOS / Linux 默认 `~/.config/xxl-ai-desk`，Windows 默认 `%APPDATA%\xxl-ai-desk`；可在设置中查看 / 浏览 / 打开 / 修改，修改后重启生效；自定义目录记录在固定引导目录下的 `xxl-ai-desk-config.json`；
- 会话 / 消息 / Agent / 供应商 / 项目 / 记忆 / 定时任务 / 应用状态 / 设置均落本地 SQLite，API Key 本地存储。

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/desk/desk_09.jpg)

![图片](https://www.xuxueli.com/project/static/xxl-ai/images/desk/desk_10.jpg)

#### 3.2.8 定时任务

左侧「定时任务」板块用于按触发规则定时启动会话，包含 **任务列表 / 运行日志 / 调度设置** 三个子页：

- **任务列表**：按关键词、项目、Agent 与启停状态筛选；行内支持立即运行、查看运行日志、编辑与删除，启停开关即时生效。
- **运行日志**：每次触发一条记录（含失败跳过），支持按任务与触发日期范围筛选、分页（10 / 20 / 50，默认 10 条）；「日志清理」按任务与触发时间范围删除日志，「查看会话」直接进入对话详情。
- **调度设置**：保持电脑不睡眠、最大并发任务数与任务巡检间隔（30 ~ 600 秒，默认 60 秒），修改即保存生效，并展示上次 / 下次巡检时间。

**运行原理**

- 触发规则为 Cron 表达式（秒 分 时 日 月 周 年，本地时区）；主进程为每个启用任务维护一个 croner 调度器，触发回调只做准入与派发，会话轮次异步执行，不阻塞计时器。
- 仅在应用运行期间触发：启动与系统唤醒时按调度过期策略处理最近一次错过——`ignore` 写失败日志不补跑，`runOnce` 补跑一次；早于创建 / 配置生效时刻的历史计划不回溯。
- 同一任务串行执行：上一轮未结束时按会话阻塞策略「忽略本次 / 强制调度」处理；所有任务受最大并发数限制。
- 任务维度设置超时时间（不限时 / N 分钟），超过后由巡检主动终止本轮；运行态悬挂由巡检兜底结算，避免任务永久卡在运行中。

**内置示例**

- 首次初始化写入「每日早报」（每天 8:00，复用会话）与「每周行业观察」（每周一 9:00，每次新建）两个示例任务，默认停用，供参考规则与指令写法。
- 示例只在从未播种且任务表为空时写入：用户删除后不再回填，已有任务的升级用户不注入。

**会话复用**

- **每次新建会话**：每个周期创建一条新会话，标题为「任务名 · 月-日 时:分」。
- **复用上次会话**：沿用上次会话继续对话，标题随本次运行刷新；会话已删除、不属于该任务时自动新建。
- 定时会话固定 `trigger_type='schedule'`，侧栏显示闹钟标记，创建后不可改为手动会话。

**与手动会话的差异**

- 完全一致：执行链路、流式渲染、消息落库、摘要与记忆；定时轮次由主进程发起，界面同样实时展示思考 / 工具 / 正文。
- 唯一行为差异：定时会话无人值守，越界写入（含命令写入）自动拒绝，`ask_user` 回填「自行决策」；手动会话弹出审批面板。
- 额外记录：运行日志、任务行的上次运行结果、运行中状态，以及并发与超时控制；删除任务保留历史会话，运行日志一并清理。

#### 3.2.9 应用中心与笔记

左侧「应用中心」入口 提供 应用管理 和 应用市场 能力，支持应用的发现、安装、卸载、配置管理等操作。

#### 3.2.10 个性化与品牌

「设置 → 个性化」在应用名称与 Slogan 之外，支持自定义品牌资源：

- **Logo**：用于运行期窗口 / Dock 图标、会话空态与关于页；支持 PNG / JPG / WEBP / GIF / BMP / ICO，最大 2MB；可恢复默认；安装包图标不受影响；
- **背景图**：仅作用于会话内容区，支持 PNG / JPG / WEBP / GIF / BMP / ICO / SVG，最大 15MB；可移除；
- **背景不透明度**：仅在设置背景图后展示，拖动时实时预览，释放后自动保存；

## 四、云版 vs 本地版

XXL-AI 提供「**云本结合**」两种交付形态，二者同源同品牌、能力互补，可按团队规模与使用场景独立选用，也可组合使用：

- **云版（Web 服务端）**：由 `xxl-ai-api` + `xxl-ai-ui` 组成，B/S 架构、浏览器访问，面向团队的多用户 AI Agent 平台，强调统一管理、权限治理与一键发布；
- **本地版（Desk 桌面端）**：`xxl-ai-desk`，基于 Electron + Vue3 + Pi 的跨平台桌面客户端，本地优先、开箱即用，面向个人的本地工作台，强调对本机项目与系统能力的直接操作。

> 命名说明：官方文档中「云版」对应 Web/服务端版本（部署在服务器、浏览器访问），「本地版」对应 Desk 桌面客户端版本（安装在本机）。两版命名以本章为准，后文统一称 **云版** 与 **本地版（Desk）**。

### 4.1 定位说明

| 项 | 云版（Web 服务端） | 本地版（Desk 桌面端） |
|---|---|---|
| 仓库模块 | `xxl-ai-api` + `xxl-ai-ui`（Monorepo） | `xxl-ai-desk`（独立子工程） |
| 产品形态 | B/S Web 应用，浏览器访问（开发 `:3000`，部署 `:8080` 单包） | C/S 桌面应用，Electron 一键安装（mac / win / linux） |
| 运行位置 | 服务器（集群可水平扩展） | 用户本机（单机本地优先） |
| 服务对象 | 多用户 / 多业务空间（Tenant）团队 | 单用户本地工作台 |
| 与其它模块关系 | 依赖 MySQL / Redis/ Milvus（可选） | **零依赖**：不连 api / ui / sample 及其 MySQL / Redis / Milvus |

### 4.2 特性对比

| 能力维度 | 云版（Web 服务端） | 本地版（Desk 桌面端） |
|---|---|---|
| Agent 编排与发布 | 模型 + 系统指令 + 知识库 + MCP + SKILL 组合，一键发布生成免登录公开地址 `/#/chat/{uuid}`，管理端可查看访客对话与消息记录 | 多 Agent 管理：扩展中心按 Agent 配置指令 / 知识库 / SKILL / MCP / 内置工具，会话创建即绑定 Agent，运行时按 Agent 实时装配 |
| 多模型供应商 | 供应商 + 模型两级管理，连通性测试、远程模型自动导入，区分对话 / 嵌入模型 | 供应商 + 模型本地配置，首次启动预置 OpenCodeGo / Ollama / Deepseek / 智谱GLM，支持 `{session}` 请求头占位与模型上下文窗口 |
| 流式对话 | SSE + Redis Stream 无状态化，支持集群部署与断线 / 刷新续传；思考 / 工具 / 正文时间线、轮次状态与 Token 统计 | 主进程 / 运行时进程 IPC 事件流，思考 / 工具 / 正文按发生顺序时间线渲染，轮次耗时摘要、会话状态信息条、代码高亮 |
| MCP 工具 | 远程（Streamable HTTP）与本地（stdio）在线管理、连通测试，运行时自动装配 | 扩展中心统一管理 + mcp.so 市场发现，按 Agent 勾选后装配 |
| SKILL 技能 | 在线管理 `SKILL.md` + 文件树，支持本地上传 Zip（一包多技能、同名禁止），自动物化为可执行技能目录 | 扩展中心统一管理 + 目录 / Zip 导入 + skills.sh / GitHub 市场安装，按 Agent 勾选后装配 |
| RAG 知识库 | 知识库 + 文档管理，分片向量化入库（Redis / Milvus），对话自动检索注入 | 知识库 + 文档管理，Markdown / Text / Word / PDF / PPT 解析，分片向量化入本地 SQLite，按 Agent 绑定并在每轮提问前检索注入 |
| 本地系统能力 | 不直接操作本机文件 / 终端 / 浏览器 | **核心差异**：本地文件读写与检索、终端命令（node-pty + xterm）、Git 变更审核、统一工具面板（文件 / Git / 终端 / 浏览器） |
| 读 / 写安全控制 | 空间归属 + RBAC + 审计日志 | **三档资源权限**：仅可查看全局读、工作区内修改限定项目与系统临时目录、完全权限全局读写；敏感操作统一拦截，越界在输入框位置内联展示审批「允许本次 / 本会话允许 / 拒绝」 |
| 会话与上下文 | 会话 / 消息落 MySQL，按空间隔离；公开端以 `uuid` + `visitorId` 隔离 | 会话 / 消息落本地 SQLite，1:1 归属项目并绑定 Agent；生成中会话内存缓存，切换不丢流式增量；项目维度记忆 |
| 会话可靠性 | SSE + Redis Stream，断线 / 刷新可续传；工具结束快照 + 文本 3s 节流快照，生成中转超时兜底 | 用户提问发送即落库，完成消息按快照落库，流式回复草稿定时落库；异常退出后可恢复到最近一次完整内容 |
| 定时任务 | / | 定时任务：Cron触发规则、任务列表 / 运行日志 / 调度设置、立即运行、会话复用与阻塞策略、任务超时、最大并发、巡检兜底、保持电脑不休眠、定时会话交互自动结算 |
| 应用中心与内置应用 | / | 应用中心 + 内置笔记：安装 / 启用 / 配置分离，应用设置面板按应用注册，卸载不清除本地业务文件 |
| 界面自定义 | 主题与 i18n | 应用名称 / Slogan、Logo、会话区背景图与不透明度、浅色 / 深色 / 跟随系统 + 多主题配色、中 / 英双语 |
| 数据存储 | MySQL（业务 + 平台表）、Redis（登录态 + 对话流 + 向量检索）、Milvus（可选） | 单文件 SQLite（better-sqlite3 + Drizzle），运行时数据目录可自定义 |
| 登录与权限 | XXL-SSO 登录（Redis 存储登录态）、RBAC 菜单 / 按钮权限、动态菜单零路由改动 | 无登录 / 无角色体系，纯本地应用 |
| 多语言与主题 | Vue3 + Element Plus + TypeScript，中 / 英 i18n，动态菜单 | Vue3 + Element Plus + TypeScript，中 / 英 i18n，浅色 / 深色 / 跟随系统 + 多主题配色 |
| 部署与运维 | 前后端分离开发、前端内嵌单包部署、Docker Compose 一键部署 | electron-builder 三平台打包（dmg / nsis / AppImage 等），免安装可 `pack` |
| 内核技术栈 | SpringBoot + MyBatis + spring-ai + XXL-SSO + Redis Stream | Electron + Vue3 + **Pi**（`pi-ai` + `pi-agent-core`，独立 `utilityProcess` 运行时） |

### 4.3 差异剖析

1. **架构定位差异**：云版是「平台」——多租户、多用户、多空间，资源（供应商 / 知识库 / MCP / SKILL / Agent）集中管理、统一发布；本地版是「客户端」——单机单用户、本地优先，围绕本机项目目录工作。
2. **数据与部署差异**：云版依赖 MySQL + Redis，Milvus 按需可选，支持集群扩展与高可用；本地版仅需一个 SQLite 单文件，零服务依赖，安装即用、离线可用。
3. **运行时差异**：云版基于 spring-ai `ChatClient`，对话生成 worker 经 Redis Stream 解耦，支持无状态转发与断点续传；本地版基于 Pi Agent 运行时，独立 `utilityProcess` 承载模型调用与工具执行，主进程只做 IPC 网关与越界审批，保证流式与 UI 顺滑。
4. **能力侧重差异**：云版强在「资源编排 + 一键发布 + 权限治理 + 团队协作」；本地版强在「本地系统操作」——直接读写项目文件、执行终端命令、内嵌浏览器 / 文件编辑器，是真正落地到编码场景的本地 Agent。
5. **安全控制差异**：云版以空间 + RBAC + 审计做边界；本地版以「三档资源权限 + 路径闸门 + 敏感操作拦截」做边界（默认工作区内修改，完全权限下敏感目录仍拦截）。

### 4.4 使用场景与选型建议

| 场景 | 推荐版本 | 理由 |
|---|---|---|
| 企业内部统一建设 AI 应用平台，多团队 / 多业务线 | **云版** | 多空间隔离、RBAC 权限、集中管理供应商与知识、审计日志 |
| 将 Agent 作为对外服务发布给访客或第三方系统 | **云版** | 一键发布 UUID 公开地址，管理端可观测访客对话（v1.2.0 规划 OpenAPI） |
| 需要集群部署、高并发、断线续传的生产级部署 | **云版** | SSE 无状态化 + Redis Stream，任一节点可服务任一连接 |
| 个人开发者本地写代码、改项目、跑命令 | **本地版（Desk）** | 项目目录沙箱 + 终端 + 文件面板，直接在本地工程上干活 |
| 隐私 / 离线 / 数据不出本机的场景 | **本地版（Desk）** | 零服务依赖、数据仅存本地 SQLite，不连外部数据库 |
| 想要开箱即用的桌面 Agent 体验（类 ChatGPT Desktop） | **本地版（Desk）** | 跨平台一键安装，预置多供应商，快速开始对话 |

> 组合使用建议：团队用**云版**做统一平台与对外发布，个人上手**本地版（Desk）**做本地编码工作台；两版各自独立、互不依赖，可分别安装使用。

### 4.5 整体架构

XXL-AI 采用「**云本结合**」：云版（Web / 服务端）与本地版（Desk 桌面端）同源互补。整体自上而下分为**入口、前端、应用、运行时、支撑、外部**六层：

```
┌──────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 入口层   管理端 admin（浏览器） · 公开端访客 /#/chat/{uuid} · Desk 桌面客户端（mac / win / linux）   │
├──────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 前端层   云版   xxl-ai-ui —— Vue3 + Vite + Element Plus + TS；开发 :3000，生产内嵌进 API（Hash 路由）│
│          本地版 Desk Renderer —— Vue3 + Element Plus；contextBridge → window.desk.*                  │
├──────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 应用层   云版   xxl-ai-api —— SpringBoot + MyBatis + XXL-SSO，:8080                                  │
│                  framework：登录鉴权 · RBAC 菜单/按钮 · 系统管理 · 审计日志                          │
│                  business：空间 · 供应商 · 知识库 · MCP · SKILL · Agent · Chat                       │
│          本地版 Desk Main —— IPC 网关 · SQLite(Drizzle) 持久化 · Agent 托管 · 越界审批               │
├──────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 运行时层 云版   harness —— llm · chat · rag · mcp · skill · supplier（运行时支撑，无 Controller）    │
│          本地版 Pi 运行时 —— pi-ai + pi-agent-core，独立 utilityProcess                              │
├──────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 支撑层   云版   MySQL（业务/平台） · Redis（登录态 + 对话流） · Milvus（向量库）                     │
│          本地版 SQLite 单文件（零依赖） · 本地文件 / 终端 / 浏览器                                   │
├──────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 外部层   OpenAI 兼容供应商（对话/嵌入） · 远程/本地 MCP 服务 · 示例 xxl-ai-sample（可选）            │
└──────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

## 五、总体设计（云版）

### 5.1、架构设计

#### 5.1.1、架构图：前后端分离&分布式架构

云版整体分为「入口 → 前端 → 应用 → 运行时 → 支撑 → 外部」六层（分层全景见 §4.5），开发期前后端分离、部署期前端产物内嵌进 API，单进程单端口对外：

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                                   浏览器 / 客户端                                    │
│ 管理端 admin（登录后使用）        ·        公开端访客（/#/chat/{uuid}，免登录）        │
└──────────────────────────────────────────────────────────────────────────────────────┘
                                            │  HTTP / SSE
┌──────────────────────────────────────────────────────────────────────────────────────┐
│  前端  xxl-ai-ui   ·   Vue3 + Vite + Element Plus + TypeScript   ·   开发 :3000      │
│ · 开发：Vite 代理 /api → 8080；生产：产物内嵌进 xxl-ai-api，随 :8080 一并对    │
│ · 后端下发动态菜单 · 零路由改动（Hash） · 中 / 英 i18n                               │
│ · 列表 / 表单 CRUD · SSE 流式对话：思考折叠 · Markdown 渲染 · 断线 / 刷新续传         │
└──────────────────────────────────────────────────────────────────────────────────────┘
                                            │  生产同源：页面与接口同端口（8080）
┌──────────────────────────────────────────────────────────────────────────────────────┐
│          后端  xxl-ai-api   ·   SpringBoot + MyBatis + XXL-SSO   ·   :8080           │
│ · 静态资源：classpath:/static/（内嵌前端产物，/** 提供页面）                          │
│ · framework ：登录鉴权 / RBAC 菜单按钮权限 / 系统管理 / 审计日志                     │
│ · business  ：space · supplier · knowledge · mcp · skill · agent · chat              │
│ · harness   ：llm · chat · rag · mcp · skill · supplier（运行时支撑，无 Controller） │
│ · 统一响应 Response{code,msg,data}；@XxlSso 鉴权；按 xxl-space-id 空间隔离           │
└──────────────────────────────────────────────────────────────────────────────────────┘
                                            │  JDBC / Redis 协议 / gRPC / HTTP(S)
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                                  基础设施与外部依赖                                  │
│ · MySQL    ：xxl_ai 库 —— 平台表 + 业务表（按 space_id 空间隔离）                    │
│ · Redis    ：SSO 登录态（xxl_sso_user:）+ 对话任务队列 / 结果流（Redis Stream）      │
│ · Milvus   ：RAG 向量库（知识库分片向量化，可选）                                    │
│ · 外部服务 ：OpenAI 兼容供应商（对话 / 嵌入模型）、远程 / 本地 MCP 服务              │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

#### 5.1.2、设计思路

云版以「**一套仓库、两种运行态、分层解耦**」为核心设计思路：

- **分层解耦**：入口（管理端 admin / 公开端访客）/ 前端（`xxl-ai-ui`）/ 应用（`xxl-ai-api`：`framework` 平台内置 + `business` 业务扩展）/ 运行时（`business/harness`）/ 支撑（MySQL / Redis/ Milvus（可选））/ 外部（OpenAI 兼容供应商、MCP 服务）各层单向依赖，上层不绕过下层；
- **开发分离、部署合并**：开发期前后端独立启动、独立迭代（前端 3000、后端 8080）；部署期前端产物内嵌进 API jar，单包（单进程单端口）发布，无需 Nginx 与 History 回退（Hash 路由）；
- **能力分层落位**：平台内置能力（登录鉴权、RBAC、系统管理、审计）入 `framework`，业务能力（space / supplier / knowledge / mcp / skill / agent / chat / memory）入 `business`，Agent 运行时支撑（llm / chat / rag / mcp / skill / supplier，无 Controller）入 `business/harness`；
- **共享底座**：前后端共享数据库表结构、空间与 RBAC 权限模型、登录鉴权（XXL-SSO）、系统管理能力、统一响应规范与开发 SKILL 规范；
- **生成与传输解耦**：对话生成走 Redis Stream，请求节点只做校验落库与转发，任一节点可服务任一连接，支持集群部署与断线续传（详见 5.5.1）。

#### 5.1.3、技术选型

| 维度 | 方案 |
|---|---|
| 后端框架 | SpringBoot + MyBatis，单包内嵌前端产物（8080） |
| AI 运行时 | spring-ai（OpenAI 兼容 ChatModel / EmbeddingModel）+ Redis Stream |
| 登录鉴权 | XXL-SSO（`com.xuxueli:xxl-sso-core`，`@XxlSso` 注解鉴权，登录态存 Redis） |
| 权限模型 | RBAC 菜单 / 按钮级（`XxlRoleEnum` 枚举资源，`v-hasPermi` 前端校验） |
| 前端框架 | Vue3 + Vite + Element Plus + TypeScript，Hash 路由，中 / 英 i18n |
| 数据存储 | MySQL（平台表 + 业务表）+ Redis（登录态 / 对话流 / 向量检索）+ Milvus（可选） |
| 部署运维 | Maven 构建 + Docker Compose 一键部署（mysql + redis + milvus + api + sample） |

### 5.2、Monorepo 仓库

#### 5.2.1、仓库设计

项目采用 Monorepo 仓库模式，将 后端服务 与 前端工程 维护在同一个代码仓库中，通过不同目录模块隔离维护，统一版本管理与依赖管理，便于协同开发与一键构建。

- 后端统一通过 Maven 父工程管理，根目录 `pom.xml` 集中维护模块依赖版本（如 SpringBoot、Mybatis、MySQL、XXL-SSO 等），子模块 `xxl-ai-api` 继承使用；
- 前端模块 `xxl-ai-ui` 独立通过 npm 管理依赖（Vue3/Vite/ElementPlus/TypeScript），与后端 Maven 工程解耦；
- `doc/db` 集中管理数据库初始化脚本（建库 + 全量框架表 + 种子数据单文件初始化）；
- `.agents/skills` 集中管理 开发 SKILL（xxl-ai），为 AI 辅助开发提供平台级规范。

仓库目录结构如下：

```
xxl-ai/
│
├── pom.xml                                    # 父工程Maven配置：统一管理模块及依赖版本
├── README.md                                  # 项目说明与快速开始
├── AGENTS.md                                  # 开发规范与 Skill 使用指南
├── .agents/skills/                            # 【AI 开发 SKILL 目录】
│   └── xxl-ai/SKILL.md                        # 开发 Skill（name: xxl-ai）
├── xxl-ai-spec/                               # 需求落盘目录（plan.md + 建表/初始化 SQL）
│
├── doc/                                       # 文档目录
│   ├── db/                                    # 数据库脚本目录
│   │   ├── tables_xxl_ai.sql                  # 建库 + 框架表 + 业务表 + 种子数据【必须】
│   └── XXL-AI官方文档.md                      # 官方文档
│
├── docker/                                    # Docker Compose 编排目录（mysql + redis + milvus + api(内嵌前端) + sample）
│   ├── docker-compose.yml                     # 一键部署编排
│   └── .env                                   # 部署环境变量
│
├── xxl-ai-api/                              # 后端API服务（8080；部署期内嵌前端产物，单包单端口）
│   ├── pom.xml                                # Maven配置（继承父工程；前端产物经 xxl-ai-ui 的 sync:dist 同步内嵌）
│   ├── Dockerfile                             # 容器构建配置
│   └── src/main/
│       ├── java/com/xxl/ai/api/
│       │   ├── XxlAiApiApplication.java       # 启动类
│       │   ├── framework/                     # 平台内置：系统管理、登录鉴权、审计日志、工具组件等
│       │   └── business/                      # 业务扩展包：space/supplier/knowledge/mcp/skill/agent/chat
│       │       └── harness/                   # 运行时支撑层：loop/content/session/tool/runtime/model/memory/mcp/skill/rag（无 controller）
│       └── resources/
│           ├── application.properties         # 主配置文件
│           ├── mapper/
│           │   ├── framework/system/          # 平台内置 MyBatis 映射文件
│           │   └── business/{module}/         # 【扩展点】业务扩展 MyBatis 映射文件（按模块平铺）
│           └── i18n/                          # 后端国际化资源（message_{zh,en}.properties）
│
├── xxl-ai-sample/                         # 示例 MCP 服务（spring-ai @McpTool，Streamable HTTP，8091）
│   ├── pom.xml                                # Maven配置（继承父工程）
│   └── src/main/java/com/xxl/ai/api/sample/   # 启动类 + SampleMcpTool
│
└── xxl-ai-ui/                               # 前端UI工程（开发 3000；Hash 路由）
    ├── package.json                           # 前端依赖配置
    ├── vite.config.ts                         # Vite构建配置
    └── src/
        ├── main.ts                            # 入口文件
        ├── modules/                           # 模块自包含目录（页面/接口/类型聚合）
        │   ├── framework/                     # 平台内置模块（auth/system/dashboard/help/common）
        │   └── business/                      # 业务模块（space/supplier/knowledge/mcp/skill/agent/chat）
        ├── composables/                       # 组合式函数（usePageParams/useEnumOption 等）
        ├── components/                        # 通用组件（RightToolbar/Pagination/Editor 等）
        ├── directive/                         # 自定义指令（v-hasPermi/v-hasRole）
        ├── i18n/                              # 文案中心（locales/{zh,en}.json）
        ├── layout/ · router/                  # 布局与路由
        ├── store/                             # 状态管理
        ├── utils/                             # 工具类
        ├── types/                             # 全局基础类型
        └── default-settings.ts                # 全局配置
```

补充说明：
- 构建：后端模块在仓库根目录执行 `mvn clean package` 即可一键编译全部 Maven 模块；前端模块进入 `xxl-ai-ui` 目录执行 `npm install`、`npm run dev` 即可本地启动；
- 部署：前端产物内嵌进 `xxl-ai-api` 单包发布（先 `cd xxl-ai-ui && npm run build && npm run sync:dist` 构建并同步产物到后端静态资源目录，再 `mvn clean package`），页面与接口同在 8080；前端工程 `xxl-ai-ui` 开发期 `npm run dev`，示例 MCP 服务 `xxl-ai-sample` 为可选联调组件；
- 扩展：新增业务模块时，可在各模块 `business` 扩展包中开发，并配套放置 Mapper 映射文件、模板文件及配置文件。

#### 5.2.2、代码原则

- **分层落位**：平台内置能力入 `framework`，业务能力入 `business/{module}`，运行时支撑入 `business/harness`（不写 Controller）；
- **模块自包含**：前端业务按 `modules/business/{module}` 聚合页面 / 接口 / 类型，仅跨模块通用件才进 `components`；
- **依赖版本固定**：根 `pom.xml` 与 `package.json` 维护精确版本，统一升级、统一构建；
- **统一规范**：统一响应 `Response{code,msg,data}`、`@XxlSso` 鉴权、`xxl-space-id` 空间隔离、中英文案成对提交；
- **AI 可落位**：新增模块按 `.agents/skills/xxl-ai` 的落位清单与代码骨架产出，再按校验清单自检。

### 5.3、开发扩展

#### 5.3.1、AI + Skill 辅助开发

为让 AI 编程助手也能产出平台级规范代码，仓库在 `.agents/skills/` 内置 开发 SKILL，作为 AI 的“项目内专业规范”：

```
.agents/skills/
└── xxl-ai/SKILL.md            # 开发 Skill（name: xxl-ai）
```

每个 SKILL 均内置如下内容，保证 AI 产物符合平台规范：

- 工程结构速览与通用规范引用；
- 后端落位清单（实体 / Mapper / Service / Controller 件套、包路径、方法顺序、分页与校验约定）；
- 前端落位清单（types/api/pages）与列表页代码骨架；
- 菜单 / 按钮权限注册模板（`XxlRoleEnum` 枚举资源）与「校验清单」；
- 参考样例文件绝对路径。

工作原理：AI 编程助手检测到任务时自动加载 SKILL，按 “建表 → 后端 → 前端 → 菜单权限 → 验证” 标准流程直生代码并落位，最后按校验清单自检交付。（平台内置代码生成器已下线，统一以 SKILL 直生等价代码。）

#### 5.3.2、开发分离 / 合并部署模式

XXL-AI 开发期前后端分离、部署期合并：前端产物内嵌进 API jar，单进程单端口对外，共享同一套数据库与权限体系（架构见 5.1.1）：

- 后端：`xxl-ai-api`（8080），承载 登录鉴权、RBAC 权限、系统管理、AI 运行时（模型 / RAG / MCP / SKILL），部署期同时托管内嵌前端静态资源；
- 前端：`xxl-ai-ui` 工程基于 Vue3 + Element Plus + TypeScript，菜单由后端下发、`loadView` 自动映射页面、零路由改动；开发期 `npm run dev`（3000，`/api` 代理），部署期产物内嵌进 API jar；
- 协作形态：开发期前后端独立启动、独立迭代；部署期单包（单进程单端口）发布，无需 Nginx 与 History 回退。

前后端共享：数据库表结构、空间与 RBAC 权限模型、登录鉴权（XXL-SSO）、系统管理能力、统一响应规范与开发 SKILL 规范。

### 5.4、Harness设计

云版把 Agent 运行时能力统一收敛到 `business/harness`（llm / chat / rag / mcp / skill / supplier），对外不暴露 Controller，由对话生成 worker `ChatStreamTool` 统一调度；业务层（`business`）只做资源管理与配置读写，二者边界清晰：

| 组件 | 目录 | 职责 |
|---|---|---|
| Agent | `business/agent` + `harness/loop` | 能力编排单元：模型、系统指令、知识、MCP、SKILL、记忆的组合与对话装配 |
| 供应商 | `business/supplier` + `harness/model` | OpenAI 兼容供应商与模型（对话 / 嵌入）接入，模型实例构建与缓存 |
| SKILL | `business/skill` + `harness/skill` | 技能文件树物化为可执行沙箱，注入技能索引与读取工具 |
| MCP | `business/mcp` + `harness/mcp` | 远程 / 本地 MCP 服务接入，工具转换为 spring-ai 工具回调 |
| 知识库 | `business/knowledge` + `harness/rag` | 知识库文档分片向量化入库，对话检索上下文注入 |
| 记忆 | `business/memory` + `harness/memory` | 短期会话消息、长期巩固式记忆、语义知识、程序技能四类记忆 |

#### 5.4.1、Agent

Agent 是云版的能力编排单元：一个 Agent = **模型（供应商 + 模型）+ 系统指令 + 知识库（多选）+ MCP（多选）+ SKILL（多选）+ 记忆开关**，元数据落 `xxl_ai_agent`；发布后生成 UUID 公开地址 `/#/chat/{uuid}`，访客免登录对话，管理端可回看该 Agent 的访客会话与消息。

搭建链路（一轮对话，由 `ChatStreamTool` 装配）：

```
                    ┌─────────────────────────────────────────────┐
                    │            对话请求（用户 / 访客）          │
                    └──────────────────────┬──────────────────────┘
                                           ▼
        ┌──────────────────────────────────────────────────────────────┐
        │  ChatStreamTool（对话生成 worker，harness）                  │
        │  ① 系统指令       Agent.systemPrompt                         │
        │  ② 短期记忆       SessionMsg（按会话装载历史消息）           │
        │  ③ 长期记忆       MemoryTool.loadMemory + mergePrompt        │
        │  ④ 工具装配       MCP / Skill / 终端·文件沙箱                │
        │  ⑤ 知识检索       RagTool.buildAdvisor（Milvus 语义检索）    │
        └──────────────────────────────┬───────────────────────────────┘
                                       ▼
                       ┌──────────────────────────────┐
                       │  LlmChatTool（流式生成）     │
                       └───────────────┬──────────────┘
                                       ▼
                       ┌──────────────────────────────┐
                       │  SessionMsg 回填 + 异步归档  │
                       └──────────────────────────────┘
```

- **对话编排 `LlmChatTool`**：按已装配的「系统指令 + 历史消息 + 当前提问 + 工具 + RAG Advisor」，经 `ChatClient` 流式对话，思考过程（`reasoningContent`）与回复内容经回调增量输出，并累计 Token 用量、响应步数与截断标记；
- **发布即隔离**：公开端以 Agent 的 `uuid` + 访客 `visitorId` 隔离会话，管理端按空间与权限查看；
- **组件装配**：模型见 5.4.2，SKILL 见 5.4.3，MCP 见 5.4.4，知识库见 5.4.5，记忆见 5.4.6，装配顺序见 5.5.4。

#### 5.4.2、供应商

供应商模块统一接入 OpenAI 兼容协议（Deepseek / 智谱GLM / Ollama / OpenCode 等），采用「供应商 + 模型」两级管理，支持连通测试与远程模型自动导入，并区分对话模型与嵌入模型；运行时由模型工厂按配置程序化构建模型实例：

- **模型工厂 `LlmModelFactory`**：按供应商配置程序化构建 OpenAI 兼容的 `OpenAiChatModel` / `OpenAiEmbeddingModel`（`spring.ai.model.*=none` 关闭自动装配），按「供应商 + 模型（+ 会话，仅当自定义 Header 含 `{session}` 占位时）」LRU 缓存，Header value 支持 `{session}` 占位；
- **配置变更**：供应商配置变更即主动失效模型缓存，避免缓存不一致导致模型调用异常。

#### 5.4.3、SKILL 技能

SKILL 以 `SKILL.md` + 文件树沉淀领域知识与脚本，运行时把 DB 中的技能文件树物化为可执行目录，供 Agent 读取与执行：

- **SKILL `SkillToolFactory` + `SkillSyncTool`**：将 DB 技能文件树按空间共享物化为 `{runtime.root}/space_{spaceId}/skills/skill_{skillId}/`（`.locks` 跨节点串行、守护线程按更新时间指纹同步），构建 `SkillsTool`；
- **SKILL 上传 `SkillServiceImpl#upload` + `SkillPathTool#skillUploadDir`**：Zip 先落 `{space}/tmp/skills/upload/{uuid}/`，通过 SnakeYAML 解析 `SKILL.md` frontmatter，识别一包多技能，校验非法文件与同名后事务写入 `xxl_ai_skill` / `xxl_ai_skill_file`，最后清理临时目录；
- **运行时 `RuntimeToolFactory`**：独立于技能元数据，按 Agent 的 `tool_types` 集合（文件与终端合并为 `fileTerminal`）装配文件与终端执行工具（仅保留 Read / Write / Edit / Bash），工作目录限定 `projects/agent_{agentId}/user_{visitorId}/`。

#### 5.4.4、MCP 工具

MCP 负责把外部工具接进会话，支持远程（Streamable HTTP）与本地（stdio）两种形态，工具在对话时自动装配给 Agent：

- **MCP `McpToolFactory`**：`McpClientTool` 基于官方 Java MCP SDK（stdio / Streamable HTTP），将 MCP 工具转换为 spring-ai `ToolCallback`；
- **联调样例**：仓库内附示例 MCP 服务 `xxl-ai-sample`（spring-ai `@McpTool`，Streamable HTTP），供「MCP管理」连通测试联调。

#### 5.4.5、知识库

知识库承担 Agent 的语义记忆：把文档转成可检索的分片向量，对话时按 Agent 绑定的知识库召回相关片段，自动注入本轮上下文。

- **文档接入**：支持 Markdown / Text / Word / PDF / PPT；上传后先落临时目录，解析为统一 Markdown，再分片入库，单文件失败不影响同批其它文档。
- **分片与向量化**：正文按段落优先切分，超长段落硬切并保留重叠；分片调用知识库配置的嵌入模型生成向量，写入对应向量集合。
- **向量存储**：抽象统一的 RAG 存储层，Redis 为缺省实现、Milvus 可选；每个知识库独立集合 / 索引，向量距离统一按余弦计算。
- **检索注入**：每轮对话前按问题生成查询向量，取各知识库 TopK 分片并合并排序，限制注入文本总量后作为上下文交给模型；单库失败降级跳过，不阻断对话。
- **配置与失效**：知识库在扩展中心维护文档与分片参数，Agent 多选绑定；嵌入模型或分片参数变化后旧分片失效，需要重新向量化。向量检测可单独验证召回效果。

#### 5.4.6、记忆：短期 / 长期 / 语义 / 程序

记忆决定 Agent 能否从「无状态函数」变为「有状态的长期协作者」。XXL-AI 的记忆体系可概括为：**短期记忆靠会话消息、长期记忆靠「巩固式」实体 + 异步归档、语义记忆靠知识库向量检索、程序记忆靠技能沙箱**，四者各归其位，统一由 harness 运行时层调度。设计遵循一条铁律——**记忆的生成与消费解耦**：对话时只「读」记忆、绝不阻塞生成去「写」记忆，写入交给后台定时器异步完成。

四类记忆的落点与职责：

| 记忆类型 | 落点 | 说明 |
|---|---|---|
| 短期 / 工作记忆 | `xxl_ai_session_message` + `xxl_ai_session_event` + `ChatStreamTool` | 按会话装载的历史消息；思考/工具/提示落事件，消息只存最终输出 |
| 情景记忆（画像 / 偏好） | `xxl_ai_memory` + `MemoryTool` + `MemoryArchiveTool` | 巩固式长期记忆，Agent × 访客 维度 |
| 语义记忆（共享知识） | knowledge 模块 + `RagTool` + 向量库| 知识库分片向量化与检索注入 |
| 程序记忆（技能） | skill 模块 + `SkillSyncTool` 物化 / `RuntimeToolFactory` 沙箱 | 可执行技能物化到终端 / 文件沙箱 |

整体链路（`business/harness` 运行时）：

```
                    ┌─────────────────────────────────────────────┐
                    │            对话请求（用户 / 访客）          │
                    └──────────────────────┬──────────────────────┘
                                           ▼
        ┌──────────────────────────────────────────────────────────────┐
        │  ChatStreamTool（对话生成 worker，harness）                  │
        │  ① 历史消息       SessionMsg（短期记忆，按会话装载）         │
        │  ② 系统指令       Agent.systemPrompt                         │
        │  ③ 长期记忆注入   MemoryTool.loadMemory + mergePrompt        │
        │  ④ 工具装配       MCP / Skill / 终端·文件沙箱                │
        │  ⑤ RAG Advisor    RagTool.buildAdvisor（知识库语义检索）     │
        └──────────────┬──────────────────────────────┬────────────────┘
                       ▼                              ▼
            ┌────────────────────┐   ┌─────────────────────────────────┐
            │   LLM 流式生成     │   │  Milvus 向量库（语义记忆）      │
            └──────────┬─────────┘   └─────────────────────────────────┘
                       ▼
            ┌────────────────────┐
            │  SessionMsg 落库   │   短期记忆持久化（reasoning+content）
            └──────────┬─────────┘
                       ▼
        ┌──────────────────────────────────────────────────────────────┐
        │  MemoryArchiveTool（异步归档，60s 心跳 + Redis 抢锁）        │
        │  新消息 > 水位线？→ MemoryTool.generate → upsert + 推进水位线│
        └────────────────────────┬─────────────────────────────────────┘
                                 ▼
                ┌──────────────────────────────────┐
                │  Memory 长期记忆（Agent×访客）   │
                │  画像 / 偏好 / 事实 / 目标 / 进展│
                └──────────────────────────────────┘
```

整条链路分三环：**对话侧（同步注入记忆并生成）→ 存储侧（消息落库）→ 归档侧（异步把消息蒸馏成长记忆）**。

**短期记忆（会话消息）**：每条消息记录角色、正文、思考过程与状态。

```
SessionMsg 实体（短期记忆）
  id         消息ID
  sessionId  对话ID
  role       角色：user-用户 / assistant-助手
  reasoning  思考过程（推理模型 reasoning_content）
  content    消息内容
  turnParts  执行过程片段（JSON：思考 / 工具 / 正文，按发生顺序）
  turnUsage  本轮 Token 用量（JSON）
  turnSteps  本轮模型响应次数
  status     状态：0-生成中 / 1-完成 / 2-失败 / 3-中断 / 4-截断
```

对话发起时，`ChatStreamTool` 按会话装载历史消息（角色序列 + 内容序列）作为短期记忆，与系统指令、长期记忆、工具、RAG 上下文一起拼成最终的生成输入。

**长期记忆（实体模型 + 运行时工具）**：以 **Agent × 访客** 为唯一维度，单字段 Markdown 维护记忆内容，并按固定维度分节。

```
Memory 实体（长期记忆，Agent × 访客 维度）
  id         记忆ID
  agentId    AgentID
  visitorId  访客标识
  content    记忆内容（Markdown，按维度分节，见下）
  lastMsgId  最后归档处理的消息ID（增量水位线）
  addTime    新增时间
  updateTime 更新时间

content 的固定维度（无内容的维度整节省略）：
  ## 用户画像      身份、称呼、职业、所在地等
  ## 偏好习惯      沟通偏好、回答风格、常用语言与工具等
  ## 关键事实      用户明确告知、需长期记住的事实性信息
  ## 目标与意图    核心诉求、长期目标与待办事项
  ## 近期进展      最近对话中已推进的事项、结论与下一步
```

之所以用「单字段 Markdown + 固定维度」而非拆成多表多字段，是因为记忆要直接拼进系统指令给模型看，Markdown 天然是模型的「母语」，且维度枚举约束了抽取的稳定性，可读可控。

运行时工具 `MemoryTool`（harness 层）承载三项底层能力，与业务解耦：

- `loadMemory(agentId, visitorId)`：按 Agent × 访客 读取已归档记忆；
- `mergePrompt(basePrompt, memory)`：把记忆追加到系统指令末尾（记忆为空则原样返回），并约定**「若与用户当前表述冲突，以当前表述为准」**——防止「记忆反噬」的关键护栏；
- `generate(agent, oldMemory, newMsgs, maxLen)`：以「历史记忆 + 最新对话」为输入，调模型按固定维度抽取、合并、去重、淘汰过时内容，并定长截断（默认 2000 字符）。

抽取提示词以固定维度 + 严格 Markdown 格式（标题独占一行、要点 `- ` 开头、不同维度空行）约束输出，`MemoryTool` 另做 Markdown 规范化，纠正模型偶发的「标题与内容压成一行」等问题，保证注入格式稳定。

**记忆归档（增量水位线 + 定时调度）**：记忆的「写」由 `MemoryArchiveTool`（harness 层）异步完成，是一条不打扰对话主流程的后台流水线。

```
调度节奏：CyclicThread 固定心跳（60s）
互斥竞争：Redis SETNX 抢锁（TTL = 心跳间隔，仅作互斥；抢不到直接跳过）
增量判断：遍历开启记忆的 Agent → 每个访客 → 比较 max_msg_id 与水位线 last_msg_id
抽取生成：取水位线之后的新消息 → MemoryTool.generate(历史记忆 + 新消息) → 定长记忆
落库推进：MemoryMapper.upsert（按 agent_id + visitor_id 唯一键）→ 推进 last_msg_id
```

其精髓在「增量水位线」：

```
水位线增量归档：
  SessionMsg:  ...  [id=100] [id=101] [id=102] [id=103] ...   （时间正序）
  上次归档水位线 last_msg_id = 101
                        └──────────┬──────────┘
                           本次归档：读取 id > 101 的新消息
                           generate(历史记忆 + 新消息) → upsert
                           推进水位线 last_msg_id = 103
```

`last_msg_id` 记的是「已处理到哪」，每次归档只增量处理新增消息，而非重扫全量历史；`upsert`（按 `agent_id + visitor_id` 唯一键）保证同一用户只有一份最新记忆，天然幂等。归档锁以 `SETNX` + `TTL` 实现，仅作互斥，处理完立即释放，集群下同一时刻只有一个节点归档。

**降级与容错**：`ChatStreamTool.injectMemory` 仅当 `agent.memoryStatus==1` 时注入，注入失败（如查询异常）则降级为原始系统指令；单库 RAG 装配失败（如向量库不可达）时跳过该库继续对话，并把降级提示写入思考流。与长期记忆「注入失败则降级」是同一套「**记忆永不阻塞主流程**」的容错哲学。

**管理入口**：记忆元数据 CRUD 属业务层，落 `business/memory`（`xxl_ai_memory` 表），提供 `pageList / update / delete`（权限 `memory:default`），支持人工查看、修改、删除记忆，用于纠偏模型抽取可能产生的幻觉污染。

**落地小结**：把 XXL-AI 的记忆体系对回记忆范式坐标系，它是一个**以「巩固式」为主、知识 RAG 为辅的混合架构**——

| 记忆类型 | XXL-AI 落点 | 对应范式 |
|---|---|---|
| 短期 / 工作记忆 | SessionMsg（含 reasoning、状态机） | 上下文内 |
| 语义记忆（知识） | knowledge 模块 + `RagTool` + 向量库 | 外部检索 |
| 情景记忆（画像 / 偏好） | `Memory` 实体 + `MemoryTool` + `MemoryArchiveTool` | 巩固式 |
| 程序记忆（技能） | skill 模块 + `SkillSyncTool` 物化 / `RuntimeToolFactory` 沙箱 | 可执行 |

巩固式记忆并非没有代价，工程取舍在于：**抽取延迟**（归档需额外调模型，故异步定时而非对话内同步）、**幻觉污染**（固定维度 + 定长截断 + Markdown 规范化约束，管理端可人工干预）、**定长截断丢信息**（2000 字符上限使「近期进展」不断覆盖旧的，本质是滚动窗口式遗忘，属有意取舍）、**一致性**（注入时约定「冲突以当前表述为准」）。

### 5.5、重点设计

#### 5.5.1、流式对话（SSE）方案

`/chat/**` 公开对话用 SSE 流式交互。为支持多节点集群与断线续传，生成与下发解耦：**请求节点只做「校验落库 + 转发」，LLM 生成由 worker 消费 Redis Stream 异步执行**，任一节点可服务任一连接，无需粘性会话。

关键约定：**助手占位主键 `msgId` 同时作为结果流标识**（结果流 key `xxl:ai:chat:result:{msgId}`），一轮对话 = 一条助手消息 = 一条结果流。

整体链路：

```
POST /chat/send
  └─ 请求节点：校验会话 → 落库用户消息 + 助手占位 → XADD 任务 → XREAD 结果流转发 SSE
                                    │
                     Redis Stream 任务队列（消费组）
                                    ▼
                worker（任意节点，可独立扩容）：执行 LLM → 增量 XADD 结果流
                                    │
       任意节点 XREAD 结果流 → SSE（事件带 id）→ 客户端；断线走 /chat/resume 从 lastEventId 续传
```

组件划分：

| 层 | 组件（目录） | 职责 |
|---|---|---|
| 接入 | `ChatController`（business/chat/controller） | `/chat/**` 路由：元数据与 `send`/`resume` 均走 `ChatService` |
| 应用 | `ChatService`（business/chat/service） | 会话元数据 CRUD + 会话校验（单一校验源）+ 流式发送/续传编排（落库一轮 → 投递任务 → 打开 SSE 连接） |
| 生成器 | `ChatStreamTool`（harness/loop） | 对话生成 worker（`SmartLifecycle`）：任务队列 + 生成消费 + 结果流 + SSE 转发 + 生成编排（装配上下文/工具/RAG → `LlmChatTool` → 回填 status=1/2/3/4、`turn_parts/turn_usage/turn_steps`） |
| 生成引擎 | `LlmChatTool`（harness/model） | 按已装配的上下文/工具/RAG 执行一次流式对话，增量经回调输出（与传输层解耦） |

发送流转：

```
前端 sendStream → ChatController.send → ChatService.send
  ├─ 校验 + 落用户消息(completed) + 助手占位(running) + 会话 running → chatStreamTool.submit(任务)
  └─ chatStreamTool.open(msgId)：XREAD 结果流 → SSE
worker（消费组）：XREADGROUP 任务 → ChatStreamTool.handleTask（校验 / 装配历史与工具 / 调 LlmChatTool）
  ├─ 增量经回调 → appendResult(msgId, thinking/message/tool)；模型步骤/工具落 session_event
  └─ 回填消息终态 + 事件终态 + 会话状态/指标（SessionTool）；写 session/done/error + ack
```

续传流转：

```
前端发现助手消息 status=running（刷新/断线）→ resumeStream(msgId, lastEventId)
  └─ ChatService.resume → chatStreamTool.open → 从 lastEventId 之后 XREAD 重放，不重新生成
```

SSE 事件协议（`ChatStreamTool` 的 `EVENT_*` 常量）：

| 事件 | 数据 | 说明 |
|---|---|---|
| `stream` | `msgId` | 连接建立即下发，客户端据此断线续传 |
| `thinking` | 思考过程增量 | 推理模型 `reasoning_content` |
| `message` | 回复内容增量 | Markdown 文本增量 |
| `tool` | 工具调用 JSON | 开始带 `label/args`，结束带 `result/details/durationMs`，状态 `running/success/error` |
| `session` | `{sessionId,status}` | 会话运行态快照（连接建立与终态各下发一次） |
| `ping` | `ping` | 空闲心跳保活 |
| `done` | 空 | 生成结束（终态） |
| `error` | 错误提示 | 生成失败（终态） |

除 `stream` / `ping` 外的事件均带结果流条目 id（SSE `id:`），客户端以最后一个 id 作为 `lastEventId`。

接口与续传：

- `POST /chat/send`（body：`uuid / visitorId / sessionId / content`）：落库用户消息 + 助手占位后投递任务并转发；
- `POST /chat/resume?msgId&lastEventId`：从结果流 `lastEventId` 之后继续转发，不重新生成；
- `xxl_ai_session_message.status`（`running/success/error/aborted/truncated`）：发送即落助手占位；刷新后前端发现 `status=running` 即按 msgId 自动续传，生成结果不丢失。会话状态 `xxl_ai_session.status` 实时落库（`idle/running/completed/failed/aborted`）。
- `POST /chat/session/msgDelete?sessionId`：删除消息；用户提问连带删除其后的助手回复。

集群与可靠性：

- **无状态转发**：结果流存于 Redis，任意节点可转发，节点重启/扩缩容不影响在途生成；
- **至少一次消费**：消费组竞争消费；worker 宕机后超时未确认任务由其他节点认领（认领阈值 > 单次生成最长耗时，避免误抢在途任务）；
- **连接容错**：转发线程池满时回退「服务繁忙」；Redis 读取连续失败达阈值才中断，客户端可再续传；
- **保留窗口**：结果流按 TTL（默认 600s，追加时续期）保留，即断线/刷新的续传时间窗；
- **生成不受连接影响**：客户端断开后 worker 仍完成生成并落库；
- **过程快照**：工具结束立即回写 `content/reasoning/turn_parts`，文本流式按 3s 节流回写，异常退出可恢复已执行过程；
- **状态兜底**：生成中消息超过 30 分钟再次打开/续传时结算为失败；`/chat/stop` 在本节点无运行上下文时把残留生成中消息结算为中断；
- **状态收敛**：以助手消息 `status` 为唯一数据源（`SessionMsgStatusEnum`），前端 `pending / generating / busy` 全部派生；会话列表 `status`（`SessionStatusEnum`：`idle / running`）同样由消息状态子查询派生、不落库；流结束（done/error/timeout/stopped）统一回读数据库收敛，不维护并行的发送/运行标记。

相关配置（`application.properties`）：

```
xxl-ai.chat.stream.timeout=180000   # 单 SSE 连接最长时长(ms)，不限制后端生成
xxl-ai.chat.stream.ttl=600          # 结果流保留时长(s)
xxl-ai.chat.worker.count=4          # 单节点生成 worker 并发数
xxl-ai.chat.sse.max=64              # 单节点 SSE 转发最大并发连接数
xxl-ai.chat.history.limit=50        # 附加给模型的最近历史消息条数上限
```

内部实现：XREAD 阻塞窗口 `5000ms`、单次批量 `50` 条；SSE 线程池核心数 `sse.max / 8`、队列容量 `0`（`SynchronousQueue`，确保并发扩到 `max` 且不排队长连接）；宕机认领阈值 = 生成超时阈值（30min）+ 60s，避免误抢在途长任务。

#### 5.5.2、安全登录验证

项目进行安全的登录验证防护设计，基于 XXL-SSO 登录认证体系（依赖 `com.xuxueli:xxl-sso-core`），支持集群部署与 SSO 单点登录集成。针对需要登录验证的接口，统一使用 XXL-SSO 提供的 `@XxlSso` 注解进行鉴权（登录态校验通过后自动注入登录用户）：

```
// 1、业务接口统一加 @XxlSso，鉴权通过后自动注入登录态
@XxlSso
@RequestMapping("/system/message/pageList")
public Response<PageModel<MessageDTO>> pageList(...) { ... }
```

登录态说明：
- 登录后登录态（token）存于 Redis（`xxl_sso_user:` keyprefix），支持集群部署共享；
- 未登录访问受保护接口时，XXL-SSO 拦截并返回统一登录失效提示；
- 需要强权限校验（RBAC 按钮级）的接口，配合业务权限标识二次校验（前端 `v-hasPermi`）；

#### 5.5.3、业务数据模型与空间隔离

数据库 `xxl_ai`，统一约定：表名前缀 `xxl_ai_`、字段下划线命名、`id` 主键自增、`add_time` / `update_time` 公共字段、状态字段 `TINYINT`（0-正常 / 1-停用）、全表 `utf8mb4`、唯一索引 `i_` 前缀、所有字段带 `COMMENT`；初始脚本 `doc/db/tables_xxl_ai.sql`（建库 + 全量表 + 种子数据，`SET NAMES utf8mb4`）。

表按域分组：

| 域 | 表 | 说明 |
|---|---|---|
| 平台 | `xxl_ai_user`、`xxl_ai_config`、`xxl_ai_log` | 用户、系统配置、审计日志 |
| 空间 | `xxl_ai_space`、`xxl_ai_user_space` | 业务空间、用户-空间授权 |
| 供应商 | `xxl_ai_supplier`、`xxl_ai_supplier_model` | 供应商、模型（对话 / 嵌入） |
| 知识库 | `xxl_ai_knowledge_base`、`xxl_ai_knowledge_doc` | 知识库、文档（向量化状态） |
| MCP | `xxl_ai_mcp` | MCP 服务配置 |
| SKILL | `xxl_ai_skill`、`xxl_ai_skill_file` | 技能、技能文件树 |
| Agent | `xxl_ai_agent`、`xxl_ai_session`、`xxl_ai_session_message`、`xxl_ai_session_event`、`xxl_ai_memory` | Agent、会话、消息、事件、长期记忆 |

**空间隔离**：除平台表外，业务表均带 `space_id`；管理端当前空间由请求头 `xxl-space-id` 传入，后端按空间过滤；管理员可见全部空间，普通用户按 `xxl_ai_user_space` 授权。公开对话端以 Agent 的 `uuid` + 访客 `visitorId` 隔离会话。所有关联均为应用层维护（无数据库外键）。

#### 5.5.4、运行时与工具装配

一轮对话的运行时装配由 `ChatStreamTool` 完成，顺序固定为「**系统指令 → 短期记忆 → 长期记忆 → 工具 → 知识**」，任一环节失败按降级策略跳过，不阻塞生成（见 5.4.6）：

- **上下文装配**：`Agent.systemPrompt` 为基座，`MemoryTool.mergePrompt` 追加长期记忆（仅记忆开启时），`SessionMsg` 装载最近历史（`chat.history.limit`，默认 50 条），`RagTool.buildRagAdvisor` 注入知识检索上下文；
- **工具装配顺序**：`buildTools` 依次装配 MCP 工具 + Skill 工具 + 执行工具，统一以 `Object` 列表随请求传入，spring-ai 自动解析注册；
- **传输衔接**：装配与生成在 worker 内完成，增量结果写 Redis Stream，由接入节点转发 SSE（见 5.5.1），工具与模型实例均按配置缓存、配置变更即重建。

#### 5.5.5、权限设计

**权限模型**：平台菜单 / 按钮由枚举 `XxlRoleEnum#buildRoleResources` 按角色定义（已下线资源 / 角色关联表），角色 `admin` / `user`；新增页面在对应角色分支追加即可、无需改路由与数据库，浏览器按钮权限用 `v-hasPermi`。

**空间授权**：`xxl_ai_user_space` 维护用户-空间授权关系，管理员可见全部空间，普通用户仅见已授权空间；请求头 `xxl-space-id` 决定当前空间，后端统一按空间过滤数据（见 5.5.3）。

**公开端隔离**：公开对话地址以 Agent `uuid` 标识，访客凭 `visitorId` 区分会话，不进入管理端权限体系；管理端查看访客会话时仍受空间与菜单权限约束。

#### 5.5.6、运行时目录设计

云版运行时文件统一落 `xxl-ai.runtime.root`，按「空间 → Agent → 访客」逐级隔离；关系数据、缓存与向量数据分别见 5.5.1 / 5.5.3。

##### 1、目录树

```text
{xxl-ai.runtime.root}/
└── space_{spaceId}/                                  # 业务空间隔离
    ├── skills/                                       # SKILL 共享物化目录
    │   ├── .locks/skill_{skillId}.lock               # 物化锁，避免并发重复同步
    │   └── skill_{skillId}/
    │       ├── .fingerprint                          # 版本指纹，变更即重新物化
    │       └── SKILL.md ...
    ├── projects/
    │   └── agent_{agentId}/user_{visitorId}/         # Agent × 访客工作区
    └── tmp/
        └── skills/
            ├── {skillId}/                            # SKILL 下载 / 解压缓存
            └── upload/                               # SKILL Zip 上传临时目录
```

##### 2、目录职责

| 目录 | 用途 | 生命周期 |
|---|---|---|
| `skills/skill_{skillId}` | 技能文件树，供技能工具与文件工具读取，同空间共享 | 按 `.fingerprint` 校验版本并同步；技能变更 / 停用 / 删除时清理 |
| `projects/agent_{agentId}/user_{visitorId}` | 文件与终端工具的唯一工作区 | 删除 Agent 时整体清理 |
| `tmp/skills` | 技能下载、解压与上传临时文件 | 解析完成即清理，不参与备份 |

##### 3、隔离与清理

- `space_{spaceId}` 隔离业务空间，技能、工作区、临时文件均不跨空间。
- `visitorId` 仅保留字母、数字、中划线、下划线、点，最长 64，空值归为 `anonymous`，避免路径穿越。
- `skills` 由 `SkillSyncTool` 按指纹守护同步；`projects` 由 `RuntimeToolFactory#evictAgent` 在 Agent 删除时回收。
- 运行时目录不进入数据库备份；`tmp` 可随时清理，`projects` 是否保留按业务备份策略决定。

##### 4、配置

```properties
xxl-ai.runtime.root=/data/applogs/xxl-ai/runtime/
```

目录需挂载持久卷，避免容器重建丢失 Agent 工作区；SKILL 与 `tmp` 可按需重建。

## 六、总体设计（本地版）

### 6.1、架构设计

#### 6.1.1、架构图：三进程架构

```
┌────────────────────────────────────────────────────────────┐
│ Renderer（Vue3 + Element Plus，无 Node 直连）               │
│  会话列表 · 对话流 · Composer · 设置 · 工具面板              │
└───────────────▲────────────────────────────────────────────┘
                │ contextBridge（preload 暴露 window.desk.*）
┌───────────────┴────────────────────────────────────────────┐
│ Main（Electron 主进程，Node / CJS）                          │
│  窗口/生命周期 · IPC 网关 · SQLite(Drizzle) 持久化           │
│  Agent 运行时管理 · 越界审批编排 · 文件/终端/浏览器服务     │
└───────────────┬────────────────────────────────────────────┘
                │ utilityProcess + parentPort 结构化消息
┌───────────────▼────────────────────────────────────────────┐
│ Agent 运行时进程（utilityProcess，Node / CJS）              │
│  Pi Runtime（pi-agent-core + pi-ai）                         │
│  多供应商 LLM · Agent 循环 · 工具调用 · 文件沙箱 · 事件流     │
└────────────────────────────────────────────────────────────┘
```

- **安全**：`contextIsolation: true`、`nodeIntegration: false`；渲染层仅经 preload 白名单 IPC 访问能力；
- **运行时隔离**：Pi 运行时独立运行在 `utilityProcess`，主进程只做 IPC 网关与审批编排，LLM 流式与工具重活不占用主进程事件循环；
- **越界审批**：运行时进程内的文件沙箱无法弹窗，经 `parentPort` 发 `interaction-request` 给主进程，由主进程转渲染层在输入框位置内联展示审批后回传结果。

#### 6.1.2、设计思路

本地版以「**本地优先、进程隔离、能力收敛**」为核心设计思路：

- **本地优先**：单机单用户、数据仅落本机 SQLite 单文件，零服务依赖、离线可用；项目直接绑定本机磁盘目录，Agent 在项目目录内读写文件、执行命令；
- **进程隔离**：渲染进程无 Node 能力、运行时进程无 Electron 能力，敏感能力（密钥、审批编排）留在主进程，越界操作转人工审批；
- **网关薄化**：主进程 `ipc.ts` 只做注册与兜底，业务编排下沉 `modules/{domain}/main/*`；
- **能力收敛**：Agent 把「系统指令 + 知识库 + SKILL + MCP + 内置工具」编排为会话能力；MCP、SKILL、内置工具统一归一为 Pi 的 `AgentTool` 装配进同一会话 Agent，共用模式过滤、沙箱与审批、提示注入机制；知识库检索由主进程预执行并按轮注入提问上下文（见 6.4）；
- **权限即边界**：仅可查看不装配写 / 命令工具，工作区内修改限定项目与系统临时目录，完全权限全局读写；从工具装配与路径闸门两层限制副作用，而非依赖提示词约束。

#### 6.1.3、技术选型

| 维度 | 方案 |
|---|---|
| 桌面框架 | Electron 45 + electron-vite 6 |
| 前端 | Vue 3 + TypeScript + Element Plus |
| Agent 运行时 | **Pi**（`@earendil-works/pi-ai` + `pi-agent-core`），独立 `utilityProcess` |
| 本地存储 | better-sqlite3 + Drizzle ORM（SQLite 单文件） |
| 内容渲染 | markdown-it + DOMPurify + highlight.js |
| 终端 | node-pty + xterm |
| 打包分发 | electron-builder（mac / win / linux） |

### 6.2、Monorepo 仓库

本地版（Desk）与云版同处一个 Monorepo 仓库，位于 `xxl-ai-desk/` 目录，是独立的 npm 工程（不参与根 `pom.xml` 的 Maven 聚合），与云版零依赖、独立构建发布；仓库级依赖版本与开发规范统一沿用根目录约定（`AGENTS.md`）。

#### 6.2.1、Desk 模块目录

```
xxl-ai-desk/
├── electron.vite.config.ts        # 三进程构建配置（主进程双入口：index + harness/worker/entry）
├── electron-builder.yml           # 打包配置
└── src/
    ├── modules/                   # 全部模块：固定两级「分组 → 领域」，分组自身只承载壳
    │   ├── common/                # 跨域公共：被 ≥2 个领域复用且无业务规则
    │   │   ├── shared/            # 跨进程纯 TS：contracts/(pagination·quickAction)、fileTypes、model、permission、providerUrl、runtimeLog、appInfo、i18n
    │   │   ├── main/              # 主进程基础设施：db(getDb) / config/paths / utils / ipc
    │   │   └── renderer/          # 渲染公共：api(window.desk) / components / composables / config / styles / types / utils
    │   ├── platform/              # shared · main · preload · renderer · i18n（外壳 / 更新 / 运行时 / 文件协议）
    │   ├── chat/                  # shared · main · preload · renderer · i18n
    │   ├── harness/               # shared · main · worker（会话 Loop / 工具 / MCP / SKILL / 记忆 / 知识库检索编排）
    │   ├── schedule/              # shared · main · preload · renderer · i18n（定时任务）
    │   ├── plugin/                # 扩展中心分组
    │   │   ├── plugin/            # 分组主体（壳）：renderer · i18n
    │   │   ├── agent/             # shared · main · preload · renderer · i18n（Agent 配置）
    │   │   ├── mcp/               # shared · main · preload · worker · renderer
    │   │   ├── skill/             # shared · main · preload · renderer
    │   │   ├── project/           # shared · main · preload · renderer · i18n（项目）
    │   │   ├── memory/            # shared · main · preload · renderer · i18n（长期记忆）
    │   │   ├── knowledge/         # shared · main · preload · renderer · i18n（知识库 / 文档 / 向量检索）
    │   │   └── tool/              # renderer（内置工具能力目录）
    │   ├── appCenter/             # 应用中心分组
    │   │   ├── appCenter/         # 分组主体（应用配置管理）：shared · main · preload · renderer · i18n
    │   │   └── apps/note/         # 内置笔记应用
    │   ├── toolPanel/             # 工具面板分组
    │   │   ├── toolPanel/         # 分组主体（壳：Tab / 宽度 / 宿主）：renderer · i18n
    │   │   ├── file/              # shared · main · preload · renderer
    │   │   ├── git/               # shared · main · preload · renderer · i18n
    │   │   ├── terminal/          # shared · main · preload · renderer
    │   │   ├── browser/           # shared · main · preload · renderer · i18n
    │   │   └── observation/       # shared · main · preload · renderer
    │   └── settings/              # 设置分组
    │       ├── settings/          # 分组主体（常规系统设置）：shared · main · preload · renderer · i18n
    │       └── provider/          # shared · main · preload · renderer（模型供应商）
    ├── main/                      # 主进程入口壳：index.ts · ipc.ts(聚合) · db.ts(聚合) · i18n.ts(聚合)
    ├── preload/                   # 预加载入口壳：index.ts(聚合) · deskApi.ts(类型聚合) · index.d.ts
    └── renderer/src/              # 渲染进程（Vue3，别名 @renderer）
        ├── main.ts · App.vue · env.d.ts
        └── shell/                 # 应用外壳
            ├── layout/            # Navbar / Sidebar / AppMain / PanelResizer
            ├── router/index.ts    # 路由组合根：直接装配各模块 pages
            ├── config/nav.ts      # 板块 / 子菜单 / 入口路径唯一定义
            ├── composables/       # useAppBootstrap / useSessionLifecycle / useQuickAction
            ├── stores/layout.ts
            ├── appSettings.ts     # 应用设置面板注册表装配
            └── i18n/index.ts      # 渲染层词条组合根
```

模块内部统一按进程拆分：`shared/`（DTO / IPC / Api）、`main/`（service / runtime / discover / schema / ddl / ipc）、`preload/`（DeskApi 片段）、`worker/`（Agent 工具与运行时）、`renderer/`（pages / components / composables / store）、`i18n/`（领域词条）。

#### 6.2.2、代码原则

目录规范要点：
**进程即目录**（`modules/**/main` 可用 Electron，`modules/**/worker` 禁用 Electron 与 DB）；
**网关薄化**（业务编排在 `modules/{module}/main/*`，入口只装配）；
**契约按域**（`modules/{module}/shared/{contracts,ipc,api}.ts`）；
**模块自包含**（领域页面、组件、store、文案都在模块内）；
**公共下沉**（跨域且无业务规则的代码才进 `modules/common`）；
**分组只承载壳**（分组主体放同名子目录，业务实现下沉子域）；
**别名优先**（`@modules/*` / `@renderer/*` / `@main/*` / `@preload/*`，禁止 3 层以上 `../`）。

边界约定：`modules/common` 不得反向依赖业务模块；渲染层不得引用 `@main` / `@preload` / `@modules/common/main` / `@modules/common/worker`；跨模块只能引用 `shared` / `main` / `preload` / `renderer` / `worker` / `i18n` 公共入口，禁止内部文件；`src/main`、`src/preload`、`renderer/src/shell` 的 router 与 i18n 是唯一允许同时装配多个模块的组合根。

### 6.3、开发扩展

#### 6.3.1、AI + Skill 辅助开发

仓库在 `.agents/skills/` 同时内置本地版开发 SKILL（`xxl-ai-desk/SKILL.md`），与云版 SKILL 互相独立、按运行模式加载：

```
.agents/skills/
├── xxl-ai/SKILL.md             # 云版：xxl-ai-api + xxl-ai-ui
└── xxl-ai-desk/SKILL.md        # 本地版：xxl-ai-desk（Electron + Vue3 + Pi）
```

本地版 SKILL 覆盖：`common` / `modules` 分层与依赖方向、三进程架构与组合根、跨进程契约与 IPC 约定、`shared` / `main` / `preload` / `worker` / `renderer` / `i18n` 落位模板、Agent 配置与会话绑定、界面外壳、Agent 运行时装配与校验清单；AI 编程助手按「契约 → 主进程 → 运行时 → 渲染层 → 校验」流程直生代码并落位，保证改造符合「进程即目录、网关薄化、契约按域、模块自包含」等原则。

#### 6.3.2、安装与分发

打包产物由 electron-builder 生成（mac：`dmg` + `zip`；win：`nsis`；linux：`AppImage` + `deb`），输出目录 `xxl-ai-desk/release/{version}/`。

**MacOS 安装说明**：macOS 提示「文件损坏」并非实际损坏，而是安装软件未签名（没有开发者账号）。将安装软件拖入 /Applications 后，终端执行如下命令即可。

```
sudo xattr -rd com.apple.quarantine /Applications/XXL-AI-Desk.app
```

去除后正常打开；若首次仍被拦截，进入「系统设置 → 隐私与安全性 → 仍要打开」放行一次即可。

### 6.4、Harness 设计

Harness 是本地版 Agent 运行时，独立运行在 `utilityProcess` 中。它向上为 Chat / Schedule 提供统一运行入口，向下经只读契约与能力适配器访问数据与工具；Agent 的运行逻辑全部收敛于此，业务模块只负责数据、配置与渲染。

#### 6.4.1、Harness 核心

**职责边界**

| 属于 Harness | 不属于 Harness |
|---|---|
| 会话轮次、状态机、终止与释放 | 会话 / 消息表 CRUD、级联删除 |
| 上下文模型、系统提示、历史裁剪 | Agent / MCP / SKILL / 供应商配置管理 |
| 模型构建、调用、超时与 trace | 项目与文件监听、WebView 控制 |
| 内置工具注册、执行、沙箱、审批 | 终端、工具面板、页面渲染 |
| MCP / SKILL 装配、记忆与压缩 | 定时任务规则、并发策略、运行日志 |
| 知识库检索编排与提问上下文注入 | 知识库 / 文档 CRUD、文件解析、向量化与检索实现 |

**总体架构**

```
┌────────────────────────────── 接入层 ──────────────────────────────┐
│ Renderer        Chat 页面 / 会话状态 / 交互面板 / 工具面板          │
│ Main            Chat / Schedule（会话数据 / 任务触发 / 运行日志）    │
└───────────────────────────────┬────────────────────────────────────┘
                                │ runTurn / HostEvent
┌───────────────────────────────▼────────────────────────────────────┐
│ 编排层 · Harness Main                                               │
│ Loop/turn      Content        Model/target   Memory   Mcp   Skill   │
│ Runtime/host   Runtime/interaction   Session/status                 │
└───────────────────────────────┬────────────────────────────────────┘
                                │ RunAgentInput / utilityProcess
┌───────────────────────────────▼────────────────────────────────────┐
│ 执行层 · Harness Worker                                             │
│ Loop            Session/runtime     Tool/registry & implementations │
│ Runtime/sandbox & hitl              Model/build & invoke            │
│ Memory/generate Mcp/convert         Skill/read_skill                │
│ Content/token   Session Summary                                     │
└───────────────────────────────┬────────────────────────────────────┘
                                │ 只读契约 / 能力适配器
┌───────────────────────────────▼────────────────────────────────────┐
│ 支撑层                                                              │
│ chat · agent · project · provider · settings · observation          │
│ file · browser · skill · mcp · knowledge · terminal                 │
└─────────────────────────────────────────────────────────────────────┘
```

主进程经 `HarnessDataSource / HarnessSessionStore / HarnessEventSink` 访问支撑层；Worker 只经协议与主进程通信，不直接访问数据库。

**九组件**

| 组件 | 职责 | 边界 |
|---|---|---|
| Loop | 轮次编排、prompt、续写、重试、停止、终止 | 不构建模型、不装配工具、不拼提示词 |
| Content | 上下文模型、系统提示、历史裁剪、token 分项、消息序列化 | 不访问数据库、不调用模型 |
| Session | Agent 缓存与指纹、状态机、会话压缩 | 不持有会话 SQL |
| Tool | 内置工具注册与执行、权限过滤、工具指南、沙箱、HITL | 不管理 Agent 配置、不实现 MCP 协议 |
| Runtime | 进程托管、请求关联、事件合批、交互传输、退出清理 | 不决定何时运行、如何重试、如何落库 |
| Model | Models 构建、目标解析、流式 / 一次性调用、trace、超时 | 不做重试策略与提示词内容 |
| Memory | 记忆生成触发、压缩调用、记忆段落渲染 | 不持有项目 / 记忆 SQL |
| Mcp | MCP 工具转换、装配、预算内等待、迟到追加、测试 / 列举 | 不实现 MCP 协议 |
| Skill | SKILL 过滤装配、索引注入、`read_skill` | 不负责技能安装与发现 |

> 知识库检索不新增组件：Loop 在用户提问落库后、运行时下发前，经 `HarnessDataSource.retrieveKnowledge(baseIds, query)` 预执行检索，自身只负责上下文格式化与 `rag` 工具事件写入；知识库、文档、分片、嵌入与检索算法全部属于 `plugin/knowledge`。

**运行与状态**

1. `runTurn` 读取会话、项目、Agent、供应商、记忆、摘要、SKILL、MCP、知识库与设置。
2. Content 生成系统提示与历史，Session 计算 `runtimeFingerprint`。
3. Session 落用户提问，发 `turn-start`，状态切到 `running`。
4. Agent 绑定知识库时先检索：命中写 `rag` 工具事件与降级提示，格式化后的片段作为首轮提问上下文（不进入系统提示词与装配指纹）。
5. Runtime 下发 `RunAgentInput`；Worker 按指纹创建或复用 Agent。
6. Tool / Mcp / Skill 装配，Model 构建模型，Loop 执行 prompt 与重试。
7. 事件回传并落库；结算最终消息与状态，异步触发会话压缩与记忆生成。

状态机：

```
idle → running → completed
              ├→ failed
              ├→ aborted
              └→ waiting-confirm → running
```

交互入队进入 `waiting-confirm`，全部结算后恢复 `running`；应用启动把遗留的 `running / waiting-confirm` 结算为 `failed`。事件分为增量（`delta / thinking`）、工具（`tool_start / tool_end`）、用量（`usage`）、快照（`checkpoint`）、控制（`turn-start / status / done / error / aborted`）与交互（`interaction-request / interaction-cancel`）。

**依赖与生命周期**

| 端口 | 作用 |
|---|---|
| `HarnessDataSource` | 读取会话、Agent、项目、供应商、设置、记忆、SKILL、MCP、运行时路径；按 Agent 绑定知识库检索 |
| `HarnessSessionStore` | 写入轮次、状态、上下文分项、摘要、记忆；读取历史 |
| `HarnessEventSink` | 下发流式 / 状态事件、交互请求与取消 |

- `abortTurn`：先登记终止标记，再中止当前运行；Agent 尚未创建完成时也不会丢失。
- `evictAgent`：运行中只登记延迟释放，本轮结束后清理，避免取消正在等待的审批。
- `onSessionRuntimeDiscard`：会话删除 / 清空消息时统一完成「丢弃结果 → 中止 → 释放缓存 → 清越界白名单」。
- Worker 异常退出：未结算的运行统一失败，未完成的 MCP / 记忆 / 摘要请求统一拒绝；单工具 / 单服务失败只跳过自身。

**扩展原则**

新增内置工具只改 Tool 注册表与 Agent 开关；新增 MCP / SKILL / 记忆策略只改对应组件与数据域；新增跨进程字段需同步协议、Runtime、Session 与渲染层；新增数据依赖优先走 `HarnessDataSource`，禁止在 Harness 内直接访问业务表。

#### 6.4.2、扩展中心

扩展中心统一管理 Agent、MCP、SKILL、知识库、内置工具与长期记忆，只做配置管理，不直接调用运行时；保存后由 Harness 下一轮按装配指纹生效。

| 类型 | 作用 | 运行形态 |
|---|---|---|
| Agent | 指令 + 知识库 / SKILL / MCP 引用 + 工具开关 | 配置实体，由 Harness 消费 |
| MCP | 外部工具（远程 HTTP / 本地 stdio） | 协议连接 + 工具转换 |
| SKILL | 流程知识（目录 + `SKILL.md`） | 索引常驻 + 正文按需读取 |
| 知识库 | 文档托管、解析、分片向量化与语义检索 | 本地 SQLite 分块 + 主进程预检索 |
| 内置工具 | 文件 / 命令 / 浏览器 / 人机交互 / 通用 | 本地 `AgentTool` |
| 长期记忆 | 按项目沉淀跨会话的画像 / 偏好 / 事实 / 目标 / 进展 | 存于 `desk_memory`，每轮注入 |

##### 6.4.2.1、Agent

Agent 是**能力编排实体**，不是执行器：它把指令、知识库、SKILL、MCP 与内置工具开关组合成一套可复用能力，真正的运行由 Harness 完成。

- **配置模型**：`desk_agent` 保存名称、描述、头像、系统指令、知识库 / SKILL / MCP 引用与四类内置工具开关（`fs / shell / browser / interaction`）；默认内置 Agent 随应用播种。
- **会话绑定**：新建会话必须同时选择项目与 Agent；`desk_session.agent_id` 创建后不可修改，运行时只读取该 Agent 的指令与能力引用，禁止把配置复制进会话。
- **生效方式**：保存 Agent 只落数据，下一轮由 `runtimeFingerprint` 自动重建会话 Agent，已发生消息不受影响。
- **删除约束**：默认内置 Agent 禁删；仍被会话引用的 Agent 禁删，并提示关联会话数。
- **管理视图**：Agent 列表展示能力引用与关联会话数，编辑抽屉只改配置，不直接触发运行时重建。

##### 6.4.2.2、MCP 工具

MCP 负责把外部工具接进会话：远程服务走 Streamable HTTP，本地服务以 stdio 子进程拉起。客户端只依赖 Pi 官方 `@earendil-works/pi-mcp`，不自行实现协议。

| 层 | 职责 | 明确不做 |
|---|---|---|
| 配置层 | 读写 `desk_mcp`、校验归一、密钥加解密、健康状态回写 | 不引入 MCP 客户端 |
| 编排层 | 连通测试、工具列举的业务编排 | 不存配置、不实现协议 |
| 运行时层 | 连接、列举、调用、命名归一与 `AgentTool` 包装 | 不感知数据库与业务配置 |

- **连接缓存**：按配置指纹缓存连接；配置变化即重建并关闭旧连接，stdio 子进程随之退出。
- **超时**：对话装配期 stdio 300s、HTTP 30s；显式测试 30s、列举 30s、调用 60s；连接失败进入 5 分钟冷却。
- **失败隔离**：单服务失败只跳过自身；单个服务工具数量上限 1000，超出截断。
- **工具转换**：命名统一为 `mcp_{服务}_{工具}`；`inputSchema` 经 `Type.Unsafe` 直接作为参数；执行统一 `sequential`；结果转为文本 / 图片；错误统一包装为工具错误。
- **权限**：工作区 / 完全权限全量注册；只读模式只注册服务端声明 `readOnlyHint` 的工具。

##### 6.4.2.3、SKILL 技能

SKILL 是「文件即插件」的流程知识包：一个目录 + 一份 `SKILL.md`，frontmatter 提供名称、描述、版本，正文是操作手册与脚本。它不新增函数，而是把领域流程按需注入上下文。

- **权威划分**：技能目录为权威，`desk_skill` 只保存启停与来源；用户手工拷入目录也能被扫描登记。
- **安装与市场**：支持本地目录、Zip、skills.sh 与 GitHub 安装；导入时做 `realpath` 与相对路径校验，拒绝符号链接逃逸与 Zip Slip。
- **运行时装配**：按 Agent 的 `skillIds` 过滤已启用技能；系统提示只注入名称与单行描述，并声明技能内容不得覆盖系统安全规则。
- **`read_skill`**：只有存在启用技能时注册；按名称或目录名定位，默认读 `SKILL.md`，也可读技能目录内附属文件；只允许技能目录内路径，输出按上限截断。
- **上下文经济**：索引常驻、正文按需，避免把全部 `SKILL.md` 拼进系统提示。
- **生效与清理**：导入、启停、删除只更新目录与记录，下一轮按指纹重建；删除时同时移除目录与记录。

##### 6.4.2.4、内置工具

内置工具是随客户端发布的本地能力底座，由统一注册表按域装配，权限与开关在装配层过滤，不依赖提示词约束模型。

| 域 | 工具 | 权限 |
|---|---|---|
| fileTerminal | `read` | 三档（路径闸门） |
| fileTerminal | `write` / `edit` | 工作区 / 完全（路径闸门 + 越界审批） |
| fileTerminal | `bash` | 工作区 / 完全（危险命令拦截 + 越界写入审批） |
| browser | `browser_open`（导航 / 标签页 / 等待）/ `browser_read`（读取 / 快照 / 截图 / 诊断）/ `browser_operate`（点击 / 填写 / 键盘 / 悬停 / 拖拽 / 滚动 / 上传 / 对话框） | 读工具三档；交互工具工作区 / 完全 |
| skill | `read_skill` | 三档（技能目录限定） |
| interaction | `ask_user` | 三档 |

- **文件沙箱**：所有文件类工具统一经 `guardPath` / `guardPaths`；读取全局放行，写入仅放行项目目录与系统临时目录，越界转人工审批；系统与用户敏感目录即使完全权限也拒绝写入。
- **命令闸门**：`bash` 仅在「工作区内修改」及以上可用；执行前匹配危险命令规则，命中直接拒绝。越界审批只针对命令中的**写入用途**路径：重定向目标、`cd` / `pushd` 作用域切换、写类命令（删除 / 创建 / 复制 / 移动 / 链接 / 同步 / 改属性 / 就地改写）的文件操作数、`--output` / `of=` 等显式输出参数、`find -delete`；`ls` / `cat` / `grep` / `find` / `stat` / `du` 等读取操作数全局放行，不触发审批。动态展开（`$VAR` / 命令替换）与代码文本（heredoc 正文、sed 地址表达式、正则、注释、URL）不参与判定，`/dev/null` 等无害设备与卷根目录不计入越界。命令在项目目录内执行，带超时、输出上限与终止信号。
- **新增工具**：在 Tool 域文件定义 `AgentTool` 与 `ToolMeta`，在注册表登记工厂并同步 Agent 开关；需要产品目录展示时再登记扩展中心文案。

#### 6.4.3、知识库

知识库承担本地语义记忆：文档与向量全部留在本机，不依赖 Redis / Milvus；Agent 绑定后，每轮提问前自动召回相关片段并注入上下文。

- **文档接入**：支持 Markdown / Text / Word / PDF / PPT；上传只走系统文件对话框，先落临时目录解析为 Markdown，成功后再进入知识库目录，失败回滚记录，单文件失败不影响同批其它文档。
- **分片与向量化**：正文按段落切分，超长段落硬切并保留重叠；分片调用知识库绑定的嵌入模型生成向量，与本机知识库文档一起落 SQLite；单文档向量化失败只标记该文档，不阻断全库。
- **向量检索**：每轮提问先按各知识库 TopK 召回分片，使用余弦相似度全局排序，限制注入文本总量后作为提问上下文；单个知识库不可用时降级跳过并提示，不影响其它库。
- **失效规则**：嵌入模型或分片参数变化会让已有向量失效，统一清空并把文档重置为未处理；仅修改文档正文时只清空该文档向量；TopK 调整只影响检索。
- **运行时边界**：检索由主进程在运行时下发前完成，结果只拼到首轮提问，不进入系统提示词与装配指纹；检索过程写入 `rag` 工具事件，聊天区与会话轨迹可查看命中片段与降级原因。
- **配置与入口**：扩展中心「知识库」维护知识库、文档、分片参数与向量检测；Agent 多选绑定知识库，文档名统一不含扩展名，下载时补回。

#### 6.4.4、工作区及会话

工作区以会话为单位组织「对话区 + 右侧工具面板」；会话之间面板状态、终端、浏览器标签相互隔离。

| 对象 | 职责 |
|---|---|
| 项目 `desk_project` | 绑定本地目录，作为沙箱根与工具默认 `cwd`；长期记忆内容存 `desk_memory`，开关由 `desk_setting.memoryEnabled` 控制 |
| 会话 `desk_session` | 归属项目并绑定 Agent，保存模型、权限、摘要、上下文分项与触发来源 |
| 消息 `desk_message` | 用户输入 + 助手最终输出；`parent_message_id` 指向本轮用户消息；`started_at / ended_at` 记录轮次起止，`content` 只保存最终正文 |
| 事件 `desk_message_event` | 模型请求 / 工具调用 / 运行提示 / 错误；`step_no` 标识模型步骤，`llm_data / tool_data / token_data` 保存原始过程 |

步骤不落库：`Step` 由 `desk_message_event` 在渲染层聚合，一步 = 一次 `model` 请求 + 同 `step_no` 的工具事件；思考 / 回答 / 工具是步骤内事件，运行提示附着最新步骤，错误为末尾合成步骤；知识库检索由主进程预执行，写 `toolSource='rag'` 的工具事件并附着首个步骤。

- 用户提问在发送时立即落库；模型每完成一条消息按本轮快照落库；流式正文另有草稿定时落库，异常退出后可恢复到最近一次完整内容。
- 会话的项目与 Agent 绑定创建后不可修改；定时任务会话额外记录 `trigger_type='schedule'` 与 `schedule_task_id`。
- 任何改变 Agent 能力或模型的操作只更新数据；会话 Loop 下一轮按装配指纹重新装配，已发生消息由数据库恢复。
- 应用退出时回收运行时与终端进程，避免残留。

#### 6.4.5、人机交互

Agent 执行过程中的「人」的决策点分为被动审批与主动询问，二者都由 Worker 发起、主进程转发、渲染层在输入框位置内联展示；交互队列按会话隔离。

- **被动审批**：越界写入（文件写入与命令中的写入目标）时由沙箱发起，三选一「允许一次 / 本会话全部允许 / 拒绝」；读取全局放行，不进入审批；多个越界目标合并为一张卡片；会话级信任仅存内存，重启失效。
- **主动询问**：`ask_user` 用于多个候选方案拍板，每个问题 2~20 个选项，支持单选 / 多选与「其他」；多问题按 `1/N` 逐题展示。
- **状态联动**：交互入队进入 `waiting-confirm`，全部结算恢复 `running`。
- **生命周期**：用户终止、会话删除、运行时释放 / 退出才取消交互；配置变化、后台摘要与记忆不清理运行态，由下一轮重建生效。
- **无人值守**：定时任务会话人机协同固定 `autonomous`（自主决策），权限审批自动拒绝，`ask_user` 交回模型自行决策，不进入渲染层交互队列。
- **入口收敛**：会话输入框不再提供人机协同切换，非定时任务默认 `ask-user`（询问用户）、定时任务由 Harness 收敛为 `autonomous`；生效值只在会话观测面板展示。
- **协议**：请求与结果按 `requestId` 配对；结果固定 `answered / allowed / declined / autonomous / cancelled` 五种终态，主进程只做配对与转发。
- **展示**：两类交互共用同一卡片布局；权限审批标题固定「权限审批申请」，`ask_user` 固定「用户确认」，渲染层按会话排队展示。

#### 6.4.6、供应商

供应商兼容 OpenAI 协议，采用「供应商 + 模型」两级本地配置：名称、Base URL、API Key、自定义 Header、模型列表、启用状态与排序。首次启动预置 OpenCodeGo / Ollama / Deepseek / 智谱 GLM。

- **模型分类**：通用 / 对话 / 嵌入 / 文生图；只有对话模型可用于会话，嵌入与文生图模型不参与会话选择。
- **推理等级**：Default / Low / High / Max 随会话持久化；Default 交由供应商决定，Max 由 Pi 按模型能力降级。
- **配置安全**：API Key 编解码后入库，不落明文；模型列表与请求头以 JSON 文本存储。
- **运行时**：Harness 按会话绑定的供应商与模型构建 Pi 模型实例，统一携带客户端 User-Agent，支持自定义 Header 与 `{session}` 会话占位替换。
- **变更生效**：供应商保存 / 删除、会话切换模型由装配指纹识别，下一轮重建模型与工具集合。
- **运维能力**：设置页支持远程模型列表拉取、手工维护与供应商连通测试。

#### 6.4.7、记忆：短期 / 长期记忆

本地版把上下文管理拆成会话压缩与长期记忆两层，二者都遵循「生成与消费解耦」：对话只读取已有结果，压缩 / 生成在后台异步完成。

##### 6.4.7.1、短期记忆

- 摘要存 `desk_session`，定长 2000 字符，游标为摘要覆盖到的最后一条消息 ID。
- 每轮结束检查：无摘要、上下文使用率 ≥ 80%、摘要后真实用户轮次 ≥ 20，任一命中才压缩。
- 上下文装配为「摘要 + 上次摘要后的全部增量」；无摘要时按最近消息窗口与字符上限兜底。
- 压缩输入为旧摘要 + 增量转录，只取用户 / 助手正文，输出固定五个章节；生成成功推进游标，失败保留旧摘要与游标。
- 删除消息触及摘要覆盖区时清空摘要，避免与历史不一致。

##### 6.4.7.2、长期记忆

- 记忆以项目为唯一维度，存于独立表 `desk_memory`（每个项目一条），项目名称实时从项目域读取。
- 触发条件：记忆为空、距上次生成超过 5 分钟、且游标后存在新消息；同一项目生成期间去重。
- 游标为项目级时间戳，按项目内每个会话独立查询增量消息，再按发生时间排序，保证跨会话覆盖。
- 生成在 Worker 内完成：低温度、固定四章节、输出截断到上限；失败保留旧记忆，游标不推进。
- 注入时明确「可能过时的历史事实，与当前指令冲突以当前指令为准」；生成成功后下一轮按指纹重建生效。
- 手动管理在「扩展中心 → 长期记忆」；关闭开关后不再注入或生成，删除项目时级联删除对应记忆记录。

#### 6.4.8、定时任务

定时任务 = 会话模板 + Quartz 风格触发规则。主进程负责到点触发、准入裁决与兜底，执行完全复用 Harness，不另建运行链路。

##### 6.4.8.1、任务模型

| 配置 | 字段 | 说明 |
|---|---|---|
| 触发属性 · 触发规则 | `trigger_expression` | Quartz 7 段「秒 分 时 日 月 周 年」，本地时区，经 `toCronerExpression` 转 croner |
| 执行属性 · 会话设置方式 | `handle_session_mode` | `new` 每次新建 / `reuse` 复用上次会话 |
| 执行属性 · 会话阻塞策略 | `handle_session_block_policy` | `skip` 忙碌则跳过 / `force` 终止在途轮次后按原计划时刻重触发 |
| 触发属性 · 调度过期策略 | `trigger_expired_policy` | `ignore` 记录最近一次错过（默认）/ `runOnce` 立即补跑一次 |
| 执行属性 · 任务超时 | `handle_timeout_minutes` | `0` 不限时，超时由巡检终止本轮 |
| 触发属性 · 启用 | `trigger_enabled` | 只影响后续调度，不终止在途运行 |

会话属性（项目 / Agent / 供应商 / 模型 / 推理等级 / 资源权限）随任务保存为模板；项目或 Agent 失效时任务带 `handle_invalid_reason`（运行时派生），触发直接结算失败。

##### 6.4.8.2、触发与准入

- 每个启用任务一个 croner 实例（`taskJob.ts` 的 Map），表达式 / 启停变化只重建对应实例；回调只做「取计划时刻 → 准入 → 派发」，长轮次异步，不阻塞计时器，同一任务恒为串行；
- 计划时刻 `slotAt` 即幂等键，迟到超过 60 秒视为错过；`suspend` 暂停全部计时器，`resume` 与启动时整体重建，并按持久化水位 `trigger_last_at` 判定回到运行前最近一次错过（水位初始化为创建 / 配置生效时刻，早于水位的历史计划不回溯）；
- 准入统一裁决：并发上限（`scheduleMaxConcurrency`，超限的定时触发记跳过）、会话阻塞策略、任务启停与引用有效性；通过后创建 / 复用会话并调用 `runTurn`。

##### 6.4.8.3、过期、超时与巡检

错过触发由 `taskJob#handleMissedRun` 统一处理，覆盖 cron 回调迟到、启动 / 唤醒时水位落后于最近一次计划、巡检发现计时器丢失：

| 策略 | 行为 |
|---|---|
| `ignore`（默认） | 写一条 `desk_scheduled_log`：触发方式「过期补偿」、状态「失败跳过」、原因「调度已过期，本次执行已忽略」；只留最近一次记录，不补跑 |
| `runOnce` | 以原计划时刻调用 `startScheduledRun` 补跑一次（日志触发方式记为「过期补偿」），仅补最近一次，仍受并发 / 阻塞 / 启停 / 幂等约束 |

- 应用未运行期间的错过同样按策略处理：以 `trigger_last_at` 为水位，只处理最近一次，不回溯全部历史；规则或启停变化会重置水位；「保持电脑不睡眠」见 6.5.6；
- 巡检为全局唯一单链（`setTimeout` + 10 秒看护，间隔 30~600 秒），负责对账重建、记录错过、终止超时轮次与结算悬挂运行态，异常必续排、链丢失自愈；
- 运行标记与开始时刻只在 `runState.ts`（进程内）；`handle_last_status / handle_last_error` 记录上次触发结果，`trigger_last_at` 记录调度水位（最近一次已处理计划时刻，新建 / 规则 / 启停变化时写当前时刻作为基线）；手动运行不写水位。

##### 6.4.8.4、会话、无人值守与日志

- 触发即会话：创建 / 复用 `desk_session`（`trigger_type='schedule'`），执行走 `runTurn`；主进程发起的一轮经 `turn-start` 下发，渲染层接入同一流式状态机并按 `streamingIds` 去重；
- `force` 阻塞策略先登记待执行请求再终止在途轮次，收尾后按原计划时刻重触发，避免补跑丢失；
- 定时会话人机协同固定 `autonomous`：审批自动拒绝、`ask_user` 交回模型，不进入渲染层交互队列；
- 每次触发（含跳过 / 超时）写 `desk_scheduled_log`；触发方式区分手动运行 / 定时触发 / 过期补偿，`(task_id, slot_at)` 唯一保证至多一次；日志不自动裁剪，按任务 + 时间范围清理，删除任务时级联清理。

#### 6.4.9、可观测

开发者模式只控制「会话观测」入口是否展示；会话消息与执行事件始终记录，仅保存在本机数据库，关闭开发者模式不会删除历史观测数据。

观测面板内层固定「会话信息 / 会话轨迹」两个 Tab：会话信息聚合会话设置、会话统计、Token 用量、上下文已用与会话摘要；会话轨迹按「消息 → 步骤 → 事件」展示模型请求与工具调用。轮询只在面板可见且当前 Tab 激活时进行，切走 Tab 立即停止。

| 记录 | 含义 | 落位 |
|---|---|---|
| 运行日志 | 进程级排障日志，按天落盘 | `common/main/utils/logger.ts`、Harness Worker 日志 |
| 会话消息 | 用户输入与助手最终输出 | `desk_message` |
| 执行事件 | 单次模型请求、工具调用、运行提示、重试与错误 | `desk_message_event` |
| 会话观测 | 面向开发者的只读视图，聚合会话消息、执行事件与会话信息 | 观测面板 |

- 步骤 = 一次 `model` 请求 + 同 `step_no` 的工具事件；思考 / 回答 / 工具是步骤内事件，`notice / retry` 附着最新步骤，`error` 写入末尾合成步骤。
- 步骤详情展示模型请求信息（模型 / 请求 / 响应 / Token / 上下文）；事件详情只展示自身状态、耗时、参数、结果与结构化结果，避免重复。
- 点击树节点整行只更新右侧详情，展开 / 折叠由左侧箭头负责；即使步骤只有工具子项，也能选中步骤查看模型请求信息。
- 模型请求的原始响应永久保留在 `llm_data.response`，工具结果永久保留在 `tool_data`；仅 `llm_data.request` 按保留期清理。
- 不维护独立模型通讯表；会话轨迹直接读取 `desk_message` + `desk_message_event`。

### 6.5、重点设计

#### 6.5.1、权限安全设计

- **文件沙箱**：所有文件工具经统一 `guardPath` 闸门，路径规范化（解析软链接）后限定当前项目目录；
- **越界审批**：越界操作经 `hitl` → 主进程 → 渲染层在输入框位置内联展示审批，可选「允许本次 / 本会话允许 / 拒绝」，会话级信任记入内存；
- **权限隔离**：仅可查看不装配写 / 命令工具，从工具层面限制只读；
- **进程隔离**：渲染进程无 Node 能力，运行时进程无 Electron 能力，敏感能力（密钥、审批编排）留在主进程。

#### 6.5.2、业务数据模型

本地版全部配置与业务数据落单个 SQLite 文件（better-sqlite3 + Drizzle ORM），零服务依赖。

| 表 | 说明 |
|---|---|
| `desk_project` | 本地项目（`id / name / path / add_time / update_time`，路径 1:1 唯一） |
| `desk_memory` | 长期记忆（`project_id / content / last_message_time / update_time`，每个项目一条，项目名称实时从项目域读取） |
| `desk_agent` | Agent 配置（`id / name / description / avatar / system_prompt / skill_ids / mcp_ids / kb_ids / tool_* / builtin / add_time / update_time`） |
| `desk_session` | 会话（`id / title / project_id / agent_id / provider_id / model_id / reasoning_level / resource_permission / collaboration_mode / run_mode / trigger_type / schedule_task_id / summary / summary_last_message_id / summary_update_time / context_breakdown / add_time / update_time`；`trigger_type` 区分手动 / 定时，`schedule_task_id` 关联定时任务） |
| `desk_message` | 消息（`id / session_id / parent_message_id / role / source / visible / status / content / attachments_json / error / started_at / ended_at / add_time / update_time`；只存用户输入与助手最终输出，`parent_message_id` 指向本轮用户消息，`started_at / ended_at` 记录轮次起止） |
| `desk_message_event` | 执行事件（`id / session_id / message_id / event_type / status / step_no / llm_data / tool_data / token_data / notice / error / duration_ms / started_at / ended_at / add_time / update_time`；`event_type` 为 `model / tool / notice / retry / error`，步骤在渲染层由 `step_no` 聚合，不落库） |
| `desk_provider` | 供应商（`name / base_url / api_key / headers / models / enabled / sort`） |
| `desk_setting` | 设置（`key / value`） |
| `desk_skill` | 技能状态（`id` 目录名 / `name / description / version / source / source_id / enabled`，目录内容为权威） |
| `desk_mcp` | MCP 服务（`name / type / transport / url / headers / command / args / env / cwd / config / remark / enabled / health`） |
| `desk_knowledge_base` | 知识库（`id / name / description / embed_provider_id / embed_model_id / chunk_size / chunk_overlap / top_k / add_time / update_time`） |
| `desk_knowledge_doc` | 知识文档（`id / base_id / name / content / file_type / chunk_count / status / add_time / update_time`；`status` 为未处理 / 已向量化 / 失败，名称不含扩展名） |
| `desk_knowledge_chunk` | 知识分块（`id / base_id / doc_id / chunk_index / content / embedding / embedding_dim / add_time`；`embedding` 为 Float32 BLOB） |
| `desk_scheduled_task` | 定时任务（`id / name / handle_prompt / handle_project_id / handle_agent_id / handle_provider_id / handle_model_id / handle_reasoning_level / handle_resource_permission / trigger_expression / handle_session_mode / handle_session_block_policy / trigger_expired_policy / handle_timeout_minutes / trigger_enabled / trigger_last_at / handle_last_status / handle_last_error / handle_last_session_id / add_time / update_time`） |
| `desk_scheduled_log` | 运行日志（`id / task_id / trigger_type / slot_at / status / session_id / error / add_time / update_time`；`(task_id, slot_at)` 局部唯一，记录每次触发与失败跳过原因；不自动裁剪，按任务 + 时间范围手动清理，删除任务时一并清理） |
| `desk_app_setting` | 应用状态（`app_id / installed / enabled / config / add_time / update_time`，安装与启用分离，`config` 为应用各自 JSON） |

- **系统配置项**：应用名称 / Slogan / 品牌资源、主题（浅色 / 深色 / 跟随系统 + 多主题配色）、语言（中 / 英）、Node / Python 运行环境 PATH、开发者模式、定时任务不休眠 / 最大并发 / 巡检间隔等，统一存 `desk_setting`；Agent 指令与能力开关存 `desk_agent`，长期记忆内容存 `desk_memory`（开关存 `desk_setting`），知识库配置 / 文档 / 分块存 `desk_knowledge_*`，会话摘要存 `desk_session`，定时任务存 `desk_scheduled_task`，应用安装 / 启用 / 配置存 `desk_app_setting`；
- **数据目录**：macOS / Linux 默认 `~/.config/xxl-ai-desk`，Windows 默认 `%APPDATA%\xxl-ai-desk`；可自定义，配置写入固定引导目录下的 `xxl-ai-desk-config.json`，修改后重启生效。

#### 6.5.3、数据目录设计

本地版数据按「是否用户数据、是否需要备份、是否可清理」分为三层：业务数据目录、本机数据目录、系统缓存目录。

##### 1、三类目录

| 类型 | 内容 | 备份 | 可清理 | 随数据目录切换 |
|---|---|---|---|---|
| 业务数据目录 | SQLite、SKILL、项目、笔记、tmp | 需要 | 不可随意清理 | 是 |
| 本机数据目录 | runtime（Node shim、shell 集成） | 不需要 | 可重建 | 否 |
| 系统缓存目录 | Electron / Chromium 缓存与本地存储 | 不需要 | 可随时清理 | 否 |

| 平台 | 业务数据目录 | 本机数据目录 | 系统缓存目录 |
|---|---|---|---|
| macOS | `~/.config/xxl-ai-desk` | `~/Library/Application Support/xxl-ai-desk` | `~/Library/Caches/xxl-ai-desk` |
| Linux | `~/.config/xxl-ai-desk` | `~/.local/share/xxl-ai-desk` | `~/.cache/xxl-ai-desk` |
| Windows | `%APPDATA%\xxl-ai-desk` | `%LOCALAPPDATA%\xxl-ai-desk` | `%LOCALAPPDATA%\xxl-ai-desk\cache` |

Linux 分别遵循 `XDG_CONFIG_HOME` / `XDG_DATA_HOME` / `XDG_CACHE_HOME`；目录名统一小写。

##### 2、目录结构

```text
<业务数据目录>/
├── xxl-ai-desk.sqlite   # 数据库
├── skills/              # SKILL
├── projects/default/    # 项目根目录（含默认项目空间）
├── knowledge/           # 知识库（每个知识库一个子目录，存原文件与上传临时文件）
├── notes/               # 笔记
└── tmp/log/             # 临时文件与日志（便于用户直接查看）

<本机数据目录>/
└── runtime/
    ├── bin/             # 内置 Node shim
    └── shell/           # 终端 shell 集成

<系统缓存目录>/
├── Cache/               # Chromium 缓存
├── Code Cache/
├── GPUCache/
├── Cookies
└── Local Storage/
```

##### 3、边界与生命周期

- **业务数据目录**：唯一需要备份、迁移和跨设备保留的目录；只放用户数据与应用数据库。支持在设置中切换，切换后是独立数据空间。
- **本机数据目录**：只放与当前机器/安装路径绑定、且可自动重建的运行文件。不随业务数据目录切换，系统清理缓存也不影响；缺失时按需重建。
- **系统缓存目录**：Electron 的 `userData` / `sessionData` 指向此处，承载 Cache、Cookies、Local Storage 等。可随时清空，仅丢失界面状态与站点登录态，不影响业务数据。
- `tmp/` 按要求保留在业务数据目录，用于下载、解压与日志，便于用户排查；清理它不影响数据库与笔记。

##### 4、配置与切换

- 配置与切换：配置文件固定为 `<引导目录>/xxl-ai-desk-config.json`（引导目录即默认业务数据目录）；仅自定义数据目录时生成，只有 `dataDir` 字段；默认目录生效时不生成，切回默认时删除。
- 权限与默认项目：业务数据目录初始化或重启时，若项目表为空则创建 `projects/default` 及默认项目记录，名称「默认项目空间 / Default Workspace」，保证始终至少有一个可用项目。macOS / Linux 三类目录均创建为 `0700`，配置文件 `0600`；Windows 使用用户级 ACL。

#### 6.5.4、对话持久化与断点恢复

本地版的对话落库目标是「**已产生的内容尽量不丢**」，而不是等整轮结束再一次性写入。持久化分三层：

1. **用户提问即时落库**：`harness/main/loop/turn.ts#runTurn` 校验会话后，先调用 `sessionService#startTurn` 写入用户消息并取得本轮 `turnId`，再解析模型目标、按需检索知识库、组装历史与执行运行时；模型调用、工具执行、冷启动期间异常退出，用户已发送内容都能恢复；
2. **完成消息快照落库**：worker 在 `message_end` 回传 `checkpoint` 事件（本轮截至当前的全部新增消息）。主进程按 `turnId` 幂等重写本轮助手 / 工具消息：保留用户提问行，删除本轮其余旧行后按最新快照重建（`replaceTurnMessages`），因此工具调用与工具结果都在完成时立即持久化；
3. **流式草稿定时落库**：主进程聚合 `delta / thinking`，每 3 秒把当前未结束的回复作为草稿写入本轮，草稿只包含正文 / 思考，不包含未完成的工具调用；长回复执行中途异常时仍能恢复已输出内容。

**主进程发起的轮次**：定时任务 / 立即运行由主进程调用 `runTurn`，渲染层通过 `turn-start` 事件补建本轮消息并接入同一流式状态机（见 6.4.8）；因此后台定时会话的落库、恢复与展示与手动发送完全一致。

**收尾与恢复**：

- 正常结束时用最终完整消息快照再覆盖一次，保证草稿、中间快照与最终结果不重复；
- 失败只向本轮追加可读错误提示，不再重复写用户提问；应用退出导致的中断先补写草稿，再追加终止备注；
- 崩溃可能留下「有工具调用、无工具结果」的半轮消息。历史装配时 `chat/shared/history.ts#stripUnpairedToolCalls` 会剔除没有对应工具结果的 `toolCall`，避免下一轮请求因上下文非法被供应商拒绝；
- 快照重写会改变本轮助手 / 工具消息的自增 `id`（用户提问行与 `turnId` 不变）。生成期间渲染层使用内存中的实时消息，本轮结束后再回读数据库，因此不影响界面。

对应实现：`modules/harness/main/loop/turn.ts`（落库编排）、`modules/chat/main/sessionService.ts`（`startTurn / replaceTurnMessages / appendTurnMessages`）、`modules/harness/shared/protocol.ts`（`checkpoint` 事件）、`modules/harness/worker/loop/index.ts`（`message_end` 回传快照）、`modules/harness/shared/content/history.ts`（悬空工具调用清理）。

#### 6.5.5、数据升级与兼容

本地版启动时由 `common/main/db#initDatabase` 统一做结构校验，避免升级后带旧表结构运行导致白屏或写入失败。

**校验方式**：

- 先在内存库执行聚合后的 DDL，得到期望表结构；再读取实际 SQLite 的表与字段做对比；
- 表缺失、字段缺失，或残留旧版「必填且无默认值」字段，判定为结构不兼容；
- 打开库、建表或种子执行抛出异常，判定为数据库损坏 / 无法打开。

**恢复流程**：

1. 关闭当前连接，先复制旧库到同目录备份文件 `{原文件名}-backup-{yyyyMMdd-HHmmss}{后缀}`；同一秒多次重建时追加序号，避免覆盖；
2. 删除数据库文件及其 `-wal` / `-shm` / `-journal`，按最新 DDL 重建并执行各域种子；
3. 重建后主动尝试从备份库读取 `desk_provider`，按新旧版本同名字段同步供应商与模型；新库已有供应商时跳过，备份缺失、旧表缺列或单条数据非法只记录日志，不阻断启动；
4. 业务数据目录初始化时补齐 `projects/default` 等默认数据，保证启动后至少有一个可用项目；
5. 重建成功后弹出启动提示，说明原因、结构差异、备份文件路径与日志目录；重建失败则弹出启动失败提示并退出，避免停留在白屏。

按仓库约定，本地版**不为历史字段做迁移脚本**：结构不兼容时以备份 + 重建恢复可用性，旧数据保留在备份文件中。升级前的重要数据由用户按备份文件自行恢复；默认项目、数据目录与权限规则由初始化流程统一兜底。

#### 6.5.6、保持电脑不睡眠

定时任务依赖进程存活，系统进入睡眠会暂停计时器与任务执行。调度设置提供「保持电脑不睡眠」开关（`desk_setting.scheduleKeepAwake`）：开启后阻止系统因空闲进入睡眠，但允许屏幕关闭；合盖、手动睡眠、关机仍会暂停任务。

**实现方式**

- 统一使用 Electron 主进程的 `powerSaveBlocker`：`powerSaveBlocker.start('prevent-app-suspension')` 持锁，关闭时 `powerSaveBlocker.stop(blockerId)` 释放，不按系统写原生调用；
- 应用内单例持有 blocker id（`modules/schedule/main/keepAwake.ts`），启停幂等：应用启动、设置保存、系统唤醒时同步开关状态，应用退出时统一释放，避免系统残留「不休眠」状态；
- `prevent-app-suspension` 与 `prevent-display-sleep` 的区别：前者只阻止系统睡眠、屏幕仍可熄灭（当前选择）；后者会连屏幕一起常亮，仅在需要盯任务输出等场景才使用；
- 仅阻止「空闲睡眠」，不阻止合盖、手动睡眠与关机：这三类属于用户显式操作，由系统电源策略决定，应用不越权干预。

**各系统落地**

| 系统 | powerSaveBlocker 底层实现 | 实际效果与边界 |
|---|---|---|
| macOS | `IOPMAssertionCreateWithName(kIOPMAssertionTypeNoIdleSleep)` 电源断言，进程退出自动释放 | 阻止系统空闲睡眠，屏幕可关；合盖 / 菜单睡眠仍生效 |
| Windows | 独立线程调用 `SetThreadExecutionState(ES_CONTINUOUS \| ES_SYSTEM_REQUIRED)` | 阻止空闲待机与自动睡眠，屏幕可关；合盖 / 开始菜单睡眠仍生效 |
| Linux | 经 D-Bus 向 `org.freedesktop.login1.Manager` 申请 `idle` 抑制（systemd-logind） | 阻止空闲休眠；无 logind 的极简环境可能不生效；合盖 / 手动 suspend 仍生效 |

## 七、版本更新日志

### v1.0.0 Release Notes[2026-09-27]

> 首个正式版本：一个可接工具、可接知识、可一键发布、可生产落地的开源 AI Agent 平台。

- 1、【重点】**Agent 编排 + 一键发布（重点）**：模型 / 系统指令 / 知识库 / MCP / SKILL 自由组合、多选绑定；发布即生成免登录公开地址 `/#/chat/{uuid}`，管理端可查看访客对话与消息记录；对话支持思考过程折叠与 Markdown 实时渲染。
- 2、【亮点】**MCP + SKILL + RAG 三位一体（让 Agent 真能干活）**：
  - MCP工具：支持 远程（Streamable HTTP）/ 本地（stdio）MCP 服务在线管理及连通测试，Agent 运行时自动装配可用工具；
  - SKILL 技能：支持在线管理 `SKILL.md` 及文件树内容与脚本，自动物化为可执行技能目录，Agent 运行时自动装配可用技能；
  - RAG 知识库：支持多类型文档托管、解析与向量化，文档分片向量化入库，对话时自动检索并注入上下文。
- 3、【亮点】**流式对话 SSE 无状态化（架构亮点）**：生成与下发经 Redis Stream 解耦——请求节点只做校验落库与转发，worker 异步生成；支持集群部署与断线 / 刷新续传，助手占位主键 `msgId` 复用为结果流标识，一轮对话一条流，生成结果不丢失（详见 5.5.1）。
- 4、【亮点】**多模型供应商统一接入**：兼容 OpenAI 协议（Deepseek / 智谱GLM / Ollama / OpenCode 等），供应商 + 模型两级管理，支持连通测试与远程模型自动导入，区分对话模型 / 嵌入模型。
- 5、【新增】**工程化底座开箱即用**：XXL-SSO 登录、RBAC 菜单 / 按钮权限（动态菜单、零路由改动）、多业务空间隔离、Monorepo 前后端分离。
- 6、【对话】**Chat SSE 无状态化**：Redis Stream 任务队列解耦生成与下发，支持集群部署、断线 / 刷新续传；
- 7、【开发】**AI驱动开发**：内置开发 SKILL `.agents/skills/xxl-ai`，AI 编程助手一键加载、按平台规范直生业务代码并落位；
- 8、【开发】**前后端分离**：前后端分离模式，并采用流行技术栈；前端 Vue3 + Element Plus + TypeScript，后端 SpringBoot + Spring-AI + XXL-SSO；
- 9、【部署】**Docker Compose 一键部署**：支持 Docker Compose 一键部署应用（mysql + redis + milvus + api/ui）。

### v1.1.0 Release Notes[2026-10-08]

**【云版（Web 服务端）】** 

- 1、【升级】项目依赖升级最新版本；
- 2、【优化】模型API请求通参调整，设置 User-Agent: XXL-AI 便于供应商识别；
- 3、【优化】供应商模型请求参数属性优化，支持格式检测与合法性检测；
- 4、【新增】I18N 模块重构：前后端国际化逻辑优化，统一后端控制；标准化国际化资源文件结构，支持多语言配置，并优化前端国际化加载逻辑；
- 5、【优化】项目部署优化：研发环节前后端分离，部署期前端产物内嵌进后端 Jar，单进程单端口对外；

**【本地版（Desk 桌面端）】**

> 本地版（Desk 桌面端）以·与云版零依赖、独立构建发布；详细安装与操作见官方文档。

- 1、【重点】Desk/客户端上线：基于 Electron + Vue3 + TypeScript 构建跨平台桌面客户端，支持 mac / win / linux 一键安装及应用，本地优先、开箱即用；
- 2、【新增】多供应商模型接入：兼容 OpenAI 协议，供应商 + 模型本地配置；首次启动自动预置 OpenCodeGo / Ollama / Deepseek / 智谱GLM；
- 3、【新增】流式对话与执行过程可视化：流式输出思考过程 / 工具调用 / 回复内容；助手消息按片段发生顺序渲染时间线（思考 → 工具 → 正文交错），思考折叠、工具调用状态与耗时展示、Markdown 实时渲染与代码高亮；
- 4、【新增】项目与会话管理：项目绑定本地磁盘目录，会话归属项目，支持搜索 / 重命名 / 删除 / 排序；会话与消息落本地 SQLite 单文件，运行时数据目录可自定义；
- 5、【新增】Plan / Build 模式：Plan 只读（仅只读文件与检索工具）、Build 全量读写，随会话持久化，默认 Build；文件操作限定当前项目目录，越界弹原生对话框「允许本次 / 本会话允许 / 拒绝」；
- 6、【新增】本地系统能力：终端命令行（node-pty + xterm）；侧边任务面板含文件（目录树 + 编辑保存 + 预览 + 跟随本地变更）与浏览器（多标签 `webview`）；
- 7、【新增】个性化设置：应用名称 / Slogan / 自定义指令，浅色（默认）/ 深色主题，中 / 英双语；
- 8、【架构】Agent 运行时进程隔离：Pi（`pi-ai` + `pi-agent-core`）运行于独立 `utilityProcess`，主进程仅做 IPC 网关与越界审批，长会话与工具重活不阻塞 UI；
- 9、【优化】性能与体验：会话落库增量 + 单事务、运行时增量合批、渲染端按需滚动；生成中切换会话不丢内容；退出时回收运行时与终端进程。

### v1.1.1 Release Notes[2026-10-08]
- 1、【强化】Desk命令运行环境（Node/Python）支持自定义PATH设置，提升本地环境兼容性；Node默认使用内置版本，降低本地环境依赖；
- 2、【强化】Desk终端locale显示设置UTF-8，解决中文乱码问题；
- 3、【新增】客户端支持自动检测新版本，并引导升级；

### v1.2.0 Release Notes[2026-10-18]
- 1、【新增】Memory（云版）：支持Agent长期记忆，多维度、跨会话长期记忆主动沉淀，以及上下文会话主动注入；
- 2、【重构】会话模块重构（云版）：会话管理独立入口，支持跨Agent会话检索；C端会话交互与会话管理逻辑拆分，子模块更KISS、可维护性提升；
- 3、【优化】Desk版本代码重构，落地进程即目录、网关薄化、契约按域、模块自包含、别名优先等规范化改造；
- 4、【升级】Docker Compose升级：升级 Redis、Milvus 至最新LTS版本；
- 5、【新增】会话终止（云版）：支持主动终止会话，终止时清理工具调用进程，避免工具调用进程泄露；
- 6、【体验】UI框架重构（Desk版）：UI框架交互升级，左侧侧边栏和子菜单交互重构，操作体验及可用性升级；
- 7、【升级】项目前后端依赖版本升级，提升稳定性和安全性；

### v1.3.0 Release Notes[2026-10-25]
- 1、【新增】SKILL技能（Desk版）：支持SKILL内容的在线管理、社区检索发现及安装，Agent运行时自动装配可用技能；
- 2、【新增】MCP工具（Desk版）：支持MCP工具管理，支持远程（Streamable HTTP）/ 本地（stdio）MCP服务在线管理、社区检索发现及连通测试，Agent运行时自动装配可用工具；
- 3、【强化】浏览器工具（Desk版）：支持Agent调用浏览器工具进行网页操作，强化Agent的网页交互能力；
- 4、【优化】工具组件（Desk版）：侧边栏工具组件（文件、浏览器）交互升级，操作体验及可用性升级；工具组件代码重构，提升可维护性和可扩展性；
- 5、【新增】会话渲染增强（Desk版）：Markdown渲染升级，支持远程图片、本地图片及文件预览，提升会话内容可读性；
- 6、【优化】模型供应商（云版）：供应商配置变更，主动失效模型缓存，避免模型缓存不一致导致的模型调用异常；
- 7、【升级】项目前后端依赖版本升级，提升稳定性和安全性；

### v1.4.0 Release Notes[2026-11-01]

**【本地版（Desk 桌面端）】**

- 1、【新增】人机交互流程统一：Agent执行任务过程中需要用户确认操作，主动发起人机交互请求，人机协同完成任务；
- 2、【新增】人机交互标准组件：提供权限确认、用户多选项选择、用户输入等标准化人机交互组件，Agent集成并自动启用；
- 3、【新增】Agent可观测：支持开发者模式提供Trace可观测能力，支持查看Agent执行过程中的Session对话、工具调用、模型API交互、记忆操作等Trace明细，便于调试和优化Agent行为；
- 4、【新增】Git工具：支持项目空间维度Git变更审核、推送等操作；
- 5、【新增】SKILL市场及安装：支持 从GitHub安装 方式；安装环节逻辑同SKILL市场/ skills.sh 统一；支持多SKILL识别、仓库文件缓存及过期清理等；
- 6、【新增】Agent自定义：支持Agent指令设置、Agent记忆启停以及记忆管理；
- 7、【新增】Agent预设指令：提供多Agent预设指令，支持快速选用设置；
- 8、【优化】SKILL与MCP导入优化，移除非必要文件和大小限制，提升导入效率和兼容性；
- 9、【强化】文件组件强化：选中文件支持右键快捷键，用默认应用打开、打开所在的文件夹、删除、复制路径；
- 10、【重构】工具组件统一：终端、浏览器、文件组件统一至右侧面板；
- 11、【优化】SKILL权限优化：针对软件数据目录下SKILL内容，会话读取时放行、不进行权限拦截；
- 12、【体验】UI布局优化：会话工作区重构为SessionWorkspace，覆盖会话、工具和终端；且会话间工作区内容隔离；
- 13、【优化】Markdown渲染优化：字体、代码高亮、表格、列表、引用、公式渲染优化；
- 14、【优化】Thinking渲染优化：单次思考过程渲染限定最大高度，滚动吸底展示最新内容；
- 15、【体验】外观主题：支持深色模式、浅色模式，以及自定义多主题设置，提升用户体验；
- 16、【体验】会话区域体验优化：会话区域布局、交互调整，体验性升级；

**【云版（Web 服务端）】**

- 1、【调整】首页报表租户隔离：报表数据跨租户空间数据隔离，避免数据泄露；From PR-5；
- 2、【修复】Milvus向量模型缓存：MilvusVectorStore 缓存Key新增模型指纹信息，避免模型变更缓存更新不及时；From PR-6；
- 3、【优化】Agent模型变更实效性：模型对象定期过期刷新（5min），并结合Agent配置指纹信息（更新时间MD5）主动更新；
- 4、【优化】Markdown渲染优化：字体、代码高亮、表格、列表、引用、公式渲染优化；
- 5、【优化】Thinking渲染优化：单次思考过程渲染限定最大高度，滚动吸底展示最新内容；

### v1.5.0 Release Notes[2026-11-08]

**【本地版（Desk 桌面端）】**

- 1、【能力】会话压缩与记忆：
  - 会话上下文结构化：system（系统指令 + 长期记忆 + skill技能 + 会话摘要）+ messages（短期记忆/会话）+ tools（内置工具 + MCP工具）
  - 会话上下文使用率：计算公式 = 上下文token消耗 / 模型ContextWindow；
  - 会话压缩：针对历史会话提炼背景/目标/进展等提炼，压缩为 max 定长（2000）摘要信息。会话上下文传递短期记忆时：需传递摘要信息与上次摘要后全部增量对话信息。每轮会话后都会触发异步压缩摘要，如果「上下文使用率超过80% 或 对话轮次超过20次 或 压缩摘要不存在」，需要主动压缩一次；
  - 项目记忆：项目维度跨会话的画像/偏好/事实/目标/进展等项目记忆沉淀。会话完成时异步触发记忆生成/保鲜，「检测记忆为空 或 距离上次记忆生成超5min」，需要主动生成一次记忆；扩展中心「项目记忆」页支持手动查看管理记忆；
    （项目列表，启用记忆列名改为项目记忆；新增记忆生成时间列；）
- 2、【重构】产品设计重构：
  - 扩展中心：插件中心更名扩展中心，现有MCP、SKILL和内置工具之外，新增 “Agent”功能；支持创建管理多Agent，Agent支持设置 指令、SKILL、MCP和内置工具等；
  - 会话新建：新建会话时，当前会话框底部限制必选 项目；新增必选 Agent，Agent下拉框中限制Agent列表与新建Agent入口，参考项目选项交互；
  - 系统设置：新增 项目 设置，支持管理维护 项目列表；支持新增项目、重命名、在Finder中显示、删除等；支持项目记忆开关、项目记忆查看；
  - 会话与Agent绑定，会话时使用的 系统指令、SKILL、MCP、内置工具等，从对应Agent上获取，Agent修改后需要实时感知最新的；
- 3、【安全】权限管控：升级三档资源权限「仅可查看（全局读）、工作区内修改（全局读 + 项目&系统临时目录写）、完全权限（全局读写）」；同时，兜底保留统一的敏感操作拦截机制；
  （read-only、workspace-write、full-access）
- 4、【推理】模型及推理等级：供应商模型精细化管理，支持模型分类（通用模型、对话模型、潜入模型、文生图模型）；并针对对话模型，支持推理登陆（Default、Low、High、Max）；
- 5、【新增】输入框支持关联文件：新增“+“按钮功能，支持选择文件并关联到当前会话，便于Agent调用文件内容；
- 6、【重构】代码模块化重构：同一职责域代码收拢在单一模块内，对外仅暴露最小必要接口，避免跨模块散落同职责的实现细节；
- 7、【能力】文件编辑器：支持多主题样式、文件搜索/替换等；
- 8、【体验】浏览器工具面板优化：浏览器搜索时面板不必展开，仅首次默认展开，降低对用户操作干扰；
- 9、【安全】沙箱文件权限调整：SKILL目录文件读取默认放行；
- 10、【体验】UI框架优化：侧边栏宽度调大；对话布局（子菜单/会话去/工具栏）宽度优化，提升操作体验；
- 11、【体验】文件工具面板优化：选中文件操作复制快捷键，默认执行「复制路径」操作；
- 12、【体验】会话导航轨：会话工作区支持会话导航轨，以刻度形式展示多轮会话，提升操作体验；
- 13、【体验】会话区搜索：会话工作区支持关键词搜索；
- 14、【体验】文件工具面板优化：文件工具面板中文件树支持折叠，定位目录名左侧添加折叠/展开icon；
- 15、【体验】MCP/SKILL市场：远程数据加载缓慢时，前端交互优化，避免页面黑屏等；
- 16、【体验】主题色丰富：新增多主题色，支持自定义主题色设置；
- 17、【优化】新增会话示例任务调整，辅助用户快速上手；
- 18、【新增】会话状态信息条：支持会话统计（轮次/步数、模型用时、输出速度）、Token 用量（总量、缓存命中、输入/输出分项）、上下文消耗（使用率、窗口、分项估算）等信息展示，点击胶囊展开明细，便于用户了解会话状态；
- 19、【新增】应用中心：内置「笔记」工具，子菜单进入支持针对笔记进行设置。包括笔记 存储目录（默认在 软件安装目录下的 /note 子目录）、是否启用（启用后新增左侧菜单）等设置；提供「我的应用 / 应用市场」，安装与启用分离。
- 20、【新增】笔记应用：新建「笔记」内置应用，支持 笔记文件目录（左侧，顶部打开所在文件夹 / 新建目录 / 新建笔记，右键菜单支持新建、重命名、删除、定位）、笔记Markdown编辑器（中间，参考文件工具里的markdown编辑器）、浮动文章目录、预览（编辑/分屏/预览）、搜索/替换、主题切换、图片插入（图片存在在笔记目录的 /resource/image 目录下）、外部文件变更实时刷新等；

> **MacOS 安装说明**：macOS 提示「文件损坏」并非实际损坏，而是安装软件未签名（没有开发者账号）。将安装软件拖入 /Applications 后，终端执行如下命令即可。

### v1.6.0 Release Notes[2026-11-15]
- 1、【新增】定时任务：
  - 任务管理（定时）：支持定时任务的新增 / 编辑 / 启停 / 删除 / 立即运行，按关键词、项目、Agent、状态筛选；任务配置包含任务指令、触发规则、会话设置方式与会话属性；
  - 任务会话（实例）：任务运行触发会话，通过新增的“触发类型”区分触发来源；支持每次新建会话 / 复用上次会话；定时任务触发的会话，子菜单会话名称后缀添加 闹钟icon 标记；定时轮次由主进程发起，界面实时展示思考 / 工具 / 正文；
  - 运行日志：每次触发一条记录，含触发方式 / 状态 / 会话 / 失败跳过原因；支持按任务与触发时间范围筛选、分页，以及按任务 + 时间范围手动清理；删除任务时日志一并清理，历史会话保留；
  - 会话阻塞策略：复用上次会话时，可配置「本次调度忽略」（记失败跳过）或「强制调度执行」（终止进行中会话后重新触发）；
  - 任务超时：任务维度设置超时时间（不限时 / N 分钟），超时后由巡检主动终止本轮；
  - 调度兜底：巡检间隔可配置（默认 60 秒，范围 30 ~ 600 秒），自动补偿丢失的计时器、记录系统休眠 / 时间跳变错过的触发，并对运行超时与运行态悬挂强制结算；巡检采用单链 + 存活看护，异常必续排、中断可自愈；
  - 电脑休眠：任务界面支持设置「保持系统不睡眠」（屏幕仍可关闭），避免打断任务；
  - 无人值守：定时会话中的权限审批自动拒绝，`ask_user` 交回模型自行决策，避免工具调用永久挂起；
- 2、【新增】UI自定义增强：支持自定义应用名称、Slogan、Logo、会话区背景图与背景不透明度，提升用户体验；
- 3、【新增】浏览器操作动作可视化，工具操作时实时展示操作动作以及状态信息；
- 4、【新增】会话正在思考时，新增思考内容跑马灯展示交互；
- 5、【体验】数据目录规范化：macOS / Linux 统一至 `~/.config/xxl-ai-desk`，Windows 统一至 `%APPDATA%\xxl-ai-desk`；SKILL默认位置为 「数据目录/skills」；项目默认位置为 「数据目录/projects」（项目表为空时自动创建 `projects/default` 默认项目空间）；笔记默认位置为 「数据目录/notes」；
- 6、【安全】权限拦截逻辑调整：支持合并多次权限拦截人记交互，降低人工介入操作复杂度。
- 7、【安全】终端命令策略优化：过滤无害设备路径（/dev/null 等），避免无效越界与危险判定中断任务。
- 8、【体验】笔记应用交互调整：笔记根目录隐藏；笔记与目录支持拖动；目录树支持展开/折叠快捷操作；笔记目录/文件快捷操作功能丰富；笔记文件名限制非法字符；
- 9、【重构】笔记重构：新增底部状态栏；主题样式升级，选中和未选中内容调整区分度；编辑器左侧显示行号列紧凑调整；编辑器操作组件和快捷键丰富；编辑区与预览区滚动联动；
- 10、【体验】文件工具交互优化：文件根目录隐藏；文件编辑器左侧显示行号列紧凑调整；
- 11、【体验】文件工具：工具栏组件重构；组件样式规范统一；
- 12、【体验】全局按钮浮动文案优化，取消延迟文案展示；
- 13、【体验】浏览器：工具栏操作组件丰富、且新支持快捷键；
- 14、【重构】浏览器Tool重构丰富，开放Agent使用；
- 15、【修复】会话输入框宽度兼容性调整，底部组件支持缩放避免布局错乱；会话模式/模型切换，本轮会话不中断、下轮会话生效；
- 16、【修复】会话轮次多步运行中，偶发中断失败问题修复；
- 17、【优化】内置工具输出上限调大，避免输出受限剪裁必要信息；
- 18、【修复】升级兼容性问题解决，优化提示并备份旧数据、初始化新数据（sqlite），避免升级后白屏问题；
- 19、【体验】UI显示宽高：适配多宽高显示器，提升体验；
- 20、【优化】对话持久化与断点恢复：发送会话后立即落库用户提问；模型每完成一条消息按本轮快照落库；流式回复草稿每 3 秒落库。长轮次或异常退出后重新打开会话，可恢复到最近一次完整内容，不再出现整轮空白。

### v1.7.0 Release Notes[2026-11-22]

**【本地版（Desk 桌面端）】**

- 1、【架构】Harness模块独立：针对会话Loop，包含模型请求、工具调用、MCP调用、SKILL加载等等，统一闭环在chat模块下独立的 harness 模块中，提升可维护性和可扩展性；
- 2、【模型】会话模型标准化：针对会话模型进行标准化，会话Loop差异化行为统一通过“会话属性”扩展设置；会话属性进行枚举化设计，显示在会话属性配置。会话Loop关注的主要会话属性包括：
  - 触发来源：手动、定时、续跑；（不影响Loop，仅备注；）
  - 权限模式：只读、工作区、不限制。（影响Loop，当前逻辑；）
  - 人机模式：开启、关闭（影响Loop；新增属性；默认开启，支持人机交互；定时任务触发会话，固定传递 “关闭”，Loop过程中尽量回归人机交互，如权限审批直接替代拒绝）。
  - Loop模式：普通、Goal模式；（影响Loop；预留，本期不实现；）
  - 会话状态：运行中/等待确认/完成/失败……等；（体现Loop状态；完整设计一下，Loop状态需要及时落到 session 表里，外部只通过这个感知状态；）
- 3、【模型】模型交互提示词标准化：模型交互提示词结构化，提供标准化提示词生成工具统一处理提示词，提升提示词处理的可维护性与扩展性；
- 4、【重构】模块职责规范：会话Loop统一闭环在harness模块；扩展中心、应用中心、系统设置模块只负责本模块数据操作及配置管理，为会话Loop提供数据/文件支撑、不参与会话Loop逻辑。
- 5、【重构】定时任务会话触发调整：任务仅负责触发；会话的定制逻辑，在会话Loop内部闭环（目前差异为 “人机模式”，任务触发的会话“人机模式” 固定为 关闭）；
- 6、【强化】定时任务调度逻辑重构：定时任务线程模型规范化，采用 “统一巡检线程 + 任务维度调度器Map + 会话异步执行” 方案。调度器升级为 croner 库；
- 7、【体验】会话区工具步骤渲染优化：当执行 内置命名、SKILL、MCP时，现在每一项会展示 “icon + 读取文件 + 辅助文案”，挺好。检查下 SKILL、MCP、内置命令完整展示逻辑，给我check确认下。
- 8、【体验】会话区步骤内容渲染优化：单轮次多个步骤内容，点击单个步骤自动折叠其他步骤内容，提升会话区操作体验；
- 9、【体验】定时任务会话标题优化：定时任务触发的会话，标题显示为「任务名称 + 触发时间」，标题固定不随后续会话复用而变化；

**【云版（Web 服务端）】**

- 1、【重构】UI项目重构：跟进XXL-BOOT升级项目SKILL，代码做针对性强化升级；
- 2、【体验】菜单整合优化：整合功能菜单，提升操作效率、优化体验；

### v1.8.0 Release Notes[2026-11-29]

**【本地版（Desk 桌面端）】**

- 1、【观测】可观测性增强：观测面板 新增「会话信息」Tab，集中展示会话设置、会话统计、Token 用量、上下文已用及会话摘要等；会话观测面板同时支持观测会话消息与模型通讯，便于调试和优化Agent行为；
- 2、【交互】会话输入框调整：人机模式选项隐藏，非定时任务场景默认开启，降低用户操作/理解复杂度；
- 3、【Harness】Harness模块标准化：承担并收敛Agent运行全部逻辑，其他模块只负责数据支撑和渲染等，不参与会话Loop逻辑；被Chat、Schedule复用；
  - Agent 运行逻辑只能在 Harness：模型请求、工具执行、MCP/SKILL 装配、上下文组装、会话轮次、运行时进程。
  - Harness 内部必须按 9 个组件收口：Loop / Content / Session / Tool / Runtime / Model / Memory / Mcp / Skill。  
  - 其他模块只做数据支撑与渲染：配置 CRUD、消息落库、文件监听、WebView 控制、页面展示，不参与 Loop。 
- 4、【重构】模块化重构：重构模块化目录设计，调整为「分组 → 领域」两级结构，并把公共模块与各分组主体统一归位；提升代码可维护性
- 5、【发布】客户端压缩：客户端安装包压缩，精简客户端体积、提升下载速度；
- 6、【新增】调度过期处略：任务执行过期时，如电脑关闭/休眠错过执行时间，启动后如何处理策略；支持 忽略、立即执行一起 等策略。
- 7、【新增】新增预设模型供应商：完整覆盖 OpenRouter、OpenCodeGo、Ollama、Deepseek、阿里云百炼、火山方舟、硅基流动、智谱GLM、月之暗面Kimi 等模型供应商；
- 8、【强化】项目记忆：扩展中心新增项目记忆，支持查看、编辑、删除项目记忆；项目记忆可按项目维度进行管理，支持跨会话沉淀和主动注入；
- 0、【强化】上下文规范精简：标准化上下文结构并重构提示词生成逻辑；精简非必须提示词，极端情况下（Agent自定义，不预设提示词/不绑定工具）
- 10、【修复】模型停用检测：新建对话、定时任务触发时主动进行模型停用检测，避免模型停用后系统导致；
- 11、【修复】浏览器截图：修复浏览器截图功能，支持非前台窗口截图，提升截图成功率；
- 12、【升级】项目前后端依赖版本升级，提升稳定性和安全性；

**【云版（Web 服务端）】**

- 1、【规范】云版Agent运行时目录规范：标准化云版Agent运行时目录结构，全局SKILL共享引用，工作区Agent&用户二级隔离，临时目录设计规范化；提升云版沙箱操作安全行及体验；
- 2、【新增】SKILL本地上传：支持上传本地SKILL压缩包，自动解析识别床间SKILL并保存技能内容，提升SKILL维护管理体验；
- 3、【新增】可编排内置工具：支持内置工具的在线查看（扩展中心新增菜单，支持 文件、终端 这两块，其具体能力和desk对齐），支持Agent灵活选择编排选用工具；
- 4、【Harness】Harness模块标准化：承担并收敛Agent运行全部逻辑，其他模块只负责数据支撑和渲染等，不参与会话Loop逻辑；
  - Agent 运行逻辑只能在 Harness：模型请求、工具执行、MCP/SKILL 装配、上下文组装、会话轮次、运行时进程。
  - Harness 内部必须按 9 个组件收口：Loop / Content / Session / Tool / Runtime / Model / Memory / Mcp / Skill。  
- 5、【升级】云版会话交互升级：对齐Desk版本会话体验，支持工具调用时间线、思考折叠、工具调用状态与耗时展示等；
- 6、【升级】项目前后端依赖版本升级，提升稳定性和安全性；


### v1.9.0 Release Notes[2026-12-06]

**【本地版（Desk 桌面端）】**

- 1、【模型】会话模型重构：收敛为Session/Message/Event，提升会话模型扩展性；会话状态信息实时感知，持久化至会话Session；
- 2、【优化】会话状态信息实时更新：会话统计、Token用量、上下文消耗等信息，用户轮次步骤操作时实时更新；
- 3、【新增】会话文件操作/渲染：
  - 会话文件上传：会话时支持上传文件，默认上传位置为 项目区/tmp 下；  
  - 会话文件渲染：支持展示工作区文件，如excel、txt文件卡片，可点击下载；
- 4、【重构】任务设置属性重构：
  -资源权限/resourcePermission：仅可查看、工作区内修改、完全权限；
  -运行模式/runMode：对话、Goal；
  -人机协同/collaborationMode：询问用户、自主决策（越界写入/命令自动拒绝，风险问题默认拒绝）；
- 5、【修复】定时任务：调度过期策略偶发失效问题修复，在电脑关机/软件停止等情况下，软件重启后主动进行任务触发过期检测，进行失败日志记录（忽略策略）或立即执行（立即执行策略）；
- 6、【修复】定时任务：任务触发时若任务配置非法，如供应商不存在，仍然会主动记录失败运行日志；
- 7、【强化】长期记忆：新增全局长期记忆开关控制记忆功能启用；新增长期记忆模块支持记忆内容管理，同时独立记忆数据存储；
- 8、【交互】会话发送队列：针对进行中会话，新提交内容进度会进入发送队列，当前会话完成后自动发送触发下一轮会话，提升操作效率；
- 9、【新增】笔记应用优化：笔记编辑器支持状态记录，支持前进/后退。
- 10、【强化】笔记编辑器主题：丰富完善主题样式，提升笔记交互体验（参考MarkText）；
- 11、【修复】会话耗时提示：初始提示“运行中，用时 0秒”改为“运行中，用时 1秒”，不要从0开始，避免误导用户；
- 12、【修复】会话异常终止判定修复：现状为累积5次异常终止，修复为连续5次异常才判定为异常终止；
- 13、【体验】UI体验优化：浮动提示框高度统一收紧；
- 14、【体验】主题设置：极简灰配色优化，全部配色色值与名称一致性优化，提升用户体验；
- 15、【升级】项目前后端依赖版本升级，提升稳定性和安全性；

**【云版（Web 服务端）】**

- 1、【重构】会话模型重构：收敛为Session/Message/Event，提升会话模型扩展性；会话状态信息实时感知，持久化至会话Session；
- 2、【新增】会话文件操作：会话时支持文件上传，默认上传位置为 项目区/tmp 下；
- 3、【新增】工作区文件管理：针对工作区文件提供检索预览，以及基础的维护管理能力；
- 4、【新增】会话文件预览：支持工作区预览、渲染文件，包括图文视频预览，以及excel、txt文件下载等，提升操作体验；
- 5、【新增】会话发送队列：针对进行中会话，新提交内容进度会进入发送队列，当前会话完成后自动发送触发下一轮会话，提升操作效率；
- 6、【体验】体验提升：
  - 修复：轮次步骤内容只在步骤内展示，不要错误展示在正文里；
  - 修复：会话耗时提示改为“运行中，用时 1秒”，从1秒开始避免误导用户；刷新页面耗时展示错乱问题修复；
  - 修复：输入消息和回复详细底部时间展示修复，当前输入消息会展示 0000。
  - 修复：Agent会话端左侧菜单自适应，移动/PC端切换自动折叠展开，移动端菜单展示遮罩及点击关闭，交互参考管理端；
- 7、【体验】会话区渲染优化：markdown渲染字体优化，修复表格内容展示字体不一问题，优化代码区域超长问题；
- 8、【完善】预设Agent：完善预设Agent，与Desk对齐；
- 9、【调整】Agent内置工具：调整为选填；
- 10、【新增】会话导航轨：会话工作区支持会话导航轨，以刻度形式展示多轮会话，提升操作体验；
- 11、【性能】首token耗时优化：优化Harness性能，禁用中间代理缓冲、保证首个事件立即下发，解决小概率下首token耗时长问题;
- 12、【修复】Spring-AI 2.1默认60s超时覆盖问题修复；

### v2.0.0 Release Notes[2026-12-14]

**【本地版（Desk 桌面端）】**

- 1、【新增】Bot助理：
  - 定位：一个拥有独立身份与长期记忆、能在授权边界内自主发起并持续推进任务、并对目标拆分与结果验收负责的常驻型个人助理实体。
  - 对比：Agent 是能力，Session 是一次会话，Schedule 是触发时机，Bot 是承载身份与记忆、长期负责的主体。能力在会话中被使用、按时机被触发，而长期负责的是 Bot。
- 2、【新增】Bot能力：
    - 任务委派监督：Bot是任务的委派方和监督者，自身不负责任务执行；通过新建会话分配给Agent执行任务，监督和验收Agent执行结果；
    - 长程任务驱动：Bot通过循环检测，持续驱动任务朝着目标推动执行；若任务失败、阻塞或中断等非预期情况，会主动发起会话，尝试修复或重新规划任务，同时会检测并避免死循环，直到任务完成或被终止；；
- 3、【新增】知识库：新增知识库能力，支持Markdown、Text、Word、PDF、PPT等丰富文档类型，支持文档自动解析与向量化检索；通过Agent关联绑定并在会话中检索使用，提升知识沉淀与复用能力；
- 4、【优化】权限拦截逻辑优化：写操作意图识别增强，降低人工介入频率提升操作体验；
- 5、【重构】会话步骤模型与渲染区重构：会话步骤模型统一为Message/Step/Event模型，会话过程、会话过程及会话轨迹渲染逻辑统一，提升可维护性和可扩展性；
- 6、【性能】会话隔离及性能优化：会话区域及工具面板渲染隔离，避免会话切换卡顿；同时限制并行渲染会话数量，避免会话过度导致内存占用过高；
- 7、【优化】升级兼容优化：识别系统模型变化时，在备份旧表初始化新表之后，主动尝试同步供应商模型表数据；
- 8、【优化】工具箱优化：JSON个格式化渲染优化，修复JSON树Key挤压问题；
- 9、【升级】项目前后端依赖版本升级，提升稳定性和安全性；

**【云版（Web 服务端）】**

- 1、【强化】知识库强化：引入Apache Tika扩展支持Word/PDF/PPT等格式文档解析与向量化，提升知识库的丰富性和可用性；
- 2、【新增】向量数据库扩展：支持 Milvus、Redis 等向量数据库，提供多种向量数据库的选择和配置；
- 3、【新增】权限管控：支持多档资源权限「仅可查看（工作区内读）、工作区内修改（工作区内读写）、完全权限（安全原因仅预留）」；同时，兜底保留统一的敏感操作拦截机制；
- 4、【重构】会话步骤模型与渲染区重构：会话步骤模型统一为Message/Step/Event模型，会话过程、会话过程及会话轨迹渲染逻辑统一，提升可维护性和可扩展性；
- 5、【优化】数据库连接池优化：数据库连接池配置优化，提升数据库连接稳定性和性能；
- 6、【修复】会话投放UI优化：会话标题区状态点更新逻辑优化，避免状态点不及时更新；
- 7、【优化】Docker镜像优化：Dockerfile启动参数优化，避免无法优雅停机；DockerCompose优化，支持非手动终止进程自动拉起；
- 8、【新增】工作区文件操作：支持会话工作区手动删除文件；

### v2.1.0 Release Notes[2026-12-20]

**【本地版（Desk 桌面端）】**

- 1、【多模态】模型会话支持图片：模型会话需要传递文件给LLM时，当会话模型支持多模态时，图片直接传递给LLM处理；其他情况下仅传递给LLM的相关文件路径，LLM借助工具处理；
- 2、【性能】会话性能强化：
  - 会话数据加载优化，进入会话仅查询加载正文数据，展开会话过程时异步加载步骤数据(event步骤非必要不查询)，避免一次性加载过多数据导致卡顿；
  - 会话数据存储优化，LLMData中观测属性request移除systemPrompt仅保留PI原始messages子属性；LLMData中观测属性request仅开始“开发者模式”才存储，关闭时置空；
  - SQLite 存储优化：启用增量空间回收，并限制 WAL 日志文件体积；重启、删除会话后，当数据库文件超过 256MB 时自动执行增量回收。
- 3、【工具】内置工具整合：文件及终端工具整合，仅保留read/write/edit/bash工具能力，清理冗余工具及指令，降低上下文占用；浏览器工具调整，整合重复工具能力，补充必要缺失功能，提升浏览器工具的完整性和可用性；
- 4、【新增】新增翻译应用：提供文本翻译能力，支持自定义模型、翻译语言、翻译风格等，同时支持自定义翻译偏好、术语表和补充要求等；
- 5、【Bot】Bot交互规范：发送任务时，生成相应完整任务及步骤信息；任务监督执行时，会话区浮动固定卡片、实时更新任务进展；任务完成时，汇总任务完整执行结果并闪烁消失卡片：
- 6、【Bot】Bot能力增强：
  - 项目会话打通：针对绑定项目支持新发起、查看、获取会话内容等，提升Bot会话统筹能力；
  - 会话状态感知：监听会话状态变更事件，提升任务感知实时性；
  - 任务Session复用：单任务针对同一项目复用Session，避免随任务造成会话激增；触发下个步骤会话执行时，将任务整体目标、历史步骤进展和新步骤要求等完整输入，保障信息完整传递；
  - Bot入口调整，从一级调整为应用中心可选应用，提升核心功能屏效；
- 7、【体验】UI体验规范统一：模型输入框优化，资源权限、模型、推理强度等下拉框选中项添加背景色；统一字号/等宽字体/圆角/控件尺寸/动效令牌与长文本tooltip、表格操作及空状态样式，提升主题文本对比度；
- 8、【体验】工具箱应用体验优化：工具箱支持模块级状态单例，各工具输入与结果在模块切换后持续保留；应用卡片按钮的视觉层级统一。
- 9、【升级】项目前后端依赖版本升级，提升稳定性和安全性；

**【云版（Web 服务端）】**

- 1、【性能】会话性能强化：
  - 会话数据加载优化，进入会话仅查询加载正文数据，展开会话过程时异步加载步骤数据(event步骤非必要不查询)，避免一次性加载过多数据导致卡顿；
  - 会话数据存储优化，LLMData中观测属性request移除systemPrompt仅保留messages子属性，SystemPrompt拼接在第一条message中（与Desk一致）；LLMData中观测属性request启用超长过滤，超过2000进行数据截断并append截断提示、并追加log记录；
- 2、【多模态】模型会话支持图片：模型会话需要传递文件给LLM时，当会话模型支持多模态时，图片直接传递给LLM处理；其他情况下仅传递给LLM的相关文件路径，LLM借助工具处理；
- 3、【强化】知识库：上传文档支持多文档选中上传，提升知识文档操作管理效率；
- 4、【工具】内置工具整合：文件及终端工具整合，仅保留read/write/edit/bash工具能力，清理冗余工具及指令，降低上下文占用；
- 5、【体验】会话UI优化：禁止手机端双击放大；工作栏展开状态下，菜单栏展开不遮挡工作栏；
- 6、【保障】Docker Compose优化：全部容器阶段支持停机后自动拉起，避免服务中断；
- 7、【稳定】长程任务工具保障：Tool工具调用限额调整，针对Spring AI工具调用限额参数调大，解决“Tool call limit (40) ”限制，避免长程任务中断；
- 8、【稳定】长程任务超时检测优化：新增生成活动心跳（过程事件节流续期、终态清除），超时收尾与未确认任务认领均跳过有心跳的在途任务，解决长程任务 30min 误判超时与 31min 被重复认领问题；
- 9、【稳定】SSE流程中断恢复：前端 SSE 自动续传且不再误杀后端生成，后端移除固定转发截止并按 DB 状态补发终态；未指定有效会话时保持新建会话首页；
- 10、【修复】MCP配置兼容性修复：MCP URL query 参数丢失问题修复，ISSUE-11；
- 11、【优化】MilvusVectorStore 构建优化：显示探测并指定嵌入模型维度，兜底指定默认维度，提升 MilvusVectorStore 构建健壮性；
- 12、【修复】AI应用平台退登优化：解决服务端登出异常阻断前端退出问题；

**MacOS 安装说明**：macOS 提示「文件损坏」并非实际损坏，而是安装软件未签名（没有开发者账号）。将安装软件拖入 /Applications 后，终端执行如下命令即可。
```
sudo xattr -rd com.apple.quarantine /Applications/XXL-AI-Desk.app
```

### v2.1.1 Release Notes[ING]

- 1、【ING】云版发布：支持多发布模式，匿名方式、账号密码方式；
- 2、【ING】容器加速：当前容器无Node环境，MCP加载慢，计划容器预装Node环境，提升MCP加载速度；
- 3、【ING】Bot能力增强：
  - 主动巡检保活强化：避免Bot任务非预期，主动推动任务朝着目标执行；同时会检测并避免死循环；
  - Bot过程信息丰富：展示Bot任务分配操作步骤；


### TODO LIST
- 1、Bot机器人：Super Agent 方案；桌面机器人，可在桌面悬浮窗中进行互动；体现工作状态，同步消息通知；
- 2、长程任务：Goal模式 方案；
  - 任务规划（定义）：任务目标 + 验收标准 + 动态规划步骤；
  - 任务执行（实例）：任务实例 + 当前步骤 + 进展；失败巡检，避免中断；循环检测，避免死循环；
- 3、【ING】应用中心：
  - 应用中心：设计应用统一契约（app.manifest），建设应用契约收集与应用注册能力；搭建应用宿主托管能力，提供路由挂载、i18n注册等能力，支持内部及动态外部应用托管注册；
  - 内置应用：丰富内置应用集合，基于统一契约简化开发；
  - 外部应用：提供应用开发规范及SKILL，支持外部应用开发及动态加载注册（安装路径下制定目录动态扫描、自动注册托管运行）；
- 4、多存储：
  - 云版：Mysql&Redis&Milvus or ALL-In-SQLite;
  - 本地：SQLite；
- 5、OpenAPI：云版，针对搭建的Agent提供OpenAPI接口能力，通过agentId + accessToken访问，便于集成到第三方系统应用（提供内置Agent对话能力，可用于功能调试或快速集成应用）。
- 6、云本结合：云版Saas模式 与 Desk版集成；复用 账号体系、Agent、SKILL、MCP、RAG、工具、模型等能力；Desk版可作为云版的客户端，支持本地Agent运行和云端Agent运行。
- 7、AI 能力增强：
  - WorkFlow 定义：工作流及 Agent/模型编排定义、执行与日志、分布式执行；
  - 知识库：多类型文档（Word / PDF / 图片）解析与向量化；
  - Agent 生图：文生图 / 图生图，支持集成多模型供应商；
  - Agent 生视频：文生视频 / 图生视频，支持集成多模型供应商；
  - Chat 对话增强：对话记忆控制、多模态输入；
- 8、可观测：支持Agent可观测，包括Session对话、工具/知识/记忆等Trace明细可观测等。
- 9、云&本功能对齐：

| 功能	     | 说明	                     | 云版	 | Desk |
|----------|--------------------------|------|------|
| Agent    | 指令、工具、rag	          | Yes  | Yes  |
| Skill    | 管理、发现	               | Yes	  | Yes  |
| Mcp	      | 管理、发现	               | Yes	  | Yes  |
| 工具	     | 文件、bash	               | Yes  | Yes  |
| Rag	      | 资料、知识向量化	         | Yes  | Yes   |
| 模型	     | 对话、内嵌	               | Yes  | Yes  |
| 项目	     | 项目、模式、文件	         | Yes  | Yes  |
| 会话	     | 消息、压缩，+文件		  | Yes    | Yes |
| 记忆	     | 长期记忆，		 | Yes访客xAgent   | Yes项目  |
| 定时任务	 | 任务		                | No | Yes  |

- 10、SKILL版本：SKILL支持版本管理，支持多版本内容管理和升级切换；
- 11、Computer Use；

## 八、其他

### 8.1 项目贡献
欢迎参与项目贡献！比如提交PR修复一个bug，或者新建 [Issue](https://github.com/xuxueli/xxl-ai/issues/) 讨论新特性或者变更。

### 8.2 用户接入登记
更多接入的公司，欢迎在 [登记地址](https://github.com/xuxueli/xxl-ai/issues/1 ) 登记，登记仅仅为了产品推广。

### 8.3 开源协议和版权
产品开源免费，并且将持续提供免费的社区技术支持。个人或企业内部可自由的接入和使用。

- Licensed under the GNU General Public License (GPL) v3.
- Copyright (c) 2015-present, xuxueli.

---
### 捐赠
无论金额多少都足够表达您这份心意，非常感谢 ：）      [前往捐赠](https://www.xuxueli.com/page/donate.html )_
