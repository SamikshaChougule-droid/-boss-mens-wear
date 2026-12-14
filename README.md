# BOSS MEN'S WEAR — Website

A responsive, luxury-style men's fashion showcase built with React, Vite and custom CSS. It includes Home, Casual/Formal collections, filterable product showcase, About, Contact, and WhatsApp enquiries. There is no cart, checkout or payment flow because this version is a product showcase.

## Run locally

1. Install Node.js (LTS) from https://nodejs.org/
2. Open this folder in VS Code.
3. Run `npm install`
4. Run `npm run dev`
5. Open the local URL printed by Vite (usually http://localhost:5173).
6. Before publishing, run `npm run build` to verify the production build.

## Important customisation before launch

Open `src/main.jsx` and replace:
- `WA_NUMBER` with the shop's WhatsApp number in international format, digits only (India: 91 + 10-digit number).
- The sample phone number, email address and store location in the Contact section.
- Product names, prices and descriptions in the `products` array with the shop's actual inventory.

The product illustrations are CSS fashion-concept illustrations. The homepage hero uses an AI-generated fashion image at `public/images/boss-hero-ai.png`. All visuals are concept imagery and should not be presented as exact photographs of stock items.

## Deploy free with Vercel

1. Create a GitHub repository and upload/push this project.
2. Sign in at https://vercel.com using GitHub.
3. Select **Add New → Project**, then import the repository.
4. Vercel should detect Vite automatically. Build command: `npm run build`; output directory: `dist`.
5. Click **Deploy**. Vercel will provide a public URL.

## Deploy free with Netlify

1. Push the project to GitHub.
2. Sign in at https://app.netlify.com and choose **Add new site → Import an existing project**.
3. Select the GitHub repository.
4. Build command: `npm run build`; publish directory: `dist`.
5. Click **Deploy site**.

## Project structure

```text
boss-mens-wear/
├── public/
│   └── images/boss-hero-ai.png
├── src/
│   ├── main.jsx
│   └── style.css
├── index.html
├── package.json
└── README.md
```
