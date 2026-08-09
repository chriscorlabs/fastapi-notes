# Request

[[◀️ Anterior](./02-endpoints.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./04-response.md)]

## ¿Qué es?

La petición (request) es el conjunto de datos que el cliente envía al servidor para solicitar o modificar un recurso. Es un objeto de HTTP: método, path, query parameters, cabeceras (headers), cookies y body.

## ¿Por qué existe?

Es la información de entrada del servidor. Para que el endpoint (la función que se ejecuta, ver [Endpoints](02-endpoints.md)) pueda trabajar, cada pieza de la petición debe llegar al código Python.

## ¿Cómo llega la información de la petición al código Python?

HTTP entrega la petición completa al servidor; FastAPI la descompone y entrega cada pieza al endpoint a través de los parámetros de la función. El endpoint no recibe "la petición" como caja: recibe los datos ya extraídos, según lo que declare en su firma.

```
HTTP Request (método, path, query, headers, cookies, body)
        ↓
FastAPI lee la petición y extrae cada dato
        ↓
los entrega como argumentos del endpoint
        ↓
el endpoint (tu función) los usa
```

## ¿Qué dato va a dónde?

FastAPI decide el origen de cada parámetro por cómo lo declaras en la función:

| Dato de la petición | Dónde viaja (HTTP) | Cómo lo recibes (FastAPI) | Archivo |
| --- | --- | --- | --- |
| Path | en la URL, después del host | argumento con el mismo nombre del patrón: `/bookings/{booking_id}` → `booking_id: int` | [Path Parameters](05-path-parameters.md) |
| Query | en la URL, tras `?` | argumento que no aparece en la ruta: `page: int` | [Query Parameters](06-query-parameters.md) |
| Body | dentro de la petición (JSON) | parámetro cuyo tipo es un modelo Pydantic | [Request Body](07-request-body.md) |
| Headers | en la petición | módulo posterior | — |
| Cookies | en la petición | módulo posterior | — |

## Ejemplo

```
POST /clients?referral=web

{ "name": "Juan", "phone": "123" }
```

- **HTTP**: método POST, path `/clients`, query `referral=web`, body con los datos del cliente.
- **FastAPI**: extrae `referral` del query y los datos del body.
- **El endpoint**: recibe esos valores como argumentos.

```python
@app.post("/clients")
def create_client(client: Client, referral: str | None = None):
    return {"cliente_creado": client.name, "referral": referral}
```

- `client` viene del body (su tipo es el modelo `Client`, ver [Request Body](07-request-body.md)).
- `referral` viene del query (argumento que no aparece en la ruta).

## Notas

- HTTP define la petición; FastAPI define cómo acceder a ella desde Python.
- El endpoint recibe datos ya extraídos y convertidos, no la petición cruda.
- Todos los datos llegan como texto; el type hint le dice a FastAPI cómo convertirlos y validarlos antes de ejecutar la función (ver [Validación](../30-validation/00-validation.md)).
- Headers y cookies existen en HTTP, pero acceder a ellos se verá en módulos posteriores.

## Errores comunes

- Creer que el endpoint recibe la petición completa y la parsea a mano.
- Confundir el origen de un dato: dónde se lee depende de cómo se declara el parámetro (¿está en la ruta? ¿es un modelo?).
- Pensar que los datos llegan con su tipo: llegan como texto y el type hint los convierte.

## Conceptos relacionados

- [HTTP](00-http.md)
- [Rutas](01-routing.md)
- [Endpoints](02-endpoints.md)
- [Path Parameters](05-path-parameters.md)
- [Query Parameters](06-query-parameters.md)
- [Request Body](07-request-body.md)
- [Response](04-response.md)
- [Validación](../30-validation/00-validation.md)
