# Titan Audio Converter 1.0.0

**Tu audio. Tu formato. Tus reglas.**

Titan Audio Converter convierte, recorta y extrae audio de vídeos en Windows. Es freeware de código cerrado para uso personal y profesional, sin anuncios, suscripciones ni límite temporal. El procesamiento es local.

![Titan Audio Converter](images/app_banner.png)

## Uso

1. Extrae el ZIP completo.
2. Abre **Abrir Titan Audio Converter.cmd**. Si falta el runtime, el iniciador te ofrece abrir la página del [Visual C++ Redistributable v14 x64 oficial](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist). Instálalo y vuelve a abrir el iniciador.
3. Si FFmpeg no está disponible, elige una carpeta, importa el ZIP oficial o autoriza la descarga verificada en el asistente.
4. Pulsa **Usar este motor**. Añade archivos, selecciona el modo y el formato y exporta. La ruta se guarda localmente y puedes volver a **Ajustes → Configurar FFmpeg**.

![Asistente inicial de FFmpeg](images/configuracion.png)

Windows 10 y 11 x64 son las plataformas objetivo. El ejecutable sin firma puede mostrar un aviso de reputación. Compara el SHA-256 del ZIP con `SHA256SUMS.txt`.

![Editor con un fragmento sintético seleccionado](images/editor.png)

La descarga oficial se publicará en la página de Releases cuando se cierre el acceso público a las fuentes de terceros. Formatos probados con el motor indicado: MP3, WAV, OGG Vorbis, FLAC, M4A, AAC, Opus, AIFF y WMA.

## Licencias, fuentes y contacto

- [Borrador bilingüe de licencia de uso](LICENSE.txt)
- [Avisos de terceros](THIRD_PARTY_NOTICES.md) y [fuentes y sustitución de bibliotecas](SOURCES.md)
- [Historial de versiones](CHANGELOG.md)
- Soporte y errores: titankodelabs@gmail.com. Incluye la versión y pasos reproducibles con archivos sintéticos.

