# OpenAI

OpenAI是2015年12月11日由萨姆·奥尔特曼、埃隆·马斯克、彼得·蒂尔等科技领袖创立的一家研究和部署人工智能的公司。2018年，OpenAI发布了第一个大语言模型GPT。

## 1. 演进历史

- 第一阶段：技术引爆，把`大模型`从论文变成10亿人可感知的产品
- 第二阶段：生态定义，用一套API`收编`整个行业
- 第三阶段：战略升维，从`卖模型`到`造基建、控全栈`

OpenAI亲手打开了潘多拉的盒子，然后花十年时间，试图成为盒子的唯一保管者。并在所有人都以为它要躺着收钱时，转身押上全部身家，赌下一个十年。

如果说OpenAI做的是`升维`，从技术到标准再到基建，逐步掌控全产业链。那么DeepSeek做的是`破局`，在算力被封锁、巨头已占位的既定格局下，用极致的工程效率把技术霸权拉下神坛，进而重构全球开源AI的权力版图。

> DeepSeek最大的价值不是被膜拜，而是被超越！


## 2. 核心角色及对话流程示例

### 2.1 四大核心角色

| 角色 | 发送者 | 用途 | 必需性 | 典型内容格式 | 在本实例中的体现 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **system** | 开发者/用户 | 设定AI的长期身份、行为准则、上下文规则 | 可选但推荐 | 纯文本 | **本示例未使用**（请求体只有 `model`/`tools`/`messages` 三层）——正好印证"可选" |
| **user** | 最终用户 | 用户的问题、指令、请求 | 必需 | 纯文本 | 全程只有 **1 条**：「用 Python 抓取百度搜索"旅行包"的第一篇文章，给出标题和链接」，28 轮中永不改动 |
| **assistant** | AI模型 | 1. 直接回答 2. 请求工具调用 3. 基于工具结果的回答 | 多轮对话中必需 | 见示例 | 出现 **28 次**：前 27 次带 `tool_calls`（`content` 为空），第 28 次纯文本收口（`finish_reason="stop"`） |
| **tool** | 外部系统（本地程序） | 工具/函数的执行结果 | 工具调用场景必需 | JSON 字符串（本例为 stdout/stderr 文本） | 回填 **27 条**，其中 6 条尾部带 `[stderr]` 崩溃堆栈（模型的自纠信号） |


### 2.2 对话流程示例：一次完整 28 轮交互

**步骤 1｜第一次请求 —— 入参：构造 `user` + 完整请求；出参：`assistant` 返回（第一次 tool_calls）**

**入参 ①｜构造 `user` 消息（你自己拼的，messages 的起点）**

```json
[
  {
    "role": "user",
    "content": "用 Python 抓取百度搜索\"旅行包\"的第一篇文章，给出标题和链接"
  }
]
```

**入参 ②｜完整请求（4 个请求头 + body 三个顶层字段，把上面的 messages 放进去）**

```jsonc
POST https://opencode.ai/inference/go/openai/v1/chat/completions
Authorization: Bearer $OPENCODE_API_KEY        // ← 认证
x-opencode-session: <稳定 UUID>                // ← 会话粘性，缺失 → 400 MissingSessionID
Content-Type: application/json
User-Agent: my-coding-agent/1.0
{
  "model": "qwen3.8-flash",                   // ← 顶层字段①：用哪个模型
  "tools": [                                   // ← 顶层字段②：工具说明书（可省略）
    {
      "type": "function",
      "function": {
        "name": "run_python",
        "description": "执行 Python 3 代码，返回 stdout 和 stderr。输出截断到 4000 字符。",
        "parameters": {                        // ← 工具入参的 JSON Schema（模型理解工具的唯一依据）
          "type": "object",
          "properties": {
            "code": { "type": "string", "description": "要执行的完整 Python 代码" }
          },
          "required": ["code"]
        }
      }
    }
  ],
  "messages": [                                // ← 顶层字段③：入参①构造的数组原样放进来
    { "role": "user", "content": "用 Python 抓取百度搜索\"旅行包\"的第一篇文章，给出标题和链接" }
  ]
}
```

出参（角色：**assistant**，`finish_reason="tool_calls"`）：

```jsonc
{
  "id": "chatcmpl-02da478f-74d5-43a7-b5dd-8ae4d03b4393",
  "object": "chat.completion",
  "created": 1798360603,
  "model": "qwen3.8-flash",
  "choices": [{
    "index": 0,
    "finish_reason": "tool_calls",          // ← 红绿灯：还有工具要执行，循环继续
    "logprobs": null,
    "message": {
      "role": "assistant",
      "content": "",                        // ← 空字符串（不是 null），模型这轮只调工具不说话
      "reasoning_content": "The user wants me to use Python to scrape Baidu search results...",
      "tool_calls": [{
        "index": 0,
        "id": "call_ae76ece2dedb4055870849e2",   // ← 回填时必须一一配对的 id
        "type": "function",
        "function": {
          "name": "run_python",
          "arguments": "{\"code\": \"\\nimport requests\\nfrom bs4 import BeautifulSoup\\n...（完整约 1300 字符，此处省略）\"}"
                              // ← arguments 是 JSON 字符串，必须 json.loads 才得到 {"code": ...}
        }
      }]
    }
  }],
  "usage": { "prompt_tokens": 361, "completion_tokens": 502, "total_tokens": 863, "cost": 0 }
}
```

**步骤 2｜本地执行 → 回填 —— 入参：解析 arguments + 真执行；出参：`tool` 消息（纯本地，不发请求）**

入参（两步）：

```python
args   = json.loads(tc["function"]["arguments"])   # ① arguments 字符串 → {"code": "..."}
output = run_python(args["code"])                  # ② subprocess 真执行（30s 超时，截断 4000 字符）
```

出参（追加进 messages 的第 3 条，完整三字段）：

```json
{
  "role": "tool",
  "tool_call_id": "call_ae76ece2dedb4055870849e2",   // ← 与步骤 1 的 tool_calls[].id 一一配对
  "content": "���ҵ� 4 �����\n����: ...\n链接: http://www.baidu.com/link?url=Sq2U9..."
}
```

> 上例 `content` 里 `���ҵ�` 这样的**乱码**是真实现象：工具输出是 UTF-8，Windows 终端按 GBK 解码，中文全变成了乱码（`���ҵ� 4 �����` 实为"共找到 4 条结果"）。**模型看到的正是这堆乱码**——它下一轮立刻主动修改了编码方案（见步骤 3 的 `reasoning_content`）。
>
> OpenAI 格式**没有 `is_error` 字段**（那是 Anthropic 的写法）：执行失败时把 `[stderr] + Traceback...` 直接拼进 `content` 即可——本例 6 次失败全靠它触发模型自纠。

**步骤 3｜第二次请求 —— 入参：3 条 messages 的完整请求；出参：`assistant` 返回（第二次 tool_calls）**

完整入参（请求头与步骤 1 完全相同；`model`/`tools` 每轮必带、同步骤 1）：

```jsonc
{
  "model": "qwen3.8-flash",
  "tools": [ /* 与步骤 1 完全相同，每轮都要带 */ ],
  "messages": [
    // [0] user：原话，28 轮永不改动
    { "role": "user", "content": "用 Python 抓取百度搜索\"旅行包\"的第一篇文章，给出标题和链接" },

    // [1] assistant：上一轮返回【原样回传】——content / reasoning_content / tool_calls 一字不动
    {
      "role": "assistant",
      "content": "",
      "reasoning_content": "The user wants me to use Python to scrape Baidu search results...",
      "tool_calls": [{
        "index": 0,
        "id": "call_ae76ece2dedb4055870849e2",
        "type": "function",
        "function": { "name": "run_python", "arguments": "{\"code\": \"...\"}" }   // ← 原文
      }]
    },

    // [2] tool：步骤 2 刚回填的执行结果（内容即步骤 2 中的乱码输出，原文略）
    { "role": "tool",
      "tool_call_id": "call_ae76ece2dedb4055870849e2",
      "content": "（步骤 2 回填的乱码输出，原文略）" }
  ]
}
```

出参（角色：**assistant**，仍是 `tool_calls`——模型看到上一轮乱码，这轮主动换编码方案）：

```jsonc
{
  "id": "chatcmpl-aec2066c-a2f9-4bea-bbc1-7206cc4306b9",
  "choices": [{
    "finish_reason": "tool_calls",              // ← 还没完，循环继续
    "message": {
      "role": "assistant",
      "content": "",
      "reasoning_content": "The output seems to have encoding issues. Let me fix the encoding and try again...",
      "tool_calls": [{
        "index": 0,
        "id": "call_de75254b7bea43cd9c3a3a5e",   // ← 新 id，下一轮用它配对
        "type": "function",
        "function": {
          "name": "run_python",
          "arguments": "{\"code\": \"...resp.encoding = resp.apparent_encoding...\"}"
        }
      }]
    }
  }],
  "usage": { "prompt_tokens": 1015, "completion_tokens": 431, "total_tokens": 1446, "cost": 0 }
}
```

> `prompt_tokens` 从 361 → 1015：**messages 变长，每轮入参都更贵**，这是循环的代价。

**步骤 4｜第 2–27 轮的往返：重复「步骤 2 + 步骤 3」（省略）**

入参 = 同步骤 3 的完整请求（`model`/`tools` 不变，messages 每轮变长）；出参 = 同步骤 3 的 `tool_calls`（直到第 28 轮变为 `stop`）。结构与上文完全相同，每轮固定新增 1 条 `assistant` + 1 条 `tool`：

| 轮次 | messages 数 | finish_reason | 这段发生了什么 |
|---|---|---|---|
| 1 | 1 | tool_calls | 首次抓取（步骤 1 已展开） |
| 2 | 3 | tool_calls | 修编码（步骤 3 已展开） |
| 3–9 | 5–17 | tool_calls | 页面结构探测、编码检测、结果首次存盘 |
| 10–20 | 19–39 | tool_calls | 撞验证码 → Session+Cookie 方案、文件接力 |
| 21–27 | 41–53 | tool_calls | hex 绕开控制台乱码、广告分类核对、落盘 |
| **28** | **55** | **stop** | 收口（步骤 5 展开） |

**步骤 5｜第 28 轮 —— 入参：55 条 messages 的完整请求；出参：`assistant` 最终答案（循环终止）**

完整入参（请求头与步骤 1 完全相同）：messages 已有 **55 条**（结构示意，中间省略）：

```jsonc
{
  "model": "qwen3.8-flash",
  "tools": [ /* 同前，每轮必带 */ ],
  "messages": [
    { "role": "user", "content": "用 Python 抓取百度搜索..." },
    // [1..54] assistant×27 + tool×27 交替累积（前 27 轮的全部历史，assistant 全部原样回传）
    { "role": "assistant", "content": "", "tool_calls": [ /* 第 27 轮的调用 */ ] },          // [53]
    { "role": "tool", "tool_call_id": "call_...", "content": "Done! Results saved to FINAL_OUTPUT.txt..." }  // [54]
  ]
}
```

出参（角色：**assistant**，`finish_reason="stop"`，**message 里没有 `tool_calls` 字段**）：

```jsonc
{
  "id": "chatcmpl-75993d61-1fae-43cc-81fa-252b7f3d9e9e",
  "choices": [{
    "finish_reason": "stop",               // ← 红绿灯变红：没要工具 → 程序退出循环
    "message": {
      "role": "assistant",
      "content": "根据 Python 抓取结果，以下是最终输出：\n\n## 🔍 百度搜索「旅行包」— 第一条文章结果\n\n| **标题** | 旅行包(为旅行或者旅游而准备的箱包) - 百度百科 |\n| **真实 URL** | https://baike.baidu.com/item/旅行包/9485015 |...",
                          // ← 最终答案直接交给用户
      "reasoning_content": "I think I have all the info needed. Let me present the answer cleanly."
                          // ← 停止的决策原文：模型判断信息已足够
    }
  }],
  "usage": { "prompt_tokens": 27501, "completion_tokens": 1021, "total_tokens": 28522,
             "prompt_tokens_details": { "cached_tokens": 25600 }, "cost": 0 }
}
```

客户端只需一行判定即结束：`if finish_reason != "tool_calls": print(content); break` —— 28 轮交互到此收口。

**全流程小结：消息 ↔ 角色 ↔ 产生者/消费者**

| 步骤 | 消息 | 角色 | 谁产生 | 谁消费 | 本例数量 |
|---|---|---|---|---|---|
| 1 | 用户问题 | `user` | 客户端构造 | 模型 | 1 条 |
| 1/3/4 | 带 `tool_calls` 的返回 | `assistant` | 模型 | 客户端（触发本地执行） | 27 次 |
| 2/4 | 工具执行结果 | `tool` | 客户端回填 | 模型（下一轮决策依据） | 27 条 |
| 5 | 最终答案 | `assistant` | 模型 | 客户端（交给用户） | 1 次 |
| 全程 | 系统设定 | `system` | —（本例未使用） | — | 0 条 |

**贯穿全程的三个不变量**：① `messages` 只增不改，助手历史（含 `reasoning_content`、`tool_calls`）必须原样回传；② `tool_calls[].id` ↔ `tool_call_id` 一一配对；③ 循环方向只看 `finish_reason`——`"tool_calls"` 继续，`"stop"` 退出。

### 2.3 MCP

MCP 是 Anthropic 公司推出的 "模型上下文协议"（Model Context Protocol），定义了大语言模型（LLM）与外部世界连接的开放标准，是构建在模型原生 tools（Function Calling）能力之上的一层编排与抽象层。

tools 只解决了 "让模型能输出函数名和参数" 这一个问题，MCP 解决的是：这些函数从哪来？（多个服务、动态安装），如何安全地调用？（权限、沙箱），如何传输大数据？（分块、流式），如何支持非函数类需求？（读取资源、获取提示模板）。

当模型 API 不支持原生的 tools 参数时，客户端会将工具描述拼接到系统提示词中作为降级方案。在目前生态中，由于并非所有模型都支持 function calling，这种拼接方式仍被广泛使用，是一种兼容性很强的落地手段

工作流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Client as MCP客户端
    participant LLM as 大语言模型
    participant MCPServer as MCP服务器<br>(天气服务)

    Note over Client,MCPServer: 阶段1：连接与发现
    Client->>+MCPServer: 1. 建立连接 (stdio/HTTP)
    MCPServer-->>-Client: 2. 初始化握手，确认协议版本
    Client->>+MCPServer: 3. 请求可用工具列表 (tools/list)
    MCPServer-->>-Client: 4. 返回工具列表 (如 get_weather)

    Note over User,LLM: 阶段2：用户交互与意图理解
    User->>Client: 5. "大连今天天气怎么样？"
    Client->>+LLM: 6. 转发用户问题 + MCP工具定义
    LLM-->>-Client: 7. 返回结构化请求<br>(函数名: get_weather, 参数: city=大连)

    Note over Client,MCPServer: 阶段3：MCP调用与数据获取
    Client->>+MCPServer: 8. 请求调用工具 (tools/call)
    MCPServer-->>-Client: 9. 返回天气数据 (JSON格式)

    Note over Client,LLM: 阶段4：结果合成与最终回答
    Client->>+LLM: 10. 再次提问 + MCP工具返回结果
    LLM-->>-Client: 11. 生成最终自然语言回答
    Client->>User: 12. "大连今天多云转小雨，气温11℃到18℃..."
```



## 3. 主流大模型的API调用

| 维度       | Chat Completions API（2023.03 诞生）                         | Responses API（2025.03 诞生）                                |
| ---------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 核心定位   | 无状态的对话补全（Chat AI）                                  | 面向智能体（Agentic AI）的统一接口与运行时                   |
| 状态管理   | 完全无状态，需在客户端维护并每次发送完整对话历史             | 支持有状态与无状态双模式：可通过 `previous_response_id` 或服务端会话（Conversations）由服务端托管状态，也支持客户端手动拼接 |
| 输入格式   | 仅支持 `messages` 消息数组                                   | 更灵活：支持纯文本字符串、消息数组，以及多模态内容块（如图片、视频） |
| 系统指令   | 作为 `messages` 数组中的一条特殊消息 (`role: "system"`)      | 独立的 `instructions` 字段，与用户输入解耦                   |
| 工具调用   | 仅支持自定义函数（Function Calling），需客户端手动编写循环执行并回传结果 | 原生支持内置工具（如网页搜索、文件搜索、代码解释器、计算机使用等）及 MCP 协议，服务端自动完成“思考-行动-观察”闭环 |
| 响应结构   | 单个模型响应，内容嵌套在 `choices[0].message.content` 中     | 返回包含多种类型项（如推理过程、工具调用、最终回复）的 `output` 数组，支持流式输出思维链（Reasoning Summary） |
| 成本与性能 | 每次请求都需为完整历史重新计算，Token 开销随对话轮次线性增长 | 内置上下文缓存（Session Cache）与自动压缩（Compaction）机制，显著降低多轮对话的推理延迟与成本 |

### 3.1 月之暗面 / Kimi chat

- API key申请地址：https://platform.moonshot.cn/console/api-keys
- API文档地址：https://platform.moonshot.cn/docs
- API定价信息：https://platform.moonshot.cn/docs/price/chat


### 3.2 百度 / 文心一言

- API key申请地址：https://console.bce.baidu.com/qianfan/ais/console/applicationConsole/application
- API文档地址：https://cloud.baidu.com/doc/WENXINWORKSHOP/s/flfmc9do2
- API定价信息：https://cloud.baidu.com/doc/WENXINWORKSHOP/s/Blfmc9dlf


### 3.3 智谱 / GLM

- API key申请地址：https://bigmodel.cn/usercenter/apikeys
- API文档地址：https://bigmodel.cn/dev/api
- API定价信息：https://open.bigmodel.cn/pricing


### 3.4 MiniMax

- API key申请地址：https://platform.minimaxi.com/user-center/basic-information/interface-key
- API文档地址：https://platform.minimaxi.com/document/notice
- API定价信息：https://platform.minimaxi.com/document/price


### 3.5 阿里 / 通义千问 （Qwen）

- API key申请地址：https://dashscope.console.aliyun.com/apiKey
- API文档地址：https://help.aliyun.com/zh/dashscope/developer-reference
- API定价信息：https://dashscope.console.aliyun.com/billing


1. 创建对话请求

```bash
curl -X POST https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions \
-H "Authorization: Bearer $DASHSCOPE_API_KEY" \
-H "Content-Type: application/json" \
-d '{
    "model": "qwen-plus",
    "messages": [
        {
            "role": "system",
            "content": "You are a helpful assistant."
        },
        {
            "role": "user",
            "content": "你是谁？"
        }
    ]
}'
```

2. 创建向量请求

```bash
curl --location 'https://dashscope.aliyuncs.com/compatible-mode/v1/embeddings' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data '{
    "model": "text-embedding-v4",
    "input": "风急天高猿啸哀，渚清沙白鸟飞回，无边落木萧萧下，不尽长江滚滚来",  
    "dimensions": "1024",  
    "encoding_format": "float"
}'
```

3. 创建重排序请求

```bash
curl --request POST \
  --url https://dashscope.aliyuncs.com/compatible-api/v1/reranks \
  --header "Authorization: Bearer $DASHSCOPE_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
        "model": "qwen3-rerank",
        "documents": [
                "文本排序模型广泛用于搜索引擎和推荐系统中，它们根据文本相关性对候选文本进行排序",
                "量子计算是计算科学的一个前沿领域",
                "预训练语言模型的发展给文本排序模型带来了新的进展"
        ],
        "query": "什么是文本排序模型",
        "top_n": 2,
        "instruct": "Given a web search query, retrieve relevant passages that answer the query."
}'
```


### 3.6 科大讯飞 / 讯飞星火 （Spark）

- API key申请地址：https://console.xfyun.cn/services/cbm
- API文档地址：https://www.xfyun.cn/doc/spark/Web.html
- API定价信息：https://xinghuo.xfyun.cn/sparkapi


### 3.7 DeepSeek（深度求索）

- API key申请地址：https://platform.deepseek.com/api_keys
- API文档地址：https://platform.deepseek.com/api-docs/zh-cn/
- API定价信息：https://platform.deepseek.com/api-docs/zh-cn/pricing


### 3.8 硅基流动

- API key申请地址：https://cloud.siliconflow.cn/me/account/ak
- API文档地址：https://docs.siliconflow.cn/cn/api-reference/chat-completions/chat-completions
- API定价信息：https://www.siliconflow.cn/pricing

1. 创建对话请求（OpenAI）

```bash
curl --request POST \
  --url https://api.siliconflow.cn/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "deepseek-ai/DeepSeek-V4-Flash",
    "messages": [
      {"role": "system", "content": "你是一个游戏达人。"},
      {"role": "user", "content": "请介绍一下你自己。"}
    ]
  }'
```

2. 创建对话请求（Anthropic）

```bash
curl --request POST \
  --url https://api.siliconflow.cn/v1/messages \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "deepseek-ai/DeepSeek-V4-Flash",
    "messages": [
      {"role": "user", "content": "Hello, please introduce yourself."}
    ],
    "max_tokens": 4096
  }'
```

3. 创建嵌入请求

```bash
curl -X POST https://api.siliconflow.cn/v1/embeddings \
  -H "Authorization: Bearer $SILICONFLOW_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "input": "Hello, world!",
    "model": "Qwen/Qwen3-VL-Embedding-8B"
  }'
```

4. 创建重排序请求

```bash
curl -X POST https://api.siliconflow.cn/v1/rerank \
  -H "Authorization: Bearer $SILICONFLOW_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "BAAI/bge-reranker-v2-m3",
    "query": "Apple",
    "documents": ["apple", "banana", "fruit", "vegetable"],
    "return_documents": true,
    "top_n": 4
  }'
```


### 3.9 OpenCode / Go

OpenCode 不是模型厂商，而是模型聚合订阅服务（Go 套餐）：按月付费开通后，通过统一端点调用其精选模型目录（目前 42 个模型，含 chat / decision / embedding 三类，开源与主流闭源模型均有覆盖）。

- API key申请地址：https://opencode.ai/console/
- API文档地址：https://opencode.ai/zh/docs/console/api/
- API定价信息：https://opencode.ai/zh/docs/console/go/

1. 订阅Go

![](../../assets/_images/deploy/openai/go_sub.png)

2. 设置apikey

![](../../assets/_images/deploy/openai/go_api_keys.png)

3. 管理模型

![](../../assets/_images/deploy/openai/go_models.png)

管理的是**控制台模型**，获取列表：

```bash
curl https://opencode.ai/console/api/v1/models \
  -H "Authorization: Bearer $OPENCODE_API_KEY"
```

返回工作区全部可用模型（按提供商分组：`opencode`、`opencode-go` 及已连接的第三方），用于确认整体可用范围。

4. 管理go模型

![](../../assets/_images/deploy/openai/go_zen_models.png)

管理的是 **Go 模型**，获取列表：

```bash
curl https://opencode.ai/inference/go/v1/models \
  -H "Authorization: Bearer $OPENCODE_API_KEY"
```

仅返回 Go 套餐管理的模型（42 个），每个带 `go.monthly_usage` 字段，标明 Go / Go Plus / Go Teams 三档套餐下该模型的每月美元额度。

> **总结**：两个列表的调用地址不同，不要混合调用——控制台列表只用来"看"，其中非 Go 模型需按各自来源单独开通和计费；实际发起对话请求时，只开通 Go 套餐就用 Go 列表中的模型、固定走 `https://opencode.ai/inference/go/...` 端点，模型与端点要配套使用。


> **与主流厂商 API 的唯一协议差异**：请求必须携带 `x-opencode-session` 请求头（每段对话一个稳定的 UUID，同对话内保持不变），缺失会返回 `400 MissingSessionID`。原因：订阅制额度按会话归集、提示词缓存需要会话粘性路由。embedding / decisions 端点不需要该头。


5. 创建对话请求（OpenAI）

```bash
SESSION_ID=$(uuidgen)   # 每段对话生成一个稳定 UUID，同对话内复用

curl --request POST \
  --url https://opencode.ai/inference/go/openai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENCODE_API_KEY" \
  -H "x-opencode-session: $SESSION_ID" \
  -H "User-Agent: my-coding-agent/1.0" \
  -d '{
    "model": "qwen3.8-flash",
    "messages": [
      {"role": "system", "content": "你是一个有用的助手"},
      {"role": "user", "content": "你好，请介绍一下你自己"}
    ]
  }'
```

6. 创建对话请求（Anthropic）

```bash
curl --request POST \
  --url https://opencode.ai/inference/go/anthropic/v1/messages \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENCODE_API_KEY" \
  -H "x-opencode-session: $SESSION_ID" \
  -d '{
    "model": "qwen3.8-flash",
    "max_tokens": 1024,
    "system": "你是一个游戏达人",
    "messages": [
      {"role": "user", "content": "你好，请介绍一下你自己"}
    ]
  }'
```

> Anthropic 格式要求 `max_tokens` 必填，系统提示词使用顶层 `system` 字段而非 messages 中的 system 角色；认证与 OpenAI 格式一致，只用 `Authorization: Bearer`（官方文档：https://opencode.ai/zh/docs/console/api/inference/#anthropic-messages ）。

## 4. 护栏

前几章完成了"能调用"——第 2 章用 28 轮跑通了一次完整对话。但真实调用会遇到各种失控：轮次停不下来、上下文越滚越大、工具输出无界、危险操作直接放行。本章在自己调用模型的基础上，逐类补充护栏，让调用更安全、更可控。

### 4.1 循环护栏 —— 轮次与预算

**场景**：开放式任务会让模型连续几十轮调用工具，而每轮请求都要携带全部历史，prompt 逐轮膨胀——**单轮请求成本线性上升**（第 50 轮要把前 49 轮累积的近 100 条消息原样重发），**任务全程累计成本近似平方级**；任务跑偏、或模型卡在自我纠结（反复改同一段代码）时，没有刹车的循环会无限烧下去，且没有任何花费上限。

**办法**：设置 `MAX_ROUNDS` —— 带工具循环的最大轮数；可再叠加**累计 token 预算**（`BUDGET_TOKENS`）或**墙钟超时**——轮次管次数、预算管钱，累计超限同样触发收尾。

**目的**：停止带工具循环 → 优雅收尾（追加禁止调用的指令 + `tool_choice="none"`，让模型基于已有信息总结）。

**代码实例**：

```python
MAX_ROUNDS = 10          # 阈值：带工具循环的最大轮数（收尾为额外 1 次，实际最多 MAX_ROUNDS + 1 次请求）
BUDGET_TOKENS = 200000   # 可选阈值：累计 token 预算——轮次管次数，预算管钱

finished = False         # 区分"正常收口"与"被轮次闸拦下"

for round_no in range(1, MAX_ROUNDS + 1):
    # ……组请求 → 发请求 → 解析 finish_reason → 执行工具 → 回填……
    if finish != "tool_calls":
        finished = True        # 模型自然说完，正常收口
        break
    if used_tokens > BUDGET_TOKENS:   # 预算闸：累计超限同样收口
        finished = True
        break

if not finished:               # 触发动作：被轮次闸拦下 → 优雅收尾
    messages = guard_context(messages)   # 收尾前同样做上下文体检（此刻往往是上下文最长点）
    messages.append({"role": "user",
                     "content": "已达轮次上限，工具已停用。请基于已有信息直接给出总结回答，不要调用任何工具。"})
    resp = requests.post(API_URL, headers={...},
                         json={"model": MODEL, "tools": TOOLS,
                               "tool_choice": "none", "messages": messages})
```

**说明**：

1. **收尾要"指令 + `tool_choice="none"`"双保险**：只去掉 `tools` 不够——历史里残留的工具调用消息会诱导模型延续工具语境，本端点实测返回 `finish_reason=tool_calls` 和空 `content`；`none` 在协议层禁止，指令在语义层禁止。另外 `tool_choice` 必须与 `tools` **同时出现**——孤立的 `tool_choice` 部分网关会直接报错，这就是收尾请求仍带着 `tools` 的原因。
2. **软熔断而不是硬熔断**：到限后仍放行**一次有界的收尾调用**，把半成品兑换成交付物（已完成什么 / 还缺什么 / 下一步），多一次调用的成本远小于任务报废。

### 4.2 上下文护栏 —— 截断与裁剪

**场景**：工具可能返回几十万字符（整页 HTML、大文件），全量回填会撑爆上下文；对话历史只增不减，长任务必然撞上上下文窗口——轻则请求报错被拒，重则早期历史被静默挤掉、模型"失忆"；截断时如果不告知，模型会以为拿到了全部输出，基于残缺信息编造。（与第 2 章不变量①的边界：**"不改"仍然成立**——裁剪不改写任何保留消息的内容、不打乱顺序与配对；突破的是"只增"——它是**超限后的受控降级例外**，且成对整单元丢弃，因此不破坏不变量②。）

**办法**：设置 `TRUNCATE`（单条输出截断上限）和 `CONTEXT_CHAR_LIMIT`（messages 总字符阈值）。

**目的**：超长输出截断并打标记告知真实长度；每次请求前体检，超限按**单元**裁剪旧历史——保留首单元（用户原始需求）和最近 N 个单元。

**代码实例**：

```python
TRUNCATE = 4000                # 单条输出截断上限（字符）
CONTEXT_CHAR_LIMIT = 20000     # 字符是近似口径（中文≈1 字 1 token、英文≈4 字符 1 token，且含结构开销，偏保守）
                               # 阈值 ≈ 窗口 × 60% − 输出预留；生产上用 tokenizer 精算替代 len(str(m))
KEEP_UNITS = 4                 # 超限后保留：首单元 + 最近 N 个单元

# 防线①：截断透明化（工具执行处）
if len(out) > TRUNCATE:
    out = out[:TRUNCATE] + f"\n...[输出已截断：共 {len(out)} 字符，仅显示前 {TRUNCATE} 字符]"

def message_units(messages):
    """单元 = assistant(tool_calls) 开启 + 其后连续的 tool 回填（并行多条 tool 整体并入）；
    开头连续的 system / user 前缀强制并入首单元，保证目标消息永不被裁。"""
    units, cur = [], []
    for m in messages:
        if (m["role"] == "tool" and cur
                and cur[0].get("role") == "assistant" and cur[0].get("tool_calls")):
            cur.append(m)                      # 并行工具调用也整体并入，不拆散
            continue
        if cur:
            units.append(cur)
        cur = [m]
    if cur:
        units.append(cur)
    i = 1                                      # 前缀合并：system / user 不会被裁掉
    while i < len(units) and all(x["role"] in ("system", "user") for x in units[i]):
        units[0] = units[0] + units[i]
        i += 1
    return units

def guard_context(messages):
    total = sum(len(str(m)) for m in messages)
    if total <= CONTEXT_CHAR_LIMIT:
        return messages
    units = message_units(messages)
    keep, trimmed = KEEP_UNITS, [units[0]]
    while keep >= 1:                           # 复检：裁完仍超限就继续收紧保留窗口
        cand = [units[0]] + [u for u in units[-keep:] if u is not units[0]]
        if sum(len(str(m)) for u in cand for m in u) <= CONTEXT_CHAR_LIMIT:
            trimmed = cand
            break
        keep -= 1
    kept = [m for u in trimmed for m in u]
    if len(kept) < len(messages):              # 已省略占位：与截断标记同一原则
        head, rest = trimmed[0], [m for u in trimmed[1:] for m in u]
        kept = head + [{"role": "user",
                        "content": f"[上下文护栏：中间 {len(messages) - len(kept)} 条旧消息已省略]"}] + rest
    return kept
```

**说明**：

1. **截断必须带标记**：无声截断会让模型把片段当成全部、基于残缺信息编造；追加 `[输出已截断：共 X 字符]` 后，"信息被切掉"变成模型可感知的边界——模型知道下面还有，才会主动改进取数策略，而不是硬啃截断后的片段。
2. **裁剪按单元不按条，且要复检**：`assistant(tool_calls)` 和它的 `tool` 回填必须同进同出（含一个 assistant 并行调多个工具的情形），拆散会留下孤儿 tool 消息、破坏 id 配对（**不变量②**）——`message_units` 把配对绑成整体再丢弃，**配对完整性优先于压缩率**；system / user 前缀并入首单元永远保留。一次裁完必须**复检**是否达标，不达标继续收紧保留窗口——裁到极限（只剩首单元）仍超限时，说明阈值小于单个单元峰值（参数不自洽），裁剪已无能为力，需摘要压缩或报错接手。
3. **裁剪会打断提示词缓存**：缓存按**前缀**命中，从中间删单元后，后续请求的前缀与已缓存前缀分叉，命中率断崖下跌，实际成本可能不降反升。因此手段有优先级：先靠防线①（输出截断）、分页取数、大结果落盘只回引用路径来控长度；**"删中间历史"是最后手段**——且要一次删够、留足余量，避免每轮在阈值附近反复触发裁剪、缓存连续失效。

### 4.3 请求护栏 —— 超时与重试

**场景**：网络请求天然不可靠——超时、连接被重置、网关 5xx、限流 429 随时可能发生。循环里一次瞬时故障如果直接崩掉，整个任务报废、前面所有轮次的投入全损；而盲目密集重试，又会在服务端故障时落井下石、放大故障。

**办法**：设置 `HTTP_TIMEOUT`（单次请求超时）、`MAX_RETRY`（最大重试次数）和 `BACKOFF_BASE`（退避基数，等待时间指数增长）。

**目的**：瞬时故障（超时 / 连接错误 / 429 / 5xx）自动退避重试、恢复服务后继续；不可重试的错误（其余 4xx）立即失败、不浪费重试额度；重试耗尽后明确上抛，交给上层决策。

**代码实例**：

```python
HTTP_TIMEOUT = 60          # 单次 HTTP 请求超时（秒）
MAX_RETRY = 3              # 瞬时故障最大重试次数
BACKOFF_BASE = 1.0         # 退避基数（秒）：1 → 2 → 4 指数增长

def post_with_retry(payload):
    err = ""
    for attempt in range(1, MAX_RETRY + 1):
        try:
            resp = requests.post(API_URL, headers=headers, json=payload,
                                 timeout=HTTP_TIMEOUT)
        except (requests.exceptions.Timeout, requests.exceptions.ConnectionError) as e:
            err = f"{type(e).__name__}"           # 网络层故障：可重试
        else:
            if resp.status_code < 400:
                return resp                       # 成功，直接返回
            if resp.status_code == 429 or resp.status_code >= 500:
                err = f"HTTP {resp.status_code}"  # 限流 / 服务端故障：可重试
            else:
                resp.raise_for_status()           # 其余 4xx：请求本身有问题，立即失败
        if attempt < MAX_RETRY:
            wait = BACKOFF_BASE * (2 ** (attempt - 1))
            print(f"  [护栏③] 第 {attempt} 次失败（{err}），退避 {wait:g}s 后重试")
            time.sleep(wait)
    raise RuntimeError(f"请求失败，已重试 {MAX_RETRY} 次：{err}")
```

**说明**：

1. **必须区分"可重试"与"不可重试"**：超时、连接错误、429、5xx 是瞬时故障，重试有意义；其余 4xx（400 参数错、401 密钥失效、403 无权限）是**请求本身的问题**——重试一百次结果也一样，还白白消耗重试额度，所以立即 `raise`。实测：密钥过期返回 401，护栏在第 1 次尝试内直接失败、0 次重试。
2. **指数退避而不是固定间隔**：等待 1s → 2s → 4s 逐次翻倍——服务端故障时密集重试等于落井下石（放大对方压力，也放大自己的失败率）；退避给故障恢复留出时间，让重试节奏迅速稀释。（更完备的实现还会叠加随机抖动，避免多个客户端同时重试形成同步踩踏。）
3. **耗尽后明确上抛**：`RuntimeError` 带着"重试了几次、最后一次是什么错"抛给上层——循环护栏的收尾逻辑或人可以据此决策，而不是静默卡死。

<!-- 后续新增参数追加于此 -->
