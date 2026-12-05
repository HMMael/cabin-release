# Cabin for Unraid

Built releases of **Cabin**, a theme plugin for the Unraid webGUI (7.2 and newer): Light, Dark and
OLED black, Instrument Sans, soft cards and flat buttons, an optional sidebar, your own accent and
background, and a matching login page.

## What it does

Everything below is set in **Settings → User Utilities → Cabin**.

- **Look:** Light, Dark, Automatic (follows the device) or OLED black; your accent colour
  (black by default); a background colour or photo; sidebar colours for light and dark; solid
  Nimbus-style cards; Instrument Sans; Lucide line icons.
- **Navigation:** a sidebar grouped into Overview, Storage, Apps and System, or Unraid's top
  bar; a top bar with the page name, array status, live CPU / RAM meters and uptime; Unraid's
  quick actions behind one button at the bottom of the sidebar; an iPhone-style tab bar on phones
  with four tabs you pick and a More sheet.
- **Login page:** a centred card with the Cabin logo and server name, on a colour or photo.
- **Dashboard:** bars instead of rings, usage bars on pool tiles, 2 or 3 columns and three
  spacings, and tiles for Immich (photos, videos, library size), Duplicati (each job's last and
  next run), Cloudflare Tunnel (connected, links), Nimbus (stored, files, free space) and Quick
  links. Keys and passwords stay on the server.
- **Docker page:** compact view or all columns, three icon sizes, two row spacings, coloured
  status pills, Cabin's own groups or FolderView3's folders.
- **Controls:** iOS segmented tabs, iOS switches (green or accent), striped progress bars for
  parity checks and rebuilds.
- **Motion:** None, Subtle or Playful: hover lift, page fade, sliding tabs.
- **Terminal:** colour schemes for Unraid's web terminal (Cabin Dark / Light, Catppuccin, Dracula,
  Nord, Tokyo Night, Solarized, One Dark) or your own colours.
- **Logs:** times, processes, IPs, paths, sizes and alarm words highlighted in the System Log,
  with Find in log.
- **Stats page** and the plugin's own updater, from Aurora.

## Install

In Unraid, go to **Plugins → Install Plugin** and paste:

```
https://raw.githubusercontent.com/HMMael/cabin-release/main/Cabin.plg
```

Settings: **Settings → User Utilities → Cabin**.

If a page ever looks broken, add `?cabin=off` to the address of any webGUI page to switch Cabin off
in that browser (`?cabin=on` brings it back).

Cabin is based on [Aurora Theme](https://github.com/Tunefish92/Aurora-Theme) by Tunefish, under the
MIT License.
