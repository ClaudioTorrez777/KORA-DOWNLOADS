# Kora

**Kora** es un reproductor de música desarrollado por **Kallix Studio**, como parte de la familia de productos de Kallix.

Diseñado para ofrecer una experiencia de reproducción enfocada en **audio Hi-Fi**, con compatibilidad con **DAC externos** en dispositivos móviles y una interfaz limpia, intuitiva y cuidada.

## Descargar

**Última versión: `v1.7.0`**

[![Descargar APK](https://img.shields.io/badge/Descargar-APK-2ea44f?style=for-the-badge\&logo=android\&logoColor=white)](https://github.com/ClaudioTorrez777/KORA-DOWNLOADS/releases/latest)   Da click aqui


[Ver todas las versiones](https://github.com/ClaudioTorrez777/KORA-DOWNLOADS/releases)
## Características

* 🎧 Reproducción de audio Hi-Fi
* 🔌 Compatibilidad con DAC externos
* 🎵 Biblioteca de canciones, álbumes, artistas y géneros
* 📁 Exploración de música por carpetas
* 📋 Creación de playlists
* 🎚️ Ecualizador
* 🖼️ Búsqueda de portadas en línea
* 🎤 Visualización de letras
* 📊 Canciones más escuchadas de la semana
* 🏷️ Normalización de géneros para una clasificación más sencilla
* 📱 Widgets de pantalla de inicio
* 🎛️ Controles multimedia desde pantalla de bloqueo y notificaciones
* 🎨 Interfaz limpia e intuitiva

## Versiones

### `v1.7.0`

* 🦀 Nuevo motor de sonido en Rust: Kora ahora decodifica y procesa el audio con un motor propio, más preciso y eficiente, pensado para música de alta calidad.
* 🎚️ Audio en alta resolución sin recortes: los archivos de 24 bits ya no se reducen a 16 bits durante la reproducción.
* 🔗 Reproducción sin cortes: las canciones con la misma frecuencia de muestreo pasan de una a otra sin silencio entre ellas, ideal para álbumes en vivo y conceptuales.
* 💿 Soporte para DSD: los archivos DSD ahora se reproducen, convertidos a PCM.
* 🎛️ Ecualizador nuevo: ajusta el sonido moviendo puntos sobre una curva, con un perfil distinto para cada salida de audio (bocina, audífonos con cable o Bluetooth).
* 🎧 Perfiles de AutoEq: importa ajustes de ecualización hechos para tu modelo de audífonos.
* 💾 El ecualizador recuerda tus ajustes: los ajustes personalizados ya no se pierden al reiniciar la app.
* 🏷️ Indicador «Directo» correcto: solo aparece cuando el audio llega sin procesar, no cuando el ecualizador está encendido.
* 🔊 Volumen parejo: iguala el volumen por canción o por álbum para no subir y bajar el volumen a cada rato. Se activa en Ajustes y viene apagado.
* 〰️ Barra de progreso con forma de onda: elige en Ajustes entre la barra clásica o una que dibuja el volumen de la canción, para ver dónde está el estribillo o el solo y saltar ahí.
* ⚡ Biblioteca al instante: tu música aparece en cuanto abres Kora, y después solo se leen los archivos nuevos o cambiados, sin volver a escanear todo.
* 🚫 Sin audios de WhatsApp: las notas de voz y los archivos .opus de WhatsApp ya no aparecen en tu biblioteca.
* 📜 Barra de desplazamiento rápido: arrastra la barrita de la derecha para moverte por listas largas, con una etiqueta que muestra la letra, el año, la duración o la fecha según el orden elegido.
* 📱 Requiere Android 8 o superior.
* 🧪 Más pruebas automáticas: 103 pruebas de la app y 10 nuevas del motor en Rust, 113 en total.

### `v1.6.4`

* 🧩 Nuevo Inicio en mosaico: la pantalla de Inicio se rediseñó con un diseño de mosaico más visual para explorar tu música.
* 🔲 Accesos de "Tu música" en 2×2: en el teléfono, los 4 botones van en una cuadrícula con el ícono al lado, el número y la etiqueta completos. En horizontal y tablet se apilan en una columna, sin texto cortado.
* 🎨 Fondo con el color de la portada: el reproductor toma el tono de la portada en ambos modos. En oscuro se ve intenso y profundo; en claro, vivo y saturado, con rojos que ya no tiran a naranja.
* 🌗 Mejor contraste: el texto se elige según el fondo para que siempre se lea bien, y la portada se separa con una sombra sutil cuando su color se parece al fondo.
* 🖼️ Portada más grande: la carátula ocupa más espacio y se redujo el hueco vacío entre la portada y el título.
* 📏 Título con espacio fijo de dos líneas: los nombres largos ya no se cortan, y el artista, álbum y formato quedan siempre a la misma altura, justo encima de la barra de progreso. Los controles nunca se mueven al cambiar de canción.
* ❤️ Favorito relleno: al marcar una canción como favorita, el corazón ahora se rellena en lugar de cambiar solo el contorno.
* 🏷️ Canciones multigénero: una canción con varios géneros (por ejemplo "Rock; Pop") ahora aparece en cada uno de ellos, y el filtro por género la encuentra en cualquiera. Los géneros múltiples de los archivos FLAC ahora se leen completos.
* 👆 Reproductor que sigue tu dedo: al abrir o cerrar el reproductor desde el mini reproductor, el panel continúa a la misma velocidad del gesto al soltar, la portada ya no se adelanta al panel al arrastrar y cerrar con un toque responde al instante.
* ✨ Nuevo ícono de la app: la K de Kora más grande, con ondas de sonido concéntricas de fondo. Incluye ícono adaptativo y versión monocromática para los íconos temáticos de Android.
* 🚀 Arranque más rápido: se quitó el logo de la pantalla de carga. Ahora Kora usa la pantalla de inicio estándar de Android, con el ícono sobre fondo oscuro, y entra directo sin la espera mínima que había antes.
* 🧪 Más pruebas automáticas: se alcanzó un total de 100 pruebas.

### `v1.5.0`
* ❤️ Favoritos en la barra de navegación: la barra ahora muestra Inicio, Biblioteca, Playlists y Favoritos para acceder a tus canciones favoritas con un solo toque.
* ⚙️ Nuevo acceso a Ajustes: Ajustes se abre desde el ícono de engranaje en Inicio, que reemplaza al antiguo ícono de tres rayas.
* 🔃 Ordenar Favoritos: ahora puedes ordenar tus favoritos por fecha en que los agregaste (más recientes o más antiguos), nombre (A → Z o Z → A), artista, álbum o duración.
* 🔎 Búsqueda en Favoritos: encuentra rápidamente una canción por su nombre, artista o álbum.
* 📋 Búsqueda y orden en playlists: cada playlist ahora tiene su propio buscador y puede ordenarse por nombre, artista, álbum o duración, sin perder tu orden personalizado.
* ✋  Reordenamiento seguro: arrastrar canciones dentro de una playlist solo está disponible en "Orden de la playlist", para evitar cambios accidentales mientras buscas u ordenas.
* 💾 La cola se conserva: las canciones agregadas con "Añadir a la cola" o "Reproducir a continuación" ahora se guardan y se mantienen al volver a abrir la aplicación.
* ⚡  Animaciones a 60 fps: en teléfonos de gama media, las transiciones entre pantallas, la apertura del reproductor y los paneles inferiores ahora se sienten mucho más fluidos.
* ▶️ Reproductor más fluido: la pantalla de reproducción consume menos recursos mientras suena una canción, y el título y el artista ya no se desplazan al cambiar de pista.
* 🔄 Rotación de pantalla más suave: al girar el dispositivo, la interfaz cambia con un fundido, sin el efecto de zoom.
* 🧪 Más pruebas automáticas: se agregaron 5 nuevas pruebas, alcanzando un total de 91 pruebas.

### `v1.4.0`

* 🎤 **Letras en línea sincronizadas:** Kora ahora busca automáticamente las letras de las canciones mediante LRCLIB y las descarga en segundo plano.
* 💾 **Letras disponibles sin conexión:** las letras descargadas se guardan en el dispositivo para poder consultarlas posteriormente sin internet.
* 🎶 **Modo karaoke:** las letras sincronizadas avanzan automáticamente con la canción, resaltando la línea actual y permitiendo tocar cualquier línea para saltar a ese momento.
* 📝 **Letras sin sincronizar:** cuando una letra no tiene tiempos, Kora muestra el texto completo e indica que no está sincronizado.
* 🔎 **Búsquedas más precisas:** Kora selecciona la versión de la letra más cercana a la duración de la canción para reducir desfases entre la letra y el audio.
* ⚙️ **Control de letras en línea:** se agregó la opción **Letras en línea** en `Ajustes › Biblioteca`, activada por defecto. Al desactivarla, Kora conserva las letras que ya fueron descargadas.
* 📡 **Mejor gestión de búsquedas:** Kora evita realizar búsquedas innecesarias al cambiar rápidamente de canción y controla las consultas para reducir problemas con el servidor.
* 🎨 **Nueva identidad visual:** incorporación del logo oficial de Kora en la aplicación.
* 🚀 **Nueva pantalla de carga:** ahora Kora muestra un único logo oficial sobre un fondo oscuro, con una entrada suave y sin el destello blanco inicial de Android.
* 📱 **Barra lateral renovada:** en pantallas angostas y orientación horizontal, la barra lateral ahora utiliza el símbolo oficial de Kora en SVG.
* ▶️ **Cambios de canción más confiables:** el reproductor ahora notifica correctamente a toda la aplicación cuando cambia de canción.
* 🧪 **Más pruebas automáticas:** se agregaron **25 nuevas pruebas**, alcanzando un total de **86 pruebas**.

[Descargar v1.4.0](https://github.com/ClaudioTorrez777/KORA-DOWNLOADS/releases/tag/1.4.0)


### `v1.3.0`

* 📁 **Nueva forma de agregar música:** ahora puedes elegir entre una búsqueda inteligente o seleccionar manualmente una carpeta.
* 📱 **Búsqueda inteligente:** Kora puede buscar automáticamente tu música en carpetas como Música, WhatsApp, Telegram, Quick Share y Descargas.
* 💾 **Mejor soporte para almacenamiento externo:** la búsqueda de música también funciona con tarjetas SD compatibles.
* ⚡ **Animaciones más rápidas:** la navegación por la aplicación ahora se siente más rápida y fluida.
* 🎨 **Mejoras en los colores de las portadas:** los colores extraídos de las carátulas ahora son más intensos y consistentes entre el tema claro y oscuro.
* 🏠 **Configuración de música simplificada:** la selección de carpetas ahora funciona de la misma manera desde el inicio y desde Ajustes.
* 🐛 **Correcciones y mejoras de estabilidad:** se corrigieron problemas relacionados con carpetas duplicadas y con la configuración inicial de la biblioteca.

[Descargar v1.3.0](https://github.com/ClaudioTorrez777/KORA-DOWNLOADS/releases/tag/1.3.0)


### `v1.2.0`

* 📱 Incorporación de widgets de pantalla de inicio en cuatro tamaños:

  * `2×2` — Carátula.
  * `4×1` — Reproductor compacto.
  * `4×2` — Reproductor.
  * `4×3` — Panel para tablets.
* 🎛️ Los widgets permiten controlar la sesión multimedia y continúan funcionando con la aplicación cerrada.
* ⏱️ Barra de progreso arrastrable desde la pantalla de bloqueo y las notificaciones, mostrando correctamente la duración de la pista.
* 🔀 Mejoras en el control de **aleatorio** y adición de un **botón para cerrar** el panel multimedia.
* 📊 Mejora del contador de reproducciones: una canción se registra después de **10 segundos de reproducción**, o a la mitad de su duración si es más corta.
* 🎵 Evita que cambiar rápidamente de canción incremente incorrectamente el ranking de reproducciones.
* ▶️ Corrección del reproductor: la expansión del reproductor ya no se queda congelada durante la animación.
* 🖼️ Mejoras en la vista de artista: la carátula ocupa correctamente la cabecera y el degradado termina en su borde inferior.

[Descargar v1.2.0](https://github.com/ClaudioTorrez777/KORA-DOWNLOADS/releases/tag/1.2.0)

### `v1.1.0`

* 🎨 Mejoras visuales y de interfaz.
* 📊 Incorporación de las canciones más escuchadas durante la semana.
* 🏷️ Mejoras en la normalización de géneros para facilitar su clasificación y búsqueda.

[Descargar v1.1.0](https://github.com/ClaudioTorrez777/KORA-DOWNLOADS/releases/tag/1.1.0)

### `v1.0.0`

* 🎵 Biblioteca de canciones, álbumes, artistas y géneros.
* 📁 Exploración de música por carpetas.
* 📋 Creación de playlists.
* 🎚️ Ecualizador.
* 🖼️ Búsqueda de portadas en línea cuando no están disponibles.
* 🎤 Visualización de letras de canciones.

> Esta versión ya no se encuentra disponible para su descarga.

---

### Kallix Studio

Kora es un producto desarrollado y mantenido por **Kallix Studio**, formando parte de su familia de soluciones de software.

<p align="center">
  © Kallix Studio | Desarrollador ClaudioTorrez777
</p>
