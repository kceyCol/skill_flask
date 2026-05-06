# Flask — CLI com Click

## Comandos customizados

```python
import click
from flask import Flask

app = Flask(__name__)

@app.cli.command("create-db")
def create_db():
    """Cria as tabelas do banco de dados."""
    from myapp.extensions import db
    db.create_all()
    click.echo("Banco criado com sucesso.")

@app.cli.command("seed-db")
@click.option("--count", default=10, help="Número de registros")
def seed_db(count):
    """Popula o banco com dados de teste."""
    for i in range(count):
        # inserir registros...
        pass
    click.echo(f"{count} registros inseridos.")
```

Executar:
```bash
flask --app myapp create-db
flask --app myapp seed-db --count 50
```

## Grupos de comandos

```python
@app.cli.group()
def user():
    """Comandos de gerenciamento de usuários."""
    pass

@user.command("create")
@click.argument("email")
@click.password_option()
def create_user(email, password):
    """Cria um novo usuário."""
    # ...
    click.echo(f"Usuário {email} criado.")

@user.command("delete")
@click.argument("email")
def delete_user(email):
    """Remove um usuário."""
    # ...
```

```bash
flask user create usuario@example.com
flask user delete usuario@example.com
```

## Usando .env com Flask

```bash
pip install python-dotenv
```

Arquivo `.env`:
```
FLASK_APP=myapp
FLASK_DEBUG=1
SECRET_KEY=minha-chave
DATABASE_URL=postgresql://...
```

O Flask carrega automaticamente `.env` se `python-dotenv` estiver instalado.

## Shell com contexto

```bash
flask shell
```

```python
# No shell, app está disponível automaticamente
# Para adicionar objetos ao contexto do shell:
@app.shell_context_processor
def make_shell_context():
    from myapp.models import User, Product
    from myapp.extensions import db
    return {"db": db, "User": User, "Product": Product}
```

Agora `flask shell` já tem `db`, `User`, `Product` disponíveis.
