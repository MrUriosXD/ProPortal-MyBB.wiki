# 💻 Desarrollo y personalización

Esta guía te ayudará a crear nuevos bloques o extender la funcionalidad de ProPortal.

---

## 🧩 Crear un bloque nuevo

1. Crea un archivo en `/proportal/blocks/`, por ejemplo:
block_mibloque.php


2. Estructura básica:
```php
<?php
if(!defined("IN_PORTAL")) die("Direct initialization not allowed.");

$block['title'] = "Mi bloque personalizado";
$block['content'] = "<p>Hola mundo desde mi bloque.</p>";
?>
```


Guarda y actívalo desde el panel de administración.