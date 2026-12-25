# FASTAPI

Concepts and interview questions for freshers and experienced developers.

> **Version note (December 2026):** This guide targets FastAPI 0.168, Pydantic v2 and Python 3.11+. FastAPI is still on 0.x versions and changes often, so check the [release notes](https://fastapi.tiangolo.com/release-notes/) before your interview.

---

## Contents

**Freshers (start here)**

1. [Python Foundations](#1-python-foundations)
2. [Web and API Basics](#2-web-and-api-basics)
3. [FastAPI Basics](#3-fastapi-basics)
4. [Parameters and Request Data](#4-parameters-and-request-data)
5. [Pydantic](#5-pydantic)
6. [Responses and Errors](#6-responses-and-errors)

**Core (everyone)**

7. [Dependency Injection](#7-dependency-injection)
8. [Async and Concurrency](#8-async-and-concurrency)
9. [Database](#9-database)
10. [Security](#10-security)
11. [Middleware, Lifespan and Background Work](#11-middleware-lifespan-and-background-work)
12. [Files, Forms, Templates and Real Time](#12-files-forms-templates-and-real-time)

**Experienced**

13. [Project Structure and Testing](#13-project-structure-and-testing)
14. [Deployment and Production](#14-deployment-and-production)
15. [Internals and System Design](#15-internals-and-system-design)
16. [Scenario Based Questions](#16-scenario-based-questions)

**Revision**

17. [Coding Tasks and Practice Project](#17-coding-tasks-and-practice-project)
18. [Outdated Answers to Avoid](#18-outdated-answers-to-avoid)
19. [Quick Revision Sheet](#19-quick-revision-sheet)

---

## 1. Python Foundations

FastAPI is built on normal Python features. If these are clear, FastAPI becomes easy.

### What are type hints

Type hints tell which type a variable, parameter or return value should be.

```python
def add(a: int, b: int) -> int:
    return a + b
```

Python itself **does not enforce** type hints. `add("x", "y")` still runs. FastAPI and Pydantic **read** these hints and use them to validate data, convert data and generate documentation.

| Hint | Meaning |
| --- | --- |
| `int`, `str`, `float`, `bool` | Basic types |
| `list[str]` | List of strings |
| `dict[str, int]` | String keys, integer values |
| `str \| None` | String or None |
| `Literal["asc", "desc"]` | Only these values |
| `Annotated[int, extra]` | A type plus extra information |

### What is Annotated

`Annotated` attaches extra information to a type. The type stays the same, and FastAPI reads the extra part.

```python
from typing import Annotated
from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/search")
def search(q: Annotated[str, Query(min_length=3)]):
    return {"q": q}
```

Here `str` is the type and `Query(min_length=3)` is the rule. This is the style recommended by FastAPI. The older style `q: str = Query(..., min_length=3)` still works and you will see it in many tutorials.

### What is a decorator

A decorator is a function that wraps or registers another function.

```python
@app.get("/hello")
def hello():
    return {"msg": "hi"}
```

`@app.get("/hello")` tells FastAPI: "when a GET request comes on `/hello`, call this function".

### What is a generator and why is yield important

A function with `yield` pauses, gives a value, and continues later. FastAPI uses this for **setup and cleanup**.

```python
def get_resource():
    print("open")       # setup
    try:
        yield "resource"
    finally:
        print("close")  # cleanup
```

### What are async and await

- `async def` creates a **coroutine**, a function that can pause.
- `await` pauses it until a slow task finishes. Meanwhile other work can run.

```python
import asyncio

async def fetch():
    await asyncio.sleep(1)
    return "data"

async def main():
    # Both run together: total about 1 second, not 2
    a, b = await asyncio.gather(fetch(), fetch())

asyncio.run(main())
```

Real life example: a waiter takes one order, gives it to the kitchen, and serves other tables instead of standing and waiting. One waiter is the **event loop**.

---

## 2. Web and API Basics

### What is an API

An API (Application Programming Interface) is a contract that lets two programs talk. In web development, a client (browser, mobile app, another server) sends an HTTP request and the server returns a response, usually in JSON.

### What is REST and what are its constraints

REST is a style for designing APIs around **resources** (users, orders) using HTTP.

- **Client-server:** UI and data are separated.
- **Stateless:** every request carries everything needed to process it.
- **Cacheable:** responses say whether they can be cached.
- **Uniform interface:** consistent URLs and methods.
- **Layered system:** proxies and load balancers can sit in between.
- **Code on demand (optional):** server can send executable code.

Good URL: `GET /users/5/orders`. Bad URL: `GET /getUserOrders?id=5`.

### What are the HTTP methods

| Method | Use | Safe | Idempotent |
| --- | --- | --- | --- |
| GET | Read data | Yes | Yes |
| POST | Create data | No | No |
| PUT | Replace a full resource | No | Yes |
| PATCH | Update part of a resource | No | Not guaranteed |
| DELETE | Remove a resource | No | Yes |

**Safe** means it does not change data. **Idempotent** means doing it many times has the same effect as doing it once.

### What are the important status codes

| Code | Meaning | When |
| --- | --- | --- |
| 200 | OK | Successful read or update |
| 201 | Created | New resource created |
| 202 | Accepted | Work queued, not finished |
| 204 | No Content | Success with empty body |
| 400 | Bad Request | Client sent a wrong request |
| 401 | Unauthorized | Not logged in or invalid token |
| 403 | Forbidden | Logged in but not allowed |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Duplicate email, state conflict |
| 422 | Unprocessable | Validation failed (FastAPI default) |
| 429 | Too Many Requests | Rate limit crossed |
| 500 | Server Error | Bug in the server |
| 503 | Service Unavailable | Dependency down or overloaded |

### What is the difference between WSGI and ASGI

Both are standards for how a server talks to a Python web app.

| WSGI | ASGI |
| --- | --- |
| Synchronous | Asynchronous (also runs sync code) |
| A worker thread stays busy until the response is done | One worker can handle many waiting requests |
| No native WebSockets | Supports WebSockets and long connections |
| Flask, traditional Django | FastAPI, Starlette, Django ASGI |
| Servers: Gunicorn, uWSGI | Servers: Uvicorn, Hypercorn, Daphne |

**Interview tip:** Do not say "WSGI handles only one request at a time". A WSGI server can use many threads and processes. The limit is that each request occupies one of them while waiting.

---

## 3. FastAPI Basics

### What is FastAPI

FastAPI is a modern Python web framework for building APIs using type hints. It was created by Sebastián Ramírez. It is built on two libraries:

- **Starlette:** the web part (routing, middleware, requests, responses, WebSockets).
- **Pydantic:** the data part (validation and serialization).

**One line answer:** FastAPI turns Python type hints into request validation, response serialization and API documentation, on top of an async ASGI foundation.

### What are the main features of FastAPI

- Automatic request validation with clear errors.
- Automatic interactive documentation (OpenAPI, Swagger UI, ReDoc).
- Support for both `def` and `async def`.
- Built-in dependency injection system.
- Security helpers (OAuth2, API keys, HTTP auth).
- Editor auto-completion because of type hints.
- WebSockets, streaming and Server-Sent Events.

### Why is FastAPI called fast

Two meanings:

1. **Runtime speed:** async ASGI handles many I/O-bound requests together, and Pydantic v2 does validation in Rust.
2. **Development speed:** less boilerplate and fewer bugs.

FastAPI does not make a slow database query fast, and it does not speed up CPU-heavy code.

### What is the difference between FastAPI, Flask and Django

| Point | FastAPI | Flask | Django |
| --- | --- | --- | --- |
| Type | API framework | Micro framework | Full stack framework |
| Interface | ASGI | WSGI | WSGI or ASGI |
| Validation | Built in | Extension | Forms (DRF for APIs) |
| API docs | Built in | Extension | Third party |
| ORM and admin | Not included | Not included | Included |
| Best for | APIs, microservices, ML serving | Small apps, full control | Large web apps with admin |

**Good answer:** "No framework is best for everything. I choose FastAPI for typed, I/O-heavy APIs, and Django when I need admin, auth and ORM from day one."

### How do you install and run FastAPI

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install "fastapi[standard]"
```

`main.py`

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "Hello FastAPI"}
```

```bash
fastapi dev main.py     # development, auto reload
fastapi run main.py     # production
```

You can also run Uvicorn directly: `uvicorn main:app --reload`. Here `main` is the file, `app` is the object, and `--reload` restarts on code change (development only).

### What is a path operation

A path operation is the combination of a **path** (`/users`), an **HTTP method** (GET) and the **function** that handles it.

```python
@app.get("/users")          # decorator = path + method
def list_users():           # path operation function
    return ["Akash", "Aman"]
```

You can return a dict, list, Pydantic model and more. FastAPI converts it to JSON.

### Does the order of routes matter

**Yes.** Routes are matched from top to bottom.

```python
@app.get("/users/me")        # fixed path first
def me():
    return {"user": "current"}

@app.get("/users/{user_id}")  # dynamic path after
def get_user(user_id: str):
    return {"user": user_id}
```

If the order is reversed, `/users/me` matches `{user_id}` with the value `"me"`.

### What is automatic API documentation

| URL | Purpose |
| --- | --- |
| `/docs` | Swagger UI, you can try requests |
| `/redoc` | ReDoc, clean reference view |
| `/openapi.json` | The raw OpenAPI schema |

**OpenAPI** is the standard description of your API. **JSON Schema** describes the shape of the data inside it. FastAPI generates both from your code, so frontend teams can even generate client SDKs from it.

```python
app = FastAPI(title="Shop API", version="1.0.0")

@app.get("/items", tags=["Items"], summary="List all items")
def list_items():
    """This docstring becomes the description in docs."""
    return []
```

To turn docs off: `FastAPI(docs_url=None, redoc_url=None, openapi_url=None)`. Hiding docs is **not** security. You still need authentication.

---

## 4. Parameters and Request Data

### How does FastAPI know where a value comes from

This is a very common question.

1. Name is present in the path like `{item_id}` → **path parameter**.
2. Type is simple (`int`, `str`, `bool`) → **query parameter**.
3. Type is a Pydantic model → **request body**.
4. `Query()`, `Path()`, `Body()`, `Header()`, `Cookie()`, `Form()`, `File()` override these rules.

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float

@app.put("/items/{item_id}")
def update(item_id: int, item: Item, notify: bool = False):
    # item_id -> path, item -> body, notify -> query
    return {"id": item_id, "item": item, "notify": notify}
```

### What is the difference between path and query parameters

| Path parameter | Query parameter |
| --- | --- |
| Part of the URL: `/users/5` | After `?`: `/users?page=2` |
| Identifies a resource | Filters, sorts, paginates |
| Always required | Optional if it has a default |

```python
@app.get("/products")
def products(q: str, page: int = 1, tag: str | None = None):
    # q is required, page has a default, tag is optional
    return {"q": q, "page": page, "tag": tag}
```

**Important:** `str | None` alone does not make a parameter optional. The **default value** does.

### How do you add validations to parameters

```python
from typing import Annotated
from fastapi import Path, Query

@app.get("/items/{item_id}")
def read(
    item_id: Annotated[int, Path(ge=1)],
    q: Annotated[str | None, Query(min_length=3, max_length=50)] = None,
    size: Annotated[int, Query(ge=1, le=100)] = 10,
):
    return {"item_id": item_id, "q": q, "size": size}
```

- Numbers: `gt`, `ge`, `lt`, `le`.
- Strings: `min_length`, `max_length`, `pattern`.
- Docs: `title`, `description`, `alias`, `deprecated`.

### How do you accept a list in query parameters

```python
@app.get("/filter")
def filter_items(tag: Annotated[list[str], Query()] = []):
    return {"tags": tag}
```

Request: `/filter?tag=a&tag=b` gives `["a", "b"]`. Without `Query()`, FastAPI would treat a list as a body.

### How do you allow only fixed values

```python
from enum import Enum

class Role(str, Enum):
    admin = "admin"
    user = "user"

@app.get("/roles/{role}")
def get_role(role: Role):
    return {"role": role}
```

Any other value returns 422, and `/docs` shows a dropdown.

### What are query parameter models

When there are many filters, group them in a model.

```python
from typing import Annotated, Literal
from fastapi import Query
from pydantic import BaseModel, Field

class Filters(BaseModel):
    model_config = {"extra": "forbid"}   # reject unknown parameters

    limit: int = Field(10, ge=1, le=100)
    offset: int = Field(0, ge=0)
    order: Literal["asc", "desc"] = "asc"

@app.get("/orders")
def orders(f: Annotated[Filters, Query()]):
    return f
```

The same idea works for headers, cookies and forms.

### How do you send a request body

```python
class Student(BaseModel):
    name: str
    age: int

@app.post("/students")
def create(student: Student):
    return student
```

FastAPI reads the JSON, validates it, converts it to a `Student` object, and gives editor support such as `student.name`.

### What happens with multiple body parameters

```python
@app.post("/orders")
def create(user: User, item: Item):
    ...
```

The expected JSON now uses the parameter names as keys:

```json
{"user": {"name": "A"}, "item": {"name": "Pen", "price": 10}}
```

For one single model with the same wrapping, use `Annotated[Item, Body(embed=True)]`.

### How do you read headers and cookies

```python
from typing import Annotated
from fastapi import Cookie, Header

@app.get("/info")
def info(
    user_agent: Annotated[str | None, Header()] = None,
    session_id: Annotated[str | None, Cookie()] = None,
):
    return {"agent": user_agent, "session": session_id}
```

Header names use hyphens, so FastAPI converts `user_agent` to `User-Agent` automatically.

### How do you access the raw request

```python
from fastapi import Request

@app.post("/webhook")
async def webhook(request: Request):
    raw = await request.body()          # needed to verify signatures
    ip = request.client.host if request.client else None
    return {"size": len(raw), "ip": ip}
```

Use `Request` for special cases only. Values read this way are **not validated** and **not documented**. Prefer Pydantic models.

### What is strict Content-Type checking

Newer FastAPI versions expect a JSON request to have a proper `Content-Type: application/json` header. It helps protect against some cross-site request attacks. Old clients that do not send it can fail after an upgrade. It can be disabled with `strict_content_type=False`, but fixing the client is better.

---

## 5. Pydantic

### What is Pydantic and why does FastAPI use it

Pydantic is a data validation library based on type hints. FastAPI uses it to:

- Validate incoming data.
- Convert data into Python objects.
- Filter and serialize outgoing data.
- Generate JSON Schema for docs.

```python
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str
    active: bool = True

print(User(id="5", name="Akash"))   # id=5 name='Akash' active=True
User(id="abc", name="Akash")        # raises ValidationError
```

Notice `"5"` became `5`. This is **lax mode** (safe conversion). Use `ConfigDict(strict=True)` if you want no conversion.

### What are required, optional and nullable fields

```python
class Profile(BaseModel):
    name: str                  # required
    city: str = "Delhi"        # optional, has default
    bio: str | None            # required, but can be null
    age: int | None = None     # optional and can be null
```

This is a favourite tricky question. In Pydantic v2, `str | None` without a default is still **required**.

### How do you add field constraints

```python
from pydantic import BaseModel, EmailStr, Field

class Register(BaseModel):
    username: str = Field(min_length=3, max_length=20, pattern=r"^\w+$")
    email: EmailStr                      # needs email-validator
    age: int = Field(ge=18, le=100)
    tags: list[str] = Field(default_factory=list, max_length=5)
```

### How do you write custom validators

```python
from pydantic import BaseModel, field_validator, model_validator

class SignUp(BaseModel):
    username: str
    password: str
    confirm: str

    @field_validator("username")
    @classmethod
    def clean_username(cls, v: str) -> str:
        v = v.strip().lower()
        if v == "admin":
            raise ValueError("username not allowed")
        return v

    @model_validator(mode="after")
    def passwords_match(self):
        if self.password != self.confirm:
            raise ValueError("passwords do not match")
        return self
```

| Validator | Use |
| --- | --- |
| `field_validator` | Rule on one field |
| `model_validator` | Rule using many fields |
| `mode="before"` | Runs on raw input |
| `mode="after"` | Runs after type conversion (default) |

### Should a validator query the database

**No.** Keep validators fast and pure. They are synchronous and cannot use your request dependencies. Check things like "email already exists" in a service or dependency, and also add a **unique constraint** in the database, because two requests can pass the check at the same time.

### How do you define nested models

```python
class Image(BaseModel):
    url: str
    name: str

class Product(BaseModel):
    title: str
    images: list[Image] = []
    meta: dict[str, str] = {}
```

Every level is validated, and Swagger UI shows the nested structure.

### What are the important Pydantic v2 methods

```python
user = User(id=1, name="A")

user.model_dump()                      # to dict
user.model_dump_json()                 # to JSON string
User.model_validate({"id": 1, "name": "A"})
User.model_validate_json('{"id":1,"name":"A"}')
user.model_copy(update={"name": "B"})  # copy (update is not validated)
User.model_json_schema()               # JSON Schema
```

### What is from_attributes

ORM objects give data as attributes (`user.name`), not dictionary keys. `from_attributes=True` lets Pydantic read them. It was called `orm_mode` in v1.

```python
from pydantic import BaseModel, ConfigDict

class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    name: str

UserOut.model_validate(user_orm_object)
```

### What are computed fields and serializers

```python
from pydantic import BaseModel, computed_field, field_serializer

class Bill(BaseModel):
    price: float
    qty: int

    @computed_field
    @property
    def total(self) -> float:
        return self.price * self.qty

    @field_serializer("price")
    def round_price(self, v: float) -> float:
        return round(v, 2)
```

Validators control data **coming in**. Serializers control data **going out**.

### What is the difference between a Pydantic model and a dataclass

| Pydantic model | Dataclass |
| --- | --- |
| Validates at runtime | No validation |
| Built-in JSON conversion | Manual |
| Good for API input and output | Good for internal data |

FastAPI can accept standard dataclasses too and validates them using Pydantic.

### What is jsonable_encoder

It converts objects such as models, `datetime`, `UUID` and `Decimal` into JSON-friendly Python values. It returns a dict or list, **not** a JSON string.

```python
from fastapi.encoders import jsonable_encoder

data = jsonable_encoder(user)  # safe to store in a JSON column or cache
```

### What changed from Pydantic v1 to v2

| v1 | v2 |
| --- | --- |
| `@validator` | `@field_validator` |
| `@root_validator` | `@model_validator` |
| `.dict()` | `.model_dump()` |
| `.json()` | `.model_dump_json()` |
| `parse_obj()` | `model_validate()` |
| `class Config` | `model_config` |
| `orm_mode` | `from_attributes` |
| `regex=` | `pattern=` |

v2 has a Rust core (`pydantic-core`) and is much faster. Current FastAPI **no longer supports Pydantic v1**.

---

## 6. Responses and Errors

### What is a response model

It defines the shape of the output. FastAPI **validates, filters and documents** the response.

```python
class UserIn(BaseModel):
    email: str
    password: str

class UserOut(BaseModel):
    email: str

@app.post("/users", response_model=UserOut, status_code=201)
def create(user: UserIn):
    return user      # password is removed from the response
```

You can also use the return type:

```python
@app.get("/users/{user_id}")
def get_user(user_id: int) -> UserOut:
    ...
```

Use `response_model=` when the object you return has a different type from the output schema.

**Security point:** this prevents leaking fields such as `hashed_password`. If you return a `JSONResponse` yourself, this filtering is **skipped**.

### Why do we create separate input and output models

```python
class UserBase(BaseModel):
    email: str
    name: str

class UserCreate(UserBase):
    password: str            # only in input

class UserUpdate(BaseModel):
    email: str | None = None
    name: str | None = None  # all optional for PATCH

class UserPublic(UserBase):
    id: int                  # only in output
```

This stops clients from setting fields like `is_admin` and stops secrets from leaking.

### What is response_model_exclude_unset

| Option | Removes |
| --- | --- |
| `response_model_exclude_unset=True` | Fields never set |
| `response_model_exclude_none=True` | Fields with `None` |
| `response_model_exclude_defaults=True` | Fields equal to their default |

### How do you do a partial update with PATCH

```python
@app.patch("/users/{user_id}", response_model=UserPublic)
def patch_user(user_id: int, data: UserUpdate):
    stored = db_users[user_id]
    changes = data.model_dump(exclude_unset=True)  # only what client sent
    for key, value in changes.items():
        setattr(stored, key, value)
    return stored
```

Without `exclude_unset=True`, missing fields would overwrite data with `None`. Also note that a client can send an explicit `null`, so reject it for fields that must not be empty.

### How do you set status codes

```python
from fastapi import Response, status

@app.post("/items", status_code=status.HTTP_201_CREATED)
def create_item(item: Item):
    return item

@app.put("/items/{item_id}")
def upsert(item_id: int, item: Item, response: Response):
    if item_id not in items:
        response.status_code = status.HTTP_201_CREATED   # dynamic
    items[item_id] = item
    return item

@app.delete("/items/{item_id}", status_code=204)
def delete_item(item_id: int):
    items.pop(item_id, None)
```

### How do you set response headers and cookies

```python
@app.get("/token")
def token(response: Response):
    response.headers["Cache-Control"] = "no-store"
    response.set_cookie("sid", "abc", httponly=True, secure=True, samesite="lax")
    return {"ok": True}
```

### What are the response classes

| Class | Use |
| --- | --- |
| `JSONResponse` | JSON with manual control |
| `HTMLResponse` | HTML page |
| `PlainTextResponse` | Plain text |
| `RedirectResponse` | Redirect to another URL |
| `FileResponse` | Send a file from disk |
| `StreamingResponse` | Send data in chunks |
| `EventSourceResponse` | Server-Sent Events |

`ORJSONResponse` and `UJSONResponse` are **deprecated**. With a response model or return type, FastAPI already serializes JSON quickly through Pydantic.

### What is HTTPException

It is used to return an error response from your code.

```python
from fastapi import HTTPException

@app.get("/items/{item_id}")
def get_item(item_id: int):
    if item_id not in items:
        raise HTTPException(status_code=404, detail="Item not found")
    return items[item_id]
```

Use `raise`, not `return`. It stops execution immediately.

### What happens when validation fails

FastAPI does not call your function. It returns **422** with details.

```json
{
  "detail": [
    {
      "type": "int_parsing",
      "loc": ["path", "item_id"],
      "msg": "Input should be a valid integer, unable to parse string as an integer",
      "input": "abc"
    }
  ]
}
```

`loc` shows where the problem is.

### How do you create custom exception handlers

```python
from fastapi import Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse

class NotEnoughBalance(Exception):
    def __init__(self, balance: float):
        self.balance = balance

@app.exception_handler(NotEnoughBalance)
async def balance_handler(request: Request, exc: NotEnoughBalance):
    return JSONResponse(
        status_code=409,
        content={"code": "LOW_BALANCE", "balance": exc.balance},
    )

@app.exception_handler(RequestValidationError)
async def validation_handler(request: Request, exc: RequestValidationError):
    errors = [{"field": e["loc"], "message": e["msg"]} for e in exc.errors()]
    return JSONResponse(status_code=422, content={"errors": errors})
```

**Good practice:** services raise business exceptions, and handlers convert them to HTTP responses. Never send stack traces to the client.

---

## 7. Dependency Injection

This is the most asked FastAPI topic.

### What is dependency injection

Dependency Injection (DI) means a function **declares what it needs** and someone else **provides it**. In FastAPI you declare it with `Depends()`.

Without DI, every endpoint opens a database connection, checks the token and cleans up. With DI, you write that once.

```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

def pagination(page: int = 1, size: int = 10):
    return {"skip": (page - 1) * size, "limit": size}

PageDep = Annotated[dict, Depends(pagination)]

@app.get("/users")
def users(p: PageDep):
    return p

@app.get("/orders")
def orders(p: PageDep):
    return p
```

Note that `page` and `size` automatically appear as query parameters in the docs.

**Benefits:** reuse, less duplicate code, separation of concerns, easy testing.

### Can a class be a dependency

Yes. Any callable works.

```python
class Pagination:
    def __init__(self, page: int = 1, size: int = 10):
        self.skip = (page - 1) * size
        self.limit = size

@app.get("/items")
def items(p: Annotated[Pagination, Depends()]):
    return {"skip": p.skip, "limit": p.limit}
```

For a configurable dependency, use an object with `__call__`.

```python
class RoleChecker:
    def __init__(self, allowed: set[str]):
        self.allowed = allowed

    def __call__(self, user: Annotated[User, Depends(get_current_user)]):
        if user.role not in self.allowed:
            raise HTTPException(403, "Not allowed")
        return user

admin_only = RoleChecker({"admin"})

@app.delete("/users/{user_id}")
def delete_user(user_id: int, user: Annotated[User, Depends(admin_only)]):
    ...
```

### What are sub-dependencies

A dependency can depend on another dependency. FastAPI solves the whole tree.

```
get_token -> get_current_user -> require_admin -> endpoint
```

```python
def require_admin(user: Annotated[User, Depends(get_current_user)]):
    if user.role != "admin":
        raise HTTPException(403, "Admin only")
    return user
```

### What is dependency caching

Inside **one request**, the same dependency runs only **once** and its result is reused. If `get_current_user` and your endpoint both need `get_db`, they get the same session. To run it again, use `Depends(get_db, use_cache=False)`.

This cache is **not** shared between requests.

### What are dependencies with yield

They handle setup and cleanup.

```python
def get_db():
    db = SessionLocal()
    try:
        yield db            # given to the endpoint
    except Exception:
        db.rollback()
        raise               # always re-raise
    finally:
        db.close()          # cleanup
```

Rules:

- Use `try/finally` so cleanup always happens.
- If you catch an exception, **raise it again**, otherwise the error is hidden.

### When does the code after yield run

| Scope | Cleanup runs |
| --- | --- |
| `Depends(dep)` or `scope="request"` (default) | After the response is sent |
| `scope="function"` | After your function ends, **before** the response is sent |
| `scope="lifespan"` | When the application shuts down |

Use `scope="function"` when you want to release a connection early, or when a failure in cleanup (such as a commit) must change the response.

### What are lifespan dependencies

A newer feature. The dependency is created **once at startup** and shared by all requests.

```python
from typing import Annotated
import httpx2                      # used by current docs; httpx has a similar API
from fastapi import Depends, FastAPI

app = FastAPI()

async def http_client():
    async with httpx2.AsyncClient(timeout=5) as client:
        yield client

Client = Annotated[httpx2.AsyncClient, Depends(http_client, scope="lifespan")]

@app.get("/proxy")
async def proxy(client: Client):
    r = await client.get("https://example.com")
    return {"status": r.status_code}
```

Good for connection pools, HTTP clients and ML models. **Do not** share one database session this way. Share the engine or pool, and create a session per request. Each worker process gets its own copy.

### Where can you apply dependencies

```python
# 1. Endpoint parameter (when you need the value)
@app.get("/me")
def me(user: Annotated[User, Depends(get_current_user)]):
    return user

# 2. Decorator (only the check is needed)
@app.get("/admin", dependencies=[Depends(require_admin)])
def admin_page():
    return {"ok": True}

# 3. Router
router = APIRouter(dependencies=[Depends(require_admin)])

# 4. Whole application
app = FastAPI(dependencies=[Depends(verify_api_key)])
```

### How do you limit how many requests use a dependency

Recent versions support `Depends(dep, max_concurrency=N)`. It is useful to protect a limited resource such as a slow model or a third party API. It works inside one process, so with 4 workers the total can be 4 times N.

### How is FastAPI DI different from Spring or C# DI

| FastAPI | Spring / .NET |
| --- | --- |
| Based on functions and type hints | Based on classes and a container |
| Declared in function signature | Declared in constructors or annotations |
| No registration step | Services are registered in a container |
| Scopes: function, request, lifespan | Scopes: singleton, scoped, transient |

FastAPI `Depends` works for request handling. Your service classes should be plain Python that receive their needs through constructors, so scripts and workers can use them without FastAPI.

---

## 8. Async and Concurrency

This is where most candidates lose marks.

### What is the difference between concurrency and parallelism

- **Concurrency:** handling many tasks by switching between them. One cook managing many dishes.
- **Parallelism:** doing many tasks at the same instant. Many cooks.

`async` gives concurrency. Multiple processes give parallelism.

### What is the event loop

A scheduler running on **one thread**. It runs a coroutine until it reaches `await`, then runs another one that is ready. If a coroutine never yields, **everything waits**.

### What is the difference between def and async def in FastAPI

| `async def` | `def` |
| --- | --- |
| Runs on the event loop | Runs in a thread pool |
| Use with `await` and async libraries | Use with blocking libraries |
| Blocking call freezes all requests | Blocking call occupies only one thread |

```python
import asyncio, time

@app.get("/bad")
async def bad():
    time.sleep(5)            # WRONG: freezes the whole worker
    return "done"

@app.get("/good-async")
async def good_async():
    await asyncio.sleep(5)   # other requests continue
    return "done"

@app.get("/good-sync")
def good_sync():
    time.sleep(5)            # fine: runs in a thread
    return "done"
```

**Golden rule**

1. Library supports `await` → use `async def`.
2. Library is blocking (`requests`, sync SQLAlchemy) → use `def`.
3. Not sure → use `def`.

**Interview tip:** `def` endpoints do **not** run one request at a time. They run concurrently in threads.

### Is async always faster

No. It helps when the app is **waiting** (database, network, disk). It does not help CPU work such as image processing or model inference.

### What is the limit of the thread pool

`def` endpoints and sync dependencies share a thread pool (AnyIO), by default **40 threads** per process. If all are busy, new sync requests wait in a queue.

### How do you call blocking code from async code

```python
from fastapi.concurrency import run_in_threadpool
import asyncio

@app.get("/report")
async def report():
    a = await run_in_threadpool(blocking_function, 10)
    b = await asyncio.to_thread(blocking_function, 20)
    return [a, b]
```

### How do you run many async calls together

```python
@app.get("/dashboard/{uid}")
async def dashboard(uid: int):
    async with asyncio.TaskGroup() as tg:
        user_task = tg.create_task(get_user(uid))
        order_task = tg.create_task(get_orders(uid))
    return {"user": user_task.result(), "orders": order_task.result()}
```

`asyncio.gather()` also works. `TaskGroup` cancels the other tasks if one fails. Do **not** run parallel queries on the same database session.

### How do you add timeouts

```python
try:
    async with asyncio.timeout(3):
        data = await call_partner()
except TimeoutError:
    raise HTTPException(504, "Partner timed out")
```

Every external call should have a timeout.

### What is the GIL and how does it affect FastAPI

The Global Interpreter Lock in standard Python allows only one thread to run Python code at a time. So threads help with waiting but not with heavy Python computation. Python also has an optional free-threaded build, but the standard build still has the GIL.

For CPU work use:

- More worker processes.
- `ProcessPoolExecutor`.
- A task queue such as Celery, with separate workers.

```python
from concurrent.futures import ProcessPoolExecutor

pool = ProcessPoolExecutor(max_workers=2)

@app.get("/prime/{n}")
async def prime(n: int):
    loop = asyncio.get_running_loop()
    return await loop.run_in_executor(pool, count_primes, n)
```

In a real app, create and close the pool in the lifespan.

---

## 9. Database

FastAPI has **no built-in ORM**. You can use any database library.

| Tool | Notes |
| --- | --- |
| SQLAlchemy | Most popular, sync and async |
| SQLModel | By FastAPI's author, combines SQLAlchemy and Pydantic |
| Tortoise ORM | Async ORM |
| PyMongo | MongoDB, has `AsyncMongoClient` for async |
| redis-py | Redis, async through `redis.asyncio` |

**Outdated:** `Motor` (old MongoDB async driver) and the separate `aioredis` package should not be your answer for new projects.

### What are engine, connection pool and session

- **Engine:** created once. Knows how to reach the database.
- **Connection pool:** keeps open connections ready for reuse.
- **Session:** one unit of work. Create **one per request**.

### How do you connect FastAPI with SQLAlchemy

```python
from typing import Annotated
from fastapi import Depends, FastAPI, HTTPException
from pydantic import BaseModel, ConfigDict
from sqlalchemy import create_engine, select
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column, sessionmaker

engine = create_engine("sqlite:///app.db", connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(bind=engine)

class Base(DeclarativeBase):
    pass

class User(Base):                      # database model
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(unique=True, index=True)

class UserCreate(BaseModel):           # input schema
    email: str

class UserOut(UserCreate):             # output schema
    model_config = ConfigDict(from_attributes=True)
    id: int

Base.metadata.create_all(engine)       # demo only; use Alembic in real projects

def get_db():
    with SessionLocal() as db:
        yield db

DB = Annotated[Session, Depends(get_db)]
app = FastAPI()
```

### How do you perform CRUD operations

```python
from sqlalchemy.exc import IntegrityError

def find_user(db: Session, user_id: int) -> User:
    user = db.get(User, user_id)
    if not user:
        raise HTTPException(404, "User not found")
    return user

@app.post("/users", response_model=UserOut, status_code=201)
def create_user(data: UserCreate, db: DB):
    user = User(**data.model_dump())
    db.add(user)
    try:
        db.commit()
    except IntegrityError:
        db.rollback()
        raise HTTPException(409, "Email already exists")
    db.refresh(user)
    return user

@app.get("/users", response_model=list[UserOut])
def list_users(db: DB, skip: int = 0, limit: int = 20):
    stmt = select(User).order_by(User.id).offset(skip).limit(limit)
    return db.scalars(stmt).all()

@app.get("/users/{user_id}", response_model=UserOut)
def read_user(user_id: int, db: DB):
    return find_user(db, user_id)

@app.put("/users/{user_id}", response_model=UserOut)
def update_user(user_id: int, data: UserCreate, db: DB):
    user = find_user(db, user_id)
    user.email = data.email
    db.commit()
    return user

@app.delete("/users/{user_id}", status_code=204)
def delete_user(user_id: int, db: DB):
    db.delete(find_user(db, user_id))
    db.commit()
```

The endpoints use `def` because this SQLAlchemy setup is blocking.

### How do you use async SQLAlchemy

```python
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

engine = create_async_engine("postgresql+asyncpg://user:pass@localhost/db")
AsyncSessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async def get_db():
    async with AsyncSessionLocal() as session:
        yield session

@app.get("/users/{user_id}", response_model=UserOut)
async def read_user(user_id: int, db: Annotated[AsyncSession, Depends(get_db)]):
    user = await db.get(User, user_id)
    if not user:
        raise HTTPException(404, "User not found")
    return user
```

`expire_on_commit=False` avoids unexpected reloads after commit, which fail in async code.

### What is the difference between SQLAlchemy model and Pydantic schema

| SQLAlchemy model | Pydantic schema |
| --- | --- |
| Represents a table | Represents API input or output |
| Talks to the database | Validates and serializes |

Keeping them separate means a database change does not silently change your API.

### What is the N+1 query problem

You run 1 query for 10 authors, then 10 more queries for their books.

```python
from sqlalchemy.orm import selectinload

stmt = select(Author).options(selectinload(Author.books))  # 2 queries only
```

### How do you handle transactions

All related changes must succeed together or fail together.

```python
def transfer(db: Session, from_id: int, to_id: int, amount: int):
    if amount <= 0:
        raise ValueError("Amount must be positive")
    with db.begin():                       # commit on success, rollback on error
        sender = db.get(Account, from_id, with_for_update=True)
        receiver = db.get(Account, to_id, with_for_update=True)
        if not sender or not receiver or sender.balance < amount:
            raise ValueError("Transfer not possible")
        sender.balance -= amount
        receiver.balance += amount
```

`with_for_update=True` locks the rows so two transfers cannot spend the same money. Lock rows in a fixed order to avoid deadlocks.

### What is Alembic

A database migration tool. It is version control for your schema.

```bash
alembic init migrations
alembic revision --autogenerate -m "add users table"
alembic upgrade head
alembic downgrade -1
```

- Set `target_metadata` in `env.py` for autogenerate.
- Always review the script. A column rename may appear as drop and add, which loses data.
- Run migrations as a separate deployment step, not in every worker.

### How do you configure connection pooling

```python
engine = create_engine(
    DATABASE_URL,
    pool_size=10,
    max_overflow=5,
    pool_timeout=30,
    pool_pre_ping=True,
)
```

**Calculate:** workers × instances × (pool_size + max_overflow) must be less than the database limit. Example: 4 × 3 × 15 = 180 connections.

### What is the difference between offset and cursor pagination

```python
# Offset
select(Item).order_by(Item.id).offset(1000).limit(20)

# Cursor (keyset)
select(Item).where(Item.id > last_id).order_by(Item.id).limit(20)
```

| Offset | Cursor |
| --- | --- |
| Can jump to any page | Next and previous only |
| Slow for deep pages | Fast with an index |
| Rows can repeat or be skipped | Stable while data changes |

---

## 10. Security

### What is the difference between authentication and authorization

- **Authentication:** Who are you? Failure → 401.
- **Authorization:** What can you do? Failure → 403.

### How do you store passwords

Never store plain text, and do not use fast hashes such as MD5 or SHA-256 alone. Use a slow, salted password hash. The current FastAPI docs use **pwdlib with Argon2**.

```bash
pip install "pwdlib[argon2]" pyjwt
```

```python
from pwdlib import PasswordHash

password_hash = PasswordHash.recommended()

hashed = password_hash.hash("secret123")
password_hash.verify("secret123", hashed)   # True
```

Many older articles use `passlib`. It is fine to mention it for legacy projects.

**Hashing is one way. Encryption can be reversed.**

### What is a JWT

A JSON Web Token has three parts: `header.payload.signature`.

- The **signature** proves the token was not changed.
- The payload is only **encoded, not encrypted**. Anyone can read it. Never put passwords in it.
- Common claims: `sub` (user), `exp` (expiry), `iat` (issued at), `iss`, `aud`.

### How does OAuth2 password flow work in FastAPI

1. Client sends username and password as **form data** to `/token`.
2. Server verifies them and returns an access token.
3. Client sends `Authorization: Bearer <token>` with each request.
4. Server verifies the token and finds the user.

Install `python-multipart` for form data (included in `fastapi[standard]`).

```python
from datetime import datetime, timedelta, timezone
from typing import Annotated

import jwt
from fastapi import Depends, FastAPI, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from jwt.exceptions import InvalidTokenError
from pwdlib import PasswordHash

SECRET_KEY = "load-from-environment-use-32-random-bytes"
ALGORITHM = "HS256"

password_hash = PasswordHash.recommended()
DUMMY_HASH = password_hash.hash("dummy-password")
users = {"akash": {"username": "akash", "hashed": password_hash.hash("secret123")}}

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")
app = FastAPI()

@app.post("/token")
def login(form: Annotated[OAuth2PasswordRequestForm, Depends()]):
    user = users.get(form.username)
    # verify even for unknown users, so response time does not reveal usernames
    valid = password_hash.verify(form.password, user["hashed"] if user else DUMMY_HASH)
    if not user or not valid:
        raise HTTPException(401, "Wrong username or password",
                            headers={"WWW-Authenticate": "Bearer"})
    payload = {
        "sub": user["username"],
        "exp": datetime.now(timezone.utc) + timedelta(minutes=30),
    }
    token = jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)
    return {"access_token": token, "token_type": "bearer"}

def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]):
    error = HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid token",
                          headers={"WWW-Authenticate": "Bearer"})
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
    except InvalidTokenError:
        raise error
    user = users.get(payload.get("sub"))
    if not user:
        raise error
    return user

@app.get("/me")
def me(user: Annotated[dict, Depends(get_current_user)]):
    return {"username": user["username"]}
```

`OAuth2PasswordBearer` only **reads** the token from the header. It does not verify it.

The password flow is mainly for learning and first-party apps. For third party login use the Authorization Code flow with PKCE through an identity provider.

### What are access tokens and refresh tokens

| Access token | Refresh token |
| --- | --- |
| Short life (minutes) | Long life (days) |
| Sent with every request | Used only to get a new access token |
| Not stored on server usually | Stored (hashed) so it can be revoked |

Rotate refresh tokens: each use gives a new one and cancels the old one.

### How do you logout with JWT

A JWT stays valid until it expires. Options: short expiry, revoke the refresh token, keep a denylist of token IDs (`jti`) in Redis, or keep a `token_version` on the user.

### Where should a browser store tokens

`localStorage` can be read by injected scripts (XSS). An `HttpOnly`, `Secure`, `SameSite` cookie cannot be read by JavaScript, but cookie auth needs **CSRF** protection.

### How do you use API keys

```python
import secrets
from fastapi import Security
from fastapi.security import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-Key")

def check_key(key: Annotated[str, Security(api_key_header)]):
    if not secrets.compare_digest(key.encode(), settings.api_key.encode()):
        raise HTTPException(401, "Invalid API key")
```

Good for server to server calls. Send keys in headers, not in the URL.

### What are OAuth2 scopes

Scopes are fine grained permissions such as `items:read`.

```python
from fastapi import Security
from fastapi.security import SecurityScopes

def current_user(scopes: SecurityScopes,
                 token: Annotated[str, Depends(oauth2_scheme)]):
    payload = decode(token)
    granted = payload.get("scope", "").split()
    for needed in scopes.scopes:
        if needed not in granted:
            raise HTTPException(403, "Not enough permissions")
    return payload["sub"]

@app.get("/items")
def items(user: Annotated[str, Security(current_user, scopes=["items:read"])]):
    ...
```

`Security()` is like `Depends()` but also takes scopes.

### What is object level authorization

Being logged in is not enough. Check that the user **owns** the data, otherwise someone can change the ID in the URL and read other people's records.

```python
order = db.scalar(select(Order).where(Order.id == order_id,
                                      Order.owner_id == user.id))
if not order:
    raise HTTPException(404, "Order not found")
```

### What is CORS

The browser blocks JavaScript of one origin from reading responses of another origin unless the server allows it. An origin is scheme + domain + port.

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PATCH", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)
```

- With credentials, list exact origins. Do not use `*`.
- CORS is **not** authentication. Postman and curl ignore it.
- For some requests the browser first sends an `OPTIONS` **preflight**.

### How do you apply rate limiting

FastAPI has no built-in rate limiter.

```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.errors import RateLimitExceeded
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.get("/login-help")
@limiter.limit("5/minute")          # route decorator must be above
def login_help(request: Request):   # request parameter is required
    return {"ok": True}
```

| At the proxy or gateway | In the application |
| --- | --- |
| Blocks early and cheaply | Knows user, plan and endpoint |
| Good for IP floods | Good for business limits |

With many workers, counters must be in shared storage such as Redis.

### What is the security checklist

- HTTPS everywhere.
- Secrets in environment or secret manager, never in Git.
- Validate input and set size limits.
- Use ORM or parameterized queries to avoid SQL injection.
- Use response models.
- Check ownership on every object.
- Rate limit login.
- Restrict hosts with `TrustedHostMiddleware` and origins with CORS.
- Do not log passwords or tokens.
- Keep dependencies updated.

---

## 11. Middleware, Lifespan and Background Work

### What is middleware

Code that runs **before every request** and **after every response**.

```python
import time, uuid
from fastapi import Request

@app.middleware("http")
async def add_headers(request: Request, call_next):
    start = time.perf_counter()
    request_id = str(uuid.uuid4())
    request.state.request_id = request_id
    response = await call_next(request)
    response.headers["X-Request-ID"] = request_id
    response.headers["X-Process-Time"] = f"{time.perf_counter() - start:.4f}"
    return response
```

Common uses: logging, timing, CORS, compression, security headers.

Built-in: `CORSMiddleware`, `GZipMiddleware`, `TrustedHostMiddleware`, `HTTPSRedirectMiddleware`.

### In which order does middleware run

It works like layers of an onion. The middleware added **last** is the **outermost**: it sees the request first and the response last.

### What is the difference between middleware and dependency

| Middleware | Dependency |
| --- | --- |
| Runs for every request | Runs for selected routes |
| Cannot inject values into parameters | Injects values |
| Works with raw request and response | Works with validated parameters |
| Not shown in docs | Shown in docs when it has parameters |
| Logging, timing, CORS | Auth, DB session, pagination |

### What is pure ASGI middleware

`@app.middleware("http")` is built on `BaseHTTPMiddleware`. It is simple but adds overhead and has limitations, for example with context variables. For high performance or streaming, write ASGI middleware.

```python
class ServerNameMiddleware:
    def __init__(self, app):
        self.app = app

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            return await self.app(scope, receive, send)

        async def send_wrapper(message):
            if message["type"] == "http.response.start":
                message["headers"] = [*message["headers"], (b"x-app", b"shop")]
            await send(message)

        await self.app(scope, receive, send_wrapper)

app.add_middleware(ServerNameMiddleware)
```

### What are lifespan events

Code that runs when the application **starts** and **stops**. Two ways:

**1. Lifespan dependencies** (current recommendation, see section 7).

**2. Lifespan context manager** (very common in existing projects).

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.model = load_model()     # startup
    yield
    app.state.model = None             # shutdown

app = FastAPI(lifespan=lifespan)

@app.get("/predict")
def predict(x: float, request: Request):
    return {"result": request.app.state.model(x)}
```

`@app.on_event("startup")` and `"shutdown"` are **deprecated**. If you pass `lifespan=`, those old handlers are skipped.

### What are background tasks

Work that runs **after the response is sent**.

```python
from fastapi import BackgroundTasks

def send_email(to: str):
    ...

@app.post("/register", status_code=202)
def register(email: str, tasks: BackgroundTasks):
    tasks.add_task(send_email, email)
    return {"message": "Registered"}
```

Pass IDs or plain values to tasks, not the request's database session. The task should open its own session.

### What is the difference between BackgroundTasks and Celery

| BackgroundTasks | Celery, RQ, Dramatiq, Arq |
| --- | --- |
| Same process as the API | Separate worker processes |
| No broker needed | Needs a broker such as Redis or RabbitMQ |
| Lost if the process dies | Can survive restarts when configured |
| No built-in retries | Retries and scheduling (varies by tool) |
| Small jobs: email, audit log | Heavy or important jobs: video, reports, billing |

```python
from celery import Celery

celery = Celery("tasks", broker="redis://localhost:6379/0",
                backend="redis://localhost:6379/1")

@celery.task(autoretry_for=(ConnectionError,), retry_backoff=True, max_retries=5)
def make_report(report_id: int):
    ...

@app.post("/reports/{report_id}", status_code=202)
def start_report(report_id: int):
    job = make_report.delay(report_id)
    return {"job_id": job.id}
```

Tasks may run more than once, so make them **idempotent**.

---

## 12. Files, Forms, Templates and Real Time

### How do you handle form data

```python
from typing import Annotated
from fastapi import Form

@app.post("/login")
def login(username: Annotated[str, Form()],
          password: Annotated[str, Form()],
          remember: Annotated[bool, Form()] = False):
    return {"username": username, "remember": remember}
```

- Needs `python-multipart`.
- An HTML checkbox that is not ticked sends nothing, so give booleans a default of `False`.
- One endpoint cannot receive both a JSON body and form data, because a request has one body encoding.

### What is the difference between bytes and UploadFile

| `bytes` with `File()` | `UploadFile` |
| --- | --- |
| Whole file in memory | Memory first, then disk for large files |
| Small files | Large files |
| Only content | `filename`, `content_type`, `read()`, `seek()` |

### How do you upload files safely

```python
import os
import uuid
from fastapi import HTTPException, UploadFile

MAX_SIZE = 5 * 1024 * 1024

@app.post("/upload")
def upload(file: UploadFile):
    if file.content_type not in {"image/png", "image/jpeg"}:
        raise HTTPException(415, "Only PNG or JPEG")
    name = f"{uuid.uuid4()}.bin"       # never trust file.filename as a path
    size = 0
    with open(f"uploads/{name}", "wb") as out:
        while chunk := file.file.read(1024 * 1024):
            size += len(chunk)
            if size > MAX_SIZE:
                out.close()
                os.remove(out.name)
                raise HTTPException(413, "File too large")
            out.write(chunk)
    return {"stored_as": name, "size": size}
```

`content_type` comes from the client, so also check the real file content. By the time your function runs the upload has already been received, so also limit body size at the proxy or with FastAPI's request body limit settings.

Multiple files: `files: list[UploadFile]`.

For very large files, give the client a **presigned URL** and let it upload directly to object storage.

### How do you serve static files

```python
from fastapi.staticfiles import StaticFiles

app.mount("/static", StaticFiles(directory="static"), name="static")
```

`mount` attaches a separate application under a path.

### How do you render HTML templates

```python
from fastapi import Request
from fastapi.responses import HTMLResponse
from fastapi.templating import Jinja2Templates

templates = Jinja2Templates(directory="templates")

@app.get("/hello/{name}", response_class=HTMLResponse)
def hello(request: Request, name: str):
    return templates.TemplateResponse(
        request=request, name="index.html", context={"name": name}
    )
```

Needs `jinja2`. Older code passes `{"request": request}` inside the context as the second argument.

### What are WebSockets

HTTP is request then response. A WebSocket is a **long lived, two way** connection. The server can push messages any time. Used for chat, live dashboards and games.

```python
from fastapi import WebSocket, WebSocketDisconnect

class Manager:
    def __init__(self):
        self.active: set[WebSocket] = set()

    async def connect(self, ws: WebSocket):
        await ws.accept()
        self.active.add(ws)

    def disconnect(self, ws: WebSocket):
        self.active.discard(ws)

    async def broadcast(self, text: str):
        for ws in list(self.active):
            try:
                await ws.send_text(text)
            except Exception:
                self.disconnect(ws)

manager = Manager()

@app.websocket("/ws/{client}")
async def chat(ws: WebSocket, client: str):
    await manager.connect(ws)
    try:
        while True:
            message = await ws.receive_text()
            await manager.broadcast(f"{client}: {message}")
    except WebSocketDisconnect:
        manager.disconnect(ws)
```

This works only inside **one process**. With many workers or servers, use Redis Pub/Sub or a broker to share messages.

Authenticate during the handshake and close with `ws.close(code=1008)` if invalid. CORS middleware does not protect WebSockets, so check the `Origin` header if you use cookies.

### How do you stream data

```python
from fastapi.responses import StreamingResponse

def rows():
    yield "id,name\n"
    for i in range(100_000):
        yield f"{i},item-{i}\n"

@app.get("/export")
def export():
    return StreamingResponse(rows(), media_type="text/csv")
```

Newer versions can also stream **JSON Lines** directly with `yield` from the path operation.

```python
from collections.abc import AsyncIterable

@app.get("/items/stream")
async def stream_items() -> AsyncIterable[Item]:
    for item in items:
        yield item
```

### What are Server-Sent Events

SSE is a **one way** stream from server to client over normal HTTP. It is popular for showing AI responses word by word.

```python
import asyncio
from collections.abc import AsyncIterable
from fastapi.sse import EventSourceResponse, ServerSentEvent

@app.get("/events", response_class=EventSourceResponse)
async def events() -> AsyncIterable[ServerSentEvent]:
    for i in range(5):
        yield ServerSentEvent(data={"step": i}, event="progress")
        await asyncio.sleep(1)
```

| SSE | WebSocket |
| --- | --- |
| Server to client only | Both directions |
| Normal HTTP | Protocol upgrade |
| Browser reconnects automatically | You write reconnect logic |
| Text | Text and binary |

---

## 13. Project Structure and Testing

### What is APIRouter

It groups related routes in separate files.

```python
# app/routers/users.py
from fastapi import APIRouter

router = APIRouter(prefix="/users", tags=["Users"])

@router.get("/{user_id}")
def get_user(user_id: int):
    return {"id": user_id}

# app/main.py
from fastapi import FastAPI
from app.routers import users

app = FastAPI()
app.include_router(users.router, prefix="/api/v1")
```

Final path: `/api/v1/users/{user_id}`.

### How do you structure a large project

```
app/
  main.py          # create app, include routers
  core/            # settings, security, logging
  db/              # engine, session
  models/          # database tables
  schemas/         # Pydantic models
  routers/         # HTTP layer only
  services/        # business logic
  repositories/    # database queries (optional)
  dependencies.py
tests/
alembic/
```

**Flow:** Router → Service → Repository → Database. Routers handle HTTP, services hold rules. For large teams, group by feature (`users/`, `orders/`). Do not add layers that a small project does not need.

### How do you manage configuration

```bash
pip install pydantic-settings
```

```python
from functools import lru_cache
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env")
    database_url: str          # required: app fails fast if missing
    secret_key: str
    debug: bool = False

@lru_cache
def get_settings() -> Settings:
    return Settings()
```

Inject with `Depends(get_settings)`. Never commit `.env`.

### How do you version an API

| Way | Example |
| --- | --- |
| URL (most common) | `/api/v1/users` |
| Header | `X-API-Version: 2` |
| Query | `/users?version=2` |

Adding an optional field is usually safe. Removing or renaming a field needs a new version and a deprecation period.

### What is a sub application

```python
admin = FastAPI()
app.mount("/admin", admin)
```

A mounted app has its own docs, middleware and lifespan. An included router is part of the main app.

A WSGI app (Flask, Django) can also be mounted with a WSGI adapter such as `a2wsgi`, which helps in gradual migration.

### How do you test a FastAPI application

```python
# test_main.py
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_home():
    r = client.get("/")
    assert r.status_code == 200
    assert r.json() == {"message": "Hello FastAPI"}
```

```bash
pip install pytest
pytest
```

No running server is needed. `TestClient` is built on an HTTP client library (`httpx2` in current versions, `httpx` in older ones).

### How do you run lifespan in tests

```python
with TestClient(app) as client:      # startup runs here
    client.get("/")
# shutdown runs here
```

### How do you override dependencies

```python
import pytest

def fake_user():
    return {"username": "tester", "role": "admin"}

@pytest.fixture
def client():
    app.dependency_overrides[get_current_user] = fake_user
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()
```

The key must be the **original function object**. Overrides are for testing; do not use them to switch behaviour in production.

### How do you test with a database

```python
from sqlalchemy.pool import StaticPool

engine = create_engine("sqlite://", connect_args={"check_same_thread": False},
                       poolclass=StaticPool)
TestingSession = sessionmaker(bind=engine)

@pytest.fixture
def client():
    Base.metadata.create_all(engine)

    def override_db():
        with TestingSession() as db:
            yield db

    app.dependency_overrides[get_db] = override_db
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()
    Base.metadata.drop_all(engine)
```

SQLite behaves differently from PostgreSQL. For integration tests use the same database as production.

### How do you write async tests

```python
import pytest
from httpx2 import ASGITransport, AsyncClient

@pytest.mark.anyio
async def test_home_async():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        r = await ac.get("/")
    assert r.status_code == 200
```

`AsyncClient` does not run lifespan by itself.

### How do you test WebSockets

```python
with client.websocket_connect("/ws/akash") as ws:
    ws.send_text("hi")
    assert ws.receive_text() == "akash: hi"
```

### What should you test

Success case, validation errors (422), missing token (401), wrong role (403), another user's data (404), duplicates (409), and failure of external services.

---

## 14. Deployment and Production

### What is Uvicorn

An ASGI server. It accepts network connections, runs the event loop and calls your FastAPI app. `fastapi run` uses Uvicorn internally.

### How do you run multiple workers

```bash
fastapi run app/main.py --workers 4
# or
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

Each worker is a separate **process** with its own memory. So in-memory cache, counters, WebSocket lists and ML models are **not shared**. There is no fixed correct number of workers. Load test.

### Do you need Gunicorn

Not necessarily. Uvicorn can manage multiple workers itself. Gunicorn is still used by many teams. The old `uvicorn.workers.UvicornWorker` class is deprecated; the replacement is the `uvicorn-worker` package.

```bash
gunicorn app.main:app -w 4 -k uvicorn_worker.UvicornWorker
```

### How do you dockerize a FastAPI app

```dockerfile
FROM python:3.13-slim
WORKDIR /code
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY ./app ./app
RUN useradd -m appuser
USER appuser
CMD ["fastapi", "run", "app/main.py", "--port", "8000"]
```

- Copy requirements first to use layer caching.
- Use the exec form of `CMD` so shutdown signals work.
- In Kubernetes, usually run **one process per container** and scale containers.
- Do not put secrets in the image.

### Why use a reverse proxy

Nginx, Traefik or a cloud load balancer handles HTTPS, load balancing, request size limits, buffering and static files. Behind a proxy, enable proxy headers and trust only your proxy (`--proxy-headers`, `--forwarded-allow-ips`).

For WebSockets and SSE, configure upgrade headers, timeouts and response buffering.

### What are health checks

```python
@app.get("/health/live")
def live():
    return {"status": "ok"}           # is the process alive

@app.get("/health/ready")
def ready(db: DB):
    db.execute(text("SELECT 1"))      # can it serve traffic
    return {"status": "ready"}
```

Do not check external services in the liveness probe, or a database outage will restart all your containers.

### What is graceful shutdown

The server stops taking new requests, finishes current ones within a time limit, then runs cleanup.

### How do you do logging and monitoring

- **Logs:** structured, with request ID. No secrets.
- **Metrics:** request rate, error rate, latency p50/p95/p99, pool usage.
- **Traces:** OpenTelemetry, to follow a request across services. Newer FastAPI has built-in OpenTelemetry support.

```python
import logging
logger = logging.getLogger("app")

@app.exception_handler(Exception)
async def unexpected(request: Request, exc: Exception):
    logger.error("Unhandled error", exc_info=exc)
    return JSONResponse(status_code=500, content={"detail": "Internal server error"})
```

### How do you improve performance

1. **Measure first** (profiler such as `py-spy`, tracing, load test).
2. Fix queries: indexes, N+1, pagination.
3. Never block the event loop.
4. Reuse HTTP clients and connection pools.
5. Cache data that is read often.
6. Declare response models or return types.
7. Compress large responses.
8. Move heavy work to a queue.
9. Scale out.

### How do you add caching

```python
import json
import redis.asyncio as redis

cache = redis.from_url("redis://localhost:6379", decode_responses=True)

@app.get("/products/{pid}")
async def product(pid: int):
    key = f"product:{pid}"
    if hit := await cache.get(key):
        return json.loads(hit)
    data = await load_product(pid)
    await cache.set(key, json.dumps(data), ex=60)
    return data
```

- This is the **cache-aside** pattern.
- Delete the key when the data changes.
- Include user or tenant ID in the key for private data.
- `lru_cache` is per process and does not expire by time.
- A **cache stampede** happens when many requests miss at once. Use a lock or random expiry.

### How do you control dependency versions

Pin versions and upgrade with tests. FastAPI is 0.x, so a minor release can contain breaking changes.

```
fastapi[standard]>=0.168,<0.169
```

---

## 15. Internals and System Design

### What happens when a request comes to FastAPI

1. Uvicorn accepts the connection and builds an ASGI `scope`.
2. Middleware runs (outermost first).
3. The router matches path and method.
4. Dependencies are resolved and parameters and body are validated.
5. If validation fails, 422 is returned.
6. Your function runs (event loop or thread pool).
7. The result is validated and filtered by the response model.
8. It is serialized to JSON.
9. The response goes back through middleware.
10. Background tasks and request scoped cleanup run.

### What is ASGI internally

An ASGI app is just an async function with three arguments.

```python
async def app(scope, receive, send):
    await send({"type": "http.response.start", "status": 200,
                "headers": [(b"content-type", b"text/plain")]})
    await send({"type": "http.response.body", "body": b"Hello"})
```

- `scope`: information about the connection.
- `receive`: get messages from the client.
- `send`: send messages back.

### How does FastAPI read your function

When routes are registered, FastAPI inspects the **signature** (names, type hints, defaults, `Annotated` data). It builds a dependency tree and Pydantic schemas once. At request time it only uses them.

### How does Pydantic validation work internally

Pydantic turns the type hints of a model into a **core schema**. `pydantic-core`, written in Rust, uses that schema to validate and serialize. The schema is built when the class is defined (or first needed), so validating each request is fast. Creating new `TypeAdapter` objects inside every request wastes this.

```python
from pydantic import TypeAdapter

adapter = TypeAdapter(list[int])         # create once
adapter.validate_python(["1", "2"])      # [1, 2]
```

### How do you keep state between requests

A worker's memory is temporary and not shared. Put state in the right place:

| State | Where |
| --- | --- |
| Permanent data | Database |
| Sessions, rate limits, cache | Redis |
| Files | Object storage |
| User identity | Token or session cookie |
| Pools, models | Lifespan resources (per process) |

This makes the service **stateless**, so you can add more copies.

### What is idempotency and how do you apply it to POST

If a client retries a payment, you must not charge twice. The client sends an `Idempotency-Key` header. The server stores the key with the result.

```python
@app.post("/payments", status_code=201)
def pay(data: PaymentIn, db: DB,
        idempotency_key: Annotated[str, Header()]):
    record = Payment(key=idempotency_key, amount=data.amount)
    db.add(record)
    try:
        db.commit()                      # key column is UNIQUE
    except IntegrityError:
        db.rollback()
        return db.scalar(select(Payment).where(Payment.key == idempotency_key))
    return record
```

In production, scope the key to the user, compare the request body, store the status, and pass the same key to the payment provider.

### What is optimistic and pessimistic locking

- **Pessimistic:** lock the row (`SELECT ... FOR UPDATE`).
- **Optimistic:** keep a `version` column and update only if the version matches, else return 409.

### How do FastAPI microservices communicate

| Synchronous | Asynchronous |
| --- | --- |
| HTTP or gRPC | Kafka, RabbitMQ, SQS |
| Need the answer now | Work can happen later |
| Failures spread | Services are loosely coupled |

Use timeouts, retries with backoff (only for idempotent calls), circuit breakers, and a shared request or trace ID. The **outbox pattern** saves the data and the event in one transaction, so events are not lost.

### When should you not use microservices

For a small team or unclear domain, start with a **modular monolith**. Microservices add network failures, deployment work and data consistency problems.

### How is FastAPI used for ML and AI services

- Load the model once at startup.
- Use Pydantic models for input and output.
- Keep CPU or GPU inference away from the event loop.
- Stream tokens using SSE.
- Limit concurrency and set timeouts.
- For long jobs return 202 with a job ID.

### Can FastAPI use GraphQL

Yes, through libraries such as Strawberry, which provides a router you can include.

---

## 16. Scenario Based Questions

Answer pattern: **Clarify → Measure → Find cause → Fix → Verify.**

### Your API becomes slow under load

Check latency by endpoint, then CPU, database and pool waiting time.

- CPU high → compute work or heavy serialization: profile, add processes.
- CPU low, latency high → waiting on database or external API.
- All endpoints slow together → likely a blocking call in `async def`.

### One endpoint makes the whole application hang

Search for `time.sleep`, `requests`, sync database calls or heavy loops inside `async def`. Use an async library, a thread pool, or change the endpoint to `def`.

### Database connections get exhausted

Sessions not closed, slow queries, sessions held while calling external APIs, or too many workers for the pool settings. Use `yield` dependencies, shorten transactions, and calculate total connections.

### Users randomly get 401

Token expiry, different secret keys on different servers, clock differences, or a key rotation in progress. Log the reason (not the token) and compare servers.

### Validation is not catching bad input

Check whether the parameter is typed as `dict` or `Any`, the field is nullable or has a default, extra fields are being silently ignored (`extra="forbid"`), or lax mode converts the value (`strict=True`).

### Frontend shows a CORS error

Check exact origin including port, allowed methods and headers, and credentials setting. Also check the server logs: a 500 error can appear in the browser as a CORS error.

### Large file uploads crash the service

Stop using `await file.read()` for the whole file. Read in chunks, limit size, or use presigned upload URLs.

### The API worked locally but fails after upgrade

Read release notes. Recent examples: Python 3.10 support dropped, Pydantic v1 dropped, strict Content-Type checking, and changes in form handling. Pin versions.

### A report takes two minutes to generate

Do not keep the request open. Return `202 Accepted` with a job ID, process in a worker, and provide `GET /jobs/{id}`.

### In memory counter gives different values

Each worker has its own memory. Use Redis or the database. Even in one process, `def` endpoints run in several threads, so shared data needs a lock.

### Tell me about a difficult problem you solved

Use **STAR**: Situation, Task, Action, Result. Give a real example with numbers. Never invent one; interviewers ask follow-up questions. A project of your own is fine.

---

## 17. Coding Tasks and Practice Project

Common live coding tasks:

1. CRUD API for todos with correct status codes.
2. Signup and login with JWT.
3. Pagination, filtering and sorting.
4. File upload with size check.
5. Custom middleware for timing.
6. Tests with dependency override.

### Sample complete CRUD (practice without database)

```python
from typing import Annotated
from uuid import UUID, uuid4

from fastapi import FastAPI, HTTPException, Query
from pydantic import BaseModel, Field

app = FastAPI(title="Todo API")

class TodoCreate(BaseModel):
    title: str = Field(min_length=1, max_length=100)
    done: bool = False

class TodoUpdate(BaseModel):
    title: str | None = Field(None, min_length=1, max_length=100)
    done: bool | None = None

class Todo(TodoCreate):
    id: UUID

todos: dict[UUID, Todo] = {}

def find(todo_id: UUID) -> Todo:
    if todo_id not in todos:
        raise HTTPException(404, "Todo not found")
    return todos[todo_id]

@app.post("/todos", response_model=Todo, status_code=201)
async def create(data: TodoCreate):
    todo = Todo(id=uuid4(), **data.model_dump())
    todos[todo.id] = todo
    return todo

@app.get("/todos", response_model=list[Todo])
async def list_todos(
    done: bool | None = None,
    skip: Annotated[int, Query(ge=0)] = 0,
    limit: Annotated[int, Query(ge=1, le=100)] = 10,
):
    items = [t for t in todos.values() if done is None or t.done == done]
    return items[skip : skip + limit]

@app.get("/todos/{todo_id}", response_model=Todo)
async def read(todo_id: UUID):
    return find(todo_id)

@app.patch("/todos/{todo_id}", response_model=Todo)
async def update(todo_id: UUID, data: TodoUpdate):
    current = find(todo_id)
    merged = current.model_dump() | data.model_dump(exclude_unset=True, exclude_none=True)
    todos[todo_id] = Todo.model_validate(merged)   # validates again
    return todos[todo_id]

@app.delete("/todos/{todo_id}", status_code=204)
async def delete(todo_id: UUID):
    find(todo_id)
    del todos[todo_id]
```

`async def` is used on purpose: there is no blocking work, and the dictionary is accessed only from the event loop thread.

### Portfolio project

Build an **Order Management API** with JWT login, roles, PostgreSQL, Alembic, pagination, ownership checks, one background job, Redis caching, tests and Docker. This one project lets you answer most questions from experience.

---

## 18. Outdated Answers to Avoid

Many popular articles still show these. Knowing the difference impresses interviewers.

| Old answer | Current answer |
| --- | --- |
| `@app.on_event("startup")` | Lifespan dependency or `lifespan=` |
| `@validator`, `class Config`, `.dict()` | `@field_validator`, `model_config`, `.model_dump()` |
| `orm_mode = True` | `from_attributes=True` |
| `passlib` for new projects | `pwdlib` with Argon2 |
| `datetime.utcnow()` | `datetime.now(timezone.utc)` |
| `aioredis` package | `redis.asyncio` |
| `Motor` for MongoDB | PyMongo `AsyncMongoClient` |
| `uvicorn.workers.UvicornWorker` | `uvicorn --workers`, `fastapi run`, or `uvicorn-worker` |
| `ORJSONResponse` for speed | Response model or return type |
| `q: str = Query(...)` | `q: Annotated[str, Query()]` |
| "def endpoints run one at a time" | They run concurrently in a thread pool |
| "Use async for CPU work" or "async is always faster" | Async helps only with waiting |
| "FastAPI supports Python 3.8" | Current versions need Python 3.11+ |

---

## 19. Quick Revision Sheet

| Topic | One line |
| --- | --- |
| FastAPI | Starlette + Pydantic + type hints |
| Uvicorn | ASGI server that runs the app |
| Path param | Identifies a resource |
| Query param | Filters or modifies |
| Body | Pydantic model |
| Response model | Validates, filters, documents output |
| 422 | Request validation failed |
| `Depends` | Provides what a function needs |
| `yield` dependency | Setup and cleanup |
| `async def` | Event loop, only non-blocking code |
| `def` | Thread pool |
| Middleware | Around every request |
| Lifespan | Startup and shutdown resources |
| BackgroundTasks | Small work after response |
| Celery | Heavy, reliable work |
| JWT | Signed, not encrypted |
| CORS | Browser rule, not security for the API |
| `APIRouter` | Splits routes into modules |
| `dependency_overrides` | Swap dependencies in tests |
| Workers | Separate processes, no shared memory |

### 30 second introduction of FastAPI

"FastAPI is a Python framework for building APIs. It uses type hints and Pydantic to validate requests and filter responses, generates OpenAPI documentation automatically, and runs on ASGI so it handles many I/O-bound requests well. Its dependency injection makes authentication, database sessions and testing clean."

### Study plan

| Level | Read | Practice |
| --- | --- | --- |
| Fresher | Sections 1 to 7, 19 | Todo CRUD, validation |
| 1 to 3 years | Sections 7 to 14 | JWT, database, tests, Docker |
| 3+ years | Sections 8, 9, 14, 15, 16 | Scaling, failures, design trade-offs |

---

## References

- [FastAPI official documentation](https://fastapi.tiangolo.com/)
- [FastAPI release notes](https://fastapi.tiangolo.com/release-notes/)
- [GeeksforGeeks: FastAPI Interview Questions](https://www.geeksforgeeks.org/python/fastapi-interview-questions-and-answers/)
- [InterviewBit: FastAPI Interview Questions](https://www.interviewbit.com/fastapi-interview-questions-answers/)
- [DataCamp: FastAPI Interview Questions](https://www.datacamp.com/blog/fastapi-interview-questions)
- [TechPrep: FastAPI Interview Questions](https://www.techprep.app/blog/fastapi-interview-questions)
- [AliRezaei-Code: FastAPI Interview Questions](https://github.com/AliRezaei-Code/FastAPI-interview-questions)
