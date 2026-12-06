# AIOps Agent

面向 Spring 微服务的故障诊断 Agent：读取日志、指标、慢 SQL、缓存和 MQ 状态，定位根因并给出处置建议，写操作必须人工审批。

## 目标

- 2027 暑期实习简历项目（Java 后端 + AI 应用）
- 8 周完成 MVP：Agent 循环 + 诊断工具 + runbook 检索 + 审批/审计 + 评测

## 技术栈

- Java 21 / Spring Boot 3 / Spring AI
- MySQL 8 / Redis 7 / RocketMQ 5.3
- Docker Compose 管理本地依赖

## 本地依赖

共享开发栈在 `D:\docker\infra`，不在本仓库内：

| 服务 | 地址 | 账号 |
|---|---|---|
| MySQL | `127.0.0.1:3307` | `aiops` / `aiops123`，库 `aiops` |
| Redis | `127.0.0.1:6380` | 密码 `aiops123` |
| RocketMQ Namesrv | `127.0.0.1:9876` | 无 |
| RocketMQ Broker | `127.0.0.1:10911` | 无 |

```bash
docker compose -f D:\docker\infra\docker-compose.yml up -d
```

## 目录结构

```
aiops-agent/
├─ docs/
│  └─ learning-plan.md     # 8 周学习与开发清单
├─ src/                    # 待补充：Spring Boot 工程
├─ .gitignore
└─ README.md
```

## 计划

见 [docs/learning-plan.md](docs/learning-plan.md)。

## 进度

- [x] 本地依赖（MySQL / Redis / RocketMQ）
- [ ] W1：Python 最小集 + learn-claude-code s01–s03 + demo 服务骨架
- [ ] W2：Spring AI tool calling + 第一次 Agent 诊断
- [ ] W3：8 个诊断工具 + 4 类故障注入
- [ ] W4：runbook 检索 + 证据链
- [ ] W5：权限 / 审批 / 审计
- [ ] W6：20 个场景评测
- [ ] W7：演示与 MCP
- [ ] W8：文档 / 简历 / 面试题
