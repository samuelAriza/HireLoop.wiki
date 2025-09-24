## Sección de Autenticación y Registro

### Página de Registro de Usuario
![Registro de Usuario](../img/register.png)

**Descripción:** Interfaz de registro con formulario dual que permite crear cuentas tanto para freelancers como para clientes. Incluye validación en tiempo real y diseño responsive con Bootstrap.

**Características técnicas:**
- Formulario con validación de campos obligatorios
- Sistema de registro unificado para múltiples tipos de usuario
- Integración con el sistema de autenticación de Django
- Diseño responsive con Bootstrap 5

---

## Sección de Usuario Final - Freelancer

### Dashboard de Microservicios del Freelancer
![Dashboard Freelancer](../img/freelancer_dashboard.png)

**Descripción:** Panel principal donde los freelancers gestionan sus microservicios publicados. Permite crear, editar, eliminar y visualizar el estado de sus servicios ofrecidos.

**Características técnicas:**
- Listado paginado de microservicios con filtros
- Operaciones CRUD completas para gestión de servicios
- Sistema de carga de imágenes integrado
- Estados de publicación (activo/inactivo)
- Métricas básicas de rendimiento

### Creación de Microservicio
![Crear Microservicio](../img/create_microservice.png)

**Descripción:** Formulario avanzado para la creación de nuevos microservicios con validaciones de negocio, categorización y gestión de imágenes.

**Características técnicas:**
- Formulario con validaciones del lado cliente y servidor
- Sistema de categorización de servicios
- Upload de imágenes con preview
- Campos calculados (precio, tiempo de entrega)
- Integración con el service layer para lógica de negocio

---

## Sección de Administración y Analytics

### Dashboard Analítico
![Dashboard Analytics](../img/analytics_dashboard.png)

**Descripción:** Dashboard interactivo desarrollado con Plotly Dash que proporciona métricas de mercado, análisis de categorías de servicios y estadísticas de usuarios en tiempo real.

**Características técnicas:**
- Gráficos interactivos con Plotly.js
- Integración nativa con Django usando django-plotly-dash
- Procesamiento de datos con pandas
- Métricas calculadas en tiempo real desde la base de datos
- Interface responsive con tabs organizadas por tipo de análisis
- Callbacks reactivos para interactividad

**Métricas incluidas:**
- Distribución de servicios por categoría
- Análisis de precios de mercado
- Rankings de freelancers por actividad
- Estadísticas de carrito y wishlist
- Tendencias temporales de creación de contenido

---

## Funcionalidades Transversales Mostradas

### Sistema de Navegación
- Navbar responsive con menús contextuales según el tipo de usuario
- Breadcrumbs para navegación jerárquica
- Sistema de notificaciones y mensajes

### Gestión de Perfiles
- Perfiles duales (freelancer/cliente) con datos específicos
- Sistema de portfolios para freelancers
- Gestión de imágenes de perfil

### Sistema de Carrito y Pagos
- Carrito unificado para diferentes tipos de productos
- Integración con Stripe para procesamiento de pagos
- Sistema de wishlist para favoritos

---
*Capturas representativas del sistema HireLoop mostrando las principales funcionalidades implementadas*