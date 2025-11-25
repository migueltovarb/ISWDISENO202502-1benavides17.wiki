# 📘 Tabla de Requerimientos Funcionales

| ID       | Requerimiento                     | Descripción                                                                                                                                    | Prioridad |
|----------|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| **RF01** | Crear Usuario                     | El sistema debe permitir crear un nuevo usuario con nombre, correo y contraseña.                                                               | Alta      |
| **RF02** | Autenticar Usuario                | El sistema debe permitir iniciar sesión con correo y contraseña.                                                                               | Alta      |
| **RF03** | Validar Correo Único              | El sistema debe validar que el correo del usuario sea único dentro de la plataforma.                                                           | Alta      |
| **RF15** | Gestión de Contraseñas            | Recuperación y cambio de contraseña mediante enlace enviado por correo al usuario.                                                              | Alta      |
| **RF04** | Visualización del Menú            | Mostrar el menú disponible con platos, precios, imágenes, descripciones y disponibilidad en tiempo real.                                       | Alta      |
| **RF05** | Personalización de Platos         | Permitir al cliente agregar o quitar ingredientes, seleccionar tamaño, agregar observaciones y ver el precio actualizado automáticamente.      | Alta      |
| **RF06** | Carrito de Compras                | Permitir agregar, editar y eliminar productos del carrito; mostrar subtotal, impuestos y total en tiempo real.                                 | Alta      |
| **RF07** | Procesar Pedido                   | El usuario podrá confirmar un pedido seleccionando tipo de entrega (recoger o domicilio) y viendo un resumen antes de enviarlo.                | Alta      |
| **RF08** | Métodos de Pago                   | Integración con tarjeta de crédito/débito, PayPal, transferencias o pago contra entrega; manejo de estados del pago y comprobantes.            | Alta      |
| **RF09** | Notificaciones de Pedido          | Envío de notificaciones del estado del pedido (recibido, en preparación, listo, enviado) vía app, correo o SMS.                                | Alta      |
| **RF10** | Seguimiento del Pedido            | Visualización en tiempo real del estado del pedido y tiempo estimado de entrega o recogida.                                                     | Alta      |
| **RF11** | Historial de Pedidos              | Permitir al usuario consultar pedidos anteriores, ver detalles y repetir pedidos pasados con un clic.                                           | Alta      |
| **RF12** | Gestión Administrativa del Menú   | Administradores pueden crear, editar o eliminar platos; gestionar disponibilidad, precios e inventario.                                         | Alta      |
| **RF13** | Gestión de Pedidos Internos       | El restaurante puede ver pedidos en cola, actualizar estado, gestionar tiempos de preparación y observar demanda.                               | Alta      |
| **RF14** | Auditoría de Actividades          | Registrar actividades importantes como cambios de menú, modificaciones de pedidos o actualizaciones de inventario.                              | Alta      |


Requerimientos Funcionales – Plataforma de Pedidos de Restaurante

Esta sección describe los requerimientos funcionales del sistema, los cuales definen el comportamiento esperado de la plataforma desde el punto de vista del usuario final, administradores y personal del restaurante.

Los requerimientos están organizados por procesos clave para facilitar su consulta y asegurar una visión clara del alcance del sistema.

#  Objetivo de la Plataforma

* La plataforma de pedidos del restaurante permite a los clientes:

* Registrarse y autenticarse.

* Ver el menú en tiempo real.

* Personalizar platos.

* Realizar pedidos y pagos.

* Hacer seguimiento del estado del pedido.

* A su vez, permite al personal del restaurante:

* Administrar menú, inventario y disponibilidad.

* Gestionar pedidos internos.

* Registrar actividad para auditoría.

* Alcance de los Requerimientos

# Los requerimientos aquí presentados incluyen:

* Acciones del usuario final.

* Gestión interna del restaurante.

* Integración con sistemas de pago, notificaciones y entregas.

* Funcionalidades que soportan operación, seguridad y auditoría.