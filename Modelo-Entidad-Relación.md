# Modelo de Datos - Peluquería Almáchar
![TFG-Peluqueria](https://github.com/user-attachments/assets/19c81856-e677-4ab1-9e70-b3e44cdaadef)

## Entidades de Gestión
- **Usuario**  
- **Rol**  
- **Servicio**  
- **Estado de la cita**  
- **Cita**  
- **Horario** 
## Entidades de Control y Lógica
- **Festivos**  
## Entidades de Histórico
- **Historial de citas**  
---
## Relación de las Tablas
- **Rol 1 ─── N Usuario**  
- **Usuario 1 ─── N Cita**  
- **Servicio 1 ─── N Cita**  
- **Estado de cita 1 ─── N Cita**  
- **Empleado 1 ─── N Cita** 
- **Horario  1 ─── N Cita** 
- **Festivos** tablas de configuración, consultadas al crear una cita
- **Historial de citas** registra todos los cambios importantes en cada cita
---
Este modelo proporciona una estructura clara, normalizada y escalable para la gestión completa de las citas de la peluquería, incluyendo usuarios, servicios, horarios, empleados y control histórico de las citas.
