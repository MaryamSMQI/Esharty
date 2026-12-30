# إشارة (Eshara)

منصة تفاعلية لتعلّم لغة الإشارة المصرية للطفل والأسرة، مع تقييم حركي على 4 معاملات منفصلة (شكل اليد، اتجاه الكف، الموقع، والمسار)، وتغذية راجعة صوتية ونصية بالعامية المصرية، وتمارين تواصل مشتركة، وتقرير أسبوعي.

## Requirements

- **Node.js** `>= 22.18.0` (required for built-in `node:sqlite` and running `server.ts` directly)
- **npm** (or **bun**)
- A webcam for live hand/pose landmark detection via MediaPipe

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create your local environment file (optional):
   ```bash
   cp .env.example .env
   ```
   - `PORT`: Server port (defaults to `3000`)
   - `ADMIN_PASSCODE`: Optional passcode for admin sign-in. If left blank, the first admin account can be claimed from the admin login screen.

3. Run in development mode:
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser.

## Production Build & Run

```bash
npm run build
# macOS / Linux
NODE_ENV=production npm start
# Windows PowerShell
$env:NODE_ENV="production"; npm start
```

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Express + Vite development server |
| `npm run build` | Build the React frontend into `dist/` |
| `npm start` | Start the production server (`node server.ts`) |
| `npm run lint` | Run TypeScript type-checking (`tsc --noEmit`) |
| `npm run clean` | Remove build output (`dist/`) |

## Database

On startup, `server/db.ts` automatically creates and seeds `data/eshara.sqlite` with the sign catalog and Arabic feedback templates. Local SQLite database files are excluded from Git via `.gitignore`.
