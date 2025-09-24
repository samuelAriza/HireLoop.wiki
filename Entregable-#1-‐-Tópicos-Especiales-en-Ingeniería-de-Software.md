## 1. Logo del Equipo
<img width="600" height="400" alt="Team (1)" src="https://github.com/user-attachments/assets/62b7c49d-4762-44a9-8acb-c3f49eed5e05" />

## 2. Modelo Verbal Definitivo

### Objetivo del Proyecto
HireLoop es una plataforma digital que facilita la conexión entre freelancers y clientes para la prestación de servicios profesionales, gestión de proyectos colaborativos y mentoría especializada.

### Alcance del Sistema
El sistema abarca tres áreas principales:
- **Microservicios:** Servicios individuales ofrecidos por freelancers con precios fijos
- **Proyectos:** Trabajos colaborativos con múltiples freelancers y presupuestos flexibles
- **Mentoría:** Sesiones de aprendizaje personalizado entre mentores y estudiantes

### Actores Principales

#### Usuario Final (Freelancer)
- Crear y gestionar perfil profesional
- Publicar microservicios con categorización
- Aplicar a proyectos de clientes
- Ofrecer sesiones de mentoría
- Gestionar portafolio de trabajos

#### Usuario Final (Cliente)
- Crear perfil empresarial
- Publicar proyectos con especificaciones
- Contratar microservicios
- Solicitar sesiones de mentoría
- Gestionar carrito de compras y pagos

#### Administrador del Sistema
- Supervisar transacciones y pagos
- Moderar contenido de la plataforma
- Generar reportes analíticos
- Gestionar categorías de servicios

### Beneficios de la Solución
1. **Eficiencia Operacional:** Automatización del proceso de contratación de servicios freelance
2. **Transparencia:** Sistema de ratings y portfolios verificables
3. **Flexibilidad:** Múltiples modalidades de contratación (servicios fijos vs proyectos personalizados)
4. **Crecimiento Profesional:** Plataforma de mentoría integrada
5. **Seguridad:** Gestión segura de pagos a través de Stripe

## 3. Diagrama de Clases
![class_diagram](https://github.com/user-attachments/assets/c7ba04b7-acd6-4965-9016-dc2a086c02e6)

El diagrama de clases muestra la estructura del dominio organizadas en los siguientes paquetes:

### Core Domain
- `User`: Hereda de AbstractUser con campos adicionales para profile_image
- `FreelancerProfile`: Perfil extendido para freelancers con bio, rating y skills
- `ClientProfile`: Perfil empresarial con datos de facturación
- `ItemPortfolio`: Elementos del portafolio de freelancers

### Projects Domain
- `Project`: Entidad principal con estados (CREATED, IN_PROGRESS, DELIVERED, etc.)
- `ProjectAssignment`: Asignación de freelancers a proyectos
- `ProjectApplication`: Aplicaciones de freelancers a proyectos

### Microservices Domain
- `Category`: Categorización de servicios
- `MicroService`: Servicios con precio fijo y tiempo de entrega

### Additional Domains
- `MentorshipSession`: Sesiones de mentoría programadas
- `CartItem` y `WishlistItem`: Sistema de carrito con Generic Foreign Keys
- `Payment`: Gestión de transacciones con Stripe

## 4. Diagrama de Arquitectura MVT
![architecture_diagram](https://github.com/user-attachments/assets/5a569c20-22b0-48bd-b4fa-d02bf942164f)

### Descripción de la Arquitectura

#### Capa de Presentación (Templates)
- **Templates Base:** Sistema de herencia con `base.html`
- **Templates por App:** Organizados por funcionalidad (core, projects, microservices, etc.)
- **Static Files:** CSS, JavaScript e imágenes organizados por componente

#### Capa de Aplicación (Views)
- **Class-Based Views:** Implementación de ListView, DetailView, CreateView, UpdateView, DeleteView
- **Mixins:** ProfileRequiredMixin para control de acceso, SearchFilterMixin para filtrado
- **Authentication Views:** Gestión de registro, login y logout

#### Capa de Negocio (Services)
- **Service Layer:** Implementa lógica de negocio compleja (ProjectService, MicroServiceService, etc.)
- **Repository Pattern:** Abstracción de acceso a datos
- **Image Services:** Gestión especializada de uploads y almacenamiento

#### Capa de Modelo (Models)
- **Domain Models:** Representación del dominio del negocio
- **Relationships:** ForeignKey, ManyToMany y Generic Foreign Keys
- **Model Methods:** Lógica específica del dominio (get_image_path, get_type, etc.)

#### Capa de Infraestructura
- **Django ORM:** Mapeo objeto-relacional
- **SQLite Database:** Persistencia de datos
- **Stripe Integration:** Procesamiento de pagos
- **Local File Storage:** Almacenamiento de imágenes

### Flujo de Peticiones
1. **Cliente** envía petición HTTP al servidor Django
2. **URL Router** dirige la petición a la vista correspondiente
3. **Middleware** procesa autenticación y validaciones
4. **Vista** delega lógica de negocio al **Service Layer**
5. **Service** utiliza **Repositories** para acceso a datos
6. **Repository** interactúa con **Models** a través del **ORM**
7. **Vista** renderiza **Template** con los datos obtenidos
8. **Template Engine** genera respuesta HTML al **Cliente**

### Separación de Responsabilidades
- **Models:** Definición del dominio y reglas de negocio básicas
- **Views:** Control de flujo HTTP y delegación a servicios
- **Templates:** Presentación y renderizado de interfaz de usuario
- **Services:** Lógica de negocio compleja y coordinación entre entidades
- **Repositories:** Abstracción de acceso a datos y consultas complejas

---