# Modelo de Datos - Peluquería Almáchar
![TFG-Peluqueria](https://github.com/user-attachments/assets/788a75d7-36ce-4b43-b6de-8069acc6e93d)

# Sistema de Gestión de Citas para Peluquería

Este proyecto define el modelo de base de datos para la gestión completa de una peluquería, permitiendo administrar usuarios, empleados, servicios, horarios y citas, así como el seguimiento histórico de los cambios realizados en cada cita.

El diseño está orientado a ser claro, normalizado y escalable, adecuado tanto para proyectos académicos como para una futura implementación real.

---

## 📦 Entidades del Sistema

### 🔹 Entidades de Gestión Principal

#### Usuario
Representa a las personas que utilizan el sistema, ya sean clientes o empleados.  
Almacena la información básica de identificación y se relaciona directamente con las citas realizadas.

#### Rol
Define los distintos tipos de usuario del sistema (por ejemplo: administrador, empleado o cliente).  
Permite gestionar los permisos y funcionalidades disponibles para cada usuario.

#### Servicio
Contiene los servicios ofrecidos por la peluquería, como cortes de pelo, tintes o afeitados.  
Incluye información como el precio y la duración del servicio, utilizada para calcular la duración de las citas.

#### Estado
Define los posibles estados en los que puede encontrarse una cita (pendiente, confirmada, cancelada o completada).  
Facilita el control del ciclo de vida de una cita.

#### Cita
Es la entidad central del sistema.  
Registra todas las citas realizadas por los usuarios, incluyendo citas pasadas, actuales y futuras.  
Relaciona al cliente, el empleado, el servicio contratado, la fecha, la hora de inicio y el estado actual.

#### Empleado
Almacena la información específica del personal de la peluquería.  
Se relaciona con un usuario del sistema y permite asignar citas a cada empleado.

#### Horario
Define los horarios de trabajo de los empleados, indicando los días de la semana y las franjas horarias disponibles.  
Se utiliza para validar la disponibilidad al momento de crear una cita.

#### Configuración
Aplico las configuraciones que me sean necesarias para el funcionamiento de la aplicación, en principio el tiempo para 
anular una cita que tendrá el usurario. 

#### Festivos
Defino los días festivos que va a tener la peluquería para que en el calendario salgan los días para sacar cita en rojo .

---

### 🔹 Entidades de Histórico y Control

#### Historial de Citas
Registra los cambios de estado de cada cita a lo largo del tiempo.  
Permite conocer la evolución de una cita desde su creación hasta su finalización o cancelación, funcionando como un sistema de auditoría.

---

## 🔗 Relaciones entre las Tablas

- **Rol 1 ─── N Usuario**  
  Un rol puede estar asociado a varios usuarios, pero cada usuario tiene un único rol.

- **Usuario 1 ─── N Cita**  
  Un usuario puede solicitar múltiples citas a lo largo del tiempo.

- **Servicio 1 ─── N Cita**  
  Un servicio puede ser contratado en varias citas diferentes.

- **Estado 1 ─── N Cita**  
  Un estado puede estar asociado a muchas citas, pero cada cita tiene un único estado actual.

- **Empleado 1 ─── N Cita**  
  Un empleado puede atender múltiples citas, mientras que cada cita es atendida por un único empleado.

- **Empleado 1 ─── N Horario**  
  Cada empleado puede tener varios horarios definidos según los días de la semana.

- **Cita 1 ─── N Historial de Citas**  
  Cada cita puede generar múltiples registros en el historial conforme cambia su estado.

---

## ✅ Conclusión

Este modelo de base de datos proporciona una estructura **normalizada, clara y escalable** para la gestión de una peluquería.  
Permite administrar usuarios, empleados, servicios y horarios, controlar el estado de las citas y mantener un historial completo de los cambios realizados, garantizando un correcto seguimiento y organización de la información.

