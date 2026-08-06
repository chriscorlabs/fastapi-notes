# Pydantic

[[◀️ Anterior](./00-validation.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](./02-request-body-validation.md)]

## ¿Qué es?

Pydantic es la librería de validación de datos que FastAPI utiliza internamente. Con una clase que hereda de `BaseModel` defines la estructura esperada de un dato, declarando cada campo con su tipo.

```python
from pydantic import BaseModel

class Client(BaseModel):
    name: str
    phone: str
```

El modelo `Client` dice: todo dato válido debe tener `name` y `phone`, ambos de tipo `str`.

## ¿Qué es BaseModel?

La clase base de la que heredan todos los modelos de Pydantic. Al heredar de ella, cada atributo con type hint se convierte en un campo del modelo: con tipo, validación y conversión automáticas.

## ¿Por qué existe?

Para no validar a mano. Con el modelo declarado, Pydantic comprueba, convierte y estructura los datos por ti.

## ¿Cómo construye objetos a partir del JSON?

Cuando un endpoint declara un parámetro con un modelo, FastAPI hace el trabajo con Pydantic:

```
JSON recibido
      ↓
Pydantic valida cada campo contra el modelo
      ↓
construye una instancia de Client
      ↓
el endpoint recibe la instancia
```

- Los campos se acceden con atributos: `client.name`.
- Si el JSON no coincide con el modelo, la validación falla y la petición se rechaza. Qué ocurre al fallar se ve en [Validación del Request Body](02-request-body-validation.md).

## ¿Por qué FastAPI utiliza Pydantic?

Porque un solo modelo aporta tres cosas:

- **Validar**: rechaza datos incorrectos.
- **Convertir**: construye el objeto Python con la estructura correcta.
- **Documentar**: Swagger genera el editor JSON del body a partir del esquema del modelo.

El mismo modelo sirve para las tres: se define una vez y FastAPI lo usa en validación, documentación y construcción de objetos.

## Ejemplo

```python
from pydantic import BaseModel

class Client(BaseModel):
    name: str
    phone: str


@app.post("/clients")
def create_client(client: Client):
    return {"cliente_creado": client.name}
```

El endpoint recibe una instancia de `Client`, no un diccionario.

## Notas

- `BaseModel` es la clase base de todo modelo de Pydantic.
- Los campos del modelo son los atributos de la instancia.
- Los modelos se definen una vez y se reutilizan: FastAPI los usa para validar, convertir y documentar.

## Errores comunes

- Confundir el modelo (la estructura) con los datos (el JSON): el modelo se define una vez; los datos llegan en cada petición.
- Olvidar heredar de `BaseModel`: sin ella no hay validación.
- Declarar campos sin type hint: Pydantic no puede validarlos.

## Conceptos relacionados

- [Validación](00-validation.md)
- [Request Body](../20-http/07-request-body.md)
- [Validación del Request Body](02-request-body-validation.md)
- [OpenAPI](../10-foundations/04-openapi.md)
