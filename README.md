# Software de Gestión Empresarial (SGE) - Trabajos de Clase

Este repositorio contiene las actividades prácticas y ejercicios realizados durante el curso de **Software de Gestión Empresarial** en COTECNOVA.

---

## 🛠️ Capítulo 1: Configuración Inicial del Entorno (Clase 1)

Configuración del entorno de desarrollo base utilizando **Docker** y **WSL2 (Ubuntu)**.

* **Servicios configurados:**
  * Servidor Apache + PHP 8.2 en contenedor Docker (`sge_php`).
  * Base de datos MariaDB 10.8 (`sge_mariadb`).
  * Interfaz gráfica phpMyAdmin (`sge_phpmyadmin`).
* **Ubicación:** `entorno-sge/`
* **Despliegue:** `docker compose up -d`

---

## 🚀 Capítulo 2: Instalación de Laravel, Estructura, MVC y Sail (Clase 2 y 3)

En este capítulo se instaló y configuró el framework **Laravel** utilizando **Composer** y **Laravel Sail** (entorno Dockerizado para desarrollo).

### 1. Pasos ejecutados para la instalación
1. **Verificación de requisitos previos:**
   ```bash
   php -v
   composer --version
   ```
2. **Creación del proyecto Laravel (`sge`):**
   ```bash
   cd ~/proyectos/SoftwareGestionEmpresarial
   composer create-project laravel/laravel sge
   ```
3. **Instalación y despliegue con Laravel Sail (Docker):**
   ```bash
   cd sge
   composer require laravel/sail --dev
   php artisan sail:install  # Selección de MySQL
   ./vendor/bin/sail up -d
   ```

---

### 📁 2. Explicación de la Estructura de Carpetas

| Carpeta / Archivo | Función Principal |
| :--- | :--- |
| **`app/`** | Núcleo de la aplicación. Contiene los **Modelos** (`app/Models/`), **Controladores** (`app/Http/Controllers/`) y lógica de negocio. |
| **`bootstrap/`** | Archivos de arranque del framework y caché de configuración. No se modifica habitualmente. |
| **`config/`** | Todos los archivos de configuración (base de datos, correo, sesiones, caché, etc.). |
| **`database/`** | Migraciones de tablas, seeders y factories para poblar la base de datos. |
| **`public/`** | Punto de entrada público de la aplicación (`index.php`), assets CSS/JS compilados e imágenes. |
| **`resources/`** | Vistas en plantillas Blade (`resources/views/`), componentes frontend e insumos sin compilar. |
| **`routes/`** | Definición de las rutas/URLs de la aplicación (`web.php`, `api.php`, `console.php`). |
| **`storage/`** | Archivos generados dinámicamente por Laravel (logs, caché de plantillas, sesiones). |
| **`vendor/`** | Dependencias instaladas por Composer. *(No se edita ni se sube al control de versiones)*. |
| **`.env`** | Variables de entorno (configuración específica del entorno local/producción). |

---

### 🔄 3. Diagrama del Flujo de una Petición HTTP (Patrón MVC)

Cuando un usuario interactúa con la aplicación Laravel en el navegador, la petición sigue la arquitectura Modelo-Vista-Controlador:

```mermaid
sequenceDiagram
    autonumber
    actor Usuario
    participant Servidor as Web Server (Sail / Nginx)
    participant Rutas as routes/web.php
    participant Controlador as Controller (app/Http/Controllers)
    participant Modelo as Model (app/Models)
    participant BD as Base de Datos (MySQL)
    participant Vista as View / Blade (resources/views)

    Usuario->>Servidor: 1. Escribe URL en el navegador (ej: http://localhost:8070)
    Servidor->>Rutas: 2. Recibe petición en public/index.php y consulta la ruta
    Rutas->>Controlador: 3. Ejecuta el controlador asociado a la ruta
    Controlador->>Modelo: 4. Solicita datos o aplica lógica de negocio
    Modelo->>BD: 5. Consulta / Actualiza registros mediante Eloquent
    BD-->>Modelo: 6. Retorna resultados
    Modelo-->>Controlador: 7. Entrega los datos al controlador
    Controlador->>Vista: 8. Pasa los datos a la plantilla Blade
    Vista-->>Servidor: 9. Genera el HTML compilado
    Servidor-->>Usuario: 10. Muestra el HTML resultante en la pantalla
```

---

### 🔑 4. Explicación de las Variables de Entorno (`.env`)

El archivo `.env` permite separar la configuración del código fuente para mayor seguridad y flexibilidad entre entornos local y producción:

* **`APP_NAME`**: Nombre de la aplicación (ej: `SGE`).
* **`APP_ENV`**: Entorno de ejecución (`local` o `production`).
* **`APP_KEY`**: Clave de encriptación de sesiones y contraseñas.
* **`APP_URL`**: URL principal de la aplicación (`http://localhost:8070`).
* **`DB_CONNECTION`**: Motor de base de datos (`mysql`).
* **`DB_HOST`**: Nombre del host de la base de datos (con Sail se configura como `mysql`, nombre del contenedor Docker).
* **`DB_PORT`**: Puerto de la BD (`3306`).
* **`DB_DATABASE`**: Nombre de la base de datos (`laravel` o `sge_db`).
* **`DB_USERNAME`**: Usuario de conexión (`sail`).
* **`DB_PASSWORD`**: Contraseña del usuario (`password`).

---

### 🛠️ 5. Comandos Útiles de Artisan y Sail

```bash
# Comandos de Sail
./vendor/bin/sail up -d             # Levanta los contenedores en segundo plano
./vendor/bin/sail down              # Detiene los contenedores
./vendor/bin/sail php artisan migrate # Ejecuta las migraciones de la base de datos

# Comandos de Artisan
php artisan list                    # Muestra todos los comandos disponibles
php artisan make:controller Nombre  # Genera un nuevo controlador
php artisan make:model Nombre -m    # Genera un modelo y su migración
```

---

## 📁 Estructura del Repositorio

```text
SoftwareGestionEmpresarial/
├── Capturas/                # Capturas de pantalla (Clase 1, 2 y 3)
├── entorno-sge/             # Configuración Docker (Clase 1)
├── sge/                     # Proyecto Laravel (Clase 2 y 3)
│   ├── app/
│   ├── config/
│   ├── database/
│   ├── resources/views/welcome.blade.php
│   └── routes/
├── Propuesta_Proyecto.md    # Investigación y propuesta de ERP
└── README.md                # Documentación del proyecto
```
