# ASGI

[[◀️ Anterior](./01-fastapi.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](./03-uvicorn.md)]

## ¿Qué es?

ASGI (Asynchronous Server Gateway Interface) es una especificación que define cómo una aplicación Python se comunica con un servidor web, permitiendo tanto código síncrono como asíncrono.

Antes existía principalmente WSGI y Django nació utilizándolo. WSGI fue diseñado cuando casi todas las aplicaciones hacían esto:

```
Petición
↓
Procesar
↓
Responder
↓
Fin
```

Todo era síncrono.

---

## ¿Por qué existe?

Las aplicaciones modernas necesitan:

- WebSockets
- conexiones persistentes
- miles de usuarios simultáneos
- operaciones asíncronas

WSGI, al ser síncrono, no cubre esas necesidades. ASGI nace para soportarlas.

---

## ¿Cómo funciona?

ASGI define la interfaz de comunicación entre el servidor web (por ejemplo Uvicorn) y la aplicación Python (por ejemplo FastAPI).

```
Uvicorn (servidor)
      ↓  ASGI
FastAPI (aplicación)
```

El servidor abre un puerto y escucha las peticiones HTTP entrantes. Entrega cada una a la aplicación mediante ASGI. La aplicación procesa y devuelve la respuesta.

---

## Ejemplo

No se escribe código para "usar" ASGI: es la capa de comunicación que conecta el servidor con la aplicación al ejecutar algo como:

```
uvicorn app.main:app --reload
```

---

## Notas

- ASGI es una especificación, no un framework: tu código habla con el framework (FastAPI), no directamente con ASGI.
- El servidor debe ser compatible con ASGI: Uvicorn, Daphne o Hypercorn.

---

## Errores comunes

- Confundir ASGI con FastAPI.
- Pensar que WSGI puede servir WebSockets o conexiones asíncronas.

---

## Conceptos relacionados

- [FastAPI](01-fastapi.md)
- [Uvicorn](03-uvicorn.md)
