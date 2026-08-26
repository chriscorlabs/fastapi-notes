# De memoria a base de datos

[[◀️ Anterior](./07-crud-database.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](../90-reference/commands.md)]

## ¿Qué es?

Migrar el CRUD de una lista en memoria a una base de datos implica reemplazar el almacenamiento temporal (`list`) por operaciones contra la base de datos a través de SQLAlchemy.

## ¿Por qué existe?

Una lista en memoria pierde sus datos al reiniciar el servidor. La persistencia garantiza que los datos sobrevivan a cada reinicio.

## ¿Cómo funciona?

### Antes (lista en memoria)

```
bookings = []          ← almacenamiento
bookings.append()      ← crear
bookings[i]            ← leer
bookings[i] = x        ← actualizar
bookings.pop(i)        ← eliminar
```

### Después (base de datos)

```
db.query(BookingDB).all()             ← leer
db.add(BookingDB(...)) + commit()     ← crear
booking_db.field = x + commit()       ← actualizar
db.delete(booking_db) + commit()      ← eliminar
```

## Cambios en la arquitectura

| Antes | Después |
| --- | --- |
| Lista en memoria | SQLite (`barbershop.db`) |
| `bookings.append(booking)` | `db.add(booking_db)` + `db.commit()` |
| `bookings[i]` | `db.query(BookingDB).filter(...).first()` |
| `bookings.pop(i)` | `db.delete(booking_db)` + `db.commit()` |
| `next_booking_id` (manual) | Primary key de la base de datos (automático) |
| Sin persistencia | Datos guardados en disco |

## Notas

- La lógica de los endpoints no cambia fundamentalmente: siguen recibiendo datos, procesándolos y devolviendo respuestas. Lo que cambia es **de dónde salen** y **a dónde van** los datos.
- El `id` ya no se genera en Python: lo asigna la base de datos al hacer `commit()`. Esto elimina la necesidad de un contador manual.
- La estructura del proyecto refleja la separación de responsabilidades: `database.py` gestiona la conexión, `models.py` define las tablas, `main.py` contiene la lógica de la API.

## Errores comunes

- Creer que migrar a una base de datos cambia la lógica de negocio: solo cambia el mecanismo de almacenamiento.
- Esperar que los datos de la lista en memoria se migren automáticamente: se empieza desde cero con la base de datos vacía.

## Conceptos relacionados

- [CRUD con SQLAlchemy](07-crud-database.md)
- [Sessions](05-sessions.md)
- [REST y recursos](../20-http/08-rest.md)
- [SQLite](01-sqlite.md)
