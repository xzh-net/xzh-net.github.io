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

**四大核心角色**

| 角色          | 发送者      | 用途                                              | 必需性           | 典型内容格式   |
| :------------ | :---------- | :------------------------------------------------ | :--------------- | :------------- |
| **system**    | 开发者/用户 | 设定AI的长期身份、行为准则、上下文规则            | 可选但推荐       | 纯文本         |
| **user**      | 最终用户    | 用户的问题、指令、请求                            | 必需             | 纯文本         |
| **assistant** | AI模型      | 1. 直接回答 2. 请求工具调用 3. 基于工具结果的回答 | 多轮对话中必需   | 见示例 |
| **tool**      | 外部系统    | 工具/函数的执行结果                               | 工具调用场景必需 | JSON字符串     |


**对话流程示例数据**

```json
{
	// 1. 系统设定
	{
		"role": "system",
		"content": "你是天气助手，可根据需要调用get_weather工具。"
	},

	// 2. 用户提问  
	{
		"role": "user",
		"content": "北京今天的天气怎么样？"
	},

	// 3. 模型决定调用工具
	{
		role: "assistant",
		content: null, // ← 必须为null
		tool_calls: [{
			id: "call_123",
			type: "function",
			function: {
				name: "get_weather",
				arguments: "{\"city\":\"北京\"}" // ← JSON字符串
			}
		}]
	},

	// 4. 执行工具，得到结果，以tool消息的形式发送给AI（作为下一次请求的一部分）
	{
		role: "tool",
		tool_call_id: "call_123", // ← 匹配上面的id
		name: "get_weather",
		content: "{\"weather\":\"晴\",\"temperature\":\"25°C\"}"
	},

	// 5. 模型阅读工具结果，给出最终回答
	{
		role: "assistant",
		content: "北京天气晴朗，气温25°C。" // ← 正常文本，无tool_calls
	}
}
```

**MCP**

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
    "model": "Pro/zai-org/GLM-4.7",
    "messages": [
      {"role": "system", "content": "你是一个有用的助手"},
      {"role": "user", "content": "你好，请介绍一下你自己"}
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
    "model": "Pro/zai-org/GLM-4.7",
    "messages": [
      {"role": "system", "content": "你是一个有用的助手"},
      {"role": "user", "content": "你好，请介绍一下你自己"}
    ]
  }'
```

3. 创建嵌入请求

```bash
curl --request POST \
  --url https://api.siliconflow.cn/v1/embeddings \
  --header 'Authorization: Bearer <token>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "model": "BAAI/bge-large-zh-v1.5",
  "input": "Silicon flow embedding online: fast, affordable, and high-quality embedding services. come try it out!"
}
'
```

4. 创建重排序请求

```bash
curl --request POST \
  --url https://api.siliconflow.cn/v1/rerank \
  --header 'Authorization: Bearer <token>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "model": "BAAI/bge-reranker-v2-m3",
  "query": "Apple",
  "documents": [
    "apple",
    "banana",
    "fruit",
    "vegetable"
  ]
}
'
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
