# Declarative Base

[[◀️ Anterior](./02-engine.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./04-orm-models.md)]

## ¿Qué es?

`DeclarativeBase` es la clase base de SQLAlchemy desde la cual se definen los modelos ORM. Todos los modelos de la aplicación heredan de ella.

## ¿Por qué existe?

Para que SQLAlchemy sepa qué clases representan tablas y cómo mapear sus atributos a columnas. Sin una base común, SQLAlchemy no podría identificar los modelos.

## ¿Cómo funciona?

```python
from sqlalchemy.orm import DeclarativeBase

class Base(DeclarativeBase):
    pass
```

`Base` es una clase vacía que hereda de `DeclarativeBase`. No hace nada por sí misma, pero al heredar de ella, SQLAlchemy registra la clase y sabe que sus subclases son modelos ORM.

## Ejemplo

```python
# database.py
from sqlalchemy.orm import DeclarativeBase

class Base(DeclarativeBase):
    pass
```

```python
# models.py
from database import Base

class BookingDB(Base):
    __tablename__ = "bookings"
    # ...
```

`BookingDB` hereda de `Base`, y `Base` hereda de `DeclarativeBase`. Esta cadena le dice a SQLAlchemy: "BookingDB es un modelo ORM que representa la tabla `bookings`".

## Notas

- `Base` vive en `database.py` (capa de infraestructura), no en `models.py`.
- `Base` no es un modelo: es la clase que permite definir modelos. No se instancia ni se usa directamente más allá de heredar de ella.
- El nombre `Base` es una convención de SQLAlchemy, no un requisito del framework.

## Errores comunes

- Definir `Base` dentro de `models.py`: mezcla infraestructura (conexión a la base de datos) con definición de modelos.
- Olvidar heredar de `Base`: el modelo no será reconocido por SQLAlchemy y no se creará la tabla.
- Creer que `Base` es una tabla: es una clase abstracta que sirve como base para los modelos.

## Conceptos relacionados

- [Engine](02-engine.md)
- [Modelos ORM](04-orm-models.md)
- [Creación de tablas](06-table-creation.md)
