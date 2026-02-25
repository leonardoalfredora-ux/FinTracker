# fin.track PWA — Instrucciones de instalación

## ¿Qué es esto?
fin.track convertido en Progressive Web App (PWA).
Funciona como una app nativa en tu móvil, con soporte offline.

## Cómo instalar en tu móvil

### Opción A — Usando GitHub Pages (RECOMENDADO, gratis)
1. Crea una cuenta en https://github.com si no tienes
2. Crea un repositorio nuevo (público) llamado `fintrack`
3. Sube todos estos archivos (index.html, manifest.json, sw.js, icon-192.png, icon-512.png)
4. Ve a Settings → Pages → Branch: main → Save
5. Tu app estará en: https://TU_USUARIO.github.io/fintrack
6. Abre esa URL en el móvil y verás el botón "Añadir a pantalla de inicio"

### Opción B — Usando un servidor local (para pruebas)
Las PWA necesitan HTTPS o localhost para funcionar.
Si tienes Python instalado:
```
python3 -m http.server 8080
```
Luego abre http://localhost:8080 en el navegador.

### Instalar en iPhone (Safari)
1. Abre la URL en Safari
2. Toca el botón compartir (cuadrado con flecha)
3. Toca "Añadir a pantalla de inicio"
4. Ponle nombre y toca "Añadir"

### Instalar en Android (Chrome)
1. Abre la URL en Chrome
2. Toca el menú (3 puntos)
3. Toca "Añadir a pantalla de inicio" o "Instalar app"
4. Confirma

## Archivos incluidos
- index.html — La app completa
- manifest.json — Configuración PWA
- sw.js — Service Worker (soporte offline)
- icon-192.png — Icono pequeño
- icon-512.png — Icono grande

## Notas
- Los datos se guardan en el localStorage del navegador del móvil
- Para no perder datos, no borres los datos del navegador
- Si cambias de móvil, exporta/importa los datos manualmente
