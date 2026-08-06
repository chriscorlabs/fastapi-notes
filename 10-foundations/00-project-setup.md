# Configuración del proyecto

[[◀️ Anterior](../00-overview/03-resources.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](./01-fastapi.md)]

## ¿Qué es?

Procedimiento para crear el entorno de desarrollo, instalar las dependencias, crear la aplicación y ejecutar el servidor.

---

## ¿Por qué existe?

Para reproducir el entorno de forma consistente y ejecutar la API desde cualquier máquina.

---

## ¿Cómo funciona?

Se crea un entorno virtual aislado, se instalan FastAPI y Uvicorn, se congelan las dependencias en `requirements.txt`, se define la aplicación en `app/main.py` y se levanta el servidor con Uvicorn.

---

## Ejemplo

Creación del entorno virtual:

```powershell
python3 -m venv .venv
```

Activar el entorno (Linux/macOS):

```bash
source .venv/bin/activate
which python3
```

Activar el entorno (Windows PowerShell):

```powershell
.venv\Scripts\Activate.ps1
where python
```

Instalar dependencias:

```bash
pip install fastapi uvicorn
```

Guardar dependencias:

```bash
pip freeze > requirements.txt
```

Crear el archivo `app/main.py`:

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def root():
    return {"message": "Hola Barbería API"}
```

Ejecutar el proyecto desde la raíz:

```bash
uvicorn app.main:app --reload
```

Verificación: abrir http://127.0.0.1:8000/ y recibir `{"message": "Hola Barbería API"}`. Además, http://127.0.0.1:8000/docs muestra la documentación interactiva (Swagger UI) generada automáticamente por FastAPI.

---

## Notas

- No versionar el entorno virtual (`.venv`) ni otros archivos locales: usa `.gitignore`.
- Congela las dependencias en `requirements.txt` para reproducir el entorno.
- `--reload` reinicia el servidor automáticamente al detectar cambios; usarlo solo en desarrollo.
- La estructura completa del proyecto está en [project-structure.md](../90-reference/project-structure.md) y los comandos consolidados en [commands.md](../90-reference/commands.md).

---

## Errores comunes

- Instalar paquetes fuera del entorno virtual.
- Olvidar activar el entorno antes de instalar o ejecutar.
- Ejecutar uvicorn desde otra ruta que no sea la raíz del proyecto.

---

## Conceptos relacionados

- [FastAPI](01-fastapi.md)
- [Uvicorn](03-uvicorn.md)
- [HTTP](../20-http/00-http.md)
