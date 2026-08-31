# HTTPException

[[◀️ Anterior](./10-204-no-content.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./12-refactorizacion.md)]

## ¿Qué es?

`HTTPException` es una excepción que FastAPI convierte automáticamente en una respuesta HTTP con el status code y el detalle que le indiques. En lugar de devolver una respuesta de error manualmente, levantas una excepción y FastAPI se encarga del resto.

```python
from fastapi import HTTPException

raise HTTPException(
    status_code=404,
    detail="Booking not found"
)
```

## ¿Por qué existe?

En la lógica del negocio detectamos condiciones que deben traducirse en respuestas de error: un recurso no existe, un dato es inválido, el usuario no tiene permiso. `HTTPException` permite convertir esa condición detectada en una respuesta HTTP apropiada sin escribir código repetitivo de manejo de respuestas.

## ¿Cómo funciona?

```
código del endpoint detecta una condición
        ↓
raise HTTPException(status_code=404, detail="Booking not found")
        ↓
FastAPI intercepta la excepción
        ↓
construye una respuesta HTTP con status 404 y body {"detail": "Booking not found"}
        ↓
el cliente recibe la respuesta de error
```

La función se interrumpe en el punto donde se levanta la excepción: el código que sigue no se ejecuta.

## Ejemplo

```python
@app.get("/bookings/{booking_id}")
def get_booking(booking_id: int):
    for booking in bookings:
        if booking.id == booking_id:
            return booking

    raise HTTPException(
        status_code=404,
        detail="Booking not found"
    )
```

| Situación | Resultado |
| --- | --- |
| Se encuentra el booking | Se devuelve el recurso con status 200 |
| No se encuentra ningún booking | Se levanta HTTPException → respuesta 404 |

## Error esperado vs error inesperado

No es lo mismo un error que podemos manejar explícitamente que una excepción no controlada:

| Tipo | Ejemplo | Status code | Quién lo causa |
| --- | --- | --- | --- |
| Error esperado | Recurso no existe | `404 Not Found` | El cliente pide algo que no está |
| Excepción no controlada | Error inesperado de Python | `500 Internal Server Error` | Algo falló en el servidor |

- `404`: sabemos que puede ocurrir y lo tratamos con `HTTPException`.
- `500`: no lo esperamos; FastAPI convierte la excepción no manejada en una respuesta de error del servidor.

El cliente debe poder distinguir ambos casos: el primero es parte del flujo normal; el segundo indica un problema en el servidor.

## Notas

- `HTTPException` es de `fastapi`, no de Python estándar. FastAPI la intercepta y la convierte en respuesta HTTP.
- El campo `detail` es el mensaje que el cliente recibe. No expongas información interna del servidor en el detalle.
- Puedes levantar `HTTPException` en cualquier punto de la función: antes, durante o después de la lógica del negocio.
- Si no hay `try/except` que capture la excepción, FastAPI la maneja automáticamente.

## Errores comunes

- Usar `HTTPException` para errores que no son HTTP (por ejemplo, errores de validación de negocio que no tienen un status code apropiado).
- Exponer detalles internos del servidor en el campo `detail` (stack traces, rutas de archivos, etc.).
- Creer que `HTTPException` detiene el proceso del servidor: solo interrumpe la ejecución de la función actual.

## Conceptos relacionados

- [Status codes HTTP](./09-status-codes.md)
- [Response](./04-response.md)
- [Endpoints](./02-endpoints.md)
- [REST y recursos](./08-rest.md)
