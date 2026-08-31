# Flujo de Booking en la API

[[◀️ Anterior](./09-booking-models.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](../90-reference/commands.md)]

## ¿Qué es?

Cómo circulan los tres modelos de Booking dentro de la API, de la entrada a la salida, en cada operación CRUD.

## Distinción central

```
BookingCreated  →  entrada
BookingDB       →  persistencia interna
BookingResponse →  salida pública
```

El modelo interno y el modelo público no tienen que ser iguales. La API es un contrato: el cliente consume la superficie pública, no la implementación interna (ver [Modelo interno vs modelo de respuesta](../30-validation/04-internal-model-vs-response-model.md)).

## Flujo completo

```
Cliente → BookingCreated → FastAPI → BookingDB → SQLite
                                                    ↓
Cliente ← BookingResponse ← FastAPI ← BookingDB ← SQLite
```

Cada modelo interviene en un momento distinto del ciclo:

1. **Entrada**: el cliente envía `BookingCreated`. FastAPI valida contra ese modelo.
2. **Persistencia**: la función endpoint convierte `BookingCreated` en `BookingDB` y lo guarda con SQLAlchemy.
3. **Salida**: la función devuelve `BookingDB`, pero `response_model=BookingResponse` filtra y valida la respuesta antes de enviarla al cliente.

## POST — Crear reserva

```python
@app.post("/bookings", response_model=BookingResponse, status_code=201)
def create_booking(
    booking: BookingCreated,
    response: Response,
    db=Depends(get_db)
):
    booking_db = BookingDB(
        client=booking.client,
        service=booking.service,
        date=booking.date,
        time=booking.time,
    )

    db.add(booking_db)
    db.commit()
    db.refresh(booking_db)

    response.headers["Location"] = f"/bookings/{booking_db.id}"

    return booking_db
```

Status code `201 Created` (ver [Status codes HTTP](../20-http/09-status-codes.md)). El header `Location` indica al cliente la URI del recurso recién creado (ver [Response](../20-http/04-response.md#location-header)).

La función devuelve `booking_db` (BookingDB), pero `response_model=BookingResponse` construye la respuesta pública: el cliente recibe solo los campos declarados en `BookingResponse`.

## GET — Obtener reserva

```python
@app.get("/bookings/{booking_id}", response_model=BookingResponse)
def get_booking(booking_id: int, db=Depends(get_db)):
    booking_db = db.query(BookingDB).filter(
        BookingDB.id == booking_id
    ).first()

    if booking_db is None:
        raise HTTPException(status_code=404, detail="Booking not found")

    return booking_db
```

FastAPI recibe `BookingDB` y lo convierte a `BookingResponse` antes de enviar la respuesta (ver [response_model](../30-validation/03-response-model.md)). Si el recurso no existe, se devuelve `404 Not Found` (ver [HTTPException](../20-http/11-http-exception.md)).

## PUT — Reemplazar reserva

```python
@app.put("/bookings/{booking_id}", response_model=BookingResponse)
def update_booking(
    booking_id: int,
    booking: BookingCreated,
    db=Depends(get_db)
):
    booking_db = db.query(BookingDB).filter(
        BookingDB.id == booking_id
    ).first()

    if booking_db is None:
        raise HTTPException(status_code=404, detail="Booking not found")

    booking_db.client = booking.client
    booking_db.service = booking.service
    booking_db.date = booking.date
    booking_db.time = booking.time

    db.commit()
    db.refresh(booking_db)

    return booking_db
```

PUT representa un **reemplazo completo** de los campos editables: el cliente envía la representación completa del recurso. No es una actualización parcial (ver [REST y recursos](../20-http/08-rest.md)).

## DELETE — Eliminar reserva

```python
@app.delete("/bookings/{booking_id}", status_code=204)
def delete_booking(booking_id: int, db=Depends(get_db)):
    booking_db = db.query(BookingDB).filter(
        BookingDB.id == booking_id
    ).first()

    if booking_db is None:
        raise HTTPException(status_code=404, detail="Booking not found")

    db.delete(booking_db)
    db.commit()
```

`204 No Content` significa que la operación fue exitosa y la respuesta no contiene body (ver [204 No Content](../20-http/10-204-no-content.md)). No se devuelve JSON porque no hay contenido que entregar.

## Status codes utilizados

| Operación | Status code | Body |
| --- | --- | --- |
| POST que crea un recurso | `201 Created` | `BookingResponse` + header `Location` |
| GET exitoso | `200 OK` | `BookingResponse` |
| PUT exitoso | `200 OK` | `BookingResponse` |
| DELETE exitoso | `204 No Content` | sin body |
| Recurso inexistente | `404 Not Found` | `{"detail": "..."}` |

`204` no es obligatorio para `DELETE`: también puede devolver `200 OK` con un mensaje. En nuestro caso, `204` refleja que tras eliminar la reserva no hay datos que entregar.

## Notas

- `response_model` no transforma los datos: filtra y valida contra el modelo declarado antes de serializar a JSON (ver [Validación de la respuesta](../30-validation/05-response-validation.md)).
- `BookingResponse` puede ocultar campos que `BookingDB` sí contiene (como `time`). Eso es una decisión de diseño del contrato, no un error.
- PUT y POST usan el mismo modelo de entrada (`BookingCreated`): ambos reciben la representación completa del recurso. La diferencia es que POST crea y PUT reemplaza.

## Errores comunes

- Confundir el modelo que entra (`BookingCreated`) con el modelo que se persiste (`BookingDB`).
- Creer que `response_model` modifica los datos en memoria: solo construye la respuesta.
- Esperar un body en una respuesta `204`.

## Conceptos relacionados

- [Los tres modelos de Booking](./09-booking-models.md)
- [response_model](../30-validation/03-response-model.md)
- [Validación de la respuesta](../30-validation/05-response-validation.md)
- [Status codes HTTP](../20-http/09-status-codes.md)
- [204 No Content](../20-http/10-204-no-content.md)
- [REST y recursos](../20-http/08-rest.md)
- [CRUD con SQLAlchemy](./07-crud-database.md)
