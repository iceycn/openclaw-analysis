# 其他小模块概述

## 🏗️ 系统架构概述

OpenClaw的其他小模块提供基础支持和兼容性处理。

---

## 1. Bootstrap (src/bootstrap/)

```
src/bootstrap/
├── node-extra-ca-certs.ts   # Node.js额外CA证书（68行）
└── node-startup-env.ts      # Node.js启动环境（38行）
```

**功能**：Node.js启动环境初始化

---

## 2. Bindings (src/bindings/)

```
src/bindings/
└── records.ts               # 绑定记录类型
```

**功能**：记录绑定类型定义

---

## 3. Compat (src/compat/)

```
src/compat/
└── legacy-names.ts          # 遗留名称兼容层
```

**功能**：向后兼容的遗留名称映射

---

## 4. Chat (src/chat/)

```
src/chat/
├── canvas-render.ts         # Canvas渲染解析
└── tool-content.ts          # 工具内容
```

**功能**：聊天渲染和内容处理

---

## 5. Web (src/web/)

```
src/web/
└── provider-runtime-shared.ts  # WhatsApp Web Provider配置解析
```

**功能**：Web Provider运行时共享配置

---

## 6. i18n (src/i18n/)

```
src/i18n/
└── i18n-registry.ts         # 国际化注册表
```

**功能**：多语言国际化支持

---

## 7. Types (src/types/)

```
src/types/
└── ...类型定义文件
```

**功能**：全局类型定义

---

## 8. 根目录入口

```
src/
├── entry.ts                 # 主入口（213行）
├── runtime.ts               # 运行时入口（116行）
├── polls.ts                 # 轮询（100行）
├── poll-params.ts           # 轮询参数（97行）
└── library.ts               # 库入口（91行）
```

**功能**：进程启动和库导出
