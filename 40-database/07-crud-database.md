# CRUD con SQLAlchemy

[[◀️ Anterior](./06-table-creation.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./08-memory-to-database.md)]

## ¿Qué es?

Las operaciones CRUD sobre la base de datos se hacen a través de la Session: `query()` para leer, `add()` para crear, `commit()` para persistir, `refresh()` para actualizar el objeto, y `delete()` para eliminar.

## ¿Por qué existe?

Una lista en memoria permite `append()`, `pop()` y acceso por índice. Una base de datos requiere un vocabulario diferente: consultar, agregar, confirmar y eliminar. SQLAlchemy proporciona esa interfaz a través de la Session.

## Ejemplo: Read

```python
@app.get("/bookings")
def list_bookings(db=Depends(get_db)):
    return db.query(BookingDB).all()

@app.get("/bookings/{booking_id}")
def get_booking(booking_id: int, db=Depends(get_db)):
    booking = db.query(BookingDB).filter(
        BookingDB.id == booking_id
    ).first()

    if booking is None:
        raise HTTPException(
            status_code=404,
            detail="Booking not found"
        )

    return booking
```

## Ejemplo: Create

```python
@app.post("/bookings", status_code=201)
def create_booking(
    booking: BookingCreated,
    response: Response,
    db=Depends(get_db)
):
    booking_db = BookingDB(
        client=booking.client,
        service=booking.service,
        date=booking.date,
        time=booking.time,
    )

    db.add(booking_db)
    db.commit()
    db.refresh(booking_db)

    location = f"/bookings/{booking_db.id}"
    response.headers["Location"] = location

    return booking_db
```

## Ejemplo: Update

```python
@app.put("/bookings/{booking_id}")
def update_booking(
    booking_id: int,
    booking: BookingCreated,
    db=Depends(get_db)
):
    booking_db = db.query(BookingDB).filter(
        BookingDB.id == booking_id
    ).first()

    if booking_db is None:
        raise HTTPException(
            status_code=404,
            detail="Booking not found"
        )

    booking_db.client = booking.client
    booking_db.service = booking.service
    booking_db.date = booking.date
    booking_db.time = booking.time

    db.commit()
    db.refresh(booking_db)

    return booking_db
```

## Ejemplo: Delete

```python
@app.delete("/bookings/{booking_id}", status_code=204)
def delete_booking(
    booking_id: int,
    db=Depends(get_db)
):
    booking_db = db.query(BookingDB).filter(
        BookingDB.id == booking_id
    ).first()

    if booking_db is None:
        raise HTTPException(
            status_code=404,
            detail="Booking not found"
        )

    db.delete(booking_db)
    db.commit()
```

## Operaciones de la Session

| Operación | Qué hace |
| --- | --- |
| `db.query(BookingDB).all()` | Consulta todos los registros de la tabla |
| `db.query(BookingDB).filter(...).first()` | Consulta el primer registro que cumple el filtro |
| `db.add(objeto)` | Agrega un nuevo registro (aún no se guarda) |
| `db.commit()` | Persiste todos los cambios acumulados en la sesión |
| `db.refresh(objeto)` | Recarga el objeto desde la base de datos (útil para obtener el `id` generado) |
| `db.delete(objeto)` | Marca el registro para eliminación |

## Notas

- `db.add()` + `db.commit()` + `db.refresh()` es el patrón para crear: `add` prepara, `commit` guarda, `refresh` recarga el objeto con el `id` generado por la base de datos.
- Después de `commit()`, el objeto `booking_db` tiene el `id` asignado por la primary key.
- `refresh()` recarga el objeto desde la base de datos y puede ser útil para disponer de valores generados o actualizados por ella (como el `id`).
- El `id` ya no se genera con `next_booking_id`: la primary key de la base de datos se encarga.

## Errores comunes

- Olvidar `db.commit()`: los cambios se pierden al cerrar la sesión.
- Olvidar `db.refresh()` después de `commit()`: el objeto en memoria puede no tener los valores más recientes de la base de datos.
- Creer que `db.add()` guarda inmediatamente: no guarda nada hasta que se ejecuta `commit()`.

## Conceptos relacionados

- [Sessions](05-sessions.md)
- [Modelos ORM vs modelos Pydantic](04-orm-models.md)
- [De memoria a base de datos](08-memory-to-database.md)
- [REST y recursos](../20-http/08-rest.md)
