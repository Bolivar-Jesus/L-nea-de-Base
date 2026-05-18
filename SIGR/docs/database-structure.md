# Estructura de Base de Datos

Este documento describe de manera conceptual las entidades principales de la línea base del sistema SIGR.

## usuarios
- Entidad para almacenar datos de los usuarios del sistema.
- Campos esperados: identificación, nombre, correo electrónico, rol y estado.
- Utilizado en autenticación y control de acceso.

## pedidos
- Entidad para representar pedidos realizados en el restaurante.
- Campos esperados: número de pedido, cliente, lista de productos, total y estado.
- Base para la gestión de ventas y seguimiento de servicio.

## reservas
- Entidad para registrar reservas de mesas.
- Campos esperados: fecha, hora, cliente, número de personas y estado de confirmación.
- Permite administrar la ocupación del restaurante.

## platos
- Entidad para definir el menú de productos disponibles.
- Campos esperados: nombre, descripción, categoría, precio y disponibilidad.
- Soporta el módulo de menú y la composición de pedidos.

## ventas
- Entidad orientada al registro de ingresos y transacciones.
- Campos esperados: referencia, fecha, total, método de pago y detalles de pedido.
- Utilizada en reportes financieros y estadísticas.
