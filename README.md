<p align="center"><img src="MedioPlayer-logo.png" alt="MedioPlayer" width="300"></p>

<h1 align="center">MedioPlayer</h1>

<p align="center"><b>TV LG webOS · Android · Windows · Linux</b><br>
<a href="https://github.com/medioman-ita/MedioPlayer/releases/latest">⬇️ Scarica / Download — versione / version 1.0.8</a><br>
<a href="#donazioni--donate">❤️ Sostieni il progetto / Support the project</a></p>

---

## 🇮🇹 Italiano

**MedioPlayer** è un lettore multimediale gratuito e senza pubblicità per **TV LG webOS**, **Android** (telefoni, tablet e TV), **PC Windows** e **Linux**. Stessa interfaccia su tutti i dispositivi, pensata per telecomando, mouse e touch.

### Scarica
| File | Dispositivo |
|---|---|
| `MedioPlayer-1.0.8-webOS.ipk` | TV LG webOS (Homebrew Channel o Developer Mode) |
| `MedioPlayer-1.0.8.apk` | Android 5.0 o successivo |
| `MedioPlayer-Setup-1.0.8.exe` | Windows 10/11 a 64 bit |
| `MedioPlayer-1.0.8-linux-x86_64.AppImage` | Linux a 64 bit (qualsiasi distribuzione) |
| `MedioPlayer-1.0.8-linux-amd64.deb` | Ubuntu, Debian, Linux Mint |

### Funzioni
**Sorgenti**
- Server **DLNA / UPnP** trovati automaticamente in rete locale
- **Memoria interna e USB** (Android, Windows e Linux; non sulle TV LG): memoria del telefono, scheda SD e **memorie USB OTG**, dischi, cartelle e chiavette del PC
- **Jellyfin**, **Emby**, **Plex** (con ripresa dal punto in cui avevi lasciato) e **WebDAV** (NAS, Nextcloud…)
- **Flussi di rete**: URL HTTP/HTTPS, HLS (.m3u8), DASH (.mpd), playlist .m3u e .pls
- **IP TV**: liste di canali M3U/M3U8 con gruppi, loghi e **Canali preferiti**; legge HLS e MPEG-TS e le intestazioni richieste dalle liste (User-Agent, Referer)
- **Cambio canale con i tasti numerici** (anche a più cifre) nelle liste e durante la visione; i numeri premuti compaiono in alto a destra
- **Canali preferiti con il loro numero**: scrivendolo il canale parte da qualsiasi punto, anche durante un file
- **Canale precedente e successivo** mentre guardi: frecce **◀ ▶** del telecomando o della tastiera quando i comandi non sono a schermo; su Android trascinando il dito in orizzontale. Compaiono numero e nome del canale. Sulle TV LG anche con la **rotellina** del telecomando
- **Tastierino numerico a schermo** in tutte le versioni: "Vai al canale numero…" nella lista dei canali e pulsante **123** mentre guardi un canale. Il canale parte da solo dopo 0,8 secondi, senza premere OK; utile anche con i telecomandi LG senza numeri

**Riproduzione**
- "**Continua a guardare**" con ripresa dal punto interrotto, le stesse tracce audio e sottotitoli scelte prima, e passaggio automatico al file successivo della cartella da qualsiasi fonte
- Coda di riproduzione, ripeti (uno / tutti), casuale, velocità da 0,5x a 2x, timer di spegnimento, salto a un punto preciso
- **Formato immagine** (Originale, Stira, 16:9, 4:3, Adatta allo schermo, Riempi lo schermo) che resta salvato per tutti i video, anche in 4K
- Tracce audio multiple; sul PC anche audio **Dolby Digital (AC3), Dolby Digital Plus (E-AC3), DTS, TrueHD, MP2, WMA, ALAC** e altri, convertito al volo (anche nei canali IP TV)
- Anteprima video con audio nella navigazione (TV e PC)
- Apertura diretta dei file ("Apri con", doppio clic): parte subito e mette in coda il resto della cartella

**Sottotitoli**
- Esterni (.srt, .vtt, .ass) trovati da soli accanto al video, da server o da un indirizzo
- **Sottotitoli contenuti nei file MKV** su TV, PC e Android, con la **lingua riconosciuta automaticamente** anche quando il file non la indica
- Audio e sottotitoli nella lingua dell'app, oppure in quella scelta nelle Impostazioni; i **sottotitoli forzati** si attivano da soli
- Se attivi o disattivi i sottotitoli, la scelta **resta salvata** per i file successivi
- **Aspetto personalizzabile**: dimensione, colore, posizione, sfondo e opacità dello sfondo; ritardo regolabile

**Android**
- Lettore basato su VLC: legge praticamente tutti i formati
- Luminosità (lato sinistro) e volume (lato destro) scorrendo in su e in giù, come in VLC
- Doppio tocco per andare avanti o indietro di 10 secondi

**PC Windows e Linux**
- Rotellina del mouse per il volume, doppio clic per lo schermo intero, tasto destro per tornare indietro
- **Tasti multimediali** della tastiera (play/pausa, precedente, successivo, stop) e file aperti dalle **cartelle di rete** (SMB)
- Barra spaziatrice per pausa/riproduci e scorciatoie da tastiera (H home, Q coda, S sottotitoli, A audio, P preferiti, M muto, F schermo intero)
- Barra di avanzamento cliccabile e trascinabile

**In generale**
- Home personalizzabile: Preferiti, Canali preferiti e schede di "Sfoglia" spostabili a piacimento; sezioni e schede si possono **nascondere** e riattivare dalle Impostazioni
- **Ricerca per nome** dentro la cartella aperta (lente in alto), anche fra tutti i canali di una lista IP TV
- Cronologia, preferiti e impostazioni conservati anche dopo una reinstallazione o un aggiornamento
- **9 lingue**: italiano, inglese, tedesco, francese, portoghese, spagnolo, russo, cinese e giapponese, scelte automaticamente in base alla lingua del dispositivo o dalle Impostazioni

---

## 🇬🇧 English

**MedioPlayer** is a free, ad-free media player for **LG webOS TVs**, **Android** (phones, tablets and TVs), **Windows PCs** and **Linux**. The same interface on every device, designed for remote control, mouse and touch.

### Download
| File | Device |
|---|---|
| `MedioPlayer-1.0.8-webOS.ipk` | LG webOS TVs (Homebrew Channel or Developer Mode) |
| `MedioPlayer-1.0.8.apk` | Android 5.0 or later |
| `MedioPlayer-Setup-1.0.8.exe` | Windows 10/11, 64-bit |
| `MedioPlayer-1.0.8-linux-x86_64.AppImage` | 64-bit Linux (any distribution) |
| `MedioPlayer-1.0.8-linux-amd64.deb` | Ubuntu, Debian, Linux Mint |

### Features
**Sources**
- **DLNA / UPnP** servers found automatically on the local network
- **Internal storage and USB** (Android, Windows and Linux; not on LG TVs): phone storage, SD card and **USB OTG storage**, PC drives, folders and USB sticks
- **Jellyfin**, **Emby**, **Plex** (resuming where you left off) and **WebDAV** (NAS, Nextcloud…)
- **Network streams**: HTTP/HTTPS URLs, HLS (.m3u8), DASH (.mpd), .m3u and .pls playlists
- **IPTV**: M3U/M3U8 channel lists with groups, logos and **Favourite channels**; plays HLS and MPEG-TS and honours the headers lists require (User-Agent, Referer)
- **Change channel with the number keys** (multi-digit too) in lists and while watching; the typed numbers appear top right
- **Favourite channels by number**: type it to start the channel from anywhere, even while a file is playing
- **Previous and next channel** while watching: **◀ ▶** on the remote or keyboard when the controls are hidden; on Android, drag your finger sideways. The channel number and name appear on screen. On LG TVs the remote's **scroll wheel** works too
- **On-screen number pad** in every version: "Go to channel number…" in the channel list and the **123** button while watching a channel. The channel starts by itself after 0.8 seconds, no OK needed; handy with LG remotes that have no number keys

**Playback**
- "**Continue watching**" resumes where you stopped with the same audio and subtitle tracks you chose, and moves on to the next file in the folder from any source
- Play queue, repeat (one / all), shuffle, speed from 0.5x to 2x, sleep timer, jump to a specific time
- **Picture format** (original, stretch, 16:9, 4:3, fit, fill) remembered for every video, including 4K
- Multiple audio tracks; on PC also **Dolby Digital (AC3), Dolby Digital Plus (E-AC3), DTS, TrueHD, MP2, WMA, ALAC** and other audio, converted on the fly (IPTV channels too)
- Video preview with sound while browsing (TV and PC)
- Open files directly ("Open with", double-click): playback starts at once and the rest of the folder is queued

**Subtitles**
- External (.srt, .vtt, .ass) found automatically next to the video, from servers or from an address
- **Subtitles embedded in MKV files** on TV, PC and Android, with **automatic language detection** even when the file doesn't say
- Audio and subtitles in the app language, or in the one chosen in Settings; **forced subtitles** are turned on automatically
- Turning subtitles on or off is **remembered** for the next files
- **Customizable appearance**: size, colour, position, background and background opacity; adjustable delay

**Android**
- VLC-based player: plays virtually every format
- Brightness (left side) and volume (right side) by swiping up and down, like VLC
- Double-tap to skip 10 seconds forward or back

**Windows and Linux PC**
- Mouse wheel for volume, double-click for full screen, right-click to go back
- **Media keys** on the keyboard (play/pause, previous, next, stop) and files opened from **network folders** (SMB)
- Space bar for pause/play and keyboard shortcuts (H home, Q queue, S subtitles, A audio, P favourites, M mute, F full screen)
- Clickable, draggable progress bar

**General**
- Customizable home: Favourites, Favourite channels and "Browse" cards can be rearranged freely; sections and tiles can be **hidden** and turned back on from Settings
- **Search by name** inside the open folder (magnifying glass at the top), including all the channels of an IPTV list
- History, favourites and settings are kept after reinstalling or updating
- **9 languages**: Italian, English, German, French, Portuguese, Spanish, Russian, Chinese and Japanese, chosen automatically from the device language or in Settings

---

## Donazioni / Donate

🇮🇹 MedioPlayer è gratuito e senza pubblicità. Se ti piace e ti è utile, puoi offrirmi un caffè con PayPal: inquadra il codice con il telefono oppure apri il link.

🇬🇧 MedioPlayer is free and ad-free. If you like it and find it useful, you can buy me a coffee with PayPal: scan the code with your phone or open the link.

<p align="center"><a href="https://www.paypal.me/mediomanITA/2EUR"><img src="donazione-qr.png" alt="PayPal: paypal.me/mediomanITA/2EUR" width="220"></a><br>
<a href="https://www.paypal.me/mediomanITA/2EUR"><b>paypal.me/mediomanITA/2EUR</b></a></p>

---

### Homebrew Channel (webOS)
Repository: `https://raw.githubusercontent.com/medioman-ita/MedioPlayer/main/repository/apps.json`

© 2026 Marco Gratteri — Tutti i diritti riservati / All rights reserved. Vedi / See [LICENSE](LICENSE).
Include / Includes hls.js, mpegts.js (Apache 2.0) e / and FFmpeg (GPL, Windows / Linux).
