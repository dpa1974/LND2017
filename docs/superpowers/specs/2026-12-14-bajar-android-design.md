# Bajar — app Android personal para descargar vídeos de Instagram y TikTok

Estado: **pendiente de aprobación de Diego** · 2026-12-14
Contexto completo y registro de decisiones: `docs/video-downloader/PLAN.md`.
Maquetas: https://claude.ai/artifact/NHcD4fxs17NictpT5R4BUF (tablero D).

## Intención
Las apps de la Play Store meten publicidad invasiva y esperas antes de descargar.
Diego quiere una app **solo para él**, sin anuncios, **más simple que Seal**, con buena
apariencia visual. Uso real: 3-5 descargas al mes.

## Objetivos
- Descargar vídeos de TikTok (sin marca de agua) e Instagram (reels/posts, también de
  cuentas privadas que sigue e historias, usando su sesión).
- Dos entradas: "Compartir → Bajar" desde la app de origen y pegar enlace en la app.
- Menú por descarga: vídeo mejor calidad (por defecto), vídeo elegir calidad,
  solo audio M4A, solo audio MP3. Recordar la última opción.
- Guardar en la galería (`Movies/Bajar`), progreso en notificación.
- Historial con filtros Todo / Vídeos / Audio, compartir y borrar.
- Actualizar el motor yt-dlp desde la app sin reinstalar.

## No-objetivos
- Publicar en Play Store / F-Droid. Otras plataformas (YouTube, X…) aunque yt-dlp las soporte
  funcionarán "de regalo" pero no se prueban. Descargas masivas, colas, programación.
- Fotos y carruseles de Instagram: fuera del MVP (pendiente de decidir más adelante).

## Anti-objetivos (fracaso aunque "funcione")
- Cualquier anuncio, analítica, rastreo o red que no sea la descarga.
- Una UI con aspecto tosco o más pantallas/opciones que las de las maquetas.
- Guardar la sesión de Instagram sin cifrar.

## Restricciones
- Sideload; GPL-3 de youtubedl-android aceptable (uso privado).
- Compilación en **GitHub Actions** (el entorno cloud de Claude no puede descargar el Android SDK),
  APK de depuración firmado con clave de debug como artefacto descargable.
- Repo privado nuevo `bajar-android` en la cuenta de Diego.

## Enfoques considerados
| Enfoque | Compromiso | Decisión |
|---|---|---|
| A. Fork de Seal | Rápido pero hereda mucha complejidad que Diego no quiere | Descartado |
| **B. App propia mínima + `youtubedl-android` (yt-dlp + ffmpeg embebidos)** | APK ~30-40 MB arm64; extractores mantenidos por la comunidad | **Elegido** |
| C. Extractores propios (OkHttp) | APK ligero, se rompe cada pocas semanas | Descartado |
| D. Servidor propio con yt-dlp | Requiere VPS | Descartado |

## Lo decidido sobre el cómo
- Kotlin + Jetpack Compose + Material 3. minSdk 24, solo `arm64-v8a`.
- `youtubedl-android` (library + ffmpeg) para descarga, formatos (`-F`), audio (`-x`).
- Login IG: `WebView` en instagram.com → cookies de `CookieManager` → `cookies.txt` (Netscape)
  cifrado con Android Keystore; se descifra a temporal por descarga y se borra.
  Mismo User-Agent que la WebView. Una descarga a la vez.
- Descarga en `WorkManager` con servicio en primer plano y notificación de progreso.
- Guardado vía `MediaStore` (`Movies/Bajar`, audio en `Music/Bajar`).
- Historial en Room.
- Diseño (tablero D): fondo `#F4F5F7`, superficies blancas, borde `#E3E6EC`, texto `#15171C`,
  secundario `#5B6170`, **acento azul petróleo `#0E5A6B`** con texto blanco, tono suave `#D8EAEE`;
  títulos Space Grotesk, cuerpo Inter; botones píldora, esquinas 20 dp, sin sombras.
- Pantallas: Inicio, hoja de descarga, Descargas, Ajustes y cuenta (+ WebView de login).

## Lo que queda al criterio del implementador
- Estructura de paquetes, nombres de clases, inyección de dependencias (o ninguna).
- Icono de la app (provisional, sobrio, en azul petróleo).
- Mensajes de error concretos (sin red, enlace no válido, sesión caducada).
