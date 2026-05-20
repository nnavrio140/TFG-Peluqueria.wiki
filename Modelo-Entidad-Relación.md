# Modelo de Datos - Peluquería Almáchar

![TFG-Peluqueria](https://github.com/user-attachments/assets/dc9ed24a-2015-4e61-a276-0c16f6ef81ba)

# Sistema de Gestión de Citas para Peluquería

Este proyecto define el modelo de base de datos de una aplicación web orientada a la gestión de citas de una peluquería.

La finalidad principal del sistema es permitir que los clientes puedan reservar una cita de forma sencilla, seleccionando el servicio que desean realizarse, el empleado que prefieren y una fecha disponible. A partir de esa información, la aplicación comprueba la disponibilidad real del empleado y muestra únicamente las horas libres en las que se puede realizar la cita.

El sistema tiene en cuenta aspectos importantes como la duración de cada servicio, los horarios de trabajo de los empleados, las citas ya reservadas y los días festivos. De esta forma, se evita que existan citas solapadas o reservas en momentos en los que la peluquería no está disponible.

---

## 📦 Entidades del Sistema

### 🔹 Usuario

La entidad Usuario representa a las personas que utilizan la aplicación.

Dentro del sistema puede haber diferentes tipos de usuarios, como clientes, empleados o administradores. Los clientes pueden solicitar citas desde la web, mientras que los empleados y administradores pueden intervenir en la gestión interna de la peluquería.

Esta entidad permite identificar a cada persona que interactúa con la aplicación y relacionarla con las citas que solicita o con las funciones que puede realizar dentro del sistema.

---

### 🔹 Rol

La entidad Rol permite diferenciar los distintos tipos de usuarios que existen en la aplicación.

Gracias a esta entidad, el sistema puede controlar qué acciones puede realizar cada persona. Por ejemplo, un cliente podrá reservar una cita, mientras que un administrador podrá gestionar servicios, empleados, horarios o citas.

Esta separación ayuda a organizar mejor los permisos y a mantener un funcionamiento más seguro dentro de la aplicación.

---

### 🔹 Servicios

La entidad Servicios representa los tratamientos o trabajos que ofrece la peluquería.

Cada servicio tiene una duración determinada, por lo que esta entidad es fundamental para calcular correctamente la disponibilidad. No es lo mismo reservar un corte de pelo de poca duración que un tinte o un tratamiento más largo.

Cuando un cliente selecciona un servicio, el sistema utiliza su duración para comprobar si existe un hueco suficiente en la agenda del empleado elegido.

---

### 🔹 Empleado

La entidad Empleado representa al personal que trabaja en la peluquería.

Cada empleado puede tener sus propios horarios y puede estar disponible para realizar determinados servicios. Cuando un cliente solicita una cita, puede seleccionar el empleado que desea, y el sistema comprueba si ese trabajador está disponible en la fecha y hora elegidas.

Esta entidad es importante porque permite organizar la agenda de cada trabajador de manera independiente.

---

### 🔹 Horario

La entidad Horario define las franjas de trabajo de los empleados.

Gracias a esta entidad, el sistema sabe qué días trabaja cada empleado y en qué horas está disponible. Esta información se utiliza para mostrar al cliente solo las horas en las que realmente se puede reservar una cita.

Por ejemplo, si un empleado trabaja por la mañana, el sistema no permitirá reservar una cita con ese empleado por la tarde.

---

### 🔹 Citas

La entidad Citas es la parte central del sistema.

En ella se registran las reservas realizadas por los usuarios. Cada cita está relacionada con un cliente, un servicio, un empleado, una fecha, una hora y un estado.

Antes de crear una cita, el sistema comprueba que el empleado seleccionado esté disponible, que el servicio pueda realizarse dentro del horario laboral y que no exista otra cita ocupando el mismo tramo horario.

De esta forma, la aplicación evita errores como asignar dos citas al mismo empleado a la misma hora.

---

### 🔹 Estado

La entidad Estado permite conocer la situación actual de cada cita.

Una cita puede pasar por diferentes estados, como pendiente, confirmada, cancelada o completada. Esto permite llevar un control más claro de todo el proceso desde que el cliente solicita la cita hasta que se realiza o se cancela.

Esta entidad ayuda a organizar mejor la agenda y a saber en todo momento qué citas siguen activas.

---

### 🔹 Festivos

La entidad Festivos permite registrar los días en los que la peluquería no está disponible.

Estos días se tienen en cuenta al mostrar el calendario de reservas. Si una fecha está marcada como festiva, el sistema puede mostrarla en rojo y evitar que los clientes puedan solicitar una cita ese día.

Esto permite adaptar la agenda a días de cierre, vacaciones o fechas especiales.

---

### 🔹 Contacto

La entidad Contacto se utiliza para gestionar los mensajes enviados desde el formulario de contacto de la web.

A través de esta parte del sistema, los clientes pueden enviar dudas, consultas o solicitudes de información a la peluquería.

Esta entidad no forma parte directa del proceso de reserva de citas, pero sí mejora la comunicación entre el negocio y los clientes.

---

### 🔹 Blog

La entidad Blog permite gestionar contenido informativo dentro de la web.

Puede utilizarse para publicar noticias, consejos de cuidado del cabello, promociones o novedades de la peluquería.

Aunque no interviene directamente en la gestión de citas, aporta valor a la página web y ayuda a mantener informados a los clientes.

---

## 🔗 Relaciones entre las Entidades

El sistema se organiza mediante relaciones entre las distintas entidades.

Un rol puede estar asociado a varios usuarios, permitiendo diferenciar entre clientes, empleados y administradores.

Un usuario puede solicitar varias citas a lo largo del tiempo, pero cada cita pertenece a un único usuario.

Un servicio puede aparecer en muchas citas diferentes, ya que varios clientes pueden solicitar el mismo servicio en distintos momentos.

Un empleado puede atender muchas citas, pero cada cita concreta es atendida por un único empleado.

Cada empleado puede tener varios horarios definidos, dependiendo de los días y horas en los que trabaje.

Cada cita tiene un estado que permite saber si está pendiente, confirmada, cancelada o completada.

Además, los días festivos se utilizan para bloquear fechas concretas dentro del calendario, evitando que se puedan reservar citas cuando la peluquería no está disponible.

---

## ⚙️ Funcionamiento de la Reserva de Citas

El funcionamiento principal de la aplicación se basa en comprobar la disponibilidad antes de permitir una reserva.

Cuando un cliente accede a la web para solicitar una cita, primero selecciona el servicio que quiere realizarse. Después, el sistema tiene en cuenta la duración de ese servicio, ya que cada tratamiento puede ocupar un tiempo diferente.

A continuación, el cliente puede elegir el empleado con el que quiere reservar la cita. El sistema consulta los horarios de ese empleado y comprueba en qué días y horas está disponible.

Después, cuando el cliente selecciona una fecha, la aplicación revisa si ese día es festivo. Si lo es, la fecha se bloquea y no se permite reservar.

Si la fecha está disponible, el sistema comprueba las citas que ya existen para ese empleado ese mismo día. A partir de ahí, calcula qué huecos quedan libres teniendo en cuenta la duración del servicio seleccionado.

Finalmente, el cliente solo podrá elegir una hora en la que el empleado esté libre y exista tiempo suficiente para realizar el servicio completo.

---

## 🕒 Ejemplo de Funcionamiento

Por ejemplo, si un cliente quiere reservar un corte de pelo, el sistema comprueba cuánto dura ese servicio.

Después revisa el horario del empleado seleccionado y las citas que ya tiene asignadas ese día.

Si el empleado ya tiene una cita ocupando una parte de la mañana, el sistema no mostrará ese tramo como disponible.

Además, si el servicio elegido dura más tiempo, el sistema necesitará encontrar un hueco más amplio. Esto evita que una cita se coloque en un espacio demasiado corto y provoque retrasos o solapamientos.

---

## 🎯 Objetivo del Sistema

El objetivo de este modelo es crear una base de datos clara y organizada para gestionar correctamente una peluquería.

El sistema permite controlar usuarios, empleados, servicios, horarios, citas, estados y días festivos, haciendo posible una reserva de citas más ordenada y automática.

Gracias a este diseño, la peluquería puede evitar errores manuales, mejorar la organización de sus empleados y ofrecer a los clientes una forma más cómoda y rápida de reservar cita desde la web.

---

## ✅ Conclusión

Este modelo de datos proporciona una estructura adecuada para una aplicación web de gestión de citas en una peluquería.

La base del sistema es la cita, que conecta al cliente con el servicio, el empleado, la fecha y la hora seleccionada. A partir de los horarios, la duración de los servicios y las citas ya existentes, la aplicación puede calcular la disponibilidad real y mostrar al usuario únicamente las opciones válidas.

Además, el sistema contempla estados de cita, días festivos, formulario de contacto y contenido informativo mediante blog, haciendo que la web sea más completa y funcional.

En conjunto, se trata de un diseño claro, escalable y preparado para una posible implementación real.