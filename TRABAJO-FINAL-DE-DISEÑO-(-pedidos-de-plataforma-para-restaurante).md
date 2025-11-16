# Sistema de Gestión de Pedidos para Restaurante

## Descripción General

Sistema para la gestión de pedidos de un restaurante, basado en el código existente en Java.  
Permite:

- Registrar usuarios.
- Iniciar sesión.
- Consultar catálogo de productos.
- Crear pedidos con múltiples productos.
- Definir tipo de entrega (DOMICILIO o TIENDA).
- Generar una notificación asociada al pedido.

---

## Arquitectura del Sistema

### Tecnologías

- *Lenguaje*: Java  
- *Framework backend previsto*: Spring Boot  
- *Base de datos prevista*: MongoDB  

(En el código actual, los datos se manejan en memoria.)

### Capas y Paquetes

- com.Main  
  - Aplicación de consola, muestra menú e interactúa con el usuario.

- com.modelo  
  - Usuario  
  - Producto  
  - Pedido  
  - DetallePedido  
  - Notificacion

- com.servicio  
  - SistemaPedidos (fachada y punto central de la lógica de negocio).

---

## Modelo de Dominio

### Usuario (com.modelo.Usuario)

- *Atributos principales*: id, nombre, email, contrasena, rol.  
- *Comportamiento*:
  - Registrar (mensaje en consola).
  - Iniciar sesión validando email y contraseña.

### Producto (com.modelo.Producto)

- *Atributos principales*: idProducto, nombre, precio, descripcion, categoria, imagen.  
- Representa los productos que el cliente puede pedir.

### Pedido (com.modelo.Pedido)

- *Atributos principales*: idPedido, fecha, estado, total, tipoEntrega, id, usuario, detalles, notificacion.  
- *Comportamiento*:
  - Agregar detalles de pedido.
  - Calcular total.
  - Actualizar estado.
  - Generar notificación.

### DetallePedido (com.modelo.DetallePedido)

- *Atributos principales*: cantidad, subtotal, producto.  
- Calcula el subtotal como precio * cantidad.

### Notificacion (com.modelo.Notificacion)

- *Atributos principales*: idNotificacion, mensaje, fechaEnvio.  
- Al enviar, registra la fecha y muestra el mensaje en consola.

### SistemaPedidos (com.servicio.SistemaPedidos)

- Implementado como *Singleton*.  
- Mantiene listas de Usuario, Producto y Pedido.  
- Proporciona operaciones para registrar usuarios, listar/buscar productos, crear pedidos, agregar productos a pedidos y listar pedidos.

---

## Flujos Principales

> Detalles completos se representarán en los diagramas. Aquí solo se indican los pasos generales.

### Flujo 1: Registro e Inicio de Sesión

- Registrar usuario con nombre, email, contraseña y rol.
- Iniciar sesión con email y contraseña.
- Mantener referencia al usuario autenticado para operar sobre pedidos.

### Flujo 2: Creación de Pedido

- Usuario autenticado selecciona tipo de entrega (DOMICILIO / TIENDA).
- Se crea un pedido asociado al usuario.
- Se agregan productos y cantidades.
- Se calcula el total.
- Se genera una notificación del pedido.

### Flujo 3: Consulta de Pedidos

- Listar pedidos existentes.
- Mostrar detalles y total de cada pedido.

---

## Requerimientos Funcionales

- *HU01: Registro de usuarios*  
  El sistema debe permitir registrar nuevos usuarios con nombre, email, contraseña y rol.

- *HU02: Autenticación de usuarios*  
  El sistema debe permitir que un usuario inicie sesión validando su email y contraseña.

- *HU03: Gestión de catálogo de productos*  
  El sistema debe mantener un listado de productos disponibles para ser pedidos.

- *HU04: Visualización de productos*  
  El sistema debe mostrar al usuario el catálogo de productos con su identificador y precio.

- *HU05: Creación de pedidos*  
  El sistema debe permitir que un usuario autenticado cree un pedido asociado a su cuenta.

- *HU06: Selección de tipo de entrega*  
  El sistema debe permitir definir el tipo de entrega de un pedido como DOMICILIO o TIENDA.

- *HU07: Agregado de productos al pedido*  
  El sistema debe permitir agregar uno o varios productos a un pedido, indicando la cantidad.

- *HU08: Cálculo automático del total del pedido*  
  El sistema debe calcular automáticamente el total del pedido a partir de los subtotales de sus detalles.

- *HU09: Generación de notificación de pedido*  
  El sistema debe generar una notificación al crear un pedido, registrando mensaje y fecha de envío.

- *HU10: Consulta de pedidos registrados*  
  El sistema debe permitir listar los pedidos registrados junto a sus detalles y totales.

---

## Diagramas

### Diagrama de Componentes

(Espacio reservado para el diagrama de componentes basado en las capas y paquetes descritos.)
<img width="790" height="768" alt="image" src="https://github.com/user-attachments/assets/f7c7b172-37c5-4ee2-a4be-34fe037f8f67" />


### Diagrama de Clases

(Espacio reservado para el diagrama UML de clases con las entidades del modelo de dominio.)
<img width="775" height="656" alt="image" src="https://github.com/user-attachments/assets/0c823980-c72b-4101-b993-2ac179a07140" />


### Diagrama de Mapeo de HU

(Espacio reservado para el diagrama que relaciona las HU con clases y métodos del sistema.)
<img width="1280" height="626" alt="image" src="https://github.com/user-attachments/assets/71ba5b9b-7dac-448d-bd42-2d005e85daac" />


### Diagrama de Contexto

(Espacio reservado para el diagrama de contexto que muestre actores externos y el sistema.)
![PROYECTO DISEÑO (4) (2)](https://github.com/user-attachments/assets/2fb0a5a6-102a-4d25-92e3-ee5e6fee35f8)

Diagrama UML

(Un diagrama UML es una representación visual estandarizada que permite modelar la estructura, comportamiento y relaciones de un sistema en el proceso de desarrollo de software)
<img width="1366" height="809" alt="image" src="https://github.com/user-attachments/assets/1f5d8399-c431-4467-9e7b-0bc3cdf7bd9a" />

Diagrama de Infraestructura

(Un diagrama de infraestructura muestra la organización física y lógica de los componentes de hardware, servidores, redes y sistemas que soportan un software o aplicación)
<img width="536" height="748" alt="image" src="https://github.com/user-attachments/assets/bd878ac8-ba16-4ae4-b308-41f6794ee5b4" />



