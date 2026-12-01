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
   - `installer_mode`: installer only. Turn on while you draw the client's house plan (Нақшаи хона),
     turn off before handing over — the plan menu is then hidden from the client.
4. Start, then open `http://<Home Assistant IP>:8080`.

Data (users, schedules, audit log, backups) is stored in the add-on's `/data` and is included
in Home Assistant backups. Full guide (Tajik): docs/DEPLOYMENT.md in the main (private) KH repository.
