# MiCurriculum

Repositorio del proyecto personal de **Patricia Cecilia Loza**, con documentos y material de la cursada de IA Generativa.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Mis_Datos.docx` | Currículum / datos profesionales (perfil, experiencia, formación y habilidades). |
| `Introduccion_a_Git_y_GitHub.docx` | Guía formal de Git y GitHub: conceptos, comandos, cuándo aplicarlos y en qué programas. |
| `productos-regionales.html` | Página web de productos regionales de Belén, Catamarca. |
| `assets/img/` | Ilustraciones SVG de los productos (hero, quesos, dulces, aceitunas, miel y tejidos). |
| `bar-matavima/` | Página web del Bar MATAVIMA: menú, horarios y reservas por WhatsApp. |
| `.nojekyll` | Indica a GitHub Pages que sirva los archivos tal cual, sin procesarlos con Jekyll. |
| `AGENTS.md` | Reglas de trabajo acordadas para las tareas de Git en esta carpeta. |
| `HISTORIAL.md` | Registro cronológico detallado de las acciones realizadas. |
| `.gitignore` | Excluye archivos temporales de Word (`~$*`). |

## Datos de trabajo

- **Repositorio**: https://github.com/lozacecilia25-lang/MiCurriculum.git
- **Carpeta local**: `C:\IAGenerativa\Clase06_Ejercicio28`
- **Usuario Git**: `PATRICIA CECILIA LOZA`
- **Correo Git**: `lozacecilia25@gmail.com`
- **Rama principal**: `main`

## Comandos acordados

- **"subí los cambios"** → `git add` + `git commit` (con mensaje explicativo) + `git push`
- **"bajá los cambios"** → `git pull`
- **"guardá una versión"** → solo `git commit`

## Estado actual (2026-12-01)

- Repositorio clonado, configurado y sincronizado con `origin/main`.
- Página de productos regionales publicada en el repositorio.
- Página del Bar MATAVIMA publicada en el repositorio, lista para GitHub Pages.
- Último commit: pendiente de confirmar tras subir el bar.

## Página de productos regionales

`productos-regionales.html` es un sitio de una sola página, responsive y sin dependencias externas (se abre con doble clic, no necesita servidor):

- **Secciones**: inicio con portada, franja de beneficios, catálogo con filtros por categoría, presentación de Belén y formulario de contacto.
- **Catálogo**: quesos de cabra, quesillos, dulces y conservas, aceitunas, aceite de oliva, miel, vinos de altura, textiles y cajas de regalo.
- **Interactividad**: menú móvil, filtros de productos y validación del formulario (demostración, no envía datos).
- **Imágenes**: ilustraciones SVG propias en `assets/img/`, con estética cálida inspirada en el valle de Belén.

> Nota: la generación de imágenes por IA no estuvo disponible (error de credenciales del servicio), por lo que se usaron ilustraciones vectoriales locales. Se pueden reemplazar por fotos reales manteniendo los mismos nombres de archivo.

## Página del Bar MATAVIMA

`bar-matavima/index.html` es el sitio del bar de barrio, pensado para los vecinos:

- **Reserva por WhatsApp**: formulario con nombre, personas, día y horario que arma el mensaje y abre WhatsApp. Valida que el día sea viernes, sábado o domingo.
- **Menú con precios y filtros**: sándwiches, pizzas, comidas típicas, opciones veganas y vegetarianas, y bebidas.
- **Datos del negocio**: Barrio Luis Franco, Casa 23, Belén, Catamarca; atención viernes, sábados y domingos; WhatsApp +54 9 383 569 7717.
- **Estado automático**: cartel de abierto/cerrado según el día y la hora.
- **Ubicación**: enlace a Google Maps y botón para pedir la ubicación por WhatsApp.
- **Diseño propio**: logo en SVG (escudo con mate y bombilla) e ilustración del bar.
- **Fotos reales**: portada y galería con siete fotos de comida argentina con licencia libre (Wikimedia Commons), optimizadas para web. Son ilustrativas y están acreditadas al pie; el detalle está en `bar-matavima/CREDITOS-fotos.json`.

**Publicación (GitHub Pages)**: https://lozacecilia25-lang.github.io/MiCurriculum/bar-matavima/

> Para activarla: en GitHub, `Settings` → `Pages` → Source: *Deploy from a branch* → Branch: `main` / carpeta `/ (root)` → `Save`.
> La copia editable del proyecto está en `C:\IAGenerativa\Bar_MATAVIMA` (con `LEEME.txt` para cambiar precios, horarios, fotos y número).

## Historial

El detalle completo de cada acción está en [HISTORIAL.md](./HISTORIAL.md).

### Resumen de acciones

- **2026-11-26**: Verificación de Git (`2.56.1.windows.1`), clonado del repositorio, configuración inicial y creación de `AGENTS.md`, `HISTORIAL.md` y `Mis_Datos.docx`.
- **2026-11-27**: Configuración de identidad Git (`PATRICIA CECILIA LOZA` / `lozacecilia25@gmail.com`) y actualización de `Mis_Datos.docx` con datos profesionales completos.
- **2026-11-28**: Creación de `Introduccion_a_Git_y_GitHub.docx`, acceso directo en el escritorio y `.gitignore` para temporales de Word.
- **2026-12-01**: Revisión de estado del repositorio, puesta al día de `README.md` e `HISTORIAL.md` y creación de la página `productos-regionales.html` con sus ilustraciones SVG.
- **2026-12-01**: Creación de la página del Bar MATAVIMA (`bar-matavima/`) con logo propio, menú, horarios y reservas por WhatsApp; agregado `.nojekyll` y publicación en el repositorio.
- **2026-12-03**: Se reemplazaron las ilustraciones por siete fotos reales de comida argentina con licencia libre (Wikimedia Commons), se agregó la galería `#fotos`, los créditos de autoría al pie y el archivo `CREDITOS-fotos.json`; se actualizó `LEEME.txt` con el paso a paso para cambiar las fotos.

## Notas

- El trabajo del **Ejercicio 27 (OCR de facturas)** se realizó en `C:\IAGenerativa\clase06_ejercicio27` y no forma parte de este repositorio.
- El acceso directo del escritorio (`Introduccion_a_Git_y_GitHub.lnk`) apunta al archivo dentro de esta carpeta; el documento no se duplica en el escritorio.
