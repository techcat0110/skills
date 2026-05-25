# AI Coding: Go + Frontend

面向 Go 后端、现代前端和全栈 API 联调的 AI coding skill。它让 Codex、Claude Code 等编码代理在实现、调试、重构、评审和测试时，按资深 Go + Frontend 工程师的工作流行动。

## 适用场景

- Go/Golang 后端、Web API、服务、CLI、数据库、并发和性能敏感路径
- React、Vue、Svelte、Next、Nuxt、Vite 等前端项目
- TypeScript/JavaScript UI、CSS、浏览器性能、可访问性和交互状态
- Go 服务与前端应用之间的请求/响应契约、错误格式、认证、缓存和配置联调
- 代码评审中识别正确性、数据竞争、API 兼容性、安全、可访问性和测试缺口

## Skill 内容

```text
ai-coding-go-frontend/
├─ SKILL.md
├─ agents/
│  └─ openai.yaml
└─ references/
   ├─ frontend.md
   └─ go.md
```

- `SKILL.md`：核心触发描述、工作流、验证规则和全栈契约规则。
- `references/go.md`：Go 包设计、HTTP/gRPC、数据库、并发、性能、观测和测试参考。
- `references/frontend.md`：前端框架、TypeScript、状态管理、API 集成、UX、可访问性、性能和安全参考。
- `agents/openai.yaml`：面向 OpenAI/Codex 界面的展示名称、简介和默认 prompt。

## 推荐触发语

```text
Use $ai-coding-go-frontend to implement a Go/API or frontend change with focused tests and validation.
```

也可以在任务中直接描述：

```text
使用 ai-coding-go-frontend 帮我重构这个 Go API，并同步前端调用和测试。
```

## 收集信息

- Name: `ai-coding-go-frontend`
- Display name: `AI Go + Frontend Coding`
- Short description: `Expert Go and frontend workflow for AI coding agents`
- Category: `code`
- Main file: `SKILL.md`

