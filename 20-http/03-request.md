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
- Cabeceras (headers) y cuerpo (body): se añaden en módulos posteriores.

Por ahora las peticiones usan método + ruta; los path parameters ya forman parte de la ruta.

## Ejemplo

```
GET /bookings
GET /bookings/1
```

El cliente pide con GET la ruta `/bookings` (la lista de reservas) o un recurso concreto `/bookings/1`.

## Notas

- El método es parte esencial de la petición: `GET /` y `POST /` no son la misma petición.
- Los [path parameters](05-path-parameters.md) son valores variables dentro de la ruta; los query parameters se verán más adelante.

## Errores comunes

- Confundir la petición con la respuesta.
- Olvidar el método HTTP y quedarse solo con la ruta.

## Conceptos relacionados

- [HTTP](00-http.md)
- [Rutas](01-routing.md)
- [Endpoints](02-endpoints.md)
- [Path Parameters](05-path-parameters.md)
- [Response](04-response.md)
