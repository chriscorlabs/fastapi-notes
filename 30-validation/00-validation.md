# Validación

[[◀️ Anterior](../20-http/10-204-no-content.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./01-pydantic.md)]

## ¿Qué es?

Validar es comprobar que el dato que llega a un endpoint coincide con lo que el endpoint espera, antes de ejecutar la función.

## ¿Por qué existe?

Sin validación, un dato mal formado llega a tu código y lo rompe, o corrompe tus datos. Validar rechaza la petición antes de que la función se ejecute.

## ¿Cómo funciona?

FastAPI valida automáticamente con los type hints que declaras en los parámetros.

```
llegada: /bookings/abc
         ↓
se espera: int
         ↓
¿es convertible? → no
         ↓
HTTP 422 (la función no se ejecuta)
```

Con `booking_id: int`, al llegar una petición:

1. FastAPI extrae el valor de la URL.
2. Intenta convertirlo al tipo declarado.
3. Si falla → responde HTTP 422 (Unprocessable Entity). La función no se ejecuta.
4. Si funciona → ejecuta la función con el valor ya convertido.

## Ejemplo

```python
@app.get("/bookings/{booking_id}")
def get_booking(booking_id: int):
    return {"booking_id": booking_id}
```

| Petición | ¿Ejecuta la función? |
| --- | --- |
| `GET /bookings/42` | Sí, con `booking_id = 42` |
| `GET /bookings/abc` | No, HTTP 422 |

## Notas

- El desarrollador define el tipo; FastAPI lo usa para validar y convertir.
- La validación ocurre antes de tu código: la función solo recibe datos válidos.
- El mecanismo aplica a todos los datos de entrada: los [query parameters](../20-http/06-query-parameters.md) se convierten y validan con su type hint (por ejemplo, `page: int` convierte `?page=2` a entero), y los [cuerpos de petición](../20-http/07-request-body.md) se validan contra un modelo de Pydantic. Ver [Validación del Request Body](02-request-body-validation.md).
- Validar el tipo no comprueba que el recurso exista: `booking_id: int` acepta `99`, pero puede que no haya ninguna reserva con ese índice. La existencia se resuelve contra el almacenamiento (persistencia en módulos posteriores). Ver [REST y recursos](../20-http/08-rest.md).

## Errores comunes

- Creer que la validación debe escribirse a mano: FastAPI la genera desde los type hints.
- No declarar el tipo: sin type hints no hay validación ni conversión.
- Confundir la validación (dato mal formado → 422) con un error de Python (excepción dentro de tu código).

## Conceptos relacionados

- [Path Parameters](../20-http/05-path-parameters.md)
- [Endpoints](../20-http/02-endpoints.md)
- [Pydantic](01-pydantic.md)
- [Validación del Request Body](02-request-body-validation.md)
- [OpenAPI](../10-foundations/04-openapi.md)
