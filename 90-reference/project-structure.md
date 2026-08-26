# Estructura del proyecto

[[◀️ Anterior](./commands.md)] [[🔼 Inicio](../README.md)]

## ¿Qué es?

La organización de archivos y carpetas del proyecto de la API.

---

## ¿Cómo funciona?

```
barbershop-api/
├── app/
│   └── main.py
├── pyproject.toml
├── uv.lock
├── .python-version
├── .gitignore
└── .venv/
```

- `app/` — módulo de Python con la aplicación.
- `app/main.py` — definición de la aplicación (`app = FastAPI()`) y de las rutas.
- `pyproject.toml` — define el proyecto y sus dependencias (gestionado por uv).
- `uv.lock` — lockfile con las versiones exactas de todas las dependencias.
- `.python-version` — versión de Python requerida por el proyecto.
- `.gitignore` — archivos que no se versionan (como `.venv`).
- `.venv/` — entorno virtual creado automáticamente por uv (no se versiona).

La base de conocimiento se organiza por dominios:

- `00-overview` — roadmap, mapa de conceptos, glosario, recursos.
- `10-foundations` — conceptos base del stack.
- `20-http` — protocolo HTTP y peticiones.
- `30-validation` — validación y modelos.
- `40-database` — persistencia.
- `50-authentication` — autenticación y autorización.
- `60-testing` — herramientas de prueba.
- `70-security` — seguridad de la API.
- `90-reference` — referencias rápidas.

---

## Conceptos relacionados

- [Configuración del proyecto](../10-foundations/00-project-setup.md)
- [Comandos](commands.md)
