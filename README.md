# MemeSwap - Trade Meme Coins with Your Credit Card

The first meme coin exchange built for retail traders. No wallets, no crypto confusion - just your credit card and the memes you love.

## 🚀 Quick Start

### Local Development

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🌐 Deploy to Vercel

### Method 1: Deploy via Vercel Dashboard (Easiest)

1. Push this code to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project"
4. Import your GitHub repository
5. Vercel will auto-detect it's a React app
6. Click "Deploy"
7. Done! Your site will be live in ~2 minutes

### Method 2: Deploy via Vercel CLI

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Deploy:
```bash
vercel
```

3. Follow the prompts - that's it!

## 📦 Deploy to GitHub Pages

1. Install gh-pages:
```bash
npm install --save-dev gh-pages
```

2. Add to package.json:
```json
"homepage": "https://yourusername.github.io/memeswap",
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}
```

3. Deploy:
```bash
npm run deploy
```

## 🎯 Features

- ⚡ Instant meme coin trading
- 💳 Credit card payments (Stripe integration ready)
- 💰 PayPal withdrawals
- 📊 Real-time portfolio tracking
- 📈 Interactive price charts
- 🔔 Trade notifications
- 📜 Complete trade history
- 🎨 Beautiful lightning-themed UI

## 🛠️ Built With

- React 18
- Lucide React (icons)
- Vanilla CSS (no dependencies!)

## 📝 Environment Variables

For production, you'll want to add:
- `REACT_APP_STRIPE_KEY` - Your Stripe publishable key
- `REACT_APP_API_URL` - Your backend API URL

## 🤝 Contributing

This is a demo/prototype. Feel free to fork and customize!

## 📄 License

MIT
