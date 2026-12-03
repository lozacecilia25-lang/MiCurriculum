# Historial

Registro cronológico de las acciones realizadas en este repositorio.

## 2026-11-26

- **Verificación de Git**: Git ya estaba instalado. Versión `git version 2.56.1.windows.1`, ruta `C:\Program Files\Git\cmd\git.exe`.
- **Clonación del repositorio**: `https://github.com/lozacecilia25-lang/MiCurriculum.git` clonado en `C:\IAGenerativa\Clase06_Ejercicio28`.
- **Configuración inicial de Git en el repo**: `user.name = lozacecilia25-lang`, `user.email = lozacecilia25@gmail.com`.
- **Creación de archivos**: `HISTORIAL.md`, `AGENTS.md` y `Mis_Datos.docx` (plantilla de datos personales).
- **Commit**: `05e3520` — "Agregar historial, instrucciones y plantilla de datos". Push a `origin/main`.
- **Trabajo previo de la sesión (fuera de este repo, Ejercicio 27)**: instalación de Tesseract OCR `v5.4.0.20240606` y dependencias Python (`pytesseract`, `Pillow`, `openpyxl`); descompresión de `Ejercicio27_Imagenes.zip` en `C:\IAGenerativa\clase06_ejercicio27`; OCR de facturas con resultado final de 200 imágenes (199 leídas bien, 1 para revisar) en `facturas_ocr.xlsx`.

## 2026-11-27

- **Identidad Git definitiva**: `user.name = PATRICIA CECILIA LOZA`, `user.email = lozacecilia25@gmail.com`.
- **`Mis_Datos.docx`**: actualizado con datos profesionales completos (contacto, perfil, experiencia laboral, formación y habilidades).
- **Commit**: `66b3392` — "Actualizar datos profesionales y registros". Push a `origin/main`.

## 2026-11-28

- **`Introduccion_a_Git_y_GitHub.docx`**: creado con guía formal sobre Git/GitHub, comandos, cuándo aplicarlos y en qué programas usarlos.
- **Escritorio**: creado el acceso directo `Introduccion_a_Git_y_GitHub.lnk` apuntando al documento del repositorio (sin duplicar el archivo).
- **`.gitignore`**: agregado para excluir temporales de Word (`~$*`).
- **Commit**: `bba3ec3` — "Agregar guía de Git y GitHub en Word". Push a `origin/main`.

## 2026-12-01

- **`git status`**: working tree limpio; rama `main` actualizada con `origin/main`.
- **`README.md`**: reestructurado con contenido, datos de trabajo, comandos acordados, estado actual y resumen de acciones.
- **`HISTORIAL.md`**: normalizado (corrección de codificación y formato) y puesto al día.
- **`AGENTS.md`**: se agregó la regla de mantener `README.md` e `HISTORIAL.md` actualizados en cada cambio.
- **Página de productos regionales de Belén**: se creó `productos-regionales.html` (una sola página, responsive, sin dependencias externas) con portada, catálogo filtrable, sección de Belén y formulario de contacto.
  - Catálogo: quesos de cabra, quesillos, dulces y conservas, aceitunas, aceite de oliva, miel, vinos de altura, textiles y caja de regalo.
  - Se agregaron ilustraciones SVG propias en `assets/img/` (hero, quesos, dulces, aceitunas, miel, tejidos).
  - Se intentó generar imágenes con IA, pero el servicio respondió "Invalid credential"; se reemplazaron por ilustraciones vectoriales locales.
  - Verificación: página servida en local, carga sin errores de consola, filtros y menú móvil funcionando, codificación UTF-8 correcta.
  - Se actualizaron `README.md` y `HISTORIAL.md` con el detalle.
- **Página del Bar MATAVIMA**: se creó la carpeta `C:\IAGenerativa\Bar_MATAVIMA` con `index.html`, logo SVG (escudo con mate y bombilla), ilustración de portada, `LEEME.txt` e historial propio.
  - Contenido: portada con estado abierto/cerrado automático, menú de 30 platos con filtros (sándwiches, pizzas, típicas, veggie, bebidas), banda de comidas típicas de sábados y domingos, formulario de reserva que arma el mensaje de WhatsApp, horarios con el día actual resaltado, ubicación con Google Maps y botón flotante de WhatsApp.
  - Verificación local: sin errores de consola, filtros con los conteos correctos (6/6/8/6/7), validación de día (solo viernes, sábado y domingo), mensaje de WhatsApp generado correctamente, sin desbordes horizontales a 390 px y menú móvil funcionando.
  - Publicación: se copió el sitio a `bar-matavima/` dentro de este repositorio, se agregó `.nojekyll` y se preparó GitHub Pages.
  - URL prevista: `https://lozacecilia25-lang.github.io/MiCurriculum/bar-matavima/` (requiere activar Pages en la configuración del repositorio).
- **Fotos reales para el Bar MATAVIMA (2026-12-03)**: la generación de imágenes por IA seguía devolviendo `Invalid credential`, así que se buscaron fotos reales con licencia libre en Wikimedia Commons.
  - Se evaluaron más de 100 candidatas (Commons y Openverse) midiendo nitidez, brillo y saturación; se eligieron siete fotos de comida argentina: portada (capelettis y pizza), sándwich de milanesa, pizza de muzzarella, locro, empanadas, ensalada y cerveza artesanal.
  - Optimización: 2000 px la portada y 900 px las de galería, JPG progresivo, entre 98 y 471 KB.
  - `bar-matavima/index.html`: portada con foto de fondo y degradado para conservar el contraste, nueva sección `#fotos` con seis tarjetas, enlace "Fotos" en el menú, imágenes con `loading="lazy"`, `width`/`height` y `alt` descriptivos, y metadatos Open Graph para compartir por WhatsApp.
  - Créditos: bloque desplegable al pie y `CREDITOS-fotos.json` con autor, licencia y enlace (Horacio Cambeiro, CC BY-SA 3.0/4.0; Ludmiev, CC BY-SA 4.0). Las fotos son ilustrativas, no del local.
  - `LEEME.txt` actualizado con la lista de fotos y el paso a paso para reemplazarlas por fotos propias.
  - Verificación local: las siete fotos cargan (200 OK, dimensiones correctas), sin errores de consola, sin desbordes a 921 px ni 390 px, galería a una columna en celular y contraste correcto del texto sobre la portada.
