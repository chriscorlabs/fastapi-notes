# Modelo interno vs modelo de respuesta

[[◀️ Anterior](./03-response-model.md)] [[🔼 Inicio](../README.md)] [[Siguiente ▶️](./05-response-validation.md)]

## ¿Qué es?

Dos modelos distintos cumplen dos funciones distintas en la API:

- **Modelo interno** (`Booking`): cómo la API trabaja y guarda los datos.
- **Modelo de respuesta** (`BookingResponse`): qué expone al cliente.

Pueden (y suelen) ser diferentes.

## ¿Por qué existen por separado?

La API es un contrato: el cliente consume la **superficie pública** (lo que la API declara que responde), no la implementación interna. Decidir qué exponer es una decisión de diseño del contrato, no un truco para "ocultar" campos.

## Ejemplo

Un `Booking` interno con cuatro campos produce, mediante `BookingResponse`, una respuesta con dos:

```
Booking (interno)            BookingResponse (salida)
├── client                   ├── client
├── service                  └── service
├── date
└── time
```

```python
class Booking(BaseModel):
    client: str
    service: str
    date: str
    time: str


class BookingResponse(BaseModel):
    client: str
    service: str


@app.get("/bookings/{booking_id}", response_model=BookingResponse)
def get_booking(booking_id: int):
    return bookings[booking_id]
```

## ¿Cómo funciona?

El endpoint devuelve un `Booking` (4 campos), pero `response_model=BookingResponse` define el contrato de salida. FastAPI construye la respuesta según `BookingResponse`; el `Booking` interno queda intacto en memoria.

## ¿Por qué no es solo "ocultar campos"?

- La respuesta es la **interfaz pública** de la API: diseñarla (qué campos, qué nombres, qué tipos) es parte del contrato.
- El modelo interno es **implementación**: puedes agregar campos internos o reestructurarlos sin romper a los clientes mientras el modelo de respuesta se mantenga estable.
- El cliente no debería depender de cómo guardas los datos: solo de lo que la API declara públicamente.

## Notas

- El modelo interno es tuyo (implementación); el modelo de respuesta es del cliente (contrato).
- `response_model` es el puente entre ambos: conecta el objeto interno con la estructura pública.
- La separación permite evolucionar la implementación sin cambiar la API.

## Errores comunes

- Confundir el modelo interno con el modelo de respuesta.
- Creer que `response_model` modifica los datos guardados.
- Pensar que la diferencia entre modelos existe solo para ocultar información sensible.

## Conceptos relacionados

- [response_model](./03-response-model.md)
- [Validación de la respuesta](./05-response-validation.md)
- [Pydantic](./01-pydantic.md)
- [REST y recursos](../20-http/08-rest.md)
