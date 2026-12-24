# Notas de verificación (2026-11-17)

Comprobado en Chromium de escritorio, desde España, una sola hora del día. **No** probado aún en el WebView del Chromecast.

## En la lista (se ven sin cuenta)

| Canal | Reproductor | Notas |
|---|---|---|
| Antena 3, laSexta | Atresplayer, `<video>` blob en página | **Solo con cookies aceptadas** (rechazarlas = muro Premium); el usuario lo decidió el 2026-11-17 y la receta las acepta. Sin cuenta. Hay que pulsar `button[aria-label="Directo"]` en la ficha, ~40 s de pre-roll y luego directo. Sin botón CC. Probado Antena 3; laSexta usa la misma receta, sin probar por separado. |
| Telecinco, Cuatro | Mediaset Infinity, Shaka Player | **Solo con cookies aceptadas** (mismo motivo y decisión). Sin cuenta. Autoplay; el modal «Has preferido rechazar…» desaparece al aceptar. 1 pista `subtitles` oculta de Shaka, sin botón CC identificado. Probado Telecinco; Cuatro sin probar por separado. |
| RTVE 24h | THEOplayer, `<video>` en página | Autoplay con sonido. Sin banner de cookies en la prueba. Comprobar que no es simulcast de La 1. |
| TV3, 3Cat Info, SX3, 33, Esport3 | Bitmovin | Pre-roll de ~60 s. Subtítulos: `select.bmpui-ui-subtitleselectbox` (solo con programa subtitulado). Marcado `x-subs` solo TV3. |
| ETB1, ETB2 | Player propio en etbon.eus | Pre-roll IMA ~35 s. No se ve botón CC. |
| TVG, TVG2 | agalega.gal | Banner Sourcepoint en iframe (se oculta con CSS, no se rechaza). |
| Canal Sur | canalsurmas.es | Pre-roll ~20 s. |
| Telemadrid, La Otra | Brightcove / video.js | Existe `.vjs-subs-caps-button`, sin pistas en la prueba. |
| À Punt | video.js | Sin autoplay: receta con `play`. Pre-roll ~20 s. |
| TPA | video.js | Banner Cookiebot. Autoplay con sonido. |
| La 7 Castilla y León | Clappr | Autoplay. La 8 (provincias): solo León probada; Valladolid dio error de manifiesto. |
| Canal Extremadura | Player propio en canalextremadura.app | Autoplay. |

## Añadidos a mano por el dueño de la lista (2026-11-17, sin verificar por Claude)

Neox, Nova, Mega, Atreseries (Atresplayer: misma receta que Antena 3, aceptan cookies); Factoría de Ficción, Boing, Divinity,
Energy, Be Mad (Mediaset Infinity: misma receta que Telecinco); DMAX, DKISS, TEN, Paramount Network, TRECE, Gol Play,
Real Madrid TV, Squirrel, Veo 7 (webs propias, receta `default`, que rechaza cookies). Si alguno pide aceptar cookies o cuenta,
se hace una vez con el modo cursor (OK en el mando) y queda guardado; si hace falta automatizarlo, receta por dominio en `recipes.json`.
Orden y selección de la lista: son los del dueño, no se reordenan.

### Revisión del 2026-11-19 de «Otros operadores nacionales»

Tras las pruebas en el Chromecast (algunos de estos canales no se veían) se comprobaron las 9 URLs en Chromium de escritorio
(no en el WebView) y sus códigos HTTP con curl. Ninguna de las 9 URLs originales daba el directo tal cual.

| Canal | Resultado | Cambio |
|---|---|---|
| Paramount Network | `paramountnetwork.es` redirige a Pluto TV | Se puso la URL de Pluto (`https://pluto.tv/es/watch/live-tv/29330/`, canal FAST, con anuncios) y después **se eliminó de la lista** (decisión del dueño, 2026-11-19): el canal de TDT habría cedido su frecuencia a Squirrel 2 el 1-ene-2026 (según un resumen de búsqueda de Xataka/Espinof, sin confirmar) |
| TRECE | `trecetv.es` redirige a `cope.es/directos/trece`; el reproductor arranca en modo audio y el vídeo está oculto | URL → `https://www.cope.es/directos/trece` y receta `cope.es` que pulsa el botón «Video» (comprobado: el vídeo pasa a ocupar la pantalla). Los programas «POR TV» (p. ej. la teletienda) salen con la cartela «sin derechos de emisión a través de internet»: es de la propia emisión |
| Real Madrid TV | con `es-es` en minúsculas la web da error; con `es-ES` carga, pero pide cuenta Madridista gratuita | Primero URL `https://www.realmadrid.com/es-ES/real-madrid-tv` con `x-login="1"`; después pasó a **flujo HLS directo** sin cuenta (ver «Flujos HLS directos») |
| Gol Play | `golplay.com` no conecta (sin respuesta); TDTChannels ya no lo lista | **Eliminado de la lista** (decisión del dueño). Si algún día se quiere algo parecido: Replay (`https://replaytv.es/en-directo`, de Mediapro; reproductor Dailymotion que arranca solo), que no es el mismo canal |
| DMAX | `max.com` redirige a `hbomax.com` (404, de pago); `dmax.es` solo tiene VOD | `x-disabled="1"`: sin directo web gratuito |
| DKISS, TEN | 404; sus webs solo tienen guía de programación | `x-disabled="1"`: sin directo web |
| Squirrel | redirección rota (`squirreltv.esdirecto`); su web no tiene directo (ver abajo) | `x-disabled="1"`: sin directo web |
| Veo 7 | `veo7.es/directo` va a la home `veo7.com`; el vídeo que avanza es un promocional | `x-disabled="1"`: sin directo web |

Pluto y Real Madrid TV están sin probar en el Chromecast. Para reactivar un canal desactivado, borra su `x-disabled="1"`.

### TDTChannels (https://www.tdtchannels.com/listas/), 2026-11-19

Su lista (`https://www.tdtchannels.com/lists/tv.json`) trae DMAX, DKISS, Ten, Veo7, Squirrel y Squirrel2 con 0 emisiones
online, y ya no trae Gol Play. Que Telecinco, Cuatro, FDF, Energy, Divinity, Be Mad y Boing también salgan con 0 no significa que no
haya directo: los ven en la web de Mediaset (con cookies aceptadas), solo que su lista no incluye ese tipo de emisión. TDTChannels
solo da enlaces directos `.m3u8`/YouTube; los `.m3u8` se reproducen desde la app 0.3.0 (ver más abajo), los de YouTube no.

**Compatibilidad de formato con TDTChannels (2026-11-30).** Esta lista es M3U extendido normal (`tvg-id`, `tvg-logo`, `group-title`) más los
atributos `x-*`, que otros reproductores ignoran; los `tvg-id` son los de su guía. Su `tv.m3u8` (576 entradas, comprobado hoy) trae lo mismo
más `tvg-name`, 57 líneas `#EXTVLCOPT`, 9 URL `http`, y repite cada canal con varias fuentes (mismo id y nombre); solo 198 de las 576 entradas
llevan `tvg-id`. Su `radio.m3u8` marca las emisoras con `radio="true"` y casi todas sus URL son mp3/aac (solo 150 de 1.050 acaban en `.m3u8`).
La app solo descarga `canales.m3u` y `recipes.json` de su URL base (este repo), así que no carga la lista de TDTChannels directamente, pero
sirve copiar entradas suyas a esta lista. Si algún día se cargase su fichero tal cual, la app 0.5.2 no lo entendería del todo: toma la
primera línea `#EXTM3U` (la de ellos no lleva `url-tvg`: está en la segunda) y se queda sin guía; no entiende `radio="true"` (hay que poner
`x-audio="1"`); descarta las `http`; ignora `#EXTVLCOPT` (referer, user-agent); y no agrupa las fuentes repetidas, con lo que el mismo canal
saldría varias veces en el zapping. Las URL de `stream.ads.ottera.tv` llevan marcadores sin rellenar (`[LMT]`, `[IP]`…): no sirven tal cual.

### Flujos HLS directos (app 0.3.0 o posterior)

Una URL que termina en `.m3u8` se reproduce con el reproductor nativo de Android, sin página web, sin cuenta y sin cookies.

| Canal | Estado |
|---|---|
| Real Madrid TV | **En la lista** (2026-11-19): `https://rmtv.akamaized.net/hls/live/2043153/rmtv-es-web/master.m3u8`. Comprobado con curl: responde 200 sin cuenta ni token, igual con el User-Agent de Android y el de un navegador; lista maestra con 3 calidades (320x180 a 1280x720, H.264 + AAC), segmentos MPEG-TS de 6 s, sin `EXT-X-MAP`. Variante en inglés: `.../2043154/rmtv-en-web/master.m3u8`. Sin probar en el Chromecast |
| La 1, La 2, 24 Horas, Clan, Teledeporte | **En la lista** (2026-11-19): `https://rtvelivestream.rtve.es/rtvesec/<canal>/<canal>_main_dvr.m3u8` (`la1`, `la2`, `24h`, `clan`; Teledeporte: `tdp/tdp_main.m3u8`). Sin cuenta ni token, listas maestras de 3-4 calidades (hasta 720p), segmentos TS. La web de RTVE Play queda como `x-web` de respaldo |
| TRECE | **En la lista**: `https://play.cdn.enetres.net/091DB7AFBD77442B9BA2F141DCC182F5021/021/playlist.m3u8` (1080p, TS); respaldo `x-web` = la web de COPE con su receta. Los programas «POR TV» salen con la cartela de sin derechos de emisión |
| 3Cat Info, SX3, Canal 33, Esport3 | **En la lista**: `directes-tv-es.3catdirectes.cat/live-content/<canal>-hls/master.m3u8` (`canal324`, `super3`, `c33-super3`; Esport3 solo tiene `live-origin/esport3-hls`). TS, hasta 1080p, sin anuncios previos. **TV3 se queda con la web** (tiene `x-subs`: el flujo directo no ofrece subtítulos); su flujo TS existe (`directes3-tv-cat.3catdirectes.cat/live-content/tv3-hls/master.m3u8`) |
| ETB1, ETB2, TVG, TVG2, Canal Sur, Canal Extremadura | **En la lista**: `cdn1.etbon.eus/etb{1,2}/index.m3u8`, `crtvg-europa.flumotion.cloud/playlist_dvr.m3u8` (TVG), `crtvg-tvg2.flumotion.cloud/playlist_dvr.m3u8`, cloudfront de Canal Sur (`CanalSurAndaluciaES.m3u8`) y de Canal Extremadura. Todos TS, 200 sin token (comprobado con curl el 2026-11-19) |
| À Punt | **Se queda con la web**: su flujo (`fastly.live.brightcove.com/.../playlist-hls-dvr.m3u8`) usa fMP4/CMAF (`EXT-X-MAP`, segmentos `.mp4`), que el reproductor nativo de Android reproduce mal, y lleva un JWT en la ruta |
| Telemadrid, La Otra, TPA, La 7 CyL, Aragón TV, Atresmedia, Mediaset | Sin flujo en TDTChannels: se quedan con la web |

### Guía de programación (app 0.4.0 o posterior)

La cabecera de la lista lleva `url-tvg="https://www.tdtchannels.com/epg/TV.xml.gz"` (XMLTV, ~0,6 MB comprimido, 188 canales,
unos 2,5 días; TDTChannels la regenera cada día sobre las 07:00 UTC). El `tvg-id` de cada canal es su id en esa guía
(`La1.TV`, `TDP.TV`, `324.TV`, `13.TV`, `RMTV.TV`, `Bemad.TV`…). Cubre 31 de los 37 canales activos; **no tiene Atresmedia**
(Antena 3, laSexta, Neox, Nova, Mega, Atreseries), que salen sin programa. Comprobado el 2026-11-19 con el analizador real:
400 ms para leer el XML y 97 KB de caché en disco.

Desde la app 0.5.2 el rótulo que sale al cambiar de canal (y con la tecla Info) lleva debajo el programa de ahora y el siguiente, con su
horario en hora local; el siguiente es el primero que empieza después de este momento. Si el canal no está en la guía no sale nada. El
2026-11-30 la guía cubría del 29-nov 23:00 UTC al 3-dic 23:00 UTC en conjunto, y los canales mirados (La 1, Telecinco, Be Mad, La Séptima,
CMM) llegaban hasta el 2-dic, así que hay siguiente casi siempre (en el último programa de la guía solo sale «Ahora»). Sin probar en el Chromecast.

### La Séptima (2026-11-19)

Canal generalista nacional que empezó a emitir el 5-nov-2026. En TDTChannels: web `https://laseptima.com/la-septima-tv-directo/`, id de guía
`LaSeptima.TV` (25 programas) y un solo flujo, de YouTube (`https://www.youtube.com/channel/UCOCGPFW1UqPP9zdol7vEK1A/live`), que esta app no
reproduce como flujo. Su web oficial embebe ese YouTube en un iframe de otro origen (el script no lo puede controlar), y el embed suelto
(`youtube.com/embed/live_stream?channel=…`) da **error 153** (YouTube pide `Referer`). Lo que funciona en Chromium de escritorio es la página
`/channel/<id>/live` de YouTube: la primera vez pasa por `consent.youtube.com` («Rechazar todo») y luego muestra el directo en un `<video>` normal.
Por eso la lista usa esa URL y `recipes.json` tiene una receta `youtube.com` que oculta la interfaz de YouTube (cabecera, controles, comentarios…)
para que solo se vea el vídeo, y que pulsa «Rechazar todo» en el aviso de cookies de YouTube. Comprobado en navegador de escritorio (vídeo a pantalla
completa, sin controles, con sonido); sin probar en el WebView del Chromecast. Si el aviso de YouTube no se rechaza solo, se hace una vez con el modo cursor.

**2026-11-30 (app 0.5.1 o posterior):** en el Chromecast esa página no arrancó: YouTube se queja de que «el navegador no es seguro». Causa probable (no
comprobada en el dispositivo): YouTube redirige a un inicio de sesión de Google, que rechaza los WebView. Desde la 0.5.1, ante una URL de directo o vídeo de
YouTube (`/channel/<UC…>/live`, `/watch?v=`, `/live/<id>`, `youtu.be/<id>` o `/embed/…`) la app no abre la página: carga una propia con el reproductor
incrustado (`/embed/live_stream?channel=<UC…>&autoplay=1&controls=0…`) en un iframe, usando `loadDataWithBaseURL` con origen `https://pepicomalo.github.io/tdt-tv/`;
ese origen es el `Referer` que evita el error 153. La lista no cambia (sigue la URL `/channel/<id>/live`). Comprobado en Chromium de escritorio con una página en
`localhost`: el directo arranca solo, con sonido y sin aviso de cookies ni de inicio de sesión. Sin probar en el WebView. No vale `/@alias/live` (hace falta el id
`UC…` del canal). Con la 0.5.0 o anterior sigue sin funcionar.

### Radio y plataformas (2026-11-23, app 0.5.0 o posterior)

El dueño de la lista cambió Aragón TV por CMM (Castilla-La Mancha Media, flujo HLS de Kaltura, el mismo que da TDTChannels; responde 200) en el propio
repositorio. Su entrada lleva `tvg-id="CMM"`, pero el id de la guía es `CMM.TV` (sin ese id no muestra programa), y `x-login="1"` no hace nada en un flujo
directo; sin `x-web` no hay página a la que volver. No se tocó: es edición del dueño.

**Radio** (`group-title="Radio"`, `x-audio="1"`). Flujos de las propias emisoras, sacados de la API abierta de radio-browser.info y comprobados con
`curl` (todos `https`, `audio/mpeg`, 200):

| Emisora | URL | Notas |
|---|---|---|
| Rock FM | `https://rockfm-cope-rrcast.flumotion.com/cope/rockfm.mp3` | Icecast de COPE, 128 kbps. Existe también HLS (`rockfm-cope.flumotion.com/playlist.m3u8`, AAC 64) |
| Kiss FM | `https://bbkissfm.kissfmradio.cires21.com/bbkissfm.mp3` | 56 kbps. Redirige 3 veces (gestor de anuncios, token `wmsAuthSign` por petición) hasta un Icecast en el puerto 8443; el token se genera en cada petición, así que la URL fija vale |
| Los 40 Classic | `https://playerservices.streamtheworld.com/api/livestream-redirect/LOS40_CLASSIC.mp3` | Redirige a un servidor de StreamTheWorld (el número cambia), 128 kbps |

Sin guía de programación (la de TDTChannels es de TV). Sin probar en el Chromecast: lo más dudoso son las 3 redirecciones de Kiss FM con el reproductor de Android.

**Plataformas** (`group-title="Plataformas"`, `x-login="1"`, `x-recipe="plataforma"`). Son las webs, no directos; la receta `plataforma` quita la pantalla
completa forzada y el autoplay, que en Netflix habría subido el sonido de los vídeos de portada. Cargadas en Chromium de escritorio:

| Plataforma | URL | Qué se ve |
|---|---|---|
| HBO Max | `https://www.hbomax.com/es/es` | `max.com` redirige aquí; aviso de cookies |
| Netflix | `https://www.netflix.com/browse` | sin sesión pasa a `/es/login?nextpage=…browse`: formulario de correo y contraseña (con reCAPTCHA) |
| Prime Video | `https://www.primevideo.com/` | redirige a `/offers/nonprimehomepage`; aviso de cookies de Amazon |
| Disney+ | `https://www.disneyplus.com/es-es` | portada con «Iniciar sesión» |

Sin probar: el inicio de sesión con el cursor, y sobre todo la reproducción (Widevine en el WebView del Chromecast; Netflix y otras plataformas pueden
rechazar el WebView o limitar la calidad). Las apps oficiales de cada plataforma suelen estar ya instaladas en el Chromecast y serían más fiables.

### DIGI TV (2026-12-24, app 0.6.0 o posterior)

Añadida al final de la lista, en «Plataformas». DIGI TV **no tiene reproductor web** (su web solo ofrece las apps; en marzo de 2026 la
operadora confirmó que tampoco se ve en ordenador), así que la entrada lleva `x-app="ro.digionline.tv"` (la app oficial de Google Play que
enlaza digimobil.es/tv). En la app 0.6.0 sale una pantalla con el nombre y con OK se abre DIGI TV (o Google Play si no está instalada);
al hacer zapping no se abre sola. Las versiones anteriores muestran la página comercial de la URL. Hace falta ser cliente de DIGI TV;
según DIGI, hasta 5 dispositivos registrados y 4 a la vez. En Google Play hay quejas de canales «no disponible» en el Chromecast.
Sin probar en el Chromecast.

### Revisión de la lista (2026-12-24, desde el PC)

Comprobadas las 45 URL activas (solo respuesta del servidor; las webs no se probaron reproduciendo, salvo CMM):

- **CMM:** el flujo de Kaltura daba 404 y TDTChannels ya no lista ninguno. Cambiado a la web `https://www.cmmplay.es/live/469/Television`
  con la receta `cmmplay.es` (deja a pantalla completa el `iframe` del reproductor; sirve también en versiones anteriores de la app).
  Probado en Chromium de escritorio: arranca solo, sin cuenta (por eso se quitó `x-login`). El flujo directo de su reproductor lleva un
  token que caduca, así que no se puede poner en la lista.
- **Real Madrid TV:** la lista maestra en español responde, pero su única calidad (1080p) da 404; la inglesa (`.../2043154/rmtv-en-web/`)
  va bien. Puede ser un fallo temporal suyo: no se ha cambiado.
- El resto responde.

### Squirrel y Squirrel 2

Son dos canales de TDT de Squirrel Media: Squirrel (cine; `squirreltv.es`) y Squirrel 2 o «Squirreldos» (ficción; `squirrel2.tv`).
Los dos tienen una página `live.php`, pero el enlace «EN DIRECTO» del menú está comentado en el HTML y la página no lleva
reproductor: no hay directo web. Squirrel+ (`squirrelplus.com`) es una plataforma gratuita de cine y series bajo demanda con registro
opcional, sin canales en directo en su portada. En TDTChannels, ambos con 0 emisiones. Se ven por TDT y por operadores.

## Con cuenta gratuita (`x-login`, app 0.2.0 o posterior)

**Desde la 0.4.0 los canales de RTVE (La 1, La 2, 24 Horas, Clan, Teledeporte) van por flujo HLS directo y no necesitan cuenta**;
solo piden cuenta si cae a la web (`x-web`). Aragón TV era el único con cuenta de verdad (el 2026-11-23 el dueño lo sustituyó por CMM en la lista). Los tres textos siguientes
describen la web: La 1, La 2, Teledeporte, Clan (RTVE, `login_advice`) y Aragón TV (aragonplay.es). Están en la lista; la primera vez hay que
iniciar sesión con OK (modo cursor y teclado) y la sesión queda guardada. Sin probar en el Chromecast: no se sabe aún si el
formulario de acceso funciona con el cursor, si el directo arranca solo tras iniciar sesión, ni cuánto dura la sesión.

## Fuera de la lista
- **Reproductor en iframe cruzado o sin autoplay:** TV Canaria (RTVC, iframe codev8 + Sourcepoint), IB3 (YouTube tras pulsar play), CMM TV (iframe Mangomolo), 7RM (los scripts del reproductor esperan un evento de ratón real).
- **Más canales de Atresmedia y Mediaset** (Neox, Nova, Mega, Atreseries, FDF, Divinity, Energy, BeMad, Boing): mismas plataformas y misma receta; sin añadir ni probar todavía.
- **Navarra TV:** mostraba pantalla de desconexión; reprobar a otra hora.
- **13TV:** sin directo web a la hora de la prueba (Teletienda); solo ciertos programas son «por TV y online».

## Pendiente de probar en el Chromecast

Autoplay con sonido en WebView, tamaño real del viewport, DRM, pre-rolls, y que `ccJs` de 3Cat active subtítulos en un programa subtitulado.
