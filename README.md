# NoxWeb

> Lightweight web framework for the [Nox](https://github.com/devnexe/nox) programming language.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Nox](https://img.shields.io/badge/nox-0.1.0%2B-purple.svg)](https://github.com/devnexe/nox)

---

## What is NoxWeb?

**NoxWeb** is a minimal, expressive HTTP framework for Nox — inspired by Flask and Express. Define routes, serve static files, render templates, and split your app into blueprints with just a few lines of code.

```nox
import NoxWeb as web

app = web.web()

app.get("/", define(req):
    result web.text("Hello, Nox!")
)

app.run(8080)
```

---

## Installation

```bash
nox package install NoxWeb
```

**Requirements:**
- Nox `0.1.0+`
- Built-in `http` and `fs` modules

---

## Quick Start

### Hello World

```nox
import NoxWeb as web

app = web.web()

app.get("/", define(req):
    result web.text("Hello, world!")
)

app.run(8080)
```

### JSON API

```nox
app.get("/api/status", define(req):
    result web.json({"status": "ok", "version": "1.0"})
)
```

### HTML Response

```nox
app.get("/about", define(req):
    result web.html("<h1>About</h1><p>Built with NoxWeb.</p>")
)
```

---

## API Reference

### `web()`

Creates and returns a new `Web` application instance.

```nox
app = web.web()
```

---

### `Web`

#### Routing

```nox
app.get(path, handler)
app.post(path, handler)
app.route(method, path, handler)
```

Handlers receive a request object and must return a response tuple.

```nox
app.get("/hello", define(req):
    result web.text("Hi!")
)
```

Routes can also be registered as decorators (handler omitted):

```nox
app.get("/ping")(define(req):
    result web.text("pong")
)
```

#### Configuration

| Method | Description |
|--------|-------------|
| `app.static(path)` | Set the static files directory (default: `"static"`) |
| `app.templates(path)` | Set the templates directory (default: `"templates"`) |
| `app.log(on=true)` | Enable or disable request logging |

#### Blueprints

```nox
app.register(blueprint, prefix="")
```

Register a `Blueprint` under an optional URL prefix.

#### Running

```nox
app.run(port=8080)
```

Starts the HTTP server on the given port.

---

### `Blueprint`

Split large apps into modular route groups:

```nox
api = web.blueprint()

api.get("/users", define(req):
    result web.json({"users": []})
)

api.post("/users", define(req):
    result web.json({"created": true}, 201)
)

app = web.web()
app.register(api, prefix="/api")
app.run(8080)
```

---

### Response Helpers

| Helper | Description |
|--------|-------------|
| `web.text(body, status=200)` | Plain text response |
| `web.json(data, status=200)` | JSON response |
| `web.html(body, status=200)` | HTML response with correct `Content-Type` |
| `web.response(body, status=200, headers={})` | Custom response with arbitrary headers |
| `web.render_template(name, data={})` | Render a template file with variable substitution |

All helpers return a tuple consumed by NoxWeb's internal HTTP server.

---

### `render_template(name, data={})`

Loads a file from the templates directory and replaces `{{key}}` placeholders:

```nox
# templates/index.html
# <h1>Hello, {{name}}!</h1>

app.get("/", define(req):
    result web.render_template("index.html", {"name": "DevNexe"})
)
```

Template paths can be absolute (starting with `/`) or relative to the configured templates directory.

---

## Project Layout

```
my-app/
├── .nxinfo
├── main.nox
├── routes/
│   ├── api.nox
│   └── pages.nox
├── static/
│   ├── style.css
│   └── app.js
└── templates/
    ├── index.html
    └── about.html
```

---

## Full Example: Mini REST API

```nox
import NoxWeb as web

app = web.web()

users = [
    {"id": 1, "name": "Alice"},
    {"id": 2, "name": "Bob"},
]

app.get("/users", define(req):
    result web.json(users)
)

app.get("/users/1", define(req):
    result web.json(users[0])
)

app.post("/users", define(req):
    result web.json({"id": 3, "name": "Charlie"}, 201)
)

app.log(true).run(3000)
```

---

## Full Example: Blueprint App

```nox
import NoxWeb as web

auth = web.blueprint()

auth.get("/login", define(req):
    result web.html("<form method='post'><input name='pass'><button>Login</button></form>")
)

auth.post("/login", define(req):
    result web.json({"token": "abc123"})
)

app = web.web()
app.register(auth, prefix="/auth")

app.get("/", define(req):
    result web.render_template("index.html", {"title": "Home"})
)

app.run(8080)
```

---

## License

MIT © DevNexe
