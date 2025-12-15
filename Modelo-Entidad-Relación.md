# Modelo de Datos - Peluquería Almáchar
![modelo](
<img width="484" height="548" alt="Modelo" src="https://github.com/user-attachments/assets/966196de-8ad5-4110-9238-eb4910c97835" />
)

## Entidades de Gestión
- **Usuario**  
- **Rol**  
- **Servicio**  
- **Estado de la cita**  
- **Cita**  
## Entidades de Control y Lógica
- **Horario**  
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
- **Horario** y **Festivos** son tablas de configuración, consultadas al crear una cita  
- **Historial de citas** registra todos los cambios importantes en cada cita
---
Este modelo proporciona una estructura clara, normalizada y escalable para la gestión completa de las citas de la peluquería, incluyendo usuarios, servicios, horarios, empleados y control histórico de las citas.
