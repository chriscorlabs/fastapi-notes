# Engine

[[◀️ Anterior](./01-sqlite.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./03-declarative-base.md)]

## ¿Qué es?

El Engine es el objeto que gestiona la conexión con la base de datos. Recibe una URL de conexión, la interpreta y abre canales de comunicación con el motor de base de datos correspondiente.

## ¿Por qué existe?

La aplicación no puede hablar directamente con SQLite (o con cualquier otra base de datos). El Engine traduce las operaciones de SQLAlchemy a instrucciones que la base de datos entiende.

## ¿Cómo funciona?

```
DATABASE_URL = "sqlite:///./barbershop.db"
                ↓
         create_engine()
                ↓
           engine (objeto)
          ↙         ↘
  conexión A      conexión B
```

El Engine no es una conexión individual: es una fábrica de conexiones. Cada vez que se necesita hablar con la base de datos, el Engine abre o reutiliza una conexión del pool.

## Ejemplo

```python
from sqlalchemy import create_engine

DATABASE_URL = "sqlite:///./barbershop.db"

engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False}
)
```

| Elemento | Qué es |
| --- | --- |
| `DATABASE_URL` | Cadena que indica el motor (`sqlite`), la ruta (`./barbershop.db`) y parámetros |
| `create_engine()` | Función que construye el Engine a partir de la URL |
| `connect_args` | Argumentos adicionales que se pasan al motor; `check_same_thread=False` es necesario en SQLite para permitir que múltiples hilos usen la misma conexión |

## Notas

- `DATABASE_URL` varía según el motor: `sqlite:///./barbershop.db` para SQLite, `postgresql://user:pass@localhost/db` para PostgreSQL.
- `check_same_thread=False` es específico de SQLite: por defecto, SQLite solo permite que un hilo use la conexión. FastAPI atiende peticiones en múltiples hilos, por eso se desactiva esta restricción.
- El Engine no se cierra manualmente: gestiona su propio ciclo de vida.

## Errores comunes

- Confundir el Engine con una Session: el Engine gestiona conexiones; la Session gestiona transacciones y operaciones sobre los datos.
- Olvidar `check_same_thread=False` con SQLite: produce el error `ProgrammingError: SQLite objects created in a thread can only be used in that same thread`.

## Conceptos relacionados

- [SQLite](01-sqlite.md)
- [Sessions](05-sessions.md)
- [Declarative Base](03-declarative-base.md)
