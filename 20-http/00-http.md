# HTTP

[[◀️ Anterior](../10-foundations/05-request-lifecycle.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](./01-routing.md)]

## ¿Qué es?

HTTP (HyperText Transfer Protocol) es el protocolo de comunicación sobre el que funciona la API: todo lo que haremos es request/response.

---

## ¿Por qué existe?

Define un lenguaje común entre cliente y servidor: cómo se pide un recurso y cómo se responde.

Gracias a esto, el cliente no necesita conocer la implementación interna del sistema. Solo necesita la interfaz: la API.

---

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

---

## Ejemplo

Una petición como `GET /bookings` pide la lista de reservas; el servidor responde con el recurso en formato JSON.

---

## Notas

- Piensa en un restaurante: el cliente habla con el mesero, no entra a la cocina. La API es el mesero entre el cliente y la implementación interna.
- En este proyecto, API y HTTP van de la mano: la API es la interfaz, HTTP es el protocolo que usa.

---

## Errores comunes

- Exponer la implementación interna (por ejemplo, detalles de la base de datos) en las respuestas.
- Confundir la API (interfaz) con el servidor que la sirve.

---

## Conceptos relacionados

- [FastAPI](../10-foundations/01-fastapi.md)
- [Configuración del proyecto](../10-foundations/00-project-setup.md)
