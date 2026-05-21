# Archon Team Dev — 定制版

基于 [Archon](https://archon.diy) 的定制版本，主要改动：

## 1. 换用 DeepSeek V4 Pro

删掉了所有内置 workflow 的 model 硬编码（`opus[1m]`、`sonnet`、`haiku`），改用 `~/.claude/settings.json` 中的默认模型。配置指向 DeepSeek 的原生 Anthropic 兼容 API（`https://api.deepseek.com/anthropic`），比 Claude Sonnet 便宜很多。

## 2. 新增 4 个角色命令

| 命令 | 角色 | 职责 |
|------|------|------|
| `archon-pm-agent` | 产品经理 | 写PRD，含用户故事和验收标准 |
| `archon-architect-agent` | 架构师 | 系统设计、数据模型、接口定义 |
| `archon-test-agent` | 测试工程师 | 按PRD+架构定测试范围，OWASP安全验证 |
| `archon-ops-agent` | 运维工程师 | CI/CD、部署、监控 |

## 3. 编排工作流 `archon-team-dev`

一条龙跑完 6 个角色的完整开发流程，含反馈循环：

```
PM写PRD → 架构师设计 → (有问题回PM改) → Dev实现 → Test验证
                                                          ↓
                                             Test不过→回Dev修(最多3次)
                                             ↓
                                        Ops部署 → PM汇总汇报
```

### 用法

```bash
cd /你的项目目录
archon workflow run archon-team-dev "加个用户登录功能" --no-worktree
```

### 构建

```bash
# 重新生成内置配置
bun run scripts/generate-bundled-defaults.ts

# 编译二进制
bun run build:binaries

# 安装
cp dist/binaries/archon-linux-x64 ~/.local/bin/archon
```
