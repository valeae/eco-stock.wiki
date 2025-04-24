## Visión general
El sistema sigue una arquitectura cliente-servidor con frontend y backend separados pero alojados en un mismo repositorio:

- **Frontend**: Interfaz de usuario desarrollada con [tecnología elegida]
- **Backend**: API RESTful desarrollada con [tecnología elegida]
- **Base de datos**: [Base de datos elegida]

## 🧱 Diagrama de Arquitectura
El sistema EcoStock se estructura en una arquitectura de tipo cliente-servidor de tres capas:

1. **Capa de presentación (Frontend)**: Interfaz gráfica desarrollada en HTML5, CSS3 y JavaScript, accesible desde navegadores modernos.
2. **Capa lógica (Backend)**: Servidor Node.js con Express, encargado de manejar las peticiones del cliente, procesar la lógica de negocio y comunicarse con la base de datos.
3. **Capa de datos (Base de datos)**: MySQL almacena la información estructurada del sistema (usuarios, insumos, proveedores, inventario, etc.).
Esta arquitectura permite una separación clara de responsabilidades, facilita el mantenimiento, y permite escalar el sistema fácilmente.

# imagen del diagrama de arquitectura

### Diagrama de clases
![image](https://github.com/user-attachments/assets/a8fd96ad-da5f-4f77-a555-41f2d1011868)

### Diagrama de entidad-relación (ERD)
![image](https://github.com/user-attachments/assets/aa836084-562f-4a81-932e-f1c0b839b4f5)

## Estructura del repositorio

## 📂 Tecnologías utilizadas
### 🔧 Frontend
- **HTML5** y **CSS3**: para estructurar y estilizar la interfaz.
- **JavaScript**: para funciones interactivas.
- **Framework sugerido:** Bootstrap o cualquier librería de componentes si aplica.

### ⚙️ Backend
- **Node.js**: para la lógica del servidor.
- **Express.js**: framework para el manejo de rutas y controladores.

### 🗄️ Base de Datos
- **MySQL**: sistema de gestión de bases de datos relacional.
- Soporte para operaciones CRUD completas y relaciones entre tablas.

### 🛡️ Seguridad
- **Manejo de sesiones y autenticación**.
- Control de roles y permisos para el acceso al sistema.

### 🌐 Infraestructura
- **Servidor web**: Compatible con despliegues en servicios como servidores propios.
- **Respaldo y despliegue**: Basado en scripts de copia de seguridad y automatización de versiones.
