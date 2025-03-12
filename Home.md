Welcome to the ProPortal-MyBB wiki!
# Estructura de Ficheros del Proyecto MyBB (Portal)

Este archivo contiene la estructura de directorios y ficheros del proyecto MyBB relacionado con el módulo del portal. Usa los checkboxes para verificar si cada elemento está presente en tu copia del proyecto.

## Estructura de Directorios y Ficheros

### 📁 `admin`
- 📁 `modules`
  - 📁 `portal`
    - [ ] 📄 `blocks.php`
    - [ ] 📄 `info.php`
    - [ ] 📄 `module_meta.php`
    - [ ] 📄 `settings.php`

### 📁 `inc`
- 📁 `languages`
  - 📁 `english`
    - 📁 `admin`
    - [ ] 📄 `portal_blocks.lang.php`
    - [ ] 📄 `portal_info.lang.php`
    - [ ] 📄 `portal_module_meta.lang.php`
    - [ ] 📄 `portal_settings.lang.php`
  - [ ] 📄 `proportal.lang.php`
  - [ ] 📄 `proportal_install.lang.php`
  - 📁 `espanol`
    - 📁 `admin`
    - [ ] 📄 `portal_blocks.lang.php`
    - [ ] 📄 `portal_info.lang.php`
    - [ ] 📄 `portal_module_meta.lang.php`
    - [ ] 📄 `portal_settings.lang.php`
  - [ ] 📄 `proportal.lang.php`
  - [ ] 📄 `proportal_install.lang.php`


### 📁 `portal`
- 📁 `blocks`
  - [x] 📄 `block_announcements.php`
  - [x] 📄 `block_birthdays.php`
  - [ ] 📄 `block_calendar.php`
  - [ ] 📄 `block_forumlist.php`
  - [x] 📄 `block_latestposts.php`
  - [ ] 📄 `block_latestthreads.php`
  - [ ] 📄 `block_latestusers.php`
  - [ ] 📄 `block_menu.php`
  - [ ] 📄 `block_menudynamy.php`
  - [ ] 📄 `block_minicalendar.php`
  - [x] 📄 `block_search.php`
  - [x] 📄 `block_stats.php`
  - [ ] 📄 `block_threadannouncement.php`
  - [ ] 📄 `block_topposters.php`
  - [ ] 📄 `block_usercp.php`
  - [ ] 📄 `block_whosonline.php`
- 📁 `inc`
  - [ ] 📄 `proportal.class.php`
- 📁 `install`
  - [ ] 📄 `index.php`
  - [ ] 📄 `stylesheet.css`
  - 📁 `resources`
    - [ ] 📄 `mysql_db_inserts.php`
    - [ ] 📄 `mysql_db_tables.php`
    - [ ] 📄 `output.php`
    - [ ] 📄 `proportal_templates.xml`

## Instrucciones
- Marca los checkboxes (`[x]`) junto a cada archivo o carpeta que confirmes que existe en tu proyecto.
- Si sabes los nombres de los dos ficheros en la raíz de `portal` que no se especificaron, actualiza los placeholders `[Fichero 1 sin nombre especificado]` y `[Fichero 2 sin nombre especificado]` con sus nombres reales.

## Notas
- Esta estructura está basada en la información proporcionada el 12 de marzo de 2025.
- Si encuentras diferencias o necesitas añadir más elementos, edita este archivo directamente en GitHub.