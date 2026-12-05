# Novabar privacy / Privacidad

*English first, español más abajo.*

---

## English

**Short version: Novabar has no analytics, no ads and no crash reporting, and you never sign in to the app. Your data
stays on your Mac. Only if you activate Novabar Pro does it check your key with Novabar's server, as described below.** This page lists everything that goes over the network, so you can
check it (and turn most of it off).

### What Novabar stores on your Mac

| What | Where | Notes |
|---|---|---|
| Settings of every tool, shortcuts, layout | macOS preferences (`com.juanraz89.macknife`) | Removed with the app's preferences file. |
| Clipboard history (text and its formatting, images, link titles and icons) | `~/Library/Application Support/macKnife/Clipboard` | Readable only by you. The formatting of a text never leaves this Mac (sync carries plain text). Nothing is saved when the copy comes from a password manager (1Password, Bitwarden, LastPass, Dashlane, Apple Passwords…). You can clear it any time. |
| Screenshots, recordings and their history | `~/Library/Application Support/macKnife/Capture`, plus the save folder you choose | Microphone audio is recorded only if you turn it on in Capture. |
| Stats history and exported settings | Preferences, and files you export yourself | |
| Pro key (with this Mac's activation id, date of the last check, expiry) | Your login Keychain | Only with Pro. Removed with "Deactivate on this Mac" in Settings > Novabar Pro. |
| Wallpapers you download or add, with thumbnails | `~/Library/Application Support/OneMac/Wallpapers` and `~/Library/Caches/OneMac/Wallpapers` | The thumbnails are limited to 60 MB. A folder you add is read where it is. |
| In Devices: which devices you hid, your headphones for one click, the device next to the icon and the headphones macOS has recognised by name | macOS preferences (`macKnife.devices.local.…`) | On this Mac only: not in exported settings. Batteries are shown and not kept. |
| Optional clipboard sync | Encrypted files in your own iCloud Drive (`macKnife/Clipboard`) | Off by default. Encrypted on your Mac with a key derived from your sync password; that key lives in your login Keychain, on this Mac only (it never goes to iCloud Keychain). Apple stores the encrypted files, Novabar's author never sees them. |

### What leaves your Mac

This is the complete list (it comes from reading the code, not from a promise):

1. **Pro key check. Only if you activate Novabar Pro.** The free version sends nothing here. To Novabar's server
   (`https://erp.meeplixgames.com/api/public/onemac/license/`) it sends: your key, this Mac's activation id, the name of
   this Mac (as you see it in Sharing; it tells your Macs apart), a one-way hash that identifies this Mac's hardware (the
   hardware id itself is never sent) and the Novabar version. The server also sees your IP address; it is used only to limit
   attempts and is not stored with the key. This happens when you activate or deactivate Pro, when Novabar starts, every
   6 hours while it runs and after the Mac wakes. Without a connection Pro keeps working for 14 days after the last
   successful check.
2. **Update checks (Sparkle).** Every few hours Novabar downloads a small file,
   `https://github.com/JuanraZ89/novabar-releases/releases/latest/download/appcast.xml`, to see if a newer version
   exists. GitHub sees your IP address and a user agent with the Novabar and macOS version, as for any download.
   Novabar does not send Sparkle's optional "system profile". When you accept an update, the new version is
   downloaded from the same GitHub repository and checked against a signature before it is installed.
   Turn it off in Novabar > Settings > Updates ("Check for updates automatically").
3. **Link previews in Clipboard (on by default).** When you copy a web link, Novabar can fetch that page to show its
   title and icon on the card. The request has no cookies and no account data, and it is never made for links that
   contain a password or token, or that point to your own network. The website you copied sees your IP address.
   Turn it off in Clipboard settings ("Show page title and icon on link cards"): nothing is downloaded then.
4. **Public IP address in Stats (off by default).** If you switch on "Look up public IP address", Novabar asks
   `https://api.ipify.org` for your address while the Network panel is open (cached for 15 minutes).
5. **Homebrew and App Store updates in Cleaner (only if you use that section).** Novabar runs `brew` or `mas` on your
   Mac if you installed them, and shows what they report. Those tools talk to their own servers; Novabar sends nothing.
6. **Clipboard iCloud sync (off by default)**, described above: handled by iCloud Drive.
7. **Wallpapers in Personalize (only when you click).** "Download" gets that picture from Apple (`updates.cdn-apple.com`),
   and "Update Apple's list" or "Get Apple's list" gets Apple's list of desktop pictures (`mesu.apple.com`). Nothing is
   fetched before you click. Apple sees your IP address, as for any download. "See it on the web" opens a page in your browser.

Nothing else: Novabar contains no telemetry and no third-party SDKs besides Sparkle (the update framework).
If an anonymous usage counter is ever added, it will be opt-in, off until you say yes, and described here first.

### What the permissions are for

macOS asks for these only when you use a feature that needs them. Novabar uses them for nothing else, and none of
what it reads is stored or sent anywhere.

| Permission | Used for |
|---|---|
| **Accessibility** | Moving and resizing windows (Windows), reading and arranging menu bar items (Bar), and the brightness keys. |
| **Screen Recording** | Screenshots and screen recordings (Capture); reading the pictures of menu bar icons so Bar can show them. Never used in the background to capture your screen. |
| **Microphone** | Only if you turn on microphone recording in Capture. |
| **System audio recording** | Sound, to change the volume of each app. The audio is processed as it plays and is never recorded or sent. |
| **Calendars** | Calendar, to show your next meetings, their call links and alerts, and to add the events you write in its panel. Events stay in your calendars. |
| **Bluetooth** | Only if you press "Allow Bluetooth" in Devices: to connect and disconnect your paired devices and to listen for the message AirPods and Beats send when their case opens nearby. What other people's devices send is discarded as it is heard. Batteries show without it. |
| **Location** | Only so macOS tells Novabar the name of your Wi-Fi network in Stats (macOS hides it from apps without this permission). Your position is never read. |
| **Full Disk Access** | Cleaner and its security scan, to look in folders macOS protects (caches, other apps' leftovers, launch items). It lists and measures; it deletes only what you confirm. |
| **Notifications** | Telling you when a scheduled clean finishes, Stats alerts, batteries in Devices, Caffeine. |
| **Administrator password** | Asked each time for maintenance tasks in Cleaner and to install the optional fan-control helper. Novabar never sees or stores your password; macOS shows its own dialog. |

### Your control

Quit and delete Novabar and its data at any time: drag the app to the Trash (or use Novabar's own uninstaller), and
delete the two folders above. If you turned on fan control, switch it off in Stats > Fans first: that removes the helper.

Questions: open an issue in the novabar-releases repository. *Last updated: see the file history.*

---

## Español

**Resumen: Novabar no tiene analítica, ni anuncios, ni informes de errores, y nunca inicias sesión en la app. Tus
datos se quedan en tu Mac. Solo si activas Novabar Pro se comprueba tu clave con el servidor de Novabar, como se explica
abajo.** Esta página enumera todo lo
que sale por la red, para que puedas comprobarlo (y desactivar casi todo).

### Qué guarda Novabar en tu Mac

| Qué | Dónde | Notas |
|---|---|---|
| Ajustes de cada herramienta, atajos, disposición | Preferencias de macOS (`com.juanraz89.macknife`) | |
| Historial del portapapeles (texto y su formato, imágenes, títulos e iconos de enlaces) | `~/Library/Application Support/macKnife/Clipboard` | Solo legible por ti. El formato de un texto nunca sale de este Mac (la sincronización lleva texto sin formato). No se guarda nada copiado desde un gestor de contraseñas (1Password, Bitwarden, LastPass, Dashlane, Contraseñas de Apple…). Puedes borrarlo cuando quieras. |
| Capturas, grabaciones y su historial | `~/Library/Application Support/macKnife/Capture` y la carpeta de guardado que elijas | El audio del micrófono solo se graba si lo activas en Capture. |
| Historial de Stats y ajustes exportados | Preferencias y los archivos que exportes tú | |
| Clave Pro (con el id de activación de este Mac, fecha de la última comprobación, caducidad) | Tu llavero de inicio de sesión | Solo con Pro. Se borra con "Desactivar en este Mac" en Ajustes > Novabar Pro. |
| Fondos de pantalla que descargas o añades, con sus miniaturas | `~/Library/Application Support/OneMac/Wallpapers` y `~/Library/Caches/OneMac/Wallpapers` | Las miniaturas ocupan 60 MB como mucho. Una carpeta que añades se lee donde está. |
| En Dispositivos: los que ocultas, tus auriculares para conectar con un clic, el dispositivo junto al icono y los auriculares que macOS ha reconocido por su nombre | Preferencias de macOS (`macKnife.devices.local.…`) | Solo en este Mac: no van en los ajustes exportados. Las baterías se muestran y no se guardan. |
| Sincronización opcional del portapapeles | Archivos cifrados en tu propio iCloud Drive (`macKnife/Clipboard`) | Desactivada por defecto. Se cifran en tu Mac con una clave derivada de tu contraseña de sincronización; esa clave está en tu llavero de inicio de sesión, solo en este Mac (no va al llavero de iCloud). Apple guarda los archivos cifrados; el autor de Novabar nunca los ve. |

### Qué sale de tu Mac

Lista completa (sale de leer el código, no de una promesa):

1. **Comprobación de la clave Pro. Solo si activas Novabar Pro.** La versión gratuita no envía nada aquí. Al servidor de
   Novabar (`https://erp.meeplixgames.com/api/public/onemac/license/`) se envía: tu clave, el id de activación de este Mac, el
   nombre de este Mac (el que ves en Compartir; sirve para distinguir tus Mac), un hash irreversible que identifica el
   hardware de este Mac (el identificador del hardware nunca se envía) y la versión de Novabar. El servidor ve además tu
   dirección IP; solo se usa para limitar intentos y no se guarda con la clave. Ocurre al activar o desactivar Pro, al abrir
   Novabar, cada 6 horas mientras está abierto y al despertar el Mac. Sin conexión, Pro sigue funcionando 14 días desde la
   última comprobación correcta.
2. **Comprobación de actualizaciones (Sparkle).** Cada pocas horas Novabar descarga un archivo pequeño,
   `https://github.com/JuanraZ89/novabar-releases/releases/latest/download/appcast.xml`, para ver si hay una versión
   nueva. GitHub ve tu dirección IP y un agente de usuario con la versión de Novabar y de macOS, como en cualquier
   descarga. Novabar no envía el "perfil del sistema" opcional de Sparkle. Si aceptas una actualización, se descarga
   del mismo repositorio de GitHub y se comprueba su firma antes de instalarla. Se desactiva en Novabar > Ajustes >
   Actualizaciones ("Buscar actualizaciones automáticamente").
3. **Vistas previas de enlaces en Portapapeles (activadas por defecto).** Al copiar un enlace web, Novabar puede
   descargar esa página para mostrar su título e icono en la tarjeta. La petición no lleva cookies ni datos de cuenta,
   y no se hace con enlaces que contengan contraseña o token, ni con direcciones de tu red local. La web que copiaste
   ve tu IP. Se desactiva en los ajustes de Portapapeles ("Mostrar el título y el icono de la página en las tarjetas de
   enlace"): entonces no se descarga nada.
4. **IP pública en Stats (desactivada por defecto).** Si activas "Consultar la dirección IP pública", Novabar pregunta
   a `https://api.ipify.org` mientras el panel de Red está abierto (se guarda 15 minutos).
5. **Actualizaciones de Homebrew y App Store en Limpieza (solo si usas esa sección).** Novabar ejecuta `brew` o `mas`
   en tu Mac, si los tienes instalados, y muestra lo que informan. Esas herramientas hablan con sus propios
   servidores; Novabar no envía nada.
6. **Sincronización con iCloud del portapapeles (desactivada por defecto)**, descrita arriba: la gestiona iCloud Drive.
7. **Fondos de pantalla en Personalizar (solo al hacer clic).** «Descargar» baja esa imagen de Apple
   (`updates.cdn-apple.com`), y «Actualizar la lista de Apple» u «Obtener la lista de Apple» baja la lista de fondos de
   Apple (`mesu.apple.com`). No se baja nada antes de que hagas clic. Apple ve tu dirección IP, como en cualquier descarga.
   «Verlo en la web» abre una página en tu navegador.

Nada más: Novabar no contiene telemetría ni SDK de terceros, salvo Sparkle (el sistema de actualización). Si algún
día se añade un contador de uso anónimo, será opcional, desactivado hasta que digas que sí, y se describirá aquí antes.

### Para qué sirven los permisos

macOS los pide solo cuando usas una función que los necesita. Novabar no los usa para nada más y nada de lo que lee se
guarda ni se envía.

| Permiso | Para qué |
|---|---|
| **Accesibilidad** | Mover y redimensionar ventanas (Windows), leer y ordenar los elementos de la barra de menús (Bar) y las teclas de brillo. |
| **Grabación de pantalla** | Capturas y grabaciones (Capture); leer la imagen de los iconos de la barra de menús para que Bar los muestre. Nunca captura tu pantalla en segundo plano. |
| **Micrófono** | Solo si activas la grabación con micrófono en Capture. |
| **Grabación de audio del sistema** | Sonido, para cambiar el volumen de cada app. El audio se procesa mientras suena y nunca se graba ni se envía. |
| **Calendarios** | Calendario, para mostrar tus próximas reuniones, sus enlaces de llamada y avisos, y añadir los eventos que escribes en su panel. Los eventos siguen en tus calendarios. |
| **Bluetooth** | Solo si pulsas «Permitir Bluetooth» en Dispositivos: para conectar y desconectar tus dispositivos enlazados y oír el mensaje que envían los AirPods y los Beats cuando se abre su estuche cerca. Lo que envían los dispositivos de otras personas se descarta al oírlo. Las baterías se ven sin él. |
| **Ubicación** | Solo para que macOS le diga a Novabar el nombre de tu red Wi-Fi en Stats (macOS lo oculta a las apps sin este permiso). Tu posición nunca se lee. |
| **Acceso total al disco** | Limpieza y su análisis de seguridad, para mirar en carpetas que macOS protege (cachés, restos de otras apps, elementos de inicio). Lista y mide; solo borra lo que confirmes. |
| **Notificaciones** | Avisar al terminar una limpieza programada, alertas de Stats, baterías en Dispositivos, Caffeine. |
| **Contraseña de administrador** | Se pide cada vez en las tareas de mantenimiento de Limpieza y para instalar el ayudante opcional de control de ventiladores. Novabar nunca ve ni guarda tu contraseña: lo pide macOS en su propio diálogo. |

### Tu control

Puedes salir y borrar Novabar y sus datos cuando quieras: arrastra la app a la Papelera (o usa el desinstalador de la
propia Novabar) y borra las dos carpetas de arriba. Si activaste el control de ventiladores, desactívalo antes en
Stats > Ventiladores: así se elimina el ayudante.

Dudas: abre una incidencia en el repositorio novabar-releases.
