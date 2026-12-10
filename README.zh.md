# Auto-Bidder 平台（自主 AI 投标与采购系统）🤖

[English](./README.md) | **中文**

一个 AI 驱动的自动投标平台，通过基于 RAG 的知识检索与 AI 提案生成，把撰写提案的时间从 30 分钟缩短到 2 分钟。

这是一套自主多智能体系统，持续监控采购机会、评估投标匹配度、生成提案内容，并管理提交流程。为企业采购方与供应商降低竞争性投标中的人工开销。

**服务：** 招标监控、匹配评分、提案生成、提交自动化、支出分析

**亮点：**
- 多智能体系统：协同工作的自主智能体
- 实时决策：数秒内完成投标 / 不投标判断
- 提案撰写：LLM 生成内容
- 契合 ISC：具备政府采购潜力

## 🎬 Auto-Bidder 解说视频

[![观看 Auto-Bidder 解说视频](./assets/images/autobidder-zh-poster.jpg)](https://pub-8cdcaca0d65340d2a1b31590b3571f34.r2.dev/auto-bidder/autobidder-zh-master.mp4)

*72 秒中文版（1080p）。想看其他版本？*

▶️ [英文版（74 秒）](https://pub-8cdcaca0d65340d2a1b31590b3571f34.r2.dev/auto-bidder/autobidder-v2.mp4) • ▶️ [英文原版（90 秒）](https://pub-8cdcaca0d65340d2a1b31590b3571f34.r2.dev/auto-bidder/auto-bidder-explainer.mp4) • 📄 [English README](./README.md)

## 📸 界面截图与预览

<div align="center">

### 仪表盘总览
![Dashboard](./assets/images/dashboard.png)
*主仪表盘，展示进行中的项目与关键指标*

### 项目管理
![Projects](./assets/images/projects.png)
*浏览并跟踪你正在投标的职位*

### <span style="color:#b45309; font-weight:800;">生成提案（核心功能）</span>
![Generate Proposal](./assets/images/generate-proposal.png)
*<span style="color:#92400e; font-weight:700;">Auto-Bidder 的标志性功能：</span> <span style="font-weight:600;">AI 将每个项目的要求与你的作品集、经验和优势融合，为每位客户在约 1 分钟内打造最匹配的提案，然后自动整理成可直接通过邮件发送给客户的格式，并将项目推进到投标阶段 1，立即启动投标流程。</span>*

### 提案
![Proposals](./assets/images/proposals.png)
*AI 提案生成，支持 RAG、结构化职位上下文与一键邮件发送*

### 知识库
![Knowledge Base](./assets/images/knowledge-base.png)
*上传作品集文档、案例研究与团队简介，作为 AI 上下文*

### AI 策略
![Strategies](./assets/images/strategies.png)
*为不同提案语气创建可复用的 AI 提示词模板*

### 关键词管理
![Keywords](./assets/images/keywords.png)
*筛选职位，并在 AI 生成的提案中突出你的技能*

### 分析仪表盘
![Analytics](./assets/images/analytics.png)
*绩效分析、中标率跟踪与节省时间指标*

### 设置
![Settings](./assets/images/settings.png)
*账户偏好与应用配置*

</div>

## 🎯 核心功能

- **🔍 职位发现** — 从 HuggingFace 数据集导入职位，自动化 ETL
- **📚 知识库** — 上传作品集文档，为 RAG 提供上下文（ChromaDB + LangChain）
- **🤖 AI 提案** — 使用 GPT-4 / DeepSeek 在 60 秒内生成个性化提案
- **📧 邮件投递** — 从已验证域名自动发送 HTML 邮件，并通过 BCC 归档
- **🎯 智能策略** — 可复用的 AI 提示词模板，适配不同语气
- **🔑 关键词过滤** — 筛选职位，并在提案中突出你的技能
- **📊 分析** — 跟踪中标率、绩效指标与节省时间

**快速流程：** 发现职位 → 上传作品集 → 生成 AI 提案 → 通过邮件提交

📄 [详细工作流文档](./docs/diagrams/workflow-diagram.md) | [邮件系统指南](./docs/email-system.md)

## 🏗️ 技术栈

**前端：** Next.js 15 • React 19 • TypeScript • TailwindCSS 4 • shadcn/ui • TanStack Query

**后端：** FastAPI • PostgreSQL • ChromaDB • LangChain • OpenAI/DeepSeek • JWT 认证 • Resend（邮件）

**基础设施：** Docker Compose • Vercel • Railway

📄 [架构文档](./docs/diagrams/architecture-diagram.md)

## 🚀 快速开始

**环境要求：** Node.js 20+ • Python 3.11+ • Docker • `make`

```bash
# 一次性初始化
cp backend/.env.example backend/.env          # 配置环境变量
cp frontend/.env.example frontend/.env.local

# 启动全部服务
make infra-up                                 # 启动 PostgreSQL + ChromaDB
make install                                  # 安装所有依赖
make dev                                      # 运行后端（:5555）与前端（:5556）
```

**或手动配置：**
```bash
docker-compose up -d

# 前端
cd frontend && npm install && cp .env.example .env.local
npm run dev  # http://localhost:5556

# 后端
cd backend && python3 -m venv venv && venv/bin/pip install -r requirements.txt && cp .env.example .env
# 编辑 .env：添加 JWT_SECRET、OPENAI_API_KEY/DEEPSEEK_API_KEY、RESEND_API_KEY
venv/bin/uvicorn app.main:app --reload --port 5555
```

**必需的环境变量：** `JWT_SECRET` • `OPENAI_API_KEY` 或 `DEEPSEEK_API_KEY` • `RESEND_API_KEY` • `DATABASE_URL`

> 💡 **Makefile：** 运行 `make help` 查看所有可用命令，或参阅 [docs/makefile-commands.md](docs/makefile-commands.md)。

📄 [部署指南](./docs/setup.md) | [邮件配置](./docs/email-system.md)

## 🔐 安全

**JWT 认证**，使用 bcrypt 加密密码，令牌 30 天过期，并配合安全的密钥管理。

📄 [部署指南](./docs/setup.md) | [认证流程图](./docs/diagrams/auth-flow-diagram.md)

## 📚 文档

> 项目文档目前以英文撰写。

| 指南 | 说明 |
|-------|-------------|
| [部署与配置](./docs/setup.md) | 快速开始、认证、ChromaDB 与 Railway 部署 |
| [用户指南](./docs/user-guides.md) | 如何使用本平台 |
| [提案](./docs/proposals.md) | 提案工作流与 AI 生成 |
| [邮件系统](./docs/email-system.md) | 邮件配置与故障排查 |
| [配置](./docs/configuration.md) | 关键词、策略与设置 |
| [架构](./docs/diagrams/) | 系统架构图 |

📄 [完整文档索引](./docs/README.md)

## 🚢 部署

**前端：** Vercel • **后端：** Railway/Fly.io • **数据库：** PostgreSQL

📄 [部署指南](./docs/setup.md#railway-deployment)

## 📄 许可证

[MIT License](./LICENSE)

## 🔗 相关链接

- [文档](./docs/README.md)

---

**由 Auto Bidder 团队用 ❤️ 打造**
