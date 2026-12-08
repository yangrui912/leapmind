# LeapMind - AI 教育平台

面向未来的 AI 互动教育产品，支持 PPT 智能课件生成、AI 语音讲解、实时互动问答。

## 📂 项目结构

| 目录 | 技术栈 | 说明 |
|------|--------|------|
| [aitutor-frontend](aitutor-frontend/) | React + Vite | 前端界面 |
| [aitutor-backend-java](aitutor-backend-java/) | Spring Boot 3 + MyBatis-Plus | Java 后端主服务 |
| [aitutor-backend-python](aitutor-backend-python/) | FastAPI + Python | Python AI 服务 |

## 🚀 快速启动

### 1. Java 后端

**前置要求**：JDK 17+、Maven 3.9+、MySQL 8.0

```bash
cd aitutor-backend-java
# 需要本地 MySQL，先创建数据库
# CREATE DATABASE IF NOT EXISTS `leapmind-voice` DEFAULT CHARSET utf8mb4;
# Flyway 会自动建表
mvn spring-boot:run
```

启动后访问：
- 后端地址：http://localhost:8080
- **API 文档 (Knife4j)**：http://localhost:8080/doc.html

### 2. 前端

**前置要求**：Node.js 18+

```bash
cd aitutor-frontend
npm install
npm run dev
```

启动后访问：http://localhost:5173

### 3. Python AI 服务

**前置要求**：Python 3.11+、uv

```bash
# 安装 uv（Python 包管理器）
pip install uv

cd aitutor-backend-python

# 配置环境变量（首次运行必须）
cp .env.example .env
# 编辑 .env，至少填写一个 AI Provider 的 API Key（如 OPENAI_API_KEY）

# 安装依赖
uv sync

# 启动服务
python run.py
```

启动后访问：
- Web 界面：http://localhost:8000/web
- API 文档：http://localhost:8000/docs

> ⚠️ Python 服务依赖较重（torch、transformers 等），首次 `uv sync` 可能需要较长时间。如不需要 AI PPT 生成功能，可暂不启动。

### 服务端口汇总

| 服务 | 端口 | 文档地址 |
|------|------|----------|
| Java 后端 | 8080 | http://localhost:8080/doc.html |
| Python AI | 8000 | http://localhost:8000/docs |
| React 前端 | 5173 | http://localhost:5173 |

### 平台默认 AI 和自定义 AI

主站的备课生成与课堂文字追问支持平台默认 AI。将下面三个变量设在 Java 和 Python 服务的运行环境，填齐后重启服务。地址使用 OpenAI 兼容接口的基础地址，通常以 `/v1` 结尾。令牌由部署端保管。

```dotenv
AI_PLATFORM_BASE_URL=
AI_PLATFORM_MODEL=
AI_PLATFORM_API_KEY=
```

用户在「AI 服务配置」中保存有效的自定义设置时，优先使用自定义模型。自定义入口沿用 Java 的 `AI_PROXY_USER_CONFIG_ENABLED` 和 `AI_PROXY_ALLOWED_HOSTS` 配置。平台变量留空时，Java 和 Python 继续读取已有的 DashScope 和 LandPPT 默认模型配置。如果当前功能没有可用模型，页面会提示平台 AI 未启用。

用户登录后通过 Java 网关调用备课生成接口。部署时将 Python 备课接口保留在服务内网，由 Java 转发。

本地可以用 OpenAI 兼容的模拟服务和测试令牌验收。让 Java 和 Python 连接模拟服务，备课的消息请求需要返回可解析的课件 JSON，课堂对话的请求需要返回流式文本。

1. 清除浏览器中的自定义 AI 设置。进入「备课」，打开已有备课记录并点「生成PPT」。预期看到生成的课件，并在模拟服务中看到对应请求。
2. 从已有 PPT 点「开始讲课」，在课堂对话区发送文字问题。预期收到模拟服务的流式回答。
3. 在已启用自定义配置的环境下，保存另一个可访问的测试服务，再各操作一次。预期命中自定义服务。换一条课堂问题，便于辨认两次请求。
4. 清除自定义设置，在测试环境留空平台配置及原有默认模型凭据后重启服务。重复前两步，预期看到平台 AI 未启用的提示。


