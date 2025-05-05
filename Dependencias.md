# Principales dependencias

## Backend `conectados-backend`


Paquete | Descripción
-- | --
bcryptjs | Librería para encriptar contraseñas de forma segura usando el algoritmo bcrypt.
cors | Middleware para habilitar el intercambio de recursos entre dominios (CORS), necesario para que el frontend se comunique con el backend.
dotenv | Permite cargar variables de entorno desde un archivo .env al process.env.
express | Framework web minimalista y rápido para Node.js que facilita la creación de APIs REST.
helmet | Middleware que ayuda a proteger la app configurando cabeceras HTTP seguras.
jsonwebtoken | Manejo de autenticación mediante JWT (JSON Web Tokens). Se usa para generar y verificar tokens de sesión.
morgan | Middleware para registrar peticiones HTTP en consola (logging). Útil para debugging.
mysql2 | Cliente para conectarse a bases de datos MySQL desde Node.js. Compatible con Promesas.
sequelize | ORM (Object Relational Mapping) que permite interactuar con bases de datos SQL de forma orientada a objetos.
sequelize-cli | Herramienta de línea de comandos para gestionar modelos, migraciones y seeds con Sequelize.
socket.io | Permite comunicación en tiempo real entre cliente y servidor a través de WebSockets.
nodemon (dev) | Recarga automática del servidor Node.js al detectar cambios en archivos fuente. Usado en desarrollo.


## Frontend `conectados-app`


Paquete | Descripción
-- | --
@testing-library/* | Conjunto de herramientas para testear componentes React (render, interacción, assertions).
axios | Cliente HTTP basado en promesas para consumir APIs REST desde el frontend.
jwt-decode | Decodifica tokens JWT en el cliente sin necesidad de validarlos. Útil para obtener datos del usuario.
react | Librería principal para construir interfaces de usuario basadas en componentes.
react-dom | Permite renderizar componentes React en el DOM del navegador.
react-router-dom | Sistema de enrutamiento para manejar navegación entre páginas dentro de la SPA.
react-scripts | Scripts y configuración estándar para apps React creadas con create-react-app.
sass | Preprocesador CSS que permite el uso de variables, anidamiento, mixins, etc. Mejora el mantenimiento del estilo.
socket.io-client | Cliente WebSocket para React, que permite comunicación en tiempo real con el servidor socket.io.
web-vitals | Herramienta para medir métricas clave de rendimiento (como LCP, FID, CLS).
playwright (dev) | Herramienta de automatización de pruebas de extremo a extremo en navegadores. Se usa para testing del frontend.

