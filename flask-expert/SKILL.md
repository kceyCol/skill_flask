---
name: flask-expert
description: >
  Especialista em Flask 3.x para Python. Use esta skill SEMPRE que o usuário mencionar Flask,
  WSGI, rotas Python, blueprints, Jinja2, API REST com Python, servidor web Python, ou pedir
  para criar/depurar/estruturar/explicar qualquer aplicação web com Flask — mesmo que a
  pergunta seja simples como "como faço uma rota no Flask" ou "como organizo meu projeto Flask".
  Ative também quando o usuário colar código Python com `from flask import` ou `@app.route`,
  ou quando pedir deploy de app Flask, testes com pytest/test_client, middleware WSGI,
  extensões como Flask-SQLAlchemy, Flask-Login, Flask-WTF, ou Flask-Migrate.
  Esta skill cobre: estrutura de projeto, rotas, blueprints, templates Jinja2, request/response,
  sessões, tratamento de erros, CLI, testes, segurança e deploy em produção.
---

# Flask Expert (v3.1.x)

Flask é um micro-framework WSGI para Python — leve, extensível e fácil de começar.
Depende de: **Werkzeug** (WSGI toolkit), **Jinja2** (templates), **Click** (CLI).

---

## Instalação rápida

```bash
python -m venv .venv
source .venv/bin/activate        # Linux/macOS
.venv\Scripts\activate           # Windows
pip install flask
```

---

## Estrutura de projeto recomendada

**App simples (módulo único):**
```
myapp/
├── app.py          # ou wsgi.py (auto-detectado pelo Flask)
├── static/
│   └── style.css
└── templates/
    └── index.html
```

**App maior (pacote com Application Factory):**
```
myapp/
├── myapp/
│   ├── __init__.py      # create_app() aqui
│   ├── models.py
│   ├── auth/
│   │   ├── __init__.py
│   │   └── views.py     # Blueprint
│   ├── static/
│   └── templates/
├── tests/
│   └── test_app.py
├── instance/
│   └── config.py        # segredos fora do versionamento
└── pyproject.toml
```

---

## App mínimo

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def index():
    return "<h1>Hello, Flask!</h1>"
```

Executar:
```bash
flask --app app run              # dev server
flask --app app run --debug      # com hot-reload e debugger
flask --app app run --host=0.0.0.0  # visível na rede
```

> ⚠️ Nunca use `app.run(debug=True)` em produção. Use Gunicorn/uWSGI.

---

## Roteamento

```python
@app.route("/user/<username>")            # string (padrão)
@app.route("/post/<int:post_id>")         # int
@app.route("/price/<float:value>")        # float
@app.route("/files/<path:subpath>")       # aceita barras
@app.route("/item/<uuid:item_id>")        # UUID

# HTTP methods
@app.route("/login", methods=["GET", "POST"])
# ou atalhos:
@app.get("/login")
@app.post("/login")
```

**Construir URLs:**
```python
from flask import url_for
url_for("index")                     # "/"
url_for("profile", username="ana")  # "/user/ana"
url_for("static", filename="style.css")
```

---

## Request & Response

```python
from flask import request, jsonify, make_response, redirect, abort

# Dados da requisição
request.method          # "GET", "POST", ...
request.form["campo"]   # form data (POST)
request.args.get("q")   # query string
request.json            # body JSON (Content-Type: application/json)
request.files["foto"]   # upload de arquivo
request.headers["Authorization"]

# Respostas
return "texto"                                  # 200 text/html
return jsonify({"ok": True})                    # 200 JSON
return jsonify(data), 201                       # status custom
return redirect(url_for("index"))               # 302
abort(404)                                      # lança HTTPException

resp = make_response(render_template("page.html"))
resp.headers["X-Custom"] = "valor"
resp.set_cookie("user_id", "123")
return resp
```

---

## Templates Jinja2

Estrutura de pastas: `templates/` ao lado do módulo ou dentro do pacote.

```python
from flask import render_template

@app.route("/hello/<name>")
def hello(name):
    return render_template("hello.html", name=name)
```

`templates/hello.html`:
```html
<!doctype html>
{% extends "base.html" %}
{% block title %}Olá{% endblock %}
{% block content %}
  <h1>Olá, {{ name }}!</h1>
  {% if name == "admin" %}
    <p><a href="{{ url_for('admin') }}">Painel</a></p>
  {% endif %}
{% endblock %}
```

> Autoescaping ativado por padrão para `.html`, `.htm`, `.xml`, `.xhtml`.
> Use `{{ valor | safe }}` apenas para HTML confiável.

---

## Application Factory (padrão recomendado)

```python
# myapp/__init__.py
from flask import Flask

def create_app(config=None):
    app = Flask(__name__, instance_relative_config=True)
    app.config.from_mapping(SECRET_KEY="dev", DATABASE="myapp.db")
    
    if config:
        app.config.from_mapping(config)
    else:
        app.config.from_pyfile("config.py", silent=True)
    
    # Registrar blueprints
    from .auth import bp as auth_bp
    app.register_blueprint(auth_bp, url_prefix="/auth")
    
    # Registrar extensões
    from .extensions import db
    db.init_app(app)
    
    return app
```

---

## Blueprints

```python
# myapp/auth/__init__.py
from flask import Blueprint

bp = Blueprint("auth", __name__, url_prefix="/auth")

from . import views  # importa as rotas

# myapp/auth/views.py
from . import bp
from flask import render_template, redirect, url_for, session

@bp.route("/login", methods=["GET", "POST"])
def login():
    ...

@bp.route("/logout")
def logout():
    session.clear()
    return redirect(url_for("index"))
```

---

## Configuração

```python
app.config["SECRET_KEY"] = "chave-secreta"    # obrigatório para sessões
app.config["DEBUG"] = False
app.config["TESTING"] = False
app.config["DATABASE_URI"] = "sqlite:///app.db"

# De arquivo
app.config.from_pyfile("instance/config.py")

# De variável de ambiente
app.config.from_prefixed_env(prefix="FLASK")
# FLASK_SECRET_KEY=... → app.config["SECRET_KEY"]
```

---

## Tratamento de erros

```python
from flask import jsonify

@app.errorhandler(404)
def not_found(e):
    return render_template("404.html"), 404

@app.errorhandler(500)
def server_error(e):
    return jsonify(error=str(e)), 500

# Para APIs REST: retornar JSON em todos os erros HTTP
from werkzeug.exceptions import HTTPException
import json

@app.errorhandler(HTTPException)
def handle_http_error(e):
    return jsonify(code=e.code, name=e.name, description=e.description), e.code
```

---

## Sessões

```python
from flask import session

app.secret_key = "chave-segura"   # obrigatório

session["user_id"] = user.id
session.get("user_id")
session.pop("user_id", None)
session.clear()
```

---

## Testes

```python
# tests/test_app.py
import pytest
from myapp import create_app

@pytest.fixture
def app():
    app = create_app({"TESTING": True, "DATABASE": ":memory:"})
    yield app

@pytest.fixture
def client(app):
    return app.test_client()

def test_index(client):
    response = client.get("/")
    assert response.status_code == 200

def test_login_post(client):
    response = client.post("/auth/login", data={"username": "ana", "password": "123"})
    assert response.status_code == 302  # redirect após login
```

---

## Deploy em produção

**Gunicorn (recomendado):**
```bash
pip install gunicorn
gunicorn "myapp:create_app()" -w 4 -b 0.0.0.0:8000
```

**uWSGI:**
```bash
uwsgi --http 0.0.0.0:8000 --master -p 4 -w "myapp:create_app()"
```

**Nginx como proxy reverso:**
```nginx
location / {
    proxy_pass http://127.0.0.1:8000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

> Nunca exponha o servidor de desenvolvimento (`flask run`) diretamente.

---

## Segurança (checklist)

- `SECRET_KEY` forte e fora do código (use variável de ambiente)
- CSRF: use **Flask-WTF** para formulários
- XSS: Jinja2 já escapa automaticamente; não use `| safe` com dados do usuário
- SQL Injection: use ORM (SQLAlchemy) ou queries parametrizadas
- Uploads: valide extensão + use `werkzeug.utils.secure_filename`
- HTTPS em produção (TLS no Nginx/Caddy)
- Headers de segurança: use extensão **Flask-Talisman**

---

## Extensões populares

| Extensão | Função |
|---|---|
| Flask-SQLAlchemy | ORM com SQLAlchemy |
| Flask-Migrate | Migrações de banco (Alembic) |
| Flask-Login | Autenticação de usuários |
| Flask-WTF | Formulários + CSRF |
| Flask-Mail | Envio de e-mail |
| Flask-Marshmallow | Serialização/validação |
| Flask-CORS | Cross-Origin Resource Sharing |
| Flask-Talisman | Headers de segurança HTTP |
| Flask-Caching | Cache (Redis/Memcached) |
| Celery | Tarefas em background |

---

## Referências detalhadas

Para tópicos avançados, leia os arquivos em `references/`:

- `references/blueprints.md` — blueprints aninhados, recursos, URL building
- `references/api-rest.md` — padrões para APIs REST com Flask
- `references/cli.md` — comandos custom com Click
- `references/async.md` — `async`/`await` com Flask e Quart

Documentação oficial: https://flask.palletsprojects.com/en/stable/
