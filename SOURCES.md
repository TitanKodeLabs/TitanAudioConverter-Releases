# Fuentes de terceros · Titan Audio Converter 1.0.0

El programa es freeware de código cerrado. Esta página describe el código fuente de bibliotecas de terceros.

| Biblioteca | Archivo de fuente preparado para la publicación y origen |
| --- | --- |
| Qt Core, Gui, Widgets, Network y plugins de Qt Base | `qtbase-6.8.3.tar.gz` · [Qt Base 6.8.3](https://github.com/qt/qtbase/tree/v6.8.3) |
| Qt Multimedia | `qtmultimedia-6.8.3.tar.gz` · [Qt Multimedia 6.8.3](https://github.com/qt/qtmultimedia/tree/v6.8.3) |
| Qt SVG | `qtsvg-6.8.3.tar.gz` · [Qt SVG 6.8.3](https://github.com/qt/qtsvg/tree/v6.8.3) |
| Qt Image Formats | `qtimageformats-6.8.3.tar.gz` · [Qt Image Formats 6.8.3](https://github.com/qt/qtimageformats/tree/v6.8.3) |
| PySide6 y Shiboken | `pyside-setup-6.8.3.tar.xz` · [Qt for Python 6.8.3](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.8.3-src/) |
| FFmpeg 7.1 del backend de Qt | `qt-ffmpeg-n7.1.tar.gz` · [FFmpeg n7.1](https://github.com/FFmpeg/FFmpeg/archive/refs/tags/n7.1.tar.gz). Receta: [Qt 6.8.3 para Windows](https://github.com/qt/qt5/blob/v6.8.3/coin/provisioning/common/windows/install-ffmpeg.ps1) y [opciones](https://github.com/qt/qt5/blob/v6.8.3/coin/provisioning/common/shared/ffmpeg_config_options.txt). |
| CPython | [CPython 3.12.10](https://www.python.org/downloads/release/python-31210/) y [receta de Windows](https://github.com/python/cpython/blob/v3.12.10/PCbuild/get_externals.bat) |

Las descargas del lanzamiento todavía no están publicadas. Al habilitarlas, enlazar los archivos fuente y `SHA256SUMS-SOURCES.txt` desde el mismo lanzamiento que ofrezca el ZIP. Adjuntar las dos piezas de la receta FFmpeg de Qt indicadas en la tabla. El backend usa 7.1 y su fuente fijada coincide con el SHA-1 de la receta de Qt. La variante ExternalFFmpeg no redistribuye los ejecutables CLI ni las DLL de conversión de FFmpeg-Builds.

## Sustitución de bibliotecas LGPL

Cierra la aplicación y trabaja sobre una copia extraída. Usa bibliotecas x64 con la ABI compatible y conserva los nombres de archivo. Qt y PySide6 están en `_internal/PySide6`, sus plugins en `_internal/PySide6/plugins` y Shiboken en `_internal/shiboken6`. Las cinco DLL de FFmpeg 7.1 usadas para escucha están en `_internal/PySide6`. Mantén las versiones mayores de sus DLL al sustituir el conjunto. Para el motor CLI externo, el asistente permite seleccionar otra carpeta o preparar el ZIP verificado. La ruta se guarda localmente. El directorio `third_party/ffmpeg` al lado del ejecutable sigue siendo válido. El archivo `licenses/README.md` del ZIP incluye las referencias y detalles adicionales.

La licencia de uso preserva los derechos aplicables para modificar, sustituir y depurar bibliotecas de terceros.
