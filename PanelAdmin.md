# 🧰 Panel de administración de ProPortal

El panel de **ProPortal** se integra dentro del **AdminCP de MyBB**,  
permitiendo gestionar todos los bloques, configuraciones y contenido del portal.

---

## 🧩 Gestión de bloques
Archivo principal: `/admin/modules/proportal/block_manager.php`

Permite:
- Añadir, editar o eliminar bloques.
- Activar/desactivar bloques.
- Cambiar posición y zona.
- Controlar visibilidad por grupos de usuarios.
- Asignar bloques PHP o contenido personalizado.

---

## 🧱 Zonas del portal

| Zona | Ubicación |
|------|------------|
| left | Barra lateral izquierda |
| center | Contenido principal |
| right | Barra lateral derecha |
| top | Parte superior del portal |
| bottom | Parte inferior del portal |

---

## ⚙️ Configuración general

- Activar o desactivar el portal globalmente.
- Definir plantilla base.
- Ajustar columnas y orden de carga.
- Controlar el modo de caché de bloques.

---

## 🔍 Comprobación de versión
El archivo `display_check_version_proportal()` permite verificar si hay una nueva versión del ProPortal disponible, consultando un XML remoto.

---

## 💡 Integración

ProPortal se integra con:
- Sistema de usuarios y permisos.
- Plantillas y temas.
- Idiomas y configuración de MyBB.  
Sin modificar el núcleo del foro.
