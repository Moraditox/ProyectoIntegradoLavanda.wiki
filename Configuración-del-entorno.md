En esta página se detallan los pasos necesarios para configurar correctamente el entorno de desarrollo y producción de Lavanda. Una configuración adecuada garantiza el correcto funcionamiento de la aplicación y previene problemas de permisos, acceso a la base de datos y servicios externos.

---

## 1. Configuración del archivo `.env`

El archivo `.env` es fundamental en cualquier proyecto Laravel, ya que almacena las variables de entorno necesarias para la conexión a la base de datos, servicios de correo, claves de APIs y otros parámetros sensibles.

- Copia el archivo de ejemplo:
    ```bash
    cp .env.example .env
    ```
- Edita el archivo `.env` con tus datos:
    - **Base de datos:** Configura el nombre de la base de datos, usuario y contraseña.
    - **Correo electrónico:** Añade los datos del servidor SMTP si vas a enviar correos desde la aplicación.
    - **Servicios externos:** Añade las claves y configuraciones necesarias para servicios como Google Login, almacenamiento en la nube, etc.

> **Consejo:** Nunca subas el archivo `.env` a un repositorio público.

---

## 2. Permisos de carpetas

Laravel necesita permisos de escritura en ciertas carpetas para almacenar logs, archivos temporales y caché.

- Otorga permisos de escritura a las carpetas `storage` y `bootstrap/cache`:
    ```bash
    chmod -R 775 storage bootstrap/cache
    ```
- En sistemas Windows, asegúrate de que el usuario que ejecuta el servidor web tenga permisos de escritura sobre estas carpetas.

---

## 3. Verificación de la configuración

Una vez configurado el entorno y los permisos, es recomendable limpiar y cachear la configuración para evitar problemas de variables antiguas o cambios no aplicados.

- Ejecuta el siguiente comando:
    ```bash
    php artisan config:cache
    ```
- Este comando borra la caché de configuración y la vuelve a generar, asegurando que la aplicación utilice los valores actuales del archivo `.env`.

---

## 4. Consideraciones adicionales

- Si utilizas servicios externos (como Google Login, almacenamiento en la nube, etc.), asegúrate de que las claves y endpoints estén correctamente configurados en el `.env`.
- Para entornos de producción, revisa las recomendaciones de seguridad de Laravel y limita los permisos solo a lo necesario.
- Si trabajas en equipo, comparte únicamente el archivo `.env.example` con las claves genéricas o vacías.

---