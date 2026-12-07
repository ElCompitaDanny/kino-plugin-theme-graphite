# Graphite — Tema para Kino TV (`v1.2.0`)

Tema visual negro carbón y vidrio ahumado inspirado en **Apple TV+** diseñado para **Kino TV** en **Móvil** y **Android TV**.

> **Aviso:** Este tema es una creación independiente inspirada en la estética de Apple TV+. No es un producto oficial ni está afiliado a Apple Inc.

---

## Características principales

- **Paleta Negro Carbón & Vidrio Ahumado:** Fondo degradado oscuro (`#09090B` → `#121216` → `#1B1B20`), superficies grafito (`#18181C` / `#26262C`), acento blanco puro (`#FFFFFF` con `onAccent` `#000000`) y bordes plateados sutiles.
- **Logotipo `kino+` con silueta e isotipo `+`:** Incluye el símbolo estilo Apple, la palabra `kino` y el signo `+` plateado (`#D1D1D6`), acompañado del isotipo `mark` para el riel lateral contraído.
- **Optimizado para Móvil y Android TV (`apiVersion: 26`):** Paridad completa entre `tv.surfaces` y `phone.surfaces`, botones redondeados (`buttonRadius: 24`) y foco blanco nítido con zoom `1.09`.
- **Personalización segura (`adjustable`):** Permite ajustar el radio de tarjetas (`8` a `20`), la escala tipográfica (`0.9` a `1.12`) y el fondo.

---

## Instalación en Kino TV

1. Abre **Kino TV** en tu teléfono o Android TV.
2. Ve a **Plugins** → **Instalar desde URL / GitHub** (o pega el enlace del manifiesto).
3. Introduce la URL del repositorio o del archivo `kino-plugin.json`:
   ```text
   https://raw.githubusercontent.com/ElCompitaDanny/kino-theme-graphite/main/kino-plugin.json
   ```
4. Activa **Graphite** dentro de **Ajustes → Apariencia / Temas**.

---

## Archivos del repositorio

- `kino-plugin.json` — Manifiesto completo del tema (`apiVersion: 26`).
- `plugin.js` — Punto de entrada del plugin.
- `icon.png` — Ícono del tema en `256×256 px`.
- `README.md` — Documentación e instrucciones de instalación.

---

**Autor:** [ElCompitaDanny](https://github.com/ElCompitaDanny)
