# Rutas

[[◀️ Anterior](./00-http.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./02-endpoints.md)]

## ¿Qué es?

El routing es el mecanismo con el que FastAPI decide qué código ejecutar para cada petición. El cliente envía una petición con un método HTTP y un path (`GET /bookings/1`); el routing compara método + path contra las rutas registradas y, si hay coincidencia, ejecuta la función asociada.

## ¿Por qué existe?

Sin routing, el servidor no sabría distinguir una petición de otra: no habría forma de asociar `GET /bookings` con la función que debe responderla.

## ¿Cómo funciona?

Path vs ruta:

```
http://127.0.0.1:8000/clients/1
└──── scheme ──┘ └─ host:puerto ─┘ └─ path ─┘
```

- **Path**: la parte de la URL que identifica el recurso dentro del servidor (`/clients/1`). Viaja en la petición; es un dato de entrada.
- **Ruta (patrón)**: la regla declarada en FastAPI, que puede incluir partes variables (`/clients/{client_id}`). No viaja en la petición: vive en la aplicación.
- **Routing**: la decisión "¿qué regla coincide con este método + path?".

Los query parameters (`?status=active`) son parte de la URL, no del path: la coincidencia de routing no cambia al añadirlos (ver [Query Parameters](06-query-parameters.md)).

El decorador registra una regla:

```python
@app.get("/health")
def health():
    return {"status": "ok"}
```

`/health` es la regla (ruta) y GET es el método que la regla acepta. La función que se ejecuta al coincidir (`health`) se llama endpoint (ver [Endpoints](02-endpoints.md)).

Al llegar una petición:

```
GET /health
   ↓
El Router compara método + path contra las rutas registradas
   ↓
coincide con la regla GET /health
   ↓
se ejecuta la función asociada (health)
```

FastAPI realiza esta comparación con el Router de Starlette que integra.

## Ejemplo

| Petición | Path | Regla registrada | Resultado del routing |
| --- | --- | --- | --- |
| `GET /` | `/` | `/` | coincide → ejecuta `root()` |
| `GET /health` | `/health` | `/health` | coincide → ejecuta `health()` |
| `GET /bookings/1` | `/bookings/1` | `/bookings/{booking_id}` | coincide → ejecuta `get_booking(1)` |
| `DELETE /bookings` | `/bookings` | solo `GET /bookings` y `POST /bookings` | coincide el path, no el método → HTTP 405 |
| `GET /desconocido` | `/desconocido` | ninguna | no coincide → HTTP 404 |

## Notas

- La ruta no incluye scheme, host ni puerto.
- El routing usa método + path: `GET /bookings` y `POST /bookings` son reglas distintas aunque compartan path.
- Un path con partes variables se declara entre llaves: es un path parameter (ver [Path Parameters](05-path-parameters.md)).
- Si no coincide ninguna ruta, se responde 404; si coincide el path pero no el método, 405.

## Errores comunes

- Llamar "URL" a lo que es el path.
- Creer que la ruta por sí sola decide qué se ejecuta: la coincidencia es método + path.
- Confundir la regla (ruta) con lo que se ejecuta (endpoint): se aclara en [Endpoints](02-endpoints.md).

## Conceptos relacionados

- [HTTP](00-http.md)
- [Endpoints](02-endpoints.md)
- [Path Parameters](05-path-parameters.md)
- [Ciclo de vida de una petición](../10-foundations/05-request-lifecycle.md)
