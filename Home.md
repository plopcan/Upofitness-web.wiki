# 📖 Índice de la Wiki

## 📌 Introducción
- Descripción general del proyecto: Se pretende desarrollar una aplicación que permita a sus usuarios darse de alta en una página, así como la compra de productos. Además, se dará la opción a los usuarios de rol administrador de realizar diversas tareas para el mantenimiento de la página.
- Nombre y color asignado del grupo: Grupo 2 - Violeta
- Temática elegida basada en la psicología del color: Se ha escogido como temática una página web basada en la venta de productos de índole alimentaria. 
- Integrantes del grupo: Pilar López Canalejo, Alejandro Miguel Gómez y Gonzalo Chito Márquez.

## 🎯 Objetivos y Requisitos

## Objetivo General
Desarrollar una plataforma de comercio electrónico segura y escalable para la venta de productos alimenticios, que permita a los usuarios registrarse, navegar por el catálogo y realizar compras, mientras ofrece a los administradores herramientas completas para la gestión del sitio.

## Objetivos Funcionales

### Para Usuarios Registrados/No Registrados
- **Registro y Autenticación**:
  - Sistema de registro de nuevos usuarios con validación de email
  - Login/logout seguro con recuperación de contraseña
- **Gestión de Perfil (registrado y logado)**:
  - Edición de datos personales
  - Gestión de direcciones de envío
  - Administración de métodos de pago
- **Catálogo de Productos**:
  - Visualización de productos por categorías
  - Sistema de búsqueda y filtrado
  - Visualización detallada de productos
- **Carrito y Compras (registrado y logado)**:
  - Añadir/eliminar productos al carrito
  - Proceso de checkout con múltiples pasos
  - Aplicación de códigos promocionales
  - Historial de pedidos
- **Lista de Deseos (registrado y logado)**:
  - Creación y gestión de listas de deseos
  - Movimiento de items a carrito

### Para Administradores
- **Gestión de Usuarios**:
  - CRUD completo de usuarios
  - Asignación/revocación de roles
- **Gestión de Productos**:
  - Creación/edición/eliminación de productos
  - Gestión de categorías
  - Control de inventario
- **Gestión de Pedidos**:
  - Visualización y filtrado de pedidos
  - Cambio de estados de pedido
  - Generación de reportes
- **Promociones**:
  - Creación y gestión de descuentos
  - Generación de códigos promocionales
- **Dashboard**:
  - Estadísticas de ventas
  - Métricas de usuarios activos
  - Ingresos y conversiones

## Objetivos No Funcionales

### Seguridad
- Cifrado de datos sensibles (contraseñas, información de pago)
- Protección contra ataques CSRF y XSS
- Validación de inputs en frontend y backend

### Rendimiento
- Paginación para listados largos

### Usabilidad
- Diseño responsive
- Navegación intuitiva y Feedback visual

### Escalabilidad
- Arquitectura modular
- Base de datos optimizada para crecimiento
- Uso de plantillas para las vistas

### Fiabilidad
- Logging de errores y monitorización
- Tolerancia a fallos en procesos críticos
- Validación de stock en tiempo real

### Mantenibilidad
- Código bien documentado
- Estándares de codificación consistentes
- Pruebas unitarias y de integración
- Sistema de despliegue continuo

## Consideraciones de Temática (Violeta)
- Diseño que evoque elegancia y calidad (tonalidades violetas)
- Fotografía de alimentos premium
- Tipografía legible pero sofisticada
- Efectos visuales sutiles que refuercen la identidad de marca

## 🗂️ Arquitectura de la Base de Datos
- Diagrama UML de la base de datos:
```mermaid
classDiagram
    class User {
        +id: Int
        +name: String
        +email: String
        +password: String
        +phone: String
        +role_id: Int
        +image_id: Int
        +wishlist_id: Int
    }

    class Role {
        +id: Int
        +name: String
    }

    class Address {
        +id: Int
        +user_id: Int
        +city: String
        +postal_code: String
        +address: String
        +country: String
        +phone: String
    }

    class Product {
        +id: Int
        +name: String
        +description: String
        +price: Float
        +stock: Int
        +available: Boolean
    }

    class Category {
        +id: Int
        +name: String
        +description: String
    }

    class PromotionCode {
        +id: Int
        +code: String
        +percentage: Float
        +expiration_date: Date
        +uses: Int
    }

    class ProductDiscount {
        +id: Int
        +product_id: Int
        +percentage: Float
        +expiration_date: Date
    }

    class Cart {
        +id: Int
        +user_id: Int
    }

    class Order {
        +id: Int
        +user_id: Int
        +full_address: String
        +total: Float
        +status: String
        +purchase_date: Date
        +promotion_code_id: Int
    }

    class Invoice {
        +id: Int
        +order_id: Int
        +issue_date: Date
        +tax_percentage: Float
        +total_amount: Float
    }

    class Payment {
        +id: Int
        +order_id: Int
        +card_number: String
        +payment_status: Boolean
    }

    class PaymentMethod {
        +id: Int
        +user_id: Int
        +card_number: String
        +expiration_date: Date
        +cvv: Int
    }

    class Image {
        +id: Int
        +product_id: Int
        +url: String
    }

    class WishList {
        +id: Int
        +user_id: Int
    }

    User "1" -- "*" Address : has
    User "1" -- "1" Cart : adds
    User "1" -- "*" Order : places
    User "1" -- "*" PaymentMethod : owns
    User "1" -- "*" Role : has
    User "1" -- "1" Image : has
    User "1" -- "1" WishList : has

    Order "1" -- "1" Address : uses
    Order "1" -- "1" Payment : has
    Order "1" -- "1" Invoice : generates
    Order "1" -- "1" PromotionCode : applies
    Order "*" -- "*" Product : contains

    Payment "*" -- "1" PaymentMethod : uses

    Cart "*" -- "*" Product : includes --- +quantity
    Product "*" -- "*" Category : belongs to
    Product "1" -- "1" ProductDiscount : has
    Product "1" -- "*" Image : has
    WishList "*" -- "*" Product : contains
```
# 📦 Tablas principales

## User
Contiene los datos de los usuarios de la aplicación.

**Campos**: `id`, `name`, `email`, `password`, `phone`, `role_id`, `image_id`, `wishlist_id`.

**Relaciones**:
- Tiene una relación 1:N con `Address`.
- Tiene una relación 1:N con `Order`.
- Tiene una relación 1:N con `PaymentMethod`.
- Pertenece a un `Role`.
- Puede tener una `Image`.
- Tiene una `WishList`.

---

## Role
Define los roles disponibles para los usuarios.

**Campos**: `id`, `name`.

**Relación**:
- Relación 1:N con `User`.

---

## Address
Almacena las direcciones de los usuarios.

**Campos**: `id`, `user_id`, `city`, `postal_code`, `address`, `country`, `phone`.

**Relación**:
- Pertenece a `User`.
- Puede estar asociada a un `Order`.

---

## Product
Contiene los productos disponibles en la tienda.

**Campos**: `id`, `name`, `description`, `price`, `stock`, `available`.

**Relaciones**:
- Muchos a muchos con `Cart` (incluye cantidad).
- Muchos a muchos con `WishList`.
- Relación N:M con `Category`.
- Relación 1:N con `Image`.
- Relación 1:1 con `ProductDiscount`.

---

## Category
Agrupa productos por categorías.

**Campos**: `id`, `name`, `description`.

**Relación**:
- N:M con `Product`.

---

## PromotionCode
Define los códigos de descuento.

**Campos**: `id`, `code`, `percentage`, `expiration_date`, `uses`.

**Relación**:
- Puede aplicarse a un `Order`.

---

## ProductDiscount
Define descuentos individuales para productos.

**Campos**: `id`, `product_id`, `percentage`, `expiration_date`.

**Relación**:
- 1:1 con `Product`.

---

## Cart
Representa los carritos de compra de los usuarios.

**Campos**: `id`, `user_id`.

**Relación**:
- N:M con `Product` (añade campo `quantity`).

---

## Order
Representa un pedido realizado por un usuario.

**Campos**: `id`, `user_id`, `full_address`, `total`, `status`, `purchase_date`, `promotion_code_id`.

**Relaciones**:
- Pertenece a `User`.
- Contiene productos (N:M).
- Puede usar un `PromotionCode`.
- Genera una `Invoice`.
- Tiene una `Payment`.
- Puede usar una `Address`.

---

## Invoice
Factura asociada a un pedido.

**Campos**: `id`, `order_id`, `issue_date`, `tax_percentage`, `total_amount`.

**Relación**:
- 1:1 con `Order`.

---

## Payment
Registro de los pagos de los pedidos.

**Campos**: `id`, `order_id`, `card_number`, `payment_status`.

**Relaciones**:
- 1:1 con `Order`.
- Usa un `PaymentMethod`.

---

## PaymentMethod
Métodos de pago registrados por los usuarios.

**Campos**: `id`, `user_id`, `card_number`, `expiration_date`, `cvv`.

**Relación**:
- Pertenece a `User`.

---

## Image
Imágenes asociadas a usuarios o productos.

**Campos**: `id`, `product_id`, `url`.

**Relaciones**:
- Puede pertenecer a `User`.
- Puede pertenecer a `Product`.

---

## WishList
Lista de deseos del usuario.

**Campos**: `id`, `user_id`.

**Relación**:
- N:M con `Product`.
- Pertenece a `User`.

## 📑 Casos de Uso

## 🛒 Caso de Uso Principal: Comprar Productos

**Actor**: Usuario registrado y logado  
**Precondición**: El usuario debe haber iniciado sesión  
**Flujo Normal**:
1. El usuario navega por el catálogo de productos
2. Selecciona "Añadir al carrito" en uno o varios productos
3. Accede a su carrito de compras
4. Verifica los productos y cantidades
5. Selecciona "Proceder al pago"
6. El sistema muestra:
   - Resumen del pedido
   - Selección de dirección de envío
   - Métodos de pago disponibles
7. El usuario:
   - Confirma dirección de envío
   - Selecciona método de pago
   - Aplica código promocional (opcional)
8. El sistema calcula el total final
9. El usuario confirma la compra
10. El sistema:
    - Registra el pedido
    - Reduce el stock de productos
    - Genera factura digital
    - Envía confirmación por email

**Postcondición**:
- Se crea un nuevo pedido en el sistema
- El usuario recibe confirmación de la compra

**Flujos Alternativos**:
- Si el stock es insuficiente: Notificar al usuario y sugerir alternativas
- Si el pago falla: Reintentar o seleccionar otro método
- Si hay error en los datos: Mostrar mensaje específico

---

## 📝 Casos de Uso Complementarios

### 1. Registro de Usuarios
**Actor**: Usuario no registrado  
**Flujo Normal**:
1. Usuario selecciona "Registrarse"
2. Completa formulario con:
   - Nombre completo
   - Email válido
   - Contraseña segura
   - Teléfono (opcional)
3. El sistema:
   - Valida los datos
   - Crea cuenta inactiva
4. Cuenta se activa

**Flujos Alternativos**:
- Email ya registrado: Sugerir recuperar contraseña
- Datos inválidos: Mostrar errores específicos

---

### 2. Login
**Actor**: Usuario registrado  
**Precondición**: El usuario debe estar registrado  
**Flujo Normal**:
1. Usuario accede a "Iniciar sesión"
2. Introduce email y contraseña
3. El sistema:
   - Verifica credenciales
   - Registra acceso
4. Usuario es redirigido a su cuenta

**Flujos Alternativos**:
- Credenciales incorrectas: Mostrar error
- Cuenta no verificada: Solicitar reenvío de email
- Cuenta bloqueada: Informar y contactar soporte

---

### 3. Gestión de Carrito
**Actor**: Usuario registrado y logado  
**Flujo Normal**:
1. Usuario añade productos al carrito
2. Accede a "Mi carrito"
3. Puede:
   - Modificar cantidades
   - Eliminar productos
   - Guardar para después (mover a wishlist)
   - Continuar comprando
4. El sistema actualiza total en tiempo real

**Flujos Especiales**:
- Producto agotado durante sesión: Notificar y remover
- Precio actualizado: Mostrar advertencia

---

### 4. Administración de Productos (Admin)
**Actor**: Administrador  
**Precondición**: Usuario con rol administrador logado  
**Flujo Normal**:
1. Accede al panel de administración
2. Selecciona "Gestión de Productos"
3. Puede:
   - Añadir nuevo producto (con imágenes, categorías, etc.)
   - Editar productos existentes
   - Gestionar stock
   - Activar/desactivar productos
4. El sistema valida cambios y actualiza catálogo

**Flujos Alternativos**:
- Datos inválidos: Mostrar errores específicos
- Intento de eliminar producto con pedidos: Archivar en lugar de borrar

---

### 5. Consultar Top Productos Deseados (Admin)
**Actor**: Administrador  
**Precondición**: Usuario con rol administrador logado  
**Flujo Normal**:
1. Accede al panel de administración
2. Selecciona el botón "Top productos deseados"
3. El sistema:
   - Consulta la base de datos
   - Ordena productos por frecuencia en wishlists
   - Muestra vista paginada con:
     - ID
     - Nombre
     - Veces añadido a wishlists

**Flujos Alternativos**:
- Sin datos disponibles: Mostrar mensaje "No hay suficientes datos"
- Error en consulta: Mostrar log de errores (solo admin)

---

### 6. Ver Historial de Pedidos (Admin)
**Actor**: Usuario con rol administrador logado  
**Flujo Normal**:
1. Administrador accede a "Orders and Invoices"
2. El sistema muestra:
   - Listado de pedidos
   - Por cada pedido:
     - Producto asociado
     - Cantidad
     - Precio total
     - Estado
     - Direccion
4. Al seleccionar un pedido:
   - Muestra detalle completo:
     - Fecha de Emisión
     - Porcentaje de Impuestos
     - Monto Total

**Flujos Especiales**:
- Pedido en proceso: Mostrar tiempo estimado de entrega
- Pedido cancelado: Mostrar motivo (si aplica)

---

### 7. Gestión CRUD de Usuarios (Admin)
**Actor**: Administrador  
**Precondición**: Usuario con rol administrador logado  
**Flujo Normal**:

**Crear Usuario**:
1. Selecciona "Añadir usuario" en panel admin
2. Completa formulario con:
   - Datos obligatorios (email, nombre, contraseña temporal)
   - Datos opcionales (teléfono, imagen)
3. Sistema verifica los datos y registra al usuario

**Leer Usuarios**:
1. Accede a listado de usuarios
2. Selecciona a un usuario
3. Se visualizan los datos del usuario

**Actualizar Usuario**:
1. Selecciona usuario a editar
2. Modifica campos editables:
   - Datos personales
3. Sistema registra cambios

**Eliminar Usuario**:
1. Selecciona opción "Eliminar"
2. Sistema:
   - Realiza borrado escalado
   - Conserva datos asociados a pedidos

---

### 8. Filtrar Productos
**Actor**: Usuario registrado y logado  
**Flujo Normal**:
1. Usuario accede a "Products"
2. El sistema muestra:
   - Formulario filtración de productos por categoría
   - Listado de Productos
4. Al seleccionar un filtro el sistema tomara solo los productos que cumplan el filtro

**Flujos Alternativos**:
- No hay productos e dicha categoría: el sistema lo notifica

---

### 9. Gestión CRUD de Descuentos (Admin)
**Crear**:
1. Click en "Crear Nuevo descuento"
2. Completa formulario con:
   - Producto asociado
   - Porcentaje (5-100%)
   - Fecha de expiración
3. Se crea el descuento y el sistema lo comunica

**Leer**:
 1. Click en "Descuentos Productos"
 2. Se muestra el listado de todos los descuentos

**Actualizar**:
1. Click en "Editar"
2. Completa formulario con:
   - Producto asociado
   - Porcentaje (5-100%)
   - Fecha de expiración
3. Se actualiza el descuento y el sistema lo comunica

**Eliminar**:
1. Click en "Eliminar"
2. El sistema pide confirmación
3. El usuario confirma la operación y el descuento queda eliminado del sistema

### 10. Gestión CRUD para Categorías (Admin)
**Crear**:
1. Click en "Crear categoría"
2. Define:
   - Nombre 
   - Descripción
3. Click en "Crear"
4. La categoría se crea

**Leer**:
1. Click en "Categorías"
2. Se muestra el listado de todas las categorías

**Actualizar**:
1. Click en "Actualizar"
2. Completa formulario con:
   - Nombre 
   - Descripción
3. Se actualiza la categoría y el sistema lo comunica

**Eliminar**:
1. Click en "Eliminar"
2. El sistema pide confirmación
3. El usuario confirma la operación y la categoría queda eliminada del sistema


## 🎨 Mockups y Vitas preliminares
### Bocetos iniciales: 
 Se muestran algunos bocetos inciales de la aplicación. Se debe tener en cuenta que dichos diseños seguirán
 adaptándose hasta la release final. 
 - Landing Page:
![image](https://github.com/user-attachments/assets/a0b88f75-e759-469d-b945-4d52b9e09ba3)
 - Login del usuario: 
![image](https://github.com/user-attachments/assets/1c93ea0b-bcbc-4afa-a06b-2a48012b3e60)
 - Carrito: 
![image](https://github.com/user-attachments/assets/473f8611-7a43-413e-b3f7-c94a43e7f469)
 - Editar usuario:
![image](https://github.com/user-attachments/assets/e050703f-26ba-4d95-bb32-f2084a54922d)
 - Vista de productos: 
![image](https://github.com/user-attachments/assets/bb7894c0-206c-4de0-b027-3dda87fd736f)
 - Wishlist: 
![image](https://github.com/user-attachments/assets/9317b8e2-0290-48d7-8af9-b9c40fa935c4)
 - Gestión de usuarios: 
![image](https://github.com/user-attachments/assets/14eac06d-d01c-4e7f-a0c2-b3274a1f0445)

## 📂 Sistema de Control de Versiones

### 🛠️ Uso de GitHub y GitHub Desktop
Hemos utilizado **GitHub** como plataforma de alojamiento, mediante el siguiente flujo de trabajo:

- **Repositorio centralizado** en GitHub para todo el equipo
- **GitHub Desktop** como cliente gráfico principal para:
  - Subir cambios al repositorio
  - Resolver conflictos
  - Gestionar commits
- **Tablero Projects** de GitHub para:
  - Organización mediante Kanban (To Do, In Progress, Done)
  - Creación de issues para cada funcionalidad/error
  - Asignación de tareas a miembros del equipo
  - Seguimiento de hitos
- **Commits descriptivos** siguiendo el formato: [Titulo del commit] + [enlace al commit]

### 🌿 Estrategia de Ramas
Se ha optado por un modelo simplificado de ramificación:

- **Rama principal (`main`)**:
- Única rama de desarrollo
- Todos los commits se realizan directamente sobre ella
- Cada push requiere:
  - Revisión previa del código
  - Verificación de que no rompe funcionalidades existentes
- **Tags/releases**:
- Commits del proyecto se marcan con tags
- Versiones estables generan releases en GitHub

**Razones para esta estrategia**:
- Equipo pequeño (3 desarrolladores)
- Desarrollo ágil con iteraciones rápidas
- Facilidad para mantener consistencia en el código base
- Proyecto con alcance definido y plazo limitado

### Buenas Prácticas Implementadas
1. Commits atómicos (pocos cambio por commit)
2. Mensajes de commit claros con su descripción asociada
3. Push diario cada pocos días para evitar pérdidas
4. Uso de .gitignore para archivos innecesarios
5. Protección de la rama main:
 - Requiere revisión para merges
 - Checks obligatorios

## 📋 Decisiones de Diseño
- Justificación de decisiones importantes de:
  - Arquitectura: Hemos seguido las convenciones de Laravel con estructura MVC estándar, 
    usando Eloquent ORM para modelos, rutas RESTful y autenticación integrada. Aplicamos inyección de dependencias, 
    service providers para funcionalidades complejas y políticas de autorización para control de acceso.
  - Bases de datos: tras múltiples ensayos y errores y correcciones por parte de la profesora, 
    se ha logrado desarrollar el diagrama UML de la aplicación. 
  - Diseño de interfaz: se ha mantenido el diseño establecido con el color base acordado, haciendo
    uso de Bootstrap5 y Vite para una mejor estética.
  - Funcionalidades: se ha ido iterando según la lógica de negocio de una aplicación web orientada
    a una tienda web intentando desarrollar siempre funcionalidades y vistas orientadas a este
    tipo de páginas. 

## 📅 Planificación y Gestión del Proyecto
- División de tareas entre integrantes: se han realizado reuniones semanales para la división de responsabilidades entre
  los integrantes, resolución de dudas y toma de decisiones sobre las medidas correctivas necesarias.
- Cronograma o tabla de avances: se puede ver el avance del proyecto a través del enlace en el repositorio relativo a los commits.

## ✅ Conclusiones
- Valoración del trabajo en equipo: gracias a una correcta división del trabajo, se ha conseguido un gran desarrollo y evolución
  del proyecto y de las aptitudes técnicas y académicas de los integrantes. 
- Dificultades y soluciones aplicadas: Los principales retos fueron la gestión de relaciones complejas en la base de datos y la sincronización del 
  equipo. Para los cuellos de botella en el rendimiento, optimizamos consultas con Eloquent y cacheamos resultados frecuentes. La implementación del framework de Fortify también tuvo una curva de aprendizaje elevada al principio hasta múltiples pruebas y experimentación.

## ✨ Extras
- Docker: Se ha llevado a cabo la dockersificación de la aplicación al completo por docker en una rama alternativa (docker).
- Despliegue en un servidor externo: Se ha llevado a cabo el despliegue de la aplicación en un servidor externo, usando Digital Ocean. Para ello hemos desplegado un droplet (máquina virtual) con una infraestructura LAMP (Linux, Apache, MySQL y PHP), la cual nos ha permitido desplegar la aplicación en un servidor de dicha compañia, y acceder a el remotamente por su ip pública.
- MongoDB: Se ha desarrollado un sistema de valoraciones como funcionalidad adicional usando MongoDB, implementado en una rama independiente a la 
  principal (mongo).
- Pruebas con PHPUnit: Se ha usado el entorno de PHPUnit para el desarrollo de pruebas unitarias de la aplicación.
- Mejoras estéticas: Se han llevado a cabo mejoras significativas con respecto a la landing, así como el resto de páginas de la aplicación para el 
  desarrollo de una interfaz más amigable para futuros usuarios.

A continuación se muestran algunas de las mejoras implementadas en la página con respecto a los bocetos iniciales:
 - Landing Page:
![image](https://github.com/user-attachments/assets/bc7632c4-7f8b-4f45-b8d1-c20b53de8d02)
 - Login del usuario:
![image](https://github.com/user-attachments/assets/f2f63d8c-af9a-46a6-85f4-781be608f3f8)
 - Carrito:
![image](https://github.com/user-attachments/assets/927108c3-6b20-45c5-b10d-83c444388d30)
 - Editar usuario:
![image](https://github.com/user-attachments/assets/754661ad-08a4-4c8f-9c2a-9f757c15989f)
 - Vista de productos:
![image](https://github.com/user-attachments/assets/7bd9317d-5458-4f5d-ae68-210edce3b111)
 - Wishlist:
![image](https://github.com/user-attachments/assets/8705725b-4d04-422d-9efe-6a5523b0737c)
 - Gestión de usuarios:
![image](https://github.com/user-attachments/assets/e25d8bd1-875d-4031-9a7c-9465be47f022)