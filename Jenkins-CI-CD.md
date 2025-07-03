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

## Instalar Jenkins

### 🧩 PASO 1: Instalar Java 
Descarga el JDK de Java 17 (o superior) desde Oracle o adoptium.net:
👉 https://adoptium.net/en-GB/temurin/releases/

Instálalo y agrega la variable de entorno JAVA_HOME:

Abre el menú Inicio → busca "Variables de entorno" → edita la variable JAVA_HOME → apunta a:


```
C:\Program Files\Eclipse Adoptium\jdk-17.x.x
```
Agrega %JAVA_HOME%\bin al PATH.

Verifica en una consola (CMD o PowerShell):


```
java -version
```
### 🧩 PASO 2: Descargar el instalador de Jenkins para Windows
Visita la página oficial:
👉 https://www.jenkins.io/download/


Selecciona Windows y descarga el archivo .msi.

### 🧩 PASO 3: Ejecutar el instalador de Jenkins
Haz doble clic en el .msi descargado.

Sigue el asistente:

Jenkins se instalará como un servicio de Windows.

Usualmente se ejecuta en el puerto 8080.

Se instalará en C:\Program Files\Jenkins.

### 🧩 PASO 4: Desbloquear Jenkins
Abre tu navegador y accede a:

```
http://localhost:8080
```
Se te pedirá una clave de desbloqueo.

Abre este archivo con un editor o en consola:

```
C:\Program Files\Jenkins\secrets\initialAdminPassword
```
O ejecuta en PowerShell:

```
Get-Content "C:\Program Files\Jenkins\secrets\initialAdminPassword"
```
Copia la clave y pégala en el navegador.

### 🧩 PASO 5: Configurar Jenkins desde la interfaz web
Selecciona "Instalar plugins sugeridos".

Crea un usuario administrador.

Finaliza la instalación.

### 🛠️ OPCIONAL: Verificar y administrar el servicio de Jenkins
Puedes controlar Jenkins como cualquier servicio de Windows:

Abrir Servicios (Buscar: services.msc)

Buscar "Jenkins"

Puedes iniciar, detener o reiniciar el servicio desde ahí.

### 🛠️ CAMBIO DE PUERTO (opcional)
Si quieres cambiar el puerto (por ejemplo, del 8080 al 9090):

Edita el archivo:

```
C:\Program Files\Jenkins\jenkins.xml
```
Busca el argumento:

```
--httpPort=8080
```
Cámbialo a otro puerto y reinicia el servicio Jenkins.

## Evidencia de Pruebas automatizadas (Builds) 

Para las pruebas automatizadas se debe configurar el Jenkinsfile para ejecutar las pruebas.

![image](https://github.com/user-attachments/assets/dde18c14-70fb-4a51-9bc8-de4f13139d3a)

![image](https://github.com/user-attachments/assets/df92c814-ccb8-4be3-bb00-f6fe2f8ab54c)

![imagen](https://github.com/user-attachments/assets/37ef180c-a372-403c-ace1-1b5275cddb34)

![image](https://github.com/user-attachments/assets/f7e976b4-fed3-47ca-b54b-3ddc945d725a)
