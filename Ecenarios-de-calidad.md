| Nº | Atributo de Calidad     | Estímulo                                                            | Fuente                        | Ambiente                                           | Respuesta Esperada                                                                                  | Medida de Éxito                       | Prioridad |
| -- | ----------------------- | ------------------------------------------------------------------- | ----------------------------- | -------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------- | --------- |
| 1  | **Rendimiento**         | Pico de **150 solicitudes por segundo** durante la hora de almuerzo | Clientes realizando pedidos   | Sistema operando con menú, pedidos y pagos activos | Autoescalado del backend y base de datos; caché para menú; procesamiento asincrónico y sin bloqueos | **p95 < 900 ms** en POST /pedidos     | Alta      |
| 2  | **Disponibilidad**      | Caída del servicio de notificaciones                                | Servicio de notificaciones    | Pedidos y pagos en funcionamiento                  | Pedidos continúan; notificaciones se reenvían automáticamente al restaurarse el servicio            | **100% notificaciones reenviadas**    | Alta      |
| 3  | **Seguridad**           | Intento de acceso no autorizado a información de clientes           | Usuario sin permisos          | Consultas a historial y datos personales           | Bloqueo inmediato; auditoría del intento; alerta al administrador                                   | **0 accesos no autorizados**          | Alta      |
| 4  | **Tolerancia a Fallos** | Falla del servicio de pagos externo (Stripe, PayU, etc.)            | Pasarela de pagos             | Usuario realizando compra                          | Pedido queda en “pendiente de pago”; reintentos automáticos; permitir cambiar medio de pago         | **> 95% pedidos recuperados**         | Alta      |
| 5  | **Usabilidad**          | Usuario nuevo no entiende cómo personalizar un plato                | Cliente                       | Navegación del menú (web o móvil)                  | Interfaz intuitiva, pasos guiados, iconos claros y total actualizado en tiempo real                 | **< 20 s** para personalizar un plato | Media     |
| 6  | **Escalabilidad**       | Aumento de tráfico por campaña (5× visitas normales)                | Marketing / clientes          | Carga concurrente elevada                          | Autoescalado horizontal; CDN para imágenes; balanceador de carga                                    | **0 errores 5xx**                     | Alta      |
| 7  | **Mantenibilidad**      | Cambio en reglas del menú (combos, ingredientes, extras)            | Administrador del restaurante | Panel de gestión activo                            | Cambios aplicados rápidamente sin afectar el servicio                                               | **0 minutos de downtime**             | Media     |
| 8  | **Integridad de Datos** | Desconexión del servidor durante creación de un pedido              | Infraestructura               | Proceso de registro del pedido                     | Transacción abortada sin efectos; no se generan pedidos duplicados                                  | **0 pedidos duplicados**              | Alta      |
| 9  | **Interoperabilidad**   | Integración con sistemas de entrega externos (Rappi, Uber Eats)     | Plataforma de terceros        | API del restaurante                                | Sincronización completa de estados (recibido → preparado → enviado → entregado)                     | **99% sincronización exitosa**        | Media     |
| 10 | **Privacidad**          | Consulta de historial de pedidos                                    | Usuario autenticado           | Navegación normal                                  | Solo mostrar información del propietario de la cuenta                                               | **100% cumplimiento**                 | Alta      |
# 1. Rendimiento:
El sistema debe permitir registrar un incidente en menos de 3 segundos, incluso cuando varios usuarios estén activos al mismo tiempo. La plataforma debe responder rápido para evitar retrasos en la gestión de fallas.

# 2. Disponibilidad:
La aplicación debe estar disponible 24/7, con una tasa mínima de disponibilidad del 99%, garantizando que los usuarios puedan reportar incidentes en cualquier momento sin interrupciones.

# 3. Seguridad:
Toda la información registrada debe viajar cifrada, y solo usuarios autorizados pueden acceder o modificar incidentes. Debe existir control de roles para proteger datos sensibles.

# 4. Usabilidad:
El sistema debe ser fácil de usar y permitir que un usuario nuevo registre un incidente sin necesidad de capacitación avanzada. Las pantallas deben ser claras e intuitivas.

# 5. Mantenibilidad:
El sistema debe permitir realizar ajustes y actualizaciones sin afectar la operación diaria. Las mejoras deben integrarse fácilmente para asegurar evolución continua.

# 6. Escalabilidad:
La plataforma debe soportar un aumento en el número de usuarios y en la cantidad de incidentes sin perder estabilidad ni rendimiento.