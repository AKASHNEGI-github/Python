# FASTAPI

A complete interview preparation guide with concepts and questions, for freshers and experienced developers.

> **Version note (December 2026):** This guide targets FastAPI 0.168, Pydantic v2 and Python 3.11+. FastAPI changes often, so check the [release notes](https://fastapi.tiangolo.com/release-notes/) before your interview.

**How to read this file**

Each important concept is explained in this order, wherever it applies: the full form, what it is in simple words, why we need it, how it works, a code example, and common mistakes. Lines marked **In the interview, say** give you a short answer to speak first. After that, use the explanation to handle follow-up questions.

---

## Contents

1. [Python Foundations](#1-python-foundations)
2. [Web Fundamentals](#2-web-fundamentals)
3. [Servers, WSGI and ASGI](#3-servers-wsgi-and-asgi)
4. [FastAPI Basics](#4-fastapi-basics)
5. [Parameters and Request Data](#5-parameters-and-request-data)
6. [Pydantic](#6-pydantic)
7. [Responses and Error Handling](#7-responses-and-error-handling)
8. [Dependency Injection](#8-dependency-injection)
9. [Async and Concurrency](#9-async-and-concurrency)
10. [Database](#10-database)
11. [Security](#11-security)
12. [Middleware, Lifespan and Background Work](#12-middleware-lifespan-and-background-work)
13. [Files, Forms, Templates and Real Time](#13-files-forms-templates-and-real-time)
14. [Project Structure and Testing](#14-project-structure-and-testing)
15. [Deployment and Production](#15-deployment-and-production)
16. [Internals and System Design](#16-internals-and-system-design)
17. [Scenario Based Questions](#17-scenario-based-questions)
18. [Coding Practice](#18-coding-practice)
19. [Outdated Answers to Avoid](#19-outdated-answers-to-avoid)
20. [Full Forms and Revision](#20-full-forms-and-revision)

**Freshers:** sections 1 to 8 first. **Experienced:** make sure 3, 8, 9, 10, 11, 15, 16 and 17 are very strong.

---

## 1. Python Foundations

FastAPI is not magic. It is built from normal Python features. If you understand these five ideas (type hints, `Annotated`, decorators, generators and async), most of FastAPI becomes easy to explain.

### What are type hints

A **type hint** is a note written in code that says what type of value a variable, function parameter or return value is expected to have.

```python
def add(a: int, b: int) -> int:
    return a + b
```

Here `a: int` means "a should be an integer" and `-> int` means "this function returns an integer".

The most important point: **Python itself does not check type hints while running.** `add("x", "y")` runs without any error and returns `"xy"`. Hints are normally used by editors (for auto-completion) and by tools such as mypy (which check code without running it).

FastAPI is different because it **reads** these hints while the application runs and does real work with them:

1. It **converts** data: the text `"5"` from a URL becomes the integer `5`.
2. It **validates** data: `"abc"` for an `int` is rejected with an error.
3. It **documents** the API: the docs page shows that the field is an integer.

So you write the type once and get three features.

| Hint | Meaning |
| --- | --- |
| `int`, `str`, `float`, `bool` | Basic types |
| `list[str]` | A list whose items are strings |
| `dict[str, int]` | Keys are strings, values are integers |
| `str \| None` | A string or `None` |
| `Literal["asc", "desc"]` | Only one of these exact values |

**In the interview, say:** "Python does not enforce type hints, but FastAPI and Pydantic read them at runtime to validate, convert and document data."

### What is Annotated

`Annotated` is a tool from Python's `typing` module that lets you **attach extra information to a type** without changing the type.

The form is `Annotated[type, extra_information]`. Python ignores the extra part, and libraries such as FastAPI read it.

```python
from typing import Annotated
from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/search")
def search(q: Annotated[str, Query(min_length=3)]):
    return {"q": q}
```

Read it like this: "`q` is a string. In addition, FastAPI should take it from the query string and it must have at least 3 characters."

The older style is `q: str = Query(..., min_length=3)`. It still works, and many tutorials use it. `Annotated` is recommended because:

- The default value stays a real Python default, so the function can also be called normally in other code.
- The type and its rules can be saved in a variable and reused.

```python
SearchText = Annotated[str, Query(min_length=3, max_length=50)]

@app.get("/users")
def users(q: SearchText): ...

@app.get("/products")
def products(q: SearchText): ...
```

### What is a decorator

A **decorator** is a function that receives another function and adds some behaviour to it or registers it somewhere. It is written with `@` above the function.

```python
def announce(func):
    def wrapper():
        print("before")
        func()
        print("after")
    return wrapper

@announce
def hello():
    print("hello")

hello()   # before, hello, after
```

`@announce` is only a short way of writing `hello = announce(hello)`.

In FastAPI, `@app.get("/users")` does not mainly wrap your function. It **registers** it: FastAPI records "when a GET request arrives for `/users`, call this function".

### What is a generator and why is yield important

A normal function runs from start to end and `return`s once. A **generator** is a function containing `yield`. It gives a value, **pauses at that line**, and later continues from the same place.

```python
def open_resource():
    print("1. open")              # setup
    try:
        yield "the resource"      # pause here and hand over the value
    finally:
        print("3. close")         # cleanup, runs when we resume or on error
```

This pause is very useful: code before `yield` can prepare something (open a database connection), and code after `yield` can clean it up (close the connection). FastAPI uses exactly this pattern in dependencies and lifespan.

### What is synchronous and asynchronous programming

**Synchronous** means tasks run one after another. Line 2 does not start until line 1 has finished, even if line 1 is only waiting.

**Asynchronous** means that while one task is **waiting** (for a database or network reply), the program can work on another task.

Real life example: a synchronous waiter takes an order, stands at the kitchen until the food is ready, serves it, and only then goes to the next table. An asynchronous waiter gives the order to the kitchen and serves other tables while the food cooks. There is still only **one waiter**, but no time is wasted standing.

### What are async, await and coroutine

- `async def` defines a **coroutine function**, a function that is able to pause and resume.
- Calling it does not run it immediately. It creates a **coroutine object**.
- `await` runs a coroutine or other awaitable and says: "pause me here until the result is ready, and let others run meanwhile".
- The **event loop** is the manager that decides which paused coroutine continues next.

```python
import asyncio

async def fetch(name):
    await asyncio.sleep(1)          # pretend this is a 1 second network call
    return name

async def main():
    a, b = await asyncio.gather(fetch("A"), fetch("B"))
    print(a, b)                     # takes about 1 second, not 2

asyncio.run(main())
```

Both calls wait **at the same time**, so the total is about one second.

**Common mistake:** writing `result = fetch("A")` without `await`. You get a coroutine object instead of the result, and a warning that it was never awaited.

---

## 2. Web Fundamentals

Interviewers often start here. You cannot explain FastAPI well without knowing what travels between a client and a server.

### What is client-server architecture

A **client** is the program that asks for something (a browser, a mobile app, or another server). A **server** is the program that waits for requests and answers them. The client sends a **request**, the server does some work and sends a **response**.

FastAPI is used to build the server side.

### What is an API

**Full form:** Application Programming Interface.

An API is a **contract that lets one program use another program**. It says what you can ask for, how to ask, and what you will get back. The user of an API does not need to know how it works inside.

Real life example: in a restaurant, the menu and the waiter are the API. You order from the menu and receive food. You do not enter the kitchen.

A **web API** is an API used over the internet with HTTP. For example, a weather app sends a request to a weather server and receives temperature data.

### What is HTTP and HTTPS

**HTTP** full form: HyperText Transfer Protocol. It is the set of rules that clients and servers use to exchange requests and responses on the web.

**HTTPS** full form: HyperText Transfer Protocol Secure. It is HTTP sent inside an encrypted **TLS** (Transport Layer Security) connection, so nobody in between can read or change the data.

HTTP is **stateless**: the server does not automatically remember your earlier request. Every request must carry what is needed, such as a login token.

### What does an HTTP request and response look like

A request has four parts.

```
POST /users?notify=true HTTP/1.1          <- method, path, query string, version
Host: api.example.com                     <- headers
Content-Type: application/json
Authorization: Bearer abc123
                                          <- empty line
{"name": "Akash", "age": 24}              <- body
```

A response also has a status line, headers and a body.

```
HTTP/1.1 201 Created
Content-Type: application/json

{"id": 1, "name": "Akash"}
```

| Part | Meaning |
| --- | --- |
| Method | What action is wanted |
| Path | Which resource |
| Query string | Extra options after `?` |
| Headers | Information about the request or response (type, login, caching) |
| Body | The actual data, mostly used with POST, PUT and PATCH |
| Status code | Number telling the result |

### What is a URL and an endpoint

**URL** full form: Uniform Resource Locator. It is the complete address of a resource.

```
https://api.example.com:443/users/5?detail=true
scheme    host          port path    query string
```

An **endpoint** is one specific method and path that an API offers, for example `GET /users/{user_id}`.

### What is JSON, serialization and deserialization

**JSON** full form: JavaScript Object Notation. It is a text format for data made of key-value pairs and lists. Almost every language can read it.

```json
{"id": 1, "name": "Akash", "skills": ["Python", "SQL"], "active": true}
```

Programs keep data as objects in memory, but a network can only carry bytes. So:

- **Serialization** converts an object into a transferable format (Python object to JSON).
- **Deserialization** does the reverse (JSON to Python object).
- **Validation** checks that the data follows the rules (age must be a positive integer).

FastAPI does all three for you.

### What is REST

**Full form:** Representational State Transfer.

REST is **an architectural style**, meaning a set of design rules, for building web APIs. It is not a library or a protocol. An API that follows these rules is called **RESTful**.

The central idea is the **resource**: any thing your system manages, such as users, products or orders. Each resource has a URL, and HTTP methods describe what you do with it. "Representational" means the client receives a representation of the resource, usually JSON.

| Action | Not RESTful | RESTful |
| --- | --- | --- |
| Get one user | `GET /getUser?id=5` | `GET /users/5` |
| Create a user | `POST /createUser` | `POST /users` |
| Delete a user | `GET /deleteUser?id=5` | `DELETE /users/5` |

The six REST constraints (rules):

1. **Client-server:** user interface and data storage are separate and can change independently.
2. **Stateless:** each request contains all information needed. This makes it easy to add more servers.
3. **Cacheable:** responses state whether they may be stored and reused.
4. **Uniform interface:** resources are addressed and handled in a consistent way.
5. **Layered system:** there may be proxies or load balancers in between, and the client does not need to know.
6. **Code on demand (optional):** the server may send code to run on the client.

### What are the HTTP methods

| Method | Meaning | Example |
| --- | --- | --- |
| GET | Read a resource | Show user 5 |
| POST | Create a resource or start an action | Register a user |
| PUT | Replace the whole resource | Save a full profile |
| PATCH | Change part of a resource | Change only the email |
| DELETE | Remove a resource | Delete a user |
| HEAD | Like GET but headers only | Check if a file exists |
| OPTIONS | Ask what is allowed | Browser CORS preflight |

### What do safe and idempotent mean

A method is **safe** if it only reads and does not change data. GET is safe.

A method is **idempotent** if doing the same request many times leaves the server in the **same state** as doing it once.

- `PUT /users/5 {"name": "A"}` sent three times: the name is still "A". Idempotent.
- `DELETE /users/5` sent three times: user 5 is deleted. Idempotent, even though later replies may be 404.
- `POST /orders` sent three times: three orders are created. **Not** idempotent.

This matters because networks fail and clients retry. Retrying an idempotent request is safe.

### What are HTTP status codes

A status code is a three digit number that tells the result of a request. The first digit is the family: **2xx** success, **3xx** redirection, **4xx** client's mistake, **5xx** server's mistake.

| Code | Name | When to use |
| --- | --- | --- |
| 200 | OK | Successful read or update |
| 201 | Created | A new resource was created |
| 202 | Accepted | Work is accepted but not finished |
| 204 | No Content | Success with no body, often delete |
| 400 | Bad Request | The request itself is wrong |
| 401 | Unauthorized | We do not know who you are (missing or bad login) |
| 403 | Forbidden | We know you, but you are not allowed |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Clashes with current data, such as duplicate email |
| 422 | Unprocessable Content | Data failed validation (FastAPI's default) |
| 429 | Too Many Requests | Rate limit crossed |
| 500 | Internal Server Error | Unhandled bug |
| 502 | Bad Gateway | A proxy got a bad reply from the server behind it |
| 503 | Service Unavailable | Server is overloaded or a dependency is down |
| 504 | Gateway Timeout | The server behind the proxy was too slow |

---

## 3. Servers, WSGI and ASGI

### Why do we need a server to run a Python web application

Your FastAPI code is only Python functions. It does not know how to open a network port, receive bytes from the internet or read raw HTTP text. A **server program** does this work and then calls your code.

So there are two separate pieces:

| Piece | Job | Example |
| --- | --- | --- |
| Server | Accepts connections, reads HTTP, sends bytes back | Uvicorn, Gunicorn |
| Application | Decides what to do with a request | Your FastAPI, Flask or Django code |

For these two to work together, they need an **agreed way of talking**. That agreement is called an **interface specification**. WSGI and ASGI are two such specifications.

There are many servers and many frameworks. Because of a common interface, any WSGI server can run any WSGI framework, and the same is true for ASGI.

### What is CGI

**Full form:** Common Gateway Interface.

This is the old, first approach. The web server started **a new program (process) for every request**. It was simple but very slow, because starting a process is expensive. WSGI was created as a better way for Python.

### What is WSGI

**Full form:** Web Server Gateway Interface (usually pronounced "whiz-ghee").

WSGI is the **standard interface between a web server and a synchronous Python web application**. It is defined in PEP 3333 (PEP means Python Enhancement Proposal). Flask and traditional Django use it.

**How it works:** a WSGI application is simply a callable that receives two arguments.

- `environ`: a dictionary with all request information.
- `start_response`: a function used to send the status and headers.

```python
def app(environ, start_response):
    path = environ["PATH_INFO"]
    start_response("200 OK", [("Content-Type", "text/plain")])
    return [f"You asked for {path}".encode()]
```

The server calls this function once per request, and the function **must finish and return the response**. While it is running, the thread or process handling it can do nothing else.

**The problem:** suppose a request waits 2 seconds for a database. The worker is blocked for 2 seconds, doing nothing but waiting. To handle more users you need more threads or processes, and each one costs memory. WSGI also has no natural way to keep a connection open, so it does not support WebSockets.

**WSGI servers:** Gunicorn, uWSGI, mod_wsgi, Waitress.

### What is ASGI

**Full form:** Asynchronous Server Gateway Interface.

ASGI is the **standard interface between a web server and an asynchronous Python web application**. It is the successor of WSGI. FastAPI, Starlette and Django (in ASGI mode) use it.

**How it works:** an ASGI application is an `async` function that receives three arguments.

- `scope`: a dictionary describing the connection (type, path, method, headers).
- `receive`: an async function to get messages from the client.
- `send`: an async function to send messages to the client.

```python
async def app(scope, receive, send):
    assert scope["type"] == "http"
    await send({"type": "http.response.start", "status": 200,
                "headers": [(b"content-type", b"text/plain")]})
    await send({"type": "http.response.body", "body": b"Hello"})
```

Because it is `async`, the application can pause at `await`, and the **same worker serves other requests** in that time. Because communication happens through separate messages, a connection can stay open and send many messages, which makes **WebSockets** and streaming possible.

The `scope["type"]` can be:

| Type | Used for |
| --- | --- |
| `http` | Normal requests |
| `websocket` | WebSocket connections |
| `lifespan` | Application startup and shutdown |

**ASGI servers:** Uvicorn, Hypercorn, Daphne, Granian.

**In the interview, say:** "ASGI stands for Asynchronous Server Gateway Interface. It is the contract between an async Python server and app, through scope, receive and send. FastAPI is an ASGI application and Uvicorn is the ASGI server that runs it."

### What is the difference between WSGI and ASGI

| Point | WSGI | ASGI |
| --- | --- | --- |
| Full form | Web Server Gateway Interface | Asynchronous Server Gateway Interface |
| Style | Synchronous | Asynchronous (can also run sync code) |
| Application signature | `app(environ, start_response)` | `async app(scope, receive, send)` |
| While waiting for database | The worker thread is blocked | Worker serves other requests |
| WebSockets | Not supported | Supported |
| Startup and shutdown events | Not part of the standard | Lifespan protocol |
| Frameworks | Flask, traditional Django | FastAPI, Starlette, Django ASGI |

**Do not say** "WSGI handles only one request at a time". A WSGI server can run many threads and processes. The real point is that **each waiting request keeps one of them busy**.

### What is the difference between a web server and an application server

- A **web server** such as Nginx is very good at handling many connections, HTTPS, static files and forwarding requests. It cannot run Python code itself.
- An **application server** such as Uvicorn runs your Python application.

A common production chain is: `Client -> Nginx -> Uvicorn -> FastAPI -> Database`.

### What is Uvicorn

Uvicorn is a lightweight, fast **ASGI server**. It listens on a port, reads HTTP requests, converts each into the ASGI `scope`, `receive` and `send` form, calls your FastAPI app and writes the response back. It runs the **event loop**. When available it uses `uvloop` (a faster event loop) and `httptools` (a faster HTTP parser).

FastAPI alone cannot receive requests. It needs a server such as Uvicorn.

### What is Starlette

Starlette is a lightweight **ASGI framework/toolkit**. It provides routing, requests and responses, middleware, WebSockets, background tasks, static files and testing support.

`FastAPI` is a **subclass** of `Starlette`. So FastAPI takes all web features from Starlette and adds validation with Pydantic, dependency injection, security helpers and automatic documentation.

```
Your code
FastAPI    -> validation, dependency injection, OpenAPI docs
Starlette  -> routing, middleware, request, response, WebSocket
Uvicorn    -> network, HTTP, event loop
```

---

## 4. FastAPI Basics

### What is a framework

A **framework** is a ready-made structure for building applications. It solves the common problems (reading requests, routing, errors) so you write only your own logic. A **library** is something you call; a framework **calls your code**.

### What is FastAPI

FastAPI is a modern, open-source Python **web framework for building APIs**, created by Sebastián Ramírez in 2018. It is built on **Starlette** (web part) and **Pydantic** (data part) and is based on standard Python type hints.

**Why was it needed?** In older tools, developers wrote validation by hand, wrote API documentation separately (which soon became outdated), and had limited async support. FastAPI solves all three from one source: your function signature.

```python
@app.post("/users")
def create_user(user: UserCreate, notify: bool = False):
    ...
```

From only this signature FastAPI knows that `user` is a JSON body with a known shape, that `notify` is an optional boolean in the query string, how to validate both, and how to show both in the docs.

**In the interview, say:** "FastAPI is a Python framework for building APIs. It uses type hints for validation, serialization and automatic documentation, is built on Starlette and Pydantic, and runs on ASGI so it supports async."

### What are the main features of FastAPI

| Feature | What it means for you |
| --- | --- |
| Automatic validation | Bad input is rejected before your code runs |
| Automatic documentation | `/docs` is always in step with the code |
| Async support | Many waiting requests are handled together |
| Dependency injection | Shared logic (login, database) is written once |
| Security tools | Ready helpers for OAuth2, API keys, HTTP auth |
| Type based | Auto-completion and fewer bugs in the editor |
| Standards based | Uses OpenAPI and JSON Schema |

### Why is FastAPI called fast

The word "fast" covers two things.

**1. Fast execution.** It runs on ASGI, so while one request waits for a database, others are processed. Data validation is done by Pydantic v2, whose core is written in Rust.

**2. Fast development.** Less repeated code, fewer bugs and no separate documentation work.

Be honest about limits: FastAPI cannot make a slow SQL query faster, and async does not speed up heavy calculations.

### What is the difference between FastAPI, Flask and Django

**Flask** is a **micro framework**: it gives routing and a few basics, and you choose everything else. **Django** is a **full stack framework** ("batteries included"): it ships with an ORM, admin panel, authentication and templates. **FastAPI** is an **API-first framework**.

| Point | FastAPI | Flask | Django |
| --- | --- | --- | --- |
| Main purpose | APIs | Small apps, flexibility | Complete web applications |
| Interface | ASGI | WSGI | WSGI or ASGI |
| Validation | Built in | Extension | Forms; DRF for APIs |
| API docs | Built in | Extension | Third party |
| ORM, admin | Not included | Not included | Included |

(DRF means Django REST Framework.)

**In the interview, say:** "I would pick FastAPI for typed, I/O-heavy APIs and ML model serving, Django when I need admin, users and ORM from day one, and Flask for a very small service."

### How do you install and run FastAPI

A **virtual environment** is a private folder of packages for one project, so that two projects can use different versions without conflict.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install "fastapi[standard]"
```

`[standard]` also installs the common extras, including the Uvicorn server, the FastAPI CLI (Command Line Interface) and the library needed for form data.

`main.py`

```python
from fastapi import FastAPI

app = FastAPI()               # create the application object

@app.get("/")                 # GET request on "/"
def home():                   # function that handles it
    return {"message": "Hello FastAPI"}   # dict becomes JSON
```

```bash
fastapi dev main.py     # development: restarts when code changes
fastapi run main.py     # production
uvicorn main:app --reload    # running Uvicorn directly
```

In `main:app`, `main` is the file name and `app` is the variable inside it.

### What is routing and what is a path operation

**Routing** means deciding which function should handle an incoming request, based on its method and path.

A **path operation** is one combination of a path and an HTTP method, and the function below it is the **path operation function**.

```python
@app.get("/users")        # path "/users", operation GET
def list_users():
    return ["Akash", "Aman"]

@app.post("/users")       # same path, different operation
def create_user():
    return {"created": True}
```

### Does the order of routes matter

**Yes.** FastAPI checks routes in the order they were declared and uses the first match.

```python
@app.get("/users/me")
def me():
    return {"user": "current"}

@app.get("/users/{user_id}")
def get_user(user_id: str):
    return {"user": user_id}
```

`{user_id}` matches any text. If it were declared first, a request for `/users/me` would be treated as a user whose ID is `"me"`. So declare **fixed paths before dynamic paths**.

### What are OpenAPI, Swagger UI, ReDoc and JSON Schema

These four words are often mixed up.

| Term | What it is |
| --- | --- |
| **OpenAPI** | A standard format (JSON or YAML) that describes an API: paths, parameters, responses, security |
| **JSON Schema** | A standard for describing the shape of JSON data; OpenAPI uses it for models |
| **Swagger UI** | A web page that reads the OpenAPI file and lets you try the API |
| **ReDoc** | Another web page that shows it as readable reference documentation |

(Swagger was the old name of the OpenAPI specification. Today "Swagger" mostly refers to the tools.)

**Flow:** your code → FastAPI creates `/openapi.json` → Swagger UI (`/docs`) and ReDoc (`/redoc`) display it.

```python
app = FastAPI(title="Shop API", version="1.0.0")

@app.get("/items", tags=["Items"], summary="List all items")
def list_items():
    """This docstring becomes the description in the docs."""
    return []
```

`tags` group endpoints on the docs page. You can also generate client code (an **SDK**, Software Development Kit) from the OpenAPI file.

To disable docs: `FastAPI(docs_url=None, redoc_url=None, openapi_url=None)`. Hiding docs is not security; endpoints still need authentication.

---

## 5. Parameters and Request Data

### What are the ways a client can send data

| Way | Looks like | Typical use |
| --- | --- | --- |
| Path parameter | `/users/5` | Which resource |
| Query parameter | `/users?page=2` | Filter, sort, paginate |
| Request body | JSON in the body | Data to create or update |
| Header | `Authorization: Bearer ...` | Information about the request |
| Cookie | `Cookie: session=abc` | Data the browser stores and sends back |
| Form data | From an HTML form | Login forms, file uploads |

### How does FastAPI know where a value comes from

FastAPI looks at your function parameters and applies these rules.

1. The name appears in the path, like `{item_id}` → **path parameter**.
2. The type is simple (`int`, `str`, `float`, `bool`) → **query parameter**.
3. The type is a Pydantic model → **request body**.
4. An explicit marker (`Path()`, `Query()`, `Body()`, `Header()`, `Cookie()`, `Form()`, `File()`) overrides the rules above.

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float

@app.put("/items/{item_id}")
def update(item_id: int, item: Item, notify: bool = False):
    return {"id": item_id, "item": item, "notify": notify}
```

For `PUT /items/7?notify=true` with a JSON body: `item_id` is 7 (path), `item` is built from the body, and `notify` is `True` (query).

### What is a path parameter

A **path parameter** is a variable part of the URL path, written in `{}`. It usually **identifies one resource**.

```python
@app.get("/items/{item_id}")
def read_item(item_id: int):
    return {"item_id": item_id, "type": type(item_id).__name__}
```

`/items/5` gives the integer 5, although a URL is only text. `/items/abc` gives a 422 error and your function never runs. A path parameter is always required.

### What is a query parameter

**Query parameters** are the `key=value` pairs after `?` in a URL, joined with `&`. They **modify** the request: searching, filtering, sorting and pagination.

```python
@app.get("/products")
def products(q: str, page: int = 1, tag: str | None = None):
    return {"q": q, "page": page, "tag": tag}
```

- `q` has no default, so it is **required**.
- `page` has a default, so it is optional.
- `tag` defaults to `None`, so it is optional and may be absent.

**Important:** writing `str | None` does not make a parameter optional. The **default value** makes it optional.

### How do you add validations to parameters

Use `Query()` and `Path()` inside `Annotated`.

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

| Rule | Meaning |
| --- | --- |
| `gt`, `ge` | greater than, greater than or equal |
| `lt`, `le` | less than, less than or equal |
| `min_length`, `max_length` | limits on text length |
| `pattern` | text must match a regular expression |
| `title`, `description`, `deprecated` | shown in docs |
| `alias` | different name in the URL, such as `item-query` |

Limiting `size` to 100 is also a safety step: a client cannot ask for a million rows.

### How do you accept a list in query parameters

```python
@app.get("/filter")
def filter_items(tag: Annotated[list[str], Query()] = []):
    return {"tags": tag}
```

`/filter?tag=a&tag=b` gives `["a", "b"]`. `Query()` is needed here, otherwise FastAPI would expect a list in the body.

### How do you allow only fixed values

An **Enum** (enumeration) is a fixed set of named values.

```python
from enum import Enum

class Role(str, Enum):
    admin = "admin"
    user = "user"

@app.get("/roles/{role}")
def get_role(role: Role):
    return {"role": role}
```

Any other value is rejected, and the docs show a dropdown. `Literal["admin", "user"]` is a shorter option.

### What are query parameter models

When an endpoint has many related filters, writing them one by one is long and cannot be reused. Put them in a Pydantic model.

```python
from typing import Annotated, Literal
from fastapi import Query
from pydantic import BaseModel, Field

class Filters(BaseModel):
    model_config = {"extra": "forbid"}     # reject unknown parameters

    limit: int = Field(10, ge=1, le=100)
    offset: int = Field(0, ge=0)
    order: Literal["asc", "desc"] = "asc"

@app.get("/orders")
def orders(filters: Annotated[Filters, Query()]):
    return filters
```

Each field is still a query parameter (`?limit=5&order=desc`). The same idea works for headers, cookies and forms.

### What is a request body and how do you receive it

The **request body** is the data the client sends inside the request, separate from the URL. It is normally JSON and is used with POST, PUT and PATCH.

```python
class Student(BaseModel):
    name: str
    age: int

@app.post("/students")
def create(student: Student):
    return {"message": f"Saved {student.name}"}
```

What FastAPI does step by step:

1. Reads the body as JSON.
2. Checks that `name` and `age` exist and have correct types.
3. Creates a `Student` object, so you write `student.name` with auto-completion.
4. If anything is wrong, returns 422 with the exact field.

### What happens with multiple body parameters

```python
@app.post("/orders")
def create(user: User, item: Item):
    ...
```

With two models, FastAPI cannot take the whole body for one of them, so it expects the parameter names as keys:

```json
{"user": {"name": "A"}, "item": {"name": "Pen", "price": 10}}
```

With one model you can force the same wrapping using `Annotated[Item, Body(embed=True)]`.

### What are headers and cookies, and how do you read them

A **header** is a name-value pair carrying information about a request, such as `User-Agent` (which client) or `Authorization` (login).

A **cookie** is a small piece of data that the server asks the browser to store. The browser sends it back automatically with later requests, which is how websites remember you.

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

Python names cannot contain hyphens, so FastAPI automatically maps `user_agent` to the `User-Agent` header.

### How do you access the raw request

The `Request` object gives direct access to everything that arrived.

```python
from fastapi import Request

@app.post("/webhook")
async def webhook(request: Request):
    raw = await request.body()
    ip = request.client.host if request.client else None
    return {"size": len(raw), "ip": ip}
```

This is useful for a **webhook** (a request that another service sends to you when something happens), where you must check a signature over the exact raw bytes. The disadvantage: values read this way are **not validated and not documented**. Use Pydantic models for normal work.

### What is strict Content-Type checking

`Content-Type` is the header that says what format the body is in, for example `application/json`. Current FastAPI versions by default expect a correct JSON content type before treating a body as JSON. This helps block some forged requests from other websites. Old clients that do not send the header can fail after an upgrade; `FastAPI(strict_content_type=False)` turns the check off, but fixing the client is better.

---

## 6. Pydantic

### What is Pydantic

Pydantic is a Python library for **data validation and data conversion using type hints**. You describe the shape of the data as a class, and Pydantic guarantees that any object created from it follows that shape.

**Why is it needed?** Data from outside can never be trusted. Without Pydantic you write code like this:

```python
if "age" not in data:
    raise ValueError("age missing")
if not isinstance(data["age"], int):
    raise ValueError("age must be int")
if data["age"] < 0:
    raise ValueError("age must be positive")
# ...and again for every field
```

With Pydantic:

```python
from pydantic import BaseModel, Field

class Person(BaseModel):
    name: str
    age: int = Field(ge=0)
```

**Schema** means the description of the shape of data: which fields, which types, which rules.

FastAPI uses Pydantic for four jobs: validating input, converting it into objects, filtering and serializing output, and generating the schema in the docs.

### What is BaseModel

`BaseModel` is the parent class of Pydantic models. Every class attribute with a type hint becomes a **field**.

```python
from pydantic import BaseModel, ValidationError

class User(BaseModel):
    id: int
    name: str
    active: bool = True

user = User(id="5", name="Akash")
print(user)                 # id=5 name='Akash' active=True

try:
    User(id="abc", name="Akash")
except ValidationError as e:
    print(e.errors()[0]["msg"])
```

### What is the difference between lax mode and strict mode

In the example above the text `"5"` became the number `5`. This safe conversion is called **type coercion**, and the default behaviour is **lax mode**. `"abc"` cannot be converted, so it fails.

In **strict mode** no conversion happens: an `int` field accepts only a real integer.

```python
from pydantic import ConfigDict

class Payment(BaseModel):
    model_config = ConfigDict(strict=True)
    amount: int
```

### What are required, optional and nullable fields

This is a favourite tricky question. Two separate ideas are involved:

- **Optional to send** depends on having a **default value**.
- **Nullable** depends on whether the type allows `None`.

```python
class Profile(BaseModel):
    name: str                  # required, cannot be null
    city: str = "Delhi"        # optional, cannot be null
    bio: str | None            # REQUIRED, but the value may be null
    age: int | None = None     # optional, may be null
```

### How do you add field constraints

```python
from pydantic import BaseModel, EmailStr, Field

class Register(BaseModel):
    username: str = Field(min_length=3, max_length=20, pattern=r"^\w+$")
    email: EmailStr
    age: int = Field(ge=18, le=100)
    tags: list[str] = Field(default_factory=list, max_length=5)
```

- `Field()` adds rules and documentation to a field.
- `EmailStr` checks email format (needs the `email-validator` package).
- `default_factory=list` creates a new empty list for each object.

### What are validators

A **validator** is your own function for a rule that simple constraints cannot express.

```python
from pydantic import BaseModel, field_validator, model_validator

class SignUp(BaseModel):
    username: str
    password: str
    confirm: str

    @field_validator("username")
    @classmethod
    def clean_username(cls, value: str) -> str:
        value = value.strip().lower()
        if value == "admin":
            raise ValueError("username not allowed")
        return value                      # the returned value is stored

    @model_validator(mode="after")
    def passwords_match(self):
        if self.password != self.confirm:
            raise ValueError("passwords do not match")
        return self
```

| Validator | Checks | Example |
| --- | --- | --- |
| `field_validator` | One field | Username rules |
| `model_validator` | The whole model, several fields together | Password and confirm match |

`mode="before"` runs on the raw input before type conversion. `mode="after"`, the default for field validators, runs on the already converted value.

### Should a validator query the database

No. A validator should only look at the data itself and be quick. It is synchronous and has no access to your request's database session. Put checks such as "email already registered" in a service or dependency. Also add a **unique constraint** in the database, because two requests arriving together can both pass the check in code.

### How do you define nested models

A model can use another model as a field type.

```python
class Image(BaseModel):
    url: str
    name: str

class Product(BaseModel):
    title: str
    images: list[Image] = []
    meta: dict[str, str] = {}
```

Every level is validated. An error message shows the full location, such as `images -> 0 -> url`.

### What are the important Pydantic methods

```python
user = User(id=1, name="A")

user.model_dump()                        # object -> dict
user.model_dump_json()                   # object -> JSON string
User.model_validate({"id": 1, "name": "A"})          # dict -> object
User.model_validate_json('{"id":1,"name":"A"}')      # JSON -> object
user.model_copy(update={"name": "B"})    # copy (updates are NOT validated)
User.model_json_schema()                 # JSON Schema of the model
```

### What is from_attributes

**ORM** (Object Relational Mapper) libraries return objects, where you read `user.name`, not `user["name"]`. By default Pydantic validation expects a dictionary or a model. `from_attributes=True` allows it to read object attributes. In Pydantic v1 this was called `orm_mode`.

```python
from pydantic import BaseModel, ConfigDict

class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    name: str

UserOut.model_validate(user_orm_object)
```

### What are computed fields and serializers

Validators control data **coming in**. These two control data **going out**.

```python
from pydantic import BaseModel, computed_field, field_serializer

class Bill(BaseModel):
    price: float
    qty: int

    @computed_field          # calculated value included in output
    @property
    def total(self) -> float:
        return self.price * self.qty

    @field_serializer("price")   # change how a field is written out
    def round_price(self, value: float) -> float:
        return round(value, 2)
```

For real money, use `Decimal` or integer paise/cents instead of `float`.

### What is the difference between a Pydantic model and a dataclass

A **dataclass** is a standard Python feature that writes `__init__` and similar methods for a class that mainly holds data. It does **not** check types.

| Pydantic model | Dataclass |
| --- | --- |
| Validates at runtime | No validation |
| Built-in JSON support | Manual |
| Use for data crossing the API boundary | Use for trusted internal data |

### What is jsonable_encoder

JSON understands only text, numbers, booleans, null, lists and objects. Python types such as `datetime`, `UUID` (Universally Unique Identifier) or `Decimal` are not JSON types. `jsonable_encoder` converts them into JSON-friendly Python values.

```python
from fastapi.encoders import jsonable_encoder

data = jsonable_encoder(user)   # a dict, not a JSON string
```

Use it when you store a model in a cache or JSON column.

### What changed from Pydantic v1 to v2

Version 2 rewrote the validation core (`pydantic-core`) in Rust, making it much faster, and renamed many methods. Current FastAPI no longer supports v1.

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

---

## 7. Responses and Error Handling

### What is a response model

A **response model** is a Pydantic model that declares **what the API will send back**. FastAPI uses it to:

1. **Filter:** only declared fields are sent.
2. **Validate:** if your code returns wrong data, you get a server error instead of sending bad data.
3. **Document:** the docs show the exact response shape.
4. **Serialize:** convert the result to JSON efficiently.

```python
class UserIn(BaseModel):
    email: str
    password: str

class UserOut(BaseModel):
    email: str

@app.post("/users", response_model=UserOut, status_code=201)
def create(user: UserIn):
    return user          # password is removed before sending
```

You can also declare it as the return type: `def create(...) -> UserOut:`. Use the `response_model=` argument when the object you return (for example a database object) has a different type from the output schema, so that your editor does not complain.

**Security point:** this stops fields such as `hashed_password` from leaking by accident. If you build and return a `JSONResponse` yourself, this filtering does **not** happen.

### Why do we create separate input and output models

The data a client may send is different from the data we show.

```python
class UserBase(BaseModel):
    email: str
    name: str

class UserCreate(UserBase):
    password: str             # needed only when creating

class UserUpdate(BaseModel):
    email: str | None = None
    name: str | None = None   # everything optional for partial update

class UserPublic(UserBase):
    id: int                   # created by the server
```

If one model were used for everything, a client might set `is_admin=true` (this attack is called **mass assignment**), or a password might appear in a response.

### What do response_model_exclude options do

| Option | Leaves out |
| --- | --- |
| `response_model_exclude_unset=True` | Fields that were never given a value |
| `response_model_exclude_none=True` | Fields whose value is `None` |
| `response_model_exclude_defaults=True` | Fields equal to their default |

They make responses smaller and show the difference between "not provided" and "default".

### What is the difference between PUT and PATCH, and how do you write PATCH

**PUT** replaces the whole resource: the client sends every field. **PATCH** changes only the fields sent.

The difficulty in PATCH is knowing whether a field is `None` because the client sent `null` or because it was **not sent at all**. `exclude_unset=True` keeps only what the client actually sent.

```python
@app.patch("/users/{user_id}", response_model=UserPublic)
def patch_user(user_id: int, data: UserUpdate):
    stored = db_users[user_id]
    changes = data.model_dump(exclude_unset=True)
    for key, value in changes.items():
        setattr(stored, key, value)
    return stored
```

Without it, sending only `name` would also overwrite `email` with `None`. A client can still send an explicit `null`, so reject that for fields that must not be empty.

### How do you set status codes

```python
from fastapi import Response, status

@app.post("/items", status_code=status.HTTP_201_CREATED)   # fixed
def create_item(item: Item):
    return item

@app.put("/items/{item_id}")
def upsert(item_id: int, item: Item, response: Response):   # decided at runtime
    if item_id not in items:
        response.status_code = status.HTTP_201_CREATED
    items[item_id] = item
    return item

@app.delete("/items/{item_id}", status_code=204)           # no body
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

`httponly` hides the cookie from JavaScript, `secure` sends it only over HTTPS, and `samesite` limits sending it with requests from other sites.

### What are the response classes

By default a returned dictionary or model is sent as JSON. For other content, use a response class.

| Class | Use |
| --- | --- |
| `JSONResponse` | JSON with manual control of status and headers |
| `HTMLResponse` | An HTML page |
| `PlainTextResponse` | Plain text |
| `RedirectResponse` | Send the client to another URL |
| `FileResponse` | Send a file from disk |
| `StreamingResponse` | Send a large or generated body in chunks |
| `EventSourceResponse` | Server-Sent Events |

`ORJSONResponse` and `UJSONResponse` are deprecated: with a response model or return type, FastAPI already serializes JSON quickly through Pydantic.

### What is exception handling

An **exception** is an error that interrupts the normal flow of a program. **Exception handling** means catching it and responding in a controlled way. In an API, the client should receive a clear status code and message, never a crash or an internal stack trace.

### What is HTTPException

`HTTPException` is the exception you raise when the client should get an HTTP error.

```python
from fastapi import HTTPException

@app.get("/items/{item_id}")
def get_item(item_id: int):
    if item_id not in items:
        raise HTTPException(status_code=404, detail="Item not found")
    return items[item_id]
```

The reply is `{"detail": "Item not found"}` with status 404. Use **raise**, not return: raising stops the function immediately, even from deep inside helper functions.

### What happens when validation fails

FastAPI does not call your function. It raises `RequestValidationError`, and the default handler returns 422.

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

`type` is the kind of error, `loc` says where it happened, `msg` is the readable explanation and `input` is what was received.

If your **response** does not match the response model, that is your bug, so the client gets a 500 error instead.

### What are custom exception handlers

A handler is a function registered for one exception type. It converts that exception into a response **for the whole application**, so you do not repeat `try/except` in every endpoint.

```python
from fastapi import Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse

class NotEnoughBalance(Exception):          # business error, knows nothing of HTTP
    def __init__(self, balance: float):
        self.balance = balance

@app.exception_handler(NotEnoughBalance)
async def balance_handler(request: Request, exc: NotEnoughBalance):
    return JSONResponse(status_code=409,
                        content={"code": "LOW_BALANCE", "balance": exc.balance})

@app.exception_handler(RequestValidationError)
async def validation_handler(request: Request, exc: RequestValidationError):
    errors = [{"field": e["loc"], "message": e["msg"]} for e in exc.errors()]
    return JSONResponse(status_code=422, content={"errors": errors})
```

This design keeps business code independent of the web framework, and gives clients one consistent error format.

---

## 8. Dependency Injection

This is the most asked FastAPI topic. Learn the idea, not only the syntax.

### What is a dependency

A **dependency** is anything your code needs in order to do its work: a database connection, the logged-in user, settings, or an email client.

### What is Dependency Injection

**Short form:** DI.

Dependency Injection is a design technique in which a function **does not create the things it needs; they are given to it from outside**.

**Without DI**, each endpoint builds everything itself:

```python
@app.get("/orders")
def orders(token: str):
    db = SessionLocal()                 # creates its own database session
    try:
        user = check_token(db, token)   # repeats login logic
        return load_orders(db, user)
    finally:
        db.close()                      # must remember cleanup
```

Problems: the same lines repeat in every endpoint, one forgotten `close()` leaks connections, and testing is hard because you cannot replace the real database.

**With DI**, the endpoint only states what it needs:

```python
@app.get("/orders")
def orders(db: DB, user: CurrentUser):
    return load_orders(db, user)
```

This is also called **Inversion of Control** (IoC): the framework controls creating and supplying objects, not your endpoint.

**In the interview, say:** "Dependency injection means my endpoint declares what it needs and FastAPI provides it. It removes repeated code, handles cleanup, and lets me replace dependencies in tests."

### What is Depends and how does it work

`Depends()` marks a parameter as a dependency. You give it a **callable** (something that can be called: a function or a class).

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
```

What happens for `GET /users?page=3`:

1. FastAPI sees that `p` depends on `pagination`.
2. It reads the parameters of `pagination` and takes `page=3` and `size=10` from the query string, with validation.
3. It calls `pagination(3, 10)`.
4. It passes the result `{"skip": 20, "limit": 10}` as `p`.

Note that you pass `pagination`, **not** `pagination()`. FastAPI calls it for you. The parameters of a dependency also appear in the docs.

### Can a class be a dependency

Yes, because calling a class creates an object.

```python
class Pagination:
    def __init__(self, page: int = 1, size: int = 10):
        self.skip = (page - 1) * size
        self.limit = size

@app.get("/items")
def items(p: Annotated[Pagination, Depends()]):
    return {"skip": p.skip, "limit": p.limit}
```

An object with a `__call__` method is useful when the dependency needs **settings**:

```python
class RoleChecker:
    def __init__(self, allowed: set[str]):
        self.allowed = allowed                  # configured once

    def __call__(self, user: Annotated[User, Depends(get_current_user)]):
        if user.role not in self.allowed:       # runs per request
            raise HTTPException(403, "Not allowed")
        return user

admin_only = RoleChecker({"admin"})

@app.delete("/users/{user_id}")
def delete_user(user_id: int, user: Annotated[User, Depends(admin_only)]):
    ...
```

### What are sub-dependencies

A dependency can itself depend on others. These are **sub-dependencies**.

```
get_token  ->  get_current_user  ->  require_admin  ->  endpoint
```

```python
def require_admin(user: Annotated[User, Depends(get_current_user)]):
    if user.role != "admin":
        raise HTTPException(403, "Admin only")
    return user
```

FastAPI builds this **dependency tree** and solves it from the bottom up. You only ask for `require_admin`.

### What is dependency caching

If the same dependency is needed several times **within one request**, FastAPI calls it **once** and reuses the result. If `get_current_user` uses `get_db` and your endpoint also uses `get_db`, both receive the same session.

To call it again every time, use `Depends(get_db, use_cache=False)`. This cache is **never** shared between requests.

### What are dependencies with yield

Some resources must be **closed after use**. A dependency with `yield` does setup, hands over the value, and later does cleanup.

```python
def get_db():
    db = SessionLocal()          # 1. setup
    try:
        yield db                 # 2. the endpoint uses it
    except Exception:
        db.rollback()            # undo unfinished changes
        raise                    # always raise it again
    finally:
        db.close()               # 3. cleanup, always runs
```

- `try/finally` guarantees cleanup even when the endpoint fails.
- If you catch an exception and do not `raise` it again, the real error is hidden.

### What are dependency scopes

The **scope** decides how long the dependency lives and when its cleanup runs.

| Scope | Created | Cleaned up |
| --- | --- | --- |
| `"request"` (default for yield) | For each request | After the response is sent |
| `"function"` | For each request | When your function ends, **before** the response is sent |
| `"lifespan"` | Once at startup | When the application shuts down |

Use `"function"` when a connection should be released early, or when a failure during cleanup (such as a failed commit) must change the response.

### What are lifespan dependencies

Some objects are expensive to create and should be **shared by all requests**: connection pools, HTTP clients, machine learning models.

```python
import httpx2                      # used by current docs; httpx has a similar API
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

async def http_client():
    async with httpx2.AsyncClient(timeout=5) as client:
        yield client               # closed at shutdown

Client = Annotated[httpx2.AsyncClient, Depends(http_client, scope="lifespan")]

@app.get("/proxy")
async def proxy(client: Client):
    r = await client.get("https://example.com")
    return {"status": r.status_code}
```

Do **not** share one database **session** this way; share the engine or pool and create one session per request. With several worker processes, each has its own copy. This is a recent feature, so older projects use the `lifespan=` function shown in section 12.

### Where can you apply dependencies

```python
# 1. As a parameter, when you need the returned value
@app.get("/me")
def me(user: Annotated[User, Depends(get_current_user)]):
    return user

# 2. In the decorator, when you only need the check
@app.get("/admin", dependencies=[Depends(require_admin)])
def admin_page():
    return {"ok": True}

# 3. On a router, for all its routes
router = APIRouter(dependencies=[Depends(require_admin)])

# 4. On the whole application
app = FastAPI(dependencies=[Depends(verify_api_key)])
```

### Can dependency concurrency be limited

Recent versions support `Depends(dep, max_concurrency=N)`: only N uses run at the same time and others wait. It protects a limited resource such as a slow model. The limit applies **per process**, so 4 workers can together run 4 times N.

### How is FastAPI DI different from Spring or .NET

| FastAPI | Spring / .NET |
| --- | --- |
| Functions and type hints | Classes and a container |
| Declared in the function signature | Declared in constructors or annotations |
| No registration step | Services are registered in a container |
| Scopes: function, request, lifespan | Scopes such as singleton, scoped, transient |

`Depends` is for the web layer. Keep service classes as plain Python that receive what they need in the constructor, so scripts and background workers can use them too.

---

## 9. Async and Concurrency

This is where most candidates lose marks, so build the idea step by step.

### What is a process and a thread

A **process** is a running program with its own separate memory. A **thread** is a path of execution inside a process. Threads of one process **share** its memory.

| Process | Thread |
| --- | --- |
| Own memory | Shared memory |
| Heavier | Lighter |
| One crash does not break others | Sharing data needs care |

A **race condition** is a bug where the result depends on which thread happens to run first, for example two threads updating one counter. A **lock** allows only one at a time.

### What is I/O-bound and CPU-bound work

**I/O** means Input/Output.

- **I/O-bound** work spends its time **waiting**: database queries, calls to other APIs, reading files.
- **CPU-bound** work spends its time **calculating**: image processing, encryption, machine learning inference. (CPU means Central Processing Unit.)

This difference decides which technique to use. Most web APIs are I/O-bound.

### What is the difference between concurrency and parallelism

- **Concurrency** is **managing** many tasks by switching between them. One cook looking after four dishes.
- **Parallelism** is **doing** many tasks at the same instant. Four cooks with four dishes. It needs several CPU cores.

`async` and threads give concurrency. Multiple processes give parallelism.

### What is the event loop

The **event loop** is a scheduler that runs on **one thread** and manages coroutines.

1. It takes a coroutine that is ready.
2. Runs it until it reaches an `await` on something not yet finished.
3. That coroutine is paused, and the loop picks another ready one.
4. When the awaited result arrives, the paused coroutine becomes ready again.

The important point: switching happens **only at `await`**. This is called **cooperative multitasking**. If a coroutine runs a long blocking call and never reaches `await`, **every other request waits**.

### What is blocking and non-blocking code

A **blocking** call holds the thread until it finishes: `time.sleep()`, `requests.get()`, a normal database driver.

A **non-blocking** call lets the thread do other work while waiting: `await asyncio.sleep()`, `await client.get()` with an async HTTP client, an async database driver.

### What is the difference between def and async def in FastAPI

FastAPI accepts both and runs them differently.

| `async def` endpoint | `def` endpoint |
| --- | --- |
| Runs directly on the event loop | Runs in a separate thread from a thread pool |
| Use with `await` and async libraries | Use with blocking libraries |
| A blocking call freezes all requests of that worker | A blocking call occupies only its thread |

A **thread pool** is a group of ready threads that take tasks one after another.

```python
import asyncio
import time

@app.get("/bad")
async def bad():
    time.sleep(5)            # WRONG: blocks the event loop
    return "done"

@app.get("/good-async")
async def good_async():
    await asyncio.sleep(5)   # pauses only this request
    return "done"

@app.get("/good-sync")
def good_sync():
    time.sleep(5)            # fine: runs in a thread
    return "done"
```

Send five requests together: `/bad` takes about 25 seconds in total on one worker, while the other two take about 5.

**Which one should you choose?**

1. The library supports `await` → `async def`.
2. The library is blocking → `def`.
3. Not sure → `def`.

**Common wrong answer:** "`def` endpoints handle one request at a time." They run concurrently in threads.

### Is async always faster

No. Async helps a server handle **more waiting requests at once**. One database query does not become faster. For CPU-bound work async gives no benefit, because there is no waiting during which to switch.

### What is the limit of the thread pool

`def` endpoints and sync dependencies share a thread pool provided by **AnyIO** (an async library used by Starlette). Its default limit is **40** at a time per process. If all 40 are busy, further sync requests wait in a queue.

### How do you call blocking code from async code

Move it to a thread.

```python
from fastapi.concurrency import run_in_threadpool

@app.get("/report")
async def report():
    a = await run_in_threadpool(blocking_function, 10)
    b = await asyncio.to_thread(blocking_function, 20)
    return [a, b]
```

### How do you run many async calls together

Awaiting one after another adds up the time. Run independent calls concurrently.

```python
@app.get("/dashboard/{uid}")
async def dashboard(uid: int):
    async with asyncio.TaskGroup() as tg:
        user_task = tg.create_task(get_user(uid))
        order_task = tg.create_task(get_orders(uid))
    return {"user": user_task.result(), "orders": order_task.result()}
```

If each call takes 1 second, the total is about 1 second instead of 2. `asyncio.gather()` also does this. A `TaskGroup` cancels the other tasks if one fails. Do not use the same database session in parallel tasks.

### Why do you need timeouts

If another service never replies, your requests pile up and use all your resources.

```python
try:
    async with asyncio.timeout(3):
        data = await call_partner()
except TimeoutError:
    raise HTTPException(504, "Partner timed out")
```

### What is the GIL

**Full form:** Global Interpreter Lock.

It is a lock in standard CPython (the usual Python) that allows **only one thread at a time to execute Python code**. So several threads help when they are waiting for I/O, because a waiting thread releases the lock, but they do not speed up heavy Python calculations. Python now also offers an optional free-threaded build without the GIL, but the standard build still has it.

### How do you handle CPU-bound tasks

Use separate processes, each with its own GIL.

```python
import asyncio
from concurrent.futures import ProcessPoolExecutor

pool = ProcessPoolExecutor(max_workers=2)

@app.get("/prime/{n}")
async def prime(n: int):
    loop = asyncio.get_running_loop()
    return await loop.run_in_executor(pool, count_primes, n)
```

In real projects create the pool at startup and close it at shutdown. For long or important jobs, use a task queue (section 12).

---

## 10. Database

### What is a database, SQL and NoSQL

A **database** stores data permanently. **SQL** (Structured Query Language) databases such as PostgreSQL and MySQL store data in tables with fixed columns and relationships. **NoSQL** databases such as MongoDB (documents) and Redis (key-value) use other shapes.

### What is CRUD

**Full form:** Create, Read, Update, Delete, the four basic operations on data.

| CRUD | HTTP | SQL |
| --- | --- | --- |
| Create | POST | INSERT |
| Read | GET | SELECT |
| Update | PUT / PATCH | UPDATE |
| Delete | DELETE | DELETE |

### What is an ORM

**Full form:** Object Relational Mapper.

An ORM lets you work with database tables as **Python classes** and rows as **objects**, instead of writing SQL strings.

```python
# SQL
"SELECT * FROM users WHERE id = 5"

# ORM
db.get(User, 5)
```

**Benefits:** less repeated code, protection against SQL injection, easier to change database. **Costs:** it can hide slow queries, so you should still know SQL. For MongoDB the similar tool is called an **ODM** (Object Document Mapper).

### Which database libraries are used with FastAPI

FastAPI has **no built-in database layer**; you choose.

| Library | Purpose |
| --- | --- |
| SQLAlchemy | The most popular Python ORM, sync and async |
| SQLModel | By FastAPI's creator; one class can serve as table and Pydantic model |
| Tortoise ORM | Async ORM |
| PyMongo | MongoDB; has `AsyncMongoClient` for async |
| redis-py | Redis; async through `redis.asyncio` |

The older `Motor` and `aioredis` packages should not be your choice for new projects.

### What are engine, connection pool and session

Opening a database connection is slow, so it is not done again for every query.

- **Engine:** created once per application. It knows where the database is and manages connections.
- **Connection pool:** a set of already open connections that are borrowed and returned.
- **Session:** a short-lived workspace for **one unit of work**. It tracks your objects and runs them inside a transaction. Use **one session per request**.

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

class User(Base):                      # database model: a table
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(unique=True, index=True)

class UserCreate(BaseModel):           # input schema
    email: str

class UserOut(UserCreate):             # output schema
    model_config = ConfigDict(from_attributes=True)
    id: int

Base.metadata.create_all(engine)       # for demo; use Alembic in real projects

def get_db():
    with SessionLocal() as db:         # closed automatically
        yield db

DB = Annotated[Session, Depends(get_db)]
app = FastAPI()
```

(`check_same_thread=False` is needed only for SQLite, because FastAPI may use the session from different threads.)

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
    db.add(user)                        # stage the object
    try:
        db.commit()                     # save permanently
    except IntegrityError:              # unique email broken
        db.rollback()
        raise HTTPException(409, "Email already exists")
    db.refresh(user)                    # load generated id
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

These endpoints use `def` because this database driver is blocking.

### What is the difference between a database model and a Pydantic schema

| SQLAlchemy model | Pydantic schema |
| --- | --- |
| Describes a table | Describes API input or output |
| Used to talk to the database | Used to validate and serialize |

Keeping them separate means a new database column does not automatically appear in your API.

### How do you use async SQLAlchemy

With an async driver (such as `asyncpg` for PostgreSQL), database waiting does not block the event loop.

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

By default SQLAlchemy marks objects as outdated after `commit`, and reading them triggers a hidden query, which fails in async code. `expire_on_commit=False` prevents this.

### What is a transaction and ACID

A **transaction** is a group of operations that succeed **all together or not at all**. In a money transfer, debiting one account without crediting the other must never happen.

**ACID** describes its guarantees:

- **Atomicity:** all or nothing.
- **Consistency:** database rules remain satisfied.
- **Isolation:** concurrent transactions do not disturb each other improperly.
- **Durability:** committed data survives a crash.

```python
def transfer(db: Session, from_id: int, to_id: int, amount: int):
    if amount <= 0:
        raise ValueError("Amount must be positive")
    with db.begin():          # commit on success, rollback on error
        sender = db.get(Account, from_id, with_for_update=True)
        receiver = db.get(Account, to_id, with_for_update=True)
        if not sender or not receiver or sender.balance < amount:
            raise ValueError("Transfer not possible")
        sender.balance -= amount
        receiver.balance += amount
```

`with_for_update=True` **locks** the rows, so two transfers cannot spend the same money. A **deadlock** happens when two transactions wait for each other's locks; locking rows in a fixed order (for example by ID) helps avoid it.

### What is the N+1 query problem

You run **1** query to get 10 authors, and then **1 more for each author** to get books: 11 queries. With 1000 authors it becomes 1001.

```python
from sqlalchemy.orm import selectinload

stmt = select(Author).options(selectinload(Author.books))   # only 2 queries
```

Loading related data in advance is called **eager loading**. Loading it only when accessed is **lazy loading**.

### What is a database index

An **index** is an extra structure that lets the database find rows without reading the whole table, like the index at the back of a book. Add it to columns used often in `WHERE`, `JOIN` and `ORDER BY`. The cost is more storage and slightly slower writes.

### What is database migration and Alembic

Your tables change as the application grows. A **migration** is a script describing one change, so every environment can be updated in the same way. **Alembic** is the migration tool for SQLAlchemy, like version control for the database structure.

```bash
alembic init migrations                               # set up once
alembic revision --autogenerate -m "add users table"  # create a script
alembic upgrade head                                  # apply
alembic downgrade -1                                  # undo the last one
```

- Set `target_metadata` in `env.py` so autogenerate can compare models.
- Always read the script: a renamed column can appear as drop and add, losing data.
- Run migrations as a separate deployment step, not from every worker.

### How do you configure connection pooling

```python
engine = create_engine(
    DATABASE_URL,
    pool_size=10,        # connections kept open
    max_overflow=5,      # extra ones during peaks
    pool_timeout=30,     # seconds to wait for a free one
    pool_pre_ping=True,  # check a connection is alive before use
)
```

Each worker process has its **own** pool. Total possible connections = instances × workers × (pool_size + max_overflow). With 4 instances, 3 workers and 15, that is 180, which must be below the database's limit.

### What is the difference between offset and cursor pagination

**Pagination** returns data in small pages instead of all at once.

```python
# Offset: skip 1000 rows, take 20
select(Item).order_by(Item.id).offset(1000).limit(20)

# Cursor: take 20 after the last id the client saw
select(Item).where(Item.id > last_id).order_by(Item.id).limit(20)
```

| Offset | Cursor |
| --- | --- |
| Can jump to any page | Only next or previous |
| Slow on deep pages, skipped rows are still read | Fast with an index |
| Items may repeat or be missed when data changes | Stable |

---

## 11. Security

### What is the difference between authentication and authorization

- **Authentication** answers **"Who are you?"** (checking a password or token). Failure → 401.
- **Authorization** answers **"What are you allowed to do?"** (checking role or ownership). Failure → 403.

Authentication always comes first.

### What is hashing and how is it different from encryption

**Encryption** is reversible: with the key you get the original back. **Hashing** is one way: you cannot get the original from the hash.

Passwords must be **hashed**, never stored as plain text or encrypted. To check a login, hash the given password again and compare.

A **salt** is random data mixed in before hashing, so two users with the same password get different hashes. Password hashing algorithms such as **Argon2** and **bcrypt** are deliberately slow to make guessing expensive. Fast hashes such as MD5 or SHA-256 alone are unsuitable.

```bash
pip install "pwdlib[argon2]" pyjwt
```

```python
from pwdlib import PasswordHash

password_hash = PasswordHash.recommended()

hashed = password_hash.hash("secret123")
password_hash.verify("secret123", hashed)   # True
```

The current FastAPI docs use `pwdlib`. Older projects and articles use `passlib`.

### What is session based and token based authentication

| Session based | Token based |
| --- | --- |
| Server stores the login record; client holds a session ID | Client holds a signed token; server verifies it |
| Easy to logout | Harder to revoke |
| Needs a shared session store when there are many servers | Works without stored sessions |

### What is JWT

**Full form:** JSON Web Token.

A JWT is a compact, **signed** text that carries claims (facts) about a user. It has three parts separated by dots: `header.payload.signature`.

- **Header:** token type and signing algorithm.
- **Payload:** claims such as `sub` (subject, the user), `exp` (expiry time), `iat` (issued at), `iss` (issuer), `aud` (audience).
- **Signature:** created from header, payload and a secret key. If anyone changes the payload, the signature no longer matches.

**Very important:** the payload is only **Base64 encoded, not encrypted**. Anyone holding the token can read it. Never put passwords or secrets inside.

With **HS256** one shared secret both signs and verifies. With **RS256** a private key signs and a public key verifies, which suits many services.

### What is OAuth2

**Full form:** Open Authorization 2.0.

OAuth2 is a **standard framework for giving an application limited access** using access tokens. Its main purpose is that a third party app can act for you without knowing your password, as in "Sign in and allow this app to read your calendar". (For proving identity, **OpenID Connect** is added on top of OAuth2.)

OAuth2 defines several **flows** (ways to obtain a token):

| Flow | Use |
| --- | --- |
| Authorization Code with **PKCE** (Proof Key for Code Exchange) | Web and mobile apps, third party login |
| Client Credentials | Server to server, no user |
| Password | Legacy and learning; now discouraged for new systems |

OAuth2 is about how you get a token; **JWT is one possible format** of the token. They are not the same thing.

### What is a Bearer token

A **bearer token** is one where whoever carries it is accepted. It is sent in a header:

```
Authorization: Bearer <token>
```

Because possession is enough, it must travel only over HTTPS.

### How do you implement JWT login in FastAPI

The steps:

1. The client sends username and password as **form data** to `/token`.
2. The server verifies the password hash.
3. The server creates a signed JWT with an expiry time.
4. The client sends the token with every later request.
5. A dependency verifies it and loads the user.

```python
from datetime import datetime, timedelta, timezone
from typing import Annotated

import jwt
from fastapi import Depends, FastAPI, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from jwt.exceptions import InvalidTokenError
from pwdlib import PasswordHash

SECRET_KEY = "load-this-from-environment-at-least-32-bytes"
ALGORITHM = "HS256"

password_hash = PasswordHash.recommended()
DUMMY_HASH = password_hash.hash("dummy-password")
users = {"akash": {"username": "akash", "hashed": password_hash.hash("secret123")}}

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")
app = FastAPI()

@app.post("/token")
def login(form: Annotated[OAuth2PasswordRequestForm, Depends()]):
    user = users.get(form.username)
    # also verify for unknown users, so response time does not reveal usernames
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
    except InvalidTokenError:           # bad signature or expired
        raise error
    user = users.get(payload.get("sub"))
    if not user:
        raise error
    return user

@app.get("/me")
def me(user: Annotated[dict, Depends(get_current_user)]):
    return {"username": user["username"]}
```

`OAuth2PasswordBearer` only **takes the token out of the header** (and returns 401 if missing). Verifying it is your job. Form data needs `python-multipart`, which `fastapi[standard]` includes.

### What are access tokens and refresh tokens

| Access token | Refresh token |
| --- | --- |
| Short life, such as minutes | Long life, such as days |
| Sent with every API request | Used only to get a new access token |
| Usually not stored on the server | Stored (as a hash) so it can be cancelled |

This limits damage if an access token is stolen, without asking the user to log in again and again. **Rotation** means each refresh gives a new refresh token and cancels the old one.

### How do you logout with JWT

A signed token stays valid until it expires; the server cannot "take it back" by itself. Options: keep expiry short, cancel the refresh token, keep a **denylist** of token IDs (`jti` claim) in Redis, or store a `token_version` on the user and reject older versions.

### What are XSS and CSRF, and where should tokens be stored

- **XSS** (Cross-Site Scripting): an attacker's JavaScript runs inside your site and can read `localStorage`.
- **CSRF** (Cross-Site Request Forgery): another site makes the user's browser send a request to yours, and the browser attaches cookies automatically.

An `HttpOnly`, `Secure`, `SameSite` cookie cannot be read by JavaScript, but cookie login needs CSRF protection.

### What is SQL injection

It is an attack where user input becomes part of an SQL command. Never build SQL by joining strings.

```python
# Dangerous
db.execute(text(f"SELECT * FROM users WHERE email = '{email}'"))

# Safe: parameter is sent separately
db.execute(text("SELECT * FROM users WHERE email = :email"), {"email": email})
```

### How do you use API keys

An **API key** is a long secret string that identifies a calling **application**, mostly for server to server use.

```python
import secrets
from fastapi import Security
from fastapi.security import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-Key")

def check_key(key: Annotated[str, Security(api_key_header)]):
    if not secrets.compare_digest(key.encode(), settings.api_key.encode()):
        raise HTTPException(401, "Invalid API key")
```

`compare_digest` compares in constant time so attackers cannot guess from timing. Send keys in headers, not in URLs, because URLs are logged.

### What are OAuth2 scopes

A **scope** is a named permission inside a token, such as `items:read`. It gives finer control than one role.

```python
from fastapi import Security
from fastapi.security import SecurityScopes

def current_user(scopes: SecurityScopes,
                 token: Annotated[str, Depends(oauth2_scheme)]):
    payload = decode(token)                      # your JWT decode function
    granted = payload.get("scope", "").split()
    for needed in scopes.scopes:
        if needed not in granted:
            raise HTTPException(403, "Not enough permissions")
    return payload["sub"]

@app.get("/items")
def items(user: Annotated[str, Security(current_user, scopes=["items:read"])]):
    return {"user": user}
```

`Security()` works like `Depends()` and also declares the required scopes.

### What is RBAC and object level authorization

**RBAC** means Role Based Access Control: permissions depend on roles such as admin or user.

A role check is not enough. **Object level authorization** checks that this user may access **this particular record**. Without it, a user can change the ID in the URL and read someone else's data (called **IDOR**, Insecure Direct Object Reference).

```python
order = db.scalar(select(Order).where(Order.id == order_id,
                                      Order.owner_id == user.id))
if not order:
    raise HTTPException(404, "Order not found")
```

### What is CORS

**Full form:** Cross-Origin Resource Sharing.

An **origin** is scheme + domain + port. `http://localhost:3000` and `http://localhost:8000` are different origins.

Browsers follow the **same-origin policy**: JavaScript from one origin may not read responses from another. **CORS** is the way a server says "I allow these other origins", using response headers. Before some requests the browser first sends an `OPTIONS` request, called a **preflight**, to ask permission.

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

- With credentials (cookies, auth), list exact origins, not `*`.
- CORS is enforced by **browsers only**. curl and Postman ignore it, so it is **not** authentication.

### What is rate limiting

**Rate limiting** restricts how many requests a client may make in a time period. It protects against password guessing, abuse and overload. FastAPI has no built-in limiter; `slowapi` is a common library.

```python
from fastapi import Request
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.errors import RateLimitExceeded
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.get("/limited")
@limiter.limit("5/minute")          # must be below the route decorator
def limited(request: Request):      # the request parameter is required
    return {"ok": True}
```

| At proxy or API gateway | Inside the application |
| --- | --- |
| Blocks early and cheaply | Knows the user and plan |
| Good against floods by IP | Good for business limits |

With several workers, the counters must be in shared storage such as Redis.

### What is the security checklist

- HTTPS everywhere.
- Secrets in environment variables or a secret manager, never in Git.
- Validate input and limit its size.
- Parameterized queries or ORM.
- Response models to avoid data leaks.
- Ownership check on every object.
- Rate limit the login endpoint.
- Restrict allowed hosts (`TrustedHostMiddleware`) and origins.
- Never log passwords or tokens.
- Keep dependencies updated.

---

## 12. Middleware, Lifespan and Background Work

### What is middleware

Middleware is code that sits **between the server and your endpoints**. It runs **before every request** reaches the endpoint and **after every response** is produced.

```
request  ->  middleware  ->  endpoint
response <-  middleware  <-  endpoint
```

It is used for things that apply to the whole application: logging, timing, CORS, compression and security headers.

```python
import time
import uuid
from fastapi import Request

@app.middleware("http")
async def add_headers(request: Request, call_next):
    start = time.perf_counter()                 # before the endpoint
    request_id = str(uuid.uuid4())
    request.state.request_id = request_id

    response = await call_next(request)         # run the rest of the app

    response.headers["X-Request-ID"] = request_id     # after the endpoint
    response.headers["X-Process-Time"] = f"{time.perf_counter() - start:.4f}"
    return response
```

`call_next` passes the request onward and returns the response. A **request ID** lets you find all log lines of one request.

Built-in middleware: `CORSMiddleware`, `GZipMiddleware` (compression), `TrustedHostMiddleware`, `HTTPSRedirectMiddleware`.

### In which order does middleware run

Think of layers of an onion. The middleware added **last** is the **outermost**: it sees the request first and the response last.

### What is the difference between middleware and dependency

| Middleware | Dependency |
| --- | --- |
| Runs for every request | Runs only where declared |
| Sees raw request and response | Works with validated parameters |
| Cannot inject values into parameters | Injects values |
| Logging, timing, CORS | Login, database session, pagination |

Simple rule: needed by **every** request and independent of the endpoint → middleware. Needed by **some** endpoints or returns a value → dependency.

### What is pure ASGI middleware

`@app.middleware("http")` is built on Starlette's `BaseHTTPMiddleware`. It is easy but adds some overhead and has limits (for example with context variables). A **pure ASGI middleware** works directly with `scope`, `receive` and `send`.

```python
class AppNameMiddleware:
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

app.add_middleware(AppNameMiddleware)
```

### What is application lifespan

The **lifespan** is the whole life of the application, from startup to shutdown. Code here runs **once per process**, not once per request. It is used to open connection pools, load ML models and release them at the end.

There are two ways: **lifespan dependencies** (newest, section 8) and the **lifespan context manager** (very common).

A **context manager** is an object used with `with`, which does setup on entry and cleanup on exit.

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.model = load_model()     # startup: before serving requests
    yield                              # application runs here
    app.state.model = None             # shutdown: cleanup

app = FastAPI(lifespan=lifespan)

@app.get("/predict")
def predict(x: float, request: Request):
    return {"result": request.app.state.model(x)}
```

The older `@app.on_event("startup")` and `@app.on_event("shutdown")` are **deprecated**, and are skipped if you pass `lifespan=`.

### What are background tasks

A **background task** is work that runs **after the response has been sent**, so the user does not wait for it.

```python
from fastapi import BackgroundTasks

def send_email(to: str):
    ...

@app.post("/register", status_code=202)
def register(email: str, tasks: BackgroundTasks):
    tasks.add_task(send_email, email)      # not executed yet
    return {"message": "Registered"}       # sent first, then the email
```

Pass IDs or simple values to a task, not the request's database session. The task should open its own.

### What is a task queue, a broker and Celery

For heavy or important work, use a **task queue**.

- **Producer:** your API, which puts a job into the queue.
- **Broker:** the middleman that stores jobs, such as Redis or RabbitMQ.
- **Worker:** a separate process that takes jobs and runs them.

**Celery** is a popular Python task queue. Others are RQ, Dramatiq and Arq.

```python
from celery import Celery

celery = Celery("tasks", broker="redis://localhost:6379/0",
                backend="redis://localhost:6379/1")

@celery.task(autoretry_for=(ConnectionError,), retry_backoff=True, max_retries=5)
def make_report(report_id: int):
    ...

@app.post("/reports/{report_id}", status_code=202)
def start_report(report_id: int):
    job = make_report.delay(report_id)     # only queues the job
    return {"job_id": job.id}
```

| BackgroundTasks | Celery and similar |
| --- | --- |
| Same process as the API | Separate workers |
| No extra infrastructure | Needs a broker |
| Lost if the process stops | Can survive restarts when configured |
| No built-in retry | Retries and scheduling |
| Small jobs | Heavy or critical jobs |

A queued job may run more than once, so make it **idempotent**.

---

## 13. Files, Forms, Templates and Real Time

### What is form data

When an HTML form is submitted, the data is not sent as JSON. It uses one of two encodings:

- `application/x-www-form-urlencoded`: simple fields.
- `multipart/form-data`: fields and **files** together, sent in separate parts.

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
- An unticked HTML checkbox sends nothing, so give booleans a default of `False`.
- One endpoint cannot receive a JSON body and form data together, because a request body has one encoding.

### What is the difference between bytes and UploadFile

| `bytes` with `File()` | `UploadFile` |
| --- | --- |
| Whole file kept in memory | Memory first, moves to disk if large |
| Only for small files | Suitable for large files |
| Only the content | Also `filename`, `content_type`, `read()`, `seek()` |

### How do you upload files safely

```python
import os
import uuid
from fastapi import HTTPException, UploadFile

MAX_SIZE = 5 * 1024 * 1024      # 5 MB

@app.post("/upload")
def upload(file: UploadFile):
    if file.content_type not in {"image/png", "image/jpeg"}:
        raise HTTPException(415, "Only PNG or JPEG")
    name = f"{uuid.uuid4()}.bin"      # never trust the client's file name
    path = os.path.join("uploads", name)
    size = 0
    with open(path, "wb") as out:
        while chunk := file.file.read(1024 * 1024):   # 1 MB at a time
            size += len(chunk)
            if size > MAX_SIZE:
                break
            out.write(chunk)
    if size > MAX_SIZE:
        os.remove(path)
        raise HTTPException(413, "File too large")
    return {"stored_as": name, "size": size}
```

Why these steps: a client file name like `../../app.py` could overwrite files (**path traversal**); `content_type` is only the client's claim, so verify the content too; reading in chunks keeps memory low. The upload has already arrived when your function runs, so also limit body size at the proxy or with FastAPI's request body limit settings.

For several files use `files: list[UploadFile]`. For very large files give the client a **presigned URL** (a temporary upload link) so it uploads directly to object storage such as Amazon S3.

### What are static files

**Static files** are sent exactly as stored: CSS, JavaScript, images.

```python
from fastapi.staticfiles import StaticFiles

app.mount("/static", StaticFiles(directory="static"), name="static")
```

`mount` attaches another application under a path, so `/static/logo.png` serves `static/logo.png`.

### What are templates

A **template** is an HTML file with placeholders that the server fills with data. FastAPI commonly uses **Jinja2**. Producing HTML on the server is called **SSR** (Server-Side Rendering).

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

In `index.html`: `<h1>Hello {{ name }}</h1>`. Needs `jinja2`.

### What is a WebSocket

Normal HTTP works as **one request, one response**, and the client must start it. A chat app would have to keep asking "any new message?", which is called **polling** and wastes resources.

A **WebSocket** is a protocol giving **one long lived connection in which both sides can send messages at any time**. This is called **full duplex**. It begins as an HTTP request asking to "upgrade", called the **handshake**.

```python
from fastapi import WebSocket, WebSocketDisconnect

class Manager:
    def __init__(self):
        self.active: set[WebSocket] = set()

    async def connect(self, ws: WebSocket):
        await ws.accept()                    # complete the handshake
        self.active.add(ws)

    def disconnect(self, ws: WebSocket):
        self.active.discard(ws)

    async def broadcast(self, text: str):
        for ws in list(self.active):
            try:
                await ws.send_text(text)
            except Exception:                # dead connection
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

The manager's list lives in **one process**. With several workers or servers, share messages through Redis Pub/Sub (publish and subscribe) or a broker. Authenticate during the handshake, and check the `Origin` header if you use cookies, because CORS middleware does not protect WebSockets.

### How do you stream a response

**Streaming** sends the response piece by piece as it is produced, instead of building it fully in memory first.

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

Newer versions can stream **JSON Lines** (one JSON object per line) by using `yield` in the endpoint.

```python
from collections.abc import AsyncIterable

@app.get("/items/stream")
async def stream_items() -> AsyncIterable[Item]:
    for item in items:
        yield item
```

### What are Server-Sent Events

**Short form:** SSE.

SSE is a standard way for a server to push a **one way stream of events** to the client over ordinary HTTP. AI chat applications use it to show an answer word by word.

```python
import asyncio
from collections.abc import AsyncIterable
from fastapi.sse import EventSourceResponse, ServerSentEvent

@app.get("/events", response_class=EventSourceResponse)
async def events() -> AsyncIterable[ServerSentEvent]:
    for step in range(5):
        yield ServerSentEvent(data={"step": step}, event="progress")
        await asyncio.sleep(1)
```

| SSE | WebSocket |
| --- | --- |
| Server to client only | Both directions |
| Normal HTTP | Upgraded protocol |
| Browser reconnects automatically | You write reconnect logic |
| Text only | Text and binary |

---

## 14. Project Structure and Testing

### What is APIRouter

Putting every endpoint in `main.py` becomes unmanageable. An **APIRouter** is a group of related routes in its own file, which is then added to the application.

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

The final path is `/api/v1/users/{user_id}`. A router can also carry shared `dependencies` and `responses`.

### How do you structure a large project

```
app/
  main.py          # creates the app, includes routers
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

The idea is **separation of concerns**: each part has one job.

`Router (HTTP) -> Service (rules) -> Repository (queries) -> Database`

For example, "an order cannot be cancelled after shipping" belongs in a service, not in a router. Large teams often group by feature (`users/`, `orders/`). Small projects do not need every layer.

### How do you manage configuration

Database addresses and secret keys differ between your laptop and production, so they are **not written in code**. They are read from **environment variables** (values provided by the operating system to a program).

```python
from functools import lru_cache
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env")
    database_url: str          # required: startup fails if missing
    secret_key: str
    debug: bool = False

@lru_cache
def get_settings() -> Settings:
    return Settings()          # created only once
```

Install `pydantic-settings`. A `.env` file is a local file of `KEY=value` lines; never commit it.

### How do you version an API

When a change would break existing clients, publish a new version and keep the old one for a while.

| Way | Example |
| --- | --- |
| URL (most common) | `/api/v1/users` |
| Header | `X-API-Version: 2` |
| Query | `/users?version=2` |

Adding an optional response field is usually safe. Removing or renaming a field is **breaking**.

### What is a sub application

```python
admin = FastAPI()
app.mount("/admin", admin)
```

A mounted app is independent, with its own docs, middleware and lifespan. An included router is part of the main app. Old Flask or Django apps can also be mounted through a WSGI adapter such as `a2wsgi`, which helps migrate gradually.

### What is testing and what kinds are there

| Type | Tests |
| --- | --- |
| Unit | One function or class alone |
| Integration | Parts working together, such as API and database |
| End to end | A full user journey |

**pytest** is the common Python testing tool. It runs functions whose names start with `test_` and checks `assert` statements. A **fixture** is a reusable piece of test setup.

### What is TestClient

`TestClient` calls your application **inside the test**, without starting a server.

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_home():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "Hello FastAPI"}
```

It is built on an HTTP client library (`httpx2` in current versions, `httpx` in older ones).

To run startup and shutdown in a test, use it with `with`:

```python
with TestClient(app) as client:      # startup runs
    client.get("/")
# shutdown runs
```

### What are dependency overrides

In tests you do not want a real database, payment service or login. `app.dependency_overrides` **replaces one dependency with another**.

```python
import pytest

def fake_user():
    return {"username": "tester", "role": "admin"}

@pytest.fixture
def client():
    app.dependency_overrides[get_current_user] = fake_user
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()    # do not affect other tests
```

The key is the **original function itself**. This is one of the biggest benefits of dependency injection.

### How do you test with a database

```python
from sqlalchemy.pool import StaticPool

engine = create_engine("sqlite://", connect_args={"check_same_thread": False},
                       poolclass=StaticPool)     # keep one in-memory database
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

SQLite behaves differently from PostgreSQL, so run integration tests on the same database as production.

### How do you write async tests

```python
import pytest
from httpx2 import ASGITransport, AsyncClient

@pytest.mark.anyio
async def test_home_async():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        response = await ac.get("/")
    assert response.status_code == 200
```

`AsyncClient` does not run lifespan events by itself.

### How do you test WebSockets

```python
with client.websocket_connect("/ws/akash") as ws:
    ws.send_text("hi")
    assert ws.receive_text() == "akash: hi"
```

### What should you test

Success, validation errors (422), missing login (401), wrong role (403), another user's data (404), duplicates (409) and failure of external services.

**Mocking** means replacing a real object with a fake one whose behaviour you control.

---

## 15. Deployment and Production

### What is deployment

**Deployment** means putting the application on a server where real users can reach it, and keeping it running reliably. **Production** is that live environment.

### How do you run FastAPI in production

```bash
fastapi run app/main.py --workers 4
# or
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

Never use `--reload` in production. `--host 0.0.0.0` accepts connections from other machines.

### What are workers

A **worker** is a separate **process** running a copy of your application. Several workers use several CPU cores, and if one stops the others continue.

Because each has **its own memory**, in-memory caches, counters, WebSocket lists and loaded models are **not shared**. There is no single correct number of workers: load test and watch CPU and memory.

### What is Gunicorn and do you need it

**Gunicorn** (short for Green Unicorn) is a WSGI server and process manager. It can manage Uvicorn worker processes. It is no longer required, because Uvicorn can run multiple workers itself, but many teams still use it. The old `uvicorn.workers.UvicornWorker` is deprecated in favour of the `uvicorn-worker` package.

```bash
gunicorn app.main:app -w 4 -k uvicorn_worker.UvicornWorker
```

### What is Docker and how do you dockerize FastAPI

**Docker** packages an application together with its Python version and libraries into an **image**. A running image is a **container**. It then behaves the same on every machine.

A **Dockerfile** is the recipe for the image.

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

- Requirements are copied first so that Docker reuses that layer when only code changes.
- The list form of `CMD` lets the app receive shutdown signals.
- Running as a non-root user limits damage.
- Secrets are given at run time, never built into the image.

In **Kubernetes** (a system that runs and scales containers), usually run one process per container and increase the number of containers.

### What is a reverse proxy

A **reverse proxy** is a server placed in front of your application. Clients talk to it, and it forwards requests to your app. **Nginx**, Traefik and cloud load balancers are examples.

It handles HTTPS, spreads load across instances, limits request size, buffers slow clients and serves static files. Because the app then sees the proxy's address, enable proxy headers and trust only your proxy (`--proxy-headers`, `--forwarded-allow-ips`). For WebSockets and SSE, configure upgrades, timeouts and buffering.

### What is the difference between vertical and horizontal scaling

- **Vertical:** a bigger machine (more CPU and RAM).
- **Horizontal:** more machines or containers behind a **load balancer**, which distributes requests among them.

Horizontal scaling needs a **stateless** application: nothing important kept only in one process.

### What is CI/CD

**CI** (Continuous Integration) automatically tests every code change. **CD** (Continuous Delivery or Deployment) automatically releases tested code. A typical pipeline: lint, test, build image, run migrations, deploy.

### What are health checks

Endpoints that monitoring tools call to see whether the application is healthy.

```python
@app.get("/health/live")
def live():
    return {"status": "ok"}           # liveness: is the process alive

@app.get("/health/ready")
def ready(db: DB):
    db.execute(text("SELECT 1"))      # readiness: can it serve traffic
    return {"status": "ready"}
```

Do not check the database in the liveness check, or a database outage would restart every container.

### What is graceful shutdown

On stop, the server takes no new requests, finishes the current ones within a time limit, and then runs cleanup, so users do not see broken responses during a deployment.

### What are logging, metrics and tracing

These three are together called **observability**: understanding what a running system is doing.

- **Logs:** records of events. Include a request ID; exclude secrets.
- **Metrics:** numbers over time, such as request rate, error rate and latency.
- **Traces:** the path of one request through several services, often using **OpenTelemetry**, which newer FastAPI supports.

**Latency p95 = 200 ms** means 95% of requests finish within 200 ms. It shows slow cases better than an average.

```python
import logging
logger = logging.getLogger("app")

@app.exception_handler(Exception)
async def unexpected(request: Request, exc: Exception):
    logger.error("Unhandled error", exc_info=exc)     # details for you
    return JSONResponse(status_code=500,
                        content={"detail": "Internal server error"})   # not for client
```

### How do you improve performance

1. **Measure first** with tracing, load tests or a profiler such as `py-spy`.
2. Fix database problems: indexes, N+1, pagination.
3. Remove blocking calls from async code.
4. Reuse HTTP clients and connection pools.
5. Cache data that is read often.
6. Compress large responses.
7. Move heavy work to a task queue.
8. Scale out.

### What is caching

A **cache** is fast temporary storage for results that are expensive to produce. Reading again from memory is much quicker than repeating a database query. **Redis** is an in-memory data store often used as a shared cache.

```python
import json
import redis.asyncio as redis

cache = redis.from_url("redis://localhost:6379", decode_responses=True)

@app.get("/products/{pid}")
async def product(pid: int):
    key = f"product:{pid}"
    if hit := await cache.get(key):          # cache hit
        return json.loads(hit)
    data = await load_product(pid)           # cache miss: load from source
    await cache.set(key, json.dumps(data), ex=60)   # keep for 60 seconds
    return data
```

- This pattern is called **cache-aside**.
- **TTL** (Time To Live) is how long an entry stays.
- **Cache invalidation:** delete the entry when the data changes.
- Put the user ID in the key for private data.
- `lru_cache` works only inside one process and has no time expiry. (LRU means Least Recently Used.)
- **Cache stampede:** many requests miss at the same moment and all hit the database.

### Why should you pin versions

**Pinning** means fixing the version range of a library. FastAPI is still 0.x, so a new minor version can contain breaking changes.

```
fastapi[standard]>=0.168,<0.169
```

---

## 16. Internals and System Design

### What happens when a request comes to a FastAPI application

This question tests whether you can connect everything.

1. The client opens a connection; Uvicorn reads the HTTP request.
2. Uvicorn builds the ASGI `scope` and calls the application.
3. Middleware runs, outermost first.
4. The router matches the path and method (no match → 404, wrong method → 405).
5. Dependencies are solved, and parameters and body are validated (failure → 422).
6. Your function runs, on the event loop or in a thread.
7. The result is validated and filtered by the response model.
8. It is serialized to JSON.
9. The response passes back through middleware to Uvicorn and the client.
10. Background tasks and request scoped cleanup run.

### How does FastAPI read your function

When a route is registered, FastAPI **inspects the function signature** (names, type hints, defaults, `Annotated` data). Reading a program's own structure at run time is called **introspection**. From it FastAPI prepares the dependency tree and Pydantic schemas once, and only uses them for each request. This same information produces the OpenAPI document.

### How does Pydantic work internally

Pydantic converts a model's type hints into a **core schema**, a set of instructions. The Rust library `pydantic-core` follows these instructions to validate and serialize. The schema is built once, so validating each request is cheap.

`TypeAdapter` validates a type that is not a model. Create it once, not on every request.

```python
from pydantic import TypeAdapter

adapter = TypeAdapter(list[int])
adapter.validate_python(["1", "2"])      # [1, 2]
```

### What is the difference between a monolith and microservices

A **monolith** is one application containing all features, deployed together. **Microservices** are several small services, each owning one area and its data, communicating over the network.

| Monolith | Microservices |
| --- | --- |
| Simple to build, test and deploy | Scale and deploy separately |
| Fast internal calls | Network failures and delays |
| One database transaction | Data consistency is harder |

For a small team, a **modular monolith** (one deployment with clear internal modules) is usually the better start.

### How do microservices communicate

**Synchronous:** the caller waits for the answer, using HTTP or **gRPC** (a fast Remote Procedure Call framework by Google).

**Asynchronous:** the caller publishes a message to **Kafka**, **RabbitMQ** or a similar system and continues; others process it later.

Important ideas:

- **Timeout:** never wait forever.
- **Retry with backoff:** try again with increasing delay, only when repeating is safe.
- **Circuit breaker:** after repeated failures, stop calling the broken service for a while and fail fast.
- **Outbox pattern:** save the data and the message to be sent in the same transaction, then publish it afterwards, so messages are not lost.

### What is an API gateway

A single entry point in front of many services that does routing, authentication and rate limiting.

### How do you keep state between requests

HTTP is stateless and worker memory is temporary and private, so state must be stored outside.

| State | Where to keep it |
| --- | --- |
| Permanent data | Database |
| Sessions, rate limits, cache | Redis |
| Files | Object storage |
| User identity | Token or session cookie |
| Pools and models | Lifespan resources, per process |

### What is idempotency in a POST API

A client sends a payment, the network fails before the reply, and the client retries. Without protection, money is taken twice.

The solution: the client sends a unique **`Idempotency-Key`** header. The server saves it with the result. A repeat with the same key returns the saved result.

```python
@app.post("/payments", status_code=201)
def pay(data: PaymentIn, db: DB,
        idempotency_key: Annotated[str, Header()]):
    record = Payment(key=idempotency_key, amount=data.amount)
    db.add(record)
    try:
        db.commit()                      # the key column is UNIQUE
    except IntegrityError:
        db.rollback()
        return db.scalar(select(Payment).where(Payment.key == idempotency_key))
    return record
```

In production also tie the key to the user, compare the request data, store the status and pass the key to the payment provider.

### What is optimistic and pessimistic locking

Both stop two users from overwriting each other's changes.

- **Pessimistic:** lock the row first (`SELECT ... FOR UPDATE`); others wait.
- **Optimistic:** no lock; keep a `version` column and update only if the version is unchanged, otherwise return 409.

### What is the CAP theorem

In a distributed data system, when a **network partition** happens (parts cannot reach each other), you must choose between **Consistency** (everyone sees the latest data) and **Availability** (every request gets an answer). The letters stand for Consistency, Availability, Partition tolerance.

### How is FastAPI used for machine learning and AI

- Load the model once at startup.
- Define input and output with Pydantic.
- Keep heavy inference off the event loop.
- Stream generated text with SSE.
- Set timeouts and limit concurrency.
- For long jobs return 202 with a job ID.

### What is GraphQL and can FastAPI use it

**GraphQL** is a query language for APIs where the client asks for exactly the fields it needs from one endpoint. FastAPI can use it through libraries such as **Strawberry**.

---

## 17. Scenario Based Questions

Use this pattern: **clarify, measure, find the cause, fix, verify.**

### Your API becomes slow under load. What will you do

"First I find **where** time is spent: latency per endpoint, CPU, memory, database query time and waiting time for a pool connection. If CPU is high, something is computing too much, so I profile it and move heavy work to separate processes. If CPU is low but latency is high, requests are waiting, usually on the database or an external API, so I check indexes, N+1 queries and timeouts. If all endpoints slow down together, I look for a blocking call inside `async def`. After the fix I run the same load test to confirm."

### One endpoint makes the whole application hang

"This usually means the event loop is blocked. I search `async def` code for `time.sleep`, `requests`, a synchronous database call or a heavy loop. I replace it with an async library, move it to a thread pool, or change the endpoint to `def`."

### Database connections get exhausted

"Connections are being held too long or there are too many for the database. I check that sessions are closed with `yield`, look for slow queries and for sessions kept open while calling external APIs, and calculate instances × workers × pool size against the database limit."

### Users randomly get 401

"Random failures suggest a difference between servers or time: token expiry, different secret keys on different instances, unsynchronised clocks, or a key being rotated. I log the failure reason, never the token, and compare by instance."

### Validation is not catching bad input

"I check whether the parameter is typed as `dict` or `Any`, whether the field is nullable or has a default, whether unknown fields are silently ignored (`extra='forbid'` fixes that), and whether lax mode converts the value (use strict mode)."

### The frontend shows a CORS error

"I compare the exact origin, including the port, with the allowed list, then check allowed methods, headers and credentials. I also check server logs, because a server error can show up in the browser as a CORS error."

### Large uploads crash the service

"Probably the whole file is read into memory. I use `UploadFile` and read in chunks, enforce size limits at the proxy, and for very large files use presigned URLs."

### A report takes two minutes to generate

"I should not keep the HTTP request open. I return `202 Accepted` with a job ID, a worker generates the report, and the client checks `GET /jobs/{id}`."

### A counter gives different values on each request

"Each worker process has its own memory. I move the counter to Redis or the database. Even within one process, `def` endpoints run in several threads, so shared data needs a lock."

### The application broke after upgrading

"I read the release notes and pin versions. Recent FastAPI changes include dropping Pydantic v1 and Python 3.10, strict Content-Type checking and changes in form handling."

### Tell me about a difficult problem you solved

Use **STAR**: Situation, Task, Action, Result. Use a real example from your own work or project, with numbers if you have them. Interviewers ask follow-up questions, so never invent one.

---

## 18. Coding Practice

Common live coding tasks: CRUD for todos, JWT login, pagination and filtering, file upload, timing middleware, and a test with a dependency override.

### Sample complete CRUD without a database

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

todos: dict[UUID, Todo] = {}        # temporary storage, lost on restart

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
    changes = data.model_dump(exclude_unset=True, exclude_none=True)
    todos[todo_id] = Todo.model_validate(current.model_dump() | changes)
    return todos[todo_id]

@app.delete("/todos/{todo_id}", status_code=204)
async def delete(todo_id: UUID):
    find(todo_id)
    del todos[todo_id]
```

How to explain it: three models separate create, update and output; `find` avoids repeating the 404 check; PATCH changes only the fields sent; status codes follow REST. `async def` is safe here because nothing blocks.

### Portfolio project

Build an **Order Management API** with JWT login, roles, PostgreSQL, Alembic, pagination, ownership checks, one background job, Redis caching, tests and Docker. Then most answers come from your own experience.

---

## 19. Outdated Answers to Avoid

| Old answer | Current answer |
| --- | --- |
| `@app.on_event("startup")` | Lifespan dependency or `lifespan=` |
| `@validator`, `class Config`, `.dict()` | `@field_validator`, `model_config`, `.model_dump()` |
| `orm_mode = True` | `from_attributes=True` |
| `passlib` for new projects | `pwdlib` with Argon2 |
| `datetime.utcnow()` | `datetime.now(timezone.utc)` |
| `aioredis` package | `redis.asyncio` |
| `Motor` for MongoDB | PyMongo `AsyncMongoClient` |
| `uvicorn.workers.UvicornWorker` | `uvicorn --workers`, `fastapi run` or `uvicorn-worker` |
| `ORJSONResponse` for speed | Response model or return type |
| `q: str = Query(...)` | `q: Annotated[str, Query()]` |
| "def endpoints run one at a time" | They run concurrently in a thread pool |
| "async is always faster" | It helps only with waiting |
| "FastAPI supports Python 3.8" | Current versions need Python 3.11+ |

---

## 20. Full Forms and Revision

### Full forms

| Short | Full form |
| --- | --- |
| ACID | Atomicity, Consistency, Isolation, Durability |
| API | Application Programming Interface |
| ASGI | Asynchronous Server Gateway Interface |
| CD | Continuous Delivery or Deployment |
| CGI | Common Gateway Interface |
| CI | Continuous Integration |
| CLI | Command Line Interface |
| CORS | Cross-Origin Resource Sharing |
| CPU | Central Processing Unit |
| CRUD | Create, Read, Update, Delete |
| CSRF | Cross-Site Request Forgery |
| DI | Dependency Injection |
| GIL | Global Interpreter Lock |
| HTTP | HyperText Transfer Protocol |
| HTTPS | HyperText Transfer Protocol Secure |
| IDOR | Insecure Direct Object Reference |
| I/O | Input / Output |
| IoC | Inversion of Control |
| JSON | JavaScript Object Notation |
| JWT | JSON Web Token |
| OAuth | Open Authorization |
| ODM | Object Document Mapper |
| ORM | Object Relational Mapper |
| PKCE | Proof Key for Code Exchange |
| RBAC | Role Based Access Control |
| REST | Representational State Transfer |
| SDK | Software Development Kit |
| SQL | Structured Query Language |
| SSE | Server-Sent Events |
| TLS | Transport Layer Security |
| TTL | Time To Live |
| URL | Uniform Resource Locator |
| UUID | Universally Unique Identifier |
| WSGI | Web Server Gateway Interface |
| XSS | Cross-Site Scripting |

### Quick revision

| Topic | One line |
| --- | --- |
| FastAPI | Starlette + Pydantic + type hints |
| Uvicorn | ASGI server that runs the app |
| Path parameter | Identifies a resource |
| Query parameter | Filters or modifies |
| Response model | Validates, filters, documents output |
| 422 | Request validation failed |
| `Depends` | Supplies what a function needs |
| `yield` dependency | Setup and cleanup |
| `async def` | Event loop, non-blocking code only |
| `def` | Thread pool |
| Middleware | Around every request |
| Lifespan | Startup and shutdown |
| JWT | Signed, not encrypted |
| CORS | Browser rule, not authentication |
| Workers | Separate processes, separate memory |

### How to introduce FastAPI in 30 seconds

"FastAPI is a Python framework for building APIs. It uses type hints and Pydantic to validate requests and filter responses, generates OpenAPI documentation automatically, and runs on ASGI, so it handles many I/O-bound requests well. Its dependency injection keeps authentication, database sessions and testing clean."

### Study plan

| Level | Read | Practise |
| --- | --- | --- |
| Fresher | Sections 1 to 8 | Todo CRUD with validation |
| 1 to 3 years | Sections 8 to 15 | JWT login, database, tests, Docker |
| 3+ years | Sections 9, 10, 11, 15, 16, 17 | Explain failures, scaling and trade-offs aloud |

---

## References

- [FastAPI official documentation](https://fastapi.tiangolo.com/)
- [FastAPI release notes](https://fastapi.tiangolo.com/release-notes/)
- [GeeksforGeeks: FastAPI Interview Questions](https://www.geeksforgeeks.org/python/fastapi-interview-questions-and-answers/)
- [InterviewBit: FastAPI Interview Questions](https://www.interviewbit.com/fastapi-interview-questions-answers/)
- [DataCamp: FastAPI Interview Questions](https://www.datacamp.com/blog/fastapi-interview-questions)
- [TechPrep: FastAPI Interview Questions](https://www.techprep.app/blog/fastapi-interview-questions)
- [AliRezaei-Code: FastAPI Interview Questions](https://github.com/AliRezaei-Code/FastAPI-interview-questions)
