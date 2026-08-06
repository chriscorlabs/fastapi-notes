# Rutas

[[◀️ Anterior](./00-http.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](./02-endpoints.md)]

## ¿Qué es?

Una ruta (route) es la parte de la dirección que identifica el recurso que se solicita dentro del servidor. En FastAPI, es la cadena que se declara en el decorador de la ruta.

## ¿Por qué existe?

Sin rutas, el servidor no sabría qué recurso se pide ni cómo diferenciar una petición de otra.

## ¿Cómo funciona?

Ruta y URL no son lo mismo:

```
http://127.0.0.1:8000/clients/1
└──── scheme ──┘ └─ host:puerto ─┘ └─ ruta ─┘
```

- **URL**: la dirección completa (scheme + host + puerto + ruta).
- **Ruta**: solo la parte que identifica el recurso (`/clients/1`).
- **Query Parameters**: datos tras `?` (`/clients?status=active`). Son parte de la URL, no de la ruta: la ruta no cambia al añadirlos. Ver [Query Parameters](06-query-parameters.md).

En FastAPI la ruta se declara en el decorador:

```python
@app.get("/health")
def health():
    return {"status": "ok"}
```

Aquí la ruta es `/health`, combinada con el método GET.

## Ejemplo

| Petición | Ruta |
| --- | --- |
| `GET http://127.0.0.1:8000/` | `/` |
| `GET http://127.0.0.1:8000/health` | `/health` |

## Notas

- La ruta no incluye scheme, ni host, ni puerto.
- Una ruta sola no basta para identificar una petición: necesita el método HTTP.

## Errores comunes

- Llamar "URL" a lo que en realidad es la ruta.
- Creer que la ruta por sí sola decide qué función se ejecuta: la coincidencia es método + ruta.

## Conceptos relacionados

- [HTTP](00-http.md)
- [Endpoints](02-endpoints.md)
- [Path Parameters](05-path-parameters.md)
- [Ciclo de vida de una petición](../10-foundations/05-request-lifecycle.md)
