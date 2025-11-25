# Diagrama de contexto 
El siguiente diagrama de contexto muestra la vista general del sistema, identificando los actores externos que interactúan con la plataforma y los principales flujos de información. Este nivel permite comprender cómo el sistema central se relaciona con clientes, administradores y servicios externos como pagos, inventario, notificaciones y plataformas de entrega. Su objetivo es ofrecer una visión simple y clara del alcance del sistema y los límites que lo conectan con otras entidades.
<img width="850" height="619" alt="image" src="https://github.com/user-attachments/assets/cf94f934-baae-491e-9c0a-3a2da274ce03" />
# Diagrama de clases 
Este diagrama representa la estructura principal del sistema, mostrando las clases, atributos, métodos y relaciones entre entidades como usuarios, pedidos, pagos, notificaciones, platos, ingredientes, carrito y auditoría.
<img width="795" height="1355" alt="image" src="https://github.com/user-attachments/assets/ba38f326-85a7-4b95-9aca-11f1a02ececc" />
# Diagrama de componentes
Este diagrama muestra la arquitectura completa del sistema, incluyendo la interacción entre el frontend, la capa API/orquestación, los servicios core del backend, los servicios de apoyo, las integraciones internas y las conexiones con servicios externos como pasarelas de pago, notificaciones y plataformas de entrega. Representa cómo fluye la información entre los distintos componentes y cómo se organiza la estructura técnica de la plataforma.
<img width="987" height="814" alt="image" src="https://github.com/user-attachments/assets/247eda6e-c887-471c-995b-c72e8052dd0e" />
# Diagrama de desarrollo 
Este diagrama muestra la arquitectura basada en microservicios del sistema, detallando cómo el cliente interactúa con el API Gateway/BFF y cómo cada microservicio independiente (pedidos, pagos, autenticación, menú, notificaciones y servicios externos) se comunica entre sí. También se incluyen los servicios de apoyo como base de datos, cache, logs, auditoría y eventos de flujo, ilustrando el flujo completo de datos y operaciones dentro de la plataforma.
<img width="816" height="552" alt="image" src="https://github.com/user-attachments/assets/ae3a471e-6c24-4971-8aee-7634661b816a" />
# Diagrama de despliegue
Este diagrama muestra cómo se despliega la plataforma en infraestructura real, incluyendo la distribución del frontend, el CDN, el API Gateway y los distintos microservicios dentro del clúster backend. También se ilustran las conexiones con servicios externos, la base de datos, el sistema de logs, la caché distribuida y los adaptadores de entrega, evidenciando cómo cada componente opera en producción y cómo se comunican entre sí dentro del entorno de despliegue.
<img width="688" height="648" alt="image" src="https://github.com/user-attachments/assets/95edccd8-9c13-4785-8c99-dcf8cc932eec" />
