# vLLM 0.17.1

vLLM 是一个快速、易于使用的 LLM 推理和服务库。包含一个推理服务器（用于管理网络流量）和一个推理引擎（用于最大限度地提高计算速度）。它的工作原理是通过其 PagedAttention 算法更好地利用 GPU 内存，从而加快生成式 AI 应用的输出速度。

- 官方网址：https://docs.vllm.ai/
- 中文网址：https://vllm.hyper.ai/

## 1. 快速开始

### 1.1 环境准备

创建虚拟环境

```bash
# 创建虚拟环境
conda create -n vllm-dev python=3.12 -y
# 激活环境
conda activate vllm-dev
# 安装依赖
pip install vllm
# 退出环境（可选）
conda deactivate
# 删除环境（可选）
conda env remove --name vllm-dev -y
```

检查显卡数量与状态、温度、占用率等指标


```bash
nvidia-smi
```

```lua
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 570.211.01             Driver Version: 570.211.01     CUDA Version: 12.8     |
|-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA A100-SXM4-40GB          Off |   00000000:81:00.0 Off |                    0 |
| N/A   35C    P0             45W /  400W |      10MiB /  40960MiB |      0%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+
|   1  NVIDIA A100-SXM4-40GB          Off |   00000000:C1:00.0 Off |                    0 |
| N/A   33C    P0             42W /  400W |      10MiB /  40960MiB |      0%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+
                                                                                         
+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A            2648      G   /usr/lib/xorg/Xorg                        4MiB |
|    1   N/A  N/A            2648      G   /usr/lib/xorg/Xorg                        4MiB |
+-----------------------------------------------------------------------------------------+
```


检查显卡互联方式，NVLink配置是否正确，有助于性能提升

```bash
nvidia-smi topo -m
nvidia-smi nvlink -s
```

```lua
        GPU0    GPU1    NIC0    CPU Affinity    NUMA Affinity   GPU NUMA ID
GPU0     X      NV12    NODE    0-95    0               N/A
GPU1    NV12     X      NODE    0-95    0               N/A
NIC0    NODE    NODE     X 

Legend:

  X    = Self
  SYS  = Connection traversing PCIe as well as the SMP interconnect between NUMA nodes (e.g., QPI/UPI)
  NODE = Connection traversing PCIe as well as the interconnect between PCIe Host Bridges within a NUMA node
  PHB  = Connection traversing PCIe as well as a PCIe Host Bridge (typically the CPU)
  PXB  = Connection traversing multiple PCIe bridges (without traversing the PCIe Host Bridge)
  PIX  = Connection traversing at most a single PCIe bridge
  NV#  = Connection traversing a bonded set of # NVLinks

NIC Legend:

  NIC0: mlx4_0
```


### 1.2 下载模型

国内环境推荐使用魔塔社区下载，安装ModelScope

```bash
pip install modelscope
```

下载完整模型库
```bash
modelscope download --model Qwen/Qwen3-4B-Instruct-2507
```

下载单个文件到指定本地文件夹
```bash
modelscope download --model Qwen/Qwen3-4B-Instruct-2507 README.md --local_dir /data/model/Qwen3-4B-Instruct-2507
```

下载所有文件到指定本地文件夹
```
modelscope download --model Qwen/Qwen3-4B-Instruct-2507 --local_dir /data/model/Qwen3-4B-Instruct-2507
```

下载默认路径：`~/.cache/modelscope/hub/models`


### 1.3 启动模型

vLLM 首次启动时，如果指定的模型在本地不存在，它会默认自动从 Hugging Face Hub 下载。设置环境变量 `VLLM_USE_MODELSCOPE=true`，将下载源切换为 ModelScope。

```bash
CUDA_VISIBLE_DEVICES=0,1 VLLM_USE_MODELSCOPE=true vllm serve Qwen/Qwen3-4B-Instruct-2507 \
  --port 8000 \
  --trust-remote-code \
  --served-model-name Qwen3-4B-Instruct-2507 \
  --gpu-memory-utilization 0.7 \
  --tensor-parallel-size 2 \
  --enable-log-requests \
  --reasoning-parser qwen3 \
  --enable-auto-tool-choice \
  --tool-call-parser hermes
```

使用本地模型`后台`启动

```bash
CUDA_VISIBLE_DEVICES=0,1 nohup vllm serve /data/model/Qwen3-4B-Instruct-2507 \
  --port 8000 \
  --trust-remote-code \
  --served-model-name Qwen3-4B-Instruct-2507 \
  --gpu-memory-utilization 0.7 \
  --tensor-parallel-size 2 \
  --enable-log-requests \
  --reasoning-parser qwen3 \
  --enable-auto-tool-choice \
  --tool-call-parser hermes > vllm_8000.log 2>&1 &
```

客户端测试

```bash
curl -X POST http://172.17.16.185:8000/v1/chat/completions \
-H "Content-Type: application/json" \
-d "{
    \"model\": \"Qwen3-4B-Instruct-2507\",
    \"messages\": [
        {
            \"role\": \"system\",
            \"content\": \"你是游戏达人\"
        },
        {
            \"role\": \"user\",
            \"content\": \"你是谁？\"
        }
    ],
    \"stream\": true
}"
```

### 1.4 参数说明

下面 4 个参数分两类：`enable_thinking` 是**请求参数**（每次调用时传），其余 3 个是**服务端启动参数**（`vllm serve` 时加，对所有请求生效）。

#### `enable_thinking` —— 要不要让模型先思考

**是什么**：请求里的开关，控制模型这次回答前要不要先"想一想"（输出思考过程）。

**控制什么**：

- 开：先思考再回答 → 答得更准，但更慢、多花 token（思考部分照样计费）
- 关：直接给答案 → 快、省钱

**怎么用**（两个位置都能设，请求里传的优先级更高）：

```bash
# 位置① 服务端：启动时定默认值，之后所有请求继承
vllm serve Qwen/Qwen3-4B-Instruct-2507 \
  --port 8000 \
  --reasoning-parser qwen3 \
  --default-chat-template-kwargs '{"enable_thinking": true}'

# 位置② 请求：单次指定，覆盖服务端默认值
curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen3-4B-Instruct-2507",
    "messages": [{"role": "user", "content": "9.11 和 9.9 哪个大？"}],
    "chat_template_kwargs": {"enable_thinking": true}
  }'
```

也可以不写 `chat_template_kwargs`，改用标准字段 `"reasoning_effort": "medium"`，vLLM 会自动帮你打开思考。

**开了 / 关了，返回长什么样**：

```jsonc
// 开：先来一段思考，再来答案
{ "message": { "content": "9.9 更大。",
               "reasoning_content": "整数部分相同，比较小数部分..." } }

// 关：第一个 token 就是答案
{ "message": { "content": "9.9 更大。" } }
```

⚠️ **坑**：开思考时 `max_tokens` 要留足，否则思考没写完就被截断，客户端只拿到半截思考、没有答案。

#### `--reasoning-parser` —— 思考内容放哪个字段

**是什么**：服务端启动参数，给模型配一个"思考拆包器"。

**控制什么**：把模型生成的思考文本从答案里拆出来，单独放进 `reasoning_content` 字段。不配的话，思考和答案混在 `content` 里。（它**不**控制要不要思考——那是 `enable_thinking` 的事）

**怎么用**：按模型系列选值，启动时加一行：

```bash
vllm serve Qwen/Qwen3-4B-Instruct-2507 --reasoning-parser qwen3
# 其他系列：DeepSeek-R1 系用 deepseek_r1，Granite 用 granite
```

**两个参数配合的效果**：

| `enable_thinking` | `--reasoning-parser` | 客户端拿到什么 |
|---|---|---|
| 开 | 配了 | `content` = 答案，`reasoning_content` = 思考（**理想形态**） |
| 开 | 没配 | 思考和答案混在 `content` 里 |
| 关 | 配了 | `reasoning_content` 为空，`content` = 答案 |
| 关 | 没配 | `content` = 答案（与上一行相同） |

**一句话**：`enable_thinking` 管**想不想**，`--reasoning-parser` 管**放哪格**。最常见的坑：开了思考却没配 parser → 答案里混着思考。

#### `--enable-auto-tool-choice` —— 允不允许模型自己决定调工具

**是什么**：服务端启动参数，和 `--tool-call-parser` 必须一起用。

**控制什么**：打开后，模型可以自己判断"这轮要不要调工具、调哪个"。不打开的话：纯聊天正常，但**任何带工具的请求直接报 400**（agent 客户端默认就会带工具）。

**怎么用**：启动时加两行：

```bash
vllm serve Qwen/Qwen3-4B-Instruct-2507 \
  --port 8000 \
  --enable-auto-tool-choice \
  --tool-call-parser hermes
```

不传 `tools` 的普通请求完全不受影响，所以给开发者用的服务建议默认加上。

报错识别——看到这个就是漏了这两个参数：

```json
{"error": "\"auto\" tool choice requires --enable-auto-tool-choice and --tool-call-parser to be set"}
```

#### `--tool-call-parser` —— 模型的工具调用怎么变成 `tool_calls` 字段

**是什么**：服务端启动参数（与上一个参数成对）。

**控制什么**：模型要调工具时，吐出来的是一段模型自己的原始文本；这个参数选一个解析器，把它转成标准的 `tool_calls` 结构返回给客户端。

**怎么用**：按**模型**选值（不是按客户端选）：

| 模型 | 取值 |
|---|---|
| Qwen2.5、QwQ、普通 Qwen3 | `hermes` |
| Qwen3-Coder、Qwen3.5/3.6 | `qwen3_xml` |
| Qwen4 | `qwen4` |

启动 + 请求 + 返回，一个完整例子：

```bash
# 服务端
vllm serve Qwen/Qwen3-4B-Instruct-2507 \
  --enable-auto-tool-choice --tool-call-parser hermes
```

```bash
# 客户端：带上工具清单，让模型自己决定调不调
curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen3-4B-Instruct-2507",
    "messages": [{"role": "user", "content": "用 Python 打印 hello"}],
    "tools": [{"type": "function", "function": {
      "name": "run_python",
      "description": "执行 Python 3 代码",
      "parameters": {"type": "object",
                     "properties": {"code": {"type": "string"}},
                     "required": ["code"]}}}],
    "tool_choice": "auto"
  }'
```

```jsonc
// 模型决定调工具时，返回长这样：
{ "choices": [{
    "finish_reason": "tool_calls",          // ← 有工具调用，程序据此继续循环
    "message": { "content": null,
      "tool_calls": [{
        "id": "call_abc123",                // ← 回填结果时要和它配对
        "type": "function",
        "function": { "name": "run_python",
          "arguments": "{\"code\": \"print('hello')\"}" }  // ← JSON 字符串，要 json.loads
      }] } }] }

// 模型决定不调时：finish_reason="stop"，content 直接是回答文本
```

**客户端还能指定调用档位**（`tool_choice`，每次请求现填，与 `temperature` 同级）：

| 取值 | 意思 |
|---|---|
| `"auto"` | 模型自己决定调不调（默认，最常用） |
| `"required"` | 必须调一个，不许直接回答 |
| 指定工具名 | 只准调这一个，模型只负责填参数 |

⚠️ **两个坑**：

1. **取值配错模型**（比如 Qwen3.5 配了 `hermes`）→ 返回 200，但 `tool_calls` 是空的。**200 不等于调用成功，要检查字段有没有值**
2. **回填工具结果靠模板支持**——模板得认识 `tool` 角色消息（`--chat-template`），Qwen 系自带模板一般没问题，自定义模型要留意

<!-- 后续新增参数追加于此 -->
