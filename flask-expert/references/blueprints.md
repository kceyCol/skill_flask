# Flask — Blueprints Avançados

## Conceito

Blueprints organizam um conjunto de rotas, templates e arquivos estáticos em módulos reutilizáveis. São registrados na app principal com `register_blueprint()`.

## Blueprint com recursos próprios

```python
# shop/bp.py
from flask import Blueprint

bp = Blueprint(
    "shop",
    __name__,
    url_prefix="/shop",
    template_folder="templates",   # shop/templates/
    static_folder="static",        # shop/static/
    static_url_path="/shop/static",
)
```

## Blueprints aninhados (Flask 2.0+)

```python
parent = Blueprint("parent", __name__, url_prefix="/parent")
child = Blueprint("child", __name__, url_prefix="/child")

@child.get("/")
def child_index():
    return "child index"

parent.register_blueprint(child)
app.register_blueprint(parent)
# URL final: /parent/child/
```

## URL building entre blueprints

```python
# Dentro de um blueprint chamado "auth":
url_for("auth.login")         # rota "login" no blueprint "auth"
url_for(".logout")            # rota no mesmo blueprint atual
url_for("main.index")         # rota em outro blueprint "main"
```

## Before/after request por blueprint

```python
@bp.before_request
def load_user():
    g.user = get_current_user()

@bp.after_request
def add_header(response):
    response.headers["X-Blueprint"] = "auth"
    return response
```

## Error handlers por blueprint

```python
@bp.errorhandler(404)
def not_found(e):
    return render_template("auth/404.html"), 404
```

> ⚠️ Error handlers de blueprint só capturam erros **originados dentro** daquele blueprint.
> Para erros globais, registre no `app`.

## Estrutura de projeto multi-blueprint

```
myapp/
├── myapp/
│   ├── __init__.py         # create_app()
│   ├── extensions.py       # db = SQLAlchemy(), etc.
│   ├── auth/
│   │   ├── __init__.py     # bp = Blueprint(...)
│   │   ├── views.py
│   │   ├── models.py
│   │   └── templates/auth/
│   ├── shop/
│   │   ├── __init__.py
│   │   ├── views.py
│   │   ├── models.py
│   │   └── templates/shop/
│   └── templates/
│       └── base.html
```

`myapp/__init__.py`:
```python
def create_app():
    app = Flask(__name__)
    
    from .extensions import db
    db.init_app(app)
    
    from .auth import bp as auth_bp
    app.register_blueprint(auth_bp)
    
    from .shop import bp as shop_bp
    app.register_blueprint(shop_bp, url_prefix="/shop")
    
    return app
```
