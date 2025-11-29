# Sistema ERP Hospitalario Integral

<div align="center">
  <img src="./assets/dashboard.png" alt="Dashboard ERP" width="100%">
  <br><br>
  <img src="https://img.shields.io/badge/Estado-Finalizado-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Equipo-6_Integrantes-blue?style=for-the-badge" />
</div>

## Descripción
Sistema ERP modular diseñado para la gestión integral de procesos hospitalarios. La arquitectura permite la administración centralizada de múltiples departamentos, asegurando la integridad de datos y el control de flujos de trabajo médicos y administrativos.

## Mi Rol: Arquitectura & Core Developer
Desarrollado en equipo de **6 personas**. Mis responsabilidades principales fueron estructurales y de desarrollo full-stack en módulos críticos:

### 1. Arquitectura y Lógica
- **Estructuración de la lógica del sistema:** Definición del flujo de datos y arquitectura base.
- **Diseño de Base de Datos:** Modelado relacional para soportar la operación de múltiples departamentos.
- **Sistema de Roles:** Diseño e implementación completa del control de acceso (RBAC) y permisos.

### 2. Frontend & UX
- **Estandarización UI/UX:** Definición de estilos y componentes base para asegurar consistencia visual en todos los módulos del equipo.
- **Desarrollo de Plantillas:** Creación de layouts maestros y vistas reutilizables con **Blade**.

### 3. Desarrollo de Módulos (Full Stack)
- **Construcción Total del Módulo de Administración (Admon):** Gestión de usuarios, configuración global y auditoría.
- **Construcción Total del Módulo de Enfermería:** Gestión de pacientes, asignación de camas y control de insumos.

## Stack Tecnológico Completo

**Backend & Core**
- Laravel 12.0
- PHP 8.2
- Eloquent ORM
- Migrations, Seeders & Factories
- Middleware (RBAC Custom)

**Frontend & UI**
- Livewire Flux 2.1
- Livewire Volt 1.7
- Blade Templates
- HTML5 / CSS3
- TailwindCSS

**Herramientas & Librerías**
- barryvdh/laravel-dompdf (Generación PDF)
- simplesoftwareio/simple-qrcode (Generación QR)
- Laravel Lang (Localización)

**DevOps & Testing**
- Docker (Laravel Sail)
- Pest 3.8 (Testing Framework)
- Git (Control de versiones)

**Base de Datos**
- MySQL (Diseño de esquemas y relaciones complejas)

## Capturas
<div align="center">
  <img src="./assets/admin.png" width="45%">
  <img src="./assets/enfermeria.png" width="45%">
</div>

[Volver](../README.md)