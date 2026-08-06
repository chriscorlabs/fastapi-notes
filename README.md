# FastAPI Notes

> **Cada archivo responde una sola pregunta; cada carpeta agrupa preguntas del mismo dominio.**

Si se respeta esa regla, la documentación se mantiene ordenada incluso cuando el repositorio crece a cientos de archivos.

---

**FastAPI Notes** es una base de conocimiento personal creada mientras aprendo FastAPI y el desarrollo de APIs REST.

El contenido está organizado por conceptos en lugar de seguir el orden de un curso, permitiendo utilizar el repositorio tanto como material de estudio como referencia rápida durante el desarrollo.

Cada documento responde una pregunta concreta y puede leerse de forma independiente.

---

## Estructura

```
notes/
├── 00-overview/         Plan de aprendizaje y navegación
├── 10-foundations/      Conceptos base del stack (FastAPI, ASGI, Uvicorn)
├── 20-http/             Protocolo HTTP y peticiones
├── 30-validation/       Validación y modelos (Pydantic)
├── 40-database/         Persistencia (SQLAlchemy, Alembic)
├── 50-authentication/   Autenticación y autorización (JWT, RBAC)
├── 60-testing/          Herramientas de prueba (Swagger, Postman, curl, Burp)
├── 70-security/         Seguridad de la API
└── 90-reference/        Referencias rápidas (comandos, estructura)
```

## Cómo usar

- **Aprender**: seguir el [00-learning-roadmap.md](notes/00-overview/00-learning-roadmap.md).
- **Consultar**: el [mapa de conceptos](notes/00-overview/01-concepts-map.md) indica dónde buscar cada concepto.
- **Glosario**: [términos](notes/00-overview/02-glossary.md) con definiciones cortas.
- **Recursos**: [enlaces oficiales](notes/00-overview/03-resources.md).

## Convenciones

- Contenido en español; nombres de carpetas y archivos en inglés (kebab-case).
- Carpetas con prefijo numérico para preservar el orden.
- Los documentos parten de la plantilla estándar (`¿Qué es?`, `¿Cómo funciona?`, `Ejemplo`, `Notas`, `Errores comunes`), pero la plantilla se adapta al concepto: si el concepto pide una tabla, un diagrama o comparaciones, eso va primero.
