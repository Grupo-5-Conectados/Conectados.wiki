# Jenkins

Jenkins es una herramienta de automatización utilizada en este proyecto para orquestar procesos clave del ciclo de vida del software, como la integración continua (CI) y el despliegue automatizado.

## ¿Cuál es el rol de Jenkins en este proyecto?
- En el contexto de este proyecto, Jenkins cumple funciones críticas como:

- Monitoreo de cambios de código: Detecta automáticamente cuando se realizan modificaciones en el repositorio del proyecto.

- Automatización del proceso de construcción: Compila el código base y prepara el entorno necesario para que el proyecto funcione correctamente.

- Control de calidad y validación del código: Permite detectar errores tempranos o inconsistencias en el código antes de que se despliegue en producción.

- Despliegue continuo: Puede integrarse con servidores o contenedores para realizar despliegues automáticos cuando el código pasa las etapas anteriores con éxito.

## Funcionalidades de Jenkins
- Automatización del flujo de trabajo: Reduce la intervención manual y estandariza los pasos de validación y despliegue.

- Detección temprana de errores: Mejora la calidad del software al validar cada cambio de forma automática.

- Mayor confianza en los cambios: Cada nuevo commit puede ser probado y validado en minutos.

- Escalabilidad: Permite agregar nuevos pasos (por ejemplo, pruebas de rendimiento o análisis estático de código) sin reestructurar el flujo actual.

## Configuración

Jenkins está configurado actualmente para ejecutarse de forma local mediante el uso de Ngrok, lo que permite exponer el servicio a través de una URL pública y así facilitar la recepción de peticiones externas, como las provenientes de GitHub.

Para lograr la integración entre Jenkins y el repositorio del proyecto, se configuraron webhooks en GitHub. Estos permiten que Jenkins sea notificado automáticamente cada vez que se realiza un cambio en el repositorio (por ejemplo, un push o una solicitud de pull).

Adicionalmente, se utilizaron credenciales seguras y tokens de autenticación tanto en GitHub como en Jenkins para garantizar una comunicación segura entre ambos sistemas.
