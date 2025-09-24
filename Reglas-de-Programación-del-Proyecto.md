## Reglas para Modelos (Models)

### R1 - Método __str__ Obligatorio
Todo modelo debe implementar el método `__str__` para representación legible.
```python
def __str__(self):
    return f"{self.title} - {self.freelancer.user.email}"
```

### R2 - UUIDs como Primary Keys
Todos los modelos deben usar UUIDs como clave primaria para seguridad.
```python
id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
```

### R3 - Timestamps Automáticos
Incluir campos de auditoría en todos los modelos de dominio.
```python
created_at = models.DateTimeField(auto_now_add=True)
updated_at = models.DateTimeField(auto_now=True)
```

### R4 - Meta Class Ordering
Definir ordenamiento por defecto en la clase Meta.
```python
class Meta:
    ordering = ["-created_at"]
```

### R5 - Métodos de Dominio
Implementar métodos específicos del dominio en los modelos.
```python
def get_image_path(self) -> str:
    image_service = MicroserviceImageService()
    return image_service.get_image_url(self.image_path)
```

## Reglas para Vistas (Views)

### V1 - Herencia de Base Template
Todas las vistas deben renderizar templates que hereden de `base.html`.
```html
{% extends "base.html" %}
```

### V2 - Class-Based Views Preferidas
Utilizar CBVs sobre Function-Based Views para consistencia.
```python
class MicroServiceListView(ListView):
    model = MicroService
    template_name = "microservices/microservices_list.html"
```

### V3 - Mixins para Funcionalidad Común
Usar mixins para funcionalidad transversal como autenticación.
```python
class MicroServiceCreateView(ProfileRequiredMixin, CreateView):
    required_profile = "freelancer"
```

### V4 - Delegación al Service Layer
Las vistas deben delegar lógica de negocio a los servicios.
```python
def form_valid(self, form):
    self.object = self.service.create_microservice(
        freelancer=self.request.user.freelancer_profile,
        data=form.cleaned_data
    )
```

### V5 - Context Data Descriptivo
Proporcionar contexto claro y descriptivo a los templates.
```python
def get_context_data(self, **kwargs):
    context = super().get_context_data(**kwargs)
    context["is_edit"] = True
    return context
```

## Reglas para URLs (Routing)

### U1 - Namespacing Obligatorio
Todas las apps deben definir namespace en urls.py.
```python
app_name = "microservices"
```

### U2 - Nombres Descriptivos
Los nombres de URLs deben ser descriptivos y consistentes.
```python
path("create/", MicroServiceCreateView.as_view(), name="microservices_create"),
```

### U3 - UUIDs en URLs Dinámicas
Usar UUIDs para identificadores en URLs.
```python
path("update/<uuid:pk>/", MicroServiceUpdateView.as_view(), name="microservices_update"),
```

### U4 - Agrupación Lógica
Agrupar URLs por funcionalidad relacionada.
```python
# CRUD operations grouped together
path("", MicroServiceListView.as_view(), name="microservices_list"),
path("create/", MicroServiceCreateView.as_view(), name="microservices_create"),
path("update/<uuid:pk>/", MicroServiceUpdateView.as_view(), name="microservices_update"),
```

## Reglas para Formularios (Forms)

### F1 - Bootstrap Styling Mixin
Todos los formularios deben usar BootstrapStylingMixin.
```python
class MicroServiceForm(BootstrapStylingMixin, forms.ModelForm):
```

### F2 - Validación Personalizada
Implementar validaciones específicas del dominio.
```python
def clean_price(self):
    price = self.cleaned_data.get('price')
    if price <= 0:
        raise forms.ValidationError("El precio debe ser mayor a 0")
    return price
```

### F3 - Help Text Informativo
Proporcionar help_text para campos complejos.
```python
skills = forms.CharField(
    help_text="Enter your skills separated by commas",
    validators=[SkillValidator()],
)
```

## Reglas para Services (Lógica de Negocio)

### S1 - Inyección de Dependencias
Los servicios deben recibir repositorios por constructor.
```python
def __init__(self, project_repo: ProjectRepository, assignment_repo: ProjectAssignmentRepository):
    self.project_repo = project_repo
    self.assignment_repo = assignment_repo
```

### S2 - Transacciones Atómicas
Operaciones que involucren múltiples entidades deben ser atómicas.
```python
@transaction.atomic
def create_project(self, client_id: str, **kwargs) -> Project:
```

### S3 - Validaciones de Negocio
Implementar validaciones específicas del dominio en servicios.
```python
def apply_to_project(self, project_id, freelancer_id, cover_letter, proposed_payment):
    # Verificar que no existe aplicación duplicada
    existing = self.application_repo.get_by_project_and_freelancer(project_id, freelancer_id)
    if existing:
        raise ValidationError("Ya tienes una aplicación para este proyecto")
```

## Reglas para Repositorios (Data Access)

### R1 - Herencia de BaseRepository
Todos los repositorios deben heredar de BaseRepository.
```python
class ProjectRepository(BaseRepository):
    model = Project
```

### R2 - Métodos Específicos del Dominio
Implementar consultas específicas del dominio.
```python
def get_by_client(self, client_id: str) -> List[Project]:
    return self.model.objects.filter(client_id=client_id)
```

### R3 - Manejo de Excepciones
Manejar apropiadamente excepciones de base de datos.
```python
def get_by_id(self, entity_id):
    try:
        return self.model.objects.get(pk=entity_id)
    except self.model.DoesNotExist:
        return None
```

## Reglas para Templates

### T1 - Estructura Semántica HTML
Usar elementos HTML semánticamente correctos.
```html
<main class="container">
    <section class="card">
        <header class="card-header">
```

### T2 - Bootstrap Classes Consistentes
Usar clases de Bootstrap de manera consistente.
```html
<div class="card h-100 service-card">
    <div class="card-body d-flex flex-column">
```

### T3 - Template Tags Organizados
Cargar template tags al inicio del archivo.
```html
{% extends "base.html" %}
{% load static %}
{% load content_type_tags %}
```

### T4 - Bloques Descriptivos
Definir bloques con nombres descriptivos.
```html
{% block title %}{{ microservice.title }} - HireLoop{% endblock %}
{% block extra_css %}{% endblock %}
```

## Reglas para Testing

### T1 - Factory Boy para Datos de Prueba
Usar Factory Boy para generar datos de prueba consistentes.
```python
class MicroServiceFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = MicroService
    
    title = factory.Faker("sentence", nb_words=4)
    freelancer = factory.SubFactory(FreelancerProfileFactory)
```

### T2 - Nombres Descriptivos de Tests
Los métodos de test deben describir claramente el escenario.
```python
def test_freelancer_can_create_microservice_with_valid_data(self):
def test_client_cannot_access_freelancer_only_view(self):
```

---
*Reglas específicas del proyecto HireLoop - Aplicables únicamente a esta codebase Django*