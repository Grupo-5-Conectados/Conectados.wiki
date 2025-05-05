# Requerimientos Funcionales
## RF01 – Registro de Usuario
El sistema debe permitir a una persona registrarse como cliente o como prestador de
servicios, ingresando nombre, correo electrónico y contraseña.
## RF02 – Inicio de Sesión
El sistema debe permitir a los usuarios registrados iniciar sesión con su correo y contraseña.
## RF03 – Publicación de Servicios
El sistema debe permitir que los prestadores publiquen servicios indicando: nombre, descripción, categoría, zona de atención, horario disponible, precio e imágenes opcionales.
## RF04 – Edición y Eliminación de Servicios
Los prestadores deben poder editar o eliminar sus servicios publicados desde su panel
personal.
## RF05 – Búsqueda y Filtros de Servicios
El sistema debe permitir a los clientes buscar servicios mediante filtros como tipo de
servicio, ubicación, disponibilidad horaria y rango de precios.
## RF06 – Visualización de Perfiles de Prestadores
Los clientes deben poder ver los perfiles públicos de los prestadores, incluyendo sus servicios, reseñas y disponibilidad.
## RF07 – Agendamiento de Servicios
El sistema debe permitir a los clientes agendar un servicio en una fecha y hora disponible
definida por el prestador.
## RF08 – Confirmación o Rechazo de Reservas
El sistema debe notificar al prestador sobre nuevas reservas y permitirle aceptarlas o
rechazarlas.

## RF09 – Sistema de Mensajería Interna / Contacto
El sistema debe permitir que los clientes se comuniquen con los prestadores mediante chat
interno o enlace a WhatsApp.
## RF10 – Calificación y Reseñas
El sistema debe permitir que los clientes califiquen y comenten sobre un servicio recibido,
solo después de que haya sido completado.
## RF11 – Notificaciones Automáticas
El sistema debe enviar notificaciones (correo o push) sobre: reservas nuevas, confirmaciones, recordatorios de citas y nuevas reseñas.
## RF12 – Gestión de Agenda del Prestador
El sistema debe permitir a los prestadores gestionar su disponibilidad a través de un
calendario editable.
## RF13 – Visualización de Historial de Reservas
Clientes y prestadores deben poder ver su historial de servicios realizados y reservados.
## RF14 – Panel de Administración del Sistema
El administrador debe poder gestionar categorías, revisar denuncias, moderar publicaciones y bloquear usuarios si es necesario.
## RF15 – Denuncias de Usuarios o Servicios
El sistema debe permitir que cualquier usuario denuncie un perfil o servicio, completando
un formulario con motivo.
## RF16 – Integración con pasarela de pagos
El sistema debe permitir, en futuras versiones, integrar una pasarela de pago que facilite
transacciones entre clientes y prestadores directamente desde la plataforma, asegurando
trazabilidad y seguridad en los pagos.
# Requerimientos No Funcionales
## RNF01 – Usabilidad y accesibilidad
La plataforma debe ser fácil de usar para personas sin experiencia tecnológica, utilizando
una interfaz clara y accesible, con soporte para lectores de pantalla y navegación móvil.

## RNF02 – Diseño Responsive
El sistema debe estar optimizado para funcionar correctamente en distintos dispositivos
(computadores, tablets, celulares), adaptando automáticamente el diseño de interfaz.
## RNF03 – Rendimiento
El sistema debe cargar el contenido principal en menos de 3 segundos en una conexión
promedio (10 Mbps) para usuarios dentro del país objetivo.
## RNF04 – Disponibilidad del Sistema
La plataforma debe estar disponible al menos el 99
## RNF05 – Seguridad de Datos Personales
Toda la información transmitida entre el cliente y el servidor debe ser cifrada mediante
HTTPS. Las contraseñas deben almacenarse con hashing seguro (por ejemplo, bcrypt).
## RNF06 – Escalabilidad
La arquitectura del sistema debe permitir el escalado horizontal para soportar un crecimiento progresivo de usuarios sin pérdida significativa de rendimiento.
## RNF07 – Privacidad
Los datos de contacto de los usuarios solo se deben mostrar cuando ambas partes hayan
aceptado una reserva, salvo que el contacto sea externo (WhatsApp).
## RNF08 – Tolerancia a Errores
El sistema debe ser capaz de informar claramente al usuario cuando ocurre un error, sin
revelar detalles técnicos que puedan comprometer la seguridad.
## RNF09 – Mantenibilidad
El sistema debe estar documentado para facilitar su mantenimiento futuro, permitiendo
modificaciones en módulos independientes sin afectar todo el sistema.
## RNF10 – Compatibilidad con Navegadores
La plataforma debe funcionar correctamente en las últimas dos versiones de los navegadores más populares (Chrome, Firefox, Edge y Safari).

# Priorización de Requerimientos

ID |Requerimiento |Prioridad
---|---|---
RF01| Registro de usuario |Must
RF02 |Inicio de sesión| Must
RF03 |Publicación de servicios| Must
RF04 |Edición/eliminación de servicios| Must
RF05 |Búsqueda y filtros| Must
RF07 |Agendamiento de servicios |Must
RF09 |Sistema de mensajería / contacto directo| Should
RF10 |Calificación y reseñas |Must
RF08 |Confirmación o rechazo de reservas| Must
RF11| Notificaciones automáticas| Should
RF12 |Gestión de agenda del prestador |Must
RF14 |Panel de administración| Should
RF15| Denuncias de usuarios o servicios |Could
RNF01 |Usabilidad y accesibilidad| Must
RNF02 |Diseño responsive |Must
RNF04| Disponibilidad 99% |Must
RNF05 |Seguridad (HTTPS y hash de contraseñas)| Must
RNF06 |Escalabilidad de la arquitectura |Should
RNF07| Privacidad de datos| Must
RF13| Historial de reservas |Could
RF06 |Visualización de perfiles| Must
RNF03 |Rendimiento (carga rápida)| Should
RF16| Integración con pasarela de pagos |Won’t