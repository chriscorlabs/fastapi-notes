# HTTP

[[◀️ Anterior](../10-foundations/05-request-lifecycle.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./01-routing.md)]

## ¿Qué es?

HTTP (HyperText Transfer Protocol) es el protocolo de comunicación sobre el que funciona la API: todo lo que haremos es request/response.

## ¿Por qué existe?

Define un lenguaje común entre cliente y servidor: cómo se pide un recurso y cómo se responde.

Gracias a esto, el cliente no necesita conocer la implementación interna del sistema. Solo necesita la interfaz: la API.

## ¿Cómo funciona?

```
Cliente
↓
GET /bookings
↓
Servidor
↓
JSON
```

Un cliente envía una petición (método + ruta) y el servidor devuelve una respuesta (código de estado + cuerpo, normalmente JSON).

## Índice del módulo

Cada archivo responde una pregunta y puede leerse de forma independiente:

| Pregunta | Archivo |
| --- | --- |
| ¿Cómo se decide qué código ejecutar para una petición? | [Rutas](01-routing.md) |
| ¿Qué representa un endpoint? | [Endpoints](02-endpoints.md) |
| ¿Cómo llega la petición al código Python? | [Request](03-request.md) |
| ¿Cómo se convierte el resultado en respuesta HTTP? | [Response](04-response.md) |
| ¿Qué es un path parameter? | [Path Parameters](05-path-parameters.md) |
| ¿Qué es un query parameter? | [Query Parameters](06-query-parameters.md) |
| ¿Qué es el request body? | [Request Body](07-request-body.md) |
| ¿Cómo se modela una API REST? | [REST y recursos](08-rest.md) |

El recorrido completo de una petición, de principio a fin, está explicado en [Ciclo de vida de una petición](../10-foundations/05-request-lifecycle.md).

## Ejemplo

Una petición como `GET /bookings` pide la lista de reservas; el servidor responde con el recurso en formato JSON.

## Notas

- Piensa en un restaurante: el cliente habla con el mesero, no entra a la cocina. La API es el mesero entre el cliente y la implementación interna.
- En este proyecto, API y HTTP van de la mano: la API es la interfaz, HTTP es el protocolo que usa.

## Errores comunes

- Exponer la implementación interna (por ejemplo, detalles de la base de datos) en las respuestas.
- Confundir la API (interfaz) con el servidor que la sirve.

## Conceptos relacionados

- [FastAPI](../10-foundations/01-fastapi.md)
- [Configuración del proyecto](../10-foundations/00-project-setup.md)
