### Instalación

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/ManuelJDonoso/Proyecto_daw.git
   ```

2. Configurar la base de datos:

   - Crear una base de datos en MySQL.
   - Importar el archivo `ddbb_proyecto_daw.sql` ubicado en `src/sql/`.

3. Configurar la conexión a la base de datos:

   - Editar el archivo `src/www/config/conexion.php` con las credenciales de la base de datos.

4. Configurar el servidor web:

   - Asegurarse de que el servidor web apunte al directorio `src/www/`.

5. Acceder a la aplicación:

   - Abrir el navegador y navegar a `http://localhost/index.php`.