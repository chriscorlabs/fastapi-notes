# Request

[[◀️ Anterior](./02-endpoints.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](./04-response.md)]

## ¿Qué es?

La petición (request) que el cliente envía al servidor para solicitar un recurso.

## ¿Por qué existe?

Es la forma en que el cliente comunica qué recurso quiere y con qué intención.

## ¿Cómo funciona?

Una petición HTTP se compone de:

- **Método HTTP**: la acción (GET, POST, PUT, DELETE...).
- **Ruta**: el recurso al que se dirige.
- Cabeceras (headers) y cuerpo (body): se añaden en módulos posteriores.

En este módulo las peticiones solo usan método + ruta.

## Ejemplo

```
GET /bookings
```

El cliente pide con GET la ruta `/bookings` (la lista de reservas).

## Notas

- El método es parte esencial de la petición: `GET /` y `POST /` no son la misma petición.
- Los path parameters y query parameters se ven en el módulo 2.

## Errores comunes

- Confundir la petición con la respuesta.
- Olvidar el método HTTP y quedarse solo con la ruta.

## Conceptos relacionados

- [HTTP](00-http.md)
- [Rutas](01-routing.md)
- [Endpoints](02-endpoints.md)
- [Response](04-response.md)
