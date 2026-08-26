# Comandos

[[◀️ Anterior](../30-validation/05-response-validation.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./project-structure.md)]

Referencia rápida de los comandos generales del proyecto.

> Regla: aquí solo van comandos transversales (entorno, dependencias, servidor). Si un comando pertenece exclusivamente a un concepto, vive en su propio documento. Por ejemplo, `alembic revision ...` está en `40-database/alembic.md` y `curl ...` en `60-testing/curl.md`.

## Proyecto

```bash
# Crear proyecto
uv init --no-readme

# Sincronizar dependencias del lockfile
uv sync
```

## Dependencias

```bash
# Agregar dependencias
uv add "fastapi[standard]"
uv add sqlalchemy

# Eliminar dependencia
uv remove <paquete>
```

## Servidor

```bash
# Desarrollo (con hot-reload)
uv run fastapi dev

# Producción
uv run fastapi run
```

## Verificación

- http://127.0.0.1:8000/
- http://127.0.0.1:8000/docs

## Conceptos relacionados

- [Configuración del proyecto](../10-foundations/00-project-setup.md)
- [Uvicorn](../10-foundations/03-uvicorn.md)
