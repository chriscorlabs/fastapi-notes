# Status codes HTTP

[[◀️ Anterior](./08-rest.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./10-204-no-content.md)]

## ¿Qué es?

El **status code** es el número de tres dígitos que el servidor envía al comienzo de la respuesta HTTP para indicar cómo terminó el procesamiento de la petición.

El status code no es opcional: toda respuesta HTTP lo incluye.

## Partes de una respuesta HTTP

Una respuesta HTTP tiene tres partes:

```
Status Code
Headers
Body (opcional)
```

Vista cruda:

```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 29

{"message": "Hola Barbería API"}
```

- **Línea de estado** — la primera línea: versión HTTP + status code + frase asociada (`200 OK`).
- **Headers** — metadatos sobre la respuesta (`Content-Type`, tamaño, ...).
- **Body** — el contenido que se envía, normalmente JSON. **Es opcional**: puede no existir.

## Familias de status codes

Los códigos se agrupan en familias por el primer dígito:

| Familia | Significado | Códigos que conocemos |
| --- | --- | --- |
| 2xx | Éxito | `200 OK`, `204 No Content` |
| 4xx | El error es del cliente | `422 Unprocessable Entity` |
| 5xx | El error es del servidor | `500 Internal Server Error` |

- `422` lo vimos en la [Validación del Request Body](../30-validation/02-request-body-validation.md): los datos de entrada no cumplen el modelo declarado.
- `500` lo vimos experimentalmente al probar `response_model`: la salida del endpoint no cumplía el contrato declarado.
- El resto de códigos (400, 404, 401, ...) se estudiarán en módulos posteriores.

## ¿Cómo funciona en FastAPI?

FastAPI responde con status code `200 OK` por defecto. Se cambia con el parámetro `status_code` del decorador:

```python
@app.delete("/bookings/{booking_id}", status_code=204)
def delete_booking(booking_id: int):
    bookings.pop(booking_id)
```

El status code queda declarado en un solo lugar: el decorador. Ver [204 No Content](./10-204-no-content.md).

## Notas

- El status code informa del **resultado de la operación**; el body informa del **contenido**. Son cosas independientes.
- `2xx` siempre indica éxito, pero no implica que haya body.
- El primer dígito basta para saber quién falló: `4xx` (cliente) vs `5xx` (servidor).

## Errores comunes

- Juzgar el resultado de una petición solo por el body: el status code es la fuente de verdad.
- Confundir un `4xx` (la petición era incorrecta) con un `5xx` (el servidor falló al procesarla).
- Creer que toda respuesta con status `2xx` trae un body.

## Conceptos relacionados

- [Response](./04-response.md)
- [204 No Content](./10-204-no-content.md)
- [Endpoints](./02-endpoints.md)
- [Validación del Request Body](../30-validation/02-request-body-validation.md)
