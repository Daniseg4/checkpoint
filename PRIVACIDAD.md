# Política de privacidad de Checkpoint

Última actualización: 3 de diciembre de 2026

## Quién es el responsable

- Responsable: Daniseg4 (GitHub)
- Contacto: https://github.com/Daniseg4/checkpoint/issues

Checkpoint es una aplicación gratuita para Windows que copia automáticamente los guardados de tus juegos. Está diseñada para funcionar **íntegramente en tu equipo**.

## En resumen

- No hay cuentas, ni anuncios, ni telemetría, ni analíticas.
- Tus datos no se envían a nosotros ni a terceros.
- Las únicas conexiones a Internet son opcionales y se describen más abajo.

## Qué datos trata la aplicación (todos locales)

| Dato | Para qué sirve | Dónde se guarda |
|---|---|---|
| Lista de juegos detectados o añadidos por ti | Saber qué copiar | `%APPDATA%\Checkpoint` |
| Copias de tus guardados (archivos .zip y `meta.json`) | Poder restaurar versiones anteriores | La carpeta de copias que elijas (por defecto `OneDrive\Checkpoint` o `Documentos\Checkpoint`) |
| Ajustes de la aplicación | Recordar tus preferencias | `%APPDATA%\Checkpoint` |
| Historial de actividad (copias, restauraciones, avisos) | Mostrarte qué ha pasado | `%APPDATA%\Checkpoint` |
| Carpetas de guardado aprendidas y tus respuestas a las preguntas de la app | No volver a preguntarte lo mismo | `%APPDATA%\Checkpoint` |
| Archivos temporales de copia | Copiar con el juego abierto | `%LOCALAPPDATA%\Checkpoint` (se mueven o borran al terminar) |
| Portadas y fondos de tus juegos (copias en caché) | Mostrar la Biblioteca | `%LOCALAPPDATA%\Checkpoint\art` |
| Tiempo jugado y última partida (sesiones vistas por la app; también se leen, sin modificarlos, los datos locales de Steam y el tiempo que guardan los emuladores de Switch) | Mostrar horas y última sesión en la Biblioteca | `%APPDATA%\Checkpoint` |
| Tiempo jugado medido por Checkpoint en ports, juegos sin tienda y juegos de emulador (inicio y fin de cada sesión, y el nombre del juego). Los juegos de Steam no lo escriben: su tiempo es el de Steam | Que tus horas viajen con tus copias a la nube y a otro PC | `tiempo-de-juego.json` dentro de la carpeta de cada juego en tu carpeta de copias (y `%APPDATA%\Checkpoint\state.db`) |
| Tu clave de SteamGridDB, si la añades | Pedir portadas a SteamGridDB en tu nombre | `%APPDATA%\Checkpoint`, cifrada con la protección de datos de Windows (solo tu usuario en este equipo puede descifrarla) |
| Listas de logros de tus juegos, qué logros tienes y cuándo, su rareza y la última comprobación | Mostrar los logros en la ficha de cada juego y en la pestaña "Logros", y avisarte solo de los nuevos | `%APPDATA%\Checkpoint\state.db` |
| Iconos de los logros (copias en caché) | Dibujar cada logro | `%LOCALAPPDATA%\Checkpoint\art\achievements` |
| Logros que marcas a mano ("Lo tengo") y los que desmarcas, con su fecha | Recordarlos y que viajen con tus copias a otro PC | `%APPDATA%\Checkpoint\state.db` y `logros-manuales.json` dentro de la carpeta de cada juego en tu carpeta de copias |
| Huellas de tus ROM (un número calculado a partir del archivo, con su tamaño y fecha) | No volver a leer la ROM entera si no ha cambiado | `%APPDATA%\Checkpoint\state.db` |
| Tus claves de Steam Web API, RetroAchievements (con tu nombre de usuario) y OpenXBL, si las añades | Pedir tus logros a cada servicio en tu nombre | `%APPDATA%\Checkpoint`, cifradas con la protección de datos de Windows. La aplicación nunca vuelve a mostrarlas: solo indica si hay una clave guardada |

Checkpoint no envía estos datos fuera de tu equipo. Los guardados pueden contener datos personales (por ejemplo, un nombre de perfil dentro de un juego); permanecen en tu equipo y en la carpeta que elijas.

## Conexiones de red

Checkpoint solo se conecta a Internet en estos casos, y todos se pueden desactivar en Ajustes:

1. **Base de datos de juegos** (interruptor "Usar base de datos de PCGamingWiki/Ludusavi", activado por defecto). Descarga la base de datos pública de Ludusavi/PCGamingWiki desde `raw.githubusercontent.com` (GitHub) en el primer arranque; después la vuelve a consultar como mucho una vez por semana y solo la descarga de nuevo si ha cambiado. Sin ella la aplicación sigue funcionando.
2. **Comprobación de actualizaciones** (interruptor "Buscar actualizaciones automáticamente", activado por defecto). Como mucho una vez cada 24 horas, nunca mientras juegas, consulta en GitHub Releases (`github.com`) un pequeño archivo con el número de la última versión. Si hay una nueva, te avisa; la descarga del instalador solo ocurre si pulsas "Instalar y reiniciar".

3. **Portadas de la Biblioteca** (interruptor "Descargar portadas que falten", en Ajustes → Portadas, activado por defecto). Si un juego no tiene portada en tu equipo, Checkpoint la descarga del CDN público de Steam (`cdn.cloudflare.steamstatic.com`), pidiendo la imagen por el número de aplicación de Steam del juego. Las portadas que Steam ya guarda en tu equipo se usan sin conexión. Nunca se descarga nada mientras juegas. Se guardan en `%LOCALAPPDATA%\Checkpoint\art`.
   - **libretro-thumbnails** (mismo interruptor "Descargar portadas que falten"; sin clave). Para juegos de consola —los de un emulador o un port de PC como Ship of Harkinian o ReLink— que no tienen portada en Steam, Checkpoint usa el conjunto público de miniaturas de libretro (el de RetroArch). Primero descarga, una vez por consola y como mucho cada 7 días, la lista de imágenes de esa consola (`thumbnails.libretro.com` o, si ese servidor no la ofrece, la réplica del mismo conjunto en GitHub: `api.github.com` y `raw.githubusercontent.com`, solo los repositorios `libretro-thumbnails`). El nombre del juego se busca en esa lista **en tu equipo**; después solo se pide la imagen elegida, así que **lo único que viaja es el nombre del juego** (el nombre de archivo de su portada). Solo HTTPS, imágenes de como mucho 5 MB y solo si el servidor dice que son imágenes. Si ninguna fuente tiene la portada, la ficha del juego ofrece "Elegir portada" para que pongas una tuya.
   - **titledb** (mismo interruptor "Descargar portadas que falten"; sin clave). Para los juegos de Switch de un emulador (yuzu, Eden, Ryujinx…) que no tienen portada, Checkpoint usa titledb (`github.com/blawar/titledb`, licencia MIT), una base de datos pública de la eShop mantenida por la comunidad. Solo si hay algún juego de Switch sin portada descarga un archivo regional (`US.en.json` o, si no existe, `GB.en.json`; unos 90 MB) desde `raw.githubusercontent.com` (solo la ruta `blawar/titledb`). Lo lee sin guardarlo entero y se queda, **en tu equipo**, con un índice pequeño (id de título → nombre e imágenes). Solo vuelve a consultarlo si aparece un juego que no está en ese índice y han pasado al menos 7 días; la consulta es condicional, así que si el archivo no ha cambiado no se descarga de nuevo. Después pide la portada (el icono cuadrado) y el fondo (el banner) de ese juego a la CDN de imágenes de la eShop (`img-eshop.cdn.nintendo.net`). **Solo se descargan datos públicos: no se envía nada de tus juegos ni de tus partidas**, solo las URL públicas de esas imágenes. Solo HTTPS, imágenes de como mucho 5 MB y solo si el servidor dice que son imágenes; nunca mientras juegas. Las imágenes pertenecen a sus propietarios y solo se muestran como portadas en tu Biblioteca.
4. **SteamGridDB** (solo si tú añades tu propia clave de API en Ajustes → Portadas; sin clave no hay ninguna conexión con SteamGridDB). Para juegos que no están en Steam, o cuyo arte no está en su CDN, Checkpoint pide portadas a la API oficial de SteamGridDB (`www.steamgriddb.com`) y descarga la imagen de su servidor de imágenes (`*.steamgriddb.com`). En esas peticiones viajan tu clave (solo a la API, nunca al servidor de imágenes) y el número de Steam o el nombre del juego que se busca. Al guardar la clave se hace una única petición para comprobar que es válida. La clave se guarda cifrada y puedes borrarla cuando quieras. SteamGridDB trata esos datos según su propia política de privacidad.

5. **Rutas de guardado en PCGamingWiki** (mismo interruptor "Usar base de datos de PCGamingWiki/Ludusavi"). Solo para juegos que no están en la base de datos de juegos (los que aparecen como "aprendiendo"), Checkpoint consulta la API pública de PCGamingWiki (`www.pcgamingwiki.com`) para saber dónde guarda ese juego sus partidas. En cada consulta viaja solo el número de Steam del juego o su nombre; nunca rutas de tu equipo ni tu lista de juegos completa. Como mucho una petición cada 2 segundos, nunca mientras juegas, y el resultado se recuerda en tu equipo (7 días, o 1 día si no se encontró nada). Las rutas encontradas solo añaden carpetas candidatas, que pasan el mismo filtro de guardados; nunca se borra ni se sobrescribe nada.

6. **Logros** (interruptor "Buscar logros en internet", en Ajustes → Logros, activado por defecto). Si lo desactivas, los logros no usan la red en absoluto: solo se muestran las listas que ya están en tu equipo. Las claves que guardes entonces no se comprueban hasta que lo actives. Reglas comunes a todas las conexiones de logros:
   - **Nunca con un juego abierto.** Se consulta al cerrar un juego de ese servicio y, como mucho, una vez cada 6 horas; también cuando pulsas "Comprobar ahora".
   - Solo HTTPS y solo los servidores de esta lista. Si un servidor intenta redirigir a otro sitio, la petición se descarta.
   - Ritmo propio: como mucho una petición por segundo a cada servicio, y una pausa larga si el servicio pide esperar.
   - Cada clave solo viaja al servicio que la emitió. Nunca se escribe en el registro de la aplicación ni en los mensajes de error.
   - Las tres claves son **opcionales** y las consigues tú en cada servicio. Checkpoint no incluye ninguna clave propia y nunca te pide contraseñas.

   Conexiones, y qué viaja en cada una:
   - **Steam Web API (`api.steampowered.com`).** Sin clave: solo el número de Steam del juego (AppID), para saber qué porcentaje de jugadores tiene cada logro. Con tu clave de Steam Web API, además: tu clave, para descargar la lista oficial de logros de juegos cuyos datos de Steam no están en tu equipo (por ejemplo, una copia de otra tienda); y, solo en juegos de Steam, el identificador de la cuenta de Steam de este PC, para leer tus desbloqueos. Al guardar la clave se hace una petición para comprobar que es válida.
   - **Imágenes de Steam (`cdn.akamai.steamstatic.com`, `cdn.fastly.steamstatic.com`).** Iconos de los logros, pedidos por su dirección pública. No viaja ningún dato tuyo.
   - **RetroAchievements (`retroachievements.org`).** Solo si añades tu usuario y tu clave web de RetroAchievements. Viajan tu usuario y tu clave, el número de la consola (para descargar la lista de juegos reconocidos de esa consola) y el número del juego en RetroAchievements (para leer su lista y tu progreso). La huella de tu ROM se calcula en tu equipo y se compara en tu equipo con esa lista: **ni la ROM ni su huella se envían**. Al guardar la cuenta se hace una petición para comprobarla. RetroAchievements trata esos datos según su propia política de privacidad.
   - **Imágenes de RetroAchievements (`media.retroachievements.org`).** Iconos de los logros. No viaja ningún dato tuyo.
   - **OpenXBL (`xbl.io`).** Solo si añades tu clave de OpenXBL, un servicio independiente que da acceso a los datos de Xbox. Viajan tu clave (en una cabecera, nunca en la dirección), tu identificador de Xbox (el propio servicio lo devuelve a partir de la clave) y el número del juego en Xbox. Checkpoint se limita a 100 peticiones por hora. OpenXBL trata esos datos según su propia política de privacidad.
   - **Imágenes de Xbox (`images-eds-ssl.xboxlive.com`, `store-images.s-microsoft.com`).** Iconos de los logros de Xbox. No viaja ningún dato tuyo.
   - **PCGamingWiki (`www.pcgamingwiki.com`).** Solo con "Buscar logros en internet" y "Usar base de datos de PCGamingWiki/Ludusavi" activados. Para un juego de fuera de Steam cuyo número de Steam no está en tu equipo ni en la base de datos de juegos, se busca su ficha por el **nombre** del juego para leer ese número. Como mucho una vez cada 7 días por juego.

   Los logros solo se leen: Checkpoint nunca desbloquea ni escribe ningún logro en ningún servicio.

Todas estas conexiones usan solo HTTPS. Ninguna otra función usa la red.

En estas conexiones no se envía tu lista de juegos completa: todo se pide juego a juego, por su número o por su nombre. Los únicos datos tuyos que viajan son los de las conexiones de logros descritas arriba (tus claves, tu usuario de RetroAchievements y el identificador de tu cuenta de Steam o de Xbox), solo al servicio correspondiente y solo si tú has añadido la clave. Solo viaja lo que lleva cualquier petición HTTP: tu dirección IP, la fecha y hora y el identificador de la aplicación (`User-Agent: Checkpoint/<versión> (+https://github.com/Daniseg4/checkpoint)`). El servicio que responde (GitHub, Steam, SteamGridDB, libretro, la CDN de la eShop de Nintendo, PCGamingWiki, RetroAchievements, OpenXBL o Microsoft) puede registrar esos datos según su propia política de privacidad.

## Archivos de tu equipo que se leen sin modificarlos

Para los logros, Checkpoint lee estos archivos **solo en modo lectura**: nunca los cambia, nunca los borra y nunca los envía a Internet. Tampoco toca los procesos ni la memoria de los juegos.

| Archivo | Para qué | Cómo desactivarlo |
|---|---|---|
| Datos de logros que Steam guarda en tu PC (`Steam\appcache\stats`) y la cuenta de Steam usada más recientemente (`Steam\config\loginusers.vdf`) | Lista oficial de logros y tus desbloqueos, sin conexión | No tiene interruptor propio: se lee en tu PC y no sale de él. "Cambiar fuente" en la ficha elige qué lista se muestra |
| Archivos locales de logros que ya existan en el PC: en la carpeta de un juego de fuera de Steam, el archivo con su número de Steam (`steam_appid.txt`), la lista de logros (`steam_settings\achievements.json`) y sus iconos, y los desbloqueos que guardan algunas copias en la carpeta del juego o en `%APPDATA%` | Asociar el juego a su lista oficial de Steam y marcar los logros que consigues en esas copias. Los iconos se copian a la caché de iconos de Checkpoint; los desbloqueos también viajan con la copia de los guardados del juego | Interruptor "Leer archivos locales de logros" |
| Listas de juegos de RetroArch (`playlists\*.lpl`) y las ROM de tus juegos de emulador, para calcular su huella (los archivos comprimidos no se leen) | Reconocer el juego en RetroAchievements | No añadir la cuenta de RetroAchievements o desactivar "Buscar logros en internet" |
| Configuración de RetroArch, PCSX2 y DuckStation: **solo el nombre de usuario** de RetroAchievements | Proponerte tu usuario al añadir la cuenta | Es solo una sugerencia: puedes borrarla o escribir otro. Los tokens y contraseñas que guardan los emuladores **nunca se leen** |
| Configuración de los juegos de Xbox (`MicrosoftGame.config`): el número del juego | Asociar el juego a su lista de Xbox | Se lee al detectar el juego, como el resto de su configuración. Sin clave de OpenXBL no sale del PC |
| Base de datos de GOG Galaxy (`%ProgramData%\GOG.com\Galaxy\storage\galaxy-2.0.db`), experimental | Intentar leer los logros de GOG. Se copia a una carpeta temporal de Checkpoint y se abre esa copia en solo lectura; el original nunca se abre y la copia se borra al terminar | Interruptor "GOG (experimental)", desactivado por defecto |

Para el tiempo de juego, también **solo en modo lectura**:

| Qué | Para qué |
|---|---|
| Tiempo que guardan los propios emuladores de Switch: `play_time\*.bin` de yuzu, Eden, suyu, sudachi, citron y torzu, y `games\<juego>\gui\metadata.json` de Ryujinx | Mostrar las horas de cada juego de Switch por separado |
| Mientras un emulador está abierto, el **título de sus propias ventanas** (por ejemplo «Ryujinx … Super Mario Odyssey …»), cada 5 segundos, con las funciones de ventanas de Windows (`EnumWindows` y `GetWindowTextW`) | Saber qué juego tiene abierto el emulador para contarle el tiempo. Solo las ventanas del emulador, solo mientras se ejecuta; no se abre el proceso ni se lee su memoria. El título no se guarda ni se envía a ningún sitio: solo se compara con los nombres de tus juegos |

Otros interruptores de Ajustes → Logros: "Avisar al desbloquear un logro" (avisos de Windows en tu PC, sin red) y "Mostrar logros ocultos".

## Modo TV

El modo TV (se abre con `checkpoint.exe --tv`, por ejemplo desde Apollo) **no envía nada a Internet y no guarda datos nuevos sobre ti**. Solo lee el modo de pantalla de Windows (resolución, frecuencia y tamaño del televisor) para ajustar el tamaño de la interfaz, y, si lo permites en Ajustes → Modo TV, baja la resolución del PC de forma temporal mientras juegas. Ese cambio no se guarda en Windows: al cerrar el juego o salir del modo TV se vuelve a la resolución de antes. Los sonidos se generan en tu equipo. Las opciones de Ajustes → Modo TV se guardan en tu `settings.json`, como el resto.

Mientras el modo TV está abierto y no hay un juego en marcha, su ventana se queda siempre encima y, si otra aplicación le quita el foco, lo recupera. Para eso Checkpoint solo mira qué tipo de ventana está en primer plano y si es suya (no abre ni lee ningún otro programa). Nunca se lo quita al menú Inicio, al Administrador de tareas, a los avisos de Windows ni a las ventanas de permisos (UAC).

**Botón Xbox y Game Bar.** La opción "Que el botón Xbox no abra la Game Bar mientras uso el modo TV" está desactivada por defecto. Si la activas, al entrar en el modo TV Checkpoint cambia un único valor del registro de tu usuario de Windows: `HKCU\Software\Microsoft\GameBar\UseNexusForGameBarEnabled` (lo pone a 0). Antes de cambiarlo guarda en su base de datos local el valor que tenía (o que no existía). Al salir del modo TV, al cerrar Checkpoint o, si se cerró de golpe, la próxima vez que arranque, lo deja exactamente como estaba (o lo borra si no existía). Nunca toca otros valores ni el registro del equipo (HKLM).

## Carpetas en la nube de terceros

Si eliges como carpeta de copias una carpeta sincronizada por OneDrive, Google Drive, Dropbox u otro servicio, esa sincronización la hace el cliente de ese servicio, no Checkpoint. Esas empresas tratarán los archivos según sus propias condiciones. Checkpoint no accede a tus cuentas ni a tus credenciales.

## Contraseñas y credenciales

Checkpoint nunca te pide contraseñas de Steam, Epic, Xbox, GOG, RetroAchievements ni de ninguna tienda o servicio. Las claves de API opcionales (SteamGridDB, Steam Web API, RetroAchievements y OpenXBL) las consigues tú en cada servicio, se guardan cifradas y puedes borrarlas cuando quieras en Ajustes.

## Tus derechos

Como todos los datos están en tu equipo, tú los controlas:

- **Acceso y portabilidad:** puedes abrir las carpetas indicadas arriba o usar "Exportar" para obtener todas tus copias en un .zip.
- **Rectificación y supresión:** puedes borrar copias, juegos o el historial desde la aplicación, o eliminar las carpetas directamente. En Ajustes → Logros puedes borrar tus claves, y en cada ficha desmarcar cualquier logro marcado a mano. Para borrarlo todo: desinstala Checkpoint y elimina `%APPDATA%\Checkpoint`, `%LOCALAPPDATA%\Checkpoint` y tu carpeta de copias (incluidos los archivos `logros-manuales.json` y `tiempo-de-juego.json`).
- **Oposición y limitación:** desactiva las conexiones opcionales en Ajustes.
- Como no tratamos tus datos en nuestros servidores, no tenemos datos tuyos que consultar o borrar. Si tienes dudas, escribe al contacto indicado arriba. También puedes reclamar ante tu autoridad de protección de datos (en España, la AEPD: www.aepd.es).

## Menores

Checkpoint no recoge datos de nadie, tampoco de menores. Si un menor lo usa, todo permanece en su propio equipo.

## Cambios en esta política

Si cambia algo relevante (por ejemplo, una nueva conexión de red), actualizaremos este documento y la fecha de arriba. Las conexiones nuevas serán opcionales y desactivables.
