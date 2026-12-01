# KHONAI HUSHYOR — KH Control (Home Assistant add-on)

Runs KH Control and MAYA 24/7 on the same machine as Home Assistant. The add-on talks to
Home Assistant through the Supervisor (no long-lived token needed).

1. Settings → Add-ons → Add-on store → ⋮ → Repositories → add
   `https://github.com/ZaFaR48/khonai-hushyor-addons`
2. Install **KHONAI HUSHYOR — KH Control**.
3. Configuration:
   - `operator_password`: 16+ random characters (required to log in from phones).
   - `control_enabled`: turn on when you want to control devices, not only view them.
   - `entities`: comma-separated allow-list, e.g. `media_player.*,light.*`. More devices can be
     added later from the panel (Devices → Add devices).
   - `tv_mac`: the TV's MAC address (TV Settings → General → About this TV), e.g. `A8:23:FE:01:02:03`.
     Needed to turn an LG TV on from the panel or by voice. Also enable "Turn on via Wi-Fi" on the TV and
     add the "Wake on LAN" integration in Home Assistant.
   - `installer_mode`: installer only. Turn on while you draw the client's house plan (Нақшаи хона),
     turn off before handing over — the plan menu is then hidden from the client.
4. Start, then open `http://<Home Assistant IP>:8080`.

Data (users, schedules, audit log, backups) is stored in the add-on's `/data` and is included
in Home Assistant backups. Full guide (Tajik): docs/DEPLOYMENT.md in the main (private) KH repository.

## Cameras

Add cameras to Home Assistant first (ONVIF, Generic Camera with an RTSP address, or the brand's integration),
then open **Камераҳо → Пайвасткунии камераҳо** in KH and press **«Ба KH илова кун»**. Full guide with RTSP
addresses for Hikvision, Dahua, Tapo, Reolink and EZVIZ: `docs/CAMERAS.md` in the project repository.
Never open router ports for cameras.

## Camera alerts

- `notify_service`: where phone alerts go, e.g. `notify.mobile_app_phone` (install the Home Assistant app on
  the phone, then find the name in Developer tools → Actions). Empty = alerts only in the panel.
- `night_hours`: `22:00-06:00` by default. Links marked "night only" alert only then; night events beep.
- `camera_keep_days`: event photos are deleted after this many days (1–30, default 7).

Link a sensor to a camera in **Камераҳо → Огоҳӣ аз камера**. For reliable person detection install Frigate:
`docs/FRIGATE.md` in the project repository.
