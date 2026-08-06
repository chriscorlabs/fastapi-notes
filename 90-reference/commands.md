# Comandos

[[◀️ Anterior](../30-validation/02-request-body-validation.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](./project-structure.md)]

Referencia rápida de los comandos generales del proyecto.

> Regla: aquí solo van comandos transversales (entorno, dependencias, servidor). Si un comando pertenece exclusivamente a un concepto, vive en su propio documento. Por ejemplo, `alembic revision ...` está en `40-database/alembic.md` y `curl ...` en `60-testing/curl.md`.

## Entorno virtual

```powershell
# Crear
python3 -m venv .venv

# Activar (Linux/macOS)
source .venv/bin/activate

# Activar (Windows PowerShell)
.venv\Scripts\Activate.ps1
```

## Dependencias

```bash
pip install fastapi uvicorn
pip freeze > requirements.txt
pip install -r requirements.txt
```

## Servidor

```bash
uvicorn app.main:app --reload
```

## Verificación

- http://127.0.0.1:8000/
- http://127.0.0.1:8000/docs

## Conceptos relacionados

- [Configuración del proyecto](../10-foundations/00-project-setup.md)
- [Uvicorn](../10-foundations/03-uvicorn.md)
