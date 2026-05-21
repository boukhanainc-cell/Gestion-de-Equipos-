# Sistema de Gestión de Inventario Informático e Incidencias 

Este proyecto es una aplicación web diseñada para centralizar la administración de infraestructura tecnológica, asignación de dispositivos y el control de mantenimiento técnico en un entorno educativo o empresarial (orientado a Campus Digital). Está desarrollado en **PHP** y **MySQL** utilizando buenas prácticas como encriptación segura y control estricto de sesiones por roles.

## Características Principales 

* **Control de Inventario y Aulas:** Módulos dedicados a la creación y visualización de aulas por plantas, permitiendo organizar y auditar físicamente el hardware del centro.
* **Gestión de Equipos y Periféricos:** Registro técnico de ordenadores (marca, modelo, sistema operativo, número de serie) y periféricos, con herramientas para asignarlos o desvincularlos de alumnos específicos.
* **Sistema de Incidencias (Mantenimiento):** Generación automática de tickets de soporte técnico numerados (basados en ID de usuario y fecha) para reportar averías. Permite cambiar el estado de los equipos a "averiado", "operativo" o gestionar tickets como "pendiente" o "solucionada".
* **Administración de Usuarios y Roles:** Control de acceso según el rol del usuario (Admin, Profesor, Alumno). Incluye un flujo seguro para el alta de cuentas, validación de correos duplicados y actualización de contraseñas.
* **Seguridad Avanzada:** Implementación de hashing seguro para contraseñas mediante `password_hash()` con `PASSWORD_DEFAULT` y destrucción total de cookies/sesiones en el servidor para evitar accesos no autorizados.

## Tecnologías Utilizadas 

* **Backend:** PHP 8.x (Manejo estructurado de lógica de negocio y condicionales de estado).
* **Base de Datos:** MySQL / MariaDB (`equiposbd`) con soporte de claves foráneas para integridad referencial entre usuarios, alumnos, profesores, ordenadores e incidencias.
* **Seguridad:** Inyecciones SQL prevenidas mediante Sentencias Preparadas (`prepare` y `bind_param`) y encriptación nativa de credenciales.
