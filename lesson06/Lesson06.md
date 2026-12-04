经过了前面5节课py基础语法和后端基础教学，从第六节课我们开始正式进入agent板块教学。
本节课内容主要是rag，但考虑到这是第一节agent课，先简单介绍下agent。

## 什么是 Agent？

Agent 即**智能体**。在我们了解 Agent 之前，可以先思考一个问题：普通的大语言模型和 Agent 有什么区别？
我们平时使用大语言模型，往往是我们提出一个问题，它给我们一个回答。但是如果我们希望 AI 不仅仅能回答问题，还能够帮助我们真正完成一个任务呢？
比如，我们让 AI 帮我们整理一份企业的月度销售报告。
普通的大语言模型可以告诉我们这份报告应该怎么写，而具备相应工具的 Agent 可以自己去查询数据库、读取企业内部文档、分析数据，最后生成一份完整的报告。
在这个过程中，我们只需要给它一个目标，它就可以根据目标去决定接下来应该做什么。
所以我们可以简单地把 Agent 理解为一个**以大语言模型为核心，具备一定的自主决策、任务规划和工具调用能力，能够执行任务的 AI 系统**。

如果我们把 Agent 比作一个员工，那么：
- **LLM（大语言模型）**：相当于大脑，负责理解、推理和决策。
- **Planning（规划）**：负责思考任务应该怎么做、分几步做。
- **Tools（工具）**：相当于双手，可以查询数据库、搜索网页、调用 API 等。
- **Memory（记忆）**：帮助它记住之前的信息和任务执行过程。
### Agent 和 RAG 的关系

我们刚才说到，Agent 可以去查询企业的内部文档。那么问题来了，大语言模型本身并不知道企业内部的这些知识，它应该怎么去获取这些知识呢？
这就涉及我们今天要学习的 **RAG（检索增强生成）** 技术。
如果说 Agent 是一个能够自主完成任务的员工，那么 RAG 就相当于给这个员工提供了一套查阅资料的机制。当它遇到自己不知道的问题时，就可以去知识库中查找相关资料，再根据资料进行回答。
RAG 可以独立使用，也可以作为 Agent 的一种知识检索能力，并不是所有 Agent 都必须使用 RAG，也不是所有 RAG 系统都是 Agent。
在后面的课程中，我们会逐步学习构建 Agent 所需要的各种技术。今天我们先从实际应用中非常常见的一项能力入手，即 **RAG，让大语言模型具备查阅外部知识的能力。**

## 为什么需要 RAG

我们知道现在大模型已经非常强了，为什么还需要 **RAG**？

因为**大语言模型 LLM**它的本质其实是在预测下一个 token。那这就会带来三个问题：

- 1.幻觉。 大语言模型的训练数据里没有答案的时候，它不会说“我不知道”，而是会继续往后预测下一个词，会编一个看起来合理的答案。
- 2. 知识过时。如果某个模型训练数据停留在2025年，那么它完全不知道2025年之后的内容。
- 3. 无法访问私有数据。每个企业的内部文档、业务数据等，这些它都接触不到。

那你可能会想到一个办法：把企业的整个知识库直接在输入框中丢给 AI，然后让它回答。这个听起来很合理，但是实际上不可行，原因有：

- 1. 上下文窗口的限制。虽然现在模型已经非常强，它可以处理很长的输入，但是内容太多的时候会出现注意力分散。
- 2. 每次把整个知识库喂进去，计算成本会非常高。
- 3. 响应速度。如果我们每次给输入框丢一个问题，然后模型都要读完整个知识库再回答，速度就会非常慢。

所以更合理的方式是：在回答前，先找到最相关的那几页或者那几段内容，然后再交给大语言模型。就像我们开卷考试，每做一道题，我们不能是整本书从第一页翻到最后一页，我们肯定是看到一个问题，我们大致能定位到它在哪几页，所以我们直接就定位到和问题答案比较接近的那几页和那几段。
#### RAG 是什么？
RAG 是 *Retrieval-Augmented Generation*，中文叫“检索增强生成”。名字可以拆开看：
- **Retrieval（检索）**：从我们提供的资料里，找出和问题可能相关的几段。
- **Augmented（增强）**：把这些段落连同问题一起交给大模型，作为回答时的参考。
- **Generation（生成）**：大模型读完参考资料，用自然语言组织回答。

简要概括流程：遇到问题，先去外部知识库里找最相关资料（R），然后把资料和问题一起交给 LLM（A），让它照着资料组织答案（G）。

所以**RAG 的本质就是在模型回答之前，先去检索资料，再基于资料生成答案**，而不是每次都需要从头把这本书、把这个厚厚的文档从头翻到尾。

## RAG 核心流程

我们可以把 **RAG** 分成两个阶段：

1. 第一阶段：数据准备
2. 第二阶段：用户提问

### 第一阶段：数据准备

假设一个场景：我们需要做一个企业的知识库问答的系统，我们首先要处理企业的原始文档。但原始文档通常很长、信息混杂。

**第一步 切分（chunking）**
把文档拆成很多小块，每一块尽量表达一个相对完整的语义。

切分的方式可以按每个章节/一个段落、一个段落去切分，也可以按照字数。比如说 500 个字切一个块，500 个字切一个块。具体的切分方式需要看实际文档的情况来决定的。

为什么一定要切分呢？因为整篇文档去做处理会导致语义混乱，检索的时候会不准确。

**第二步 向量化（embedding）**
计算机本身不理解文字，无法进行文本语义的数学运算，因此需要通过 Embedding 模型将文本转换成一组浮点数，形成高维向量，即**embedding 向量化**。每一句话映射到一个语义空间的坐标点。

例如：

|原始文本|向量化结果（简化示例）|
|---|---|
|我喜欢吃苹果|[0.9, 0.8, 0.1]|
|我喜欢吃香蕉|[0.8, 0.9, 0.1]|
|我喜欢写代码|[0.1, 0.2, 0.9]|
![624](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(13%2C%2013%2C%2013\)%22%20viewBox%3D%220%200%20340%20220%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cdefs%3E%3Cmarker%20id%3D%22axis%22%20markerWidth%3D%227%22%20markerHeight%3D%227%22%20refX%3D%225%22%20refY%3D%223%22%20orient%3D%22auto%22%3E%3Cpath%20d%3D%22M0%200%20L6%203%20L0%206Z%22%20fill%3D%22currentColor%22%2F%3E%3C%2Fmarker%3E%3C%2Fdefs%3E%3Cline%20x1%3D%2260%22%20y1%3D%2220%22%20x2%3D%2260%22%20y2%3D%22190%22%20stroke%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Cline%20x1%3D%22100%22%20y1%3D%2220%22%20x2%3D%22100%22%20y2%3D%22190%22%20stroke%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Cline%20x1%3D%22140%22%20y1%3D%2220%22%20x2%3D%22140%22%20y2%3D%22190%22%20stroke%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Cline%20x1%3D%22180%22%20y1%3D%2220%22%20x2%3D%22180%22%20y2%3D%22190%22%20stroke%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Cline%20x1%3D%22220%22%20y1%3D%2220%22%20x2%3D%22220%22%20y2%3D%22190%22%20stroke%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Cline%20x1%3D%22260%22%20y1%3D%2220%22%20x2%3D%22260%22%20y2%3D%22190%22%20stroke%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Cline%20x1%3D%22300%22%20y1%3D%2220%22%20x2%3D%22300%22%20y2%3D%22190%22%20stroke%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Cline%20x1%3D%2235%22%20y1%3D%2230%22%20x2%3D%22315%22%20y2%3D%2230%22%20stroke%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Cline%20x1%3D%2235%22%20y1%3D%2270%22%20x2%3D%22315%22%20y2%3D%2270%22%20stroke%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Cline%20x1%3D%2235%22%20y1%3D%22110%22%20x2%3D%22315%22%20y2%3D%22110%22%20stroke%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Cline%20x1%3D%2235%22%20y1%3D%22150%22%20x2%3D%22315%22%20y2%3D%22150%22%20stroke%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Cline%20x1%3D%2235%22%20y1%3D%22190%22%20x2%3D%22315%22%20y2%3D%22190%22%20stroke%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Cpath%20d%3D%22M35%2015%20V190%20H320%22%20stroke%3D%22currentColor%22%20fill%3D%22none%22%20stroke-width%3D%221.4%22%2F%3E%3Cellipse%20cx%3D%22235%22%20cy%3D%2260%22%20rx%3D%2275%22%20ry%3D%2239%22%20fill%3D%22%2316a34a%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%2316a34a%22%20stroke-dasharray%3D%224%204%22%2F%3E%3Ccircle%20cx%3D%22233%22%20cy%3D%2243%22%20r%3D%225%22%20fill%3D%22%2316a34a%22%2F%3E%3Ctext%20x%3D%22222%22%20y%3D%2235%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E%E5%96%9C%E6%AC%A2%E5%90%83%E8%8B%B9%E6%9E%9C%3C%2Ftext%3E%3Ccircle%20cx%3D%22252%22%20cy%3D%2276%22%20r%3D%225%22%20fill%3D%22%2316a34a%22%2F%3E%3Ctext%20x%3D%22242%22%20y%3D%2291%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E%E5%96%9C%E6%AC%A2%E5%90%83%E9%A6%99%E8%95%89%3C%2Ftext%3E%3Ccircle%20cx%3D%2281%22%20cy%3D%22144%22%20r%3D%225%22%20fill%3D%22%236366f1%22%2F%3E%3Ctext%20x%3D%2294%22%20y%3D%22148%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3E%E5%96%9C%E6%AC%A2%E5%86%99%E4%BB%A3%E7%A0%81%3C%2Ftext%3E%3Ctext%20x%3D%22321%22%20y%3D%22207%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E%E7%BB%B4%E5%BA%A6%201%3C%2Ftext%3E%3Ctext%20x%3D%2224%22%20y%3D%2212%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%E7%BB%B4%E5%BA%A6%202%3C%2Ftext%3E%3Cpath%20d%3D%22M91%20133%20L214%2079%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%224%204%22%20opacity%3D%22.4%22%2F%3E%3Ctext%20x%3D%22140%22%20y%3D%22120%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E%E8%AF%AD%E4%B9%89%E5%B7%AE%E5%BC%82%E8%BE%83%E5%A4%A7%3C%2Ftext%3E%3C%2Fsvg%3E)

**embedding** 模型会把内容意思更相近的，在坐标轴上让它们的距离更近；内容意思相差大的，在坐标轴上让它们的距离离得更远。
苹果和香蕉都属于水果，因此经过训练良好的嵌入模型编码后，其向量通常更加接近。

实际应用中的向量可能有384、768、1024、1536等维度，具体取决于嵌入模型。

经过向量化之后每一个 **chunk**都会对应一个向量。我们把这个文本内容和对应它对应的向量一起存入**向量数据库**。数据库需要有至少两个表头：一个是文本内容，一个是对应向量。

至此，将文本切块并向量化存入向量数据库之后，数据准备阶段就完成了。

向量数据库
+ 一种专门用于存储、管理和检索高维向量数据的数据库，通过余弦相似度、欧氏距离等数学方法实现语义检索。

 常见向量数据库简介

| 数据库                                                                     | 类型            | 主要特点                 | 适用场景              |
| ----------------------------------------------------------------------- | ------------- | -------------------- | ----------------- |
| [ChromaDB](https://www.trychroma.com/?utm_source=chatgpt.com)           | 开源向量数据库       | 轻量级、部署简单、Python 集成方便 | RAG 入门、个人知识库、快速开发 |
| [Milvus](https://milvus.io/?utm_source=chatgpt.com)                     | 开源向量数据库       | 分布式架构、高并发、支持大规模向量检索  | 大型企业知识库           |
| [Qdrant](https://qdrant.tech/?utm_source=chatgpt.com)                   | 开源向量数据库       | Rust 开发、高性能、丰富的元数据过滤 | 企业级 RAG、生产环境      |
| [pgvector](https://github.com/pgvector/pgvector?utm_source=chatgpt.com) | PostgreSQL 扩展 | 支持 SQL 与向量联合查询       | 已有关系型数据库的项目       |

### 第二阶段：用户提问

用户输入一个问题，比如问题是“张三是谁”。我们把问题也使用 **embedding**模型转成向量，并用这个向量分别和数据库中的每一个向量去计算相似度，实现语义检索。

很多种相似度的计算方法，常见的是**余弦相似度**和**欧式距离**。余弦相似度就是计算问题的坐标和其余的坐标之间的夹角的 cos 值；欧式距离就是直接计算问题的这个坐标和其他点的直线距离。

计算完成后返回其中最相关的 **top k** 个块。K 是数学中的常数，它可以等于一，可以等于十，可以等于 100。假设这个 **top k** 是4，那就是召回了四个片段。

上面一步只是粗筛，它只能判断我这几个片段和问题像不像，但不能保证这四个片段到底有没有回答这个问题。所以我们会再加一层 **RERANK**，也就是**重排序**。即用更强的模型，把这四个候选片段和这个问题逐一去进行对比。**rerank** 的这一步判断的是：这四段内容到底是否真的回答了这个问题。

接着在召回的这四个片段中，比方说选择的两个片段是最可以回答这个问题。

最后我们会将用户问题、检索到的参考资料和一些提示词，（比如提示词是“严格按照资料进行生成，不知道就说不清楚，不要胡乱回答”），将它们一起组成 **prompt**，然后交给大模型生成答案。

至此是整个 **RAG** 的核心流程。
**RAG 它没有改变大模型本身，它只是给它加了一层查资料的能力**。

```mermaid

flowchart TD

    A["原始资料"] --> B["读取并切成 Chunk"]

    B --> C["资料 Embedding"]

    C --> D["Chroma 知识库"]

    Q["输入问题"] --> E["问题 Embedding"]

    D --> F["检索相关 Chunk"]

    E --> F

    F --> G["原文与问题写入 Prompt"]

    Q --> G

    G --> H["模型生成回答"]

```

## RAG的卡点及优化方向

1.**文档预处理&数据清洗**
企业数据一般情况下不是很干净的文本。它可能有 PDF、有表格、有图片等等多格式文件。特别是PDF 解析非常复杂。所以实际做商业落地项目时候，**数据清洗**非常重要。有的还会结合版面模型/OCR识别技术解剖各种不同格式的文档。

2.**chunk大小选取**
如果块切得太大，比如1万个字一个块，一个块里面包含的主题非常多，检索会不准确。比如：想搜索关于 A 的内容，但是检索块里面包含了 ABCD。
如果切的这个块太小，又会造成语义断裂。比如：“张三是一个好人”，如果把“张三”切成一个块，把“是一个好人”切成一个块，被拆开后模型不知道谁是一个好人，因为块和块之间是分开的。
所以怎么分块是一个技巧。我们需要保证每一个块它的语义都是相对完整的，本质就是信息的颗粒度要刚好。这个分块要在具体场景中去具体分析。

3.**用户提问**
我们在跟大模型的聊天往往问题比较短，比较模糊，口语化，碎片化。比如说在这里用户提问“张三是谁”。因此我们需要经过 **query rewrite** 进行**问题重写**。
经过**问题重写**之后优化用户的问题，核心目的是为了让优化后的问题更适合后面的向量检索，更能够贴合知识库。比如：把“张三是谁”重写成了“详细介绍张三的性别、年龄、家庭住址等等等的情况”。这一步去补充一些隐含信息，一些用户没有说出口的需求需要自动补上。

4.**检索方式**
上文展示的是向量相似度检索。实际中常用的叫做**混合检索**，它是**关键词检索**和**向量相似度检索**一起进行检索。
关键词检索像查字典，精准对着字去查。
向量相似度检索像问朋友，朋友懂你的意思，但是可能会有出入。它在语义理解上效果更好。
混合检索相当于在查询一个问题的时候，先查字典，然后再问朋友，然后综合判断。两种检索互补。

5.**模型基座的选型**

## RAG代码演示
### 1. Milvus 向量数据库
#### 1.1 选择 Milvus
Milvus 是一个开源的向量数据库，专为 AI 应用设计，支持大规模向量数据的存储、索引和检索。它具备以下核心特性：
- **高性能**：毫秒级向量检索，支持百万到百亿级向量
- **易用性**：提供 Python SDK，API 简洁直观
- **可扩展性**：支持分布式部署，水平扩展
- **多索引支持**：HNSW、IVF、DiskANN 等多种索引算法
- **多模态友好**：支持文本、图像、音频等多种数据类型
#### 1.2 Milvus Lite vs Milvus Server
Milvus 提供了两种使用方式：
| 特性         | Milvus Lite                    | Milvus Server                           |
| :----------- | :----------------------------- | :-------------------------------------- |
| **部署方式** | 本地文件，无需启动服务         | 独立服务，需要启动                      |
| **适用场景** | 开发、测试、小规模应用         | 生产环境、大规模应用                    |
| **数据存储** | 以 `.db` 结尾的本地目录 | 取决于单机或分布式部署                  |
| **性能**     | 适合中小规模（<100 万向量）    | 支持大规模（百万到百亿级）              |
| **使用方式** | `MilvusClient(uri="./xxx.db")` | `connections.connect(host="localhost")` |
### 2. 数据准备：从文档到向量
#### 2.1 文档预处理
在实际应用中，我们需要将原始文档转换为向量。这个过程包括：
1. **文档加载**：从文件、数据库或 API 加载文档
2. **文档分块**：将长文档切分为较小的块（chunks）
3. **向量化**：使用 Embedding 模型将文本转换为向量
#### 2.2 文档分块策略
文档分块是 RAG 系统的关键步骤，直接影响检索效果：
```python
def chunk_document(text, chunk_size=512, overlap=50):
    """
    文档分块

    Args:
        text: 原始文档文本
        chunk_size: 每块的大小（字符数或tokens）
        overlap: 块之间的重叠大小，保证上下文连贯性

    Returns:
        文档块列表
    """
    chunks = []
    start = 0

    while start < len(text):
        end = start + chunk_size
        chunk = text[start:end]
        chunks.append(chunk)
        start = end - overlap  # 重叠，保证上下文连贯

    return chunks
```
**分块策略选择**
- **固定大小分块**：简单快速，适合结构化文档
- **语义分块**：按句子或段落边界分块，保持语义完整性
- **滑动窗口**：使用重叠窗口，避免信息丢失
#### 2.3 向量化：选择 Embedding 模型
选择合适的 Embedding 模型至关重要：
| 模型                  | 维度 | 语言支持 | 适用场景         | 性能  |
| :-------------------- | :--- | :------- | :--------------- | :---- |
| **all-MiniLM-L6-v2**  | 384  | 英文     | 快速原型、演示   | ⭐⭐⭐   |
| **BGE-large-en-v1.5** | 1024 | 英文     | 生产环境、高精度 | ⭐⭐⭐⭐⭐ |
| **BGE-large-zh-v1.5** | 1024 | 中文     | 中文检索         | ⭐⭐⭐⭐⭐ |
| **E5-mistral-7b**     | 4096 | 多语言   | 长文档检索       | ⭐⭐⭐⭐  |
**代码示例**：
```python
from sentence_transformers import SentenceTransformer

# 选择模型（根据需求）
embedding_model = "sentence-transformers/all-MiniLM-L6-v2"  # 快速，80MB
# embedding_model = "BAAI/bge-large-en-v1.5"  # 高精度，1.3GB

# 加载模型
encoder = SentenceTransformer(embedding_model)

# 生成向量
texts = ["Milvus is a vector database...", "RAG combines retrieval and generation..."]
embeddings = encoder.encode(texts, normalize_embeddings=True)

print(f"向量维度: {embeddings.shape}")  # (2, 384) 或 (2, 1024)
```
### 2.4 创建 Milvus 集合
在插入数据之前，需要先创建集合（Collection）：
```python
from pymilvus import MilvusClient

# 连接Milvus（自动使用Milvus Lite）
client = MilvusClient(uri="./milvus_demo.db")

# 集合配置
collection_name = "documents"
dimension = 384# 根据Embedding模型选择：all-MiniLM-L6-v2=384, BGE-large=1024

# 检查集合是否存在
if client.has_collection(collection_name):
    print(f"集合 {collection_name} 已存在，删除旧集合...")
    client.drop_collection(collection_name)
  
# 创建集合
client.create_collection(
    collection_name=collection_name,
    dimension=dimension,      # 向量维度
    metric_type="COSINE",     # 余弦相似度越大越相关；L2 距离则越小越相关
    auto_id=True,             # 自动生成ID
)

print(f"✓ 集合 {collection_name} 创建成功")
```
#### 2.5 插入数据
将向量和元数据插入 Milvus：
```python
# 准备数据
documents = [
    {
        "text": "Milvus is an open-source vector database...",
        "doc_id": "doc_001",
        "title": "Introduction to Milvus"
    },
    # ... 更多文档
]
  
# 生成向量
texts = [doc["text"] for doc in documents]
embeddings = encoder.encode(texts, normalize_embeddings=True)

# 准备插入数据
data = []
for i, (emb, doc) in enumerate(zip(embeddings, documents)):
    data.append({
        "vector": emb.tolist(),  # 向量（必须）
        "text": doc["text"],      # 文本内容
        "doc_id": doc["doc_id"],  # 业务ID
        "title": doc["title"],    # 标题
    })

# 插入数据
client.insert(collection_name=collection_name, data=data)
print(f"✓ 成功插入 {len(data)} 个文档")
```
**完整的数据准备脚本**：
```python

"""
完整的数据准备示例
"""
from pymilvus import MilvusClient
from sentence_transformers import SentenceTransformer
def prepare_data():
    # 1. 连接Milvus
    client = MilvusClient(uri="./milvus_demo.db")
    collection_name = "documents"

    # 2. 准备文档
    documents = [
        "Milvus is an open-source vector database...",
        "RAG combines information retrieval with language models...",
        # ... 更多文档
    ]

    # 3. 初始化Embedding模型
    encoder = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
    dimension = 384

    # 4. 创建集合
    if client.has_collection(collection_name):
        client.drop_collection(collection_name)

    client.create_collection(
        collection_name=collection_name,
        dimension=dimension,
        metric_type="COSINE",
        auto_id=True,
    )

    # 5. 生成向量并插入
    embeddings = encoder.encode(documents, normalize_embeddings=True)
    data = [
        {"vector": emb.tolist(), "text": doc}
        for emb, doc in zip(embeddings, documents)
    ]

    client.insert(collection_name=collection_name, data=data)
    print(f"✓ 数据准备完成，共 {len(data)} 个文档")

if __name__ == "__main__":
    prepare_data()
```
### 3. 核心实现：构建 RAG 系统
#### 3.1 RAG 系统架构
复习一下一个完整的 RAG 系统所包含组件：
```mermaid

flowchart LR

    1(用户查询) --> 2(向量检索（知识库）)

    2 --> 3(结果重排（可选）)

    3 --> 4(上下文构建)

    4 --> 5(LLM生成答案)

```
#### 3.2 基础 RAG 实现
让我们从最简单的 RAG 系统开始：
```python
from pymilvus import MilvusClient
from sentence_transformers import SentenceTransformer

class SimpleRAGSystem:
    """基础RAG系统"""

    def __init__(self, milvus_uri="./milvus_demo.db", collection_name="documents"):
        # 连接Milvus
        self.client = MilvusClient(uri=milvus_uri)
        self.collection_name = collection_name
        self.client.load_collection(collection_name=collection_name)
        
        # 初始化Embedding模型
        self.encoder = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")

    def retrieve(self, query: str, top_k: int = 10):
    
        """向量检索"""
        # 1. 编码查询
        query_vector = self.encoder.encode(query, normalize_embeddings=True)
        query_vector = query_vector.tolist()

        # 2. 在Milvus中搜索
        results = self.client.search(
            collection_name=self.collection_name,
            data=[query_vector],
            limit=top_k,
            search_params={"metric_type": "COSINE", "params": {}},
            output_fields=["text", "doc_id", "title"]
        )

        # 3. 格式化结果
        retrieved_docs = []
        for hit in results[0]:
            retrieved_docs.append({
                "id": hit.get("id", ""),
                "text": hit.get("entity", {}).get("text", ""),
                "score": hit.get("distance", 0.0),
                "doc_id": hit.get("entity", {}).get("doc_id", ""),
                "title": hit.get("entity", {}).get("title", ""),
            })
        return retrieved_docs

    def query(self, user_query: str, top_k: int = 5):
    
        """查询流程"""
        # 1. 检索
        retrieved_docs = self.retrieve(user_query, top_k=top_k)

        # 2. 构建上下文
        context = "\n\n".join([doc["text"] for doc in retrieved_docs])

        # 3. 返回结果（这里只返回上下文，实际应用中会调用LLM）
        return {
            "query": user_query,
            "context": context,
            "documents": retrieved_docs
        }

# 使用示例
rag = SimpleRAGSystem()
result = rag.query("What is Milvus?")
print(result["context"])
```
#### 3.3 增强版 RAG：添加重排
向量检索虽然快速，但可能不够精确。我们可以添加重排（Reranking）步骤来提升准确性：
```python
from transformers import AutoModelForSequenceClassification, AutoTokenizer
from typing import List, Dict, Any
import torch

class EnhancedRAGSystem(SimpleRAGSystem):
    """增强版RAG系统（带重排）"""

    def __init__(self, milvus_uri="./milvus_demo.db", collection_name="documents"):
        super().__init__(milvus_uri, collection_name)
  
        # 初始化重排模型（可选）
        self.reranker = None
        self.reranker_tokenizer = None
        try:
            print("正在加载重排模型...")
            reranker_model = "BAAI/bge-reranker-base"
            self.reranker = AutoModelForSequenceClassification.from_pretrained(reranker_model)
            self.reranker_tokenizer = AutoTokenizer.from_pretrained(reranker_model)
            self.reranker.eval()
            print("✓ 重排模型加载成功")
        except Exception as e:
            print(f"⚠️ 重排模型加载失败: {e}，将跳过重排步骤")

    def rerank(self, query: str, documents: List[str], top_k: int = 10):
        """重排：使用BGE-Reranker对检索结果进行精排"""
        if self.reranker is None or len(documents) == 0:
            return documents[:top_k]
  
        # 构建查询-文档对
        pairs = [[query, doc] for doc in documents]

        # Tokenize
        with torch.no_grad():
            inputs = self.reranker_tokenizer(
                pairs,
                padding=True,
                truncation=True,
                return_tensors="pt",
                max_length=512
            )

            # 计算相关性分数
            scores = self.reranker(**inputs).logits.squeeze(-1)

            # 按分数排序
            ranked_indices = scores.argsort(descending=True)

            # 返回Top-K
            reranked_docs = [documents[idx] for idx in ranked_indices[:top_k]]
            
        return reranked_docs

    def query(self, user_query: str, retrieve_top_k: int = 100, rerank_top_k: int = 10):

        """查询流程：检索 → 重排 → 构建上下文"""
        # 1. 向量检索（粗排）
        retrieved_docs = self.retrieve(user_query, top_k=retrieve_top_k)

        # 2. 重排（精排）
        doc_texts = [doc["text"] for doc in retrieved_docs]
        reranked_texts = self.rerank(user_query, doc_texts, top_k=rerank_top_k)

        # 3. 构建上下文
        context = "\n\n".join(reranked_texts)

        return {
            "query": user_query,
            "context": context,
            "retrieved_count": len(retrieved_docs),
            "reranked_count": len(reranked_texts)
        }
```

**重排的优势**：
- **提升准确性**：重排模型考虑查询和文档的交互，比单纯向量相似度更准确
- **灵活调整**：可以调整重排后的 Top-K，平衡准确性和成本
- **需要评估**：收益取决于候选集、模型和任务，不能保证固定准确率增幅
### 4. 关键优化：突破 U 型陷阱
#### 4.1 什么是 U 型陷阱？
研究发现，长上下文语言模型存在**位置偏差**（Position Bias）：
- **开头位置**（Primacy Bias）：部分任务更容易利用开头的相关信息
- **中间位置**（Lost in the Middle）：部分模型与任务中表现下降
- **结尾位置**（Recency Bias）：部分任务更容易利用结尾的相关信息
这意味着，如果关键信息放在中间位置，模型可能无法有效利用，导致性能下降。
#### **4.2 位置优化策略**
通过**位置优化**，我们可以突破 U 型陷阱：
**核心策略**：
1. **最相关文档 → 开头**：利用 Primacy Bias
2. **次相关文档 → 中间**：低优先级
3. **用户问题 → 结尾**：利用 Recency Bias
#### 4.3 实现位置优化
```python
class OptimizedRAGSystem(EnhancedRAGSystem):
    """优化版RAG系统（位置优化）"""

    def build_context(self, query: str, retrieved_docs: List[Dict[str, Any]]) -> str:
        """
        构建上下文（位置优化：突破U型陷阱的关键步骤）  

        策略：
        - 最相关文档 → 开头（利用Primacy Bias）
        - 次相关文档 → 中间（低优先级）
        - 用户问题 → 结尾（利用Recency Bias）
        
        """

        if len(retrieved_docs) == 0:
            return f"系统提示：请回答问题。\n\n用户问题：{query}"

        # query 已按重排结果排序；再次按向量分数排序会覆盖重排顺序。
        sorted_docs = retrieved_docs

        # 构建上下文
        context_parts = []
        
        # 系统提示
        context_parts.append("系统提示：请基于以下文档回答问题。\n")

        # 最相关文档（开头位置 - 利用Primacy Bias）
        context_parts.append("# 最相关文档（开头位置）\n")
        top_docs = sorted_docs[:min(3, len(sorted_docs))]
        for i, doc in enumerate(top_docs, 1):
            text = doc.get("text", "")
            context_parts.append(f"文档 {i}：{text}\n")
  
        # 次相关文档（中间位置）
        if len(sorted_docs) > 3:
            context_parts.append("\n# 次相关文档（中间位置）\n")
            secondary_docs = sorted_docs[3:]
            for i, doc in enumerate(secondary_docs, 4):
                text = doc.get("text", "")
                context_parts.append(f"文档 {i}：{text}\n")

        # 用户问题（结尾位置 - 利用Recency Bias）
        context_parts.append("\n# 用户问题（结尾位置）\n")
        context_parts.append(f"用户问题：{query}")
        
        return"\n".join(context_parts)

    def query(self, user_query: str, retrieve_top_k: int = 100, rerank_top_k: int = 10):

        """完整查询流程：检索 → 重排 → 位置优化 → 生成"""
        print(f"\n查询：{user_query}\n")

        # 1. 向量检索
        print(f"步骤 1: 向量检索（Top-{retrieve_top_k}）...")
        retrieved_docs = self.retrieve(user_query, top_k=retrieve_top_k)
        print(f"✓ 检索到 {len(retrieved_docs)} 个文档")
        
        if len(retrieved_docs) == 0:
            return {"query": user_query, "context": "", "answer": "未找到相关文档。"}

        # 2. 重排（可选）
        if self.reranker is not None:
            print(f"\n步骤 2: 重排（Top-{rerank_top_k}）...")
            doc_texts = [doc["text"] for doc in retrieved_docs]
            reranked_texts = self.rerank(user_query, doc_texts, top_k=rerank_top_k)

            # 更新文档列表（只保留重排后的文档）
            reranked_docs = [
                doc for doc in retrieved_docs
                if doc["text"] in reranked_texts
            ]

            # 按重排顺序重新排序
            text_to_doc = {doc["text"]: doc for doc in reranked_docs}
            reranked_docs = [text_to_doc[text] for text in reranked_texts]
            print(f"✓ 重排完成，返回 Top-{len(reranked_docs)} 个文档")

        else:
            print(f"\n步骤 2: 跳过重排（未配置Reranker）...")
            reranked_docs = retrieved_docs[:rerank_top_k]
            print(f"✓ 使用检索结果，返回 Top-{len(reranked_docs)} 个文档")

        # 3. 位置优化构建上下文
        print(f"\n步骤 3: 位置优化构建上下文...")
        context = self.build_context(user_query, reranked_docs)
        print(f"✓ 上下文构建完成（长度：{len(context)} 字符）")

        # 4. 生成答案（这里只返回上下文，实际应用中会调用LLM）
        print(f"\n步骤 4: 上下文已准备就绪\n")

        return {
            "query": user_query,
            "retrieved_docs": retrieved_docs[:5],  # 只返回前5个用于展示
            "reranked_docs": reranked_docs,
            "context": context,
            "answer": "【提示】未配置LLM，仅返回上下文。\n\n" + context
        }
```


## 扩展：Native RAG之后

以 “文档切块-向量化-topk检索-拼简单Prompt给 LLM生成” 为核心流程的简单rag被称为Native RAG。但其在复杂查询、多源知识、长上下文和可控性上仍有提升空间。介绍以下rag进阶技术，后续深入学习rag可作参照：
### 一. 整体架构
- **Advanced RAG**：在 Native RAG 基础上优化检索前、检索中、检索后链路。如查询改写、混合检索、重排序、上下文压缩等，提升检索与生成质量。
- **Modular RAG**：把 RAG 拆成可插拔模块，便于按场景组合和替换。
- **Hybrid RAG**：混合多种检索方式或数据源，如向量检索 + 关键词检索、结构化数据 + 非结构化文档，兼顾语义召回与精确匹配。
- **Graph RAG**：引入知识图谱或图结构，利用实体关系进行多跳检索和关系推理，适合关联性强、需要全局理解的知识场景。
- ==**Agentic RAG**==：让智能体参与检索与生成，可自主规划、选择工具、多轮检索和结果校验，适合复杂任务与动态决策场景。
### 二. 各链路环节增强
**1. 索引与切块增强**
- **Context Enrichment（上下文增强）**：为切块补充元数据、邻接块、摘要或背景信息，减少切块造成的语义断裂。
**2. 检索前增强**
- **Query Transformation（查询变换）**：对用户查询做改写、扩展、分解或多查询生成，使检索更贴近知识库表达。
- **HyDE（Hypothetical Document Embeddings）**：先让 LLM 生成“假设性答案文档”，再用其向量检索真实文档，缓解查询与文档表述不一致的问题。
**3. 检索中增强**
- **Hybrid Search（混合搜索）**：结合 BM25/关键词检索与向量检索，通过融合排序提升召回与准确性。
- **Hierarchical Index Retrieval（分层索引检索）**：构建多级索引或摘要层级，先粗粒度定位再细粒度检索，降低大规模文档检索成本。
**4. 检索后增强**
- **Context Compression（上下文压缩）**：对检索结果去冗余、提要点或筛选相关片段，降低 Prompt 长度与噪声。
### 三. 协同
- **Query Router（查询路由）**：根据问题类型选择不同数据源、检索器、工具或处理流程，避免所有问题走同一条链路。
- **Multi-Agent（多智能体）**：多个智能体分工完成查询理解、检索、校验、生成等任务，提升复杂流程的协作能力。
- 说明：**Agentic RAG 偏整体范式**，而 **Query Router、Multi-Agent** 是常见的实现手段。


## 作业

1.掌握rag基本流程
2.自行跑一遍rag重排+位置优化版代码
3.了解rag进阶技术