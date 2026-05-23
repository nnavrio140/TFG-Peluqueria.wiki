# Documentación Técnica - Peluquería Almáchar

## 1. Introducción

**Peluquería Almáchar** es una aplicación web orientada a la gestión de citas de una peluquería.

El sistema permite a los clientes registrarse, iniciar sesión, consultar los servicios disponibles, seleccionar un empleado y reservar una cita según la disponibilidad real. Además, la aplicación cuenta con distintos roles de usuario para separar las funcionalidades de administración, empleados y clientes.

El proyecto está dividido en dos partes principales:

- **Frontend:** desarrollado con React.
- **Backend:** desarrollado con Laravel.
- **Base de datos:** gestionada con MySQL.

Esta separación permite mantener organizada la parte visual de la aplicación y la lógica del servidor.

---

# 2. Tecnologías utilizadas

## 2.1 Frontend

En la parte frontend se ha utilizado **React** para construir la interfaz de usuario mediante componentes reutilizables.

Las principales tecnologías, librerías y herramientas utilizadas han sido:

### Librerías principales

- **React:** utilizado para desarrollar la interfaz de usuario mediante componentes reutilizables.
- **React DOM:** utilizado para renderizar la aplicación React en el navegador.
- **React Router DOM:** utilizado para gestionar la navegación entre páginas sin recargar la aplicación.
- **Axios:** utilizado para realizar peticiones HTTP al backend.
- **React Toastify:** utilizado para mostrar notificaciones y mensajes emergentes al usuario.
- **Font Awesome:** utilizado para añadir iconos visuales a la interfaz de usuario.
  - `@fortawesome/fontawesome-svg-core`
  - `@fortawesome/free-solid-svg-icons`
  - `@fortawesome/free-brands-svg-icons`
  - `@fortawesome/react-fontawesome`

### Herramientas de desarrollo

- **Vite:** utilizado como entorno de desarrollo y herramienta de compilación del frontend.
- **@vitejs/plugin-react:** plugin que permite integrar React con Vite.
- **ESLint:** utilizado para analizar el código y mantener buenas prácticas de desarrollo.
- **@eslint/js:** configuración base de ESLint para JavaScript.
- **eslint-plugin-react-hooks:** utilizado para validar el uso correcto de hooks en React.
- **eslint-plugin-react-refresh:** utilizado para habilitar la recarga automática durante el desarrollo.
- **globals:** utilizado para gestionar variables globales reconocidas por ESLint.
- **@types/react:** definiciones de tipos de React.
- **@types/react-dom:** definiciones de tipos de React DOM.

### Otras tecnologías frontend

- **CSS Modules:** utilizado para organizar los estilos de forma modular y evitar conflictos entre clases.
- **Context API:** utilizado para gestionar información global, principalmente la sesión del usuario.
- **localStorage:** utilizado para mantener la persistencia de sesión del usuario autenticado.

El frontend contiene vistas como:

- Home
- Servicios
- Citas
- Login
- Register
- Nosotros
- Contacto
- Blog
- Reserva
- Mis Citas
- Panel de Administración

---

## 2.2 Backend

En la parte backend se ha utilizado **Laravel** como framework principal.

Laravel se encarga de gestionar la lógica de negocio, las rutas de la API, los controladores, los modelos y la comunicación con la base de datos.

Las principales tecnologías, librerías y herramientas utilizadas han sido:

### Framework y backend

- **PHP:** lenguaje principal utilizado en el backend.
- **Laravel:** framework principal del backend.
- **Eloquent ORM:** utilizado para trabajar con la base de datos mediante modelos.
- **Laravel Sanctum:** utilizado para la autenticación basada en tokens.
- **Laravel Socialite:** utilizado para la autenticación mediante proveedores externos.
- **API REST:** utilizada para comunicar el frontend y el backend mediante peticiones HTTP.
- **MySQL:** sistema gestor de base de datos relacional.

### Herramientas de desarrollo y testing

- **Laravel Tinker:** utilizado para ejecutar comandos y pruebas rápidas durante el desarrollo.
- **PHPUnit:** utilizado para realizar pruebas automáticas del backend.
- **FakerPHP:** utilizado para generar datos de prueba.
- **Mockery:** utilizado para realizar mocks en pruebas automáticas.
- **Laravel Pint:** utilizado para mantener un estilo de código uniforme.
- **Laravel Sail:** utilizado para facilitar entornos de desarrollo con Docker.
- **Laravel Pail:** utilizado para monitorizar logs durante el desarrollo.

El backend expone una API que permite al frontend consultar y gestionar usuarios, servicios, empleados, citas, blog y mensajes de contacto.

---

## 2.3 Despliegue

Para el despliegue del proyecto se han utilizado diferentes herramientas:

- **Vercel:** utilizado para desplegar el frontend desarrollado con React.
- **Laravel Sail / Docker:** utilizado para facilitar la configuración del entorno de desarrollo y despliegue.

---

# 3. Arquitectura de ficheros

El proyecto está organizado separando el frontend y el backend.

Esta estructura facilita el mantenimiento, ya que cada parte tiene una responsabilidad concreta.

---

## 3.1 Arquitectura del frontend

El frontend se organiza en carpetas según el tipo de funcionalidad:

- **components:** contiene componentes reutilizables de la aplicación.
- **views:** contiene las páginas principales de la web.
- **services:** contiene los archivos encargados de comunicarse con la API.
- **context:** contiene la gestión del estado global de autenticación.
- **layouts:** contiene estructuras comunes reutilizables.
- **assets:** contiene imágenes y recursos visuales.
- **styles:** contiene estilos globales y módulos CSS.

Dentro de `components` se encuentran elementos como:

- Header
- Footer
- BarberCard
- BlogCard
- ServiceCard
- ProtectedRoute

Dentro de `views` se encuentran las principales pantallas del proyecto:

- Home
- About
- Blog
- Contact
- Auth
- Citas
- Reserva
- Services
- AdminDashboard

Esta organización permite separar las vistas principales de los componentes reutilizables, haciendo que el código sea más claro y fácil de mantener.

---

## 3.2 Arquitectura del backend

El backend sigue la estructura habitual de Laravel basada en el patrón MVC.

Las partes principales son:

- **Modelos:** representan las entidades de la base de datos.
- **Controladores:** contienen la lógica para procesar las peticiones.
- **Rutas API:** conectan el frontend con las funcionalidades del backend.
- **Migraciones:** definen la estructura de la base de datos.
- **Middlewares:** controlan accesos y autenticación.
- **Seeders:** permiten insertar datos iniciales en la base de datos.

Gracias a esta organización, el backend puede gestionar de forma ordenada usuarios, roles, empleados, servicios, horarios, citas, estados, festivos, blog y contacto.

---

# 4. Centralización de endpoints

En el frontend se ha creado un archivo para centralizar los endpoints de la API.

Esto permite tener todas las rutas del backend organizadas en un único lugar.

De esta forma, si en el futuro cambia la URL del servidor o alguna ruta de la API, solo sería necesario modificar ese archivo.

Esta decisión mejora el mantenimiento del proyecto y evita repetir URLs en distintas partes del código.

---

# 5. Persistencia de sesión

La aplicación mantiene la sesión del usuario mediante el uso de `localStorage`.

Cuando un usuario inicia sesión correctamente, se guarda el token de autenticación para poder identificarlo durante su navegación por la aplicación.

Además, se utiliza **Context API** para mantener el estado del usuario autenticado dentro del frontend.

Esto permite controlar si el usuario ha iniciado sesión y qué vistas puede consultar según su rol.

---

# 6. Fetching de datos

La comunicación entre frontend y backend se realiza mediante **Axios**.

El frontend realiza peticiones a la API de Laravel para obtener, crear, modificar o eliminar información.

Existen vistas que obtienen información dinámica desde la base de datos, como:

- Servicios
- Citas
- Reserva
- Mis Citas
- Panel de Administración
- Blog
- Contacto

También existen vistas más estáticas, como Home o Nosotros, cuyo contenido no necesita cambiar constantemente desde el backend.

---

# 7. Autenticación

El sistema de autenticación se basa en el uso de **Laravel Sanctum** para gestionar la autenticación mediante tokens.

Cuando el usuario inicia sesión, el backend valida sus credenciales y genera un token de autenticación.

Este token se devuelve al frontend y se almacena para poder realizar peticiones protegidas.

Gracias a este sistema, el backend puede comprobar si el usuario está autenticado antes de permitirle acceder a determinadas funcionalidades.

En el frontend también se utiliza un componente de ruta protegida para evitar que usuarios no autenticados accedan a zonas privadas como Mis Citas o el Panel de Administración.

---

# 8. Roles de usuario

La aplicación cuenta con tres roles principales:

- **Admin:** puede gestionar la información principal de la aplicación, incluyendo usuarios, citas, servicios, blog y contacto.
- **Empleado:** puede consultar las citas que tiene asignadas y gestionar su agenda.
- **Cliente:** puede registrarse, iniciar sesión, reservar citas y consultar sus citas actuales e históricas.

El uso de roles permite separar correctamente las funcionalidades disponibles para cada tipo de usuario.

---

# 9. Gestión de citas

La gestión de citas es la funcionalidad principal del proyecto.

El proceso de reserva tiene en cuenta:

- El servicio seleccionado.
- La duración del servicio.
- El empleado elegido.
- El horario disponible del empleado.
- Las citas ya existentes.
- Los días festivos.

Con esta información, el sistema calcula la disponibilidad real y evita que se generen citas solapadas.

De esta forma, un cliente solo puede reservar en horarios válidos y disponibles.

---

# 10. Panel de administración

El panel de administración permite gestionar la información principal del sistema.

Desde este panel se pueden administrar:

- Usuarios
- Citas
- Servicios
- Blog
- Mensajes de contacto

Esta parte está pensada para usuarios con rol de administrador.

---

# 11. CRUDs implementados

El proyecto cuenta con varios CRUDs para gestionar los datos principales de la aplicación:

- **CRUD de usuarios:** permite gestionar los usuarios registrados.
- **CRUD de citas:** permite consultar, modificar o eliminar reservas.
- **CRUD de servicios:** permite administrar los servicios ofrecidos por la peluquería.
- **CRUD de blog:** permite gestionar publicaciones y tendencias.
- **CRUD de contacto:** permite consultar los mensajes enviados desde el formulario de contacto.

Estos CRUDs permiten que la aplicación pueda administrarse desde el panel interno.

---

# 12. Reutilización y escalabilidad

El proyecto se ha organizado buscando que sea fácil de mantener y ampliar.

En el frontend se han creado componentes reutilizables como tarjetas de servicios, tarjetas de empleados, tarjetas de blog, cabecera, pie de página y rutas protegidas.

También se han centralizado los endpoints y la lógica de autenticación, lo que facilita añadir nuevas funcionalidades sin tener que modificar muchas partes del código.

Esta estructura permitiría incorporar mejoras futuras como:

- Confirmación de citas por correo electrónico.
- Recuperación de contraseña.
- Panel más avanzado para empleados.
- Gestión avanzada de horarios.
- Subida de imágenes desde el panel de administración.
- Estadísticas de citas.
- Notificaciones automáticas.

---

# 13. Gestión de imágenes

La aplicación utiliza imágenes en distintas secciones, como servicios, blog, empleados y elementos visuales de la interfaz.

Actualmente las imágenes se utilizan para mejorar la presentación visual de la web.

Como mejora futura, se podría añadir un sistema para subir y gestionar imágenes directamente desde el panel de administración.

---

# 14. Conclusión

La aplicación **Peluquería Almáchar** se ha desarrollado con una arquitectura separada entre frontend y backend.

React se encarga de la interfaz de usuario y Laravel de la lógica del servidor, la API y la conexión con MySQL.

El proyecto incluye autenticación, roles, gestión de citas, cálculo de disponibilidad, CRUDs administrativos, blog, contacto y despliegue en producción.

Gracias a esta estructura, la aplicación queda organizada, funcional y preparada para futuras mejoras.