# Software de Gestión Empresarial (SGE) - Trabajos de Clase

Este repositorio contiene las actividades prácticas y ejercicios realizados durante el curso de **Software de Gestión Empresarial**.

---

## 🛠️ Clase 1: Configuración Inicial del Entorno

Configuración del entorno de desarrollo base utilizando **Docker** y **WSL2 (Ubuntu)**.

* **Servicios configurados:**
  * Servidor Apache + PHP 8.2 en contenedor Docker (`sge_php`).
  * Base de datos MariaDB 10.8 (`sge_mariadb`).
  * Interfaz gráfica phpMyAdmin (`sge_phpmyadmin`).
* **Ubicación:** `entorno-sge/`
* **Despliegue:** `docker compose up -d`

---

## 🚀 Clase 2: Instalación y Configuración de Laravel

En esta sesión se instaló y configuró el framework **Laravel** utilizando **Composer** en el entorno **WSL2 (Ubuntu)**.

### Pasos ejecutados para la instalación:

1. **Verificación de requisitos previos (PHP y Composer):**
   ```bash
   php -v
   composer --version
   ```

2. **Creación del proyecto Laravel (`sge`):**
   ```bash
   cd /home/esteban/proyectos/SoftwareGestionEmpresarial
   composer create-project laravel/laravel sge
   ```

3. **Estructura del Proyecto:**
   El proyecto generado incluye la arquitectura estándar MVC de Laravel (`app/`, `config/`, `database/`, `routes/`, `resources/`, etc.).

4. **Ejecución del Servidor de Desarrollo:**
   ```bash
   cd sge
   php artisan serve
   ```
   * **URL local de acceso:** `http://127.0.0.1:8000`

---

## 📁 Estructura del Repositorio

```text
SoftwareGestionEmpresarial/
├── Capturas/ (Capturas de la Clase 1)
├── Clase2/   (Capturas de la Clase 2)
├── entorno-sge/ (Configuración Docker Clase 1)
├── sge/ (Proyecto Laravel Clase 2)
├── Propuesta_Proyecto.md
└── README.md
```
