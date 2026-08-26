# Validación de la respuesta

[[◀️ Anterior](./04-internal-model-vs-response-model.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](../40-database/00-database.md)]

## ¿Qué es?

Igual que FastAPI valida los datos que **entran** (request body), valida los datos que **salen**: la salida del endpoint se compara contra `response_model` antes de enviarla al cliente.

## Request validation vs Response validation

Son dos validaciones con la misma herramienta (Pydantic), en direcciones opuestas:

```
Request validation                Response validation
Cliente → API                     API → Cliente
se valida el body contra el modelo  se valida la salida contra response_model
falla → HTTP 422                  falla → HTTP 500
```

| | Request validation | Response validation |
| --- | --- | --- |
| Qué se valida | El JSON que envía el cliente | El objeto que devuelve la función |
| Contra qué | El modelo declarado en el parámetro | El modelo declarado en `response_model` |
| Si falla | HTTP 422 (la función no se ejecuta) | HTTP 500 (la función ya se ejecutó) |

## ¿Cómo funciona?

1. **Entrada**: la petición llega y Pydantic valida el body contra el modelo del endpoint. Si falla → `422` y la función no se ejecuta (ver [Validación del Request Body](./02-request-body-validation.md)).
2. **Ejecución**: la función se ejecuta y devuelve un objeto (`Booking`, por ejemplo).
3. **Salida**: FastAPI procesa ese objeto contra `response_model`.
4. Si la salida no cumple el contrato (falta un campo obligatorio, por ejemplo) → `500 Internal Server Error`.

## Ejemplo

```python
class BookingResponse(BaseModel):
    client: str
    service: str
    something: str   # no existe en el Booking devuelto


@app.get("/bookings/{booking_id}", response_model=BookingResponse)
def get_booking(booking_id: int):
    return bookings[booking_id]
```

## Experimento

Con `BookingResponse` exigiendo `something: str` y la función devolviendo un `Booking` que no tiene ese campo, la respuesta falla con `500 Internal Server Error`: el resultado de la función no cumple el contrato declarado por `response_model`.

El `500` ocurre después de ejecutar la función, del lado del servidor: la petición era válida, pero la salida no lo era.

## Notas

- La validación de entrada y la de salida son contratos independientes: una petición puede ser válida y aun así la respuesta fallar (y viceversa).
- El `422` es error del cliente (su petición no cumplía el contrato de entrada). El `500` es error del servidor (la respuesta no cumple el contrato de salida).
- Ambos usan Pydantic: el modelo declara la estructura y FastAPI valida en la dirección correspondiente.

## Errores comunes

- Confundir el `422` (entrada inválida) con el `500` (salida que no cumple el contrato).
- Creer que `response_model` solo descarta campos y nunca puede fallar.
- Creer que una respuesta siempre es válida si la función devuelve un objeto: la salida debe cumplir el modelo declarado.

## Conceptos relacionados

- [Validación del Request Body](./02-request-body-validation.md)
- [response_model](./03-response-model.md)
- [Validación](00-validation.md)
- [Status codes HTTP](../20-http/09-status-codes.md)
