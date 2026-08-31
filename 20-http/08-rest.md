# REST y recursos

[[◀️ Anterior](./07-request-body.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./09-status-codes.md)]

## ¿Qué es un recurso?

Un recurso es una entidad del negocio que la API expone: una reserva (`/bookings`), un cliente (`/clients`). El recurso se nombra en la ruta; las operaciones sobre él se expresan con métodos HTTP estándar.

## ¿Por qué los métodos HTTP y no acciones?

El recurso va en la ruta; la acción va en el método. Por eso la API usa `POST /bookings` en lugar de una ruta como `/create-booking`.

```
/create-booking      → la acción está en la ruta (evitar)
POST /bookings       → el recurso en la ruta, la acción en el método
```

Ventajas: un mismo recurso admite todas sus operaciones con una sola ruta, y el vocabulario es estándar: cualquier cliente HTTP lo entiende sin leer la documentación de cada acción.

## Métodos HTTP ↔ CRUD

| Método | Operación CRUD | Ruta típica |
| --- | --- | --- |
| POST | Create | `/bookings` |
| GET | Read | `/bookings` o `/bookings/{booking_id}` |
| PUT | Update | `/bookings/{booking_id}` |
| DELETE | Delete | `/bookings/{booking_id}` |

## Colección vs recurso individual

```
GET /bookings              → la colección (todas las reservas)
GET /bookings/{booking_id} → un recurso individual
```

- El path sin parámetro trabaja con la colección.
- El path con parámetro identifica un recurso concreto mediante un path parameter (ver [Path Parameters](05-path-parameters.md)).

Un mismo path puede tener varios endpoints si cambia el método HTTP: `GET /bookings/{booking_id}` y `DELETE /bookings/{booking_id}` son dos endpoints distintos con la misma ruta (ver [Endpoints](02-endpoints.md)).

## Ejemplo: CRUD con lista en memoria

Mientras se experimenta sin base de datos, una lista de Python sirve como almacenamiento temporal. El modelo `Booking` se define como en [Pydantic](../30-validation/01-pydantic.md): `client: str`, `service: str`, `date: str`, `time: str`.

```python
bookings = [
    Booking(client="Juan", service="Corte", date="2026-08-07", time="14:00"),
]

@app.get("/bookings")
def list_bookings():
    return bookings

@app.post("/bookings", status_code=201)
def create_booking(booking: Booking):
    bookings.append(booking)
    return {"id": len(bookings)}

@app.get("/bookings/{booking_id}")
def get_booking(booking_id: int):
    return bookings[booking_id - 1]

@app.put("/bookings/{booking_id}")
def update_booking(booking_id: int, booking: Booking):
    bookings[booking_id - 1] = booking
    return bookings[booking_id - 1]

@app.delete("/bookings/{booking_id}", status_code=204)
def delete_booking(booking_id: int):
    bookings.pop(booking_id - 1)
```

## ID del recurso

Una decisión de diseño inicial es quién asigna el ID y qué representa.

### El problema con usar el índice de la lista

Si usamos `bookings[booking_id]`, el `booking_id` funciona como índice de la lista, no como identificador del recurso:

```
booking_id = 1 → bookings[0] → primera reserva
booking_id = 2 → bookings[1] → segunda reserva
```

Esto produce problemas:

```
GET /bookings/-1   → Python interpreta el índice como el último elemento
GET /bookings/99   → IndexError cuando el índice no existe
```

El ID del recurso no es lo mismo que la posición dentro de una lista:

```
ID del recurso   ≠   posición dentro de una lista
```

### El servidor como fuente de verdad

El servidor es quien conoce la identidad del recurso. Por eso el servidor genera un ID propio:

```python
next_booking_id = 1

@app.post("/bookings", status_code=201)
def create_booking(booking: Booking):
    booking.id = next_booking_id
    bookings.append(booking)
    next_booking_id += 1
    return booking
```

Y la búsqueda se hace por valor del campo `id`, no por posición:

```python
for booking in bookings:
    if booking.id == booking_id:
        return booking
```

### ID ≠ URI

El ID identifica el recurso internamente. La URI es la dirección mediante la cual la API expone ese recurso al cliente:

```
ID:       7
URI:      /bookings/7
```

El ID va en el body de la respuesta; la URI puede ir en el header `Location`. Ver [Response](./04-response.md).

## Notas

- La lista en memoria desaparece al detener o reiniciar el proceso. La persistencia real se verá en el módulo de base de datos.
- Validar que `booking_id` sea `int` no garantiza que el recurso exista: el ID puede no corresponder a ningún booking (ver [Validación](../30-validation/00-validation.md)).
- Un método no registrado para esa ruta responde HTTP 405 Method Not Allowed (ver [Endpoints](02-endpoints.md)).
- `PUT` combina un path parameter (qué recurso) con un request body (los nuevos datos) (ver [Request Body](07-request-body.md)).
- `POST` exitoso responde con `201 Created`; `DELETE` exitoso sin contenido responde con `204 No Content`. Ver [Status codes HTTP](./09-status-codes.md).

## Errores comunes

- Diseñar la acción en la ruta (`/create-booking`) en lugar de usar el método HTTP.
- Creer que `GET /bookings` y `GET /bookings/{booking_id}` son redundantes: uno pide la colección, el otro un recurso individual.
- Creer que validar el tipo del parámetro basta para saber que el recurso existe.
- Usar el índice de una lista como ID del recurso: el índice cambia al insertar o eliminar elementos; el ID no.

## Conceptos relacionados

- [Endpoints](02-endpoints.md)
- [Path Parameters](05-path-parameters.md)
- [Request Body](07-request-body.md)
- [Request](03-request.md)
- [Validación](../30-validation/00-validation.md)
