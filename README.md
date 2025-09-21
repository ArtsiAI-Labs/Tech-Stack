# 🎨 ArtsiAI Studio

ArtsiAI Studio is an AI-powered creative platform that combines **AI art generation, NFT minting, marketplace features, and community tools** — all inside one web app.

---

## 🚀 Tech Stack by File / Folder

Here’s how the repo structure maps to the **tech stack** used in ArtsiAI Studio:

```
ArtsiAI-Studio/
│
├── index.html
│   └─ Root HTML entry (Vite + React mounting point)
│
├── package.json
│   └─ Project metadata, dependencies (React, Vite, Tailwind, OpenAI, WalletConnect, etc.)
│
├── postcss.config.js
│   └─ PostCSS config for Tailwind & CSS transformations
│
├── tailwind.config.js
│   └─ Tailwind CSS design system setup (colors, fonts, utilities)
│
├── src/
│   ├── App.jsx
│   │   └─ Main React app wrapper, sets up routing & layout
│   │
│   ├── api/
│   │   └── openai.js
│   │       └─ Handles OpenAI API calls (image/text generation requests)
│   │
│   ├── components/
│   │   └─ Reusable React components (UI widgets, buttons, cards, modals)
│   │
│   ├── contexts/
│   │   └── AuthContext.jsx
│   │       └─ React Context for authentication (email login + wallet connect)
│   │
│   ├── index.css
│   │   └─ Global CSS imports (Tailwind directives + base styles)
│   │
│   ├── lib/
│   │   └─ Utility functions, helpers (formatters, hooks, API utilities)
│   │
│   ├── main.jsx
│   │   └─ ReactDOM entry point — renders `<App />` to #root in index.html
│   │
│   ├── pages/
│   │   ├── AIArtStudio.jsx      # AI art generation interface (OpenAI + custom UI)
│   │   ├── AuthPage.jsx         # Login / Signup (email + WalletConnect integration)
│   │   ├── CommunityHub.jsx     # Community feed, feedback hub
│   │   ├── Dashboard.jsx        # User dashboard (stats, quick actions)
│   │   ├── Help.jsx             # Help / FAQ section
│   │   ├── LandingPage.jsx      # Public landing page (marketing + CTA)
│   │   ├── Marketplace.jsx      # NFT marketplace (listings, buy/sell)
│   │   ├── MyCollection.jsx     # User’s saved/generated artworks
│   │   ├── NFTMinting.jsx       # NFT minting tool (ERC-721/ERC-1155)
│   │   └── Profile.jsx          # User profile (settings, connected wallet, email)
```

---

## 🔧 Core Tech Mapped

* **React (JSX)** → `App.jsx`, `main.jsx`, `pages/`, `components/`
* **Routing & State** → `App.jsx` + `AuthContext.jsx`
* **OpenAI API** → `api/openai.js`
* **Web3 (Wallet Auth / NFT Minting)** → `AuthPage.jsx`, `NFTMinting.jsx`
* **UI/UX (Tailwind CSS + PostCSS)** → `index.css`, `tailwind.config.js`, `postcss.config.js`
* **Landing / Marketing** → `LandingPage.jsx`
* **Marketplace + Collections** → `Marketplace.jsx`, `MyCollection.jsx`

---

## 🛠️ Setup

1. Clone repo

   ```bash
   git clone https://github.com/ArtsiAI-Labs/ArtsiAI-Studio.git
   cd ArtsiAI-Studio
   ```

2. Install dependencies

   ```bash
   npm install
   ```

3. Add `.env` file with:

   ```env
   VITE_OPENAI_API_KEY=your_openai_key
   VITE_WALLET_CONNECT_PROJECT_ID=your_walletconnect_id
   ```

4. Run dev server

   ```bash
   npm run dev
   ```

5. Build for production

   ```bash
   npm run build
   ```
