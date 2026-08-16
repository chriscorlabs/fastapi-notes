# Roadmap - FastAPI Backend (Proyecto Barbería API)

[[🔼 Inicio](../README.md)] [[Siguiente ▶️](./01-concepts-map.md)]

## Objetivo

Construir una API REST completa utilizando FastAPI, comprendiendo cada decisión de diseño y no solo aprendiendo la sintaxis del framework.

Al finalizar este proyecto seré capaz de:

- Diseñar una API REST.
- Construir endpoints siguiendo buenas prácticas.
- Modelar recursos.
- Validar datos.
- Conectar una base de datos.
- Implementar autenticación JWT.
- Proteger recursos.
- Documentar automáticamente la API.
- Analizar y probar la API con Burp Suite, Postman y curl.
- Comprender la arquitectura detrás de frameworks como Django REST Framework o Spring Boot.

---

## Filosofía del curso

### 20% teoría

Solo la teoría necesaria para comprender qué está ocurriendo.

### 80% práctica

La mayor parte del tiempo se dedicará a construir la API.

Cada concepto terminará con código funcionando.

---

## Proyecto

**Repositorio:**

```
barbershop-api/
```

**Tecnologías:**

- Python
- FastAPI
- Uvicorn
- SQLAlchemy 2
- Pydantic
- SQLite
- Alembic
- JWT
- Swagger / OpenAPI
- Postman
- Burp Suite

---

## Metodología de cada módulo

Cada módulo seguirá siempre la misma estructura.

### 1. Teoría (5-10 min)

Comprender el concepto.

Nunca memorizar.

Responder preguntas como:

- ¿Qué problema resuelve?
- ¿Por qué existe?
- ¿Cuándo utilizarlo?

### 2. Implementación (30-50 min)

Construcción paso a paso.

No copiar código.

Cada línea tendrá una explicación.

### 3. Pruebas (10-20 min)

Probar el comportamiento usando:

- Swagger
- Postman
- curl
- Burp Suite

### 4. Análisis

Responder preguntas como:

- ¿Qué ocurrió?
- ¿Por qué ocurrió?
- ¿Cómo podría romper esto?
- ¿Cómo debería protegerse?

---

## Roadmap

### Módulo 0

#### Configuración del proyecto

**Objetivos:**

- Crear entorno virtual
- Instalar FastAPI
- Instalar Uvicorn
- Crear estructura del proyecto
- Ejecutar el primer servidor

**Conceptos:**

- ¿Qué es una API?
- ¿Qué es ASGI?
- ¿Qué es Uvicorn?
- ¿Qué hace FastAPI?

---

### Módulo 1

#### Primeros endpoints

**Endpoints:**

```
GET /
GET /health
GET /version
```

**Aprender:**

- rutas
- decoradores
- respuestas
- documentación automática

---

### Módulo 2

#### Parámetros

**Endpoints:**

```
GET /clients/{id}

GET /bookings/{id}

GET /bookings?date=

GET /bookings?status=
```

**Aprender:**

- Path Parameters
- Query Parameters
- Validaciones
- Tipado

---

### Módulo 3

#### Pydantic

**Endpoints:**

```
POST /clients
```

**Aprender:**

- Request Body
- Validación
- Schemas
- Modelos de entrada
- Modelos de salida

---

### Módulo 4

#### CRUD completo

**Recurso:** Clientes

**Endpoints:**

```
GET /clients

GET /clients/{id}

POST /clients

PUT /clients/{id}

DELETE /clients/{id}
```

**Aprender:**

- REST
- Status Codes
- Recursos
- Diseño de endpoints

---

### Módulo 5

#### Base de datos

**Implementar:**

- SQLite
- SQLAlchemy
- Sesiones
- Modelos

**Aprender:**

- ORM
- Persistencia
- Relaciones

---

### Módulo 6

#### Reservas y modelo de respuesta

**Modelo:** Booking

**Endpoints:**

```
GET /bookings/{booking_id}

POST /bookings

DELETE /bookings/{booking_id}
```

**Aprender:**

- response_model (contrato de salida)
- Modelo interno vs modelo de respuesta
- Validación de la respuesta
- Serialización
- Status codes HTTP y 204 No Content

---

### Módulo 7

#### Usuarios

**Modelo:** User

**Endpoints:**

```
POST /users

GET /users

GET /users/{id}
```

**Aprender:**

- Hash de contraseñas
- Organización de modelos

---

### Módulo 8

#### Login

**Endpoint:**

```
POST /login
```

**Aprender:**

- JWT
- Access Token
- Login
- Flujo de autenticación

---

### Módulo 9

#### Endpoints protegidos

**Aprender:**

- Bearer Token
- Dependencias
- Middleware
- Autorización

**Ejemplos:**

```
GET /me

GET /profile

PATCH /profile
```

---

### Módulo 10

#### Roles

**Implementar:**

- Cliente
- Barbero
- Administrador

**Aprender:**

- RBAC
- Permisos
- Protección de recursos

---

### Módulo 11

#### Documentación

**Aprender:**

- Swagger
- OpenAPI
- Schemas
- Ejemplos

---

### Módulo 12

#### Testing

**Herramientas:**

- Swagger
- curl
- Postman
- Burp Suite

**Aprender:**

- probar endpoints
- interpretar respuestas
- validar errores

---

### Módulo 13

#### Seguridad

Intentaremos romper nuestra propia API.

**Pruebas:**

- IDs inválidos
- JSON mal formado
- JWT alterado
- JWT vencido
- Acceso sin token
- Acceso con rol incorrecto
- Content-Type inválido
- Métodos HTTP incorrectos
- IDOR
- Mass Assignment
- Validaciones insuficientes

**Aprender:**

- cómo piensa un atacante
- cómo piensa un desarrollador
- cómo piensa un tester

---

## Proyecto final

Construir una API REST completa para una barbería.

**Recursos:**

- Usuarios
- Clientes
- Reservas
- Autenticación
- Roles
- Documentación
- Base de datos
- Validaciones
- Seguridad

---

## Objetivo final

Al terminar este roadmap deberé ser capaz de diseñar una API REST desde cero sin seguir un tutorial.

No solo sabré usar FastAPI, sino que comprenderé los principios que comparten la mayoría de frameworks backend modernos.
