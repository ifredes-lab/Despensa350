# Casos de Uso – Contexto Inventario

Este documento define los casos de uso del sistema.
Los casos de uso pertenecen a la capa de Aplicación y orquestan el dominio.

No contienen lógica de infraestructura.
No contienen acceso directo a base de datos.
Delegan reglas al agregado.

---

# 1. CrearHogar

Descripción:
Permite crear un nuevo Hogar en el sistema.

Entrada:
- nombreHogar
- usuarioCreadorId

Salida:
- hogarId

Reglas:
- El creador se asigna automáticamente como ADMINISTRADOR.

Evento generado:
- HogarCreado

---

# 2. RegistrarProductoEnInventario

Descripción:
Registra un nuevo ÍtemDeInventario en un Hogar.

Entrada:
- hogarId
- productoId
- cantidad
- unidad
- ubicación
- fechaDeVencimiento
- usuarioId

Salida:
- itemInventarioId

Reglas:
- No debe existir duplicado para mismo producto y ubicación.
- La cantidad inicial debe ser mayor a 0.

Eventos generados:
- ProductoRegistradoEnInventario
- ExistenciaIncrementada

---

# 3. IncrementarExistencia

Descripción:
Agrega cantidad adicional a un ÍtemDeInventario existente.

Entrada:
- itemInventarioId
- cantidad
- usuarioId

Salida:
- nuevaExistencia

Reglas:
- Cantidad debe ser mayor a 0.

Evento generado:
- ExistenciaIncrementada

---

# 4. ConsumirExistencia

Descripción:
Reduce la Existencia por consumo normal.

Entrada:
- itemInventarioId
- cantidad
- usuarioId

Salida:
- nuevaExistencia

Reglas:
- No consumir más de lo disponible.
- No consumir ítem vencido.

Eventos generados:
- ExistenciaConsumida
- ExistenciaAgotada (si aplica)

---

# 5. AjustarExistencia

Descripción:
Modifica la Existencia manualmente por corrección.

Entrada:
- itemInventarioId
- nuevaCantidad
- motivo
- usuarioId

Salida:
- nuevaExistencia

Reglas:
- Motivo obligatorio.
- Debe registrarse Movimiento tipo AJUSTE.

Evento generado:
- ExistenciaAjustada

---

# 6. MoverÍtemDeUbicación

Descripción:
Cambia la Ubicación de un ÍtemDeInventario.

Entrada:
- itemInventarioId
- nuevaUbicación
- usuarioId

Salida:
- confirmación

Evento generado:
- ÍtemMovidoDeUbicación

---

# 7. VerificarVencimiento

Descripción:
Evalúa si un Ítem debe cambiar a estado VENCIDO.

Entrada:
- itemInventarioId
- fechaActual

Salida:
- estadoActual

Evento generado:
- ÍtemVencido (si aplica)

---

# 8. ObtenerInventarioPorHogar

Descripción:
Consulta todos los Ítems de un Hogar.

Entrada:
- hogarId

Salida:
- lista de ÍtemsDeInventario

Nota:
Este caso de uso es de lectura y no modifica estado.
