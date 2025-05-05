# 1 Requerimiento de Negocio
## 1.1 Contexto General
En la actualidad, las personas que necesitan contratar servicios a domicilio (como gas-
fitería, peluquería, electricidad, limpieza, entre otros) enfrentan dificultades significativas
para encontrar profesionales confiables, disponibles y cercanos. La búsqueda se realiza
generalmente por medios informales como recomendaciones personales, grupos de WhatsApp, redes sociales o publicaciones en plataformas sin control de calidad, lo que conlleva
a una experiencia fragmentada, poco segura y con alto grado de incertidumbre.

Por otro lado, muchos trabajadores independientes o prestadores de servicios no cuentan
con una vitrina digital donde puedan mostrar su trabajo, administrar sus horarios, obtener
visibilidad o reunir reseñas confiables que respalden su reputación.
1.2 Objetivo del Negocio
La iniciativa "Conectados – Servicios a un Clic" busca establecer una plataforma digital
que funcione como punto de encuentro entre la oferta y la demanda de servicios a domicilio,
permitiendo que los usuarios encuentren de forma rápida, confiable y segura a profesionales
en distintas áreas, y que los prestadores puedan promocionar sus servicios, gestionar su
agenda y potenciar su reputación digital a través de reseñas verificadas.

El objetivo principal es mejorar la experiencia de búsqueda, contratación y evaluación de
servicios, resolviendo una necesidad real tanto de clientes como de trabajadores indepen-
dientes.

## 2 Casos de uso
### UC01 – Registrarse en la Plataforma
Actor principal: Usuario o Prestador de Servicios

Objetivo: Permitir que una persona cree una cuenta como cliente o prestador.

Flujo básico:

1. El usuario accede a la opción “Registrarse”.

2. Selecciona si se registra como Cliente o Prestador.

3. Ingresa su correo electrónico, nombre completo y contraseña.

4. Acepta los términos y condiciones.

5. El sistema valida los datos y crea la cuenta.

Excepciones:

• El correo ya está en uso → se muestra mensaje de error.

• Faltan datos obligatorios → no se permite continuar.

### UC02 – Publicar un Servicio
Actor principal: Prestador de Servicios

Objetivo: Permitir a un prestador subir la información de un servicio que ofrece.

Flujo básico:

1. El prestador inicia sesión y accede a su panel.

2. Selecciona “Agregar nuevo servicio”.

3. Completa nombre del servicio, precio estimado, categoría, zona de atención, y ho
rario disponible.

4. Adjunta imágenes opcionales del trabajo.

5. Guarda la publicación, que queda disponible al público.

Excepciones:

• No se permiten precios negativos ni campos vacíos.

• Imágenes con formato inválido se rechazan.

### UC03 – Buscar Servicios

Actor principal: Cliente

Objetivo: Permitir al cliente encontrar servicios por categoría, zona o disponibilidad.

Flujo básico:

1. El cliente accede a la plataforma.

2. Escribe un término en el buscador o filtra por tipo de servicio, ubicación o rango de
horario.

3. El sistema muestra los resultados ordenados.

4. El cliente selecciona uno para ver detalles.

Excepciones:

• Si no hay coincidencias, se muestra un mensaje indicando que no se encontraron
servicios.

### UC04 – Agendar una Cita

Actor principal: Cliente

Objetivo: Agendar un servicio en un horario disponible del prestador.

Flujo básico:

1. El cliente visualiza el perfil del servicio.

2. Revisa disponibilidad en el calendario del prestador.

3. Selecciona una fecha y hora.

4. Confirma la reserva.

5. El prestador recibe una notificación con la cita.

Excepciones:

• Si el horario ya fue tomado, se muestra mensaje y se impide agendar.

### UC05 – Enviar Mensaje al Prestador

Actor principal: Cliente

Objetivo: Comunicarse directamente con el prestador para coordinar detalles.

Flujo básico:

1. Desde el perfil del prestador, el cliente hace clic en “Contactar”.

2. Se abre chat interno o enlace a WhatsApp.

3. El cliente escribe su consulta y la envía.

4. El prestador responde cuando esté disponible.

Excepciones:

• Si el prestador no tiene chat habilitado, se muestra su número de contacto externo.

### UC06 – Calificar y Dejar Reseña

Actor principal: Cliente

Objetivo: Evaluar un servicio recibido.

Flujo básico:

1. Tras completar un servicio agendado, el cliente recibe una notificación.

2. Accede al historial y selecciona “Evaluar servicio”.

3. Ingresa una puntuación del 1 al 5 y un comentario opcional.

4. Envía la evaluación.

5. El prestador la visualiza en su perfil.

Excepciones:

• El sistema impide calificar si el servicio aún no ha sido realizado.

### UC07 – Gestionar Agenda Personal

Actor principal: Prestador

Objetivo: Administrar su disponibilidad horaria.

Flujo básico:

1. El prestador accede a su panel de control.

2. Entra al módulo “Mi Agenda”.

3. Agrega, edita o elimina bloques horarios disponibles.

4. Los cambios se reflejan en su perfil público.

Excepciones:

• No puede eliminar disponibilidad si hay una cita confirmada en ese horario.

### UC08 – Ver y Confirmar Reservas

Actor principal: Prestador

Objetivo: Ver citas solicitadas y gestionarlas.

Flujo básico:

1. El prestador accede a “Mis Reservas”.

2. Visualiza nuevas solicitudes pendientes de confirmar.

3. Acepta o rechaza cada una.

4. El cliente es notificado de la respuesta.

Excepciones:

• Si el prestador no responde dentro de 24 horas, la cita se cancela automáticamente.

### UC09 – Denunciar un Servicio o Usuario

Actor principal: Cliente o Prestador

Objetivo: Reportar comportamientos indebidos o publicaciones inapropiadas.

Flujo básico:

1. Desde un perfil o publicación, el usuario hace clic en “Denunciar”.

2. Completa un formulario indicando el motivo.

3. El sistema registra la denuncia y alerta al administrador.

Excepciones:

• Si la denuncia no tiene fundamento, el administrador puede descartarla.

### UC10 – Acceder al Panel de Administración

Actor principal: Administrador del sistema

Objetivo: Supervisar el contenido y moderar el uso de la plataforma.

Flujo básico:

1. El admin inicia sesión con privilegios especiales.

2. Accede al panel con estadísticas, publicaciones, denuncias y usuarios.

3. Revisa denuncias y toma acciones (eliminar, suspender, etc.).

4. Puede modificar categorías y revisar datos generales.

Excepciones:

• Si el admin intenta editar fuera de su rol, el sistema lo restringe.