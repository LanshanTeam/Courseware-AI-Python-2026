# FastAPI 入门：框架、参数与数据校验

> 本次课主要内容：FastAPI 的基本框架与优点、路由和请求参数、Pydantic 嵌套模型与数据校验、依赖注入、中间件、自动生成 API 文档。

前面我们写的 Python 程序，大多是在自己电脑上运行，输入数据后直接看终端输出。现在假设你已经写好了一个文本分类函数，想让前端同学或者其他程序调用它，应该怎么做？

我们需要让程序能够接收 HTTP 请求，把请求里的数据交给 Python 函数处理，再把结果返回给调用方。这节课就用 FastAPI 来完成这个过程。先把最简单的程序跑起来，再逐步补上参数、校验和公共逻辑，不用一开始就记住所有组件的名字。

> **示例使用方式**：本课使用 Python 3.10 及以上的类型注解写法，以及 Pydantic v2。代码按小节分别演示，省略初始化的片段接在已有的 `app` 后面；出现相同方法、相同路径时，替换之前的示例即可。不要把所有小节直接拼成一个文件。

## 一、先认识 FastAPI 的整体框架

我们先看 FastAPI 在整个程序中负责哪一部分。**FastAPI 是一个用来编写 Web API 的 Python 框架**，API 可以先理解为提供给其他程序调用的接口。浏览器、前端页面或者另一个 Python 程序，都可以作为客户端向它发送请求。

这里还会用到 Uvicorn。它是运行应用的 ASGI 服务器，负责接收网络请求，并按 ASGI（异步服务器网关接口）约定与应用交互；FastAPI 则负责路由、参数处理和响应等应用逻辑。先记住两者分工就够了：**Uvicorn 运行服务，FastAPI 组织接口。**

先不考虑数据库和模型推理，一个请求大致经过下面这些步骤：

```text
客户端
  │ HTTP 请求
  ▼
FastAPI 应用
  ├─ 路由：根据请求方法和路径找到处理函数
  ├─ 参数处理：读取路径、查询字符串和请求体
  ├─ 数据校验：检查输入是否符合声明
  ├─ 业务函数：执行应用逻辑
  └─ 响应处理：把结果返回为 HTTP 响应
  │
  ▼
客户端收到 JSON 等响应
```

用一句话概括：**路由负责找到函数，参数处理负责把请求数据交给函数，业务函数负责完成工作，响应处理负责把结果交还客户端。**

### 1.1 安装并运行

建议在虚拟环境中安装：

```bash
pip install "fastapi[standard]"
```

新建 `main.py`：

```python
from fastapi import FastAPI

# app 是整个 Web 应用的入口，路由和中间件都会注册到它上面。
app = FastAPI()


# 装饰器把 URL 路径和 HTTP 方法绑定到下面的函数。
@app.get("/")
async def root():
    # 返回字典时，FastAPI 会将其转换为 JSON 响应。
    return {"message": "Hello, FastAPI!"}
```

启动开发服务器：

```bash
uvicorn main:app --reload
```

- `main` 是文件名 `main.py`，不包含 `.py`。
- `app` 是文件中创建的 FastAPI 应用对象。
- `--reload` 会在开发时监视代码变化并自动重启，生产环境不使用此选项。

打开 `http://127.0.0.1:8000/`，你会看到：

```json
{"message": "Hello, FastAPI!"}
```

这个 demo 先关注三个地方：

- `app = FastAPI()` 创建应用对象，后面定义的接口都注册到这个对象上。
- `@app.get("/")` 表示收到 `GET /` 时，调用下面的 `root` 函数。路径 `/` 就是网站的根路径。
- `return` 将结果交给 FastAPI，由框架生成 HTTP 响应。这里不是 `print`：`print` 只会输出到服务端终端，客户端需要的是返回值。

另外，文件名和应用变量名决定了启动命令。假如文件改为 `server.py`，变量仍叫 `app`，命令就应改为 `uvicorn server:app --reload`。启动命令需要在能够导入这个文件的目录下执行。

这里使用了 `async def`，大家先知道它用于定义异步函数即可。普通同步逻辑也可以写成 `def`，后面会进一步说明如何选择。

### 1.2 一次请求如何经过应用？

以 `GET /users/12?verbose=true` 为例：

1. 客户端发送 HTTP 请求。
2. FastAPI 根据 `GET` 和 `/users/12` 找到匹配的路由。
3. 从路径中读取 `user_id=12`，从查询字符串中读取 `verbose=true`。
4. 根据函数参数的类型声明转换并校验数据。
5. 调用路由函数，执行业务逻辑。
6. 将返回值编码为响应并发送给客户端。

### 1.3 从一个 demo 看框架做了什么

官方文档里最简单的路由可以写成这样：

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def read_root():
    return {"Hello": "World"}


@app.get("/items/{item_id}")
def read_item(item_id: int, q: str | None = None):
    return {"item_id": item_id, "q": q}
```

运行服务后可以访问：

```text
http://127.0.0.1:8000/
http://127.0.0.1:8000/items/5?q=somequery
```

第二个地址返回的内容大致是：

```json
{"item_id": 5, "q": "somequery"}
```

像这样写个装饰器，就能把 Python 方法注册成路由。你不用自己处理底层 socket，也不需要手动拆 HTTP 请求字符串；把路径和参数声明清楚，框架会把请求映射到对应函数。

这个小例子里，`item_id` 来自路径，`q` 来自查询字符串。一个函数里同时有不同来源的参数，FastAPI 会根据路径定义和参数声明判断从哪里取值。下面我们就把这个拆解过程展开看。

---

## 二、FastAPI 的优点

了解框架整体结构后，大家可能会问：这些功能自己写也能实现，为什么还要用框架？主要是因为很多接口都会重复处理参数、检查数据、生成响应。FastAPI 把这些常见工作组织好了，我们可以把更多精力放在业务代码上。

### 2.1 使用熟悉的 Python 类型注解

```python
@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"user_id": user_id}
```

`user_id: int` 在这里有两个作用：一是让编辑器和读代码的人知道它应当是整数，二是让 FastAPI 在处理请求时尝试转换和校验输入。

这里要区分一下：**普通 Python 函数的类型注解本身不会自动执行运行时校验**。是 FastAPI 读取了这些声明，才有了接口中的解析与校验行为。

### 2.2 自动解析和校验请求数据

接口可以声明需要整数、字符串或某种数据模型。比如我们要求商品价格大于 0，那么客户端传入负数时，框架会整理出对应的校验错误，而不是让错误数据直接进入后续逻辑。

不过，自动校验只覆盖已经声明的规则。商品是否存在、当前用户能否购买、库存是否足够，仍需要我们自己查询和判断。**数据格式正确，只是进入业务处理的第一步。**

### 2.3 自动生成 API 文档

FastAPI 会根据路由、类型注解和 Pydantic 模型生成 OpenAPI 描述，并提供可以直接试用接口的网页文档。修改接口声明后，文档也会随之更新。

### 2.4 支持同步和异步函数

路由可以写成 `def` 或 `async def`。如果业务中要等待异步数据库驱动或异步 HTTP 客户端，可以使用 `async def` 和 `await`；同步库通常搭配同步路由更合适。

### 2.5 适合逐步组织成较大的应用

小项目可以先把路由写在一个文件中。随着功能增加，可以使用路由器、依赖和独立模块拆分功能。框架不会要求一开始就搭建复杂结构。

---

## 三、路由与请求参数

一个接口的路径和方法确定之后，下一件事就是看它需要什么数据。先把路径参数和查询参数说清楚，再看放在请求体中的复杂数据。

路由通常由 **HTTP 方法** 和 **路径** 共同确定。常见方法包括：

| 方法 | 常见用途 |
| --- | --- |
| `GET` | 获取数据 |
| `POST` | 创建数据或提交处理任务 |
| `PUT` | 整体更新数据 |
| `PATCH` | 部分更新数据 |
| `DELETE` | 删除数据 |

这些是常见约定，具体行为由接口实现决定。

### 3.1 路由

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/users")
def get_users():
    return {"message": "获取用户列表"}


@app.post("/users")
def create_user():
    return {"message": "创建用户"}


@app.delete("/users/{user_id}")
def delete_user(user_id: int):
    return {"message": f"删除用户 {user_id}"}
```

FastAPI 的路由写法很直接：把函数和请求方法、路径关联起来就行。完整项目当然不会把所有接口都堆在一个文件里。功能变多后，可以用 `APIRouter` 按模块拆分，例如用户接口放在 `routers/user.py`，认证接口放在 `routers/auth.py`，最后由主应用统一注册。

先看一个简单结构：

```text
app/
├── main.py
└── routers/
    ├── user.py
    └── auth.py
```

`routers/user.py`：

```python
from fastapi import APIRouter

# prefix 统一加到本路由器的路径前，tags 用于文档分组。
router = APIRouter(prefix="/users", tags=["用户"])


@router.get("/")
def list_users():
    return []
```

`main.py`：

```python
from fastapi import FastAPI
from routers.user import router as user_router

app = FastAPI()
# include_router 将用户路由注册到主应用中，最终路径是 /users/。
app.include_router(user_router)
```

这里的 `APIRouter` 可以先理解为“分组管理的一批路由”。把不同功能放在不同文件里，查找和维护都会更清楚；最终它们仍属于同一个 FastAPI 应用，也会出现在同一份 API 文档中。

先了解这种组织方式即可，本课的小例子为了方便理解仍会直接使用 `app` 注册路由。

如果存在固定路径和路径参数，先注册固定路径：

```python
# 固定路径应放在通用路径参数之前，避免 "me" 被当作 user_id。
@app.get("/users/me")
def get_current_user():
    return {"username": "xiaoming"}


@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"user_id": user_id}
```

### 3.2 参数从哪里来？

刚才我们看到，URL 中可以同时有路径参数和查询参数。FastAPI 的参数处理可以先记成这几个动作：**拆解请求、映射到函数参数、转换并校验、再调用函数**。具体解析过程由框架处理；我们主要要做的是把路由函数的参数写清楚。

FastAPI 一般根据这些信息判断参数来源：路径模板中出现的名称是路径参数；简单类型且不在路径里的参数通常是查询参数；Pydantic 模型通常作为请求体。若一个接口混合多种来源，显式使用 `Path`、`Query`、`Body` 等声明会更容易读，也能把限制和说明写在接口定义里。

接下来我们分别看这些参数。

| 参数类型 | 位置 | 示例 |
| --- | --- | --- |
| 路径参数 | URL 路径中 | `/users/12` |
| 查询参数 | URL 的 `?` 之后 | `/items?skip=0&limit=10` |
| 请求体 | HTTP 请求的 body 中，常使用 JSON | `{"name":"书"}` |
| 请求头 | HTTP headers 中 | `Authorization: Bearer ...` |
| Cookie | HTTP cookie 中 | 会话标识 |

本节重点学习路径参数、查询参数和请求体；请求头和 Cookie 可使用 FastAPI 对应的 `Header`、`Cookie` 声明读取。

### 3.3 路径参数

路径参数常用于资源的唯一标识，比如用户 ID、商品 ID。它出现在路径中，用大括号标出，而且通常是必填的：请求 URL 必须匹配这段路径，才能命中接口。

```python
@app.get("/users/{user_id}")
def get_user(user_id: int):
    # 路径中的文本先被解析，再按 int 声明转换和校验。
    return {"user_id": user_id}
```

访问 `GET /users/123`，返回：

```json
{"user_id": 123}
```

这段代码可以按三步理解：

1. `"/users/{user_id}"` 中的大括号表示路径里有一个动态部分。访问 `/users/123` 时，FastAPI 把文本 `123` 取出来。
2. 路由函数参数名 `user_id` 和路径中的名称对应，所以取到的值会传给这个参数。
3. 参数声明为 `int`，FastAPI 尝试将路径文本转换成整数。转换成功才调用函数；转换失败，就返回参数错误，函数体不会执行。

前面的小例子演示了路径参数。这里再单独使用 `/items/{item_id}`：为了让代码意图更明显，可以显式写 `Path`，顺便附上说明或限制：

```python
from typing import Annotated
from fastapi import Path


@app.get("/items/{item_id}")
def read_item(item_id: Annotated[int, Path(description="项目 ID", gt=0)]):
    return {"item_id": item_id}
```

例如 `/items/5` 可以通过 `gt=0` 检查；`/items/0` 不满足条件，会在执行函数前返回校验错误。

### 3.4 查询参数

查询参数常用于搜索、筛选、分页和排序。像 `GET /search?keyword=fastapi&page=1`，问号后每一组 `名字=值` 就是一个查询参数；多组参数用 `&` 连接。

先看一个分页接口：

```python
@app.get("/items")
def get_items(skip: int = 0, limit: int = 10):
    # 未传入时使用默认值。
    return {"skip": skip, "limit": limit}
```

访问 `GET /items?skip=20&limit=5`，FastAPI 会把 URL 中的查询字符串拆成 `skip` 和 `limit`，分别转换为整数后传入函数。查询参数也有默认值：访问 `/items` 时，函数仍可以正常调用，拿到 `skip=0` 和 `limit=10`。

注意，查询字符串里的值在 HTTP 层面都是文本，`?skip=20` 并不是直接把 Python 整数 `20` 发送给服务端，而是发送字符 `20`。FastAPI 根据函数参数的 `int` 声明进行转换。若转换失败或违反 `Query` 限制，函数体同样不会执行。

分页接口常见做法是用 `skip` 表示跳过前多少条，用 `limit` 表示最多取多少条。设置 `limit` 上限可以避免一次请求返回过多数据；设置最小值则能避免负数页码或负数数量进入业务逻辑。

可选字符串参数可以这样声明：

```python
@app.get("/search")
def search(q: str | None = None):
    # q 可以缺省；缺省时 Python 值为 None。
    return {"keyword": q}
```

`str | None` 表示类型允许字符串或 `None`，`= None` 表示参数有默认值、不是必填参数。

### 3.5 用 Query 限制查询参数

下面用 `Query` 显式声明搜索参数的约束和说明。这个示例与上一节的 `/search` 是不同的独立示例，运行时用它替换上一段同路径代码：

```python
from typing import Annotated

from fastapi import Query


@app.get("/search")
def search(
    keyword: Annotated[str, Query(min_length=1, description="搜索关键词")],
    page: Annotated[int, Query(ge=1)] = 1,
    size: Annotated[int, Query(ge=1, le=100)] = 10,
):
    # 参数已通过 Query 规则校验，再进入搜索逻辑。
    return {"keyword": keyword, "page": page, "size": size}
```

这里的 `keyword` 是必填搜索词，`page` 如果不传就默认为 1，并且不能小于 1；`size` 默认 10，允许范围是 1 到 100。访问 `GET /search?keyword=fastapi&page=2&size=20` 时，框架把查询值解析、校验后传给函数。

`ge` 是 greater than or equal（大于等于），`le` 是 less than or equal（小于等于）。例如 `page=0`、`size=0` 或 `size=101` 都会校验失败，不会进入搜索函数。这里的限制不仅让程序少写几段 `if`，也把接口允许的范围直接表达出来，自动文档里同样能看到这些规则。

如果省略 `Query`，直接写成 `def search(keyword: str, page: int = 1)` 也能工作，FastAPI 会根据参数类型和默认值推断来源、必填状态。但当参数变多或需要约束时，显式声明更直观，也更便于生成说明。

### 3.6 请求体与其他参数类型

创建数据时，通常通过 JSON 请求体传入内容。下面先看一个独立的小例子：同一个接口同时接收路径参数、查询参数和请求体。关于 `BaseModel` 的详细用法，我们下一节再讲。

```python
from typing import Annotated
from fastapi import Body, Path, Query
from pydantic import BaseModel


class UserCreateRequest(BaseModel):
    identifier: str
    password: str


@app.post("/users/{user_id}")
def update_user(
    user_id: Annotated[int, Path(gt=0)],
    notify: Annotated[bool, Query()] = False,
    data: UserCreateRequest = Body(...),
):
    return {"user_id": user_id, "notify": notify, "username": data.identifier}
```

`Body(...)` 表示请求体是必填的；`Path(gt=0)` 限制用户编号必须大于 0；`notify` 从查询字符串中读取，没传时为 `False`。例如请求可写成：

```text
POST /users/12?notify=true
```

请求体中再放 `UserCreateRequest` 所要求的 JSON。像这样明确标出不同来源后，阅读函数签名就能知道客户端要如何组织请求。

除了路径、查询和请求体，HTTP header 和 cookie 也能声明为参数，常用于认证 token 或客户端信息。本课先了解它们的来源即可，暂时不展开认证流程。

---

## 四、Pydantic：数据模型、嵌套与校验

### 4.1 为什么需要 Pydantic？

刚才我们看到路径参数和查询参数可以用 `int`、`str` 这类类型注解描述。创建商品时，请求里往往有多个字段，而且每个字段有自己的规则：名称不能为空，价格必须大于 0，库存不能是负数。

如果只接收一个普通字典，我们需要自己检查字段是否存在、类型是否合适、规则是否满足；每个接口都重复检查，很快就会变得难维护。简单来说：在函数参数中写一个 Pydantic 模型，FastAPI 就会把请求体 JSON 按这个模型解析，再将通过校验的模型对象交给函数。

下面定义一个商品创建模型，再用它作为接口的参数：

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()


class ProductCreate(BaseModel):
    # Field 将字段约束和文档说明集中写在模型定义中。
    name: str = Field(min_length=1, max_length=50, description="商品名称")
    price: float = Field(gt=0, description="商品价格")
    description: str | None = None
    stock: int = Field(default=0, ge=0)


@app.post("/products")
def create_product(product: ProductCreate):
    # 此处拿到的是完成解析和校验后的模型对象。
    return {"message": "创建成功", "product": product}
```

字段含义如下：

| 字段 | 类型 | 规则 |
| --- | --- | --- |
| `name` | 字符串 | 长度为 1～50 |
| `price` | 浮点数 | 必须大于 0 |
| `description` | 字符串或 `None` | 可选，默认 `None` |
| `stock` | 整数 | 大于或等于 0，默认 `0` |

现在试着把合法请求和错误请求分别发送给接口。请求体里的字段是 JSON，因此字段名和嵌套结构要按 JSON 格式提交：

```json
{
  "name": "Python入门",
  "price": 39.9,
  "stock": 10
}
```

这里分别测试三种情况：

- 名称不传：`name` 没有默认值，是必填字段，因此校验失败。
- `price` 传 `-5`：数值类型可能没有问题，但违反了 `gt=0` 规则。
- `stock` 不传：它有默认值 `0`，因此模型会使用 `0`。

前三种情况说明了两个不同概念：**必填与否由是否有默认值决定，值是否合法由类型和约束决定。** `description: str | None = None` 可以缺省；传入字符串时则必须是字符串。

校验失败时，FastAPI 默认返回状态码 `422`。客户端错误响应会包含 `detail`，其中标出错误类型、字段位置和说明；路由函数不会收到不符合模型要求的对象。要注意，这只是输入校验，像“该商品是否已存在”仍然是业务逻辑，需要程序主动检查。

### 4.2 Pydantic 类型转换与严格模式

Pydantic 默认会对部分输入尝试类型转换，例如将可转换的字符串 `"10"` 解析为整数 `10`。如果需要严格拒绝类型不符的输入，可以使用严格模式：

```python
from pydantic import BaseModel, Field


class StrictProduct(BaseModel):
    # strict=True 不接受把字符串 "10" 自动转换成整数。
    stock: int = Field(strict=True, ge=0)
```

选择宽松或严格校验，应根据接口的数据来源和业务要求决定。

### 4.3 嵌套模型

实际数据通常不是一层字段。比如一张订单包含客户信息，还包含多件商品；每件商品又有商品编号和购买数量。若把所有字段都挤在同一个模型里，结构不够清晰，也不利于复用。

Pydantic 允许一个模型的字段使用另一个模型作为类型，也允许使用模型列表。模型定义表达了数据的层级关系：

```python
from pydantic import BaseModel, Field


class Customer(BaseModel):
    name: str = Field(min_length=1)
    email: str


class OrderItem(BaseModel):
    product_id: int = Field(gt=0)
    quantity: int = Field(gt=0)


class OrderCreate(BaseModel):
    customer: Customer
    items: list[OrderItem] = Field(min_length=1)


@app.post("/orders")
def create_order(order: OrderCreate):
    # customer 和 items 中的每个元素都已按各自模型递归校验。
    return {"customer": order.customer, "items": order.items}
```

对应的 JSON 请求体：

```json
{
  "customer": {
    "name": "小明",
    "email": "xiaoming@example.com"
  },
  "items": [
    {"product_id": 1, "quantity": 2},
    {"product_id": 3, "quantity": 1}
  ]
}
```

看一下模型和请求体之间的对应关系：`OrderCreate.customer` 对应 JSON 中的 `customer` 对象；`OrderCreate.items` 对应 JSON 中的 `items` 数组；数组中的每一项都要符合 `OrderItem`。

FastAPI 和 Pydantic 会沿着这层结构逐级处理。若第二件商品的 `quantity` 写成 `0`，错误位置会指向 `items` 中相应元素的 `quantity`，而不是只笼统地告诉我们“整个订单不合法”。这对于前端定位和修改输入很有帮助。

这里 `items` 使用 `Field(min_length=1)`，表示列表至少包含一个元素。它与字符串上的 `min_length` 含义类似，但检查的是列表长度；每个列表项的字段规则则由 `OrderItem` 检查。

### 4.4 自定义字段校验

当内置约束无法描述业务规则时，可以编写字段校验器：

```python
from pydantic import BaseModel, field_validator


class UserCreate(BaseModel):
    username: str

    @field_validator("username")
    @classmethod
    def validate_username(cls, value: str) -> str:
        # 先标准化输入，再检查长度，避免首尾空格绕过规则。
        value = value.strip()
        if len(value) < 3:
            raise ValueError("用户名至少需要 3 个字符")
        return value
```

校验器抛出 `ValueError` 时，Pydantic 会将其整理为字段校验错误。

### 4.5 模型转字典

Pydantic v2 使用 `model_dump()` 将模型转换为 Python 字典：

```python
@app.post("/products/as-dict")
def product_to_dict(product: ProductCreate):
    # 数据库写入或需要普通字典时，可以显式转换模型。
    return product.model_dump()
```

### 4.6 用请求模型和响应模型约定接口

正常前后端交互时，双方需要知道接口具体接收什么、会返回什么。请求模型描述客户端要提交的数据，响应模型描述服务端对外返回的数据。两者有时完全不同，例如创建用户时请求要带密码，但响应不应该把密码返回。

先定义请求和响应模型：

```python
from pydantic import BaseModel, Field


class UserCreateRequest(BaseModel):
    identifier: str = Field(min_length=1, description="用户名")
    password: str = Field(min_length=8, description="密码")


class UserCreateResponse(BaseModel):
    username: str = Field(description="创建成功的用户名")
```

然后在接口中分别指定输入模型和响应模型：

```python
@app.post("/users", response_model=UserCreateResponse)
def create_user(user: UserCreateRequest):
    # 请求中的密码可用于业务处理，但响应模型只公开用户名。
    return {"username": user.identifier, "password": user.password}
```

虽然函数临时返回的字典中包含 `password`，`response_model` 会按 `UserCreateResponse` 过滤输出字段，因此客户端只会看到 `username`。这是一个重要的边界：请求模型约束“客户端能传什么”，响应模型约束“服务端会公开什么”。敏感字段不要放入响应模型。

用这种方式，框架可以帮助解析 JSON、校验输入、整理输出，并把请求和响应结构展示在接口文档里。业务规则仍然需要我们自己实现。

---

## 五、依赖注入

### 5.1 依赖注入解决什么问题？

接下来从数据校验转向接口之间的代码复用。比如用户列表和商品列表都需要分页参数 `skip`、`limit`。如果每个接口重复声明这两个参数，规则改动时就容易漏改某一处。

我们可以把这部分逻辑提取成一个普通函数，再声明接口依赖它。所谓“注入”，就是路由函数不自己负责创建依赖结果，而是声明需要这个结果，由 FastAPI 在调用路由前准备好并传入。看下面的 `pagination`：

```python
from typing import Annotated

from fastapi import Depends, Query


def pagination(
    skip: Annotated[int, Query(ge=0)] = 0,
    limit: Annotated[int, Query(ge=1, le=100)] = 10,
):
    return {"skip": skip, "limit": limit}


@app.get("/users")
def get_users(page: Annotated[dict, Depends(pagination)]):
    # Depends 接收依赖函数本身，由 FastAPI 负责调用。
    return {"resource": "users", "pagination": page}


@app.get("/products")
def get_products(page: Annotated[dict, Depends(pagination)]):
    return {"resource": "products", "pagination": page}
```

请求 `/users?skip=10&limit=5` 时，执行顺序是：

1. FastAPI 发现 `get_users` 的 `page` 参数声明了 `Depends(pagination)`。
2. FastAPI 先调用 `pagination`，并从查询字符串中读取 `skip` 和 `limit`。
3. 参数通过 `Query` 的规则后，`pagination` 返回字典 `{"skip": 10, "limit": 5}`。
4. FastAPI 把这个字典放到 `page` 参数里，再调用 `get_users`。

注意 `Depends(pagination)` 中没有括号，因为这里传递的是函数本身，让 FastAPI 知道要调用谁。若写成 `pagination()`，函数会在应用注册时由 Python 直接执行，失去 FastAPI 按请求解析参数并管理依赖的机会。

当 `/users` 和 `/products` 使用同一个依赖时，两边会共享分页参数定义和范围限制。以后要把 `limit` 上限从 100 改成 50，只需要修改依赖函数一处。

### 5.2 用 yield 管理资源

依赖不一定只返回一组参数。比如数据库会话需要在接口处理完后关闭，就可以让依赖函数用 `yield` 提供资源，并在 `finally` 中清理：

```python
def get_resource():
    resource = open("data.txt", encoding="utf-8")
    try:
        # yield 前提供资源，依赖使用结束后继续执行 finally 清理资源。
        yield resource
    finally:
        resource.close()
```

理解 `yield` 可以把这个函数想成两个阶段：`yield` 之前创建资源，`yield` 后面的部分负责清理资源。依赖使用期间，`resource` 会传给依赖它的接口；处理结束后执行 `finally`，文件就会关闭。这样即使处理中发生异常，也能执行清理逻辑。

数据库依赖通常也是类似思路：创建会话、交给路由或其他依赖使用、请求处理结束后关闭会话。依赖的另一个好处是资源关系写在接口声明中，读代码时能看出这个接口需要什么。

---

## 六、中间件

### 6.1 中间件是什么？

依赖是由接口显式声明的，只有使用它的接口才会得到对应依赖。现在换一个需求：我们希望每次请求都记录处理耗时，不想在每个路由函数里复制计时代码。这种覆盖整个应用请求流程的任务，适合放到中间件里。

中间件可以在请求到达路由函数之前执行逻辑，也可以在路由产生响应之后、响应发给客户端之前再执行逻辑。可以把它理解为请求和响应经过的一层公共处理。

```python
import time

from fastapi import FastAPI, Request

app = FastAPI()


@app.middleware("http")
async def add_process_time(request: Request, call_next):
    start_time = time.perf_counter()

    # call_next 将请求交给后续中间件和路由处理。
    response = await call_next(request)

    # 响应返回前可以统一添加响应头或记录处理信息。
    response.headers["X-Process-Time"] = str(time.perf_counter() - start_time)
    return response
```

`@app.middleware("http")` 将下面的函数注册为 HTTP 中间件。`request` 是当前请求，`call_next` 则表示继续交给后续处理。这个中间件在 `call_next` 前后分别做了什么？

- 调用前记下开始时间，因此路由和后续处理所花的时间会被计算在内。
- `await call_next(request)` 将请求继续向下传递。匹配的路由执行完后，这里拿到它生成的响应。
- 拿到响应后，把经过的秒数写入响应头 `X-Process-Time`，再返回响应。

中间件必须返回一个响应，否则客户端就收不到正常的 HTTP 响应。这个例子测量的是 `call_next` 返回前的处理耗时，不一定等于客户端接收完整响应的总时长。

### 6.2 依赖注入和中间件怎么选？

可以用一个问题来区分：这段逻辑是“某些接口需要的一项输入或资源”，还是“每个请求都要经过的公共处理”？

| 对比项 | 依赖注入 | 中间件 |
| --- | --- | --- |
| 常见作用范围 | 由接口或路由显式使用 | 应用中的 HTTP 请求 |
| 主要用途 | 提供参数、资源、身份信息 | 请求和响应的公共处理 |
| 典型示例 | 分页、数据库会话、权限检查 | 日志、耗时统计、响应头 |
| 向路由函数传递结果 | 通过依赖参数传入 | 不通过 `Depends` 传参 |

- 例如分页参数、数据库会话、当前登录用户，需要传给特定接口或路由处理时，通常用依赖注入。函数的参数列表也能清楚说明它依赖什么。
- 例如统一计时、日志、修改响应头，需要覆盖应用中的请求流程时，通常用中间件。

中间件能看到每个请求，但它不是把结果作为某个路由参数传入的工具；依赖则可以为指定接口提供类型明确的值，也能组合成依赖链。两者处理位置不同，遇到身份验证等需求时，还要根据是否需要提前拦截整个请求、是否要把用户信息传给接口来选择。

---

## 七、自动生成 API 文档

每个接口都可以在 `/docs` 页面里查看和调试。接口声明中的 `tags` 可以把相关接口分到一组，`summary` 用一句话说明接口用途，`description` 可以补充调用细节；Pydantic 字段上的 `description` 和校验规则也会显示出来。写代码时把这些信息补全，使用文档的人就不用猜参数含义。

启动服务后，可以访问下面几个地址：

- `http://127.0.0.1:8000/docs`：Swagger UI，可查看并试用接口。
- `http://127.0.0.1:8000/redoc`：ReDoc，可阅读接口说明。
- `http://127.0.0.1:8000/openapi.json`：OpenAPI JSON 描述。

可以在应用和接口上补充文档信息：

```python
app = FastAPI(
    title="商品管理 API",
    description="FastAPI 入门示例",
    version="1.0.0",
)


@app.post(
    "/products",
    tags=["商品管理"],
    summary="创建商品",
    description="接收经过校验的商品信息并返回创建结果。",
    status_code=201,
)
def create_product(product: ProductCreate):
    return {"id": 1, **product.model_dump()}
```

访问 `/docs` 找到 `POST /products`，点击 **Try it out**，把商品 JSON 填进请求体，再点击 **Execute**。页面会显示实际发送的请求、响应状态码和返回内容。这个页面不是静态截图，而是在调用正在运行的服务，所以创建、修改、删除接口会真实执行。

这就是常说的“接口即文档”：接口路径、参数类型、Pydantic 模型和说明写在代码里，框架据此生成文档。它不能替代清晰的接口设计，但能减少手工维护文档时漏改、写错的情况。除了 `/docs`，还可以用 Postman、Apifox 等工具发送请求；这些工具也可以导入 OpenAPI 描述。

---

## 八、补充基础：HTTP 请求与响应

### 8.1 URL 的组成

观察下面这个地址：

```text
http://127.0.0.1:8000/products/12?keyword=python&limit=10
```

| 部分 | 内容 | 作用 |
| --- | --- | --- |
| 协议 | `http` | 约定客户端和服务器如何交换数据；线上一般使用加密的 `https` |
| 主机 | `127.0.0.1` | 指向当前计算机，即本机回环地址 |
| 端口 | `8000` | 区分同一台机器上监听的不同服务 |
| 路径 | `/products/12` | 指定要访问的资源或接口 |
| 查询字符串 | `keyword=python&limit=10` | 提供筛选、分页等附加参数 |

`127.0.0.1` 指的是**发起请求的那台机器自己**。手机里的 `127.0.0.1` 是手机，不是开发电脑；要让其他设备访问，需要另外配置服务监听地址、网络和防火墙，不能简单地复制本机地址。

### 8.2 请求由哪些部分构成？

一次典型的创建商品请求可以概念性地表示为：

```http
POST /products HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json
Accept: application/json

{"name":"Python入门","price":39.9,"stock":10}
```

- **请求行**中的 `POST` 是方法，`/products` 是目标路径。
- **请求头**传递附加信息：`Content-Type` 说明发送的请求体格式，`Accept` 表示客户端希望接收的格式。
- **空行之后是请求体**：这里使用 JSON 对象。JSON 字符串和键必须使用双引号，不能照搬 Python 字典中的单引号、`None`、`True`；JSON 分别使用 `null`、`true`。

响应同样有状态码、响应头和响应体。例如成功创建资源可以返回 `201` 和包含商品编号的 JSON；校验失败时通常收到 `422` 和错误详情。浏览器地址栏通常只方便发送 GET 请求，提交 JSON 可以使用 `/docs` 或 HTTP 客户端。

### 8.3 常见状态码与排查方向

| 状态码 | 常见含义 | 课堂排查方向 |
| --- | --- | --- |
| `200` | 请求成功 | 检查返回的数据是否符合预期 |
| `201` | 创建成功 | 通常用于成功创建资源 |
| `204` | 请求成功且没有响应体 | 不应再返回 JSON 内容 |
| `400` | 请求不符合服务端处理要求 | 阅读接口返回的业务错误信息 |
| `401` | 缺少有效身份凭证 | 检查认证信息是否提供、是否有效 |
| `403` | 服务端拒绝访问 | 检查当前身份是否有权限 |
| `404` | 路由或目标资源不存在 | 区分 URL 写错与业务数据不存在 |
| `405` | 路径存在但方法不被允许 | 例如对只支持 GET 的路径发送 POST |
| `422` | 请求数据不符合声明的格式或约束 | 查看 `detail` 中的错误位置和规则 |
| `500` | 服务端内部错误 | 查看服务端日志，不把堆栈直接暴露给用户 |

这些是常见语义，不代表框架会自动替你判断所有业务错误。例如商品编号是合法整数但数据库中不存在，仍需要业务代码主动返回 `404`。

### 8.4 用 Python 客户端发送请求

将第四节 4.1 的商品接口示例保存为 `main.py` 并启动服务，在另一个终端运行下面的独立脚本。标准安装 `fastapi[standard]` 通常包含 `httpx`；如缺少，可执行 `python -m pip install httpx`。

```python
import httpx

base_url = "http://127.0.0.1:8000"

with httpx.Client(base_url=base_url, timeout=5.0) as client:
    response = client.post(
        "/products",
        json={"name": "接口测试", "price": 29.9, "stock": 3},
    )
    print("状态码:", response.status_code)
    print("响应:", response.json())
    response.raise_for_status()

```

`json=` 会将字典编码为 JSON 并设置相应请求头；查询参数可以用 `params=` 构造。`timeout` 防止请求无限等待，`raise_for_status()` 则在收到错误状态码时抛出异常。这里的客户端运行在独立脚本中，不要把同步网络请求直接放进异步路由。

## 九、参数与数据校验进阶

### 9.1 必填、可空、默认值的区别

三个概念要分开理解：**必填**是客户端能否省略字段；**可空**是传入 `null` 是否合法；**默认值**是在省略时使用什么值。下面是 Pydantic v2 的模型字段示例：

```python
from pydantic import BaseModel


class Example(BaseModel):
    a: str                 # 必填，不允许 null
    b: str | None          # 必填，允许 null
    c: str | None = None   # 可省略，允许 null，默认 None
    d: str = "默认值"      # 可省略，不允许 null
```

例如 `{"a":"A","b":null}` 合法，`c` 和 `d` 使用默认值；`{"a":"A"}` 缺少必填的 `b`，校验失败。不要把 `str | None` 误认为自动拥有默认值。查询参数也应区分类型是否允许 `None` 与是否设置默认值；URL 查询字符串中的字面文本 `null` 也不是 JSON 的 `null`。

### 9.2 读取 422 错误

对第四节 4.1 的 `POST /products` 发送：

```json
{"name":"","price":-1,"stock":2}
```

响应状态码为 `422`，`detail` 通常是一个错误列表。示意结构如下，具体的 `type`、说明文字和额外字段可能随版本变化：

```json
{
  "detail": [
    {"type": "string_too_short", "loc": ["body", "name"], "msg": "...", "input": ""},
    {"type": "greater_than", "loc": ["body", "price"], "msg": "...", "input": -1}
  ]
}
```

`loc` 说明出错位置，`body` 表示请求体；查询参数错误可能从 `query` 开始，路径参数错误可能从 `path` 开始。嵌套订单中 `['body', 'items', 1, 'quantity']` 表示请求体中第二个商品项的数量有问题，列表下标从 0 开始。检查错误时先看位置，再看输入值和限制规则；错误响应可能包含原始输入，生产环境记录日志时应避免泄露密码等敏感数据。

### 9.3 更多字段类型与约束

```python
from decimal import Decimal
from typing import Literal

from pydantic import BaseModel, Field


class ProductDetails(BaseModel):
    name: str = Field(min_length=1, max_length=50)
    price: Decimal = Field(gt=0, max_digits=10, decimal_places=2)
    category: Literal["book", "course", "other"]
    tags: list[str] = Field(default_factory=list, max_length=5)
```

`Literal` 将取值限制在列出的选项中；`default_factory=list` 为每个模型实例创建默认列表；`Decimal` 适合需要十进制精确表示的金额，`max_digits` 和 `decimal_places` 进一步限制位数。真实支付系统仍需明确货币单位、舍入规则和数据库精度；前面示例中的 `float` 仅用于简化演示。

字段名 `email: str` 只检查字符串类型，不会验证邮箱格式；若需要格式校验，可使用 Pydantic 的 `EmailStr` 并安装其所需的 `email-validator`。即使格式合法，也不代表邮箱真实存在或属于当前用户。

### 9.4 PATCH 与部分更新

`PUT` 通常表达整体替换，`PATCH` 通常表达局部修改。局部修改要区分“字段没有提交”和“字段明确提交为 null”：

```python
from pydantic import BaseModel, Field


class ProductPatch(BaseModel):
    name: str | None = Field(default=None, min_length=1)
    description: str | None = Field(default=None, max_length=200)


@app.patch("/products/{product_id}")
def patch_product(product_id: int, patch: ProductPatch):
    changes = patch.model_dump(exclude_unset=True)
    return {"product_id": product_id, "changes": changes}
```

在已有 `app` 中运行时，`{}` 得到空的 `changes`；`{"description": null}` 会保留 `description: null`，可由业务代码解释为清空描述。这个模型也允许 `name` 明确为 `null`；如果业务不允许清空名称，必须增加业务检查或自定义校验。实际更新前还需要查询资源、判断权限并保存数据；示例只展示如何识别客户端提交的字段。

### 9.5 请求头与 Cookie

```python
from typing import Annotated
from fastapi import Cookie, Header


@app.get("/client-info")
def client_info(
    user_agent: Annotated[str | None, Header()] = None,
    session_id: Annotated[str | None, Cookie()] = None,
):
    return {"user_agent": user_agent, "has_session": session_id is not None}
```

`Header` 默认将参数名中的下划线转换为连字符，因此 `user_agent` 对应 `User-Agent`；`Cookie` 从请求的 Cookie 中读取 `session_id`。示例只演示读取，不代表完成了身份认证：客户端传入的值都不能直接视为可信身份，也不要在响应或日志中返回会话令牌。

## 十、同步、异步与并发

### 10.1 什么时候使用 async？

接口可能需要等待数据库、外部 API 或文件操作。异步函数在等待支持异步的操作时，可以通过 `await` 让出执行机会，让事件循环处理其他任务；这主要有助于处理等待时间较长的 I/O，不会自动加速复杂计算。

```python
import asyncio
from fastapi import FastAPI

app = FastAPI()


@app.get("/async-demo")
async def async_demo():
    await asyncio.sleep(1)  # 模拟可异步等待的 I/O
    return {"message": "完成"}
```

这个等待只是教学模拟。实际使用异步数据库或 HTTP 客户端时，需要使用对应库提供的异步方法并 `await`。选择时可以参考：

| 场景 | 常见选择 | 原因 |
| --- | --- | --- |
| 库提供异步接口 | `async def` 加 `await` | 等待 I/O 时可以让出事件循环 |
| 使用同步阻塞数据库或 HTTP 库 | `def` 路由 | FastAPI 将同步路由放在线程池中执行 |
| 主要是大量 CPU 计算 | 单独设计进程或任务系统 | 异步等待和线程池不等于 CPU 计算并行加速 |

不要在 `async def` 路由里直接使用 `time.sleep()`、同步 `requests.get()` 等阻塞操作，否则会阻塞执行该协程的事件循环。FastAPI 管理的普通 `def` 路由和同步依赖会在线程池中运行，但你在异步函数里**自行直接调用**的普通函数不会因此自动进入线程池。对于必须在异步代码中调用的阻塞函数，可考虑 `starlette.concurrency.run_in_threadpool`；线程池容量有限，仍需设置超时并控制并发。

### 10.2 异步不是并发安全保证

例如，用内存字典存储商品并通过 `max(products) + 1` 分配编号时，多个请求可能同时读取相同的最大编号并尝试写入；多进程之间也不共享这个字典。把路由改成 `async def` 不会自动解决这些问题。实际系统应通过数据库的主键、事务和适当的并发控制保证数据一致性。

## 十一、依赖、中间件与异常处理补充

### 11.1 依赖可以继续依赖其他依赖

下面只模拟读取当前用户，**不是完整认证实现**：

```python
from typing import Annotated
from fastapi import Depends, Header, HTTPException


def get_token(x_token: Annotated[str | None, Header()] = None) -> str:
    if not x_token:
        raise HTTPException(status_code=401, detail="缺少令牌")
    return x_token


def get_current_user(token: Annotated[str, Depends(get_token)]) -> dict:
    # 演示依赖链；真实系统必须验证签名、有效期和用户状态。
    if token != "demo-token":
        raise HTTPException(status_code=401, detail="令牌无效")
    return {"username": "xiaoming"}


@app.get("/profile")
def profile(user: Annotated[dict, Depends(get_current_user)]):
    return user
```

请求依次经过 `get_token`、`get_current_user`，最后进入 `profile`。任一依赖抛出异常时，后续路由函数不会执行。同一请求中重复使用同一依赖时，FastAPI 默认会复用该请求内的依赖结果；需要每次重新执行时可查阅 `Depends(..., use_cache=False)`。真实认证还需要安全传输、可靠的凭证管理和授权检查，不能使用示例中的硬编码令牌。

`yield` 依赖适合有明确创建和清理过程的资源；清理时机还会受到 FastAPI 版本、依赖作用域和响应类型影响，尤其是流式响应。设计流式接口时应核对所用版本的文档，不要假定所有资源都在客户端收完响应之后才关闭。

### 11.2 中间件顺序与跨域

多个中间件像一层层包裹应用：请求由外向内，响应由内向外。FastAPI 中后添加的中间件通常位于外层。实际项目还要考虑异常处理和流式响应，不应把简单示意图当成所有内部执行细节。

前端页面的协议、域名或端口与 API 不同时，浏览器可能执行跨源资源共享（CORS）检查。开发时可以明确允许前端来源：

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PATCH", "DELETE"],
    allow_headers=["Content-Type", "Authorization"],
)
```

这里的来源必须与浏览器页面的来源匹配；`localhost` 和 `127.0.0.1` 是不同来源。需要携带凭证时，应显式列出可信来源、方法和请求头。CORS 是浏览器对跨源访问的限制，**不是身份认证或授权**，不能阻止非浏览器客户端访问接口。

### 11.3 区分输入错误和业务错误

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()
products = {1: {"id": 1, "name": "Python入门"}}


@app.get("/products/{product_id}")
def get_product(product_id: int):
    product = products.get(product_id)
    if product is None:
        raise HTTPException(status_code=404, detail="商品不存在")
    return product
```

请求 `/products/abc` 时，`abc` 无法解析为整数，通常由框架返回 `422`；请求 `/products/999` 时，编号格式正确但数据不存在，业务代码返回 `404`。`raise` 会中断当前处理，不能用 `return HTTPException(...)` 代替。数据库故障等意外异常应记录在服务端并排查，不应一律伪装成 `404`。

## 十二、接口自动化测试

### 12.1 测试环境和文件

将第四节 4.1 的商品接口示例保存为 `main.py`，在同一目录创建 `test_main.py`。安装测试依赖：

```bash
python -m pip install pytest httpx
```

```python
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)


def test_create_product():
    response = client.post(
        "/products", json={"name": "测试商品", "price": 20, "stock": 2}
    )
    assert response.status_code == 200
    data = response.json()
    assert data["product"]["name"] == "测试商品"
    assert data["product"]["stock"] == 2


def test_invalid_price():
    response = client.post("/products", json={"name": "测试商品", "price": -1})
    assert response.status_code == 422
    assert any(error["loc"] == ["body", "price"] for error in response.json()["detail"])


def test_missing_name():
    response = client.post("/products", json={"price": 20})
    assert response.status_code == 422
    assert any(error["loc"] == ["body", "name"] for error in response.json()["detail"])
```

在该目录运行 `python -m pytest -q`。`TestClient` 直接调用应用，不需要另起 Uvicorn；测试覆盖正常输入、非法价格和缺少必填字段。真实项目应使用隔离的测试数据库或 fixture 重置状态，避免测试顺序影响结果，也不要连接生产数据库运行测试。

### 12.2 自查与延伸练习

1. 使用上一节的异常处理示例请求 `/products/abc` 和 `/products/999`，比较状态码和错误来源。
2. 为第四节的 `POST /products` 增加 `stock=-1` 的测试，确认错误位置。
3. 自行实现商品删除接口，分别测试删除成功和重复删除；若使用 `204`，不要返回响应体。
4. 为 `PATCH` 编写测试，分别验证未提交 `description` 与提交 `null` 的行为。
5. 将同步阻塞调用和异步等待各写成一个最小示例，解释它们对事件循环的影响，不以单次耗时证明吞吐量。
6. 在 `/docs` 对照模型字段和请求示例，说明自动生成的文档无法替代哪些业务说明。

完成练习后，应能从一个具体请求出发，说清参数来源、校验规则、依赖执行、业务判断、响应状态码及测试方法。

---

## 十三、总结与练习

### 本节总结

- 先从请求处理流程理解 FastAPI：路由、参数解析、校验、业务处理和响应。
- 路径参数来自 URL 路径，查询参数位于 `?` 后，请求体常使用 JSON。
- Pydantic 模型可以定义字段、嵌套结构和校验规则。
- 依赖注入复用参数、资源和逻辑；中间件处理应用范围的请求与响应流程。
- FastAPI 根据接口声明自动生成交互式 API 文档。
- 根据 I/O 特点选择同步或异步，并通过自动化测试验证接口行为。

### 动手练习

1. 实现 `DELETE /products/{product_id}`，删除指定商品；商品不存在时返回 `404`。
2. 给第四节的商品模型增加可选字段 `description`，并限制最大长度为 `200`。
3. 实现商品列表接口，增加查询参数 `keyword`，只返回名称中包含关键词的商品。
4. 定义一个包含多个商品项的订单 Pydantic 模型，并限制订单至少包含一个商品项。
5. 在 `/docs` 中分别测试合法请求、缺少必填字段和价格小于等于 `0` 的请求。
6. 思考：数据库会话适合通过依赖注入还是中间件提供？结合使用范围和清理时机说明理由。
