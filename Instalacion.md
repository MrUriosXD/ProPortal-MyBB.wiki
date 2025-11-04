# ⚙️ Instalación de ProPortal (como extensión independiente)

**ProPortal** no se instala desde el panel de *Plugins* de MyBB,  
sino mediante su **instalador propio**, similar al instalador del foro.  
Este instalador crea sus propias tablas y recursos sin alterar el núcleo de MyBB.

---

## 📦 Requisitos previos

- **MyBB** instalado y funcionando correctamente.
- **Versión mínima:** MyBB 1.8.39  
- **PHP:** 8.2 o superior  
- Permisos de escritura en:
  - `/cache/`
  - `/uploads/`
  - `/inc/`
  - `/proportal/`

---

## 🧩 Pasos de instalación

1. **Sube los archivos** del paquete `ProPortal` a la raíz de tu foro.  
   (Debe quedar como `/proportal/`, al mismo nivel que `/inc/` o `/admin/`)

2. Abre en tu navegador:
https://tusitio.com/proportal/install/

3. El instalador detectará automáticamente tu configuración de MyBB  
y te guiará paso a paso:
- Verificación del entorno y permisos.  
- Creación de tablas (`pp_blocks`, `pp_settings`, `pp_templates`, etc.).  
- Importación de plantillas desde `proportal_templates.xml`.  
- Importación de hojas de estilo desde `proportal_stylesheets.xml`.  
- Inserción de bloques iniciales.

4. Una vez finalizada la instalación:
- Elimina o renombra la carpeta `/proportal/install/`.

5. Accede al portal desde:
https://tusitio.com/portal.php

---

## 🔁 Actualización

1. Haz copia de seguridad de:
- Base de datos MyBB  
- Carpeta `/proportal/`

2. Sube los nuevos archivos sobre los antiguos.

3. Accede a:
https://tusitio.com/proportal/install/upgrade.php

4. El sistema actualizará automáticamente las tablas y plantillas.