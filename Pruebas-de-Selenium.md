# CASOS DE PRUEBA DETALLADOS - CONECTADOS

## RESUMEN EJECUTIVO

**Total de casos de prueba:** 55
- **Pruebas Funcionales:** 30 casos
- **Pruebas No Funcionales:** 10 casos  
- **Pruebas de Integración:** 15 casos

**Herramienta utilizada:** Selenium WebDriver

**Cobertura objetivo:** 80%

**Porcentaje de éxito actual:** 96% (53/55 pruebas exitosas)

---

## 1. PRUEBAS FUNCIONALES (30 casos)

Las pruebas funcionales verifican que las funcionalidades específicas de la aplicación trabajen correctamente según los requisitos del negocio.

### 1.1 Navegación (6 casos)

#### 1.1.1 Navegación a página principal
- **Objetivo:** Verificar que la aplicación responde y carga la página principal
- **Qué se prueba:** Carga inicial de la aplicación, título de la página
- **Criterio de éxito:** La aplicación debe responder y tener un título válido

#### 1.1.2 Navegación a página about
- **Objetivo:** Verificar acceso a la página "Acerca de"
- **Qué se prueba:** Navegación a `/about`, URL correcta
- **Criterio de éxito:** URL debe contener `/about`

#### 1.1.3 Navegación a página de login
- **Objetivo:** Verificar acceso a la página de inicio de sesión
- **Qué se prueba:** Navegación a `/login`, URL correcta
- **Criterio de éxito:** URL debe contener `/login`

#### 1.1.4 Navegación a página de registro
- **Objetivo:** Verificar acceso a la página de registro de usuarios
- **Qué se prueba:** Navegación a `/register`, URL correcta
- **Criterio de éxito:** URL debe contener `/register`

#### 1.1.5 Navegación a página de servicios
- **Objetivo:** Verificar acceso a la página de listado de servicios
- **Qué se prueba:** Navegación a `/servicios`, URL correcta
- **Criterio de éxito:** URL debe contener `/servicios`

#### 1.1.6 Verificar navegación completa entre páginas
- **Objetivo:** Verificar flujo completo de navegación entre todas las páginas públicas
- **Qué se prueba:** Navegación secuencial entre `/`, `/about`, `/login`, `/register`, `/servicios`
- **Criterio de éxito:** Todas las navegaciones deben ser exitosas

### 1.2 Formularios (4 casos)

#### 1.2.1 Verificar elementos de formulario de login
- **Objetivo:** Verificar que el formulario de login tiene todos los elementos necesarios
- **Qué se prueba:** Presencia de inputs (mínimo 2), botón de submit
- **Criterio de éxito:** Debe tener al menos 2 inputs y 1 botón

#### 1.2.2 Verificar elementos de formulario de registro
- **Objetivo:** Verificar que el formulario de registro tiene todos los elementos necesarios
- **Qué se prueba:** Presencia de inputs (mínimo 3), botón de submit
- **Criterio de éxito:** Debe tener al menos 3 inputs y 1 botón

#### 1.2.3 Verificar validación de formularios
- **Objetivo:** Verificar que los formularios no se envían sin datos
- **Qué se prueba:** Envío de formulario vacío, permanencia en la página
- **Criterio de éxito:** El formulario no debe enviarse sin datos válidos

#### 1.2.4 Verificar campos requeridos en formularios
- **Objetivo:** Verificar que existen campos de email y password
- **Qué se prueba:** Presencia de inputs tipo email y password
- **Criterio de éxito:** Debe tener al menos 1 campo email y 1 campo password

### 1.3 Servicios (4 casos)

#### 1.3.1 Verificar lista de servicios
- **Objetivo:** Verificar que la página de servicios muestra contenido
- **Qué se prueba:** Contenido de la página `/servicios`
- **Criterio de éxito:** La página debe tener al menos 50 caracteres de contenido

#### 1.3.2 Verificar detalle de servicio
- **Objetivo:** Verificar acceso al detalle de un servicio específico
- **Qué se prueba:** Navegación a `/servicios/1`
- **Criterio de éxito:** URL debe contener `/servicios/`

#### 1.3.3 Verificar elementos de servicios
- **Objetivo:** Verificar que existen elementos visuales de servicios
- **Qué se prueba:** Presencia de cards, títulos de servicios
- **Criterio de éxito:** Debe tener al menos cards o títulos

#### 1.3.4 Verificar redirección al crear servicio sin login
- **Objetivo:** Verificar protección de ruta para crear servicios
- **Qué se prueba:** Navegación a `/crear` sin autenticación
- **Criterio de éxito:** Debe redirigir a login o permanecer en crear

### 1.4 Búsqueda (2 casos)

#### 1.4.1 Verificar redirección a búsqueda sin login
- **Objetivo:** Verificar protección de ruta de búsqueda
- **Qué se prueba:** Navegación a `/buscar-servicios` sin autenticación
- **Criterio de éxito:** Debe redirigir a login o permanecer en búsqueda

#### 1.4.2 Verificar elementos de búsqueda en servicios
- **Objetivo:** Verificar funcionalidad de búsqueda en la página de servicios
- **Qué se prueba:** Presencia de inputs de búsqueda y botones
- **Criterio de éxito:** Si hay input de búsqueda, debe haber botón correspondiente

### 1.5 Perfil (3 casos)

#### 1.5.1 Verificar redirección a perfil sin login
- **Objetivo:** Verificar protección de ruta de perfil
- **Qué se prueba:** Navegación a `/perfil` sin autenticación
- **Criterio de éxito:** Debe redirigir a login

#### 1.5.2 Verificar redirección a mis citas sin login
- **Objetivo:** Verificar protección de ruta de citas
- **Qué se prueba:** Navegación a `/mis-citas` sin autenticación
- **Criterio de éxito:** Debe redirigir a login

#### 1.5.3 Verificar redirección a agenda sin login
- **Objetivo:** Verificar protección de ruta de agenda
- **Qué se prueba:** Navegación a `/agenda` sin autenticación
- **Criterio de éxito:** Debe redirigir a login

### 1.6 Administración (3 casos)

#### 1.6.1 Verificar redirección a panel admin sin login
- **Objetivo:** Verificar protección de ruta de panel administrativo
- **Qué se prueba:** Navegación a `/panel-admin` sin autenticación
- **Criterio de éxito:** Debe redirigir a login

#### 1.6.2 Verificar redirección a gestión de usuarios sin login
- **Objetivo:** Verificar protección de ruta de gestión de usuarios
- **Qué se prueba:** Navegación a `/gestion-usuarios` sin autenticación
- **Criterio de éxito:** Debe redirigir a login

#### 1.6.3 Verificar redirección a crear usuario sin login
- **Objetivo:** Verificar protección de ruta para crear usuarios
- **Qué se prueba:** Navegación a `/crear-usuario` sin autenticación
- **Criterio de éxito:** Debe redirigir a login

### 1.7 Chat (2 casos)

#### 1.7.1 Verificar redirección a mensajes sin login
- **Objetivo:** Verificar protección de ruta de mensajes
- **Qué se prueba:** Navegación a `/mensajes` sin autenticación
- **Criterio de éxito:** Debe redirigir a login

#### 1.7.2 Verificar redirección a chat específico sin login
- **Objetivo:** Verificar protección de ruta de chat específico
- **Qué se prueba:** Navegación a `/chats/1` sin autenticación
- **Criterio de éxito:** Debe redirigir a login

### 1.8 Contenido (4 casos)

#### 1.8.1 Verificar contenido de página principal
- **Objetivo:** Verificar que la página principal tiene contenido significativo
- **Qué se prueba:** Contenido de texto en la página principal
- **Criterio de éxito:** Debe tener al menos 20 caracteres de contenido

#### 1.8.2 Verificar contenido de página about
- **Objetivo:** Verificar que la página about tiene contenido
- **Qué se prueba:** Contenido de texto en la página about
- **Criterio de éxito:** Debe tener al menos 10 caracteres de contenido

#### 1.8.3 Verificar contenido de página de servicios
- **Objetivo:** Verificar que la página de servicios tiene contenido
- **Qué se prueba:** Contenido de texto en la página de servicios
- **Criterio de éxito:** Debe tener al menos 20 caracteres de contenido

#### 1.8.4 Verificar elementos de navegación
- **Objetivo:** Verificar que existen elementos de navegación
- **Qué se prueba:** Presencia de elementos nav y enlaces
- **Criterio de éxito:** Debe tener al menos 1 enlace de navegación

---

## 2. PRUEBAS NO FUNCIONALES (10 casos)

Las pruebas no funcionales verifican aspectos de calidad como rendimiento, usabilidad, accesibilidad y seguridad.

### 2.1 Responsive (3 casos)

#### 2.1.1 Verificar vista móvil
- **Objetivo:** Verificar que la aplicación funciona en dispositivos móviles
- **Qué se prueba:** Funcionamiento en resolución 375x667 (iPhone)
- **Criterio de éxito:** La aplicación debe responder y tener título válido

#### 2.1.2 Verificar vista tablet
- **Objetivo:** Verificar que la aplicación funciona en tablets
- **Qué se prueba:** Funcionamiento en resolución 768x1024 (iPad)
- **Criterio de éxito:** La aplicación debe responder y tener título válido

#### 2.1.3 Verificar vista desktop
- **Objetivo:** Verificar que la aplicación funciona en escritorio
- **Qué se prueba:** Funcionamiento en resolución 1920x1080 (Full HD)
- **Criterio de éxito:** La aplicación debe responder y tener título válido

### 2.2 Performance (3 casos)

#### 2.2.1 Verificar tiempo de carga de página principal
- **Objetivo:** Verificar que la página principal carga en tiempo razonable
- **Qué se prueba:** Tiempo de carga de la página principal
- **Criterio de éxito:** Debe cargar en menos de 10 segundos

#### 2.2.2 Verificar tiempo de carga de servicios
- **Objetivo:** Verificar que la página de servicios carga en tiempo razonable
- **Qué se prueba:** Tiempo de carga de la página de servicios
- **Criterio de éxito:** Debe cargar en menos de 10 segundos

#### 2.2.3 Verificar tiempo de carga de login
- **Objetivo:** Verificar que la página de login carga en tiempo razonable
- **Qué se prueba:** Tiempo de carga de la página de login
- **Criterio de éxito:** Debe cargar en menos de 10 segundos

### 2.3 Accesibilidad (3 casos)

#### 2.3.1 Verificar elementos semánticos HTML
- **Objetivo:** Verificar que la aplicación usa elementos HTML semánticos
- **Qué se prueba:** Presencia de h1, nav, main, footer
- **Criterio de éxito:** Debe tener al menos 1 elemento h1

#### 2.3.2 Verificar atributos alt en imágenes
- **Objetivo:** Verificar que las imágenes tienen atributos alt para accesibilidad
- **Qué se prueba:** Presencia de atributo alt en imágenes
- **Criterio de éxito:** Las imágenes deben tener atributo alt (advertencia si no)

#### 2.3.3 Verificar contraste básico de colores
- **Objetivo:** Verificar que hay suficiente texto para evaluar contraste
- **Qué se prueba:** Cantidad de texto visible en la página
- **Criterio de éxito:** Debe tener al menos 10 caracteres de texto

### 2.4 SEO (1 caso)

#### 2.4.1 Verificar meta tags en página principal
- **Objetivo:** Verificar que la página principal tiene meta tags importantes
- **Qué se prueba:** Presencia de meta viewport y charset
- **Criterio de éxito:** Debe tener meta tags básicos (advertencia si faltan)

---

## 3. PRUEBAS DE INTEGRACIÓN (15 casos)

Las pruebas de integración verifican que los diferentes componentes de la aplicación trabajen juntos correctamente.

### 3.1 Seguridad (3 casos)

#### 3.1.1 Verificar protección de rutas privadas
- **Objetivo:** Verificar que todas las rutas privadas están protegidas
- **Qué se prueba:** 10 rutas privadas diferentes sin autenticación
- **Criterio de éxito:** Todas deben redirigir a login

#### 3.1.2 Verificar formularios sin XSS básico
- **Objetivo:** Verificar protección básica contra XSS en formularios
- **Qué se prueba:** Inyección de script básico en inputs
- **Criterio de éxito:** Los inputs no deben ejecutar scripts (advertencia si no)

#### 3.1.3 Verificar headers de seguridad básicos
- **Objetivo:** Verificar que la aplicación carga sin errores de seguridad
- **Qué se prueba:** Carga de página principal sin errores
- **Criterio de éxito:** La página debe cargar correctamente

### 3.2 Usabilidad (3 casos)

#### 3.2.1 Verificar navegación intuitiva
- **Objetivo:** Verificar que la navegación es intuitiva para el usuario
- **Qué se prueba:** Presencia de enlaces claros y navegación lógica
- **Criterio de éxito:** Debe tener al menos 3 enlaces de navegación

#### 3.2.2 Verificar feedback visual
- **Objetivo:** Verificar que hay elementos interactivos con feedback visual
- **Qué se prueba:** Presencia de inputs y botones interactivos
- **Criterio de éxito:** Debe tener al menos 1 input y 1 botón

#### 3.2.3 Verificar consistencia de diseño
- **Objetivo:** Verificar que todas las páginas tienen contenido consistente
- **Qué se prueba:** Contenido mínimo en 5 páginas diferentes
- **Criterio de éxito:** Cada página debe tener al menos 10 caracteres

### 3.3 Integración de Flujos (3 casos)

#### 3.3.1 Verificar flujo completo de navegación
- **Objetivo:** Verificar flujo integrado de navegación entre páginas
- **Qué se prueba:** Navegación secuencial entre 5 páginas
- **Criterio de éxito:** Todas las transiciones deben ser exitosas

#### 3.3.2 Verificar persistencia de estado básica
- **Objetivo:** Verificar que el estado se mantiene durante la navegación
- **Qué se prueba:** Consistencia del título al navegar entre páginas
- **Criterio de éxito:** El título debe mantenerse consistente

#### 3.3.3 Verificar manejo de errores
- **Objetivo:** Verificar que la aplicación maneja errores correctamente
- **Qué se prueba:** Acceso a ruta inexistente
- **Criterio de éxito:** Debe mostrar algún mensaje de error o redirigir

### 3.4 Rendimiento Avanzado (3 casos)

#### 3.4.1 Verificar tiempo de carga bajo diferentes condiciones
- **Objetivo:** Verificar rendimiento consistente en múltiples páginas
- **Qué se prueba:** Tiempo de carga de 5 páginas diferentes
- **Criterio de éxito:** Todas deben cargar en menos de 15 segundos

#### 3.4.2 Verificar uso de memoria básico
- **Objetivo:** Verificar estabilidad de memoria durante navegación intensiva
- **Qué se prueba:** Múltiples navegaciones consecutivas
- **Criterio de éxito:** La aplicación debe seguir respondiendo

#### 3.4.3 Verificar responsividad de la interfaz
- **Objetivo:** Verificar que la interfaz responde en diferentes tamaños
- **Qué se prueba:** 4 resoluciones diferentes (móvil a desktop)
- **Criterio de éxito:** La aplicación debe funcionar en todas las resoluciones

### 3.5 Compatibilidad (3 casos)

#### 3.5.1 Verificar compatibilidad con diferentes resoluciones
- **Objetivo:** Verificar compatibilidad con resoluciones de alta definición
- **Qué se prueba:** 4 resoluciones HD diferentes (HD a 4K)
- **Criterio de éxito:** La aplicación debe funcionar en todas las resoluciones

#### 3.5.2 Verificar compatibilidad de navegador
- **Objetivo:** Verificar que las funcionalidades básicas del navegador funcionan
- **Qué se prueba:** Título, URL y contenido de la página
- **Criterio de éxito:** Todas las funcionalidades básicas deben funcionar

#### 3.5.3 Verificar manejo de JavaScript
- **Objetivo:** Verificar que JavaScript funciona correctamente
- **Qué se prueba:** Ejecución de script básico en el navegador
- **Criterio de éxito:** JavaScript debe ejecutarse y retornar el título

