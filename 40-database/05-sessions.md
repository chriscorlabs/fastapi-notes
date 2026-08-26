# Sessions

[[◀️ Anterior](./04-orm-models.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./06-table-creation.md)]

## ¿Qué es?

Una Session es una zona de trabajo temporal donde se leen y modifican objetos que representan registros de la base de datos. Todas las operaciones CRUD pasan por ella.

## ¿Por qué existe?

La aplicación no puede hablar directamente con la base de datos en cada operación. La Session agrupa las operaciones en una unidad de trabajo: lo que se consulta, se modifica o se elimina se ejecuta a través de ella, y los cambios se confirman (o descartan) de forma coherente.

## ¿Cómo funciona?

```
sessionmaker (fábrica)
       ↓
  SessionLocal() (crea una sesión)
       ↓
  get_db() (yield → la sesión al endpoint)
       ↓
  endpoint (db.query, db.add, db.commit)
       ↓
  db.close() (finally → siempre se cierra)
```

**`sessionmaker`** no es una sesión: es una fábrica de sesiones. Se configura una vez y se reutiliza.

**`SessionLocal`** es el resultado de `sessionmaker()`: una función que, al invocarse, devuelve una Session nueva.

**`get_db()`** es la función que la API usa para obtener una sesión por petición. Utiliza `yield` para entregar la sesión al endpoint y `finally` para garantizar que se cierre siempre.

## Ejemplo

```python
from sqlalchemy.orm import sessionmaker

SessionLocal = sessionmaker(
    autocommit=False,
    autoflush=False,
    bind=engine
)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

```python
from fastapi import Depends
from database import get_db

@app.get("/bookings")
def list_bookings(db=Depends(get_db)):
    return db.query(BookingDB).all()
```

| Elemento | Qué hace |
| --- | --- |
| `sessionmaker(autocommit=False, autoflush=False, bind=engine)` | Crea una fábrica de sesiones atada al Engine |
| `SessionLocal()` | Invoca la fábrica y devuelve una Session nueva |
| `get_db()` | Función generadora que entrega la sesión y la cierra al finalizar |
| `Depends(get_db)` | FastAPI inyecta la sesión como parámetro `db` en el endpoint |

## Notas

- `get_db()` vive en `database.py` (infraestructura), no en `main.py`.
- `yield` es clave: permite que la sesión se entregue al endpoint y se cierre automáticamente cuando la petición termina, incluso si hay una excepción.
- `autocommit=False` y `autoflush=False` son valores por defecto seguros: el desarrollador controla explícitamente cuándo se confirman los cambios.
- Engine y Session no son lo mismo: el Engine gestiona la conexión física; la Session gestiona las operaciones lógicas sobre los datos.

## Errores comunes

- Confundir `SessionLocal` con una `Session`: `SessionLocal` es la fábrica; la Session es lo que devuelve al invocar `SessionLocal()`.
- Olvidar cerrar la sesión: si no se cierra, la conexión queda abierta y se agotan los recursos. `yield` + `finally` lo previene.
- Crear sesiones manualmente en cada endpoint en lugar de usar `Depends(get_db)`: duplica código y hace fácil olvidar cerrar la sesión.

## Conceptos relacionados

- [Engine](02-engine.md)
- [CRUD con SQLAlchemy](07-crud-database.md)
- [Declarative Base](03-declarative-base.md)
