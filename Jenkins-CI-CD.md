# Jenkins

En este proyecto, se ha integrado Jenkins como servidor de automatización para gestionar la integración continua (CI). Jenkins está conectado directamente al repositorio del proyecto en GitHub mediante un webhook, lo que le permite recibir notificaciones automáticas cada vez que se realiza un cambio en el repositorio.

Gracias a esta configuración, Jenkins puede:

- Detectar automáticamente cambios en las ramas del repositorio (por ejemplo, main o develop).

- Ejecutar tareas automatizadas definidas en un Pipeline, como la compilación, ejecución de pruebas o despliegue.

- Garantizar que cada cambio en el código pase por un proceso controlado de validación antes de ser integrado.

Esta integración asegura un flujo de desarrollo más confiable y ágil, reduciendo errores y mejorando la calidad del software entregado.