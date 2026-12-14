# Changelog

## 1.14.0
- TV page is now a real remote: arrows, OK, Back and Home work inside YouTube and any other TV app, including
  YouTube's "who is watching?" screen.
- YouTube search in the panel: results with pictures, tap one to open it on the TV.
- Videos are opened with the full YouTube address that newer LG TVs expect (before, YouTube could open
  without starting the video).
- MAYA: "мусиқӣ мон", "кино мон дар телевизор", "поставь мультики", "найди на ютубе…", and remote keys by voice:
  "ок", "назад", "вправо 3 раза", "ба чап".
- Fix: on small phones the TV buttons ran off the screen.

## 1.13.0
- TV: the power button now wakes a switched-off TV that Home Assistant reports as "unavailable"
  (needs `tv_mac`, the Wake on LAN integration and Wake on LAN enabled on the TV).
- TV: screen brightness from the panel and by voice (LG webOS). KH reads the level back from the TV and
  says so if the TV refuses the change.
- MAYA understands far more everyday Russian: many more verb forms, brightness, warmer / cooler, air
  conditioner, "turn everything off", opening YouTube or Netflix by their Russian names.
- Fix: "louder to 30" added 30 to the volume instead of setting 30; "dim the brightness" lowered the volume.

## 1.12.0
- New **Add devices** page (menu → Илова кардани дастгоҳҳо): every Home Assistant entity sorted into plain
  categories — lights, sockets, switches, air conditioners and heating, curtains, locks, sensors, cameras, TVs…
- Search in Tajik, Russian or English ("розетка", "кондитсионер", "socket"), one-tap **Add**, and **Add all**
  for a whole category. Devices that just appeared in Home Assistant are marked **New**, with a badge in the menu.
- Step-by-step pairing guide for Tuya / Smart Life, Sonoff, Xiaomi, Zigbee, Matter, IR air conditioners and TVs,
  with a button that opens the right integration in Home Assistant.
- Fix: the Demo add-on opened on the home network showed "host_rejected"; a simulator now needs no password there.

## 1.11.0
- New companion add-on **KHONAI HUSHYOR — Demo** for a public showroom on your own domain (through
  Cloudflare Tunnel): simulated home, no Home Assistant access, visitors cannot save anything, resets every
  30 minutes, rate-limited, order button with your phone, WhatsApp and Telegram.
- No change to the main add-on's behaviour.

## 1.10.0
- Camera events (Камераҳо → Рӯйдодҳо: кӣ омад): link a person or motion sensor (Frigate person, Hikvision
  line crossing, ONVIF motion) to a camera. Each time it fires KH takes a photo, writes it to the journal,
  shows a live alert (a sound at night) and can send a phone notification.
- New options: `notify_service` (e.g. `notify.mobile_app_phone`), `night_hours` (default `22:00-06:00`),
  `camera_keep_days` (photos are deleted after 1–30 days, default 7). Photos stay on the Mini PC only.
- "Night only" links for the shared entrance: no daytime alerts for neighbours.
- MAYA: «кӣ омад?» / «кто приходил?» tells how many times and when someone came today.
- Guide: docs/FRIGATE.md — Frigate with OpenVINO on an Intel i5 Mini PC, for a Hikvision camera.

## 1.9.0
- Connecting cameras (Камераҳо → Пайвасткунии камераҳо, owner): lists every camera Home Assistant has, checks
  that it is online and gives a picture, explains each problem, and adds a camera to KH with one button.
- Live video in the camera window (relayed from HA, camera passwords never reach KH), full screen.
  Up to 10 minutes per view, at most 4 at once, every opening is written to the log. Falls back to one
  picture per second when HA gives no stream.
- Step-by-step guide for Hikvision, Dahua/Imou, Tapo, Reolink, EZVIZ (ONVIF / RTSP), with safety advice.
- MAYA: «камераи даромадгоҳро нишон деҳ» opens that camera; «камераҳо кор мекунанд?» says which ones answer.

## 1.8.0
- TV control hardened. MAYA now understands everyday Tajik and Russian: «овозро баланд/паст кун», «офоз»,
  «телевизорро кушо/хомӯш кун», «сделай погромче», «убавь звук».
- Search and play on the TV: «суруди Шабнам Сурайёро мон», «включи фильм Титаник» — the TV's YouTube app
  opens on the first matching video. Also a search box on the TV page.
- Screen off with sound on (for music), screen on again.
- Power on for LG TVs that sleep off the network: new option `tv_mac` (Wake-on-LAN).
- TV self-check on the TV page (owner): shows exactly what blocks a command and how to fix it.
- Clear reasons instead of error codes ("the TV is off, turn it on first").
- Note: LG does not let Home Assistant change screen brightness; MAYA explains this and offers screen off.

## 1.7.1
- House plan (Нақшаи хона) is now an installer tool: hidden from clients. Turn on the new add-on option
  `installer_mode` while setting up a home, turn it off before handover. Demo mode still shows it.

## 1.7.0
- House plan in 3D (Нақшаи хона): every installation draws its own home — apartment, house or dacha with
  yard, fence, garage, pool — and controls devices by tapping them on the 3D model. Templates, a 2D editor,
  auto-placement by Home Assistant areas, 4 view angles and a full-screen tablet mode.

## 1.6.0
- Home Journey (Сафари хона): 17 quests in 6 chapters, XP and 5 levels, a crown of stars around MAYA,
  confetti and a spoken congratulation when a real step is done. Owner only.

## 1.5.0
- First Home Assistant add-on release: KH Control 1.5 (phases 1–6).
