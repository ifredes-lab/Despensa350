# Reglas e Invariantes del Dominio

Este documento define las reglas fundamentales del contexto Inventario.
Las siguientes reglas no pueden ser violadas bajo ninguna circunstancia.

---

## R1. Existencia no negativa

La Existencia de un ÍtemDeInventario nunca puede ser negativa.

Validación:
Se realiza dentro del agregado ÍtemDeInventario.

---

## R2. Consumo válido

No se puede consumir una cantidad mayor a la Existencia disponible.

---

## R3. Registro obligatorio de Movimiento

Todo cambio en la Existencia debe generar un Movimiento inmutable.

---

## R4. Estado SIN_EXISTENCIA

Si la Existencia es igual a 0,
el Estado del Ítem cambia automáticamente a SIN_EXISTENCIA.

---

## R5. Estado VENCIDO

Si FechaDeVencimiento <= fecha actual,
el Estado cambia automáticamente a VENCIDO.

---

## R6. Prohibición de consumo vencido

No se puede consumir un Ítem en estado VENCIDO.

---

## R7. Inmutabilidad de Movimientos

Los Movimientos no pueden modificarse ni eliminarse.

---

## R8. Control de permisos

Solo un Miembro perteneciente al Hogar puede modificar su inventario.

---

## R9. Unicidad por Hogar

No puede existir más de un ÍtemDeInventario
para el mismo Producto y Ubicación dentro del mismo Hogar.

---

## R10. Ajustes auditables

Todo ajuste debe registrar un motivo explícito.
