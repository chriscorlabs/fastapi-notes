# Request

[[◀️ Anterior](./02-endpoints.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](./04-response.md)]

## ¿Qué es?

La petición (request) que el cliente envía al servidor para solicitar un recurso.

## ¿Por qué existe?

Es la forma en que el cliente comunica qué recurso quiere y con qué intención.

## ¿Cómo funciona?

Una petición HTTP se compone de:

- **Método HTTP**: la acción (GET, POST, PUT, DELETE...).
- **Ruta**: el recurso al que se dirige. La ruta puede incluir partes variables (path parameters), como `/bookings/{booking_id}`.
- **Query Parameters**: datos que viajan en la URL tras `?`, para filtrar, ordenar o paginar (`/bookings?date=2026-08-06`).
- **Request Body**: bloque de datos (JSON) que transporta la representación completa de un recurso, usado por POST, PUT o PATCH. Ver [Request Body](07-request-body.md).
- Cabeceras (headers): se añaden en módulos posteriores.

Por ahora las peticiones cubren método + ruta, query parameters y request body; quedan las cabeceras (headers) para módulos posteriores.

## Ejemplo

```
GET /bookings
GET /bookings/1
GET /bookings?status=confirmed
POST /clients
```

El cliente pide con GET la lista de reservas (`/bookings`), un recurso concreto (`/bookings/1`) o una lista filtrada (`/bookings?status=confirmed`); con POST crea un recurso enviando sus datos en el body.

## Notas

- El método es parte esencial de la petición: `GET /` y `POST /` no son la misma petición.
- La URL no contiene el método HTTP: `http://.../bookings` no dice si es GET o POST. Método y ruta son componentes separados de la petición.
- El navegador, al navegar directamente a una URL, envía normalmente una petición GET.
- Los [path parameters](05-path-parameters.md) son valores variables dentro de la ruta; los [query parameters](06-query-parameters.md) viajan en la URL, tras `?`, sin alterar la ruta; el [request body](07-request-body.md) viaja dentro de la petición.

## Errores comunes

- Confundir la petición con la respuesta.
- Olvidar el método HTTP y quedarse solo con la ruta.

## Conceptos relacionados

- [HTTP](00-http.md)
- [Rutas](01-routing.md)
- [Endpoints](02-endpoints.md)
- [Path Parameters](05-path-parameters.md)
- [Query Parameters](06-query-parameters.md)
- [Request Body](07-request-body.md)
- [REST y recursos](08-rest.md)
- [Response](04-response.md)
