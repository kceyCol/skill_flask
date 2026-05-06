# Flask — Padrões para API REST

## Estrutura básica de API

```python
from flask import Flask, jsonify, request, abort
from functools import wraps

app = Flask(__name__)

# Decorator de autenticação simples
def require_token(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        token = request.headers.get("Authorization", "").replace("Bearer ", "")
        if token != app.config["API_TOKEN"]:
            abort(401)
        return f(*args, **kwargs)
    return decorated
```

## CRUD completo com Blueprint

```python
# api/products.py
from flask import Blueprint, jsonify, request, abort

bp = Blueprint("products", __name__, url_prefix="/api/products")

# Simula banco de dados
products = {}
next_id = 1

@bp.get("/")
def list_products():
    return jsonify(list(products.values()))

@bp.post("/")
def create_product():
    global next_id
    data = request.get_json(force=True)
    if not data or "name" not in data:
        abort(400, "Campo 'name' obrigatório")
    product = {"id": next_id, "name": data["name"], "price": data.get("price", 0)}
    products[next_id] = product
    next_id += 1
    return jsonify(product), 201

@bp.get("/<int:product_id>")
def get_product(product_id):
    product = products.get(product_id)
    if not product:
        abort(404, f"Produto {product_id} não encontrado")
    return jsonify(product)

@bp.put("/<int:product_id>")
def update_product(product_id):
    if product_id not in products:
        abort(404)
    data = request.get_json(force=True)
    products[product_id].update(data)
    return jsonify(products[product_id])

@bp.delete("/<int:product_id>")
def delete_product(product_id):
    if product_id not in products:
        abort(404)
    del products[product_id]
    return "", 204
```

## Tratamento de erros JSON para APIs

```python
from werkzeug.exceptions import HTTPException

@app.errorhandler(HTTPException)
def handle_exception(e):
    return jsonify({
        "code": e.code,
        "name": e.name,
        "description": e.description,
    }), e.code

@app.errorhandler(Exception)
def handle_generic(e):
    app.logger.exception(e)
    return jsonify({"code": 500, "name": "Internal Server Error"}), 500
```

## Paginação

```python
@bp.get("/")
def list_items():
    page = request.args.get("page", 1, type=int)
    per_page = request.args.get("per_page", 20, type=int)
    per_page = min(per_page, 100)  # limite máximo
    
    # Com SQLAlchemy:
    # pagination = Item.query.paginate(page=page, per_page=per_page)
    # return jsonify({
    #     "items": [i.to_dict() for i in pagination.items],
    #     "total": pagination.total,
    #     "pages": pagination.pages,
    #     "page": page,
    # })
    
    all_items = list(items.values())
    start = (page - 1) * per_page
    return jsonify({
        "items": all_items[start:start + per_page],
        "total": len(all_items),
        "page": page,
        "per_page": per_page,
    })
```

## CORS para APIs públicas

```bash
pip install flask-cors
```

```python
from flask_cors import CORS

app = Flask(__name__)
CORS(app)                              # permite todas as origens
CORS(app, origins=["https://meusite.com"])   # restrito
```

## Validação com Marshmallow

```bash
pip install flask-marshmallow marshmallow
```

```python
from marshmallow import Schema, fields, ValidationError

class ProductSchema(Schema):
    name = fields.Str(required=True, validate=lambda x: len(x) > 0)
    price = fields.Float(load_default=0.0)

schema = ProductSchema()

@bp.post("/")
def create():
    try:
        data = schema.load(request.get_json())
    except ValidationError as err:
        return jsonify({"errors": err.messages}), 422
    # ... criar produto
```

## Autenticação JWT (Flask-JWT-Extended)

```bash
pip install flask-jwt-extended
```

```python
from flask_jwt_extended import (
    JWTManager, create_access_token,
    jwt_required, get_jwt_identity
)

app.config["JWT_SECRET_KEY"] = "super-secret"
jwt = JWTManager(app)

@app.post("/auth/login")
def login():
    username = request.json.get("username")
    password = request.json.get("password")
    # verificar credenciais...
    token = create_access_token(identity=username)
    return jsonify(access_token=token)

@app.get("/protected")
@jwt_required()
def protected():
    current_user = get_jwt_identity()
    return jsonify(user=current_user)
```
