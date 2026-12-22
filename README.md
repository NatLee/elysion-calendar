# Elysion Calendar

[![CI](https://github.com/NatLee/elysion-calendar/actions/workflows/ci.yml/badge.svg)](https://github.com/NatLee/elysion-calendar/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
![Next.js 16](https://img.shields.io/badge/Next.js-16-black)
![Python 3.13](https://img.shields.io/badge/Python-3.13-3776ab)

快速查詢艾利森日K用的小小日曆 🥰

A small web app for checking which private karaoke rooms at Elysion (艾莉森) are free.
It reads the shop's official booking page and shows the same data in a way that is quick
to scan: one card per room, a full-day time table, and a weekly overview of how many
rooms are still free in every half hour. Works on a phone, follows your light/dark setting.

![Room cards for one day, with the week strip, a "rooms free right now" line and each room's free periods](./docs/images/screenshot-desktop.png)

## What it shows

- **包廂卡片** (room cards): each room's karaoke system, its free periods and its bookings.
- **時間表格** (time table): the whole day, 09:00 until 09:00 the next morning, one block per booking.
- **單週總覽** (weekly overview): how many rooms are still free in every half hour of the week.

Slots that have already started turn grey, by the shop's clock rather than your device's.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/screenshot-phone.png" alt="Phone screens: room cards, the time table, and the weekly overview in dark mode" width="100%">
      <br><b>On a phone</b><br>Room cards, time table and weekly overview
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/screenshot-week-dark.png" alt="The weekly overview in dark mode on a laptop" width="100%">
      <br><b>Weekly overview</b><br>Dark mode on a laptop
    </td>
  </tr>
</table>

The bookings in the screenshots are made up.

## Quick start (Docker)

You need Docker with the compose plugin.

```bash
git clone https://github.com/NatLee/elysion-calendar.git
cd elysion-calendar
./prod.sh            # same as: docker compose up --build
```

Open <http://localhost:3000>. This starts four containers: nginx on port 3000, the
Next.js frontend, the FastAPI backend and Redis.

## Documentation

| Page | What's in it |
|---|---|
| [What's on the page](docs/features.md) | The three views in detail |
| [How it works](docs/how-it-works.md) | Where the data comes from, the API, configuration |
| [Development](docs/development.md) | Running it with reload, checks, project layout |

## Contributors

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->

<table>
  <tbody>
    <tr>
      <td align="center"><a href="https://github.com/NatLee"><img src="https://avatars.githubusercontent.com/u/10178964?v=3?s=100" width="100px;" alt="Nat Lee"/><br /><sub><b>Nat Lee</b></sub></a></td>
      <td align="center"><a href="https://github.com/kidkcl"><img src="https://avatars.githubusercontent.com/u/20700635?v=4" width="100px;" alt="kidkcl"/><br /><sub><b>kidkcl</b></sub></a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

## License

[MIT](./LICENSE)
