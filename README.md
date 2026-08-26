# HSR Show - Honkai: Star Rail Character Showcase

![showcase](https://cdn.jsdelivr.net/gh/Aruh1/hsr-show/public/showcase.png)

A web application that allows **Honkai: Star Rail** players to fetch their in-game profile data via UID and display beautiful, downloadable character build showcase cards.

---

## Features

- **UID Lookup** - Enter a Trailblazer UID to fetch and display player profile
- **Character Showcase Card** - 1400x650px rendered card with:
    - Character portrait, name, path, element, and level
    - Eidolon icons with lock overlay
    - Skill icons with level display
    - Major & minor trace tree rendering
    - Light cone info with superimposition rank
    - Full stat panel with base/addition breakdown
    - Relic set summary and individual relic cards
    - Substat roll distribution dots (optional)
- **Image Export** - Download showcase card as PNG
- **Multiple Characters** - Browse all showcased characters via icon carousel
- **Saved Builds** - Save, view, and delete named builds locally
- **Custom Background Image** - Upload your own background image
- **Display Toggles** - Hide UID, blur background, toggle traces/substats
- **13 Languages** - cn, cht, de, en, es, fr, id, jp, kr, pt, ru, th, vi
- **Server Status Dashboard** - Real-time status of 6 mihomo API servers
- **SEO Optimized** - Dynamic metadata, OpenGraph, robots.txt, sitemap.xml
- **PWA Support** - Web app manifest for "Add to Home Screen"

---

## Tech Stack

| Category           | Technology                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------------ |
| Framework          | [Next.js](https://nextjs.org/) 16 (App Router)                                                         |
| UI Library         | [React](https://react.dev/) 19                                                                         |
| Language           | [TypeScript](https://www.typescriptlang.org/)                                                          |
| Styling            | [Tailwind CSS](https://tailwindcss.com/) v4                                                            |
| Image Export       | [html2canvas](https://html2canvas.hertzen.com/) + [file-saver](https://github.com/nickyout/file-saver) |
| Notifications      | [react-toastify](https://fkhadra.github.io/react-toastify/)                                            |
| Icons              | [react-icons](https://react-icons.github.io/react-icons/)                                              |
| Image Optimization | [sharp](https://sharp.pixelplumbing.com/)                                                              |
| Analytics          | [@vercel/analytics](https://vercel.com/analytics)                                                      |
| Deployment         | [Vercel](https://vercel.com/)                                                                          |

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) >= 18
- npm, yarn, or pnpm

### Installation

```bash
# Clone the repository
git clone https://github.com/zaakiea/hsr-showcase.git
cd hsr-showcase

# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Scripts

| Script           | Description               |
| ---------------- | ------------------------- |
| `npm run dev`    | Start development server  |
| `npm run build`  | Lint + production build   |
| `npm run start`  | Start production server   |
| `npm run lint`   | Run ESLint                |
| `npm run format` | Format code with Prettier |

---

## Project Structure

```
src/
├── app/
│   ├── api/u/[uid]/route.ts      # API route: fetch & process HSR data
│   ├── u/[uid]/
│   │   ├── page.tsx              # Server wrapper for profile page
│   │   ├── Profile.tsx           # Main profile client component
│   │   ├── CharacterCard.tsx     # Character showcase card renderer
│   │   └── loading.tsx           # Loading screen
│   ├── page.tsx                  # Homepage with search & API status
│   ├── Search.tsx                # UID search form
│   ├── ApiStatus.tsx             # Server status checker
│   ├── Footer.tsx                # Site footer
│   ├── globals.css               # Tailwind config & custom utilities
│   ├── layout.tsx                # Root layout
│   ├── not-found.tsx             # Custom 404 page
│   ├── robots.ts                 # SEO robots.txt
│   └── sitemap.ts                # SEO sitemap.xml
├── components/
│   ├── RelicCard.tsx             # Relic display card
│   ├── SkillIcon.tsx             # Skill icon with level
│   ├── StatRow.tsx               # Stat row with icon & value
│   └── TraceComponents.tsx       # Recursive skill tree renderer
├── hooks/
│   └── useLocalStorage.ts        # localStorage sync hook
├── lib/
│   └── constants.ts              # App constants & configurations
└── types/
    └── index.ts                  # TypeScript interfaces
```

---

## API

This project uses the [mihomo API](https://api.mihomo.me) as the data source.

### Endpoints Used

| Endpoint                                         | Description                    |
| ------------------------------------------------ | ------------------------------ |
| `GET /api/u/{uid}`                               | Internal API route (BFF proxy) |
| `GET https://api.mihomo.me/sr_info_parsed/{uid}` | Parsed character data          |
| `GET https://api.mihomo.me/sr_info/{uid}`        | Player detail info             |

### Query Parameters

| Parameter      | Type    | Description                   |
| -------------- | ------- | ----------------------------- |
| `lang`         | string  | Language code (default: `en`) |
| `force_update` | boolean | Force refresh cached data     |

### Asset CDN

All game assets (icons, portraits, images) are served from:

```
https://cdn.jsdelivr.net/gh/Mar-7th/StarRailRes@master/
```

---

## Environment Variables

This project does not require any environment variables. All configuration is hardcoded.

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## Disclaimer

This is a fan-made project and is not affiliated with or endorsed by miHoYo/HoYoverse. All game assets and data belong to their respective owners.

---

## Credits

- [mihomo API](https://api.mihomo.me) - Data provider
- [StarRailRes](https://github.com/Mar-7th/StarRailRes) - Game asset CDN
- [Honkai: Star Rail](https://hsr.hoyoverse.com/) - The game itself

---

## License

This project is open source. See the repository for license details.
