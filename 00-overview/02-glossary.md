# Glosario

[[◀️ Anterior](./01-concepts-map.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./03-resources.md)]

Definiciones cortas. Para profundizar en un término, seguir el enlace.

- **API** — Interfaz que permite a un cliente comunicarse con un sistema sin entrar en su implementación interna.
- **HTTP** — Protocolo de comunicación basado en peticiones y respuestas sobre el que funciona la API. Ver [HTTP](../20-http/00-http.md).
- **JSON** — Formato de intercambio de datos usado en las respuestas de la API.
- **FastAPI** — Framework ASGI de Python para construir APIs con anotaciones de tipos. Ver [FastAPI](../10-foundations/01-fastapi.md).
- **ASGI** — Especificación que define cómo una aplicación Python se comunica con un servidor web, soportando código síncrono y asíncrono. Ver [ASGI](../10-foundations/02-asgi.md).
- **WSGI** — Predecesor síncrono de ASGI.
- **Uvicorn** — Servidor ASGI que escucha conexiones y entrega las peticiones a la aplicación. Ver [Uvicorn](../10-foundations/03-uvicorn.md).
- **OpenAPI** — Especificación que describe una API; FastAPI la genera automáticamente desde el código. Ver [OpenAPI](../10-foundations/04-openapi.md).
- **Swagger UI** — Interfaz interactiva que renderiza el esquema OpenAPI en `/docs`.
- **Entorno virtual** — Aislamiento de las dependencias de Python por proyecto.
- **Endpoint** — Ruta + método HTTP de una API. Ver [Endpoints](../20-http/02-endpoints.md).
- **Ruta (Route)** — Parte de la URL que identifica el recurso dentro del servidor. Ver [Rutas](../20-http/01-routing.md).
- **Path Parameter** — Parte variable de la ruta que identifica un recurso concreto, como `/bookings/{booking_id}`. Ver [Path Parameters](../20-http/05-path-parameters.md).
- **Query Parameter** — Dato que viaja en la URL tras `?` para filtrar, ordenar o paginar, sin formar parte de la ruta. Ver [Query Parameters](../20-http/06-query-parameters.md).
- **Request Body** — Bloque de datos (JSON) que viaja dentro de la petición con la representación completa de un recurso. Ver [Request Body](../20-http/07-request-body.md).
- **Pydantic** — Librería de validación de datos que FastAPI usa internamente; define la estructura esperada mediante clases basadas en `BaseModel`. Ver [Pydantic](../30-validation/01-pydantic.md).
- **REST** — Estilo de diseño de APIs en el que el recurso se nombra en la ruta y la acción se expresa con el método HTTP. Ver [REST y recursos](../20-http/08-rest.md).
- **CRUD** — Las cuatro operaciones básicas sobre un recurso: Create (POST), Read (GET), Update (PUT), Delete (DELETE).
- **Type hint** — Anotación de tipos de Python (por ejemplo `booking_id: int`) que FastAPI usa para validar, convertir y documentar. Ver [Path Parameters](../20-http/05-path-parameters.md) y [Validación](../30-validation/00-validation.md).
- **Serialización** — Conversión de un objeto Python a JSON que hace FastAPI antes de responder.
- **Status code** — Número de tres dígitos que informa del resultado de la petición. Ver [Status codes HTTP](../20-http/09-status-codes.md).
- **204 No Content** — Status code de éxito sin body. Ver [204 No Content](../20-http/10-204-no-content.md).
- **HTTPException** — Excepción de FastAPI que se convierte automáticamente en una respuesta HTTP con el status code y detalle indicados. Ver [HTTPException](../20-http/11-http-exception.md).
- **Refactorización** — Reorganizar código existente para hacerlo más claro o mantenible, sin cambiar su comportamiento externo. Ver [Refactorización](../20-http/12-refactorizacion.md).
- **ID del recurso** — Identificador único que el servidor asigna a cada recurso, distinto de la posición en una lista o de la URI. Ver [REST y recursos](../20-http/08-rest.md).
- **Location header** — Header HTTP que indica al cliente la URI del recurso recién creado, típicamente en respuestas 201 Created. Ver [Response](../20-http/04-response.md).
- **response_model** — Modelo de Pydantic que define el contrato de salida de un endpoint. Ver [response_model](../30-validation/03-response-model.md).
- **Modelo de respuesta** — Modelo que define la estructura pública que el endpoint expone al cliente. Ver [Modelo interno vs modelo de respuesta](../30-validation/04-internal-model-vs-response-model.md).
- **Request / Response** — Petición enviada por el cliente y respuesta devuelta por el servidor.
- **SQLite** — Base de datos embebida que almacena toda la base de datos en un solo archivo, sin necesidad de un servidor externo. Ver [SQLite](../40-database/01-sqlite.md).
- **Engine** — Objeto de SQLAlchemy que gestiona la conexión con la base de datos a partir de una URL. Ver [Engine](../40-database/02-engine.md).
- **DeclarativeBase** — Clase base de SQLAlchemy de la que heredan los modelos ORM para representar tablas. Ver [Declarative Base](../40-database/03-declarative-base.md).
- **Modelo ORM** — Clase Python que representa una tabla de la base de datos, definida heredando de DeclarativeBase. Ver [Modelos ORM vs Pydantic](../40-database/04-orm-models.md).
- **Session** — Zona de trabajo de SQLAlchemy para leer y modificar registros; se obtiene por petición mediante `get_db()` y `Depends`. Ver [Sessions](../40-database/05-sessions.md).
- **sessionmaker** — Fábrica de sesiones de SQLAlchemy; no es una sesión, sino una función que crea sesiones. Ver [Sessions](../40-database/05-sessions.md).
- **create_all** — Método que crea las tablas en la base de datos a partir de los modelos ORM definidos. Ver [Creación de tablas](../40-database/06-table-creation.md).
- **commit** — Confirma y persiste todos los cambios acumulados en una sesión de SQLAlchemy. Ver [CRUD con SQLAlchemy](../40-database/07-crud-database.md).
- **refresh** — Recarga un objeto ORM desde la base de datos, actualizando campos como el `id` generado por la primary key. Ver [CRUD con SQLAlchemy](../40-database/07-crud-database.md).
