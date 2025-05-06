El proyecto “Conectados” utilizó una serie de tecnologías modernas tanto para el desarrollo como para el aseguramiento de calidad del sistema. A continuación, se detalla cada una y su relación con las pruebas:

- React:
Utilizado en el desarrollo del frontend, permitió crear componentes reutilizables y dinámicos. Su estructura basada en componentes facilitó el testeo de funcionalidades individuales, especialmente en interacción con formularios y eventos del usuario.

- Node.js + Express:
Esta combinación fue utilizada para construir el backend de la aplicación. La estructura modular de Express facilitó la implementación de pruebas sobre los distintos endpoints de la API, permitiendo comprobar el comportamiento de las rutas en diferentes escenarios.

- MySQL:
Sistema de gestión de bases de datos relacional usado para almacenar la información de los usuarios, servicios y estados. Las pruebas se enfocaron en la consistencia de los datos, integridad referencial y validación de las operaciones CRUD a nivel de base de datos.

- Socket.io:
Permitió la implementación de funcionalidades en tiempo real, como el estado “conectado/desconectado” de los usuarios. Las pruebas asociadas verificaron la correcta emisión y recepción de eventos, así como el comportamiento del sistema frente a cambios de estado dinámicos.

- Axios:
Biblioteca utilizada para realizar peticiones HTTP desde el frontend al backend. Su uso fue clave para probar la comunicación entre capas, verificando que los datos se enviaran y recibieran correctamente y que las respuestas fueran tratadas adecuadamente en la interfaz.

- Playwright:
Herramienta principal para pruebas automatizadas end-to-end. Se utilizó para testear funcionalidades del frontend (como la creación, edición y búsqueda de servicios) y, en algunos casos, para validar respuestas del backend. Su capacidad de simular interacciones reales del usuario fue fundamental para garantizar una experiencia robusta.

- GitHub + GitFlow:
Permitió el control de versiones y una colaboración estructurada. Se utilizaron ramas para cada funcionalidad, lo que facilitó la integración continua y la revisión de código antes del despliegue, contribuyendo a la calidad del software desde la etapa de desarrollo.

- JIRA + Kanban:
Herramientas utilizadas para la gestión de tareas. El uso de tableros Kanban permitió visualizar claramente el progreso, facilitar la priorización de tareas críticas y coordinar pruebas al finalizar cada actividad.

- Azure:
Plataforma utilizada para el despliegue de la aplicación. Fuer esencial para realizar pruebas en entorno de producción, asegurando que el sistema se comportara de forma estable y accesible desde distintos dispositivos.