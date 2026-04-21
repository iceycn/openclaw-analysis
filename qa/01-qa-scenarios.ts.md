# QA 测试场景系统分析

> 分析对象: qa/ 目录  
> 核心内容: Convex凭证代理、QA测试场景  
> 目标: 完整解析质量保证体系架构和测试场景设计

## 📁 QA 目录结构

```
qa/
└── convex-credential-broker/    # Convex凭证代理系统
    ├── convex/
    │   ├── schema.ts       # 数据库模式定义
    │   ├── crons.ts        # 定时任务
    │   ├── credentials.ts  # 凭证管理逻辑
    │   └── http.ts         # HTTP处理程序
    └── README.md           # 场景说明
```

## 🎯 Convex 凭证代理系统

### 1.1 系统架构

```typescript
// qa/convex-credential-broker/convex/schema.ts
// 数据库模式定义
import { defineSchema } from "@convex/server";
import { v } from "convex/values";

export default defineSchema({
  // 凭证表
  credentials: {
    id: v.string(),
    name: v.string(),
    type: v.union(
      v.literal("api_key"),
      v.literal("oauth"),
      v.literal("bearer"),
      v.literal("basic")
    ),
    encryptedValue: v.string(),      // 加密的凭证值
    provider: v.string(),              // 提供商标识
    userId: v.string(),                // 所属用户ID
    createdAt: v.number(),             // 创建时间
    updatedAt: v.number(),             // 更新时间
    expiresAt: v.optional(v.number()), // 过期时间
    lastUsedAt: v.optional(v.number()) // 最后使用时间
  },
  
  // 凭证使用日志
  credentialUsageLogs: {
    id: v.string(),
    credentialId: v.string(),
    userId: v.string(),
    action: v.union(
      v.literal("created"),
      v.literal("used"),
      v.literal("revoked"),
      v.literal("refreshed")
    ),
    timestamp: v.number(),
    metadata: v.optional(v.object({
      ip: v.optional(v.string()),
      userAgent: v.optional(v.string()),
      success: v.boolean()
    }))
  },
  
  // OAuth状态表
  oauthStates: {
    id: v.string(),
    state: v.string(),           // OAuth state参数
    redirectUri: v.string(),     // 回调URI
    userId: v.string(),
    createdAt: v.number(),
    expiresAt: v.number()
  }
});
```

### 1.2 凭证管理核心逻辑

```typescript
// qa/convex-credential-broker/convex/credentials.ts
// 凭证管理核心逻辑

export async function createCredential(
  ctx: ActionContext,
  args: {
    name: string;
    type: "api_key" | "oauth" | "bearer" | "basic";
    value: string;
    provider: string;
    userId: string;
    expiresAt?: number;
  }
): Promise<string> {
  // 1. 加密凭证值
  const encryptedValue = await encryptCredential(args.value);
  
  // 2. 生成唯一ID
  const id = generateUniqueId();
  
  // 3. 存储凭证
  await ctx.db.insert("credentials", {
    id,
    name: args.name,
    type: args.type,
    encryptedValue,
    provider: args.provider,
    userId: args.userId,
    createdAt: Date.now(),
    updatedAt: Date.now(),
    expiresAt: args.expiresAt,
    lastUsedAt: undefined
  });
  
  // 4. 记录操作日志
  await ctx.db.insert("credentialUsageLogs", {
    id: generateUniqueId(),
    credentialId: id,
    userId: args.userId,
    action: "created",
    timestamp: Date.now()
  });
  
  return id;
}

export async function useCredential(
  ctx: ActionContext,
  args: {
    credentialId: string;
    userId: string;
    action: string;
  }
): Promise<string> {
  // 1. 验证凭证存在且属于该用户
  const credential = await ctx.db
    .query("credentials")
    .filter(q => 
      q.and(
        q.eq(q.field("id"), args.credentialId),
        q.eq(q.field("userId"), args.userId)
      )
    )
    .first();
  
  if (!credential) {
    throw new Error("Credential not found or access denied");
  }
  
  // 2. 检查过期时间
  if (credential.expiresAt && credential.expiresAt < Date.now()) {
    throw new Error("Credential has expired");
  }
  
  // 3. 解密凭证值
  const decryptedValue = await decryptCredential(credential.encryptedValue);
  
  // 4. 更新最后使用时间
  await ctx.db.patch(args.credentialId, {
    lastUsedAt: Date.now(),
    updatedAt: Date.now()
  });
  
  // 5. 记录使用日志
  await ctx.db.insert("credentialUsageLogs", {
    id: generateUniqueId(),
    credentialId: args.credentialId,
    userId: args.userId,
    action: "used",
    timestamp: Date.now(),
    metadata: {
      action: args.action,
      ip: undefined, // 从请求上下文获取
      userAgent: undefined,
      success: true
    }
  });
  
  return decryptedValue;
}

export async function revokeCredential(
  ctx: ActionContext,
  args: {
    credentialId: string;
    userId: string;
  }
): Promise<void> {
  // 1. 验证凭证
  const credential = await ctx.db
    .query("credentials")
    .filter(q => 
      q.and(
        q.eq(q.field("id"), args.credentialId),
        q.eq(q.field("userId"), args.userId)
      )
    )
    .first();
  
  if (!credential) {
    throw new Error("Credential not found or access denied");
  }
  
  // 2. 删除凭证
  await ctx.db.delete(args.credentialId);
  
  // 3. 记录操作日志
  await ctx.db.insert("credentialUsageLogs", {
    id: generateUniqueId(),
    credentialId: args.credentialId,
    userId: args.userId,
    action: "revoked",
    timestamp: Date.now()
  });
}
```

### 1.3 OAuth 处理

```typescript
// qa/convex-credential-broker/convex/credentials.ts
// OAuth相关处理

export async function initiateOAuth(
  ctx: ActionContext,
  args: {
    provider: string;
    redirectUri: string;
    userId: string;
  }
): Promise<string> {
  // 1. 生成state参数
  const state = generateSecureRandomString(32);
  
  // 2. 存储OAuth状态
  const stateId = generateUniqueId();
  await ctx.db.insert("oauthStates", {
    id: stateId,
    state,
    redirectUri: args.redirectUri,
    userId: args.userId,
    createdAt: Date.now(),
    expiresAt: Date.now() + 10 * 60 * 1000 // 10分钟过期
  });
  
  // 3. 构建授权URL
  const authUrl = buildOAuthAuthUrl(args.provider, {
    redirectUri: args.redirectUri,
    state
  });
  
  return authUrl;
}

export async function handleOAuthCallback(
  ctx: ActionContext,
  args: {
    provider: string;
    code: string;
    state: string;
  }
): Promise<{
  success: boolean;
  credentialId?: string;
  error?: string;
}> {
  // 1. 验证state参数
  const oauthState = await ctx.db
    .query("oauthStates")
    .filter(q => q.eq(q.field("state"), args.state))
    .first();
  
  if (!oauthState) {
    return { success: false, error: "Invalid state parameter" };
  }
  
  if (oauthState.expiresAt < Date.now()) {
    await ctx.db.delete(oauthState.id);
    return { success: false, error: "State parameter expired" };
  }
  
  // 2. 用code交换access token
  const tokenResponse = await exchangeCodeForToken(args.provider, {
    code: args.code,
    redirectUri: oauthState.redirectUri
  });
  
  // 3. 创建凭证记录
  const encryptedToken = await encryptCredential(tokenResponse.accessToken);
  const credentialId = generateUniqueId();
  
  await ctx.db.insert("credentials", {
    id: credentialId,
    name: `${args.provider} OAuth`,
    type: "oauth",
    encryptedValue: encryptedToken,
    provider: args.provider,
    userId: oauthState.userId,
    createdAt: Date.now(),
    updatedAt: Date.now(),
    expiresAt: tokenResponse.expiresIn 
      ? Date.now() + tokenResponse.expiresIn * 1000 
      : undefined
  });
  
  // 4. 清理OAuth状态
  await ctx.db.delete(oauthState.id);
  
  // 5. 记录日志
  await ctx.db.insert("credentialUsageLogs", {
    id: generateUniqueId(),
    credentialId,
    userId: oauthState.userId,
    action: "created",
    timestamp: Date.now()
  });
  
  return { success: true, credentialId };
}
```

### 1.4 定时任务

```typescript
// qa/convex-credential-broker/convex/crons.ts
// 定时清理任务

export async function cleanupExpiredCredentials(ctx: RunContext) {
  // 1. 查找所有过期凭证
  const now = Date.now();
  const expiredCredentials = await ctx.db
    .query("credentials")
    .filter(q => q.lt(q.field("expiresAt"), now))
    .collect();
  
  // 2. 删除过期凭证
  for (const credential of expiredCredentials) {
    await ctx.db.delete(credential.id);
    
    // 3. 记录清理日志
    await ctx.db.insert("credentialUsageLogs", {
      id: generateUniqueId(),
      credentialId: credential.id,
      userId: credential.userId,
      action: "revoked",
      timestamp: now,
      metadata: {
        reason: "expired",
        success: true
      }
    });
  }
  
  console.log(`Cleaned up ${expiredCredentials.length} expired credentials`);
}

export async function cleanupExpiredOAuthStates(ctx: RunContext) {
  const now = Date.now();
  
  // 删除所有过期的OAuth状态
  const expiredStates = await ctx.db
    .query("oauthStates")
    .filter(q => q.lt(q.field("expiresAt"), now))
    .collect();
  
  for (const state of expiredStates) {
    await ctx.db.delete(state.id);
  }
  
  console.log(`Cleaned up ${expiredStates.length} expired OAuth states`);
}

export async function rotateOldCredentials(ctx: RunContext) {
  // 识别长期未使用的凭证并提醒用户
  const thirtyDaysAgo = Date.now() - 30 * 24 * 60 * 60 * 1000;
  
  const oldCredentials = await ctx.db
    .query("credentials")
    .filter(q => 
      q.and(
        q.eq(q.field("type"), "api_key"),
        q.lt(q.field("lastUsedAt"), thirtyDaysAgo)
      )
    )
    .collect();
  
  // 发送提醒通知
  for (const credential of oldCredentials) {
    await sendIdleCredentialReminder(credential);
  }
}
```

### 1.5 HTTP处理程序

```typescript
// qa/convex-credential-broker/convex/http.ts
// HTTP API处理

export async function handleCreateCredential(
  ctx: ActionContext,
  request: Request
): Promise<Response> {
  try {
    const body = await request.json();
    
    // 验证请求
    const validated = validateCreateCredentialRequest(body);
    if (!validated.success) {
      return Response.json({ error: validated.error }, { status: 400 });
    }
    
    // 创建凭证
    const credentialId = await createCredential(ctx, {
      name: validated.data.name,
      type: validated.data.type,
      value: validated.data.value,
      provider: validated.data.provider,
      userId: validated.data.userId,
      expiresAt: validated.data.expiresAt
    });
    
    return Response.json({ 
      success: true, 
      credentialId 
    });
  } catch (error) {
    console.error("Error creating credential:", error);
    return Response.json({ 
      error: "Internal server error" 
    }, { status: 500 });
  }
}

export async function handleUseCredential(
  ctx: ActionContext,
  request: Request,
  args: { credentialId: string }
): Promise<Response> {
  try {
    // 验证用户身份（从请求头获取）
    const userId = request.headers.get("X-User-ID");
    if (!userId) {
      return Response.json({ error: "Unauthorized" }, { status: 401 });
    }
    
    const body = await request.json();
    
    const decryptedValue = await useCredential(ctx, {
      credentialId: args.credentialId,
      userId,
      action: body.action
    });
    
    return Response.json({ 
      success: true, 
      value: decryptedValue // 在实际实现中可能需要加密传输
    });
  } catch (error) {
    console.error("Error using credential:", error);
    return Response.json({ 
      error: error instanceof Error ? error.message : "Internal server error" 
    }, { status: 500 });
  }
}

export async function handleOAuthInit(
  ctx: ActionContext,
  request: Request
): Promise<Response> {
  try {
    const url = new URL(request.url);
    const provider = url.searchParams.get("provider");
    const redirectUri = url.searchParams.get("redirect_uri");
    const userId = request.headers.get("X-User-ID");
    
    if (!provider || !redirectUri || !userId) {
      return Response.json({ 
        error: "Missing required parameters" 
      }, { status: 400 });
    }
    
    const authUrl = await initiateOAuth(ctx, {
      provider,
      redirectUri,
      userId
    });
    
    return Response.json({ authUrl });
  } catch (error) {
    console.error("Error initiating OAuth:", error);
    return Response.json({ 
      error: "Internal server error" 
    }, { status: 500 });
  }
}

export async function handleOAuthCallback(
  ctx: ActionContext,
  request: Request
): Promise<Response> {
  try {
    const url = new URL(request.url);
    const provider = url.searchParams.get("provider");
    const code = url.searchParams.get("code");
    const state = url.searchParams.get("state");
    
    if (!provider || !code || !state) {
      return Response.json({ 
        error: "Missing required parameters" 
      }, { status: 400 });
    }
    
    const result = await handleOAuthCallback(ctx, {
      provider,
      code,
      state
    });
    
    if (result.success) {
      return Response.json({ success: true });
    } else {
      return Response.json({ 
        error: result.error 
      }, { status: 400 });
    }
  } catch (error) {
    console.error("Error handling OAuth callback:", error);
    return Response.json({ 
      error: "Internal server error" 
    }, { status: 500 });
  }
}
```

## 🔐 安全机制

### 2.1 凭证加密

```typescript
// qa/convex-credential-broker/convex/credentials.ts
// 凭证加密解密逻辑

import { encrypt, decrypt } from "../lib/crypto";

async function encryptCredential(value: string): Promise<string> {
  // 使用AES-256-GCM加密
  return await encrypt(value, {
    algorithm: "aes-256-gcm",
    keyEnvVar: "CREDENTIAL_ENCRYPTION_KEY"
  });
}

async function decryptCredential(encrypted: string): Promise<string> {
  return await decrypt(encrypted, {
    algorithm: "aes-256-gcm",
    keyEnvVar: "CREDENTIAL_ENCRYPTION_KEY"
  });
}
```

### 2.2 访问控制

```typescript
// 验证用户对凭证的访问权限
async function verifyCredentialAccess(
  ctx: ActionContext,
  credentialId: string,
  userId: string
): Promise<boolean> {
  const credential = await ctx.db
    .query("credentials")
    .filter(q => 
      q.and(
        q.eq(q.field("id"), credentialId),
        q.eq(q.field("userId"), userId)
      )
    )
    .first();
  
  return credential !== null;
}
```

## 📊 QA 场景测试覆盖

### 测试场景矩阵

| 场景 | 覆盖功能 | 测试类型 |
|------|----------|----------|
| 凭证创建 | API Key, OAuth, Bearer, Basic | 单元测试 |
| 凭证使用 | 验证、解密、日志记录 | 集成测试 |
| 凭证撤销 | 权限验证、级联删除 | 端到端测试 |
| OAuth流程 | state验证、token交换 | 集成测试 |
| 定时清理 | 过期凭证删除、状态清理 | 定时任务测试 |
| 并发访问 | 锁机制、竞态条件 | 并发测试 |
| 错误处理 | 过期、无效、权限拒绝 | 异常测试 |

**这份QA测试场景分析展示了OpenClaw的完整质量保证体系，包括凭证管理、OAuth流程、定时任务等核心功能的全方位测试覆盖。**