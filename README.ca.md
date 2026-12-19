# J@IPTV

[Castellano](README.md) · [English](README.en.md) · **Català**

Reproductor IPTV per a **Android** (mòbil, tauleta, Android TV i Fire TV) i per a **Windows**.
L'aplicació **no inclou cap contingut**: cada usuari hi introdueix les dades de la seva pròpia llista (Xtream Codes o M3U).

## Baixada

👉 **[Darrera versió](../../releases/latest)**

- **Android**: el fitxer `.apk` (serveix per a mòbil, tauleta i TV).
- **Windows**: el fitxer `-Windows.exe`.

## Instal·lació a Android

1. Baixeu l'`.apk` des del mòbil o la tauleta i obriu-lo.
2. La primera vegada, Android us demanarà permís per instal·lar aplicacions des del navegador (o el gestor de fitxers): activeu-lo i torneu enrere.
3. Si apareix un avís de **Play Protect** («aplicació desconeguda»), toqueu **Més detalls → Instal·la igualment**.
   Surt perquè l'aplicació no és a Google Play, no perquè tingui cap problema.

**Android TV i Fire TV**: instal·leu una aplicació per baixar fitxers (per exemple *Downloader*), permeteu que instal·li aplicacions
i escriviu-hi l'enllaç de la darrera versió. Cal **Android 7.0 o posterior** (a Fire TV, Fire OS 6 o posterior).

## Instal·lació a Windows

1. Abans, instal·leu el **[VLC de 64 bits](https://www.videolan.org/vlc/)** (gratuït): és el que reprodueix el vídeo.
2. Baixeu el `-Windows.exe` i obriu-lo. No demana permisos d'administrador.
3. Si Windows mostra l'avís de l'**SmartScreen**, feu clic a **Més informació → Executa igualment**
   (surt perquè l'instal·lador no està signat).

## Actualitzacions

L'aplicació comprova tota sola, com a molt un cop al dia, si hi ha una versió nova. Si n'hi ha, avisa amb les novetats i podeu
triar **Actualitza**, deixar-ho per a **Més tard** o **Omet aquesta versió**. En actualitzar **no es perd res** (llistes, preferits,
configuració, PIN…). També podeu cercar-ne a mà a *Configuració → Diagnòstic i versió → Cerca actualitzacions*.

## Què fa

- **Llistes** Xtream Codes o M3U/M3U8; es desen a l'aparell, així l'aplicació s'obre a l'instant i s'actualitza tota sola cada dia.
- **TV en directe** amb grups, logotips, programa actual, cercador, **Preferits** amb ordre propi, **Recents**,
  ordenar i amagar grups i canals, previsualització en horitzontal, llista de canals damunt del vídeo, canal anterior,
  número de canal, àudio i subtítols i reconnexió automàtica.
- **Guia de TV** per hores de tots els canals, amb cercador de programes i filtre per franja horària.
- **Pel·lícules i Sèries** amb caràtules, fitxes, Preferits, Recents, **Continua veient** i pas a l'episodi següent.
- **Control parental** amb PIN per bloquejar grups, canals, pel·lícules o sèries.
- Funciona amb el dit, el **comandament** de la tele, el ratolí i el teclat (a Windows).
- En **castellà, anglès i català**.

## Privadesa

- Les dades de la llista (servidor, usuari i contrasenya), els preferits i la configuració **es desen només a l'aparell**.
  L'aplicació no té publicitat, no té comptes propis ni envia estadístiques.
- L'aplicació només es connecta al servidor de la vostra llista i, per saber si hi ha versions noves, baixa el fitxer
  `version.json` d'aquest repositori. Aquesta comprovació **no envia cap dada personal** (GitHub, com qualsevol web, veu l'adreça IP).
- El PIN del control parental no es desa: només una empremta (hash) per comprovar-lo.
