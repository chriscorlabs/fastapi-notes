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

@app.post("/bookings")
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

@app.delete("/bookings/{booking_id}")
def delete_booking(booking_id: int):
    return bookings.pop(booking_id - 1)
```

Aquí `booking_id` NO es un ID real de una entidad persistida: `bookings` es una lista en memoria y el valor recibido se usa como índice (restado 1, porque la lista empieza en 0 y la URL en 1).

```
booking_id = 1 → bookings[0] → primera reserva
booking_id = 2 → bookings[1] → segunda reserva
```

Cuando veamos persistencia y base de datos, diferenciaremos explícitamente entre:

- el path parameter `booking_id`,
- el índice de una lista en memoria,
- el ID persistido de una entidad (una columna real en la base de datos).

Hasta entonces, no hay una búsqueda por `id`: hay acceso por posición en la lista.

## Notas

- La lista en memoria desaparece al detener o reiniciar el proceso. La persistencia real se verá en el módulo de base de datos.
- Validar que `booking_id` sea `int` no garantiza que el recurso exista: el índice puede no estar en la lista (ver [Validación](../30-validation/00-validation.md)).
- Un método no registrado para esa ruta responde HTTP 405 Method Not Allowed (ver [Endpoints](02-endpoints.md)).
- `PUT` combina un path parameter (qué recurso) con un request body (los nuevos datos) (ver [Request Body](07-request-body.md)).

## Errores comunes

- Diseñar la acción en la ruta (`/create-booking`) en lugar de usar el método HTTP.
- Creer que `GET /bookings` y `GET /bookings/{booking_id}` son redundantes: uno pide la colección, el otro un recurso individual.
- Creer que validar el tipo del parámetro basta para saber que el recurso existe.

## Conceptos relacionados

- [Endpoints](02-endpoints.md)
- [Path Parameters](05-path-parameters.md)
- [Request Body](07-request-body.md)
- [Request](03-request.md)
- [Validación](../30-validation/00-validation.md)
