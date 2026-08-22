# Proyecto Base SGE - Distribuidora Tecnológica S.A.S.

Este directorio contiene la aplicación base desarrollada en **Laravel 11 / 13** para el proyecto de clase **Distribuidora Tecnológica S.A.S.**, como parte de la asignatura *Software de Gestión Empresarial*.

---

## 🚀 Requisitos y Despliegue Local

### Requisitos previos:
* **PHP 8.2+** con extensiones (`pdo`, `mbstring`, `xml`, `curl`).
* **Composer 2.x**.

### Pasos para ejecutar el servidor local:

1. **Instalar dependencias (si no existe la carpeta `vendor`):**
   ```bash
   composer install
   ```

2. **Configurar el archivo de entorno `.env`:**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

3. **Ejecutar el servidor de desarrollo:**
   ```bash
   php artisan serve
   ```
   * El servidor se ejecutará en **`http://127.0.0.1:8000`**.

---

## 📁 Estructura del Proyecto

* **`app/`**: Modelos, Controladores y Lógica de Negocio.
* **`config/`**: Archivos de configuración de la aplicación y base de datos.
* **`database/`**: Migraciones y Seeders.
* **`public/`**: Punto de entrada web (`index.php`) y assets compilados.
* **`resources/views/`**: Plantillas Blade para las vistas del sistema.
* **`routes/web.php`**: Rutas HTTP de la aplicación.
