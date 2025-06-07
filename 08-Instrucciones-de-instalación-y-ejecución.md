# Instrucciones de instalación y ejecución

### Montar el Frontend

1. **Clona el repositorio**
```bash
git clone https://github.com/UnaiMunoz/Visualist.git
cd Visualist/frontend
```

2. **Instala las dependencias**
```bash
npm install
```

3. **Configura la URL del backend**
```bash
# Edita los archivos en src/services/ y cambia la API_URL
# Por defecto apunta a: https://visualist-production.up.railway.app/api
```

4. **Arranca el servidor de desarrollo**
```bash
npm run dev
```

¡Ya tienes el frontend corriendo en http://localhost:5173!

### Montar el Backend

1. **Ve a la carpeta del backend**
```bash
cd ../backend
```

2. **Copia el archivo de configuración**
```bash
cp .env.example .env
```

3. **Edita el archivo `.env` con tus datos**
```env
# Configuración de la base de datos
DB_HOST=tu_host_de_bd
DB_NAME=nombre_de_tu_bd
DB_USER=tu_usuario_bd
DB_PASS=tu_contraseña_bd

# Claves API
TMDB_API_KEY=tu_clave_de_tmdb

# Configuración de la app
APP_URL=la_url_de_tu_backend
FRONTEND_URL=la_url_de_tu_frontend
SESSION_SECRET=una_clave_secreta_random
SESSION_LIFETIME=604800

# Para desarrollo
DEBUG=false
```

4. **Crea las tablas en tu base de datos**
```sql
-- Necesitarás crear estas tablas:
-- Users (usuarios)
-- Content_References (referencias de contenido)
-- User_Content_Status (estado del contenido del usuario)
-- Favorites (favoritos)
```

5. **Sube todo a tu servidor Apache**
- Sube los archivos a tu servidor web (recomendable XAMPP)
- Asegúrate de que el `.htaccess` esté bien configurado
