# Query Parameters

[[◀️ Anterior](./05-path-parameters.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](../30-validation/00-validation.md)]

## ¿Qué es?

Un query parameter es un dato adicional que viaja en la URL, después de `?`, en formato `clave=valor`. No forma parte de la ruta.

```
/bookings?date=2026-08-06
```

`date` es el query parameter, con valor `2026-08-06`.

## ¿Por qué existe?

Permite enviar datos de filtrado, búsqueda, orden o paginación sin crear una ruta nueva por cada combinación. `GET /bookings` puede devolver la lista completa; `GET /bookings?status=confirmed` devuelve la lista filtrada.

## ¿Cómo funciona?

```
/bookings?date=2026-08-06&status=confirmed
    ↑            ↑                ↑
  ruta     ? inicia los     se separan con &
           query params
```

FastAPI detecta los query parameters automáticamente a partir de la firma de la función: todo argumento que no aparezca en la ruta se interpreta como query parameter.

```
argumentos de la función
          ↓
¿está en la ruta? → Path Parameter
¿no está en la ruta? → Query Parameter
```

El nombre del argumento debe coincidir con el nombre del query parameter en la URL.

## Path Parameter ≠ Query Parameter

| | Path Parameter | Query Parameter |
| --- | --- | --- |
| Dónde vive | En la ruta | En la URL, tras `?` |
| Formato | `/bookings/{booking_id}` | `/bookings?date=2026-08-06` |
| Esencial | Sí, identifica el recurso | No, se omite con el valor por defecto |
| Uso típico | Pedir un recurso concreto | Filtrar, ordenar o paginar una lista |

## Parámetros opcionales

Un argumento con valor por defecto es opcional: si la URL no lo envía, FastAPI usa el valor declarado.

- `status: str = "all"` → opcional, por defecto `"all"`.
- `date: str | None = None` → opcional; `None` indica que el parámetro puede no estar presente.
- `page: int = 1` → opcional y convertido a entero mediante el type hint.

## Ejemplo

```python
@app.get("/bookings")
def list_bookings(
    date: str | None = None,
    status: str | None = None,
    page: int = 1,
):
    return {"date": date, "status": status, "page": page}
```

| Petición | `date` | `status` | `page` |
| --- | --- | --- | --- |
| `GET /bookings` | `None` | `None` | `1` |
| `GET /bookings?page=2` | `None` | `None` | `2` |
| `GET /bookings?date=2026-08-06&status=confirmed` | `"2026-08-06"` | `"confirmed"` | `1` |

Swagger (OpenAPI) detecta los query parameters automáticamente y los documenta en `/docs` con su tipo y si son opcionales.

## Notas

- Si el argumento no está en la ruta, FastAPI lo trata como query parameter.
- Los query parameters llegan como texto; el type hint los convierte y valida antes de llamar a la función.
- Un query parameter sin valor por defecto es obligatorio: la petición falla si no se envía.

## Errores comunes

- Creer que el query parameter forma parte de la ruta: `?date=...` no se declara en el decorador.
- Usar un nombre de argumento distinto del query parameter de la URL.
- Confundir la ruta con la URL completa (la ruta no incluye los query parameters).

## Conceptos relacionados

- [Path Parameters](05-path-parameters.md)
- [Rutas](01-routing.md)
- [Request](03-request.md)
- [Validación](../30-validation/00-validation.md)
