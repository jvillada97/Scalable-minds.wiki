# Distribución de Actividades

Integrante | Actividad
-- | --
Mateo Castaño | BFF Microservicio de Ingesta de imágenes (CQRS - Eventos)
Maria Lucía Colorado | Microservicio y despliegue para ingesta de imágenes (CQRS - Eventos)
Juan Camilo Villada |  Microservicio y despliegue para proveedores (CQRS - Eventos)
Carlos Tiguaque |  Microservicio y despliegue para anonimización (CQRS - Eventos)

# Escenarios de Calidad:

Para la entrega 4 se trabajaron los siguientes escenarios:

## Escalabilidad

<img width="1603" alt="image" src="https://github.com/user-attachments/assets/7b3f1ad6-41d5-4967-ac95-a96c0a011456" />

## Mantenibilidad

<img width="1608" alt="image" src="https://github.com/user-attachments/assets/f916a580-3916-443e-bc66-4fb4d85b44bd" />

***

<img width="1619" alt="image" src="https://github.com/user-attachments/assets/3d9c91b3-3459-4283-a5c2-5174ce2eb166" />

# Event Sourcing

Implementamos Event Sourcing en la capa de datos para guardar todos los cambios como eventos inmutables. Esto nos permite reconstruir el estado en cualquier momento, auditar cambios y recuperar el sistema ante fallos. 
