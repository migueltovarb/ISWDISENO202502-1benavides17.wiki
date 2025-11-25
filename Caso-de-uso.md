Caso de Uso: Realizar Pedido en la Plataforma de Restaurante
# 1. Nombre del Caso de Uso

CU-01 – Realizar Pedido

# 2. Actores

Cliente (Usuario Final)
Persona que navega la aplicación para ver el menú y realizar pedidos.

API Gateway / BFF
Intermediario entre el cliente y los servicios del backend.

Servicio de Pedidos
Procesa la creación del pedido.

Servicio de Inventario
Valida disponibilidad de productos.

Adaptador de Pago
Orquesta el pago con la pasarela externa.

Pasarela de Pago (Servicio Externo)
Procesa el cobro.

Servicio de Notificaciones
Envía confirmaciones al cliente.

# 3. Propósito

Permitir que un cliente seleccione productos del menú, confirme su carrito, pague y genere un pedido válido listo para preparación.

# 4. Precondiciones

El cliente está autenticado en la aplicación.

El menú está disponible y actualizado.

La pasarela de pagos está operativa.

# 5. Flujo Principal

El cliente navega por el menú desde la App Web/Móvil.

El cliente agrega productos al carrito.

El cliente revisa el carrito y selecciona la opción “Realizar pedido”.

El sistema solicita al Servicio de Inventario la confirmación de existencias.

El inventario confirma cantidades disponibles.

El cliente selecciona un método de pago.

El sistema envía la transacción al Adaptador de Pago.

El Adaptador de Pago redirige la transacción a la Pasarela de Pago.

La pasarela aprueba el pago.

El Servicio de Pedidos registra el pedido en la base de datos.

El sistema envía una notificación de confirmación al cliente.

El sistema muestra el código y estado del pedido (“En preparación”).

# 6. Flujos Alternos
A1 – Producto sin stock

4a. El Servicio de Inventario indica que un producto no tiene disponibilidad.
4b. El sistema muestra un mensaje de aviso al cliente.
4c. El cliente puede ajustar su carrito o cancelar la operación.

A2 – Error con la pasarela de pago

9a. La pasarela de pagos rechaza la transacción.
9b. El sistema muestra el error al cliente.
9c. El cliente puede reintentar el pago o elegir otro método.

A3 – Carrito modificado

3a. Si un producto cambió de precio o fue removido del menú, el sistema solicita actualizar el carrito.
3b. El cliente acepta o modifica el pedido.

# 7. Postcondiciones

Si el pago fue exitoso, el pedido queda registrado, notificado y listo para preparar.

Si no hubo pago, no se genera ningún pedido.

8. Reglas de Negocio

RN-01: Un pedido solo se genera si todos los productos tienen stock disponible.

RN-02: Los precios aplicados deben ser los vigentes durante la confirmación del pedido.

RN-03: El pedido solo pasa a “Preparación” si la pasarela confirma el pago.

RN-04: Toda transacción debe quedar registrada en el sistema de auditoría.