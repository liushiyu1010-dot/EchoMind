# EchoMind

EchoMind 是一个面向客服与运营场景的智能服务示例仓库，包含 Python 和 Java 两套后端实现，以及一个可切换后端的 Vue 前端。系统围绕多 Agent 路由、知识检索、对话记忆、技能配置和运行监控组织服务流程。

> **来源与许可说明**：本仓库以快照形式导入源码，提交历史未包含源项目更早的开发记录。仓库根目录目前没有 `LICENSE` 文件。公开仓库本身不会自动授予他人复制、修改或再发布代码的许可。请按权利人的授权补充准确的作者、贡献和许可信息。可参考 [GitHub 关于为仓库添加许可证的说明](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)。

## 项目组成

| 目录 | 内容 | 主要入口 |
| --- | --- | --- |
| [`EchoMind/`](EchoMind/) | Python 后端，提供对话、意图识别、Agent 编排、知识检索、记忆、监控与评测 | `api/main.py` |
| [`EchoMindJava/`](EchoMindJava/) | Java/Spring 后端，提供相近的客服主流程和独立的 Java 实现 | `src/main/java/com/echomind/EchoMindJavaApplication.java` |
| [`EchoMindFrontend/`](EchoMindFrontend/) | Vue 单页应用，可连接 Python 或 Java 后端 | `src/main.js` |
| [`docs/`](docs/) | 架构图、流程图和项目说明文档 | [`文档中心`](docs/文档中心.md) |

Python 与 Java 后端的功能有重合，但存储和部分检索实现不同。Python 版本以 ChromaDB 作为知识与长期记忆相关的向量存储；Java 版本的当前知识库和长期记忆主要保存在 JSON 文件中，并使用本地混合检索实现。请按具体目录的说明了解各自差异。

## 功能概览

- **对话接口**：接收用户消息和会话信息，返回客服回复及路由、耗时等结果。
- **意图识别与 Agent 路由**：根据用户请求分配通用客服、技术支持或账单支持等处理逻辑。
- **知识库检索与导入**：提供检索、文档添加和文件上传接口，供客服回答参考。
- **对话记忆**：结合会话上下文和持久化存储支持多轮交互。各后端的存储实现不同。
- **技能配置**：从 `skills/` 目录加载客服规则，支持查询和重新加载。
- **监控和评测**：提供运行状态、指标和评测接口。实际支持的指标以所选后端为准。
- **前端调试界面**：可以选择 Python 或 Java 后端，检查健康状态、发送对话和使用知识库相关功能。

## 架构概览

![EchoMind 总体架构图](docs/assets/architecture/01-overall-architecture.svg)

典型请求流程如下：

```text
Vue 前端或 API 客户端
        |
        v
Python FastAPI 或 Java Spring Boot
        |
        +--> 读取会话记忆
        +--> 识别意图并选择 Agent
        +--> 按需要检索知识库
        +--> 调用已配置的语言模型
        +--> 返回回复并更新记忆、监控数据
```

## 技术栈

| 部分 | 主要技术 |
| --- | --- |
| Python 后端 | Python 3.12、FastAPI、Uvicorn、Pydantic、Anthropic SDK、Redis、ChromaDB、Prometheus Client |
| Java 后端 | Java 21、Spring Boot 3.5、Spring AI、LangChain4j、Spring Data Redis、Micrometer、Prometheus |
| 前端 | Vue 3、Vite 7、JavaScript ES Modules |
| 本地编排 | Docker、Docker Compose、Nginx |
| 文档和图示 | Markdown、SVG、PNG |

Python 的固定依赖版本记录在 [`EchoMind/requirements.txt`](EchoMind/requirements.txt)。Java 版本和依赖由 [`EchoMindJava/pom.xml`](EchoMindJava/pom.xml) 管理。前端依赖由 [`EchoMindFrontend/package.json`](EchoMindFrontend/package.json) 和 `package-lock.json` 管理。

## 环境要求

### 运行整套 Docker Compose

- Docker Desktop 或 Docker Engine
- Docker Compose v2
- 可访问 Docker 镜像仓库和 Maven、npm 等构建依赖源的网络
- 至少一个可用模型服务的 API Key
- 完整栈默认需要主机端口 `80`、`5174`、`8000`、`8001` 和 `8080` 未被其他程序占用。只运行前端或单个后端时，端口需求会相应减少。

### 分别开发各组件

- Python 后端：Python 3.12。Redis 和 ChromaDB 需要单独启动或通过该目录的 Compose 文件启动。
- Java 后端：JDK 21。仓库提供 Maven Wrapper。
- 前端：Node.js 22 及 npm。

## 快速启动完整应用

完整栈 Compose 文件位于 `EchoMindFrontend/`。从仓库根目录执行：

```bash
docker compose -f EchoMindFrontend/docker-compose.yml up -d --build
```

首次构建需要下载基础镜像和项目依赖。构建完成后查看容器状态：

```bash
docker compose -f EchoMindFrontend/docker-compose.yml ps
```

查看服务日志：

```bash
docker compose -f EchoMindFrontend/docker-compose.yml logs -f
```

访问入口：

| 服务 | 默认地址 |
| --- | --- |
| Nginx 统一入口和前端 | <http://localhost/> |
| Vue 前端容器直连端口 | <http://localhost:5174/> |
| Python API | <http://localhost:8000/> |
| Java API | <http://localhost:8080/> |
| ChromaDB | <http://localhost:8001/> |

前端会经由统一入口访问 Python 和 Java 服务。打开页面后选择需要调试的后端。

Redis 在完整栈 Compose 中只加入内部 Docker 网络，没有发布宿主机端口。若改用 `EchoMind/docker-compose.yml` 或 `EchoMindJava/docker-compose.yml` 单独启动后端，请以对应文件中的端口映射为准。

停止服务：

```bash
docker compose -f EchoMindFrontend/docker-compose.yml down
```

需要同时清除 Compose 命名卷中的数据时才使用 `down -v`，该操作会删除对应卷内的数据。

## 模型和环境变量

完整栈配置由 Compose 从环境变量读取。建议在 `EchoMindFrontend/` 下创建本地 `.env` 文件，并且不要提交到 Git：

```dotenv
ANTHROPIC_API_KEY=填写你自己的密钥
ANTHROPIC_BASE_URL=https://api.anthropic.com
ANTHROPIC_MODEL=claude-3-5-sonnet-20241022

DEEPSEEK_API_KEY=
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-chat
SPRING_PROFILES_ACTIVE=anthropic

REDIS_PASSWORD=请设置足够长且唯一的随机密码
FRONTEND_PORT=5174
```

Java 后端通过 `SPRING_PROFILES_ACTIVE` 选择模型配置。将其设为 `deepseek` 时填写 DeepSeek Key，将其设为 `anthropic` 时填写 Anthropic Key。Python 后端使用 Anthropic SDK，也可按其配置接入兼容 Anthropic API 的服务。具体变量和行为请以各目录的 README、Compose 文件和应用配置为准。

**安全提醒**：当前多个 Compose 文件把 `echomind123` 作为 Redis 密码的默认值。它是公开的弱默认配置，不是可以继续用于公网部署的安全凭据。运行前应显式设置唯一的 `REDIS_PASSWORD`，并避免把 Redis 端口直接暴露到不可信网络。不要在 issue、截图或提交记录中发布真实 API Key、密码或生产数据。

## 本地开发

### 前端

```bash
cd EchoMindFrontend
npm ci
npm run dev
```

默认开发地址为 <http://localhost:5173/>。Vite 代理将 `/api/python` 转发到 `http://localhost:8000`，将 `/api/java` 转发到 `http://localhost:8080`。后端需自行启动。

构建静态资源：

```bash
npm run build
```

### Python 后端

```bash
cd EchoMind
python -m venv .venv
```

激活虚拟环境后安装依赖：

```bash
python -m pip install -r requirements.txt
```

在启动前配置模型 Key 和后端依赖地址，然后启动 API：

```bash
python -m uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
```

Python 目录的 README 提到 `.env.example`，但当前仓库中没有该文件。需要自行创建本地 `.env` 或通过进程环境变量提供配置。

### Java 后端

切换到 `EchoMindJava/`，先配置模型和 Redis 相关环境变量。macOS/Linux：

```bash
cd EchoMindJava
./mvnw spring-boot:run
```

Windows PowerShell：

```powershell
Set-Location EchoMindJava
$env:SPRING_PROFILES_ACTIVE = "anthropic"
$env:ANTHROPIC_API_KEY = "填写你自己的密钥"
& "$PWD/mvnw.cmd" spring-boot:run
```

Java 后端默认监听 `8080`。如果使用本地方式运行，还需按应用配置启动 Redis。Docker 启动方式可参考 [`EchoMindJava/README.md`](EchoMindJava/README.md)。

## API 入口

两个后端提供相近的主要接口，具体请求字段和响应字段可能存在差异。

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| `GET` | `/health` | 健康检查 |
| `POST` | `/chat` | 发送客服对话 |
| `POST` | `/search` | 检索知识库 |
| `POST` | `/knowledge/add` | 添加知识库内容 |
| `POST` | `/knowledge/upload` | 上传知识文件 |
| `GET` | `/knowledge/stats` | 查看知识库统计 |
| `GET` | `/skills` | 查看已加载的技能 |
| `POST` | `/skills/reload` | 重新加载技能配置 |
| `GET` | `/monitor` | 查看监控摘要 |
| `POST` | `/eval/run` | 运行评测 |

接口文档：

- Python Swagger UI：<http://localhost:8000/docs>
- Java Swagger UI：<http://localhost:8080/docs>
- Java OpenAPI JSON：<http://localhost:8080/v3/api-docs>

## 测试与检查

Python 目录包含 pytest 测试。`pytest` 没有包含在固定运行依赖中，需要单独安装：

```bash
cd EchoMind
python -m pip install -r requirements.txt
python -m pip install pytest
python -m pytest tests -q
```

前端可检查生产构建：

```bash
cd EchoMindFrontend
npm ci
npm run build
```

当前仓库没有 Java `src/test` 测试目录，前端也没有配置独立的 `test` 脚本。以上命令仅覆盖仓库中实际存在的测试与构建入口。

## 文档导航

- [文档中心](docs/文档中心.md)
- [总体架构图](docs/架构图.md)
- [业务流程说明](docs/业务流程说明.md)
- [技术亮点](docs/技术亮点.md)
- [重点代码](docs/重点代码.md)
- [完整使用指南](docs/完整使用指南.md)
- [场景扩展指南](docs/EchoMind%20场景扩展指南.md)
- [Python 后端说明](EchoMind/README.md)
- [Java 后端说明](EchoMindJava/README.md)
- [前端说明](EchoMindFrontend/README.md)

## 数据与仓库安全

- 将 `.env`、API Key、访问令牌、私钥、真实用户对话和生产数据保留在本地安全位置。
- Redis 和 ChromaDB 中可能包含对话或知识数据。对外部署前应规划鉴权、网络访问控制、备份和数据保留策略。
- 本仓库没有提供适用于所有部署环境的生产安全基线。Docker Compose 示例适合本地开发和功能演示，公开部署前应逐项审查端口、密码、持久化卷和代理配置。
- 发现密钥被提交后，应先撤销或轮换密钥，再清理仓库中的副本。仅删除文件不会使已提交的密钥失效。
