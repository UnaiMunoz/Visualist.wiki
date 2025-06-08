## ARQUITECTURA LÓGICA

Visualist sigue una arquitectura cliente-servidor con separación clara de responsabilidades y comunicación mediante APIs REST:

### Cliente (Frontend):

* Desarrollado con React 19 y Vite.
* Gestiona la interfaz de usuario, navegación y experiencia interactiva.
* Maneja el estado global mediante Context API y almacenamiento local.
* Se comunica con el servidor mediante HTTP/HTTPS usando Fetch API para todas las operaciones (autenticación, gestión de listas, búsqueda de contenido).

### Servidor (Backend):

* Desarrollado en PHP 7.4+ con arquitectura REST API.
* Gestiona la lógica de negocio, autenticación por sesiones, y operaciones CRUD.
* Actúa como proxy para la API externa de TMDb, optimizando y cachеando las respuestas.
* Utiliza Apache como servidor web con mod_rewrite para routing de APIs.
* Se conecta a una base de datos MySQL para almacenar usuarios, listas personales y referencias de contenido.

### Base de Datos:

* MySQL almacena información de usuarios, listas de contenido (watched, watching, to_watch, favorites), referencias de contenido y datos de seguimiento.

### APIs Externas:

* TMDb (The Movie Database) API proporciona información de películas, series, reparto y datos de entretenimiento.


## ARQUITECTURA FÍSICA

### Servidor de Aplicaciones Frontend (Netlify):

* Ejecuta el hosting estático del SPA de React.
* Sirve los archivos build optimizados por Vite (HTML, CSS, JS).
* Gestiona SSL/TLS automático y redirects de SPA.

### Servidor de Aplicaciones Backend (Railway):

* Ejecuta PHP 7.4+ con Apache como servidor web.
* Sirve las APIs REST organizadas por recursos (/api/auth, /api/movies, /api/lists).
* Gestiona las conexiones HTTP y la lógica de sesiones con cookies.
* Procesa requests de autenticación, gestión de listas y proxy de APIs externas.

### Servidor de Base de Datos:

* MySQL 8.0 hospedado en Railway.
* Almacena datos de usuarios, listas personales y referencias de contenido.

