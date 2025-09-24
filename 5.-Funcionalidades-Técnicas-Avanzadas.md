## 1. Sistema de Generic Foreign Keys para Carrito Unificado

### Descripción Técnica
Implementación de un sistema de carrito que puede contener diferentes tipos de productos (MicroServices y MentorshipSessions) usando Django's ContentTypes framework. Permite agregar cualquier modelo que implemente una interfaz común al carrito sin duplicar lógica.

### Implementación
**Archivo:** `cart/models.py`  
**Línea:** 8-25

```python
class CartItem(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    quantity = models.PositiveIntegerField(default=1)
    
    # Generic Foreign Key para múltiples tipos de productos
    content_type = models.ForeignKey(ContentType, on_delete=models.CASCADE)
    object_id = models.UUIDField()
    content_object = GenericForeignKey('content_type', 'object_id')
    
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

### Funcionalidad Técnica
- Permite carrito polimórfico sin restricción a un tipo específico de producto
- Utiliza ContentType framework para resolución dinámica de tipos
- Implementa patrón Strategy para cálculo de precios por tipo de producto

## 2. Dashboard Analítico con Plotly Dash Integrado

### Descripción Técnica
Dashboard interactivo desarrollado con Plotly Dash integrado nativamente en Django. Proporciona análisis en tiempo real del mercado, categorías de servicios, distribución de precios y métricas de freelancers usando pandas para procesamiento de datos.

### Implementación
**Archivo:** `analytics/dash_apps/dash_apps.py`  
**Línea:** 1-35

```python
import dash
from dash import dcc, html, Input, Output
import plotly.express as px
from django_plotly_dash import DjangoDash

# Repositories and service
micro_repo = MicroServiceRepository()
cart_repo = CartRepository()
analytics_service = MarketAnalyticsService(micro_repo, cart_repo)

# Dash app
app = DjangoDash("MarketDashboard")

app.layout = html.Div([
    html.H2("Market Analytics Dashboard", style={'textAlign': 'center'}),
    dcc.Tabs(id="tabs", value="categories", children=[
        dcc.Tab(label="Categories", value="categories"),
        dcc.Tab(label="Prices", value="prices"),
        dcc.Tab(label="Freelancers", value="freelancers"),
    ])
])
```

### Funcionalidad Técnica
- Integración nativa de Plotly Dash con Django usando django-plotly-dash
- Procesamiento de datos con pandas para métricas avanzadas
- Dashboards interactivos con callbacks reactivos
- Análisis de mercado en tiempo real con datos de la base de datos

## 3. Patrón Repository con Service Layer

### Descripción Técnica
Implementación del patrón Repository combinado con Service Layer para separar completamente la lógica de acceso a datos de la lógica de negocio. Utiliza inyección de dependencias y permite testing unitario efectivo.

### Implementación
**Archivo:** `projects/services/project_service.py`  
**Línea:** 11-25

```python
class ProjectService:
    def __init__(
        self,
        project_repo: ProjectRepository,
        assignment_repo: ProjectAssignmentRepository,
        application_repo: ProjectApplicationRepository,
    ):
        self.project_repo = project_repo
        self.assignment_repo = assignment_repo
        self.application_repo = application_repo

    @transaction.atomic
    def apply_to_project(self, project_id, freelancer_id, cover_letter, proposed_payment):
        # Validación de negocio
        existing_application = self.application_repo.get_by_project_and_freelancer(
            project_id, freelancer_id
        )
        if existing_application:
            raise ValidationError("Ya tienes una aplicación para este proyecto")
```

### Funcionalidad Técnica
- Separación completa entre acceso a datos y lógica de negocio
- Inyección de dependencias para testing y flexibilidad
- Transacciones atómicas para operaciones complejas
- Validaciones de dominio centralizadas en la capa de servicio

## 4. Sistema de Gestión de Imágenes con Servicios Especializados

### Descripción Técnica
Implementación de servicios especializados para manejo de upload, almacenamiento y serving de imágenes con organización por tipo de entidad. Incluye generación automática de rutas, validación de formatos y cleanup automático.

### Implementación
**Archivo:** `microservices/services/image_service.py`  
**Línea:** 15-35

```python
class MicroserviceImageService:
    def __init__(self):
        self.base_path = "microservices"
        self.allowed_extensions = ['.jpg', '.jpeg', '.png', '.gif']
        self.max_file_size = 5 * 1024 * 1024  # 5MB
    
    def upload_microservice_image(self, microservice_id: str, image_file) -> str:
        # Validar archivo
        if not self._is_valid_image(image_file):
            raise ValidationError("Formato de imagen no válido")
        
        # Generar ruta única
        filename = f"{microservice_id}_{uuid.uuid4().hex[:8]}.{image_file.name.split('.')[-1]}"
        relative_path = f"{self.base_path}/{filename}"
        
        # Guardar archivo
        full_path = settings.MEDIA_ROOT / relative_path
        full_path.parent.mkdir(parents=True, exist_ok=True)
        
        with open(full_path, 'wb+') as destination:
            for chunk in image_file.chunks():
                destination.write(chunk)
        
        return relative_path
```

### Funcionalidad Técnica
- Servicios especializados por tipo de entidad (Project, MicroService, MentorshipSession)
- Validación automática de formatos y tamaños de archivo
- Generación de rutas únicas con UUIDs para evitar colisiones
- Cleanup automático al eliminar entidades
- Abstracción completa del sistema de archivos en la capa de servicio

---
*Funcionalidades implementadas en el proyecto HireLoop que van más allá del CRUD básico*