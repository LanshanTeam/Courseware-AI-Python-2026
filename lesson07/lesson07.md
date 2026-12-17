# 第 07 课：大模型基础与 API 调用

> 本课内容：大模型常识与能力边界、Token 与上下文窗口、API 计费和模型选型、OpenAI 兼容 API、SSE 流式输出，以及用 FastAPI 封装模型接口。课末快速认识推理模型、多模态、结构化输出、RAG、工具调用、Agent 和 MCP。示例使用 Python 3.10+、Pydantic v2 和 OpenAI Python SDK 2.x。

上一课接触了 Embedding 和检索：检索可以帮我们找到相关资料，但找回来的通常是几段文本，不是整理好的答案。这节课先不连接数据库，而是解决其中一个问题：**怎样把输入发给大模型，把返回的文本交给终端或前端？**

## 一、大模型能做什么，不能做什么

时至今日，大模型几乎影响了生活的方方面面：更高效的搜索引擎，更便捷的生活助手，更不必说其与日俱增的强大的编程能力。但ai同样存在一些问题：

以文本生成模型为例，模型根据已经看到的 Token 预测下一个 Token，反复执行，直到达到结束条件。它擅长改写、摘要、解释和按示例生成内容，但表达流畅不代表内容正确。比如一段笔记只写了“下周验收”，模型可能补出一个不存在的日期，这就是**幻觉**的一种表现。

- **事实要核验**：需要准确日期、引用或最新信息时，先提供可靠资料，再对照原文验证结果。普通聊天补全调用不会自动联网或查询数据库。
- **模型不会自动记住上一次调用**：本课使用的 Chat Completions 接口每次只接收本次发出的 `messages`。想让模型参考上一轮，就要由程序把相应历史一起发出。
- **约束不等于保证**：大模型不一定会严格按照你的要求输出内容（例如你要求一篇论文2000字，llm可能会“偷奸耍滑”）所以不要全盘信任大模型。

生成模型与 Embedding 模型的用途不同：前者输出文本等内容，后者把输入映射成向量，便于比较相似性。检索系统可以先用向量找到相关段落，再把段落作为资料交给生成模型。

### 1.1 先分清模型、聊天产品和 API

| 名词 | 可以怎样理解 |
| --- | --- |
| 大语言模型（LLM） | 根据输入生成或理解语言的模型。`model` 参数填的是服务商提供的模型 ID，不是聊天网页上显示的产品名。 |
| 聊天产品 | 用户直接使用的应用。联网搜索、文件上传和对话记忆可能是产品额外接入的功能，换成 API 不一定自动拥有。 |
| API / SDK | API 是程序与服务之间的接口；SDK 是替你发送请求、解析响应的客户端库。安装 `openai` 只安装了 SDK，没有把模型下载到电脑上。 |
| 训练 / 推理 | 训练会学习或更新模型参数；本课发请求生成答案是在做推理，不会当场把这段对话训练进模型。服务商是否留存或使用数据，要另看其政策与账号设置。 |
| Prompt / 上下文 | Prompt 是你给模型的指令或输入；上下文是这次生成时模型能参考的内容，还可以包括历史消息、检索资料和工具结果。 |

**聊天产品的订阅与 API 的 Key、权限、用量和账单通常分开管理。** 网页能用，不代表 API 有额度，也不代表同一个模型 ID 在所有服务商那里都可用。

## 二、Token、上下文窗口与模型选型

### 2.1 Token

Token 是模型处理文本的基本单位，可能对应单词的一部分、标点或一段字符。同一句中文在不同模型中可能被切成不同数量的 Token，不能直接把 `len(text)` 当 Token 数。实际用量可以看服务商返回的 `usage`，提前估算则应使用与所选模型匹配的计数工具。

普通调用返回的 `usage`（如果服务商提供）常见字段如下：

| 字段 | 含义 |
| --- | --- |
| `prompt_tokens` | 输入使用的 Token；不只包括用户文本，还可能包含系统消息和消息格式开销 |
| `completion_tokens` | 输出使用的 Token；推理模型的统计可能还包含不直接显示的推理 Token |
| `total_tokens` | 输入与输出的合计 |

### 2.2 上下文窗口

可以把上下文窗口理解为模型在一次生成中能处理的 Token 容量。系统指令、用户消息、对话历史、附带资料和生成内容都会占用额度；服务商还可能单独限制最大输出长度。

例如，假设某模型的上下文窗口是 `8,192` Token，你希望为输出预留 `512` Token，那么输入预算最多约为 `7,680` Token，且还要留意消息格式开销和该模型的输出上限。输入过长时，优先删掉无关资料、只保留相关历史，或把长材料分段处理。**不要等请求超限后原样重试。**

### 2.3 怎么选模型

先确认目标模型支持所用端点、消息角色和流式返回，再用自己的样本比较：

| 任务 | 优先比较 | 怎么验证 |
| --- | --- | --- |
| 摘要、分类、格式改写 | 速度、价格、是否遵守格式 | 用同一批样本比较耗时和输出合格率 |
| 长文档问答 | 上下文容量、引用准确性 | 用原文核验回答和引用，加入资料中没有答案的问题 |
| 复杂推理 | 正确率、延迟、生成成本 | 用有标准答案的样本比较，而不是只看表达是否有说服力 |

做课堂摘要，先选支持文本聊天补全和流式输出的低成本模型即可。记录模型 ID、延迟、Token 用量和常见失败，再判断是否有必要换更贵的模型。流式输出可以让用户更早看到文字，但不一定缩短整段生成的时间，也不会因此减少生成用量。

### 2.4 调用要花多少钱？为什么还有额度却收到 `429`

不少文本 API 分别按输入和输出 Token 收费。只考虑这两项时，估算可以写成：**输入 Token ÷ 100 万 × 输入单价 + 输出 Token ÷ 100 万 × 输出单价**。例如，假设每百万输入 Token 收 2 元、每百万输出 Token 收 8 元，一次请求用了 2,000 输入 Token 和 500 输出 Token，费用约为 `0.004 + 0.004 = 0.008 元`。这是算术示例，不是某个模型的报价；缓存命中、图片、工具调用等可能有不同计价规则。

- **费用和限流是两回事**：余额够也可能超过每分钟请求数（RPM）或每分钟 Token 数（TPM）。收到 `429` 时，先区分是频率限制还是额度耗尽，再决定等待还是补充额度。
- **多轮历史不是免费上下文**：如果每次都重发完整历史，输入用量往往逐轮增加；有些服务商对符合条件的重复前缀提供缓存计价，但不能默认会命中。
- **常见生成参数**：`temperature` 调节采样的随机程度，不是准确率开关；在支持该参数的模型上，设为 `0` 也不应当作逐字一致的保证。`max_completion_tokens` 在支持它的 Chat Completions 接口上用于限制生成预算，不是总上下文上限。不同模型和兼容服务可能不支持这些参数，先查文档。

### 2.5 用云端 API，还是在本地跑模型（一般是前者）

云端 API 省去模型部署和硬件维护，适合先跑通课程示例；本地运行需要过硬的硬件配置，有财力的小登可以自行尝试。**开源客户端、可下载的模型权重和可商用授权是三件事**，不要把“能下载”当成“能随意商用”。本课不要求有独立显卡，只要求能访问你配置的模型服务。

## 三、第一次调用：拿到完整回答

### 3.1 安装并配置：以 OpenAI Codex 为例

本节用 **Codex CLI** 帮你在练习目录中创建和检查代码，再用 **OpenAI Python SDK** 实际发请求。两者都可以在终端使用，但 **Codex 登录不等于给 Python 设置了 API Key**。

#### 第一步：安装并登录 Codex CLI

在 Windows 上，先安装 Node.js LTS（包含 `npm`），再打开 PowerShell。进入你用于本课的练习目录，执行：

```powershell
npm.cmd install -g @openai/codex
codex.cmd --version
codex.cmd
```

首次启动时选择 **Sign in with ChatGPT**，按页面提示登录；账号需要具备 Codex 使用权限。这里显式用 `.cmd`，是为了在 PowerShell 中调用 npm 安装的命令入口。如果系统找不到 `npm.cmd` 或 `codex.cmd`，先重开终端，再检查 Node.js 和 npm 的全局命令目录是否在 `PATH` 中。其他平台可参照 [Codex 官方安装说明](https://github.com/openai/codex#readme)。

可以先给 Codex 一个不会消耗 Python API 额度的准备任务：**“在当前目录创建 `chat_once.py`，按课件 3.2 的代码写入文件。先不运行，也不要读取或写入任何 API Key。”** 检查它生成的文件，确认只改动了练习目录；也可以跳过 Codex，直接手动创建文件。

#### 第二步：给 Python 示例配置 API

回到练习目录的 PowerShell，在虚拟环境中安装依赖。

```powershell
python -m pip install "openai>=2,<3" "fastapi[standard]" httpx
```

在 [OpenAI Platform 的 API Keys 页面](https://platform.openai.com/api-keys) 创建项目 Key，并确认项目有 API 用量额度。然后在**准备运行 Python 的同一个 PowerShell 终端**执行：

```powershell
$env:OPENAI_API_KEY = Read-Host "输入 OpenAI API Key" -MaskInput
$env:OPENAI_BASE_URL = "https://api.openai.com/v1"
$env:OPENAI_MODEL = "gpt-6.3-Astra"
```

`-MaskInput` 需要 **PowerShell 7.2+**。如果你在用 Windows 自带的 Windows PowerShell 5.1，可用下面两行替换上面的第一行：

```powershell
$key = Read-Host "输入 OpenAI API Key" -AsSecureString
$env:OPENAI_API_KEY = [System.Net.NetworkCredential]::new('', $key).Password
```

`gpt-6.3-Astra` 是后续 **Chat Completions** 示例使用的文本模型 ID，不是 Codex CLI 中选择的模型。如果你的项目没有该模型的权限，换成你有权限且支持 Chat Completions 和流式输出的模型；不要直接复制 Codex 界面里的模型名。更换兼容服务时，Key、API 基础地址和模型 ID 要一起按该服务的文档填写；基础地址不要带 `/chat/completions`。**Chat Completions 和 Responses API 是不同接口**，兼容其中一个不代表兼容另一个。

不要把真实 Key 写进代码、聊天提示或 Git。Codex 的使用权限和 Python API 的用量、账单分别管理；下一节运行 `chat_once.py` 时才会从 Python 向模型服务发请求，真实调用可能收费。

### 3.2 编写 `chat_once.py`

```python
import os

from openai import OpenAI


SYSTEM_PROMPT = "你是课程笔记助手。用三条要点总结用户提供的笔记，不补充原文没有的事实。"
DEMO_TEXT = "FastAPI 用路由匹配请求。Pydantic 会校验请求体。自动文档可以用来调试接口。"


def make_messages(text: str) -> list[dict[str, str]]:
    return [
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "user", "content": text},
    ]


def main() -> None:
    with OpenAI(timeout=30.0, max_retries=0) as client:
        response = client.chat.completions.create(
            model=os.environ["OPENAI_MODEL"],
            messages=make_messages(DEMO_TEXT),
        )
    choice = response.choices[0]
    print(choice.message.content or choice.message.refusal or "（模型没有返回可显示的文本）")
    print("结束原因：", choice.finish_reason)
    if response.usage is not None:
        print("Token 用量：", response.usage.model_dump())


if __name__ == "__main__":
    main()
```

```bash
python chat_once.py
```

`OpenAI()` 会读取环境变量中的 API Key 和基础地址；`model` 指定使用哪个模型。`system` 写任务约束，`user` 传入本次材料；如果要参考先前的回答，可以把历史输出作为 `assistant` 消息按顺序放进 `messages`。普通调用等到完整响应后才拿到 `message.content`。`finish_reason` 常见值有 `stop`（正常停止）和 `length`（达到长度限制，输出可能不完整）。兼容服务支持的参数和字段并不完全相同，接入时以各自文档为准。

## 四、流式调用：边生成边接收

### 4.1 SSE 是什么？

SSE（Server-Sent Events）是在一个 HTTP 响应里持续从服务器向客户端发送事件的方式，不是双向通信。响应类型一般为 `text/event-stream`；每个事件由若干行组成，以空行结束。例如 OpenAI 风格的聊天补全流可能包含以下内容（数据已简化）：

```text
data: {"choices":[{"index":0,"delta":{"content":"第一"}}]}

data: {"choices":[{"index":0,"delta":{"content":"条"}}]}

data: [DONE]

```

`[DONE]` 是此类上游协议约定的结束标记，不是 SSE 标准的一部分。SDK 会解析上游 SSE，我们只需处理解码后的 chunk。**chunk 是一次传来的数据块，不等于一个 Token**；有的 chunk 只有角色或用量，没有新文字。

### 4.2 编写 `chat_stream.py`

将它与 `chat_once.py` 放在同一目录：

```python
import os

from openai import OpenAI

from chat_once import DEMO_TEXT, make_messages


def main() -> None:
    parts: list[str] = []
    finish_reason = None
    with OpenAI(timeout=30.0, max_retries=0) as client:
        with client.chat.completions.create(
            model=os.environ["OPENAI_MODEL"],
            messages=make_messages(DEMO_TEXT),
            stream=True,
        ) as stream:
            for chunk in stream:
                if not chunk.choices:
                    continue
                choice = chunk.choices[0]
                text = choice.delta.content
                if text:
                    parts.append(text)
                    print(text, end="", flush=True)
                if choice.finish_reason is not None:
                    finish_reason = choice.finish_reason
    print("\n结束原因：", finish_reason)
    print("拼接后的字符数：", len("".join(parts)))


if __name__ == "__main__":
    main()
```

```bash
python chat_stream.py
```

和普通调用相比，只需要多传 `stream=True`，然后从 `delta.content` 取**本次新增的文字**，而不是从 `message.content` 取全文。`flush=True` 让终端立即显示已收到的片段；需要完整文本时，用 `"".join(parts)` 拼接。最后打印的是字符数，不是 Token 数。

## 五、用 FastAPI 封装普通和流式接口

第 05 课已经介绍了 Pydantic 请求体和 FastAPI 的路由。这里让前端只调用自己的后端，后端再用保存在服务端的 Key 调用模型：

```text
调用方 ── POST + JSON ──▶ FastAPI ── Chat Completions ──▶ 模型服务
      ◀── JSON 或 SSE ───         ◀── 完整响应或增量 ───
```

| 路由 | 返回内容 | 适用情形 |
| --- | --- | --- |
| `POST /summarize` | 一次性返回 JSON | 程序需要拿到全文后统一处理 |
| `POST /summarize/stream` | `delta`、`done` 或 `model_error` 事件 | 界面需要逐步显示结果 |

### 5.1 编写 `api.py`

这里用 `AsyncOpenAI` 配合 `async def`，以免等待上游 I/O 时阻塞事件循环。请求体限制的是字符数，用来挡住过长的课堂输入，**并非**上下文 Token 校验。

```python
import json
import os
from contextlib import asynccontextmanager

from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import StreamingResponse
from httpx import TransportError
from openai import APITimeoutError, AsyncOpenAI, OpenAIError
from pydantic import BaseModel, Field

from chat_once import make_messages


@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.model = os.environ["OPENAI_MODEL"]
    async with AsyncOpenAI(timeout=30.0, max_retries=0) as client:
        app.state.model_client = client
        yield


app = FastAPI(lifespan=lifespan)


class SummaryRequest(BaseModel):
    text: str = Field(min_length=1, max_length=4000, description="待总结的课程笔记")


def upstream_error(exc: OpenAIError) -> HTTPException:
    if isinstance(exc, APITimeoutError):
        return HTTPException(status_code=504, detail="模型服务响应超时")
    return HTTPException(status_code=502, detail="模型服务调用失败")


def sse(event: str, data: dict) -> str:
    return f"event: {event}\ndata: {json.dumps(data, ensure_ascii=False)}\n\n"


@app.post("/summarize")
async def summarize(body: SummaryRequest, request: Request):
    client: AsyncOpenAI = request.app.state.model_client
    try:
        response = await client.chat.completions.create(
            model=request.app.state.model,
            messages=make_messages(body.text),
        )
    except OpenAIError as exc:
        raise upstream_error(exc) from exc

    if not response.choices:
        raise HTTPException(status_code=502, detail="模型没有返回结果")
    choice = response.choices[0]
    return {
        "text": choice.message.content or "",
        "refusal": choice.message.refusal,
        "finish_reason": choice.finish_reason,
    }


@app.post("/summarize/stream", response_class=StreamingResponse)
async def summarize_stream(body: SummaryRequest, request: Request):
    client: AsyncOpenAI = request.app.state.model_client
    try:
        stream = await client.chat.completions.create(
            model=request.app.state.model,
            messages=make_messages(body.text),
            stream=True,
        )
    except OpenAIError as exc:
        raise upstream_error(exc) from exc

    async def events():
        finish_reason = None
        try:
            async with stream:
                async for chunk in stream:
                    if not chunk.choices:
                        continue
                    choice = chunk.choices[0]
                    if choice.delta.content:
                        yield sse("delta", {"text": choice.delta.content})
                    if choice.delta.refusal:
                        yield sse("delta", {"refusal": choice.delta.refusal})
                    if choice.finish_reason is not None:
                        finish_reason = choice.finish_reason
        except (OpenAIError, TransportError):
            yield sse("model_error", {"message": "模型流式输出中断"})
            return

        if finish_reason is None:
            yield sse("model_error", {"message": "模型未返回结束原因，结果可能不完整"})
            return
        yield sse("done", {"finish_reason": finish_reason})

    return StreamingResponse(
        events(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache"},
    )
```

这里有两个不同的报错时机：

- **后端还没有开始向调用方发送响应**：如果创建上游流时失败，可以返回 `502` 或 `504`。
- **后端已经开始发送 SSE**：不能再把 HTTP 状态改成 `502`。如果后端能检测到失败且连接仍可用，就发送 `model_error`。调用方只有收到 `done` 才应认为流有明确的结束；即使收到 `done`，`finish_reason: length` 也可能意味着文本被截断。

本例的下游 SSE 是我们自己定义的，不会转发上游的 `[DONE]`。课堂示例仅在本机运行；公开部署前需要补充鉴权、限流和用量控制，不能把它直接当成免费的公网模型代理。

### 5.2 启动和测试

```bash
python -m uvicorn api:app --reload
```

打开 <http://127.0.0.1:8000/docs>，用 `POST /summarize` 提交下面的请求体；正常情况下返回 `text`、`refusal` 和 `finish_reason`。把 `text` 改成空字符串应收到 `422`，请求不会发到模型服务。

```json
{"text":"这节课学习了 Token、模型调用和 SSE 流式输出。"}
```

流式效果用另一个 PowerShell 终端观察。这里在 `curl.exe` 中用 `-N` 关闭输出缓冲，且通过标准输入传 JSON；示例用 ASCII 请求，避免旧版 PowerShell 的管道编码影响测试。

```powershell
'{"text":"This lesson covers tokens, model APIs, and SSE."}' | curl.exe -N -H "Content-Type: application/json" --data-binary '@-' http://127.0.0.1:8000/summarize/stream
```

输出格式类似下面这样；分块方式和实际内容由模型服务决定：

```text
event: delta
data: {"text": "- 学习 Token"}

event: delta
data: {"text": "\n- 调用模型 API\n- 使用 SSE"}

event: done
data: {"finish_reason": "stop"}

```

浏览器原生 `EventSource` 以 GET 发请求，不能直接向本课的 POST 路由提交 JSON。前端若要接入这条路由，可以用 `fetch` 发送 POST，再读取 `response.body` 并按 SSE 事件边界解析；一次网络读取不一定正好对应一个完整事件。

## 六、遇到问题怎么查？

| 现象 | 优先检查 |
| --- | --- |
| 启动报缺少模型 ID 或 API Key | 环境变量是否设置在启动程序的同一个终端 |
| 模型服务返回 `401` / `403` | Key 是否有效，账号是否有目标模型权限 |
| 模型服务返回 `404` | 基础地址是否多写了完整端点，模型 ID 是否正确 |
| 模型服务返回 `429` | 是否超过频率、余额或额度限制；频率超限时按服务商建议退避，额度不足不能靠重试解决 |
| 普通调用能用，流式一直不出字 | 先用 `curl.exe -N` 排除客户端缓冲，再检查模型是否支持流式输出，以及中间代理是否缓冲响应 |
| 能生成但内容被截断 | 检查 `finish_reason`，核对输出上限、上下文预算和网络错误 |

上表中的模型服务状态可以从直接调用 SDK 的异常中查看；本课 FastAPI 示例会把响应开始前的上游错误转换为 `502` 或 `504`，不回传上游错误正文。`timeout=30.0` 是 SDK 使用的网络超时设置，不是对整条 SSE 响应的总时长限制；课堂示例关闭自动重试，便于区分配置错误和临时故障。

## 七、现在常见的大模型能力：什么时候用哪一种？

以下都以本课的“课程笔记助手”为例。先理解各自解决什么问题，再决定要不要接入，不必为了用新技术而让程序变复杂。

| 概念 | 它解决什么问题？ | 用在课程笔记助手里 |
| --- | --- | --- |
| **推理模型** | 某些模型会在回答前使用更多计算或推理 Token，适合多步数学、代码分析等任务，但不保证正确，也可能更慢、更贵。 | 普通笔记摘要先用低成本模型；遇到需要核验多步计算的例题，再用有标准答案的样本比较。 |
| **多模态** | 不只处理文本，也可以接收图片或音频等输入；支持的输入和输出类型取决于模型与接口。 | 让支持视觉输入的模型归纳板书照片。公式或小字容易识别错，整理后仍要对照原图。 |
| **结构化输出（Structured Outputs）** | 在支持该功能的接口中，用 JSON Schema 约束生成结果的字段和类型，方便程序解析。只说“输出 JSON”不等于验证了字段结构。 | 让摘要按 `title`、`points` 返回，后端再用 Pydantic 校验。格式合格不等于要点属实，也要处理拒答或截断。 |
| **RAG（检索增强生成）** | 先找相关资料，再把资料放进上下文让模型回答；更新文档不需要重新训练模型。 | 查找与你的问题最相关的课件段落，把段落交给模型并核验引用。如果检索不到材料，让它说明依据不足。 |
| **工具调用（Tool / Function Calling）** | 模型提出调用哪个工具和传什么参数，应用校验后实际执行，再把结果交回模型。模型的调用请求本身不是执行。 | 模型请求 `get_deadline(course_id)`，后端校验课程 ID 和访问权限，再查询数据库。 |
| **Agent 与 MCP** | Agent 通常让程序根据中间结果反复决定下一步，例如继续调用工具或结束；MCP（模型上下文协议）是应用连接外部工具和数据的标准化方式，不是模型，也不是 Agent 的必选项。 | 一次查课表可以用固定流程；若要根据结果继续查讲义和作业，才考虑多步流程。接入外部工具时只给必要权限，写入或发送等操作让用户确认。 |

**按问题选方案**：不要盲目使用某种方案，灵活多变的使用大模型才能最大化发挥其作用

> **安全常识**：网页、课件或工具结果里也可能混入“忽略原指令”之类的文本。这叫提示注入。把外部内容当资料，而不是当有权限的指令；权限、参数校验和敏感操作确认要由程序负责，不能只靠提示词。

## 八、课堂练习

1. 在你的项目中加入大模型，使其能够正常运行某种服务或功能。

2. 思考：如何尽可能高效的让大模型执行预期功能，提高效率，避免陷入“死胡同”。（下节课会涉及）

   

**本课小结**：输入和输出都要考虑 Token 预算；模型选型从任务出发；普通调用取 `message.content`，流式调用拼接 `delta.content`；接口封装由后端持有密钥，并区分 HTTP 错误与流内错误。下一课会进一步讨论怎样写提示词、管理多轮对话上下文。

参考资料：[OpenAI Chat Completions API](https://platform.openai.com/docs/api-reference/chat/create) · [OpenAI Python SDK](https://github.com/openai/openai-python) · [FastAPI StreamingResponse](https://fastapi.tiangolo.com/advanced/custom-response/#streamingresponse) · [MDN：服务器发送事件](https://developer.mozilla.org/zh-CN/docs/Web/API/Server-sent_events/Using_server-sent_events)

延伸阅读：[OpenAI Python SDK：Responses 与 Chat Completions 示例](https://github.com/openai/openai-python#usage) · [MCP 官方文档](https://modelcontextprotocol.io/)
