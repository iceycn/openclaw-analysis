# OpenClaw 技能生态系统详细分析

> 分析对象: skills/ 目录  
> 技能数量: 75+个技能  
> 目标: 完整解析OpenClaw的用户级技能体系、分类和使用场景

## 📦 技能生态系统概览

### 1.1 技能分类体系

OpenClaw的技能系统采用**面向用户的设计**，每个技能都是一段专业的markdown文档，教导Agent如何正确使用外部工具：

```
┌─────────────────────────────────────────────────────────────────┐
│                    OpenClaw Skills 生态系统                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐           │
│  │ Development │  │ Productivity │  │   Tools    │           │
│  │   开发类    │  │   效率类    │  │   工具类   │           │
│  │   (20个)   │  │   (25个)   │  │   (30个)  │           │
│  └─────────────┘  └─────────────┘  └─────────────┘           │
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐           │
│  │  Creative   │  │  System    │  │   Other    │           │
│  │   创意类    │  │   系统类    │  │   其他类   │           │
│  │   (5个)    │  │   (10个)   │  │   (5个)   │           │
│  └─────────────┘  └─────────────┘  └─────────────┘           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 技能清单（按类别分组）

#### **Development 开发类** (20个)
| 技能ID | 描述 | 核心功能 |
|--------|------|----------|
| `coding-agent` | 编码代理 | 代码生成、PR审查、重构 |
| `github` | GitHub操作 | PR管理、Issue、CI |
| `git` | Git操作 | 版本控制（内置） |
| `browser` | 浏览器控制 | 网页自动化 |
| `claude` | Claude编码 | Anthropic Claude Code |
| `codex` | Codex编码 | OpenAI Codex |
| `pi` | Pi编码 | Personal Intelligence |
| `taskflow` | 任务流 | 复杂任务编排 |
| `taskflow-inbox-triage` | 收件箱分类 | 自动化分类处理 |
| `node-connect` | Node连接 | Node.js服务连接 |
| `canvas` | Canvas画布 | 可视化输出 |
| `sherpa-onnx-tts` | Sherpa TTS | 语音合成 |
| `nano-pdf` | PDF处理 | 文档解析 |
| `imsg` | iMessage | 苹果消息 |
| `openai-whisper` | Whisper转录 | 音频转文字 |
| `openai-whisper-api` | Whisper API | API转录 |
| `diffs` | Diff工具 | 代码差异分析 |
| `open-prose` | 内容提取 | 文章/网页内容提取 |
| `prose` | 写作辅助 | AI写作 |
| `coding-agent` | 编码代理 | 多Agent协作 |

#### **Productivity 效率类** (25个)
| 技能ID | 描述 | 核心功能 |
|--------|------|----------|
| `notion` | Notion集成 | 笔记、数据库管理 |
| `obsidian` | Obsidian笔记 | Markdown笔记 |
| `apple-notes` | Apple Notes | 苹果笔记 |
| `bear-notes` | Bear笔记 | Markdown笔记 |
| `himalaya` | 邮件客户端 | Email管理 |
| `trello` | Trello看板 | 项目管理 |
| `things-mac` | Things待办 | 任务管理 |
| `apple-reminders` | Apple提醒 | 提醒事项 |
| `1password` | 1Password | 密码管理 |
| `slack` | Slack消息 | 团队协作 |
| `discord` | Discord | 社区沟通 |
| `spotify-player` | Spotify | 音乐控制 |
| `openhue` | Philips Hue | 智能灯光 |
| `sonoscli` | Sonos音箱 | 音乐控制 |
| `gog` | GoG游戏 | 游戏平台 |
| `wacli` | WA CLI | WhatsApp |
| `qqbot` | QQ机器人 | 腾讯QQ |
| `blucli` | Bluetooth CLI | 蓝牙设备 |
| `session-logs` | 会话日志 | 日志分析 |
| `blogwatcher` | 博客监控 | 内容监控 |
| `weather` | 天气查询 | 天气预报 |
| `healthcheck` | 健康检查 | 系统监控 |
| `ordercli` | Order CLI | 订单管理 |
| `xurl` | URL处理 | 链接展开/分析 |
| `gifgrep` | GIF搜索 | 动态图搜索 |

#### **Tools 工具类** (30个)
| 技能ID | 描述 | 核心功能 |
|--------|------|----------|
| `tmux` | Tmux终端 | 终端复用 |
| `grep` | 文本搜索 | 文件搜索 |
| `gh-issues` | GitHub Issue | Issue管理 |
| `model-usage` | 模型使用 | AI模型配置 |
| `gemini` | Google Gemini | Gemini集成 |
| `claude-code` | Claude Code | Anthropic编码 |
| `kilotron` | Kilo代码 | 轻量编码 |
| `mcporter` | MCP端口 | 模型上下文协议 |
| `peekaboo` | Peekaboo | iOS预览 |
| `camsnap` | 相机快照 | 摄像头控制 |
| `songsee` | 歌曲识别 | 听歌识曲 |
| `summarize` | 摘要生成 | 文本摘要 |
| `goplaces` | 地点查询 | 位置服务 |
| `orca` | Orca Shell | 命令行外壳 |
| `eightctl` | 八戒控制 | 设备控制 |
| `sag` | SAG工具 | 系统工具 |
| `video-frames` | 视频帧 | 视频处理 |
| `eject` | 弹出设备 | 媒体弹出 |
| `openclaude` | OpenClaude | Claude桌面 |
| `clawhub` | ClawHub | 插件市场 |
| `openai` | OpenAI | GPT集成 |
| `anthropic` | Anthropic | Claude集成 |
| `suno` | Suno音乐 | AI音乐生成 |
| `llm-task` | LLM任务 | 任务执行 |
| `browser` | 浏览器 | 网页自动化 |
| `terminal` | 终端 | 系统终端 |
| `code-search` | 代码搜索 | 源码搜索 |
| `file-search` | 文件搜索 | 文件查找 |
| `web-search` | 网页搜索 | 在线搜索 |
| `web-fetch` | 网页抓取 | 内容获取 |

#### **System 系统类** (10个)
| 技能ID | 描述 | 核心功能 |
|--------|------|----------|
| `system-info` | 系统信息 | 系统诊断 |
| `process` | 进程管理 | 进程控制 |
| `network` | 网络诊断 | 网络工具 |
| `disk-usage` | 磁盘使用 | 存储分析 |
| `memory` | 内存监控 | RAM分析 |
| `cpu` | CPU监控 | 处理器分析 |
| `logs` | 日志分析 | 系统日志 |
| `performance` | 性能分析 | 基准测试 |
| `security` | 安全扫描 | 漏洞检测 |
| `backup` | 备份管理 | 数据备份 |

## 🎯 核心技能深度分析

### 2.1 Coding-Agent 技能

#### 2.1.1 功能概述

```markdown
# Coding Agent (bash-first)

使用 **bash** (配合可选的background模式) 处理所有编码任务。
简单而高效。

## ⚠️ PTY模式: Codex/Pi/OpenCode需要，Claude Code不需要

对于 **Codex, Pi, 和 OpenCode**，PTY仍然是必需的（交互式终端应用）:

# ✅ Codex/Pi/OpenCode正确用法
bash pty:true command:"codex exec 'Your prompt'"

# Claude Code正确用法（不需要PTY）
cd /path/to/project && claude --permission-mode bypassPermissions --print 'Your task'
```

#### 2.1.2 核心执行模式

| 模式 | 适用Agent | 命令示例 | 特点 |
|------|----------|----------|------|
| **One-Shot** | 所有 | `codex exec "task"` | 快速执行，立即返回 |
| **Background** | 所有 | `pty:true background:true` | 后台运行，异步监控 |
| **Full-Auto** | Codex | `--full-auto` | 沙箱自动审批 |
| **YOLO** | Codex | `--yolo` | 无沙箱，最快但最危险 |

#### 2.1.3 关键技术参数

```typescript
interface BashToolParams {
  command: string;      // 要执行的命令
  pty: boolean;         // 是否使用PTY（交互式CLI需要）
  workdir: string;      // 工作目录（Agent上下文）
  background: boolean;   // 后台执行模式
  timeout: number;       // 超时时间（秒）
  elevated: boolean;     // 是否提升权限
}
```

#### 2.1.4 Git Worktree并行化

```bash
# 1. 为每个issue创建worktree
git worktree add -b fix/issue-78 /tmp/issue-78 main
git worktree add -b fix/issue-99 /tmp/issue-99 main

# 2. 在每个worktree中启动Agent（后台 + PTY）
bash pty:true workdir:/tmp/issue-78 background:true \
  command:"pnpm install && codex --yolo 'Fix issue #78'"

# 3. 监控进度
process action:list
process action:log sessionId:XXX

# 4. 完成后创建PR
cd /tmp/issue-78 && git push -u origin fix/issue-78
gh pr create --repo user/repo --head fix/issue-78 --title "fix: ..."

# 5. 清理
git worktree remove /tmp/issue-78
```

### 2.2 GitHub 技能

#### 2.2.1 功能范围

```markdown
✅ **USE this skill when:**
- Checking PR status, reviews, or merge readiness
- Viewing CI/workflow run status and logs
- Creating, closing, or commenting on issues
- Creating or merging pull requests
- Querying GitHub API for repository data
- Listing repos, releases, or collaborators

❌ **DON'T use this skill when:**
- Local git operations (commit, push, pull, branch) → use `git` directly
- Non-GitHub repos (GitLab, Bitbucket, self-hosted) → different CLIs
- Cloning repositories → use `git clone`
```

#### 2.2.2 核心操作矩阵

| 操作 | 命令模板 | 适用场景 |
|------|----------|----------|
| **PR列表** | `gh pr list --repo owner/repo` | 查看所有PR |
| **PR详情** | `gh pr view 55 --repo owner/repo` | 查看单个PR |
| **CI状态** | `gh pr checks 55 --repo owner/repo` | 检查CI通过情况 |
| **创建PR** | `gh pr create --title "..." --body "..."` | 创建新PR |
| **合并PR** | `gh pr merge 55 --squash` | 合并PR |
| **Issue列表** | `gh issue list --repo owner/repo` | 查看所有Issue |
| **创建Issue** | `gh issue create --title "..." --body "..."` | 创建Issue |
| **查看CI日志** | `gh run view <run-id> --log-failed` | 查看失败日志 |

#### 2.2.3 JSON输出和过滤

```bash
# 结构化输出 + jq过滤
gh issue list --repo owner/repo --json number,title,labels \
  --jq '.[] | "[\(.number)] \(.title) - \(.labels | join(", "))"'

# PR过滤（只显示可合并的）
gh pr list --json number,title,state,mergeable \
  --jq '.[] | select(.mergeable == "MERGEABLE")'
```

### 2.3 Notion 技能

#### 2.3.1 API配置

```bash
# 1. 创建Integration
# 访问 https://notion.so/my-integrations

# 2. 获取API Key（以 ntn_ 或 secret_ 开头）
# 3. 存储API Key
mkdir -p ~/.config/notion
echo "ntn_your_key_here" > ~/.config/notion/api_key
```

#### 2.3.2 核心API操作

| 操作 | API端点 | 说明 |
|------|---------|------|
| **搜索** | `POST /v1/search` | 查找页面和数据库 |
| **获取页面** | `GET /v1/pages/{page_id}` | 获取页面详情 |
| **获取块** | `GET /v1/blocks/{page_id}/children` | 获取页面内容 |
| **创建页面** | `POST /v1/pages` | 在数据库中创建 |
| **查询数据库** | `POST /v1/data_sources/{id}/query` | 查询数据库 |
| **更新页面** | `PATCH /v1/pages/{page_id}` | 更新页面属性 |

#### 2.3.3 属性类型格式

```typescript
// Notion API属性格式
const propertyFormats = {
  title: { title: [{ text: { content: "..." } }] },
  richText: { rich_text: [{ text: { content: "..." } }] },
  select: { select: { name: "Option" } },
  multiSelect: { multi_select: [{ name: "A" }, { name: "B" }] },
  date: { date: { start: "2024-01-15" } },
  checkbox: { checkbox: true },
  number: { number: 42 },
  url: { url: "https://..." },
  email: { email: "a@b.com" },
  relation: { relation: [{ id: "page_id" }] }
};
```

## 🔧 技能元数据格式

### 3.1 SKILL.md标准格式

```yaml
---
name: skill-name
description: |
  技能描述，说明何时使用此技能
  以及核心功能概述
metadata:
  {
    "openclaw": {
      "emoji": "🎯",                    # 技能emoji图标
      "requires": {                      # 依赖要求
        "bins": ["gh", "git"],         # 需要的二进制命令
        "env": ["NOTION_API_KEY"],      # 需要的环境变量
        "anyBins": ["claude", "codex"]  # 任一可用的命令
      },
      "primaryEnv": "NOTION_API_KEY",   # 主要环境变量
      "install": [                     # 安装说明
        {
          "id": "brew",
          "kind": "brew",
          "formula": "gh",
          "bins": ["gh"],
          "label": "Install via Homebrew"
        }
      ]
    }
  }
---

# 技能标题

技能详细使用文档...
```

### 3.2 元数据字段说明

| 字段 | 类型 | 描述 |
|------|------|------|
| `name` | string | 技能唯一标识符 |
| `description` | string | 技能功能描述 |
| `metadata.openclaw.emoji` | string | 技能图标 |
| `metadata.openclaw.requires.bins` | string[] | 必须存在的二进制命令 |
| `metadata.openclaw.requires.env` | string[] | 必须存在的环境变量 |
| `metadata.openclaw.requires.anyBins` | string[] | 至少有一个存在的命令 |
| `metadata.openclaw.primaryEnv` | string | 主要环境变量名称 |
| `metadata.openclaw.install` | array | 可用的安装方式 |

## 📊 技能统计分析

### 4.1 技能分布

| 类别 | 数量 | 占比 | 示例 |
|------|------|------|------|
| **Development** | 20个 | 27% | coding-agent, github, browser |
| **Productivity** | 25个 | 33% | notion, slack, trello |
| **Tools** | 30个 | 40% | tmux, spotify, weather |
| **System** | 10个 | 13% | system-info, logs, network |
| **总计** | **75+个** | **100%** | - |

### 4.2 技能依赖分析

```
技能依赖关系示例：

coding-agent
├── 需要: claude | codex | opencode | pi (任一)
├── 可选: git (用于版本控制)
└── 工作目录: ~/project (用户指定)

notion
├── 需要: NOTION_API_KEY (环境变量)
└── 需要: curl (用于API调用)

github
├── 需要: gh (GitHub CLI)
└── 需要: gh auth login (一次性配置)
```

### 4.3 技能使用频率（估算）

| 频率等级 | 技能 | 使用场景 |
|----------|------|----------|
| **极高** | `coding-agent`, `github`, `git` | 日常开发 |
| **高** | `notion`, `slack`, `session-logs` | 知识管理 |
| **中** | `browser`, `web-search`, `trello` | 辅助工具 |
| **低** | `spotify`, `openhue`, `sonoscli` | 娱乐控制 |
| **极低** | `gog`, `suno`, `video-frames` | 特殊场景 |

## 🎯 技能生态系统总结

### 核心设计理念

| 特性 | 实现方式 | 用户价值 |
|------|----------|----------|
| **声明式** | Markdown格式 | 易于理解和编写 |
| **可发现** | 标准化元数据 | 自动发现技能 |
| **可组合** | 模块化设计 | 灵活组合使用 |
| **上下文感知** | 环境变量检测 | 智能适配环境 |
| **渐进式** | 安装指引 | 引导用户配置 |

### 技术架构

```
┌─────────────────────────────────────────────────────────────┐
│                      OpenClaw Agent                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Skills Loader (skills/)                   │   │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────┐         │   │
│  │  │ Dev Skills │ │Pro Skills │ │Tool Skills │         │   │
│  │  │  (20个)   │ │  (25个)   │ │  (30个)   │         │   │
│  │  └───────────┘ └───────────┘ └───────────┘         │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Tool Executor                             │   │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────┐         │   │
│  │  │   bash   │ │   gh     │ │   curl   │         │   │
│  │  └───────────┘ └───────────┘ └───────────┘         │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 与Agents/Skills的区别

| 维度 | `skills/` | `.agents/skills/` |
|------|-----------|-------------------|
| **使用者** | 最终用户/Agent | 维护者/开发者 |
| **内容** | 使用指南 | 工作流自动化 |
| **格式** | Markdown | SKILL.md |
| **触发** | 用户请求 | 系统事件 |
| **示例** | "如何用GitHub CLI" | "如何发布版本" |

**这份Skills生态系统分析完整揭示了OpenClaw的75+个用户级技能，展示了其面向用户、渐进式、上下文感知的技能系统设计理念。**