---
name: openspec-claude
description: Use OpenSpec with Claude Code for spec-driven development. Trigger when user wants to use OpenSpec workflow with Claude Code as the AI assistant.
---

# OpenSpec + Claude Code 完整工作流

> ⚠️ **重要区别**：本 Skill 指导如何**真正调用 Claude API** 生成规范文档，而非手动编写。

## 快速开始

```bash
# 1. 确保 Claude API 已配置
export OPENROUTER_API_KEY=sk-or-v1-...
export HTTPS_PROXY=http://your-proxy:port  # 如果需要

# 2. 初始化 OpenSpec
openspec init --tools claude

# 3. 创建变更
openspec new change "feature-name"

# 4. 使用 Claude 生成文档（真正 API 调用）
# 通过 /opsx:propose 命令或手动调用 API
```

## 真实使用 vs 模拟编写

| 方式 | 说明 | 适用场景 |
|------|------|----------|
| **真实 API 调用** | 每次生成 artifact 都调用 Claude API | 正式项目，需要完整规范 |
| **手动编写** | 用户或 AI 手动创建 markdown 文件 | 快速原型，简单项目 |

### 真实 API 调用的特征
- ✅ 有网络延迟（每个 artifact 2-10 秒）
- ✅ 内容风格是 Claude 的（可能有意外功能建议）
- ✅ 生成日志可见（curl 或 Claude CLI 输出）
- ✅ 内容更详细完整（Claude 会补充细节）

### 手动编写的特征
- ⚡ 立即完成
- 📝 风格一致（同一个 AI）
- 🎯 完全可控（按预期格式）
- ⚠️ 可能遗漏细节

## 完整工作流程（真实 API 版）

### Phase 1: 生成 Proposal

**方法 A：使用 curl 直接调用 OpenRouter**
```bash
curl -s https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "anthropic/claude-3-5-sonnet",
    "messages": [
      {"role": "system", "content": "You are a technical writer."},
      {"role": "user", "content": "Create an OpenSpec proposal for [feature]. Include: Why, What Changes, Capabilities, Impact."}
    ],
    "temperature": 0.7,
    "max_tokens": 1500
  }' | python3 -c "import sys,json; print(json.load(sys.stdin)['choices'][0]['message']['content'])"
```

**方法 B：使用 Claude CLI（如果已登录）**
```bash
claude -p "Write an OpenSpec proposal for [feature]..."
```

**输出保存到**：`openspec/changes/<name>/proposal.md`

### Phase 2: 生成 Specs（每个 capability 一次调用）

```bash
# 为每个 capability 调用一次 API
for capability in task-management local-storage responsive-ui; do
  curl -s https://openrouter.ai/api/v1/chat/completions \
    -H "Authorization: Bearer $OPENROUTER_API_KEY" \
    -d "{
      \"model\": \"anthropic/claude-3-5-sonnet\",
      \"messages\": [
        {\"role\": \"user\", \"content\": \"Write spec.md for $capability capability. Use Given/When/Then format.\"}
      ]
    }" | python3 -c "import sys,json; open('specs/$capability/spec.md','w').write(json.load(sys.stdin)['choices'][0]['message']['content'])"
done
```

### Phase 3: 生成 Design

```bash
curl -s https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -d '{
    "model": "anthropic/claude-3-5-sonnet",
    "messages": [
      {"role": "user", "content": "Write design.md based on proposal.md and specs/. Include: Context, Goals/Non-Goals, Decisions, Risks."}
    ]
  }' | python3 -c "import sys,json; open('design.md','w').write(json.load(sys.stdin)['choices'][0]['message']['content'])"
```

### Phase 4: 生成 Tasks

```bash
curl -s https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -d '{
    "model": "anthropic/claude-3-5-sonnet",
    "messages": [
      {"role": "user", "content": "Create tasks.md checklist based on specs/ and design.md. Use - [ ] format. Group by category."}
    ]
  }' | python3 -c "import sys,json; open('tasks.md','w').write(json.load(sys.stdin)['choices'][0]['message']['content'])"
```

## API 调用统计

完整生成一个变更的所有 artifacts 需要：
- **1 次** - proposal
- **N 次** - specs（每个 capability 1 次）
- **1 次** - design
- **1 次** - tasks

**总计：3 + N 次 API 调用**（N = capability 数量）

示例：4 个 capabilities = **7 次 API 调用**

## 成本估算

使用 Claude 3.5 Sonnet via OpenRouter：
- 每个 artifact 约 500-1500 tokens
- 平均成本：$0.01-0.03  per artifact
- 完整变更（7 artifacts）：约 $0.07-0.21

## 常见问题和解决方案

### Q: API 返回错误 "model not found"
**A**: 检查模型 ID 格式。正确格式：`anthropic/claude-3-5-sonnet`

### Q: 生成内容格式不对
**A**: 在 prompt 中明确要求格式：
```
"Use OpenSpec format with sections: ## Why, ## What Changes, ## Capabilities, ## Impact"
```

### Q: 生成太慢
**A**: 
- 检查网络/代理设置
- 减少 max_tokens
- 使用流式响应（stream: true）

### Q: 如何验证是真实 API 调用？
**A**: 
1. 查看网络活动（有延迟）
2. 检查内容风格（Claude 特有的表达）
3. 查看生成日志（curl 输出）
4. 对比手动编写（风格不同）

## 最佳实践

### 1. 缓存生成的内容
```bash
# 保存 API 响应，避免重复调用
curl ... | tee /tmp/claude_response.json | python3 ...
```

### 2. 使用一致的 prompt 模板
创建 `prompts/` 目录存放常用 prompt：
```
prompts/
├── proposal.txt
├── spec.txt
├── design.txt
└── tasks.txt
```

### 3. 批量生成脚本
创建 `generate-artifacts.sh`：
```bash
#!/bin/bash
CHANGE_NAME=$1
API_KEY=$OPENROUTER_API_KEY

# Generate proposal
curl ... > openspec/changes/$CHANGE_NAME/proposal.md

# Generate specs
for cap in task-management local-storage ...; do
  curl ... > openspec/changes/$CHANGE_NAME/specs/$cap/spec.md
done

# Generate design & tasks
curl ... > openspec/changes/$CHANGE_NAME/design.md
curl ... > openspec/changes/$CHANGE_NAME/tasks.md
```

### 4. 版本控制 API 调用
在 Git 提交中记录 API 调用信息：
```bash
git commit -m "Generate artifacts with Claude API

- Model: anthropic/claude-3-5-sonnet
- API Calls: 7
- Total Tokens: ~8000
- Cost: ~$0.15"
```

## 与 Spec-Kit 的对比

| 特性 | Spec-Kit | OpenSpec |
|------|----------|----------|
| **Phase 锁定** | 严格（必须按顺序） | 流体（随时编辑） |
| **Artifacts** | 固定 4 个 | 按 schema 定义 |
| **AI 集成** | 内置 | 通过 skills/commands |
| **工具支持** | Claude Code | 20+ 工具 |
| **自定义** | 较难 | 容易（schema.yaml） |
| **Workflow** | 阶段式 | 动作式 |

## 进阶技巧

### 自定义 Schema
```bash
# 创建自定义工作流
openspec schema init my-workflow

# 编辑 schema.yaml
cat > openspec/schemas/my-workflow/schema.yaml << 'EOF'
name: my-workflow
artifacts:
  - id: research
    generates: research.md
    requires: []
  - id: proposal
    generates: proposal.md
    requires: [research]
  - id: implementation
    generates: implementation.md
    requires: [proposal]
EOF
```

### 扩展 Commands
```bash
# 启用扩展工作流
openspec config set profile expanded
openspec update

# 新增 commands: new, continue, ff, verify, sync, bulk-archive, onboard
```

## 相关链接

- OpenSpec GitHub: https://github.com/Fission-AI/OpenSpec
- OpenRouter Docs: https://openrouter.ai/docs
- Claude 3.5 Sonnet: https://www.anthropic.com/claude-3-5-sonnet
- 本 Skill GitHub: https://github.com/gengpo/openspec-claude-skill

---

**记住**：真正的价值在于**规范驱动**的过程，而不是文档本身。无论是 API 生成还是手动编写，清晰的需求和架构思考才是关键。
