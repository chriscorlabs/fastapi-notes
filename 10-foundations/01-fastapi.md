# FastAPI

[[◀️ Anterior](./00-project-setup.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](./02-asgi.md)]

## ¿Qué es?

FastAPI es un framework ASGI que ayuda a construir aplicaciones web y APIs utilizando Python y anotaciones de tipos.

Sin el framework tendríamos que escribir por nuestra cuenta:

- Servidor HTTP
- Enrutamiento
- Parseo de JSON
- Validaciones
- Manejo de errores
- Documentación

FastAPI ya trae todo eso preparado.

---

## ¿Por qué existe?

Para eliminar el trabajo repetitivo de escribir desde cero lo que toda API necesita: enrutamiento, validación, parseo de JSON, manejo de errores y documentación. Al declarar los tipos de Python, FastAPI genera automáticamente validación y documentación interactiva, permitiendo centrarse en la lógica del negocio.

---

## ¿Cómo funciona?

FastAPI está construido sobre ASGI. No escucha conexiones en la red: quien lo hace es Uvicorn. FastAPI solo sabe responder: recibe una petición HTTP, la procesa con tu código y devuelve una respuesta, normalmente en JSON.

```
Navegador
↓
HTTP
↓
Uvicorn
↓
FastAPI
↓
Tu código
↓
FastAPI
↓
Uvicorn
↓
Cliente
```

---

## Ejemplo

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def root():
    return {"message": "Hola Barbería API"}
```

---

## Notas

- Las anotaciones de tipos no son opcionales: de ellas dependen la validación y la documentación automática.
- La aplicación se ejecuta con Uvicorn; FastAPI no incluye servidor.

---

## Errores comunes

- Pensar que FastAPI levanta el servidor: quien escucha conexiones es Uvicorn.
- Confundir ASGI (especificación) con FastAPI (framework).
- No usar anotaciones de tipos, perdiendo validación y documentación automáticas.

---

## Conceptos relacionados

- [ASGI](02-asgi.md)
- [Uvicorn](03-uvicorn.md)
- [HTTP](../20-http/00-http.md)
- [Configuración del proyecto](00-project-setup.md)
