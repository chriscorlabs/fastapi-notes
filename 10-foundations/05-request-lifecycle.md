# Ciclo de vida de una petición

[[◀️ Anterior](./04-openapi.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](../20-http/00-http.md)]

## ¿Qué es?

El recorrido completo que hace una petición desde que el cliente la envía hasta que recibe una respuesta.

## ¿Por qué existe?

Permite saber en qué etapa falla una petición y por qué, en lugar de tratar a la API como una caja negra.

## ¿Cómo funciona?

```
Cliente
↓ HTTP Request
Uvicorn
↓
FastAPI
↓
Router
↓
Endpoint
↓
Objeto Python
↓ JSON
↓ HTTP Response
Cliente
```

1. El cliente envía un HTTP Request (método + ruta).
2. Uvicorn escucha en el puerto y entrega la petición a FastAPI mediante ASGI.
3. El Router interno de FastAPI busca el endpoint que coincide con el método y la ruta.
4. Se ejecuta la función asociada a ese endpoint.
5. La función devuelve un objeto Python (`dict`, `list`, `str`, `int`, `bool`).
6. FastAPI lo serializa a JSON y lo envuelve en un HTTP Response.

## Ejemplo

`GET /` ejecuta la función `root`, que devuelve `{"message": "Hola Barbería API"}`; el cliente recibe ese diccionario como JSON con status 200.

## Notas

- El cliente nunca ve el objeto Python: solo ve su versión JSON.
- El Router es el componente interno que asocia método + ruta con una función.

## Errores comunes

- Pensar que la función devuelve JSON directamente: devuelve objetos Python y FastAPI serializa.
- No distinguir un error de Python (excepción dentro de la función) de un error del framework (la petición no se procesa como se espera).

## Conceptos relacionados

- [Uvicorn](03-uvicorn.md)
- [FastAPI](01-fastapi.md)
- [Rutas](../20-http/01-routing.md)
- [Endpoints](../20-http/02-endpoints.md)
- [Response](../20-http/04-response.md)
