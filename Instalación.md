Sigue estos pasos para instalar y poner en marcha el proyecto en tu entorno local. Este procedimiento está pensado para desarrolladores que deseen contribuir o probar la aplicación en sus equipos.

---

# 1. Clonar el repositorio

Descarga el código fuente desde GitHub ejecutando los siguientes comandos en tu terminal:

```bash
git clone https://github.com/usuario/proyecto-laravel.git
cd proyecto-laravel
```

Esto creará una copia local del repositorio y te situará en la carpeta del proyecto.

---

# 2. Instalar dependencias de PHP

El proyecto utiliza Composer para la gestión de dependencias de PHP. Instálalas con:

```bash
composer install
```

Este comando descargará todas las librerías necesarias para el backend de la aplicación.

---

# 3. Instalar dependencias de JavaScript

Para el frontend y la gestión de assets, instala las dependencias de Node.js:

```bash
npm install
```

Esto instalará los paquetes requeridos para compilar y servir los recursos estáticos (CSS, JS, etc.).

---

# 4. Configurar el archivo de entorno

Copia el archivo de ejemplo de configuración y ajústalo a tus necesidades:

```bash
cp .env.example .env
```

Edita el archivo `.env` con los datos de tu base de datos, correo y otras variables de entorno necesarias para tu entorno local.

---

# 5. Generar la clave de la aplicación

Laravel requiere una clave única para cifrar datos sensibles. Genera la clave ejecutando:

```bash
php artisan key:generate
```

Esto actualizará automáticamente la clave en tu archivo `.env`.

---

# 6. Ejecutar migraciones y seeders (opcional)

Crea las tablas de la base de datos y, si lo deseas, inserta datos de ejemplo:

```bash
php artisan migrate --seed
```

Las migraciones crean la estructura de la base de datos y los seeders pueden poblarla con datos iniciales útiles para pruebas.

---

# 7. Compilar los assets del frontend

Prepara los archivos CSS y JavaScript para el desarrollo:

```bash
npm run dev
```

Este comando compilará los recursos y los dejará listos para ser servidos por la aplicación.

---

# 8. Levantar el servidor de desarrollo

Inicia el servidor de desarrollo de Laravel para acceder a la aplicación en tu navegador:

```bash
php artisan serve
```

Por defecto, la aplicación estará disponible en [http://localhost:8000](http://localhost:8000).

---

> **Nota:**  
> Si encuentras algún problema durante la instalación, revisa que tengas instaladas las versiones recomendadas de PHP, Composer, Node.js y npm. Consulta la documentación oficial de Laravel para más detalles sobre requisitos del sistema.