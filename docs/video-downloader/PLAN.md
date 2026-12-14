# App Android de descarga de vídeos (Instagram / TikTok) — documento de traspaso

> Documento vivo. Si abres un hilo nuevo, pásale este fichero a Claude y continúa desde
> **"Estado actual"** y **"Preguntas abiertas"**.

## 1. Objetivo
App Android propia que descargue vídeos de Instagram y TikTok **sin publicidad ni esperas**
(las de la Play Store — p. ej. "VideoDownloader" — meten anuncios a pantalla completa y banners
antes de descargar).

## 2. Riesgos (leer antes de nada)
1. **Ya existe lo que quieres, gratis y sin anuncios.** Seal y YTDLnis son apps de código abierto
   (F-Droid / GitHub Releases) que hacen exactamente esto con yt-dlp. Hay que tener claro
   *por qué* hacer una propia (aprender, control total, UX mínima…) o simplemente instalar una.
2. **Google Play.** Las políticas de Play penalizan apps que descargan contenido de terceros
   violando sus términos; estas apps se retiran con frecuencia. Para uso personal → instalar el
   APK directamente (sideload), sin problema.
3. **Términos de servicio de Instagram/TikTok.** Descargar contenido ajeno vulnera sus ToS y puede
   vulnerar derechos de autor si se redistribuye. Uso personal = riesgo bajo; publicarla = riesgo alto.
4. **Mantenimiento.** Instagram y TikTok cambian sus APIs internas cada pocas semanas. Cualquier
   extractor propio se rompe. Por eso la opción sensata es apoyarse en **yt-dlp**, que tiene una
   comunidad grande arreglándolo, y poder **actualizarlo desde la app** sin recompilar.
5. **Instagram exige login** para muchos posts/reels (sobre todo cuentas privadas e historias).
   Habrá que pasar cookies de sesión → tema de seguridad (guardarlas cifradas).
6. **Entorno de compilación.** En el contenedor cloud de Claude **no se puede instalar el Android SDK**
   (el host `dl.google.com` está bloqueado por la red). Opciones: compilar en **GitHub Actions**
   (recomendado: APK como artefacto descargable), en tu PC con Android Studio, o permitir ese host.

## 3. Proyectos de referencia en GitHub
| Repo | Qué es | Licencia | Uso para nosotros |
|---|---|---|---|
| `yt-dlp/yt-dlp` | Motor de descarga (Python), extractores de IG/TikTok y +1000 sitios | Unlicense | El "cerebro" |
| `yausername/youtubedl-android` | Empaqueta Python + yt-dlp + ffmpeg para Android, API Kotlin/Java | GPL-3.0 | Librería base |
| `JunkFood02/Seal` | App completa Kotlin + Jetpack Compose sobre youtubedl-android | GPL-3.0 | Referencia de arquitectura / fork |
| `deniscerri/ytdlnis` | App completa, más funciones (colas, cortes, formatos) | GPL-3.0 | Referencia secundaria |

Implicación de licencia: si usamos youtubedl-android y **distribuimos** el APK, la app debe ser GPL-3
(código abierto). Para uso propio no importa.

## 4. Enfoques posibles
- **A. Fork de Seal** recortado y con tu marca. Rápido (días), pero heredas mucho código que no es tuyo.
- **B. App propia mínima + `youtubedl-android`** ⭐ *recomendado si el objetivo es tener algo tuyo*.
  Kotlin + Compose, 2-3 pantallas, yt-dlp actualizable en caliente. APK ~30-40 MB (arm64).
- **C. App propia con extractores escritos a mano** (OkHttp + parseo de JSON/HTML). APK ligero,
  pero se rompe constantemente. **Descartado** salvo que el tamaño del APK sea crítico.
- **D. Servidor propio con yt-dlp + app cliente fina.** Requiere VPS; tiene sentido solo si
  quieres usarlo desde varios dispositivos o desde web.

## 5. Diseño propuesto (enfoque B, pendiente de validar)
- **Entrada:** "Compartir" desde Instagram/TikTok → la app aparece en el menú (intent `ACTION_SEND`)
  y descarga directamente. Alternativa: pegar enlace (lee el portapapeles al abrir).
- **Descarga:** `WorkManager` + servicio en primer plano con notificación de progreso.
- **Guardado:** `MediaStore` → carpeta `Movies/<NombreApp>` (visible en la galería, sin permisos extra en Android 10+).
- **Pantallas:** Inicio (pegar/descargar), Historial (lista + reproducir/compartir/borrar), Ajustes
  (calidad, sin marca de agua TikTok, cookies IG, actualizar yt-dlp).
- **Stack:** Kotlin, Jetpack Compose, Material 3, WorkManager, Room (historial), minSdk 24.
- **Sin** anuncios, analíticas ni red salvo la de descarga.

### 5.1 Login de Instagram
- Pantalla de login = `WebView` con instagram.com. Al detectar sesión, se leen las cookies con
  `CookieManager`, se convierten a formato Netscape (`cookies.txt`) y se guardan **cifradas**
  (Android Keystore / `EncryptedFile`) en almacenamiento privado de la app.
- En cada descarga se descifran a un fichero temporal, se pasa `--cookies` a yt-dlp y se borra.
- Botón "Cerrar sesión" que borra cookies y la caché de la WebView.
- Riesgo de bloqueo con 3-5 descargas/mes: despreciable. Instagram no publica límites; los problemas
  conocidos aparecen con ráfagas (decenas o cientos seguidas) o patrones automatizados. Medida
  barata: una descarga cada vez, nunca en bucle, y reutilizar el mismo User-Agent que la WebView.

### 5.2 Menú de descarga (al compartir o pulsar Descargar)
Hoja inferior con:
- **Vídeo · mejor calidad** (opción por defecto, un toque)
- **Vídeo · elegir calidad…** → lista de los formatos que devuelve yt-dlp (`-F`) para ese enlace
- **Solo audio · M4A** → pista original sin recodificar (rápido, sin pérdida)
- **Solo audio · MP3** → `-x --audio-format mp3` con ffmpeg (incluido en youtubedl-android)
La app recuerda la última opción elegida.

## 6. Fases
1. **Decisiones** (este documento, sección 8) ← *estamos aquí*
2. Spike: proyecto Gradle mínimo que descarga 1 enlace de TikTok con youtubedl-android (CI en GitHub Actions)
3. MVP: compartir/pegar → descargar → galería + notificación
4. Instagram con cookies/login
5. Historial, ajustes, actualización de yt-dlp
6. Pulido: icono, tema, pruebas en tu móvil, release firmada

## 7. Reparto en agentes (Haiku / Sonnet)
Valoración: **no merece la pena al principio.**
- La investigación es pequeña: los 4 repos de referencia ya están identificados; leerlos es 1 sesión.
- "Compilar" no es trabajo de un modelo: es `./gradlew assembleDebug`, y aquí no hay SDK (ver riesgo 6).
- Cada subagente arranca sin contexto y lo vuelve a reconstruir: más coste, más incoherencias.
- **Cuándo sí:** en la fase 5, tareas independientes en paralelo (p. ej. pantalla de historial vs.
  ajustes) o un agente Haiku para revisar periódicamente issues de yt-dlp sobre IG/TikTok.

## 8. Preguntas abiertas
- [x] ¿Uso personal o publicar? → **Solo personal (sideload)**
- [x] ¿Por qué propia? → **Sin anuncios y más simple que Seal**
- [x] Código → repo privado nuevo `bajar-android`
- [x] Compilar → GitHub Actions
- [ ] Fotos y carruseles de IG
- [x] ¿Audio? → **Sí: menú para elegir calidad y opción "solo audio"**
- [x] ¿Instagram con login? → **Sí, con login** (uso real: 3-5 descargas/mes)
- [x] Lenguaje/UI → Kotlin + Compose (decisión de Claude, no objetada)

## 9. Registro de decisiones
| Fecha | Decisión | Motivo |
|---|---|---|
| 2026-12-14 | Basarse en yt-dlp, no en extractores propios | IG/TikTok cambian a menudo; yt-dlp se mantiene solo |
| 2026-12-14 | Uso personal, sideload, sin Play Store | Respuesta de Diego; elimina riesgos 2 y 3 y la obligación GPL de publicar código |
| 2026-12-14 | Instagram con login vía WebView + cookies cifradas | Respuesta de Diego |
| 2026-12-14 | Menú de calidad + solo audio en hoja inferior | Respuesta de Diego |
| 2026-12-14 | Audio en M4A y MP3 | Respuesta de Diego |
| 2026-12-14 | Estilo visual: B + fondo de A + azul petróleo (variante D) | Elección de Diego sobre las maquetas |
| 2026-12-14 | Repo privado `bajar-android` + GitHub Actions | Elección de Diego. Claude no puede crear repos desde esta sesión (403): lo crea Diego |
| 2026-12-14 | Enfoque B (app propia mínima + youtubedl-android) | "Más simple que Seal" → poca UI, sin fork |

## 10. Estado actual
Fase 1. Decidido: uso personal, enfoque B, login IG, menú de calidad/audio. Audio M4A+MP3. Maquetas de 3 estilos publicadas (A claro, B oscuro, C bloques): https://claude.ai/artifact/NHcD4fxs17NictpT5R4BUF — **elegido: variante D** (estructura y tipografía de B, fondo claro de A, acento **azul petróleo #0E5A6B** con texto blanco). Después: repo nuevo + GitHub Actions. Nombre "Bajar" provisional.

Diseño escrito: `docs/superpowers/specs/2026-12-14-bajar-android-design.md` (pendiente de aprobación). Siguiente: Diego crea el repo y lo conecta; después plan de implementación.
