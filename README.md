
# 🛡️ Server Backup Manager

Sitio web oficial de **Server Backup Manager**, una herramienta portable para Windows que permite respaldar y restaurar variables de entorno y archivos de configuración de servicios alojados en Render y Vercel.

🌐 **Sitio oficial:** https://serverbackupmanager.dev.ar/

**Autor:** Lalita635

---

## 📌 Sobre el proyecto

Server Backup Manager permite crear copias de seguridad cifradas de configuraciones de diferentes proveedores de servicios en la nube.

El sitio web presenta las funcionalidades del software, los proveedores compatibles, las novedades de cada versión y los enlaces de descarga.

La aplicación se distribuye mediante un paquete ZIP portable que incluye el ejecutable, la guía rápida de uso y la licencia.

## ✨ Funcionalidades

- Integración con Render.
- Integración con Vercel.
- Respaldo de variables de entorno.
- Respaldo de Secret Files disponibles mediante las API.
- Consulta de Environment Groups de Render.
- Consulta de variables compartidas de Vercel cuando los permisos lo permiten.
- Generación de backups cifrados.
- Restauración de archivos de configuración.
- Administración de múltiples cuentas.
- Interfaz gráfica para Windows.
- Instructivos para obtener las credenciales de los proveedores.

## 🔐 Seguridad

Los archivos de respaldo utilizan:

- AES-256-GCM para cifrar la información.
- Scrypt para la derivación de claves.

La restauración requiere la contraseña utilizada al crear el respaldo.

Algunos valores de tipo Secret pueden no estar disponibles mediante las API de los proveedores. En esos casos, el programa conserva los metadatos disponibles e informa que el valor no pudo recuperarse.

## 📦 Descarga

La versión pública actual es:

**Server Backup Manager 1.2.0**

- Plataforma: Windows 10/11.
- Distribución: ZIP portable.
- Python: no requerido para el usuario final.
- Instalación: no requiere instalador.

🔗 **[Descargar Server Backup Manager 1.2.0](https://www.mediafire.com/file/1uzd5e0pxd32pjm/Server_Backup_Manager_v1.2.0.zip/file)**

La descarga incluye:

- `Server_Backup_Manager.exe`
- `GUIA_RAPIDA.txt`
- `LICENSE.txt`

### Estructura del repositorio

Este repositorio está destinado exclusivamente al sitio web público.

**El código fuente de la aplicación y los archivos de distribución no forman parte de este repositorio.**

No se incluyen:

- Código Python de la aplicación.
- Ejecutables `.exe`.
- Archivos de respaldo `.sbmbackup`.
- Credenciales ni configuraciones privadas.

El software se mantiene y distribuye por separado.

## 📝 Historial de versiones

### Versión 1.2.0

- Incorporación de Vercel como proveedor compatible.
- Consulta de proyectos y variables de entorno.
- Consulta de variables compartidas de equipos cuando los permisos lo permiten.
- Identificación de variables Secret no recuperables.
- Mejoras en la recuperación de variables y metadatos.
- Incorporación de instructivos para obtener las credenciales.
- Mejoras visuales en la interfaz.
- Distribución portable mediante ejecutable `.exe`.
- Actualización de la documentación.

### Versión 1.1.0

- Respaldo de Secret Files de servicios.
- Respaldo de Secret Files de Environment Groups.
- Restauración de Secret Files.
- Mejoras en la interfaz y organización de las operaciones.

### Versión 1.0.1

- Corrección del límite de memoria de scrypt en Windows.
- Mejoras en la identificación de resultados de los respaldos.
- Distinción entre respaldos completos, parciales y fallidos.

### Versión 1.0.0

- Primera versión funcional.
- Integración con Render.
- Administración de múltiples cuentas.
- Respaldo de variables de entorno.
- Generación de backups cifrados.
- Restauración de archivos `.env`.

## 👤 Autor y enlaces

Desarrollado por **Lalita635**.

- 🌐 [Portfolio](https://mlperalta.dev.ar/)
- 👥 [Comunidad](https://lalita.dev.ar/)
- 🤝 [Colaboraciones](https://mlperalta.dev.ar/colabora/)
- 🌍 [Sitio oficial de Server Backup Manager](https://serverbackupmanager.dev.ar/)

## 📄 Licencia

El software cuenta con una licencia propia de uso y redistribución.

La licencia completa se incluye en el paquete de distribución descargable.

La publicación de este repositorio corresponde únicamente al sitio web y no implica la publicación del código fuente de la aplicación.

---

**Server Backup Manager**  
Desarrollado por Lalita635.

Copyright © 2026 Lalita635.
