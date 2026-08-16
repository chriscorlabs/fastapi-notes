# 204 No Content

[[◀️ Anterior](./09-status-codes.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](../30-validation/00-validation.md)]

## ¿Qué es?

`204 No Content` es un status code de la familia 2xx que indica que la operación fue **exitosa pero la respuesta no incluye body**.

Es la respuesta natural de un `DELETE`: tras eliminar la reserva, no hay datos que entregar.

## ¿Cómo funciona?

```python
@app.delete("/bookings/{booking_id}", status_code=204)
def delete_booking(booking_id: int):
    bookings.pop(booking_id)
```

El cliente recibe únicamente:

```
HTTP/1.1 204 No Content
```

Status code y headers, sin body. Una respuesta `204` no transporta contenido.

## 204 No Content ≠ `{}`

No confundir "sin body" con "body vacío":

```
204 No Content   → la respuesta no tiene body
{}               → un JSON (objeto vacío) enviado como body
```

`{}` sigue siendo contenido: el servidor envía esos bytes como JSON. En un `204` no se envía ningún byte de contenido.

## ¿Y si queremos confirmar con un mensaje?

Un `DELETE` también puede responder `200 OK` con un JSON:

```python
@app.delete("/bookings/{booking_id}")
def delete_booking(booking_id: int):
    bookings.pop(booking_id)
    return {"message": "Booking deleted"}
```

El cliente recibe:

```
HTTP/1.1 200 OK
Content-Type: application/json

{"message": "Booking deleted"}
```

- `200 + {"message": ...}` — cuando queremos entregar información adicional al cliente.
- `204 No Content` — cuando la operación fue exitosa y no hay nada más que decir. Es la opción habitual para `DELETE` en REST.

## Notas

- `204` es un éxito (`2xx`): no indica que "no pasó nada", indica que la operación se completó sin contenido que devolver.
- La ausencia de body no implica ausencia de headers: la respuesta puede seguir llevando metadatos.
- En un `204` el cliente debe leer el status code, no un body: no hay body que leer.

## Errores comunes

- Confundir `204 No Content` con el JSON `{}`: el primero no envía body, el segundo sí (es un JSON).
- Esperar un body en una respuesta `204`.
- Creer que `204` significa que la operación falló o no se ejecutó.

## Conceptos relacionados

- [Status codes HTTP](./09-status-codes.md)
- [Response](./04-response.md)
- [REST y recursos](./08-rest.md)
