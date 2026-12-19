# J@IPTV

**Castellano** · [English](README.en.md) · [Català](README.ca.md)

Reproductor IPTV para **Android** (móvil, tablet, Android TV y Fire TV) y para **Windows**.
La app **no incluye ningún contenido**: cada usuario introduce los datos de su propia lista (Xtream Codes o M3U).

## Descarga

👉 **[Última versión](../../releases/latest)**

- **Android**: el archivo `.apk` (sirve para móvil, tablet y TV).
- **Windows**: el archivo `-Windows.exe`.

## Instalación en Android

1. Descarga el `.apk` desde el móvil o la tablet y ábrelo.
2. La primera vez, Android pedirá permiso para instalar apps desde el navegador (o el gestor de archivos): actívalo y vuelve atrás.
3. Si aparece un aviso de **Play Protect** («app desconocida»), pulsa **Más detalles → Instalar de todas formas**.
   Sale porque la app no está en Google Play, no porque tenga ningún problema.

**Android TV y Fire TV**: instala una app para descargar archivos (por ejemplo *Downloader*), permite que instale apps
y escribe en ella el enlace de la última versión. Hace falta **Android 7.0 o superior** (en Fire TV, Fire OS 6 o superior).

## Instalación en Windows

1. Instala antes **[VLC de 64 bits](https://www.videolan.org/vlc/)** (gratis): es el que reproduce el vídeo.
2. Descarga el `-Windows.exe` y ábrelo. No pide permisos de administrador.
3. Si Windows muestra el aviso de **SmartScreen**, pulsa **Más información → Ejecutar de todas formas**
   (sale porque el instalador no está firmado).

## Actualizaciones

La app comprueba sola, como mucho una vez al día, si hay una versión nueva. Si la hay, avisa con las novedades y se puede
**Actualizar**, dejarlo para **Más tarde** u **Omitir esta versión**. Al actualizar **no se pierde nada** (listas, favoritos,
ajustes, PIN…). También se puede buscar a mano en *Ajustes → Diagnóstico y versión → Buscar actualizaciones*.

## Qué hace

- **Listas** Xtream Codes o M3U/M3U8; se guardan en el aparato, así la app abre al instante y se actualiza sola cada día.
- **TV en directo** con grupos, logos, programa actual, buscador, **Favoritos** con orden propio, **Recientes**,
  ordenar y ocultar grupos y canales, vista previa en horizontal, lista de canales encima del vídeo, canal anterior,
  número de canal, audio y subtítulos y reconexión automática.
- **Guía de TV** por horas de todos los canales, con buscador de programas y filtro por franja horaria.
- **Películas y Series** con carátulas, fichas, Favoritos, Recientes, **Continuar viendo** y paso al episodio siguiente.
- **Control parental** con PIN para bloquear grupos, canales, películas o series.
- Funciona con dedo, **mando** de la tele, ratón y teclado (en Windows).
- En **castellano, inglés y catalán**.

## Privacidad

- Los datos de la lista (servidor, usuario y contraseña), los favoritos y los ajustes **se guardan solo en el aparato**.
  La app no tiene publicidad, no tiene cuentas propias ni envía estadísticas.
- La app solo se conecta al servidor de tu lista y, para saber si hay versiones nuevas, descarga el archivo
  `version.json` de este repositorio. Esa comprobación **no envía ningún dato personal** (GitHub, como cualquier web, ve la dirección IP).
- El PIN del control parental no se guarda: solo una huella (hash) para comprobarlo.
