# Uvicorn

[[◀️ Anterior](./02-asgi.md)] [[🔼 Inicio](../../README.md)] [[Siguiente ▶️](./04-openapi.md)]

## ¿Qué es?

Uvicorn es un servidor ASGI. Abre un puerto TCP (por defecto el 8000), escucha las conexiones HTTP entrantes y entrega cada petición a la aplicación FastAPI mediante la interfaz ASGI.

FastAPI solo sabe responder. Uvicorn sabe escuchar conexiones.

---

## ¿Por qué existe?

FastAPI no escucha conexiones en la red: es solo el framework que procesa las peticiones. Sin un servidor como Uvicorn, nadie entregaría las peticiones HTTP a la aplicación.

---

## ¿Cómo funciona?

La arquitectura completa es:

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

Analogía:

- FastAPI = el chef.
- Uvicorn = la puerta.
- Sin puerta nadie entra.
- Sin chef nadie cocina.
- Necesitamos ambos.

---

## Ejemplo

```bash
uvicorn app.main:app --reload
```

- `uvicorn` → ejecuta el servidor ASGI
- `app.main` → módulo de Python (`app/main.py`)
- `:app` → objeto `app = FastAPI()`
- `--reload` → reinicia automáticamente el servidor cuando detecta cambios en el código (ideal para desarrollo)

---

## Notas

- `--reload` se usa solo en desarrollo; en producción nunca.
- El comando se ejecuta desde la raíz del proyecto para que el módulo `app.main` resuelva correctamente.

---

## Errores comunes

- Creer que FastAPI levanta el servidor.
- Usar `--reload` en producción u olvidarlo en desarrollo.

---

## Conceptos relacionados

- [FastAPI](01-fastapi.md)
- [ASGI](02-asgi.md)
- [Configuración del proyecto](00-project-setup.md)
