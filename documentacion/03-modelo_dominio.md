# Modelo de Dominio – Contexto Inventario

Este documento define la estructura táctica del dominio
siguiendo principios de Domain-Driven Design (DDD).

El contexto Inventario es el Core Domain del sistema.

---

# 1. Agregado Principal

## ÍtemDeInventario (Aggregate Root)

El ÍtemDeInventario es la raíz del agregado.

Es responsable de:

- Mantener la Existencia
- Validar invariantes
- Registrar Movimientos
- Gestionar Estado
- Validar Consumo
- Gestionar Fecha de Vencimiento

Todas las modificaciones deben realizarse a través de este agregado.

---

# 2. Estructura del Agregado

ÍtemDeInventario contiene:

- id
- hogarId
- productoId
- existencia (Cantidad)
- unidad (Unidad)
- ubicación (Ubicación)
- fechaDeVencimiento (FechaDeVencimiento)
- estado (EstadoDelÍtem)
- movimientos (Lista<Movimiento>)

---

# 3. Entidades del Dominio

## ÍtemDeInventario
Entidad principal del agregado.

## Movimiento
Entidad interna del agregado.

Representa un cambio inmutable en la Existencia.

Atributos:
- id
- tipo (INGRESO, CONSUMO, AJUSTE, MERMA)
- cantidad
- fecha
- motivo (opcional en AJUSTE)
- usuarioId

Los Movimientos no pueden modificarse ni eliminarse.

---

# 4. Objetos de Valor

## Cantidad
- valor numérico
- no negativo

## Unidad
- UNIDADES
- KILOGRAMOS
- LITROS

## Ubicación
- REFRIGERADOR
- DESPENSA
- CONGELADOR

## FechaDeVencimiento
- no puede ser nula
- valida si está vencido

---

# 5. Invariantes del Agregado

R1. La Existencia nunca puede ser negativa.
R2. Todo cambio de Existencia debe generar un Movimiento.
R3. No se puede consumir un Ítem en estado VENCIDO.
R4. Si Existencia = 0 → Estado = SIN_EXISTENCIA.
R5. Si FechaDeVencimiento <= hoy → Estado = VENCIDO.
R6. Los Movimientos son inmutables.
R7. No se permite modificar directamente la Existencia sin pasar por el agregado.

---

# 6. Métodos del Agregado

- incrementarExistencia(cantidad)
- consumirExistencia(cantidad)
- ajustarExistencia(nuevaCantidad, motivo)
- moverUbicación(nuevaUbicación)
- verificarVencimiento(fechaActual)

Todos estos métodos:
- validan invariantes
- generan eventos de dominio
- registran Movimientos
