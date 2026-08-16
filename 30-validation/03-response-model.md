# response_model: el contrato de salida del endpoint

[[◀️ Anterior](./02-request-body-validation.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./04-internal-model-vs-response-model.md)]

## ¿Qué es?

`response_model` es un parámetro del decorador de un endpoint con el que se declara el **modelo de salida**: qué campos (y con qué tipos) tendrá la respuesta JSON.

```python
@app.get("/bookings/{booking_id}", response_model=BookingResponse)
def get_booking(booking_id: int):
    return bookings[booking_id]
```

Con él, la respuesta se construye según `BookingResponse`, no según lo que devuelva la función.

## ¿Por qué existe?

La API es un contrato con el cliente: este debe saber qué va a recibir sin depender de cómo guardas los datos internamente. `response_model` declara ese contrato de salida en un solo lugar.

## ¿Cómo funciona?

En la salida de un endpoint intervienen tres piezas distintas:

1. **El objeto que devuelve la función Python** — por ejemplo, una instancia de `Booking` con `client`, `service`, `date` y `time`.
2. **El modelo que define la estructura de salida** — `BookingResponse`, declarado con `response_model`.
3. **La serialización** — la conversión del dato filtrado a JSON para construir la respuesta HTTP (ver [Response](../20-http/04-response.md)).

Flujo completo:

```
objeto que devuelve la función (Booking)
        ↓
FastAPI lo filtra y valida contra response_model (BookingResponse)
        ↓
serialización a JSON
        ↓
respuesta HTTP/JSON al cliente
```

El paso del medio es lo nuevo del módulo: sin `response_model`, FastAPI serializaría directamente lo que devuelve la función.

## Ejemplo

```python
class Booking(BaseModel):
    client: str
    service: str
    date: str
    time: str


class BookingResponse(BaseModel):
    client: str
    service: str


@app.get("/bookings/{booking_id}", response_model=BookingResponse)
def get_booking(booking_id: int):
    return bookings[booking_id]
```

## Experimentos

Con `Booking` (4 campos) y `BookingResponse` (2 campos):

| Experimento | Resultado |
| --- | --- |
| La función devuelve un `Booking` con `date` y `time`, y `response_model=BookingResponse` | La respuesta solo expone `client` y `service`; `date` y `time` no aparecen |
| `BookingResponse` exige un campo que no existe en el objeto retornado (`something: str`) | La respuesta falla con `500 Internal Server Error`: el resultado de la función no cumple el contrato |

El segundo experimento muestra que `response_model` no solo filtra: también valida. Si la salida no cumple el contrato declarado, el error es del lado del servidor (500). Ver [Validación de la respuesta](./05-response-validation.md).

## Notas

- `response_model` no es obligatorio: sin él, FastAPI serializa lo que devuelve la función.
- No modifica el objeto en memoria: el `Booking` interno conserva sus campos; solo la respuesta se construye según el contrato.
- Los campos que sobran del objeto interno se descartan al construir la salida.
- Un campo obligatorio del modelo de salida que falte en el objeto hace fallar la respuesta (500).

## Errores comunes

- Creer que `response_model` transforma los datos: no transforma, filtra y valida contra el modelo declarado.
- Creer que el modelo interno y el modelo de respuesta deben ser idénticos.
- Creer que los campos descartados "desaparecen" del objeto interno: siguen ahí; solo se excluyen de la respuesta.

## Conceptos relacionados

- [Pydantic](./01-pydantic.md)
- [Modelo interno vs modelo de respuesta](./04-internal-model-vs-response-model.md)
- [Validación de la respuesta](./05-response-validation.md)
- [Response](../20-http/04-response.md)
