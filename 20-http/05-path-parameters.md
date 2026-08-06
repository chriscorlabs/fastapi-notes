# Path Parameters

[[◀️ Anterior](./04-response.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](../30-validation/00-validation.md)]

## ¿Qué es?

Un path parameter es una parte variable de la ruta que identifica un recurso concreto. En FastAPI se declara entre llaves dentro de la ruta:

```
/bookings/{booking_id}
```

`booking_id` es el path parameter: cambia con cada petición (`/bookings/1`, `/bookings/2`, ...).

## ¿Por qué existe?

Permite que un solo endpoint sirva a todos los recursos de un tipo. Sin path parameters habría que crear una ruta por cada recurso, lo cual es inviable.

## ¿Cómo funciona?

```
GET /bookings/42
      ↓
extrae `42` de la ruta
      ↓
lo convierte al tipo declarado (int)
      ↓
lo entrega a la función
```

1. Se declara en el decorador con el parámetro entre llaves: `@app.get("/bookings/{booking_id}")`.
2. El nombre del argumento de la función debe coincidir con el nombre entre llaves.
3. FastAPI extrae el valor de la URL y lo entrega a la función.
4. Si declaras el tipo, FastAPI convierte y valida antes de ejecutar la función.

## El tipo lo decides tú

- `booking_id: int` → se espera un número entero.
- `booking_id: str` → se acepta cualquier texto, sin conversión.

Si declaras `int` y llega `/bookings/abc`, FastAPI rechaza la petición con HTTP 422 y la función no se ejecuta. El mecanismo completo está en [Validación](../30-validation/00-validation.md).

## Ejemplo

```python
@app.get("/bookings/{booking_id}")
def get_booking(booking_id: int):
    return {"booking_id": booking_id}
```

| Petición | `booking_id` | Resultado |
| --- | --- | --- |
| `GET /bookings/1` | `1` (int) | Función ejecutada |
| `GET /bookings/abc` | — | HTTP 422, función no ejecutada |

## Notas

- El nombre en la ruta y el argumento de la función deben coincidir exactamente.
- Sin type hint, el valor llega como texto; con type hint, FastAPI lo convierte antes de llamar a la función.
- El type hint no es decoración: también alimenta la documentación de Swagger.

## Errores comunes

- Usar un nombre en la ruta distinto del argumento de la función.
- Olvidar el type hint: el valor llega siempre como `str`.
- Creer que el 422 es un error del código: es la validación automática de FastAPI rechazando la petición.

## Conceptos relacionados

- [Rutas](01-routing.md)
- [Endpoints](02-endpoints.md)
- [Request](03-request.md)
- [Validación](../30-validation/00-validation.md)
