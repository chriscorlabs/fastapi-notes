# Modelos ORM vs modelos Pydantic

[[◀️ Anterior](./03-declarative-base.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./05-sessions.md)]

## ¿Qué es?

Un modelo ORM representa una tabla de la base de datos. Un modelo Pydantic representa la estructura de los datos que entra o sale de la API. Son conceptos distintos con responsabilidades distintas, aunque a veces tengan campos similares.

## ¿Por qué existen por separado?

La API y la base de datos tienen responsabilidades diferentes:

- **Pydantic** define el contrato de la API: qué datos acepta y qué datos devuelve.
- **SQLAlchemy** define la estructura de la base de datos: qué tablas existen y qué columnas tienen.

Mezclar ambos en una sola clase acopla la API a la base de datos y viceversa.

## ¿Cómo funciona?

En el proyecto barbershop-api coexisten tres modelos para el mismo recurso:

```
BookingCreated (Pydantic)     → entrada de la API (sin id)
BookingResponse (Pydantic)    → salida de la API (con id)
BookingDB (SQLAlchemy)        → tabla en la base de datos
```

```
Cliente → BookingCreated → API → BookingDB → SQLite
                                         ↓
Cliente ← BookingResponse ← API ← BookingDB ← SQLite
```

## Ejemplo

```python
# Pydantic: contrato de entrada (el cliente no envía el id)
class BookingCreated(BaseModel):
    client: str
    service: str
    date: str
    time: str

# Pydantic: contrato de salida (el id lo genera la base de datos)
class BookingResponse(BaseModel):
    id: int
    client: str
    service: str
    date: str

# SQLAlchemy: modelo ORM (representa la tabla en SQLite)
class BookingDB(Base):
    __tablename__ = "bookings"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    client: Mapped[str] = mapped_column(String)
    service: Mapped[str] = mapped_column(String)
    date: Mapped[str] = mapped_column(String)
    time: Mapped[str] = mapped_column(String)
```

| Modelo | Tipo | ¿Dónde se usa? | ¿Tiene id? |
| --- | --- | --- | --- |
| `BookingCreated` | Pydantic | Entrada (POST, PUT) | No |
| `BookingResponse` | Pydantic | Salida (respuestas GET) | Sí |
| `BookingDB` | SQLAlchemy | Base de datos | Sí (primary key) |

## Notas

- `BookingCreated` no incluye `id` porque el cliente no debe controlar el ID: lo genera la base de datos.
- `BookingResponse` incluye `id` porque el cliente necesita saber el identificador del recurso creado.
- `BookingDB` es el modelo real que se persiste; los modelos Pydantic son contratos de la API.
- La separación permite cambiar la base de datos sin romper el contrato de la API, y viceversa.

## Errores comunes

- Usar `BookingDB` como modelo de entrada o salida de la API: expone la implementación de la base de datos al cliente.
- Confundir `BookingCreated` con `BookingDB`: el primero es un modelo de validación de entrada; el segundo es una tabla.
- Creer que los tres modelos son redundantes: cada uno cumple una responsabilidad distinta.

## Conceptos relacionados

- [Declarative Base](03-declarative-base.md)
- [Sessions](05-sessions.md)
- [response_model](../30-validation/03-response-model.md)
- [Modelo interno vs modelo de respuesta](../30-validation/04-internal-model-vs-response-model.md)
