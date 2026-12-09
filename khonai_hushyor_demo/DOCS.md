# KHONAI HUSHYOR — Demo (public showroom)

A second, separate copy of KH Control for showing customers on the internet.

- It is always a **simulated home**. It has **no access to Home Assistant** and never sees your real devices or cameras.
- Visitors can press buttons and talk to MAYA. They cannot save anything (users, memory, names, plans).
- Every 30 minutes the demo returns to its first state. Each visitor can make at most 40 changes a minute.
- An **order button** shows your phone, WhatsApp and Telegram.

## Options

- `extra_hosts`: your public address, e.g. `demo.example.com` (several separated by commas).
- `contact_phone`: the phone shown on the order button, e.g. `+992 900 00 00 00`.
- `language`, `timezone`: as in the main add-on.

## Putting it on the internet

Use **Cloudflare Tunnel** (no open ports on the router, your home IP stays hidden): install the
**Cloudflared** add-on and point a public hostname to `http://<Mini PC IP>:8090`.
Step-by-step guide in Tajik: `docs/PUBLIC_DEMO.md` in the project repository.

Never put the main KH add-on on the internet this way.
