# Rotación de fármacos

App web instalable (PWA) para rotar y retirar opioides y para las equivalencias de
benzodiacepinas y corticoides, con las tablas del Ministerio de Sanidad (2025), la SEFH,
el SERGAS, la SEEN y el NHS SPS. Creado por Xesco.

Herramienta de apoyo a la decisión. No sustituye al juicio clínico ni a la ficha técnica.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo, por ejemplo `rotacion`, y hazlo **público**.
2. Sube estos archivos a la raíz del repositorio (no dentro de una carpeta):
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`,
   `icon-512-maskable.png`, `apple-touch-icon.png`, `README.md`.
3. En el repositorio: **Settings → Pages → Source: Deploy from a branch →
   Branch: main / (root) → Save**.
4. En 1-2 minutos la app queda en `https://xesco-cpu.github.io/rotacion/`.

## Instalar en el iPhone

1. Abre esa dirección **en Safari** (no vale Chrome en iPhone).
2. Botón Compartir (el cuadrado con la flecha) → **Añadir a pantalla de inicio**.
3. Ábrela desde el icono: se ve a pantalla completa, sin barra del navegador,
   y funciona **sin conexión** a partir de la segunda vez que la abras.

## Instalar en Android

Chrome muestra solo el aviso «Instalar aplicación», o Menú → Añadir a pantalla de inicio.

## Actualizar la app

Al cambiar `index.html`, sube también `sw.js` con el número de `VERSION` cambiado
(`v1` → `v2`). Si no lo cambias, los móviles que ya la tengan instalada pueden seguir
viendo la versión antigua.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app entera: cálculos, tablas y fuentes |
| `manifest.webmanifest` | Nombre, iconos y colores al instalarla |
| `sw.js` | Service worker: hace que funcione sin conexión |
| `icon-*.png` | Iconos de Android y del navegador |
| `apple-touch-icon.png` | Icono en la pantalla de inicio del iPhone |
