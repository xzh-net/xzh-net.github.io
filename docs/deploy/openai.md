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

**步骤 1：第一次请求**（入参：构造 `user` 消息 + 完整请求；出参：`assistant` 第一次返回 `tool_calls`）

**入参①：构造 `user` 消息**（你自己拼的，messages 的起点）

```json
[
  {
    "role": "user",
    "content": "用 Python 抓取百度搜索\"旅行包\"的第一篇文章，给出标题和链接"
  }
]
```

**入参②：完整请求**（4 个请求头 + body 三个顶层字段，把上面的 messages 放进去）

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

出参（角色 `assistant`，`finish_reason="tool_calls"`）：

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

**步骤 2：本地执行并回填**（入参：解析 `arguments` + 真执行；出参：`tool` 消息，纯本地不发请求）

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

**步骤 3：第二次请求**（入参：3 条 messages 的完整请求；出参：`assistant` 第二次返回 `tool_calls`）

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

出参（角色 `assistant`，仍是 `tool_calls`——看到上一轮乱码，模型这轮主动换了编码方案）：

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

> `prompt_tokens` 从 361 涨到 1015——messages 变长，每轮入参都更贵，这就是循环的成本。

**步骤 4：第 2–27 轮的往返**（重复"步骤 2 + 步骤 3"，此处省略）

入参 = 同步骤 3 的完整请求（`model`/`tools` 不变，messages 每轮变长）；出参 = 同步骤 3 的 `tool_calls`（直到第 28 轮变为 `stop`）。结构与上文完全相同，每轮固定新增 1 条 `assistant` + 1 条 `tool`：

| 轮次 | messages 数 | finish_reason | 这段发生了什么 |
|---|---|---|---|
| 1 | 1 | tool_calls | 首次抓取（步骤 1 已展开） |
| 2 | 3 | tool_calls | 修编码（步骤 3 已展开） |
| 3–9 | 5–17 | tool_calls | 页面结构探测、编码检测、结果首次存盘 |
| 10–20 | 19–39 | tool_calls | 撞验证码 → Session+Cookie 方案、文件接力 |
| 21–27 | 41–53 | tool_calls | hex 绕开控制台乱码、广告分类核对、落盘 |
| **28** | **55** | **stop** | 收口（步骤 5 展开） |

**步骤 5：第 28 轮**（入参：55 条 messages 的完整请求；出参：`assistant` 最终答案，循环终止）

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

出参（角色 `assistant`，`finish_reason="stop"`，message 里没有 `tool_calls` 字段）：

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

客户端收口要按 `finish_reason` **正面分派**，别写成 `!= "tool_calls"` 一刀切——那样会把 `length`（撞了 max_tokens，content 是半句话）和 `content_filter`（content 可能为空）也当正常答案打印出来。严谨写法：

```python
if finish_reason == "stop":            # 正常说完 → 交给用户
    print(content); break
elif finish_reason == "tool_calls":    # 还有工具 → 执行回填，继续下一轮
    ...
else:                                   # length / content_filter / 未知值 → 异常终止
    raise RuntimeError(f"非正常终止：finish_reason={finish_reason}")
```

本例 28 轮里只出现过 `tool_calls` 和 `stop`，简单判断没暴露问题——换个任务就会踩。28 轮到此结束。

**全流程小结：每种消息由谁产生、给谁消费**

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

**场景**：一个开放式任务，模型可能连着几十轮调工具。每轮请求都要把历史全部带上，prompt 一轮比一轮大——单轮成本线性上涨（第 50 轮要把前 49 轮攒下的近 100 条消息原样重发），整个任务算下来接近平方级。更麻烦的是跑偏和钻牛角尖：任务方向错了还在埋头跑，或者同一段代码改了又改。这两种情况都没人踩刹车，钱就这么一直烧。

**办法**：配一个 `steps`，限制模型最多走多少步（步数包含最后的收尾步，所以带工具的轮次最多 `steps - 1`）。再配两道闸：`BUDGET_TOKENS` 管钱，累计花到 20 万 token 收尾；`deadline` 管时间，单任务超过 600 秒收尾。三道闸谁先到，都走同一个收尾动作。

**目的**：到线就停，但停得体面。照 OpenCode 的做法，最后一步把工具收走，让模型基于已有信息写总结；我们在这之上多加了一层保险——禁止指令加 `tool_choice="none"`，为什么光收走工具不够，说明 1 里有实测记录。

**代码实例**：

```python
steps = 50                 # 最多走 50 步；配了才有闸，不配就没有（OpenCode 默认不配，
                           # 本地实测长任务一直跑不中断，靠自动压缩续命）
BUDGET_TOKENS = 200000     # 累计 20 万 token 就收尾——任务级预算，业界常见做法
                           # （Claude Agent SDK 有现成的 max_budget_usd）
deadline = time.time() + 600   # 单任务最长 600 秒，到点收尾
used_tokens = 0                # 已花 token 累计（每轮把 usage 加进来）

for round_no in range(1, steps + 1):
    need_wrapup = ((round_no == steps)               # 步数走完（收尾占最后一步，最多请求 steps 次）
                   or (used_tokens > BUDGET_TOKENS)   # 钱花完
                   or (time.time() > deadline))       # 时间到

    if need_wrapup:
        # 收尾：照 OpenCode 的语义，最后一步收走工具、要文字总结
        messages.append({"role": "user",
                         "content": "已达处理上限（步骤/预算/时长），工具已停用。请基于已有信息直接给出总结回答，不要调用任何工具。"})
        messages = guard_context(messages)          # 再做上下文体检——指令也纳入检查
        resp = post_with_retry({"model": MODEL, "tools": TOOLS,
                                "tool_choice": "none", "messages": messages})
        print("----- 收尾总结 -----")
        print(resp.json()["choices"][0]["message"]["content"])
        break

    resp = post_with_retry({"model": MODEL, "tools": TOOLS, "messages": messages})
    choice = resp.json()["choices"][0]
    finish, tool_calls = choice["finish_reason"], choice["message"].get("tool_calls") or []
    if finish not in ("tool_calls", "stop"):         # length / content_filter / 未知值
        raise RuntimeError(f"非正常终止：finish_reason={finish}")   # 异常收口，不冒充答案
    if finish == "stop" or not tool_calls:           # 正常收口（含"标了 tool_calls 却为空"的退化）
        print("----- 最终回答 -----")
        print(choice["message"].get("content"))
        break

    # ……执行 tool_calls → 累加 usage → 回填 tool 消息 → 上下文体检……
```

**说明**：

1. **光移除 `tools` 不够**。OpenCode 文档写的是"最后一步移除工具、让模型用文字总结"，但照着做会翻车——历史里残留的工具调用消息还在影响模型，它照样返回 `finish_reason="tool_calls"`，正文反而是空的。所以再加一道 `tool_choice="none"`：指令是在话术上让它收手，`none` 是在协议上把调用的路堵死。也因为 `none` 必须和 `tools` 一起传（单独传 `tool_choice`，有的网关直接报错），收尾请求里仍然带着 `tools`。
2. **步数按"一句话"计**（配置了 `steps` 才有这条规则；不配置就没闸）。`steps` 管的是一次提问的处理过程，用户发新消息，额度就重新算——熔断烧的是这一轮，不堵用户的嘴。
3. **到限不直接掐死**。给最后一次请求，去掉工具，让模型把干到一半的活交代清楚：完成到哪、还缺什么、下一步怎么办。一次请求的成本，换整个任务不报废，这笔账很划算。顺带一提，OpenCode 社区有提案想让用户批准后原地续步（issue #32561），还没合入，目前就是靠新消息重置。

### 4.2 上下文护栏 —— 截断与裁剪

**场景**：工具一抬手就可能吐几十万字符（整页 HTML、大文件），全塞进 messages 直接撑爆上下文；对话历史只增不减，长任务迟早撞窗口——轻的请求被拒，重的早期历史被悄悄挤掉，模型转头就"失忆"。截断也一样，切了不吭声，模型会把剩下的片段当成全部，开始编。（跟第 2 章不变量①的关系：单条消息内容照样不改、顺序配对照样不乱，突破的只是"只增"——超限时把中间旧单元成对丢掉，是有控制的降级，不变量②的配对不受影响。）

**办法**：配三个数——`TRUNCATE` 管单条，`CONTEXT_CHAR_LIMIT` 管总量，`WINDOW_TOKENS` 管硬线。处理动作分五层，按成本从低到高排：

上下文护栏的完整动作阶梯（五层全部实现，4、5 对齐 OpenCode compaction 官方行为）：

| 层 | 动作 | 性质 | 谁执行 | 成本 | 状态 |
|---|---|---|---|---|---|
| 1 | **单条截断 + 标记** | 机械、确定性 | 程序 | 免费 | ✅ 已实现 |
| 2 | **总量裁剪**（成对/单元，留首+最近） | 机械、确定性 | 程序 | 免费 | ✅ 已实现 |
| 3 | **外置引用**（大内容落盘，消息里只留路径） | 机械、确定性 | 程序 | 免费 | ✅ 已实现 |
| 4 | **摘要压缩**（超线时调模型改写历史） | 语义、需调 LLM | 模型 | 花钱 | ✅ 已实现 |
| 5 | **硬线拒绝**（仍超窗口 → 明确报错，不发废请求） | 机械、确定性 | 程序 | 免费 | ✅ 已实现 |

**目的**：单条太大就切短、并告诉模型切了多少；每次发请求前先量一遍总量，超了就丢中间的旧单元，留下最初的需求和最近几轮——目标永远在，现场永远在。

**代码实例**：

```python
TRUNCATE = 4000                # 层①：单条预览/截断长度（字符）
EXTERNALIZE_AT = 8000          # 层③：外置阈值（应 ≥ TRUNCATE；零损失版可取 = TRUNCATE）
ARTIFACT_DIR = "artifacts"     # 层③：外置文件目录（持久保留，模型可用代码读回）
CONTEXT_CHAR_LIMIT = 150000    # 层②：软线（字符）≈ 窗口 60%：131072 × 60% × 2 字符/token ≈ 15.7 万，留输出余量取 15 万
                               # 字符是近似口径（中文≈1 字 1 token、英文≈4 字符 1 token，含结构开销、偏保守）
                               # 生产上用 tokenizer 精算替代 len(str(m))
KEEP_UNITS = 4                 # 层②：超限后保留首单元 + 最近 N 个单元
WINDOW_TOKENS = 131072         # 层⑤：模型窗口（token，128K）
COMPACT_KEEP_TOKENS = 15000    # 层④：OpenCode keep.tokens 默认——摘要旁保留的最近原文量

# ══ 第一站：工具执行处（内容出生时）—— 层③外置 → 层①截断 ══
# 先保信息（落盘），保不住的才截断——顺序不可反，外置判断必须在前
# （位于 run_python 内，call_id = 本次 tool_call 的 id，由调用方传入）
raw_len = len(out)
if raw_len > EXTERNALIZE_AT:
    # 层③外置引用：按 call_id 命名落盘——文件与调用一一对应、永不撞名，审计可追溯
    os.makedirs(ARTIFACT_DIR, exist_ok=True)
    fpath = os.path.join(ARTIFACT_DIR, f"tool_out_{call_id}.txt")
    with open(fpath, "w", encoding="utf-8") as f:
        f.write(out)
    out = (f"[输出已外置] 共 {raw_len} 字符，全文已存入 {fpath}；"
           f"需要完整内容时用代码读取该文件。\n前 {TRUNCATE} 字符预览：\n" + out[:TRUNCATE])
elif raw_len > TRUNCATE:
    # 层①截断透明化：截掉的部分永久丢失，只用于未达外置阈值的中短输出
    out = out[:TRUNCATE] + f"\n...[输出已截断：共 {raw_len} 字符，仅显示前 {TRUNCATE} 字符]"

# ══ 第二站：每次请求前（出发时）—— 层②裁剪 → 层④摘要 → 层⑤硬线 ══

def message_units(messages):
    """层②切单元：单元 = assistant(tool_calls) 开启 + 其后连续的 tool 回填（并行多条 tool 整体并入）；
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
    """层②总量裁剪：超软线时丢中间旧单元，留首单元（目标）+ 最近 N 个单元（现场）。"""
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

def estimate_tokens(messages):
    """字符近似 token（约 2 字符 1 token 的保守口径；生产上用 tokenizer 精算）。"""
    return sum(len(str(m)) for m in messages) // 2

def compact(messages):
    """层④摘要压缩：②裁不动时（首单元过大）接手——首单元 + 中间段一并进摘要，
    目标写进 ## Objective（OpenCode 的摘要本身就承载目标），留最近尾部原文。"""
    units = message_units(messages)
    kept_tail, budget = [], COMPACT_KEEP_TOKENS
    for k, u in enumerate(reversed(units[1:])):  # 尾部从后往前凑保留预算
        cost = estimate_tokens(u)
        if k > 0 and cost > budget:
            break                                # 预算不够；最近一个单元无论如何保留（现场不能丢）
        kept_tail.insert(0, u)
        budget -= cost
    head_mid = units[:len(units) - len(kept_tail)]   # 首单元 + 中间段 → 全部进摘要
    flat = "\n\n".join(str(m) for u in head_mid for m in u)
    resp = post_with_retry({"model": MODEL, "messages": [{"role": "user", "content": (
        "把下面的对话历史压缩成交接摘要，按四节输出："
        "## Objective（目标与要求）、## Done（已完成与进行中）、"
        "## Blockers（卡点）、## Next Move（下一步）。只输出摘要本身。\n\n" + flat)}]})
    summary = resp.json()["choices"][0]["message"]["content"]
    placeholder = [{"role": "user", "content": f"[历史已压缩，以下为摘要]\n{summary}"}]
    return placeholder + [m for u in kept_tail for m in u]

def guard_window(messages):
    """层⑤硬线：发送前检查，超窗口直接明确报错，不发注定失败的请求。"""
    total = estimate_tokens(messages)
    if total > WINDOW_TOKENS:
        raise RuntimeError(
            f"上下文约 {total} token，超过窗口上限 {WINDOW_TOKENS}，请精简输入或新开会话")

def prepare(messages):
    """请求前三连：层②裁剪 → 裁不动才层④压缩 → 层⑤硬线检查。"""
    messages = guard_context(messages)
    if sum(len(str(m)) for m in messages) > CONTEXT_CHAR_LIMIT:
        messages = compact(messages)   # ②裁到只剩首单元仍超软线 → 首单元一并压进摘要
    guard_window(messages)
    return messages

# 请求层的 too-long 兜底（OpenCode 规则）：400 且报文含 context length / too long
# → payload["messages"] = compact(...) 压缩重试一次 → 再拒 → 上抛报错
#   （Limits 表原文：retried once, a second rejection is returned as an error）

# ══ 完整调用链（按业务真实顺序，成本从低到高）══
# 工具执行处：层③外置 → 层①截断              （已实现）
# 请求前：    prepare = 层②裁剪 → 层④压缩（②裁不动才触发）→ 层⑤硬线
#   messages = prepare(messages)   # 三连全实现；层④实测 1322 → 702 token
```

**说明**：

1. **截断要告诉模型切了多少**。不吭声地切，模型会把剩下的片段当成全部，开始编；带上 `[输出已截断：共 X 字符]`，它就知道下面还有，会改用更精准的取数方式，而不是硬啃半截。
2. **裁剪按单元不按条**。`assistant(tool_calls)` 和它的 `tool` 回填必须同进同出，一个 assistant 并行调多个工具时也一样，拆散就会留下孤儿 tool 消息、破坏 id 配对（不变量②）。所以先用 `message_units` 把配对绑成整体再丢，配对完整比压缩率重要。system / user 前缀并进首单元，裁剪阶段永远不动。裁一次还要复检，不够就继续收紧；裁到只剩首单元还超软线，说明首单元本身就过大——层④这时接手，把首单元也压进摘要（目标进 `## Objective`）；压完仍超窗口才轮到层⑤报错。
3. **裁剪会打断提示词缓存**。缓存按前缀命中，从中间删掉一段，后面的请求就对不上了，命中率掉下来，成本反而可能涨。所以顺序是：先靠截断、分页取数、大结果落盘只回路径这些手段控长度，删中间历史是最后手段；真要删就一次删够，别每轮都在阈值边上反复折腾，把缓存反复打失效。
4. **外置优先于截断**。截断丢掉的就没了，外置只是把体积换成引用，全文在盘上，模型要用代码读回来，信息一点不丢。真实智能体碰到大输出都是"存文件给路径"，截断只当外置阈值内的兜底。合成实测过：16830 字符的输出外置后，回填消息只剩 629 字符，盘上文件完整。
5. **压缩照 OpenCode 的规矩，触发点按自己的阶梯改**。OpenCode 没有层②，用"窗口用到 85%"直接触发压缩；我们前面有层②挡着，改成"**裁剪失败才压缩**"（裁完仍超软线 = 首单元过大）——首单元这次也进摘要，目标写进 `## Objective`，因为 OpenCode 的摘要本来就承载目标。照抄的部分：最近 15k 原文留在摘要旁边（`keep.tokens`）、四节结构、有损（官方原话 "Compaction is lossy"）。
6. **硬线带恢复规则**。发送前 `guard_window` 先拦一道，把 API 难懂的 400 提前变成能读的提示；真被服务端以"太长"拒绝时，按 OpenCode 的规则压缩一次重试，再拒就报错返回（Limits 表原文：retried once, a second rejection is returned as an error），不无限重试。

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

### 4.4 工具执行护栏 —— 沙箱与输出控制

**场景**：模型生成的代码是**不可信输入**——它跑起来和你的脚本同权：`os.environ` 一句话就能读走 shell 里的密钥，读到就会 print 进输出、进上下文、进日志；代码里起一堆子进程（curl、后台脚本），超时只杀了直接爹，孙进程全留下来变僵尸；输出那半边（截断、外置）已经在 4.2 管住了，这里管**执行本身**。

**办法**：三个属性——`SAFE_ENV`（环境变量白名单）、`TOOL_TIMEOUT`（单次执行超时，到点**连进程树一起杀**）、输出上限（`TRUNCATE` / `EXTERNALIZE_AT`，复用 4.2）。参照 OpenCode：它的 shell 工具默认两分钟前台超时、超时可配，且**不做硬沙箱**——文档原话是 shell 拥有"宿主的文件系统、进程和网络权限"，靠权限规则收紧。

**目的**：密钥进不了子进程，超时不留僵尸进程，输出有界。

**代码实例**：

```python
# 环境白名单：子进程只拿必需变量，防模型代码读走 shell 里的密钥
SAFE_ENV_KEYS = ["PATH", "SYSTEMROOT", "WINDIR", "TEMP", "TMP", "PATHEXT",
                 "PYTHONIOENCODING", "LANG", "LC_ALL", "HOME", "USERPROFILE"]
SAFE_ENV = {k: os.environ[k] for k in SAFE_ENV_KEYS if k in os.environ}

def _kill_tree(proc):
    """超时后连子孙进程一起杀——timeout 只杀直接子进程，孙进程会变僵尸。"""
    if sys.platform == "win32":
        subprocess.run(["taskkill", "/F", "/T", "/PID", str(proc.pid)],
                       capture_output=True)
    else:
        try:
            os.killpg(os.getpgid(proc.pid), signal.SIGKILL)
        except ProcessLookupError:
            pass

# run_python 的执行段（其余截断/外置逻辑见 4.2）：
popen = dict(stdout=subprocess.PIPE, stderr=subprocess.PIPE,
             text=True, encoding="utf-8", errors="replace", env=SAFE_ENV)
if sys.platform != "win32":
    popen["start_new_session"] = True        # POSIX：独立进程组，便于整树杀
p = subprocess.Popen([sys.executable, path], **popen)
try:
    stdout, stderr = p.communicate(timeout=TOOL_TIMEOUT)
except subprocess.TimeoutExpired:
    _kill_tree(p)                            # 连子孙一起终止，不留僵尸
    p.wait(timeout=5)
    return f"执行超时({TOOL_TIMEOUT}s，已连子进程一起终止)", True
```

**说明**：

1. **"沙箱"这个词得拆开**。OpenCode 官方就没做硬隔离——它的模型是"给全权 + 权限规则收紧"（allow/ask/deny）。容器级隔离是另一档的事。我们这层是进程级 containment：防得住泄密和僵尸，防不住恶意代码乱写文件——那要靠 4.6 的权限门，或者真正的容器。
2. **超时必须杀整棵树**。`subprocess.run(timeout=)` 只杀直接子进程，模型起的孙进程会原样留下。Windows 用 `taskkill /F /T` 连子孙一起端，POSIX 先 `start_new_session` 再 `killpg`。实测过：超时后读孙进程 pid 查 `tasklist`，确认已死。
3. **环境变量是隐蔽的泄密通道**。子进程默认继承全部环境，shell 里的 API key 用 `os.environ` 一句话就能拿到，还能 print 进输出——输出是要进上下文和日志的。白名单只放必需的，项目需要什么再往 `SAFE_ENV_KEYS` 里加。
4. 输出控制（截断标记、外置落盘）在 4.2 已实现，这里不重复——4.4 只管执行本身。

<!-- 后续新增参数追加于此 -->
