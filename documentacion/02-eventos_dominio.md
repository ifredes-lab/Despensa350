# Event Storming – Contexto Inventario

Este documento describe los eventos del dominio, los comandos que los originan
y las reglas asociadas dentro del contexto de Inventario.

---

# 1. Eventos del Dominio

Los eventos representan hechos que ya ocurrieron en el sistema.

## Eventos del Hogar

- HogarCreado
- MiembroInvitadoAlHogar
- MiembroAgregadoAlHogar
- MiembroEliminadoDelHogar

---

## Eventos del Inventario

- ProductoRegistradoEnInventario
- ExistenciaIncrementada
- ExistenciaConsumida
- ExistenciaAjustada
- ExistenciaAgotada
- ÍtemMovidoDeUbicación
- FechaDeVencimientoRegistrada
- ÍtemVencido
- AlertaDeVencimientoGenerada

---

# 2. Comandos

Los comandos representan la intención de ejecutar una acción.

## Comandos del Hogar

- CrearHogar
- InvitarMiembro
- AgregarMiembroAlHogar
- EliminarMiembroDelHogar

---

## Comandos del Inventario

- RegistrarProductoEnInventario
- IncrementarExistencia
- ConsumirExistencia
- AjustarExistencia
- MoverÍtemDeUbicación
- RegistrarFechaDeVencimiento
- GenerarAlertaDeVencimiento

---

# 3. Relación Comando → Evento

| Comando                          | Evento Generado                         |
|----------------------------------|------------------------------------------|
| RegistrarProductoEnInventario   | ProductoRegistradoEnInventario          |
| IncrementarExistencia           | ExistenciaIncrementada                  |
| ConsumirExistencia              | ExistenciaConsumida                     |
| AjustarExistencia               | ExistenciaAjustada                      |
| ConsumirExistencia              | ExistenciaAgotada (si queda en 0)       |
| MoverÍtemDeUbicación            | ÍtemMovidoDeUbicación                   |
| RegistrarFechaDeVencimiento     | FechaDeVencimientoRegistrada            |
| GenerarAlertaDeVencimiento      | AlertaDeVencimientoGenerada             |

---

# 4. Reglas de Negocio Asociadas

## Evento: ExistenciaConsumida

Reglas:
- No se puede consumir más de la Existencia disponible.
- No se puede consumir un Ítem en estado VENCIDO.
- Debe registrarse un Movimiento tipo CONSUMO.

---

## Evento: ExistenciaIncrementada

Reglas:
- La cantidad incrementada debe ser mayor a 0.
- Debe registrarse un Movimiento tipo INGRESO.

---

## Evento: ExistenciaAjustada

Reglas:
- Debe indicarse motivo del ajuste.
- Debe registrarse un Movimiento tipo AJUSTE.

---

## Evento: ÍtemVencido

Reglas:
- Se activa automáticamente cuando FechaDeVencimiento <= fecha actual.
- El estado del Ítem cambia a VENCIDO.
- No se permite Consumo posterior.

---

# 5. Observaciones de Diseño

- Todo cambio en Existencia debe generar un Movimiento.
- Los Movimientos son inmutables.
- El estado del Ítem se deriva de reglas del dominio.
- El sistema no permite inconsistencias transaccionales.
