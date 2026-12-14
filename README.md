# QR Code Generator

A client-side QR Code Generator built with React 19, Vite, and Tailwind CSS v4 that encodes URLs or arbitrary text locally in the browser and exports quiet-zone PNG images.

**Live Demo:** [https://rishav-raj-genx.github.io/QR-Generator/](https://rishav-raj-genx.github.io/QR-Generator/)

## Features

- **Real-Time Generation:** Updates the QR canvas dynamically as you type, trimming leading and trailing whitespace automatically.
- **Scannable PNG Download:** Exports high-error-correction (`H` level) QR codes with a quiet-zone margin directly as `qr-code.png`.
- **Responsive Glassmorphic UI:** Soft gradient backdrop styled with Tailwind CSS v4 utilities and Framer Motion transitions.
- **Privacy-Preserving:** Performs all QR encoding client-side in the browser with no backend API calls.

## Tech Stack

- React 19 + Vite 8
- Tailwind CSS v4 (`@tailwindcss/vite`)
- Framer Motion (`framer-motion`)
- `qrcode.react` & `lucide-react`
- Linting via `oxlint` and package management via `pnpm`

## Getting Started

1. Clone the repository and enter the application directory:
   ```bash
   git clone https://github.com/rishav-raj-genx/QR-Generator.git
   cd QR-Generator/qr-generator
   ```

2. Install dependencies:
   ```bash
   pnpm install
   ```

3. Start the local development server:
   ```bash
   pnpm dev
   ```
   The application runs at `http://localhost:5173/QR-Generator/`.

4. Run linting and production build:
   ```bash
   pnpm lint
   pnpm build
   ```

## Project Structure

```text
QR-Generator/
├── .github/workflows/deploy.yml   # GitHub Pages build & deployment workflow
├── LICENSE                        # MIT License
└── qr-generator/
    ├── public/                    # Favicon and static SVGs
    ├── src/
    │   ├── components/
    │   │   ├── Header.jsx         # Header icon and title
    │   │   ├── QRDisplay.jsx      # QRCodeCanvas rendering & PNG download handler
    │   │   └── QRInput.jsx        # Accessible text/URL input field
    │   ├── App.jsx                # Layout and input state
    │   ├── index.css              # Tailwind CSS v4 setup
    │   └── main.jsx               # React root entry point
    ├── index.html                 # HTML entry document
    ├── package.json               # Dependencies and scripts
    └── vite.config.js             # Vite base path and Tailwind plugin config
```

## Limitations

- Single static customization preset (fixed foreground `#111827` and background `#ffffff`, `220px` canvas size).
- No automated unit or component test suite is configured.

## License

Licensed under the [MIT License](LICENSE).
