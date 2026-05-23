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
