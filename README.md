# Video 3DS

Convierte MP4 a formatos para Nintendo 3DS.

## Compilar
1. Abre esta carpeta en Android Studio y espera la sincronización (necesita internet).
2. Conecta tu teléfono (Android 10+, 64 bits) con depuración USB y pulsa Run.
3. Para generar el APK: Build > Build APK(s).

Sin PC potente: sube la carpeta a un repositorio de GitHub (incluida `.github`);
en la pestaña Actions se genera el APK descargable.

## Copiar a la 3DS
- Cámara: copia los `HNI_XXXX.AVI` desde Descargas/3DS a `DCIM/100NIN03/` en la SD
  (si tienes otra carpeta `xxxNIN03`, usa esa). No repitas números existentes.
  Ábrelos en la Cámara de Nintendo 3DS y sube el deslizador 3D.
- Video Player for 3DS (requiere homebrew): copia el `.mkv` a la SD y activa
  Settings > LCD > Screen mode > 3D.

## Formato usado
| | Cámara | Reproductor |
|---|---|---|
| Contenedor | AVI | MKV |
| Video | MJPEG 400x240 (opcional 480x240), 20 fps | MPEG-4 400x240, 24 fps |
| 3D | 2 pistas (izq., der.) | SBS en una pista |
| Audio | IMA ADPCM 32 kHz estéreo | AAC 44,1 kHz |
| Máximo | 10 min por archivo (se divide solo) | - |

Licencia: FFmpegKit "min" es LGPL-3.0; respétala si distribuyes la app.
