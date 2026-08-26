# Base de datos

[[◀️ Anterior](../30-validation/05-response-validation.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./01-sqlite.md)]

## ¿Qué es?

Persistir datos es guardarlos de forma que sobrevivan al reinicio del servidor. Una base de datos permite almacenar, consultar y modificar datos de forma estructurada, sin depender de una lista en memoria.

## ¿Por qué existe?

Una lista de Python pierde todos sus datos al detener el proceso. Una base de datos los conserva en disco. Además, ofrece consultas, integridad y concurrencia que una lista no puede dar por sí sola.

## ¿Cómo funciona?

```
API (FastAPI)
     ↓
  SQLAlchemy (ORM)
     ↓
  SQLite (base de datos en disco)
     ↓
  barbershop.db (archivo)
```

La API no habla directamente con la base de datos. SQLAlchemy actúa como capa intermedia: define modelos en Python, traduce operaciones a SQL y gestiona las conexiones.

## Índice del módulo

Cada archivo responde una pregunta y puede leerse de forma independiente:

| Pregunta | Archivo |
| --- | --- |
| ¿Qué es SQLite y por qué elegirla? | [SQLite](01-sqlite.md) |
| ¿Qué es el Engine y cómo se configura la conexión? | [Engine](02-engine.md) |
| ¿Qué es DeclarativeBase y cómo se define un modelo ORM? | [Declarative Base](03-declarative-base.md) |
| ¿En qué se diferencia un modelo ORM de un modelo Pydantic? | [Modelos ORM](04-orm-models.md) |
| ¿Qué es una Session y cómo se inyecta en los endpoints? | [Sessions](05-sessions.md) |
| ¿Cómo se crean las tablas en la base de datos? | [Creación de tablas](06-table-creation.md) |
| ¿Cómo se hacen CRUD contra la base de datos? | [CRUD con SQLAlchemy](07-crud-database.md) |
| ¿Cómo se migra el CRUD de una lista en memoria a una base de datos? | [De memoria a base de datos](08-memory-to-database.md) |

## Pendiente

Estos conceptos del Módulo 5 aún no se han estudiado:

- Relaciones entre tablas (foreign keys, joins).
- Alembic y migraciones.

## Conceptos relacionados

- [Configuración del proyecto](../10-foundations/00-project-setup.md)
- [REST y recursos](../20-http/08-rest.md)
- [Validación](../30-validation/00-validation.md)
