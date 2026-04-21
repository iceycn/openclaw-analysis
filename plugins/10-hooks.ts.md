# src/plugins/hooks.ts - 插件钩子系统详细分析

## 🏗️ 系统架构概述

OpenClaw的插件钩子系统是**插件生命周期扩展的核心基础设施**，通过**30+种钩子类型**、**多种执行模式**、**错误隔离机制**等设计，实现灵活、可靠的插件扩展。

---

## 1. 核心类型定义

### 1.1 HookRunnerLogger - 日志接口

```typescript
export type HookRunnerLogger = {
  debug?: (message: string) => void;
  warn: (message: string) => void;
  error: (message: string) => void;
};
```

### 1.2 HookFailurePolicy - 失败策略

```typescript
export type HookFailurePolicy = "fail-open" | "fail-closed";
```

| 值 | 含义 |
|---|---|
| fail-open | 错误被捕获并记录，但不影响后续执行 |
| fail-closed | 错误被抛出，中断执行 |

### 1.3 HookRunnerOptions - 运行器选项

```typescript
export type HookRunnerOptions = {
  logger?: HookRunnerLogger;
  catchErrors?: boolean;
  failurePolicyByHook?: Partial<Record<PluginHookName, HookFailurePolicy>>;
};
```

---

## 2. 三种核心钩子执行模式

### 2.1 runVoidHook - 无返回值钩子（并行执行）

```typescript
async function runVoidHook<K extends PluginHookName>(
  hookName: K,
  event: ...,
  ctx: ...
): Promise<void>
```

**特点**：
- 所有处理器并行执行
- 错误被捕获后继续执行其他处理器
- 适用于日志记录、分析等场景

### 2.2 runModifyingHook - 修改型钩子（顺序执行）

```typescript
async function runModifyingHook<K extends PluginHookName, TResult>(
  hookName: K,
  event: ...,
  ctx: ...,
  policy: ModifyingHookPolicy<K, TResult> = {}
): Promise<TResult | undefined>
```

**policy选项**：
- mergeResults：结果合并函数
- shouldStop：停止条件函数
- terminalLabel：终端标签
- onTerminal：终端回调

### 2.3 runClaimingHook - 声明型钩子（首个获胜）

```typescript
async function runClaimingHook<K extends PluginHookName, TResult extends { handled: boolean }>(
  hookName: K,
  event: ...,
  ctx: ...
): Promise<TResult | undefined>
```

**特点**：首个返回{handled: true}的处理器获胜

---

## 3. 30+种钩子类型

### 3.1 Agent钩子（10个）

| 钩子名称 | 方法名 | 执行模式 | 说明 |
|---------|--------|---------|------|
| before_model_resolve | runBeforeModelResolve | 修改型 | 模型解析前覆盖 |
| before_prompt_build | runBeforePromptBuild | 修改型 | Prompt构建前注入上下文 |
| before_agent_start | runBeforeAgentStart | 修改型 | 兼容性钩子组合 |
| before_agent_reply | runBeforeAgentReply | 声明型 | 消息拦截和合成回复 |
| agent_end | runAgentEnd | 无返回 | 对话完成分析 |
| llm_input | runLlmInput | 无返回 | LLM输入观察 |
| llm_output | runLlmOutput | 无返回 | LLM输出观察 |
| before_compaction | runBeforeCompaction | 无返回 | 压缩前触发 |
| after_compaction | runAfterCompaction | 无返回 | 压缩后触发 |
| before_reset | runBeforeReset | 无返回 | 会话清除时触发 |

### 3.2 Message钩子（7个）

| 钩子名称 | 方法名 | 执行模式 | 说明 |
|---------|--------|---------|------|
| inbound_claim | runInboundClaim | 声明型 | 入站事件声明 |
| message_received | runMessageReceived | 无返回 | 消息接收触发 |
| before_dispatch | runBeforeDispatch | 声明型 | 消息分发前检查 |
| reply_dispatch | runReplyDispatch | 声明型 | 回复分发前拥有 |
| message_sending | runMessageSending | 修改型 | 出站消息修改/取消 |
| message_sent | runMessageSent | 无返回 | 消息发送后触发 |

### 3.3 Tool钩子（3个）

| 钩子名称 | 方法名 | 执行模式 | 说明 |
|---------|--------|---------|------|
| before_tool_call | runBeforeToolCall | 修改型 | 工具调用修改/阻止 |
| after_tool_call | runAfterToolCall | 无返回 | 工具调用后触发 |
| tool_result_persist | runToolResultPersist | 同步 | 会话转录本追加 |

### 3.4 Session钩子（6个）

| 钩子名称 | 方法名 | 执行模式 | 说明 |
|---------|--------|---------|------|
| session_start | runSessionStart | 无返回 | 会话启动触发 |
| session_end | runSessionEnd | 无返回 | 会话结束触发 |
| subagent_spawning | runSubagentSpawning | 修改型 | 子代理生成触发 |
| subagent_delivery_target | runSubagentDeliveryTarget | 修改型 | 投递目标解析 |
| subagent_spawned | runSubagentSpawned | 无返回 | 子代理已生成触发 |
| subagent_ended | runSubagentEnded | 无返回 | 子代理结束触发 |

### 3.5 Gateway钩子（2个）

| 钩子名称 | 方法名 | 执行模式 | 说明 |
|---------|--------|---------|------|
| gateway_start | runGatewayStart | 无返回 | 网关启动触发 |
| gateway_stop | runGatewayStop | 无返回 | 网关停止触发 |

### 3.6 Install钩子（1个）

| 钩子名称 | 方法名 | 执行模式 | 说明 |
|---------|--------|---------|------|
| before_install | runBeforeInstall | 修改型 | 安装扫描增强/阻止 |

---

## 4. 结果合并策略

### 4.1 mergeBeforeModelResolve

```typescript
const mergeBeforeModelResolve = (acc, next) => ({
  modelOverride: firstDefined(acc?.modelOverride, next.modelOverride),
  providerOverride: firstDefined(acc?.providerOverride, next.providerOverride),
});
```

### 4.2 mergeSubagentSpawningResult

```typescript
const mergeSubagentSpawningResult = (acc, next) => {
  if (acc?.status === "error") return acc;
  if (next.status === "error") return next;
  return {
    status: "ok",
    threadBindingReady: Boolean(acc?.threadBindingReady || next?.threadBindingReady),
  };
};
```

---

## 5. 错误处理

### 5.1 handleHookError

```typescript
const handleHookError = ({ hookName, pluginId, error }) => {
  const msg = `[hooks] ${hookName} handler from ${pluginId} failed: ${String(error)}`;
  if (shouldCatchHookErrors(hookName)) {
    logger?.error(msg);
    return;
  }
  throw new Error(msg, { cause: error });
};
```

### 5.2 shouldCatchHookErrors

```typescript
const shouldCatchHookErrors = (hookName) =>
  catchErrors && (failurePolicyByHook[hookName] ?? "fail-open") === "fail-open";
```

---

## 6. 核心技术亮点

### 🏆 **架构设计亮点**

1. **策略模式**：
   - ModifyingHookPolicy允许不同钩子有不同的合并/停止策略

2. **责任链模式**：
   - runClaimingHook实现首个处理者获胜

3. **观察者模式**：
   - runVoidHook实现事件通知

### ⚡ **性能优化亮点**

1. **并行执行**：
   - runVoidHook使用Promise.all并行处理

2. **Map查找**：
   - getHooksForName使用filter+toSorted排序

### 🛡️ **错误隔离亮点**

1. **可配置容错**：
   - fail-open/fail-closed按钩子类型配置

2. **同步检测**：
   - tool_result_persist检测异步处理器并发出警告

---

## 7. 总结

| 能力 | 说明 |
|------|------|
| **钩子数量** | 30+种钩子类型 |
| **执行模式** | 并行/顺序/声明三种模式 |
| **错误策略** | fail-open/fail-closed可配置 |
| **优先级** | 高优先级先执行 |
| **结果合并** | 多种合并策略 |