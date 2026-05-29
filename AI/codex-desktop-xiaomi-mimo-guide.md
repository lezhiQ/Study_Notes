# Codex 桌面版接入小米 MiMo API：从踩坑到跑通的完整经验

> 目标：让 Codex Desktop 使用小米 MiMo 模型执行代码任务，同时保留 Codex 的文件读写、终端执行、工具调用等能力。

本文适合小白照着做，也适合想理解原理的人快速复盘。我们最终跑通的方案是：**Codex Desktop 仍然当作操作界面和 Agent 外壳，小米 MiMo 负责模型推理，本地代理负责协议转换**。

## 先说结论

Codex Desktop 不能只靠把 `base_url` 改成小米 API 地址就稳定跑起来。

原因是 Codex Desktop 更依赖 OpenAI **Responses API** 风格的协议，而小米 MiMo Token Plan 提供的是 OpenAI-compatible **Chat Completions API**。两者看起来都像 OpenAI 接口，但在工具调用、流式输出、完成事件等细节上并不完全一样。

最终可行架构如下：

```mermaid
flowchart LR
  A["Codex Desktop"] --> B["本地代理<br/>http://127.0.0.1:13000/v1"]
  B --> C["小米 MiMo API<br/>https://token-plan-cn.xiaomimimo.com/v1"]
  C --> D["mimo-v2.5-pro"]
  D --> C --> B --> A
```

一句话解释：**Codex 发 Responses 请求，本地代理翻译成 Chat Completions 请求发给小米；小米返回后，本地代理再翻译回 Codex 能读懂的 Responses 流。**

## 准备工作

你需要准备：

- Codex Desktop
- Node.js
- 小米 MiMo Token Plan API Key
- 一个本地代理脚本，比如 `responses-proxy.mjs`

推荐默认模型：

```text
mimo-v2.5-pro
```

其他模型可以作为备选：

```text
mimo-v2.5
```

> 注意：代理脚本 `responses-proxy.mjs` 中的 MODELS 列表也需要同步更新，去掉已下线的模型，避免 Codex 请求到不存在的模型名时报错。

TTS 模型不适合作为 Codex 的代码任务默认模型（仅作了解）：

```text
mimo-v2.5-tts
mimo-v2.5-tts-voiceclone
mimo-v2.5-tts-voicedesign
```

## 工作原理

Codex Desktop 发给模型的不是普通聊天请求。它可能包含：

- 系统提示
- 用户输入
- 工具列表
- 工具调用结果
- 流式输出请求
- Agent 执行状态

而小米 MiMo 的 Chat Completions 接口更像这样：

```json
{
  "model": "mimo-v2.5-pro",
  "messages": [
    { "role": "user", "content": "你好" }
  ],
  "tools": [],
  "stream": true
}
```

所以本地代理要做五类转换：

```mermaid
flowchart TB
  A["Codex Responses 请求"] --> B["input / instructions 转 messages"]
  B --> C["Responses tools 转 Chat tools[].function"]
  C --> D["请求小米 MiMo Chat Completions"]
  D --> E["MiMo SSE 流式响应"]
  E --> F["转成 response.output_text.delta"]
  F --> G["补齐 response.completed"]
  G --> H["Codex Desktop 正常显示结果"]
```

最关键的是最后一步：如果代理没有发出 `response.completed`，Codex Desktop 就会报错：

```text
stream disconnected before completion:
stream closed before response.completed
```

## 配置 Codex

打开 Codex 的配置文件：

```text
C:\Users\<你的用户名>\.codex\config.toml
```

加入一个自定义 provider：

```toml
model_provider = "mimo_proxy"
model = "mimo-v2.5-pro"
model_reasoning_effort = "medium"

[model_providers.mimo_proxy]
name = "Xiaomi MiMo via local Responses proxy"
base_url = "http://127.0.0.1:13000/v1"
wire_api = "responses"
requires_openai_auth = true
```

这里的重点是：

- `base_url` 指向本地代理，不是直接指向小米 API
- `wire_api = "responses"`，让 Codex 继续按 Responses API 和本地代理通信
- 真正访问小米 API 的工作交给代理脚本完成

## 配置 API Key

不要把小米 API Key 写死在脚本里。推荐用环境变量：

```powershell
setx MIMO_API_KEY tp-你的-token-plan-key
```

设置后重新打开终端，或者重启 Codex Desktop。

本地代理脚本里读取：

```js
const API_KEY = process.env.MIMO_API_KEY;
```

## 本地代理做了什么

代理监听本地地址：

```text
http://127.0.0.1:13000/v1
```

它至少要支持三个接口：

```text
GET  /v1/models
POST /v1/responses
POST /v1/chat/completions
```

其中最重要的是 `/v1/responses`。

核心转换逻辑如下：

```mermaid
sequenceDiagram
  participant Codex as Codex Desktop
  participant Proxy as 本地代理
  participant MiMo as 小米 MiMo API

  Codex->>Proxy: POST /v1/responses
  Proxy->>Proxy: Responses 请求转 Chat Completions
  Proxy->>MiMo: POST /v1/chat/completions
  MiMo-->>Proxy: SSE delta / tool_calls
  Proxy->>Proxy: 转成 Responses SSE 事件
  Proxy-->>Codex: response.output_text.delta
  Proxy-->>Codex: response.output_item.done
  Proxy-->>Codex: response.completed
```

## 我们踩过的坑

### 坑 1：只改 base_url 不够

小米 API 虽然 OpenAI-compatible，但 Codex Desktop 的 Agent 能力依赖 Responses API 的事件结构。

如果直接把 Codex 指向：

```text
https://token-plan-cn.xiaomimimo.com/v1
```

很容易出现请求格式不匹配、工具调用失败、流式事件断开等问题。

### 坑 2：工具调用格式不一样

Codex 发来的工具格式和 Chat Completions 需要的工具格式不完全一样。

代理需要把：

```json
{
  "type": "function",
  "name": "echo",
  "description": "Echo text",
  "parameters": {}
}
```

转成：

```json
{
  "type": "function",
  "function": {
    "name": "echo",
    "description": "Echo text",
    "parameters": {}
  }
}
```

否则模型可能不能正确发起工具调用。

### 坑 3：必须补齐 response.completed

Codex Desktop 的流式协议非常在意生命周期事件。

至少要有：

```text
response.created
response.output_item.added
response.output_text.delta
response.output_item.done
response.completed
```

缺少 `response.completed`，界面上就会看到：

```text
stream disconnected before completion
```

### 坑 4：reasoning_content 不要直接塞进正文

MiMo 可能返回：

```json
{
  "reasoning_content": "..."
}
```

这部分是思考内容，不应该直接作为最终回答展示给 Codex。代理应只把 `content` 当作正文输出，避免出现“模型把思考过程也说出来”的情况。

### 坑 5：中文编码要明确 UTF-8

SSE 响应头建议写成：

```text
Content-Type: text/event-stream; charset=utf-8
```

普通 JSON 响应建议写成：

```text
Content-Type: application/json; charset=utf-8
```

否则中文可能出现乱码。

## 启动代理

可以写一个 `start-proxy.bat`：

```bat
@echo off
if "%MIMO_API_KEY%"=="" (
  echo Please set MIMO_API_KEY before starting the MiMo proxy.
  echo Example: setx MIMO_API_KEY tp-your-token-plan-key
  pause
  exit /b 1
)
cd /d C:\Users\<你的用户名>\.codex
start "MiMo Responses Proxy" /min node responses-proxy.mjs
```

启动后检查端口：

```powershell
netstat -ano | Select-String ':13000'
```

检查模型列表：

```powershell
Invoke-RestMethod -Uri http://127.0.0.1:13000/v1/models -Method Get
```

能看到类似结果说明代理活着：

```json
{
  "object": "list",
  "data": [
    { "id": "mimo-v2.5-pro", "object": "model" },
    { "id": "mimo-v2.5", "object": "model" }
  ]
}
```

### 代理开机自启

每次手动启动代理太麻烦。把它加入 Windows 开机启动文件夹：

1. 按 `Win+R`，输入 `shell:startup`，回车
2. 把 `start-proxy.bat` 复制到打开的文件夹里

也可以新建一个 bat 文件放在那里：

```bat
@echo off
cd /d C:\Users\<你的用户名>\.codex
start "MiMo Responses Proxy" /min node responses-proxy.mjs
```

开机后代理会自动在后台运行，不需要手动操作。

### auth.json 配置

使用代理后，`auth.json` 中的 API Key 不需要填真实的 Key，设为：

```json
{
  "OPENAI_API_KEY": "PROXY_MANAGED"
}
```

这是因为代理脚本自己从环境变量 `MIMO_API_KEY` 读取真实的 Key，Codex 发到代理的请求携带的 Key 会被忽略。如果之前填了真实 Key，改成 `PROXY_MANAGED` 即可。

## 方案 B：用 CC Switch 管理（推荐）

上面是手动配置的方式。如果你同时使用多个 AI 编程工具（Claude Code、Codex、Gemini CLI 等），推荐使用 [CC Switch](https://github.com/farion1231/cc-switch) 统一管理。

### CC Switch 是什么

CC Switch 是一个开源的跨平台桌面应用，可以一键切换 AI 供应商，支持 50+ 内置预设。你不需要手动改 `config.toml`、`auth.json` 等配置文件，点点鼠标就能切换模型。

### 配置步骤

1. 安装 CC Switch（[下载地址](https://github.com/farion1231/cc-switch/releases)）
2. 确保代理脚本正在运行（端口 13000）
3. 打开 CC Switch，切换到 **Codex** 标签页
4. 点右上角 **+** → 选择**自定义配置**（不要选官方预设）
5. 填写：

| 字段 | 填写内容 |
|------|---------|
| 供应商名称 | 小米 MiMo |
| API 请求地址 | `http://127.0.0.1:13000/v1` |
| API Key | 你的 `tp-xxx...` |

> 注意：API 地址填的是**本地代理**的地址，不是小米官方地址。CC Switch 会自动帮你改好 `config.toml` 和 `auth.json`。

6. 保存后，在供应商列表里选中它，点「启用」
7. 重启 Codex Desktop 测试

### CC Switch 的代理 vs 本方案的代理

CC Switch 自身也内置了一个本地代理（默认端口 15721），但它目前（v3.15.0）**不支持** Codex 的 Responses API → Chat Completions 协议转换。如果你直接通过 CC Switch 代理连接小米 API，请求会被原样转发到 `/v1/responses`，小米不支持这个端点，会返回 404。

所以目前的最佳实践是：**CC Switch 用来管理供应商配置，`responses-proxy.mjs` 用来做协议转换**。两者配合使用。

```
Codex → CC Switch 代理 (15721) → responses-proxy.mjs (13000) → 小米 MiMo

或者（更简单）：
Codex → responses-proxy.mjs (13000) → 小米 MiMo
```

如果你选择直接让 Codex 连到 13000 端口（如本文前面的配置方式），CC Switch 仍然可以帮你管理其他工具（如 Claude Code）的供应商。

## 成功后的现象

Codex Desktop 底部模型选择处会显示类似：

```text
Xiaomi MiMo via local ...
```

你问它：

```text
你好，给我做一个自我介绍
```

它可能仍然回答：

```text
你好，我是 Codex...
```

这不代表它还是 GPT，而是因为 Codex Desktop 把“你是 Codex”的系统提示发给了小米模型。

也就是说：

```text
模型 = 小米 MiMo
角色 = Codex
界面 = Codex Desktop
工具 = Codex Desktop 提供
协议转换 = 本地代理
```

## 我们从这次成功里学到了什么

第一，**OpenAI-compatible 不等于完全兼容 Codex Agent**。聊天接口兼容只是第一步，真正难的是工具调用和流式事件。

第二，**本地代理是接入第三方模型最灵活的方式**。它让 Codex Desktop 不需要懂小米协议，小米 API 也不需要懂 Codex 的 Responses 协议。

第三，**Agent 的关键不是只会回答，而是能完成闭环**：

```text
看懂请求 -> 调用工具 -> 接收工具结果 -> 继续推理 -> 输出最终答案
```

第四，**排错要从协议生命周期入手**。看到 `stream disconnected before completion` 时，不要只怀疑网络，更要检查是否发出了完整的 `response.completed`。

第五，**安全比跑通更重要**。API Key 一旦出现在脚本、日志、截图里，就应该轮换。

## 最后

这套方案的本质是：

```text
Codex Desktop 做壳
小米 MiMo 做脑
本地代理做翻译
```

跑通以后，你就可以在 Codex Desktop 里使用小米 MiMo 模型进行代码任务，同时保留 Codex 的工具生态和桌面交互体验。

## 常见报错排查

| 报错信息 | 原因 | 解法 |
|---------|------|------|
| `stream disconnected before completion` | 代理没有发出 `response.completed` 事件 | 检查代理脚本是否正常运行，确认 `sendResponseStream` 函数末尾有 `writeSse(res, "response.completed", ...)` |
| `404 Not Found` | Codex 的请求直接打到了小米 API，跳过了代理 | 检查 `config.toml` 中 `base_url` 是否指向 `127.0.0.1:13000` 而不是小米地址 |
| 代理返回 `MiMo upstream 400` | 模型名不匹配或请求参数不合法 | 确认 `model` 字段是 `mimo-v2.5-pro` 等有效模型名，检查小米 API Key 是否有效 |
| 中文乱码 | SSE 响应头缺少 `charset=utf-8` | 确认代理脚本中 `Content-Type` 包含 `charset=utf-8` |
| 工具调用无响应 | 工具调用格式转换有误 | 对比坑 2 中的格式，确认代理正确包裹了 `function` 字段 |
| `Missing MIMO_API_KEY` | 环境变量未设置 | 运行 `setx MIMO_API_KEY tp-你的key`，然后**重新打开终端** |
| 代理启动后 Codex 无变化 | Codex 缓存了旧配置 | 退出 Codex Desktop 后重新打开 |

## 未来展望

CC Switch [已在 main 分支合入](https://github.com/farion1231/cc-switch/pull/2659) "Codex Chat Completions Routing" 功能，预计在 v3.16.0 或后续版本发布。届时：

- CC Switch 内置代理将原生支持 Codex 的 Responses → Chat Completions 协议转换
- 你只需要在 CC Switch 中给 Codex MiMo 供应商设置 `api_format = "chat_completions"`，然后开启代理接管
- 不再需要单独运行 `responses-proxy.mjs` 桥接脚本

到时这套方案的架构会简化为：

```
Codex → CC Switch 代理 (15721) → 小米 MiMo
```

一步到位，无需额外进程。
