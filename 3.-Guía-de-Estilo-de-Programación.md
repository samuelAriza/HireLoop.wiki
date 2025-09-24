## Convenciones Generales

### Estilo de Código Python (PEP 8)
- **Indentación:** 4 espacios por nivel
- **Longitud de línea:** Máximo 88 caracteres (Black formatter)
- **Imports:** Organizados en tres grupos (stdlib, third-party, local)
- **Comillas:** Dobles para strings, simples para template literals

### Nomenclatura

#### Clases
```python
# ✅ Correcto - PascalCase
class MicroService(models.Model):
class ProjectService:
class FreelancerProfileFactory:
```

#### Métodos y Variables
```python
# ✅ Correcto - snake_case
def get_image_path(self):
def create_microservice(self, freelancer, data):
freelancer_profile = get_object_or_404(FreelancerProfile, pk=pk)
```

#### Constantes
```python
# ✅ Correcto - UPPER_SNAKE_CASE
PROJECT_STATES = [
    ('CREATED', 'Created'),
    ('IN_PROGRESS', 'In Progress'),
    ('COMPLETED', 'Completed'),
]
```

## Estructura de Archivos Django

### Organización por App
```
app_name/
├── __init__.py
├── admin.py
├── apps.py
├── models.py
├── urls.py
├── factory_boy/          # Factories para testing
├── forms/               # Formularios organizados
├── migrations/          # Migraciones de BD
├── repositories/        # Patrón Repository
├── services/           # Lógica de negocio
├── templates/app_name/ # Templates específicos
└── views/              # Vistas organizadas
```

### Imports en Archivos Python
```python
# 1. Standard library
from typing import List
import uuid

# 2. Third-party packages
from django.db import models
from django.contrib.auth.models import AbstractUser

# 3. Local application
from ..models import Project
from .project_repository import ProjectRepository
```

## Convenciones Django Específicas

### Modelos
```python
class MicroService(models.Model):
    """Modelo para servicios individuales de freelancers."""
    
    # Campos ordenados por importancia
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    title = models.CharField(max_length=255)
    description = models.TextField()
    
    # Foreign Keys
    freelancer = models.ForeignKey(FreelancerProfile, on_delete=models.CASCADE)
    category = models.ForeignKey(Category, on_delete=models.SET_NULL, null=True)
    
    # Timestamps al final
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        ordering = ["-created_at"]
    
    def __str__(self):
        return f"{self.title} - {self.freelancer.user.email}"
```

### Vistas Class-Based
```python
class MicroServiceCreateView(ProfileRequiredMixin, CreateView):
    """Vista para crear nuevos microservicios."""
    
    # Configuración básica
    required_profile = "freelancer"
    model = MicroService
    form_class = MicroServiceForm
    template_name = "microservices/create_microservice.html"
    
    # Servicios inyectados
    service = MicroServiceService()
    image_service = MicroserviceImageService()
    
    def form_valid(self, form):
        """Procesa formulario válido con lógica de negocio."""
        # Delegación al service layer
        self.object = self.service.create_microservice(
            freelancer=self.request.user.freelancer_profile,
            data=form.cleaned_data
        )
        return redirect(self.get_success_url())
```

### Templates
```html
{% extends "base.html" %}
{% load static %}

{% block title %}{{ microservice.title }} - HireLoop{% endblock %}

{% block content %}
<div class="container mt-4">
    <!-- Contenido estructurado con Bootstrap -->
</div>
{% endblock %}
```

## Comentarios y Documentación

### Docstrings
```python
class ProjectService:
    """Servicio para gestión de proyectos y asignaciones.
    
    Implementa lógica de negocio para creación, asignación
    y revisión de aplicaciones a proyectos.
    """
    
    def apply_to_project(self, project_id: str, freelancer_id: str, 
                        cover_letter: str, proposed_payment: float) -> bool:
        """Aplica un freelancer a un proyecto específico.
        
        Args:
            project_id: UUID del proyecto
            freelancer_id: UUID del freelancer
            cover_letter: Carta de presentación
            proposed_payment: Pago propuesto
            
        Returns:
            bool: True si la aplicación fue exitosa
            
        Raises:
            ValidationError: Si los datos son inválidos
        """
```

### Comentarios Inline
```python
# Validar que el freelancer no tenga aplicación duplicada
existing_application = self.application_repo.get_by_project_and_freelancer(
    project_id, freelancer_id
)
if existing_application:
    raise ValidationError("Ya tienes una aplicación para este proyecto")

# Crear aplicación con estado PENDING por defecto
application = self.application_repo.create({
    'project_id': project_id,
    'freelancer_id': freelancer_id,
    'cover_letter': cover_letter,
    'proposed_payment': proposed_payment,
    'status': 'PENDING'
})
```

## Configuración de Herramientas

### Black Formatter
```toml
# pyproject.toml
[tool.black]
line-length = 88
target-version = ['py311']
include = '\.pyi?$'
extend-exclude = '''
/(
  migrations
)/
'''
```

### Flake8 Linting
```ini
# setup.cfg
[flake8]
max-line-length = 88
extend-ignore = E203, W503
exclude = 
    migrations,
    __pycache__,
    venv
```

## Patrones de Arquitectura

### Repository Pattern
```python
class ProjectRepository(BaseRepository):
    """Repositorio para acceso a datos de proyectos."""
    
    model = Project
    
    def get_by_client(self, client_id: str) -> List[Project]:
        """Obtiene proyectos de un cliente específico."""
        return self.model.objects.filter(client_id=client_id)
```

### Service Layer
```python
class ProjectService:
    """Capa de servicio para lógica de negocio de proyectos."""
    
    def __init__(self, project_repo: ProjectRepository):
        self.project_repo = project_repo
    
    @transaction.atomic
    def create_project(self, client_id: str, **kwargs) -> Project:
        """Crea proyecto con validaciones de negocio."""
        # Lógica de validación y creación
        return self.project_repo.create(kwargs)
```

---
*Guía basada en PEP 8, Django Best Practices y estándares del proyecto HireLoop*