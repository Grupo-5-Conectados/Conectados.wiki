Durante el desarrollo del proyecto “Conectados – Servicios a un Clic”, se trabajó de forma incremental utilizando la metodología Kanban, lo que permitió visualizar el flujo de trabajo, priorizar tareas y facilitar la colaboración continua entre los miembros del equipo.

El trabajo se estructuró en cinco fases principales:

- Fase 1 – Configuración del Entorno:
Se estableció la base tecnológica del proyecto. Esto incluyó la configuración del backend con Node.js y Express, la creación del modelo inicial en MySQL, y la instalación del entorno de React con las dependencias necesarias. También se creó la organización en GitHub y el tablero Kanban en JIRA para la gestión ágil del proyecto.

- Fase 2 – Desarrollo del CRUD:
Se implementaron los endpoints necesarios para listar, crear, editar y eliminar elementos desde el backend, con manejo de errores y validaciones. Paralelamente, el frontend integró estas funcionalidades mediante vistas dinámicas conectadas por Axios, y se incorporó comunicación en tiempo real con Socket.io para reflejar el estado de conexión de los usuarios.

- Fase 3 – Testing Automatizado:
Se desarrollaron pruebas automatizadas con Playwright para asegurar la calidad del sistema, tanto en el backend (validación de endpoints) como en el frontend (formularios, búsquedas y operaciones CRUD), asegurando que los flujos principales funcionaran correctamente.

- Fase 4 – Integración y Despliegue:
Se configuraron los entornos de producción en Railway y Azure. Se migró la base de datos, se desplegaron los servicios frontend y backend, y se validó el funcionamiento integrado de la aplicación, asegurando su disponibilidad en línea.

- Fase 5 – Documentación y Video:
Finalmente, se generó documentación técnica detallada en el archivo README.md, con explicación de tecnologías, evidencias de pruebas y pasos de instalación. También se elaboró una cápsula de video explicativa para mostrar las funcionalidades implementadas.