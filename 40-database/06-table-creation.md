# Creación de tablas

[[◀️ Anterior](./05-sessions.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./07-crud-database.md)]

## ¿Qué es?

`Base.metadata.create_all()` es el mecanismo que crea las tablas en la base de datos a partir de los modelos ORM definidos con SQLAlchemy.

## ¿Por qué existe?

SQLAlchemy traduce los modelos Python a esquemas de tablas, pero no los crea automáticamente. `create_all()` ejecuta las sentencias `CREATE TABLE` necesarias para que las tablas existan en la base de datos.

## ¿Cómo funciona?

```
Modelos ORM (BookingDB, etc.)
         ↓
Base.metadata (catálogo de tablas)
         ↓
create_all(bind=engine) (ejecuta CREATE TABLE)
         ↓
barbershop.db (tablas creadas)
```

`Base.metadata` contiene el registro de todas las tablas definidas en los modelos que heredan de `Base`. `create_all()` compara ese registro con la base de datos y crea las tablas que falten.

## Ejemplo

```python
from database import engine, Base

Base.metadata.create_all(bind=engine)
```

Al ejecutar esta línea (al inicio de la aplicación), SQLAlchemy:

1. Revisa qué tablas están definidas en los modelos.
2. Comprueba qué tablas existen ya en `barbershop.db`.
3. Crea las que falten con `CREATE TABLE`.

Si la tabla `bookings` ya existe, no la recrea ni la modifica.

## Notas

- `create_all()` crea tablas, pero no gestiona cambios estructurales (añadir columnas, modificar tipos). Para eso se usan las migraciones (Alembic), que aún no se han estudiado.
- Se ejecuta una sola vez al inicio de la aplicación. En producción, se suele ejecutar en un script de inicialización, no en cada arranque.
- El archivo `.db` se crea automáticamente si no existe.

## Errores comunes

- Ejecutar `create_all()` en cada request: se ejecuta una vez al inicio, no en cada petición.
- Esperar que `create_all()` modifique tablas existentes: solo crea tablas nuevas, no altera las existentes.
- Olvidar que `create_all()` necesita el Engine como argumento: `create_all(bind=engine)`.

## Conceptos relacionados

- [Declarative Base](03-declarative-base.md)
- [Engine](02-engine.md)
- [SQLite](01-sqlite.md)
