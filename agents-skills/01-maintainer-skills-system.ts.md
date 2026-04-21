# OpenClaw 维护者工作流技能系统分析

> 分析对象: .agents/skills/ 目录  
> 核心技能: PR维护者、发布维护者、GHSA维护者、QA测试等  
> 目标: 完整解析OpenClaw维护者自动化工作流体系

## 📁 Skills 目录结构

```
.agents/skills/
├── openclaw-release-maintainer/     # 发布维护工作流
├── openclaw-ghsa-maintainer/        # GitHub安全公告维护
├── openclaw-pr-maintainer/          # PR维护工作流
├── openclaw-qa-testing/            # QA测试工作流
├── openclaw-parallels-smoke/        # Parallels虚拟机烟雾测试
├── openclaw-test-heap-leaks/        # 内存泄漏检测
├── openclaw-secret-scanning-maintainer/  # 密钥扫描维护
├── parallels-discord-roundtrip/      # Discord往返测试
└── security-triage/                 # 安全事件分类
```

## 🎯 核心技能系统架构

### 1.1 技能系统设计理念

OpenClaw的技能系统是一种**声明式工作流自动化**机制，通过标准化的工作流定义实现：

1. **维护任务自动化**: 减少人工操作，提高维护效率
2. **一致性保证**: 确保所有维护者遵循相同的流程
3. **安全性增强**: 通过预定义的安全检查点防止错误
4. **可追溯性**: 完整的操作记录和审计追踪

### 1.2 技能元数据格式

```yaml
---
name: openclaw-<skill-name>
description: |
  技能描述，说明何时使用该技能
  以及主要功能概述
---

# 技能详细文档
# 使用Markdown格式，包含：
# 1.  Guardrails（安全护栏）
# 2.  工作流程步骤
# 3.  验证检查点
# 4.  常见错误处理
```

## 🔄 发布维护工作流 (openclaw-release-maintainer)

### 2.1 发布护栏 (Release Guardrails)

```markdown
## Respect release guardrails

- Do not change version numbers without explicit operator approval.
- Ask permission before any npm publish or release step.
- This skill should be sufficient to drive the normal release flow end-to-end.
- Use the private maintainer release docs for credentials, recovery steps,
  and mac signing/notary specifics, and use `docs/reference/RELEASING.md`
  for public policy.
- Core `openclaw` publish is manual `workflow_dispatch`;
  creating or pushing a tag does not publish by itself.
```

**核心护栏解读**：
- **版本号变更**: 必须获得明确批准
- **发布操作**: 必须获得明确许可
- **凭证管理**: 使用私有维护文档
- **发布触发**: 手动workflow_dispatch，不自动发布

### 2.2 发布通道命名规范

```markdown
## Keep release channel naming aligned

- `stable`: tagged releases only, published to npm `beta` by default;
  operators may target npm `latest` explicitly or promote later
- `beta`: prerelease tags like `vYYYY.M.D-beta.N`, with npm dist-tag `beta`
- Prefer `-beta.N`; do not mint new `-1` or `-2` beta suffixes
- `dev`: moving head on `main`
- When using a beta Git tag, publish npm with the matching beta version suffix
  so the plain version is not consumed or blocked
```

**通道策略**：
- **stable**: 正式发布通道，发布到npm latest
- **beta**: 预发布通道，使用beta dist-tag
- **dev**: 开发通道，追踪main分支最新状态

### 2.3 版本位置管理

```markdown
## Handle versions and release files consistently

- Version locations include:
  - `package.json`
  - `apps/android/app/build.gradle.kts`
  - `apps/ios/Sources/Info.plist`
  - `apps/ios/Tests/Info.plist`
  - `apps/macos/Sources/OpenClaw/Resources/Info.plist`
  - `docs/install/updating.md`
  - Peekaboo Xcode project and plist version fields
- Before creating a release tag, make every version location above
  match the version encoded by that tag.
```

**版本同步策略**：
- 必须在创建tag前同步所有版本位置
- "Bump version everywhere"规则确保版本一致性
- 排除`appcast.xml`（仅在正式Sparkle发布时更新）

### 2.4 发布前验证流程

```bash
## Run publish-time validation

Before tagging or publishing, run:

pnpm build
pnpm ui:build
pnpm release:check
pnpm test:install:smoke
```

**验证检查点**：
1. **构建验证**: 确保TypeScript编译通过
2. **UI构建**: 确保前端资源正确构建
3. **发布检查**: 执行发布前专项检查
4. **安装烟雾测试**: 验证安装路径正确性

### 2.5 发布序列 (20步完整流程)

```markdown
## Run the release sequence

1. Confirm the operator explicitly wants to cut a release.
2. Choose the exact target version and git tag.
3. Make every repo version location match that tag before creating it.
4. Update `CHANGELOG.md` and assemble the matching GitHub release notes.
5. Run the full preflight for all relevant release builds, including mac readiness.
6. Confirm the target npm version is not already published.
7. Create and push the git tag.
8. Create or refresh the matching GitHub release.
9. Start npm preflight with `preflight_only=true`
10. Start macOS public validation
11. Start macOS private validation
12. Start macOS private preflight
13. If any preflight fails, fix on new commit and recreate tag
14. Start real npm publish
15. Wait for npm-release approval
16. Promote beta to latest if needed
17. Start real macOS publish
18. Verify macOS artifacts uploaded
19. Update appcast.xml on main for stable releases
20. Final verification
```

**流程特点**：
- **原子性**: 每个步骤都有明确的验证
- **可回滚**: 失败后可以重建tag和release
- **审批门禁**: npm-release需要人工审批

## 🔒 GitHub安全公告维护 (openclaw-ghsa-maintainer)

### 3.1 安全公告护栏

```markdown
## Respect advisory guardrails

- Before reviewing or publishing a repo advisory, read `SECURITY.md`.
- Ask permission before any publish action.
- Treat this skill as GHSA-only. Do not use it for stable or beta release work.
```

**核心护栏**：
- 必须先阅读SECURITY.md
- 发布前必须获得许可
- 专用于GHSA，不与其他发布流程混用

### 3.2 安全公告状态检查

```bash
## Fetch and inspect advisory state

Fetch the current advisory and the latest published npm version:

gh api /repos/openclaw/openclaw/security-advisories/<GHSA>
npm view openclaw version --userconfig "$(mktemp)"
```

**检查内容**：
- 公告当前状态
- 关联的私有fork
- 漏洞payload结构

### 3.3 私有Fork PR验证

```bash
## Verify private fork PRs are closed

Before publishing, verify that the advisory's private fork has no open PRs:

fork=$(gh api /repos/openclaw/openclaw/security-advisories/<GHSA> | jq -r .private_fork.full_name)
gh pr list -R "$fork" --state open

The PR list must be empty before publish.
```

**安全检查点**：
- 确保私有fork没有未合并的PR
- 防止安全补丁被遗漏

### 3.4 安全公告JSON构建

```bash
## Prepare advisory Markdown and JSON safely

- Write advisory Markdown via heredoc to a temp file.
  Do not use escaped `\n` strings.
- Build PATCH payload JSON with `jq`, not hand-escaped shell JSON.

Example pattern:

cat > /tmp/ghsa.desc.md <<'EOF'
<markdown description>
EOF

jq -n --rawfile desc /tmp/ghsa.desc.md \
  '{summary,severity,description:$desc,vulnerabilities:[...]}' \
  > /tmp/ghsa.patch.json
```

**安全实践**：
- 使用heredoc避免转义问题
- 使用jq构建JSON避免手动转义
- 分离Markdown描述和JSON payload

### 3.5 发布序列

```bash
## Apply PATCH calls in the correct sequence

- Do not set `severity` and `cvss_vector_string` in the same PATCH call.
- Use separate calls when the advisory requires both fields.
- Publish by PATCHing the advisory and setting `"state":"published"`.
  There is no separate `/publish` endpoint.
```

**API使用规范**：
- 分开设置severity和cvss_vector_string
- 通过PATCH设置state为published
- 无单独的publish端点

## 📋 PR维护工作流 (openclaw-pr-maintainer)

### 4.1 标签应用规则

```markdown
## Apply close and triage labels correctly

- If an issue or PR matches an auto-close reason, apply the label and let
  `.github/workflows/auto-response.yml` handle the comment/close/lock flow.
- Do not manually close plus manually comment for these reasons.
- `r:*` labels can be used on both issues and PRs.
- Current reasons:
  - `r: skill`
  - `r: support`
  - `r: no-ci-pr`
  - `r: too-many-prs`
  - `r: testflight`
  - `r: third-party-extension`
  - `r: moltbook`
  - `r: spam`
  - `invalid`
  - `dirty` for PRs only
```

**标签体系**：
- **r:***: 拒绝/关闭原因标签
- **invalid**: 无效问题/PR
- **dirty**: 仅PR使用，表示分支不干净

### 4.2 Bug修复证据标准

```markdown
## Enforce the bug-fix evidence bar

- Never merge a bug-fix PR based only on issue text, PR text, or AI rationale.
- Before landing, require:
  1. symptom evidence such as a repro, logs, or a failing test
  2. a verified root cause in code with file/line
  3. a fix that touches the implicated code path
  4. a regression test when feasible, or explicit manual verification
     plus a reason no test was added
```

**证据要求**：
- **症状证据**: 复现步骤、日志、失败测试
- **根因验证**: 代码中定位的文件和行号
- **修复验证**: 修复必须触及问题代码路径
- **回归测试**: 除非明确说明，否则必须有测试

### 4.3 GitHub文本安全处理

```markdown
## Handle GitHub text safely

- For issue comments and PR comments, use literal multiline strings or
  `-F - <<'EOF'` for real newlines. Never embed `\n`.
- Do not use `gh issue/pr comment -b "..."` when the body contains backticks
  or shell characters. Prefer a single-quoted heredoc.
- Do not wrap issue or PR refs like `#24643` in backticks when you want auto-linking.
```

**安全实践**：
- 使用heredoc处理多行文本
- 避免使用`-b`参数处理复杂内容
- 保持issue/PR引用可自动链接

### 4.4 搜索策略

```bash
## Search broadly before deciding

- Prefer targeted keyword search before proposing new work or closing something
  as duplicate.
- Use `--repo openclaw/openclaw` with `--match title,body` first.
- Add `--match comments` when triaging follow-up discussion.
- Do not stop at the first 500 results when the task requires a full search.

Examples:

gh search prs --repo openclaw/openclaw --match title,body --limit 50 -- "auto-update"
gh search issues --repo openclaw/openclaw --match title,body --limit 50 -- "auto-update"
```

**搜索规范**：
- 先搜索再决策
- 使用`--match`精确匹配
- 不限于前500结果

## 🧪 QA测试工作流 (openclaw-qa-testing)

### 5.1 测试场景设计

```markdown
## QA Testing Workflow

- 使用qa-lab和qa-channel执行QA测试
- 使用openai/gpt-5.4进行快速测试
- 不使用gpt-5.4-pro或gpt-5.4-mini除非用户明确指定
```

**测试策略**：
- **快速通道**: 使用gpt-5.4进行常规测试
- **深度测试**: 仅在需要时使用更强模型
- **资源优化**: 避免不必要的计算资源消耗

### 5.2 测试覆盖矩阵

```typescript
interface QATestCoverage {
  // 单元测试覆盖
  unit: {
    core: string[];      // 核心模块
    utils: string[];     // 工具函数
    types: string[];     // 类型系统
  };
  
  // 集成测试覆盖
  integration: {
    gateway: string[];   // 网关集成
    plugins: string[];  // 插件集成
    channels: string[];  // 通道集成
  };
  
  // E2E测试覆盖
  e2e: {
    critical: string[];  // 关键流程
    smoke: string[];      // 烟雾测试
    regression: string[]; // 回归测试
  };
}
```

## 🔍 Parallels虚拟机烟雾测试 (openclaw-parallels-smoke)

### 6.1 跨平台测试策略

```markdown
## Parallels Smoke Workflow

- 支持macOS、Windows、Linux虚拟机的烟雾测试
- 包括安装测试、入职测试、网关烟雾测试
- 支持最新release到main的升级检查
- 可选的Discord往返验证
```

**测试平台**：
- **macOS**: 主机系统
- **Windows**: Parallels虚拟机
- **Linux**: Parallels虚拟机

### 6.2 测试场景

```typescript
interface ParallelsSmokeTests {
  // 安装验证
  install: {
    fresh: boolean;      // 全新安装
    upgrade: boolean;    // 升级安装
    rollback: boolean;   // 回滚测试
  };
  
  // 功能验证
  onboarding: {
    basic: boolean;       // 基础入职
    advanced: boolean;   // 高级入职
    channels: string[];  // 通道配置
  };
  
  // 网关验证
  gateway: {
    startup: boolean;     // 启动测试
    auth: boolean;       // 认证测试
    channels: boolean;   // 通道测试
  };
  
  // Discord集成
  discord?: {
    send: boolean;        // 发送测试
    receive: boolean;     // 接收测试
    roundtrip: boolean;   // 往返测试
  };
}
```

## 💾 内存泄漏检测 (openclaw-test-heap-leaks)

### 7.1 检测策略

```markdown
## Heap Leak Detection

使用`scripts/test-parallel.mjs`堆快照工具进行内存检测：
- 复现测试通道内存增长
- 收集重复的.heapsnapshot文件
- 比较同一worker PID的快照
- 分析可能的模块保留 vs 运行时泄漏
```

**检测方法**：
- **堆快照收集**: 定期收集内存快照
- **对比分析**: 比较同一worker的多次快照
- **根因分析**: 区分模块加载和实际泄漏

### 7.2 修复建议生成

```typescript
interface LeakAnalysis {
  // 泄漏类型
  type: 'module_retention' | 'runtime_leak';
  
  // 保留对象
  retainedObjects: string[];
  
  // 建议修复
  fixes: Array<{
    priority: 'high' | 'medium' | 'low';
    description: string;
    estimatedImpact: string;
  }>;
}
```

## 📊 Skills系统总结

### 核心设计理念

| 特性 | 实现方式 | 价值 |
|------|----------|------|
| **声明式工作流** | Markdown格式的SKILL.md | 易于理解和维护 |
| **安全护栏** | 强制检查点和审批门禁 | 防止操作失误 |
| **原子性操作** | 每步都有验证和回滚 | 确保可恢复性 |
| **可追溯性** | 完整的操作日志 | 审计和复盘 |
| **一致性保证** | 标准化流程 | 多维护者协同 |

### 技术架构

```
┌─────────────────────────────────────────────────────────────┐
│                    OpenClaw Skills System                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Release     │  │   GHSA       │  │     PR       │      │
│  │  Maintainer  │  │  Maintainer  │  │  Maintainer  │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                 │                │
│         └────────┬────────┴────────┬────────┘                │
│                  │                 │                         │
│         ┌────────▼─────────────────▼────────┐                │
│         │      Shared Workflow Primitives    │                │
│         │  (Guardrails, Validation, etc.)   │                │
│         └────────────────┬──────────────────┘                │
│                          │                                   │
│         ┌────────────────▼──────────────────┐                 │
│         │       Execution Environment       │                 │
│         │  (Codex Agent, CLI, GitHub API)  │                 │
│         └─────────────────────────────────┘                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 安全特性

1. **多层审批**: 关键操作需要人工审批
2. **原子性执行**: 每步都可验证和回滚
3. **环境隔离**: 测试和生产环境分离
4. **完整审计**: 所有操作都有记录

### 效率提升

1. **自动化重复任务**: 减少人工操作
2. **标准化流程**: 降低沟通成本
3. **快速定位问题**: 标准化诊断流程
4. **知识沉淀**: 最佳实践固化为代码

**这份Skills系统分析展示了OpenClaw的维护者工作流自动化体系，通过声明式工作流、安全护栏和标准化流程，实现企业级的开源项目维护能力。**