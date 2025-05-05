# Estrategia de Pruebas

Esta sección describe la estrategia general utilizada para probar el proyecto.

## Herramientas utilizadas

- Playwright

## Criterios de aceptación

- Todas las pruebas unitarias deben pasar.
- Cobertura mínima del 80%.
- Los errores críticos deben estar resueltos antes del despliegue.

##  ¿Qué se va a probar?

• Registro e inicio de sesión de usuarios.

• Publicación y edición de servicios.

• Búsqueda con filtros.

• Agendamiento y confirmación de citas.

• Reseñas y calificaciones.

• Paneles de usuario (cliente y prestador).

• Comunicación vía WhatsApp.

• Flujo de denuncias.

• Reglas de negocio asociadas a agendamiento y reseñas.

## ¿Qué no se va a probar?
• Integración con pasarelas de pago (no implementadas).

• Aplicación móvil nativa (no forma parte de esta versión).

• Escenarios de tráfico masivo (pruebas de carga avanzadas).

• Recuperación de cuenta por correo (a definir en versiones futuras).

## Clasificación de tipos de pruebas
• Pruebas funcionales: Validación de los casos de uso y reglas del negocio.

• Pruebas no funcionales: Tiempo de respuesta, usabilidad básica, visualización
en móviles.

• Pruebas de integración: Interacción entre módulos (registro, agenda, chat, reseñas).

• Pruebas de aceptación: Validación de que el sistema cumple los objetivos del
cliente.

• Pruebas de frontend: Correcto despliegue, flujo de navegación, diseño responsive.

• Pruebas de backend: Validación de lógica de negocio, respuestas correctas del
servidor.

## Casos de prueba (enunciado + requerimiento)
ID | Caso de Prueba |Requerimiento
---|---|---
CP01 |Probar registro de un nuevo cliente |RF01
CP02| Probar inicio de sesión con credenciales válidas |RF02
CP03 |Crear una nueva publicación de servicio |RF03
CP04| Editar un servicio publicado previamente |RF04
CP05| Buscar servicios usando filtros por categoría y zona |RF05
CP06 |Agendar un servicio disponible con un prestador| RF07
CP07| Confirmar o rechazar una reserva como prestador| RF08
CP08 |Iniciar contacto por WhatsApp desde el perfil del prestador| RF09
CP09 |Calificar un servicio luego de una cita realizada| RF10
CP10 |Crear y enviar una denuncia sobre un servicio |RF15
CP11 |Acceder correctamente desde un celular |RNF02
CP12| Intentar dejar una reseña sin haber reservado| RN01, RF10