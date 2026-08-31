# Los tres modelos de Booking

[[◀️ Anterior](./08-memory-to-database.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./10-booking-flow.md)]

## ¿Qué es?

Booking se representa con tres modelos distintos, cada uno con una responsabilidad diferente:

```
BookingCreated (Pydantic)   → entrada
BookingDB (SQLAlchemy)      → persistencia interna
BookingResponse (Pydantic)  → salida pública
```

## ¿Por qué existen por separado?

La API y la base de datos tienen responsabilidades diferentes. Mezclar ambos en una sola clase acopla la API a la base de datos y viceversa (ver [Modelos ORM vs Pydantic](./04-orm-models.md)).

Cada modelo responde a una pregunta distinta:

| Modelo | Pregunta que responde |
| --- | --- |
| `BookingCreated` | ¿ qué puede enviar el cliente para crear o reemplazar una reserva ? |
| `BookingDB` | ¿ cómo se persiste una reserva en la base de datos ? |
| `BookingResponse` | ¿ qué expone la API al cliente ? |

## BookingCreated

Modelo Pydantic de entrada. Representa los datos que el cliente envía para crear o reemplazar una reserva.

```python
class BookingCreated(BaseModel):
    client: str
    service: str
    date: str
    time: str
```

No contiene `id` porque el cliente no controla el identificador: lo genera la base de datos (ver [response_model](../30-validation/03-response-model.md)).

## BookingDB

Modelo ORM. Representa cómo se persiste Booking en la base de datos.

```python
class BookingDB(Base):
    __tablename__ = "bookings"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    client: Mapped[str] = mapped_column(String)
    service: Mapped[str] = mapped_column(String)
    date: Mapped[str] = mapped_column(String)
    time: Mapped[str] = mapped_column(String)
```

Contiene los campos almacenados y el `id` generado por la primary key de la base de datos (ver [Declarative Base](./03-declarative-base.md)).

## BookingResponse

Modelo Pydantic de salida. Define el contrato público de la respuesta (ver [Modelo interno vs modelo de respuesta](../30-validation/04-internal-model-vs-response-model.md)).

```python
class BookingResponse(BaseModel):
    id: int
    client: str
    service: str
    date: str
```

Puede exponer menos campos que `BookingDB`. En nuestro caso, `BookingResponse` no expone `time` aunque `BookingDB` sí lo contiene. También puede ocultar campos sensibles que existan internamente.

## Comparación

| Modelo | Tipo | ¿Dónde se usa? | ¿Tiene id? | ¿Expone time? |
| --- | --- | --- | --- | --- |
| `BookingCreated` | Pydantic | Entrada (POST, PUT) | No | Sí |
| `BookingDB` | SQLAlchemy | Base de datos | Sí (primary key) | Sí |
| `BookingResponse` | Pydantic | Salida (respuestas GET) | Sí | No |

## Notas

- La separación permite cambiar la implementación de persistencia sin romper el contrato de la API, y viceversa.
- `BookingCreated` no incluye `id` porque el cliente no debe controlar el ID.
- `BookingResponse` incluye `id` porque el cliente necesita saber el identificador del recurso.
- `BookingDB` es el modelo real que se persiste; los modelos Pydantic son contratos de la API (ver [CRUD con SQLAlchemy](./07-crud-database.md)).

## Errores comunes

- Usar `BookingDB` como modelo de entrada o salida de la API: expone la implementación de la base de datos al cliente.
- Confundir `BookingCreated` con `BookingDB`: el primero es un modelo de validación de entrada; el segundo es una tabla.
- Creer que los tres modelos son redundantes: cada uno cumple una responsabilidad distinta.

## Conceptos relacionados

- [Modelos ORM vs Pydantic](./04-orm-models.md)
- [response_model](../30-validation/03-response-model.md)
- [Modelo interno vs modelo de respuesta](../30-validation/04-internal-model-vs-response-model.md)
- [CRUD con SQLAlchemy](./07-crud-database.md)
