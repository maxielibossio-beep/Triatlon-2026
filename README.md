# Ares-01 — Robot Triatlón 2026

Documentación técnica y de desarrollo del robot Ares-01.

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| [Diseño 3D](Diseño%203D/) | Modelos 3D del chasis y piezas mecánicas |
| [Hardware](Hardware/) | Diseño de PCB, esquemáticos y huellas (KiCad) |
| [Librerias](Librerias/) | Librerías de componentes y diseño utilizadas |
| [Software](Software/) | Código fuente del ESP32 y configuración |

## Apéndices del documento
- **Apéndice A — Datasheets y especificaciones técnicas**: Detallado en el documento principal.
- **Apéndice B — Documentación del hardware**: Esquemáticos y PCB en la carpeta `Hardware/`.
- **Apéndice C — Documentación del software**: Código fuente en `Software/` y librerías en `Librerias/`.

## Entorno de desarrollo
- **IDE:** Arduino IDE
- **Placa:** Starware ESP32 WROOM-32 (38 pines, Type-C, CP2102)
- **Librerías:** Ver carpeta `Librerias/`

## Reproducción
1. Clonar el repositorio.
2. Abrir los archivos de `Software/` en Arduino IDE.
3. Seleccionar la placa "ESP32 Dev Module".
4. Cargar el código al microcontrolador.
5. Montar el hardware siguiendo los esquemáticos de `Hardware/`. 
