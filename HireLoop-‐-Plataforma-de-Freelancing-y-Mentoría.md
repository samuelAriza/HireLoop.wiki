# HireLoop - Wiki Oficial del Proyecto

## Descripción General
HireLoop es una plataforma integral de freelancing que conecta clientes y freelancers a través de microservicios, proyectos colaborativos y sesiones de mentoría. El sistema implementa la arquitectura Model-View-Template (MVT) de Django con una separación clara de responsabilidades mediante patrones Repository y Service.

## Arquitectura del Sistema
- **Framework:** Django 5.2.6
- **Base de Datos:** SQLite3
- **Arquitectura:** MVT (Model-View-Template)
- **Patrones:** Repository Pattern, Service Layer, Factory Pattern

## Apps Principales
- `core` - Gestión de usuarios y perfiles
- `projects` - Administración de proyectos colaborativos
- `microservices` - Servicios freelance individuales
- `mentorship_session` - Sesiones de mentoría
- `cart` - Carrito de compras y wishlist
- `payments` - Procesamiento de pagos
- `analytics` - Dashboard analítico con Plotly Dash

## Documentación Técnica

### [📋 Entregable Académico](wiki/entregable.md)
Contiene el modelo verbal definitivo, diagramas UML y especificaciones técnicas del proyecto.

### [🎨 Guía de Estilo](wiki/guia_estilo.md)
Convenciones de codificación, estructura de archivos y estándares de desarrollo seguidos en el proyecto.

### [📐 Reglas de Programación](wiki/reglas_programacion.md)
Reglas específicas organizadas por componente: modelos, vistas, controladores, templates y rutas.

### [⚡ Funcionalidades Técnicas](wiki/funcionalidades_interesantes.md)
Descripción detallada de las funcionalidades avanzadas implementadas más allá del CRUD básico.

### [📸 Capturas del Sistema](wiki/pantallazos.md)
Interfaz de usuario y secciones principales del sistema HireLoop.

## Tecnologías Utilizadas
- **Backend:** Django, Django REST Framework
- **Frontend:** Bootstrap 5, Font Awesome, JavaScript
- **Analytics:** Plotly Dash, Pandas
- **Testing:** Factory Boy, Faker
- **Storage:** Local file system para imágenes
- **Payments:** Stripe API integration

## Estructura del Proyecto
```
hireloop_project/
├── analytics/          # Dashboard analítico
├── cart/              # Sistema de carrito y wishlist
├── core/              # Usuarios y autenticación
├── docs/              # Documentación del proyecto
├── mentorship_session/ # Sesiones de mentoría
├── microservices/     # Servicios freelance
├── payments/          # Procesamiento de pagos
├── projects/          # Gestión de proyectos
├── static/            # Archivos estáticos
├── templates/         # Templates base
└── hireloop/          # Configuración Django
```

---
*Documentación generada para el curso de Tópicos Especiales en Ingeniería de Software*