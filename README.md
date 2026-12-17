# Tomodachi Life Ultrawide 19.3:9 — v16

Mod ultrawide para **Tomodachi Life: Living the Dream 1.0.4** en **Peanuts Native** (Android), pensado para pantallas **19.3:9** como la del Samsung Galaxy S22 Ultra (3088×1440).

El juego se dibuja a pantalla completa sin deformar: la isla y los interiores se ensanchan de verdad, la interfaz queda centrada con sus proporciones normales, los fondos y menús llegan a los bordes y el marco de foto cubre toda la pantalla.

## Capturas (Galaxy S22 Ultra, v16)

![Menú principal](screenshots/menu.jpg)

![Isla](screenshots/isla.jpg)

![Isla de día](screenshots/isla-dia.jpg)

![Tarjeta de Mii](screenshots/mii.jpg)

## Requisitos

- Tomodachi Life: Living the Dream **1.0.4** (Title ID `010051F0207B2000`)
- Peanuts Native
- Pantalla 19.3:9 (confirmado en S22 Ultra; otros Android con la misma relación probablemente funcionen, sin confirmar)

## Instalación

1. Descarga `Tomodachi-Ultrawide-1.0.4-v16.zip` desde Releases.
2. En Peanuts Native: página del juego › **Mods & Cheats** › **Mods** › **Add** y selecciona el ZIP.
3. Activa el mod y toca **Build with mods**.
4. En Graphics: **Display → Stretch to screen**, resolución **1x**. Funciona en Docked y Handheld.
5. Desactiva cualquier versión anterior del mod antes de construir.

## Notas

- En pantallas 16:9 no aporta nada; en 21:9 haría falta otra versión con anchos distintos.
- No modifica el guardado de fotos en la galería de Android.
- Driver recomendado en S22 Ultra: StevenMXZ Turnip v27.0.0-R4, 1x + generación de frames.

## Créditos

- Mod ultrawide original: [Fl4sh_#9174](https://github.com/Fl4sh9174) — [Ko-fi](https://Ko-fi.com/Fl4sh9174)
- Port a 1.0.4 y adaptación 19.3:9: Hugo / Jonhy, con iteraciones v4–v16 probadas en dispositivo.

## Compatibilidad por relación de aspecto

El mod está diseñado para **19.3:9** y **solo se ha probado en un Galaxy S22 Ultra**. La compatibilidad en otros dispositivos depende principalmente de la proporción de la pantalla, del emulador y de la versión del juego. La siguiente tabla es una estimación, no una garantía:

| Relación de aspecto | Compatibilidad estimada |
|---|---|
| 19.3:9 | 🟢 Ideal |
| 19.5:9 | 🟢 Muy buena |
| 19:9 | 🟢 Muy buena |
| 20:9 | 🟡 Ligera deformación horizontal |
| 18.5:9 | 🟡 Ligera compresión horizontal |
| 21:9 | 🟠 Deformación más evidente |
| 16:9 | 🔴 No recomendado |
| 16:10 (tablets) | 🔴 No recomendado |

### Celulares potencialmente compatibles

**Samsung:** Galaxy S22 / S22+ / S22 Ultra, S23 / S23+ / S23 Ultra, S24 / S24+ / S24 Ultra, S25 / S25+ / S25 Ultra.

**Otras marcas:** Xiaomi 13, 14 y 15; POCO F5, F6 y F7; OnePlus 11, 12 y 13; Google Pixel 7, 8 y 9; algunos modelos de Motorola, Realme y RedMagic.

Estos modelos tienen proporciones cercanas a 19.3:9. El rendimiento y la compatibilidad del emulador dependen de cada dispositivo. Si lo pruebas en otro teléfono, cuéntalo en Issues para actualizar esta lista con datos reales.

## ¿Funciona en Eden?

Muy probablemente sí, pero **no está probado**: lo confirmado es Peanuts Native en Galaxy S22 Ultra. El mod es un `.pchtxt` estándar con estructura `exefs/`, el formato que Eden (fork de Yuzu) usa para sus mods, y parchea el ejecutable del juego, no el emulador. En Eden se instalaría extrayendo la carpeta del mod en `load/010051F0207B2000/` y poniendo **Aspect Ratio → Stretch to Window**, con el juego en 1.0.4. Si lo pruebas en Eden, cuéntalo en Issues para confirmarlo.
