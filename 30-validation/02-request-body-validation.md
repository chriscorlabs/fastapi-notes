# Validación del Request Body

[[◀️ Anterior](./01-pydantic.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](../90-reference/commands.md)]

## ¿Qué es?

El proceso con el que FastAPI comprueba el JSON que llega en el body contra un modelo de Pydantic, antes de ejecutar el endpoint.

## ¿Por qué existe?

Un body mal formado no debe llegar a tu código. Si falta un campo obligatorio o un tipo es incorrecto, la petición se rechaza con HTTP 422 (Unprocessable Entity) y la función nunca se ejecuta.

## ¿Cómo funciona?

```
JSON del body
      ↓
¿cumple el modelo? → sí → se ejecuta el endpoint
      ↓
     no
      ↓
 HTTP 422 (la función no se ejecuta)
```

1. El cliente envía el JSON en el body.
2. FastAPI (con Pydantic) lo compara contra el modelo declarado.
3. Si todo coincide → construye la instancia y ejecuta la función.
4. Si falta un campo obligatorio o un tipo es incorrecto → responde HTTP 422 y no ejecuta la función.

## Ejemplo

El modelo `Client` (definido en [Pydantic](01-pydantic.md)) declara `name: str` y `phone: str`:

```python
@app.post("/clients")
def create_client(client: Client):
    return {"cliente_creado": client.name}
```

| Body enviado | Resultado |
| --- | --- |
| `{"name": "Juan", "phone": "123"}` | Válido → ejecuta la función |
| `{"name": "Juan"}` | Falta `phone` → HTTP 422 |
| `{"name": 123, "phone": "123"}` | `name` no es `str` → HTTP 422 |

## Notas

- La función del endpoint solo se ejecuta con datos válidos.
- El 422 es la validación automática de FastAPI, no un error de tu código.
- Los campos declarados sin valor por defecto son obligatorios.

## Errores comunes

- Confundir el 422 (datos inválidos) con un error de Python (excepción dentro de la función).
- Creer que hay que manejar a mano el caso "body inválido": FastAPI responde 422 automáticamente.

## Conceptos relacionados

- [Pydantic](01-pydantic.md)
- [Request Body](../20-http/07-request-body.md)
- [Validación](00-validation.md)
