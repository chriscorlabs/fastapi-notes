# Request Body

[[◀️ Anterior](./06-query-parameters.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](../30-validation/00-validation.md)]

## ¿Qué es?

El request body es el bloque de datos que el cliente envía dentro de la petición, normalmente en JSON. Transporta una representación completa del recurso que se quiere crear o actualizar.

```
POST /clients

{ "name": "Juan", "phone": "123" }
```

## ¿Por qué existe?

Los query parameters viajan en la URL como pares `clave=valor`: limitados y poco legibles para datos estructurados. Un recurso completo (nombre, teléfono, ...) necesita un formato estructurado: el cuerpo de la petición.

## ¿Cuándo utilizarlo?

En las APIs REST, el body se usa con los métodos que crean o modifican recursos:

- `POST /clients` → crea, con el recurso completo en el body.
- `PUT /clients/{id}` → reemplaza, con el recurso en el body.
- `PATCH /clients/{id}` → actualiza parcialmente.

## ¿Cómo funciona?

FastAPI detecta automáticamente que el parámetro viene del body cuando su tipo es un modelo de Pydantic. El modelo define la estructura esperada del JSON (ver [Pydantic](../30-validation/01-pydantic.md)).

```python
@app.post("/clients")
def create_client(client: Client):
    return {"cliente_creado": client.name}
```

El parámetro `client` es un modelo: FastAPI lo lee del body en lugar de la URL.

## Query Parameters ≠ Request Body

| | Query Parameter | Request Body |
| --- | --- | --- |
| Dónde viaja | En la URL, tras `?` | Dentro de la petición |
| Formato | pares `clave=valor` | JSON estructurado |
| Uso típico | Filtrar, ordenar, paginar | Crear o actualizar recursos |
| Método típico | GET | POST, PUT, PATCH |

## Ejemplo

| Petición | Datos |
| --- | --- |
| `GET /clients?status=active` | Solo filtros en la URL |
| `POST /clients` | Recurso completo en el body (JSON) |

## Notas

- El body viaja dentro de la petición, no aparece en la URL.
- GET pide un recurso y normalmente no usa body; POST, PUT y PATCH crean o modifican recursos y sí lo usan.

## Errores comunes

- Creer que POST siempre lleva los datos en la URL: los datos del recurso van en el body.
- Confundir el body con los query parameters: el body no aparece en la URL.

## Conceptos relacionados

- [Query Parameters](06-query-parameters.md)
- [Request](03-request.md)
- [Pydantic](../30-validation/01-pydantic.md)
- [Validación del Request Body](../30-validation/02-request-body-validation.md)
