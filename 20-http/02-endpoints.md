# Endpoints

[[◀️ Anterior](./01-routing.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./03-request.md)]

## ¿Qué es?

Un endpoint es la combinación de un método HTTP y una ruta, asociada a una función Python que se ejecuta cuando llega una petición que coincide.

## ¿Por qué existe?

Es la unidad básica de la API: cada recurso o acción del negocio se expone como un endpoint.

## ¿Cómo funciona?

El decorador `@app.get()` hace dos cosas:

1. Declara el método (GET) y la ruta (`"/"`).
2. Asocia la función decorada a esa combinación.

```
Método + Ruta
      ↓
    Router
      ↓
Función Python
```

FastAPI guarda esa asociación en su router interno: el enrutador de Starlette que FastAPI integra.

Cuando llega una petición, el Router compara método + ruta contra los endpoints registrados. Si coincide, ejecuta la función.

```python
@app.get("/")
def root():
    return {"message": "Hola Barbería API"}
```

Registra `GET /` → función `root`.

Qué hace FastAPI con lo que la función devuelve se ve en [Response](04-response.md).

## Comparaciones

### Ruta ≠ Endpoint

- **Ruta**: solo identifica el recurso. Ejemplo: `/clients/1`.
- **Endpoint**: añade el método y la función. Ejemplo: `GET /clients/1` → `get_client()`.

Dos peticiones con la misma ruta pero distinto método no son el mismo endpoint.

## Ejemplo

| Código | Endpoint registrado |
| --- | --- |
| `@app.get("/")` | `GET /` |
| `@app.get("/health")` | `GET /health` |

## Notas

- El decorador convierte la función en un manejador de esa ruta y método.
- FastAPI decide qué función ejecutar comparando método + ruta de la petición con los endpoints registrados.
- La misma ruta puede registrar varios endpoints, uno por método: `GET /bookings/{booking_id}` y `DELETE /bookings/{booking_id}` son distintos (ver [REST y recursos](08-rest.md)).
- Si la ruta existe pero no hay operación registrada para el método recibido, FastAPI responde HTTP 405 Method Not Allowed.

## Errores comunes

- Definir la función sin decorador: no se registra ningún endpoint y la ruta no existe.
- Creer que la ruta sola basta: sin el método HTTP no hay coincidencia.

## Conceptos relacionados

- [Rutas](01-routing.md)
- [Request](03-request.md)
- [REST y recursos](08-rest.md)
- [Ciclo de vida de una petición](../10-foundations/05-request-lifecycle.md)
