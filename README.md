# Novabar

A Swiss Army knife for macOS that lives in your menu bar: window snapping, clipboard history, screenshots and screen
recording, a system monitor with fan control, a disk cleaner and security scan, menu bar organizer, keep-awake,
brightness boost for XDR displays, accent colors and default-app management. One small app instead of ten.

**Requires macOS 13 Ventura or later, on a Mac with Apple silicon.** Twelve tools are free; the other ten need a
Novabar Pro key. No analytics, and no sign-in inside the app: see [PRIVACY.md](PRIVACY.md).

[**Download the latest version**](https://github.com/JuanraZ89/novabar-releases/releases/latest) ·
[What's new](https://github.com/JuanraZ89/novabar-releases/releases) · [Privacidad (español)](PRIVACY.md#español) · [License](LICENSE.md)

## Install

1. Download the `.zip` from the [latest release](https://github.com/JuanraZ89/novabar-releases/releases/latest).
2. Unzip it and drag **Novabar.app** to your **Applications** folder.
3. Open it. The first time macOS says it cannot check it (see [First open](#first-open-gatekeeper)). Have a Pro key? Enter it in
   **Novabar Pro** (see [Free and Pro](#free-and-pro)).
4. Novabar puts its icon in the menu bar. Click it to open the tools. Turn on **Launch at login** in Settings if you
   want it always there.

Novabar updates itself (Settings > Updates). You can turn the daily check off there.

To uninstall, quit Novabar and drag it to the Trash (or right-click an app in Finder > Services >
*Uninstall with Novabar* to remove other apps with their leftovers). If you enabled fan control, switch it off in
Stats > Fans first, so the helper is removed.

## Free and Pro

- **Free:** Stats, Windows, Caffeine, Authenticator, Colors, Quit apps, Default apps, Accents, Cleaning lock, Calendar, Personalize and Devices.
- **Pro:** Menu Bar, Clipboard, Capture, Cleaner, Sound, Brightness, Window Switcher, Mini Finder, Mouse and Presentation.
- Enter your key in **Novabar Pro** (sidebar) and press **Activate**. One key works on a limited number of Macs.
- To move it to another Mac: Settings > Novabar Pro > **Deactivate on this Mac**, then activate it on the other one.
- The key is checked online when Novabar starts and a few times a day. Without a connection Pro keeps working for 14 days.
- If Pro ends, nothing you set up in its tools is deleted.

## Permissions, and why

macOS asks only when you use a feature that needs it. What these permissions read stays on your Mac.

| Permission | Why |
|---|---|
| Accessibility | Move and resize windows, arrange menu bar items, brightness keys |
| Screen Recording | Screenshots and recordings, and showing menu bar icons in Bar |
| Microphone | Only if you record with the microphone |
| System audio recording | Sound, to change the volume of each app (the audio is never recorded) |
| Calendars | Calendar: your next meetings, their call links and alerts |
| Bluetooth | Only if you press "Allow Bluetooth" in Devices: connecting headphones and the card when your own case opens nearby |
| Location | Only so macOS shows the Wi-Fi network's name in Stats; your position is never read |
| Full Disk Access | Cleaner and the security scan, to look inside protected folders |
| Notifications | Scheduled clean finished, Stats alerts, batteries in Devices, Caffeine |
| Administrator password | Cleaner maintenance tasks and the optional fan-control helper (asked each time by macOS) |

If a permission seems "stuck" after an update, open System Settings > Privacy & Security, remove Novabar from that
list, add it again, and restart Novabar.

## FAQ

### First open (Gatekeeper)
Novabar is not notarized by Apple yet, so macOS stops the first open: "Apple could not verify Novabar". Close that message, go
to **System Settings > Privacy & Security**, scroll down and choose **Open Anyway**. Only that first time: updates install by
themselves and are checked against a signature before they are.

### The Novabar icon is not in the menu bar
Two common causes:
- **macOS blocked it.** On macOS 26: System Settings > Menu Bar > *Allow in the Menu Bar*, switch Novabar off and
  on again. Novabar shows a banner with a shortcut to that page when it detects this.
- **The menu bar is full.** On a Mac with a notch, icons that do not fit are hidden behind it. Use the Bar tool to
  hide or reorder other items, or open Novabar from the Dock icon (Settings > Show in Dock).

### Novabar asks for Accessibility again after an update
The permission is tied to the app's signature. Builds signed by the same developer identity keep it across updates;
if macOS asks again, enable Novabar once more in Privacy & Security > Accessibility.

### Does it send my data anywhere?
Your files, clipboard, screenshots and everything the tools read stay on your Mac. What goes over the network: the
Pro key check (only with Pro: your key and this Mac's name, to Novabar's server), the update check (GitHub), link titles for links you copy (can
be turned off), and the public IP lookup in Stats (off by default). Details in [PRIVACY.md](PRIVACY.md).

### Fan control asks for my password
Fan control is optional. Turning it on installs a small helper that runs as root and can only set fan speeds; it
restores automatic mode when Novabar quits, sleeps, or a sensor gets hot. Turn it off in Stats > Fans to remove it.

### Report a problem
Open an [issue](https://github.com/JuanraZ89/novabar-releases/issues) with your macOS version and Novabar version
(Settings shows it).

---

## Español

Novabar es una navaja suiza para macOS que vive en la barra de menús: ajuste de ventanas, historial del portapapeles,
capturas y grabación de pantalla, monitor del sistema con control de ventiladores, limpieza de disco y análisis de
seguridad, organizador de la barra de menús, mantener despierto, brillo extra para pantallas XDR, colores de acento y
apps predeterminadas. Doce herramientas son gratuitas; las otras diez necesitan una clave de Novabar Pro. Sin analítica y sin iniciar sesión en la app ([Privacidad](PRIVACY.md#español)). Requiere macOS 13 o
posterior y un Mac con Apple Silicon.

**Instalar:** descarga el `.zip` de la [última versión](https://github.com/JuanraZ89/novabar-releases/releases/latest),
descomprímelo, arrastra **Novabar.app** a **Aplicaciones** y ábrela. Novabar se actualiza sola
(Ajustes > Actualizaciones).

**Gratis y Pro:** gratis, Estadísticas, Ventanas, Cafeína, Autenticador, Colores, Salir de apps, Apps por defecto, Acentos,
Bloqueo para limpiar, Calendario, Personalizar y Dispositivos. Con Pro, Barra de menús, Portapapeles, Captura, Limpiador, Sonido, Brillo, Selector de
ventanas, Mini Finder, Ratón y Presentación. Escribe tu clave en **Novabar Pro** (barra lateral) y pulsa **Activar**. Para
pasarla a otro Mac: Ajustes > Novabar Pro > **Desactivar en este Mac**. Sin conexión, Pro sigue 14 días desde la última
comprobación. Si Pro termina no se borra nada de lo que configuraste.

**Primera apertura:** Novabar aún no está notarizada por Apple, así que macOS la detiene la primera vez. Cierra el aviso, ve a
**Ajustes del Sistema > Privacidad y seguridad**, baja y pulsa **Abrir igualmente**. Solo esa vez: las actualizaciones se
instalan solas y se comprueba su firma antes.

**No veo el icono en la barra de menús:** en macOS 26 ve a Ajustes del Sistema > Barra de menús > *Permitir en la barra
de menús* y desactiva y vuelve a activar Novabar. En un Mac con notch, los iconos que no caben quedan ocultos: usa la
herramienta Bar para ordenarlos u ocultar otros.

**Permisos:** Accesibilidad (mover ventanas, ordenar la barra de menús, teclas de brillo), Grabación de pantalla
(capturas y grabaciones, iconos de la barra), Micrófono (solo si grabas con micro), Audio del sistema (volumen de cada app en Sonido, nunca se graba), Calendarios (reuniones y avisos en Calendario), Bluetooth (solo si lo permites
en Dispositivos, para conectar auriculares y avisar cuando se abre tu estuche cerca), Acceso total al disco (Limpieza y
análisis de seguridad), Notificaciones (limpieza programada, alertas, baterías, Caffeine) y contraseña de administrador (tareas
de mantenimiento y ayudante opcional de ventiladores) y Ubicación (solo para ver el nombre de la red Wi-Fi en Stats).
Lo que leen estos permisos no sale de tu Mac; lo único que se envía está en [Privacidad](PRIVACY.md#español).
