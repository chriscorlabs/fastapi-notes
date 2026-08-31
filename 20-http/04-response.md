# Response

[[◀️ Anterior](./03-request.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./05-path-parameters.md)]

## ¿Qué es?

La respuesta HTTP que el cliente recibe. Es el resultado del endpoint (un objeto Python, ver [Endpoints](02-endpoints.md)) después de que FastAPI lo serializa y lo empaqueta en un HTTP Response.

## ¿Por qué existe?

El cliente no puede consumir un objeto Python directamente: HTTP intercambia texto. Ese paso de objeto Python a respuesta HTTP es lo que hace posible que el cliente reciba los datos.

## ¿Cómo se convierte el resultado del endpoint en una respuesta HTTP?

```
valor de retorno (objeto Python)
        ↓
FastAPI (serialización y manejo de la respuesta)
        ↓
HTTP Response
```

1. La función devuelve un objeto Python: `dict`, `list`, `str`, `int` o `bool`.
2. FastAPI elige el status code (200 por defecto) y el Content-Type JSON, y serializa el objeto a JSON.
3. Starlette materializa el HTTP Response (`JSONResponse`) que transporta el cuerpo.
4. Uvicorn escribe la respuesta como bytes HTTP en el cable.

## ¿Quién hace qué?

- **Tu función (endpoint)**: devuelve un objeto Python (`dict`, `list`, `str`, ...). No devuelve la respuesta HTTP.
- **FastAPI**: elige el status code y el Content-Type JSON, y convierte el objeto a datos compatibles con JSON.
- **Starlette**: materializa el HTTP Response (`JSONResponse`) que transporta el cuerpo.
- **Uvicorn**: escribe la respuesta como bytes HTTP en el cable.

Cuando la función devuelve un modelo de Pydantic en lugar de un `dict`, FastAPI lo serializa igual (ver [Pydantic](../30-validation/01-pydantic.md)); si además declaras `response_model`, la salida se filtra y valida contra ese modelo antes de serializar (ver [response_model](../30-validation/03-response-model.md)).

Serialización automática de tipos básicos:

| Objeto Python | Resultado JSON |
| --- | --- |
| `dict` | objeto `{...}` |
| `list` | arreglo `[...]` |
| `str` | string |
| `int` | number |
| `bool` | `true` / `false` |

## Ejemplo

```python
@app.get("/")
def root():
    return {"message": "Hola Barbería API"}
```

- En Python: la función devuelve un `dict`.
- En el cliente: `{"message": "Hola Barbería API"}` con status 200.

Error de Python vs error del framework:

```python
return ok      # NameError: `ok` no está definido → excepción de Python
return "ok"    # str válido → respuesta 200 con "ok"
```

- **Error de Python**: ocurre al ejecutar tu código (traceback en la terminal). No es una respuesta diseñada por el framework.
- **Error del framework**: la petición no se procesa correctamente y FastAPI responde con un status de error.

## Notas

- `dict` ≠ JSON: el `dict` vive en Python, el JSON vive en el cable. FastAPI es el traductor.
- FastAPI decide el Content-Type JSON y el status code 200 por defecto.
- La serialización es automática para tipos básicos; para modelos (Pydantic) y `response_model` ver [response_model](../30-validation/03-response-model.md).
- Una respuesta HTTP puede incluir headers además del body. Ver [Location header](#location-header).

## Location header

Una respuesta `201 Created` puede incluir el header `Location` para comunicar al cliente dónde se encuentra el recurso recién creado:

```python
@app.post("/bookings", status_code=201)
def create_booking(booking: Booking):
    booking.id = next_booking_id
    bookings.append(booking)
    next_booking_id += 1

    response.headers["Location"] = f"/bookings/{booking.id}"
    return booking
```

El cliente recibe:

```
HTTP/1.1 201 Created
Location: /bookings/7
Content-Type: application/json

{"id": 7, "client": "Juan", ...}
```

`Location` y el `id` del JSON cumplen funciones distintas:

- **`id` en el body** — el identificador del recurso, para que el cliente lo use internamente.
- **`Location` en el header** — la URI mediante la cual la API expone ese recurso, para que el cliente pueda acceder a él directamente.

No son sustitutos: el ID identifica el booking; la URI es la dirección donde vive.

## Errores comunes

- Pensar que `return` entrega JSON directamente: entrega objetos Python que FastAPI serializa.
- Confundir el valor de retorno (objeto Python) con la respuesta HTTP que recibe el cliente.
- Confundir un error de Python (traceback) con una respuesta de error HTTP del framework.

## Conceptos relacionados

- [Request](03-request.md)
- [Endpoints](02-endpoints.md)
- [response_model](../30-validation/03-response-model.md)
- [Status codes HTTP](./09-status-codes.md)
- [HTTPException](./11-http-exception.md)
- [Ciclo de vida de una petición](../10-foundations/05-request-lifecycle.md)
