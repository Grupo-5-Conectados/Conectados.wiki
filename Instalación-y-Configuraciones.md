# Instalación y Configuración

Esta guía detalla cómo instalar y configurar el entorno de desarrollo y producción.

## Requisitos previos

- Tener instalado Git, Node.js/Python/Java (según el lenguaje).
- Acceso a la terminal o consola.

## Pasos de instalación

```
git clone https://github.com/Grupo-5-Conectados/Conectados.git
cd conectados-backend
npm install  
cd ..
cd conectados-frontend
npm install 
```

# Variables de entorno
Edita el archivo .env de la siguiente forma:

```
PORT=4000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=contraseña
DB_NAME=conectados
JWT_SECRET=UnaClaveSegura
```

# Ejecución Backend

```
cd conectados-backend
npm start 
```

# Ejecución Frontend

```
cd conectados-frontend
npm start 
```