# Welcome to the ProPortal-MyBB wiki!
# Estructura de Ficheros del Proyecto MyBB (Portal)

Este archivo contiene la estructura de directorios y ficheros del proyecto MyBB relacionado con el módulo del portal. Usa los checkboxes para verificar:
- **Existe**: Si el archivo o carpeta está presente en tu copia del proyecto.
- **Cambios OK**: Si los cambios aplicados a ese elemento son correctos.

| Tarea              | Estado 1: En Progreso | Estado 2: Completado |
|--------------------|-----------------------|----------------------|
| Escribir código    | [x] :hourglass:       | [ ] :white_check_mark: |
| Probar funcionalidad | [ ] :hourglass:     | [ ] :white_check_mark: |
| Subir a producción | [x] :hourglass:       | [x] :white_check_mark: |

## Estructura de Directorios y Ficheros

### 📁 `admin`
- 📁 `modules`
  - 📁 `portal`
    - [x] Existe  [x] Cambios OK 📄 `blocks.php`
    - [ ] Existe [ ] Cambios OK 📄 `info.php`
    - [ ] Existe [ ] Cambios OK 📄 `module_meta.php`
    - [ ] Existe [ ] Cambios OK 📄 `settings.php`
    - [ ] Tarea 1 (:hourglass: En Progreso)
    - [x] Tarea 2 (:white_check_mark: Completado)

### 📁 `inc`
- 📁 `languages`
  - 📁 `english`
    - 📁 `admin`
      - [ ] Existe [ ] Cambios OK 📄 `portal_blocks.lang.php`
      - [ ] Existe [ ] Cambios OK 📄 `portal_info.lang.php`
      - [ ] Existe [ ] Cambios OK 📄 `portal_module_meta.lang.php`
      - [ ] Existe [ ] Cambios OK 📄 `portal_settings.lang.php`
    - [ ] Existe [ ] Cambios OK 📄 `proportal.lang.php`
    - [ ] Existe [ ] Cambios OK 📄 `proportal_install.lang.php`
  - 📁 `espanol`
    - 📁 `admin`
      - [ ] Existe [ ] Cambios OK 📄 `portal_blocks.lang.php`
      - [ ] Existe [ ] Cambios OK 📄 `portal_info.lang.php`
      - [ ] Existe [ ] Cambios OK 📄 `portal_module_meta.lang.php`
      - [ ] Existe [ ] Cambios OK 📄 `portal_settings.lang.php`
    - [ ] Existe [ ] Cambios OK 📄 `proportal.lang.php`
    - [ ] Existe [ ] Cambios OK 📄 `proportal_install.lang.php`

### 📁 `portal`
- 📁 `blocks`
  - [x] Existe [x] Cambios OK 📄 `block_announcements.php`
  - [x] Existe [x] Cambios OK 📄 `block_birthdays.php`
  - [ ] Existe [ ] Cambios OK 📄 `block_calendar.php`
  - [ ] Existe [ ] Cambios OK 📄 `block_forumlist.php`
  - [x] Existe [ ] Cambios OK 📄 `block_latestposts.php`
  - [ ] Existe [ ] Cambios OK 📄 `block_latestthreads.php`
  - [ ] Existe [ ] Cambios OK 📄 `block_latestusers.php`
  - [ ] Existe [ ] Cambios OK 📄 `block_menu.php`
  - [ ] Existe [ ] Cambios OK 📄 `block_menudynamy.php`
  - [ ] Existe [ ] Cambios OK 📄 `block_minicalendar.php`
  - [x] Existe [ ] Cambios OK 📄 `block_search.php`
  - [x] Existe [ ] Cambios OK 📄 `block_stats.php`
  - [ ] Existe [ ] Cambios OK 📄 `block_threadannouncement.php`
  - [ ] Existe [ ] Cambios OK 📄 `block_topposters.php`
  - [ ] Existe [ ] Cambios OK 📄 `block_usercp.php`
  - [ ] Existe [ ] Cambios OK 📄 `block_whosonline.php`
- 📁 `inc`
  - [ ] Existe [ ] Cambios OK 📄 `proportal.class.php`
- 📁 `install`
  - [ ] Existe [ ] Cambios OK 📄 `index.php`
  - [ ] Existe [ ] Cambios OK 📄 `stylesheet.css`
  - 📁 `resources`
    - [ ] Existe [ ] Cambios OK 📄 `mysql_db_inserts.php`
    - [ ] Existe [ ] Cambios OK 📄 `mysql_db_tables.php`
    - [ ] Existe [ ] Cambios OK 📄 `output.php`
    - [ ] Existe [ ] Cambios OK 📄 `proportal_templates.xml`

## Instrucciones
- Marca `[x]` en **Existe** si confirmas que el archivo o carpeta está presente en tu proyecto.
- Marca `[x]` en **Cambios OK** si verificas que los cambios realizados en ese archivo o carpeta son correctos.
- Si sabes los nombres de los ficheros adicionales en la raíz de `portal` (si los hay), añádelos a esta lista.

## Notas
- Esta estructura está basada en la información proporcionada el 12 de marzo de 2025.
- Si encuentras diferencias o necesitas añadir más elementos, edita este archivo directamente en GitHub.