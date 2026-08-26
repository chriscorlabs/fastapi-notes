# SQLite

[[◀️ Anterior](./00-database.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./02-engine.md)]

## ¿Qué es?

SQLite es una base de datos embebida: no necesita un servidor separado. La base de datos completa vive en un solo archivo en disco (por ejemplo, `barbershop.db`).

## ¿Por qué existe?

Para proyectos en desarrollo y aplicaciones pequeñas, SQLite elimina la complejidad de configurar y mantener un servidor de base de datos. No hay proceso aparte, no hay credenciales, no hay red: solo un archivo.

## ¿Cómo funciona?

```
Tu aplicación (Python)
         ↓
    SQLite (embebida)
         ↓
  barbershop.db (archivo en disco)
```

A diferencia de PostgreSQL o MySQL, que ejecutan un proceso daemon al que la aplicación se conecta por red, SQLite se integra directamente en el proceso de la aplicación. La base de datos es un archivo que se lee y escribe como cualquier otro.

## Ejemplo

```
barbershop-api/
├── app/
│   ├── main.py
│   ├── database.py
│   └── models.py
├── barbershop.db    ← la base de datos aparece aquí
├── pyproject.toml
└── uv.lock
```

`barbershop.db` se crea automáticamente la primera vez que la aplicación ejecuta `Base.metadata.create_all()`. No es un archivo SQL de texto; es un archivo binario SQLite.

## Notas

- `barbershop.db` no se debe versionar: añadirlo a `.gitignore`.
- El archivo `.db` es una base de datos, no un script SQL. Contiene tablas, datos e índices en formato binario.
- Para desarrollo y aprendizaje, SQLite es suficiente. En producción se suele usar PostgreSQL o MySQL.

## Errores comunes

- Confundir el archivo `.db` con un archivo `.sql` de texto: no se puede abrir con un editor de texto.
- Creer que SQLite es un servidor: es una librería embebida dentro del proceso de la aplicación.
- Olvidar añadir `.db` a `.gitignore`.

## Conceptos relacionados

- [Engine](02-engine.md)
- [Creación de tablas](06-table-creation.md)
- [De memoria a base de datos](08-memory-to-database.md)
