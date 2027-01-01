# OpenAI Chat Completions API 的请求与响应结构

## 1. 概览

`POST https://api.openai.com/v1/chat/completions`

认证信息放在 HTTP 请求头中，模型标识和对话历史放在 JSON 请求体中。本文介绍非流式 Chat Completions 的常用字段。各模型支持的参数可能不同。

**请求中的 `messages` 是按顺序排列的对话历史，响应中的 `choices` 是基于同一段历史生成的平行候选回答。**

假设用户问「怎么打招呼？」，模型给出了两个候选回答。

```text
同一段对话历史
├── choices[0] → 「你好！」
└── choices[1] → 「嗨！」
```

如果选择「嗨！」，下一轮请求的 `messages` 就依次包含用户原来的问题、助手的「嗨！」和用户的追问。另一个候选不会自动进入对话。

## 2. 请求结构（Request Schema）

Hello 示例：[请求体](samples/chat-completions-request.json) → [响应体](samples/chat-completions-response.json)。请求省略了 `n`，默认生成一个候选回答。

```text
请求体
├── model
├── messages
│   └── [0]
│       ├── role
│       └── content
├── n
├── tools
├── tool_choice
├── temperature
├── stream
└── max_completion_tokens
```

下面是另一个例子，用一条用户消息请求两个候选回答。实际调用时，将 `MODEL_ID` 替换为支持 `n: 2` 的模型标识。

```json
{
  "model": "MODEL_ID",
  "messages": [
    {"role": "user", "content": "怎么打招呼？"}
  ],
  "n": 2
}
```

| 字段 | 类型 | 作用 |
| --- | --- | --- |
| `model` | string，必填 | 选择模型 |
| `messages` | array，必填 | 消息对象列表。每条消息的可用字段取决于角色 |
| `tools` | array | 声明可用工具。函数工具通常包含名称、描述和参数的 JSON Schema |
| `tool_choice` | string 或 object | 控制工具选择。常见值有禁止调用的 `none`、允许自行选择的 `auto`、要求调用的 `required`，也可指定工具 |
| `temperature` | number | 调整采样随机性，部分模型限制此参数 |
| `stream` | boolean | 默认关闭。开启后通过 SSE 分块返回增量内容 |
| `max_completion_tokens` | integer | 限制生成预算，包括可见输出和推理 token |
| `n` | integer | 请求的候选回答数，默认 1，模型支持情况各异 |

### 消息角色

`role` 说明消息来自谁，也决定哪些字段适用。`content` 可以是文本，也可以是由多个内容块组成的数组，具体取决于角色和模型。

| 角色 | 对话中的职责 |
| --- | --- |
| `developer` / `system` | 提供应用指令。按模型支持选择相应角色 |
| `user` | 提供用户问题和输入材料 |
| `assistant` | 保存模型先前的回答或工具调用请求 |
| `tool` | 返回工具执行结果，用 `tool_call_id` 对应先前的调用 |

## 3. 响应结构（Response Schema）

[查看完整的非流式 JSON 响应样例](samples/chat-completions-response.json)

普通文本回答的正文位于 `choices[0].message.content`。部分字段可能省略，也可能返回 `null`。

```text
ChatCompletion
├── id
├── object
├── created
├── model
├── choices
│   └── [0]
│       ├── index
│       ├── message
│       │   ├── role
│       │   ├── content
│       │   ├── refusal
│       │   ├── annotations
│       │   └── tool_calls
│       ├── finish_reason
│       └── logprobs
├── usage
│   ├── prompt_tokens
│   ├── completion_tokens
│   ├── total_tokens
│   ├── prompt_tokens_details
│   └── completion_tokens_details
├── service_tier
└── system_fingerprint
```

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `id` | string | 本次生成结果的唯一标识 |
| `object` | string | 非流式响应的对象类型为 `chat.completion` |
| `created` | integer | 创建时间，Unix 时间戳（秒） |
| `model` | string | 实际使用的模型标识 |
| `choices` | array | 候选结果列表，每个元素包含一条助手消息及其生成信息 |
| `usage` | object | 整次请求的 token 用量，详见第 4 节 |
| `service_tier` | string 或 null | 处理请求时使用的服务层级 |
| `system_fingerprint` | string 或 null | 后端配置标识 |

### 候选项与助手消息

以下路径以单个候选项 `choices[i]` 为起点。

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `index` | integer | 候选编号，不表示对话轮次或质量排名 |
| `message` | object | 助手生成的消息 |
| `message.role` | string | 固定为 `assistant` |
| `message.content` | string 或 null | 可见正文。请求调用工具时可能为空 |
| `message.refusal` | string 或 null | 单独返回的拒绝说明 |
| `message.annotations` | array | 正文标注，例如引用网页的网址、标题和对应字符区间 |
| `message.tool_calls` | array | 助手请求执行的工具调用列表 |
| `finish_reason` | string | 该候选停止生成的原因 |
| `logprobs` | object 或 null | 输出 token 的对数概率信息 |

## 4. 核心概念（Core Concepts）

### 工具调用的消息顺序

一次用户提问触发了两次模型调用。四份 JSON 来自同一次实际运行。为保护隐私，样例改写了用户提问、文件列表和最终回答，替换了响应与调用 ID，并清除了后端指纹。模型版本和 token 用量保留原值，因此用量对应原始文本。

| 模型调用 | 请求 | 响应 |
| --- | --- | --- |
| 第一次 | [请求体](samples/tool-call-request.json) 包含 `system` 和 `user` 两条消息，`tools` 声明可用的函数 | [工具调用](samples/tool-call-response.json) 中，助手请求执行 `ls`，结束原因为 `tool_calls` |
| 第二次 | [回传工具结果](samples/tool-call-follow-up.json) 时，程序在原有消息后追加 `assistant` 和 `tool` 两条消息 | [最终回答](samples/tool-call-final-response.json) 中，助手根据目录内容回答，结束原因为 `stop` |

对照第一次响应中的 `choices[0].message.tool_calls[0].id` 和第二次请求中的 `messages[3].tool_call_id`。两处的 `call_example` 把工具请求与执行结果关联起来。

### 多个候选回答与多个工具调用

假设选中的回答要求读取两个文件。即使只选择了一个 `choice`，它的 `message.tool_calls` 里仍可能有两个调用。按各自的调用 ID 返回结果，模型才能把每份内容对应到正确的文件。

### 生成结束原因

| `finish_reason` | 含义及处理方式 |
| --- | --- |
| `stop` | 正常结束或命中停止序列。仍需检查正文和拒绝信息，任务是否完成要另行验证 |
| `length` | 触及长度限制，正文或工具参数可能不完整 |
| `tool_calls` | 检查工具名、参数和权限。保留原始助手消息，并为每个调用返回对应的工具结果 |
| `content_filter` | 输出受到内容过滤，可能不完整 |
| `function_call` | 旧版函数调用形式，新实现通常处理 `tool_calls` |

### Token 用量

| `usage` 字段 | 类型 | 含义 |
| --- | --- | --- |
| `prompt_tokens` | integer | 输入用量 |
| `completion_tokens` | integer | 生成用量，包含各候选的消耗 |
| `total_tokens` | integer | 输入与生成用量之和 |
| `prompt_tokens_details` | object 或 null | 输入明细，如缓存命中的 token 数 |
| `completion_tokens_details` | object 或 null | 生成明细，如推理 token 数 |

在 Hello 样例中，输入 11 个 token，生成 17 个，共 28 个。其中 7 个推理 token 已计入生成量，无需再加一次。

## 5. 官方参考

- [OpenAI Chat API 参考文档](https://developers.openai.com/api/reference/resources/chat)
