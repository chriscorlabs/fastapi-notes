# Refactorización

[[◀️ Anterior](./11-http-exception.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](../30-validation/00-validation.md)]

## ¿Qué es?

Refactorizar es reorganizar código existente para hacerlo más claro o mantenible, sin cambiar su comportamiento externo. El endpoint sigue haciendo lo mismo; lo que cambia es cómo está estructurado internamente.

## ¿Por qué existe?

Cuando varios endpoints repiten la misma lógica (por ejemplo, buscar un recurso y devolver 404 si no existe), esa repetición se convierte en un problema: si hay que cambiar la lógica, hay que cambiarla en todos los sitios. Refactorizar extrae esa lógica a un solo lugar.

## ¿Cómo funciona?

Antes de refactorizar, la lógica de búsqueda se repite en cada endpoint:

```python
@app.get("/bookings/{booking_id}")
def get_booking(booking_id: int):
    for booking in bookings:
        if booking.id == booking_id:
            return booking
    raise HTTPException(status_code=404, detail="Booking not found")

@app.put("/bookings/{booking_id}")
def update_booking(booking_id: int, booking: Booking):
    for booking in bookings:
        if booking.id == booking_id:
            booking.client = booking.client
            return booking
    raise HTTPException(status_code=404, detail="Booking not found")

@app.delete("/bookings/{booking_id}", status_code=204)
def delete_booking(booking_id: int):
    for booking in bookings:
        if booking.id == booking_id:
            bookings.remove(booking)
            return
    raise HTTPException(status_code=404, detail="Booking not found")
```

Después de refactorizar, la lógica de búsqueda se encapsula en una función:

```python
def get_booking_or_404(booking_id: int):
    for booking in bookings:
        if booking.id == booking_id:
            return booking

    raise HTTPException(
        status_code=404,
        detail="Booking not found"
    )
```

Cada endpoint ahora usa esa función:

```python
@app.get("/bookings/{booking_id}")
def get_booking(booking_id: int):
    return get_booking_or_404(booking_id)

@app.put("/bookings/{booking_id}")
def update_booking(booking_id: int, booking: Booking):
    found = get_booking_or_404(booking_id)
    found.client = booking.client
    return found

@app.delete("/bookings/{booking_id}", status_code=204)
def delete_booking(booking_id: int):
    found = get_booking_or_404(booking_id)
    bookings.remove(found)
```

La lógica de búsqueda y el manejo del error 404 viven en un solo sitio.

## ¿Cuándo refactorizar?

No toda reutilización es una buena abstracción. `get_booking_or_404()` sirve para obtener un recurso individual, pero no corresponde utilizarla para `GET /bookings`, que trabaja con una colección:

```python
# Correcto: recurso individual
booking = get_booking_or_404(booking_id)

# Incorrecto: la colección no necesita buscar un solo recurso
bookings = get_booking_or_404(...)  # no tiene sentido
```

La señal de que una refactorización es útil es cuando plusieurs partes del código repiten exactamente la misma lógica. Si la lógica es similar pero no idéntica, puede que no corresponda extraerla.

## Notas

- Refactorizar no cambia el comportamiento externo: el cliente no nota la diferencia.
- El nombre `get_booking_or_404` describe claramente qué hace: obtiene el recurso o devuelve un error 404.
- Si en el futuro cambia la forma de buscar (por ejemplo, al conectar una base de datos), solo hay que modificar una función.
- No confundir refactorización con optimización: refactorizar mejora la claridad; optimizar mejora el rendimiento.

## Errores comunes

- Refactorizar prematuramente: extraer función antes de tener al menos dos repeticiones claras.
- Crear abstracciones demasiado generales que luego no se reutilizan.
- Cambiar el comportamiento durante la refactorización (por ejemplo, cambiar un status code o el mensaje de error).

## Conceptos relacionados

- [HTTPException](./11-http-exception.md)
- [Endpoints](./02-endpoints.md)
- [REST y recursos](./08-rest.md)
- [Response](./04-response.md)
