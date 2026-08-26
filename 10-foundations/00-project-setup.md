# Configuración del proyecto

[[◀️ Anterior](../00-overview/03-resources.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./01-fastapi.md)]

## ¿Qué es?

Procedimiento para crear el entorno de desarrollo, instalar las dependencias, crear la aplicación y ejecutar el servidor.

---

## ¿Por qué existe?

Para reproducir el entorno de forma consistente y ejecutar la API desde cualquier máquina.

---

## ¿Cómo funciona?

Se crea un proyecto con `uv init`, se agregan las dependencias con `uv add`, se define la aplicación en `app/main.py` y se levanta el servidor con `uv run fastapi dev`. uv gestiona automáticamente el entorno virtual (`.venv`), el archivo de proyecto (`pyproject.toml`) y el lockfile (`uv.lock`).

---

## Ejemplo

Crear el proyecto:

```bash
uv init --no-readme
```

Agregar dependencias:

```bash
uv add "fastapi[standard]"
```

`fastapi[standard]` incluye Uvicorn, Pydantic y otras dependencias comunes. Si se usa SQLAlchemy:

```bash
uv add sqlalchemy
```

Crear el archivo `app/main.py`:

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def root():
    return {"message": "Hola Barbería API"}
```

Ejecutar el proyecto desde la raíz:

```bash
uv run fastapi dev
```

Verificación: abrir http://127.0.0.1:8000/ y recibir `{"message": "Hola Barbería API"}`. Además, http://127.0.0.1:8000/docs muestra la documentación interactiva (Swagger UI) generada automáticamente por FastAPI.

---

## Notas

- No versionar el entorno virtual (`.venv`) ni otros archivos locales: usa `.gitignore`.
- Las dependencias se definen en `pyproject.toml` y se congelan en `uv.lock`; no hay `requirements.txt`.
- `uv run fastapi dev` inicia el servidor con hot-reload para desarrollo.
- La estructura completa del proyecto está en [project-structure.md](../90-reference/project-structure.md) y los comandos consolidados en [commands.md](../90-reference/commands.md).

---

## Errores comunes

- Ejecutar comandos uv fuera de la raíz del proyecto (donde está `pyproject.toml`).
- Ejecutar `fastapi dev` desde otra ruta que no sea la raíz del proyecto.
- Olvidar incluir `[standard]` al agregar FastAPI (`uv add "fastapi[standard]"`), perdiendo uvicorn y otras dependencias útiles.

---

## Conceptos relacionados

- [FastAPI](01-fastapi.md)
- [Uvicorn](03-uvicorn.md)
- [HTTP](../20-http/00-http.md)
