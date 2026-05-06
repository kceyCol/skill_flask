# Flask — async/await e Tarefas em Background

## async no Flask (requer Python 3.7+)

```bash
pip install flask[async]   # instala asgiref
```

```python
@app.route("/data")
async def get_data():
    data = await fetch_from_api()
    return jsonify(data)
```

> ⚠️ Flask usa WSGI (síncrono). Suporte a `async` é via thread pool —
> não é tão eficiente quanto Quart (ASGI nativo). Use async no Flask
> apenas para chamadas I/O ocasionais, não para alta concorrência.

## Quando usar Quart em vez de Flask

Use **Quart** (drop-in replacement ASGI) quando:
- A maioria das rotas é `async`
- Precisa de WebSockets nativos
- Integração com bibliotecas `asyncio` (aiohttp, asyncpg, etc.)

```bash
pip install quart
```

```python
from quart import Quart, jsonify

app = Quart(__name__)

@app.route("/")
async def index():
    return await render_template("index.html")
```

A API é quase idêntica ao Flask.

## Tarefas em background com Celery

```bash
pip install celery redis
```

`tasks.py`:
```python
from celery import Celery

def make_celery(app):
    celery = Celery(
        app.import_name,
        backend=app.config["CELERY_RESULT_BACKEND"],
        broker=app.config["CELERY_BROKER_URL"],
    )
    celery.conf.update(app.config)
    
    class ContextTask(celery.Task):
        def __call__(self, *args, **kwargs):
            with app.app_context():
                return self.run(*args, **kwargs)
    
    celery.Task = ContextTask
    return celery

# No create_app():
# celery = make_celery(app)

@celery.task
def send_email_async(to, subject, body):
    # enviar e-mail sem bloquear a request
    pass
```

Chamar a task:
```python
@app.post("/send")
def send():
    send_email_async.delay("user@example.com", "Bem-vindo!", "...")
    return jsonify({"status": "queued"})
```

Iniciar worker:
```bash
celery -A myapp.tasks worker --loglevel=info
```

## Tarefas simples com threading (sem Celery)

```python
import threading

def background_task(app, user_id):
    with app.app_context():
        # acessa banco, envia e-mail, etc.
        process_user(user_id)

@app.post("/process")
def process():
    thread = threading.Thread(
        target=background_task, 
        args=(app._get_current_object(), current_user.id)
    )
    thread.daemon = True
    thread.start()
    return jsonify({"status": "processing"})
```

> Use threading apenas para tarefas rápidas e não críticas.
> Para produção, prefira Celery + Redis/RabbitMQ.
