# Aviso de componentes de terceros

Titan Audio Converter utiliza **Qt y Qt for Python 6.8.3 (LGPL-3.0-only)**, **FFmpeg CLI y FFprobe (LGPL-3.0-or-later)** y **las DLL de FFmpeg 7.1 del backend de Qt Multimedia (LGPL-2.1-or-later)**. Las licencias, inventario de binarios, referencias de fuente y procedimiento de sustitución están en `licenses/` del portable y en `third_party/release-notices/` del proyecto.

| Componente redistribuido | Procedencia y licencia |
| --- | --- |
| Qt Core, Gui, Widgets, Network, Multimedia, MultimediaWidgets, SVG y plugins seleccionados | Wheels PySide6 Essentials y Addons 6.8.3. Opción LGPL-3.0-only para los módulos Qt empleados. Los componentes embebidos conservan sus propios avisos en el catálogo upstream incluido. |
| PySide6 y Shiboken | Wheels 6.8.3. Opción LGPLv3. |
| FFmpeg CLI, FFprobe y siete DLL (solo paquete con motor incluido) | FFmpeg-Builds x64 compartido, `n9.1-34-g0cad0744d7-20261213`. LGPL-3.0-or-later según configuración y licencia de la distribución. Incluye bibliotecas de terceros enlazadas dentro de las DLL. |
| Backend FFmpeg de Qt Multimedia | Cinco DLL 7.1, compilación MSVC compartida. LGPL-2.1-or-later según `avutil_license()`. |
| CPython 3.12.10 | Runtime y extensiones de python.org bajo PSF y respectivos avisos. Recetas de CPython identifican bzip2 1.0.8, libffi 3.4.4, xz 5.2.5 y OpenSSL 3.0.16. OpenSSL conserva su licencia Apache-2.0 y sus avisos. |
| Microsoft Visual C++ Runtime | Requisito externo. Instala el [redistribuible oficial v14 x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist). El paquete de Titan Audio Converter no contiene esas DLL. |
| PyInstaller 6.12.0 | Bootloader integrado en el EXE. GPLv2 con excepción de empaquetado y archivos bajo Apache-2.0 según upstream. |
| Gráficos | Recursos oficiales entregados por TitanKode Labs e iconos propios. |

**Freeware de código cerrado.** Consulta la licencia de uso `LICENSE.txt`. El paquete con motor incluido requiere cerrar antes de publicar las fuentes y avisos de las dependencias estáticas de FFmpeg-Builds. La variante con motor externo contiene las DLL de escucha de Qt, mientras que FFmpeg y FFprobe para conversión los obtiene el usuario. Antes de publicar, habilita el acceso a las fuentes correspondientes de los componentes cubiertos que redistribuya el paquete elegido.

