# ⚙️ Instalación de ProPortal (como extensión externa)

**ProPortal** no se instala desde la sección de *Plugins* del foro,  
sino mediante su **instalador propio**, similar al de MyBB, que integra automáticamente todos los componentes del portal.

---

## 📦 Requisitos previos

- **MyBB** instalado y funcionando correctamente.
- **Versión mínima:** MyBB 1.8.39  
- **PHP:** 8.2 o superior  
- Permisos de escritura en las carpetas:
  - `/cache/`
  - `/uploads/`
  - `/inc/`
  - `/proportal/` *(propia del portal)*

---

## 🧩 Pasos de instalación

1. **Sube los archivos** del paquete `ProPortal` a la raíz de tu foro.  
   (Debe quedar como `/proportal/`, al mismo nivel que `/forum/` o `/inc/`)

2. En tu navegador, accede al instalador:
https://tusitio.com/proportal/install/

3. Sigue los pasos del asistente de instalación:
- Verificación de requisitos.
- Creación de tablas necesarias (`pp_blocks`, `pp_settings`, etc.).
- Importación de plantillas desde `proportal_templates.xml`.
- Importación de hojas de estilo desde `proportal_stylesheets.xml`.
- Configuración inicial de bloques por defecto.

4. Una vez completada la instalación, elimina o renombra la carpeta:
/proportal/install/
5. Accede al portal desde:
https://tusitio.com/portal.php

---

## 🧱 Integración con MyBB

El sistema detecta automáticamente la configuración del foro (`inc/config.php`)  
y utiliza sus tablas de usuarios, sesiones y permisos, garantizando compatibilidad completa.

El **panel de administración** se integra dentro del **AdminCP** de MyBB  
bajo el menú:  
👉 **Herramientas & Configuración → ProPortal**

---

## 🔁 Actualización

Para actualizar desde versiones anteriores:
https://tusitio.com/proportal/install/upgrade.php

4. Sigue el asistente de actualización.


1. Haz copia de seguridad de `/proportal/`, `plantillas` y `base de datos`.
2. Sube los nuevos archivos (sin borrar `inc/plugins/` del foro).
3. Accede a:
