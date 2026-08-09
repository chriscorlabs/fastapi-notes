# Endpoints

[[◀️ Anterior](./01-routing.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./03-request.md)]

## ¿Qué es?

El endpoint es la función Python que la aplicación ejecuta cuando una petición HTTP coincide con una ruta y un método determinados. El routing es el mecanismo que decide esa coincidencia (ver [Rutas](01-routing.md)); el endpoint es el código que se ejecuta al coincidir.

## ¿Por qué existe?

Es la pieza que conecta la petición HTTP con la lógica del negocio: sin un endpoint, una petición coincidente no tendría nada que ejecutar.

## Ruta ≠ Endpoint

- **Ruta**: la regla de coincidencia (método + patrón de path). Responde a "¿cuándo se ejecuta?".
- **Endpoint**: la función que la aplicación ejecuta. Responde a "¿qué hace la aplicación?".

```
Regla (ruta)        →  ¿coincide la petición?  →  el cuándo
Función (endpoint)  →  código que se ejecuta   →  el qué
```

No son sinónimos: la ruta decide, el endpoint ejecuta.

## ¿Qué información entra y sale?

- **Entra**: la petición HTTP (método, path, query, body...).
- **Sale**: el objeto Python que devuelve la función (`dict`, `list`, `str`...). Ese valor aún no es la respuesta HTTP: FastAPI lo convierte (ver [Response](04-response.md)).

## ¿Quién hace qué?

- **HTTP**: entrega la petición y sus características (método, path...). HTTP no sabe qué código ejecutar.
- **FastAPI**: usa esas características para decidir qué endpoint ejecutar y le entrega los datos de la petición (ver [Request](03-request.md)).
- **El endpoint (tu función)**: ejecuta la lógica del negocio.
- **Python**: ejecuta la función.

## ¿Cómo funciona?

El decorador asocia la función con una regla:

```python
@app.get("/")
def root():
    return {"message": "Hola Barbería API"}
```

1. `@app.get("/")` registra en el Router una regla: método GET + path `/`.
2. Cuando una petición coincide, el Router entrega el control a la función `root`.
3. `root` se ejecuta y devuelve `{"message": "Hola Barbería API"}`.

```
GET /  →  ruta (regla de coincidencia)  →  endpoint (root)  →  valor de retorno
```

## Ejemplo

| Código | Regla registrada | Endpoint (función) |
| --- | --- | --- |
| `@app.get("/")` | `GET /` | `root()` |
| `@app.get("/health")` | `GET /health` | `health()` |

La misma ruta puede tener varios endpoints, uno por método:

| Código | Regla registrada | Endpoint (función) |
| --- | --- | --- |
| `@app.get("/bookings/{booking_id}")` | `GET /bookings/{booking_id}` | `get_booking()` |
| `@app.delete("/bookings/{booking_id}")` | `DELETE /bookings/{booking_id}` | `delete_booking()` |

## Notas

- El endpoint no es un concepto de HTTP: HTTP describe la petición; FastAPI traduce esas características en la decisión de ejecutar código.
- Si el path coincide pero no hay endpoint para ese método, el routing responde HTTP 405 (la regla existe, la operación no). Ver [REST y recursos](08-rest.md).
- Si no coincide ninguna ruta, responde 404.

## Errores comunes

- Tratar ruta y endpoint como sinónimos: la ruta es la regla, el endpoint es la función.
- Pensar que el endpoint es la URL: la URL pertenece al cliente; el endpoint es el código del servidor.
- Creer que HTTP decide qué código ejecutar: HTTP solo describe la petición.

## Conceptos relacionados

- [Rutas](01-routing.md)
- [Request](03-request.md)
- [Response](04-response.md)
- [REST y recursos](08-rest.md)
- [Ciclo de vida de una petición](../10-foundations/05-request-lifecycle.md)
