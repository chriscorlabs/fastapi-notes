# OpenAPI

[[◀️ Anterior](./03-uvicorn.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](./05-request-lifecycle.md)]

## ¿Qué es?

OpenAPI es una especificación que describe una API: sus rutas, métodos, parámetros y esquemas de datos. FastAPI la genera automáticamente a partir del código, a medida que se construye la API.

## ¿Por qué existe?

Para que la documentación nunca se desincronice del código. Al generarse desde el propio código (rutas y anotaciones de tipos), siempre refleja el estado real de la API, sin escribir documentación a mano.

## ¿Cómo funciona?

1. FastAPI construye el esquema OpenAPI a partir de las rutas registradas y sus anotaciones de tipos.
2. El esquema se expone como JSON en `/openapi.json`.
3. Swagger UI (`/docs`) y ReDoc (`/redoc`) renderizan ese esquema como documentación interactiva.

Cuanto más preciso es el tipado de una función, más precisa es la documentación generada.

## Ejemplo

Al ejecutar el proyecto:

- http://127.0.0.1:8000/docs — documentación interactiva (Swagger UI).
- http://127.0.0.1:8000/openapi.json — el esquema OpenAPI en crudo.

Para cada endpoint registrado, la documentación muestra su método, ruta, parámetros y esquema de respuesta.

## Notas

- La documentación no se escribe: se declara. Las anotaciones de tipos de las funciones definen los esquemas.
- Con modelos de Pydantic, Swagger genera automáticamente un editor JSON para el body de cada endpoint, construido a partir del esquema del modelo. Ver [Pydantic](../30-validation/01-pydantic.md).
- Swagger UI no decide qué operaciones existen: renderiza los endpoints que FastAPI ya registró.
- Swagger UI es una herramienta clave durante desarrollo y pruebas.

## Errores comunes

- Creer que `/docs` es documentación escrita a mano: es un render del esquema OpenAPI generado.
- Pensar que la documentación puede desactualizarse: se regenera en cada arranque del servidor.

## Conceptos relacionados

- [FastAPI](01-fastapi.md)
- [Configuración del proyecto](00-project-setup.md)
- [Response](../20-http/04-response.md)
