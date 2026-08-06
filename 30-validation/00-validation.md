# Validación

[[◀️ Anterior](../20-http/06-query-parameters.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](../90-reference/commands.md)]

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
- El mecanismo aplica a todos los datos de entrada, no solo a los path parameters: los [query parameters](../20-http/06-query-parameters.md) se convierten y validan igual con su type hint (por ejemplo, `page: int` convierte `?page=2` a entero).
- Este mecanismo, potenciado por Pydantic, validará también los cuerpos de petición en módulos posteriores.

## Errores comunes

- Creer que la validación debe escribirse a mano: FastAPI la genera desde los type hints.
- No declarar el tipo: sin type hints no hay validación ni conversión.
- Confundir la validación (dato mal formado → 422) con un error de Python (excepción dentro de tu código).

## Conceptos relacionados

- [Path Parameters](../20-http/05-path-parameters.md)
- [Endpoints](../20-http/02-endpoints.md)
- [OpenAPI](../10-foundations/04-openapi.md)
