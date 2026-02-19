# Lenguaje Ubicuo

Este documento define los términos oficiales del dominio.
Todos los equipos deben utilizar exclusivamente estas definiciones.

---

## Hogar

Unidad organizacional que agrupa miembros y su inventario compartido.

Un hogar posee:
- Miembros
- Inventario
- Roles internos

---

## Miembro

Usuario que pertenece a un Hogar.

Un miembro puede:
- Consultar inventario
- Registrar movimientos
- Recibir alertas

---

## Rol

Define los permisos dentro del Hogar.

Tipos:
- ADMINISTRADOR
- MIEMBRO

---

## Producto

Elemento alimenticio identificable dentro del sistema.

Ejemplo:
- Leche Entera 1L
- Arroz Grado 1 1kg

Un Producto pertenece a una Categoría.

---

## Categoría

Clasificación funcional del Producto.

Ejemplos:
- Lácteos
- Carnes
- Vegetales
- Abarrotes

---

## Ítem de Inventario

Representa un Producto almacenado en un Hogar.

Contiene:
- Producto
- Cantidad disponible
- Unidad de medida
- Ubicación
- Fecha de vencimiento
- Estado

Es la entidad principal del dominio de Inventario.

---

## Cantidad (Objeto de Valor)

Representa el valor numérico disponible de un Ítem de Inventario.

Reglas:
- Nunca puede ser negativa.
- Debe estar asociada a una Unidad.

---

## Unidad (Objeto de Valor)

Define la unidad de medida de la Cantidad.

Tipos:
- UNIDADES
- KILOGRAMOS
- LITROS

---

## Ubicación (Objeto de Valor)

Define el lugar físico dentro del Hogar donde se encuentra el Ítem de Inventario.

Tipos:
- REFRIGERADOR
- DESPENSA
- CONGELADOR

---

## Fecha de Vencimiento (Objeto de Valor)

Fecha límite de consumo seguro del Ítem de Inventario.

Reglas:
- No puede ser nula.
- Si es menor o igual a la fecha actual, el ítem se considera VENCIDO.

---

## Existencia

Cantidad actual disponible de un Ítem de Inventario.

Es el resultado acumulado de todos los Movimientos asociados.

---

## Movimiento

Registro inmutable que representa una modificación en la Existencia
