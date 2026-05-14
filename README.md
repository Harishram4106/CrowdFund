# CrowdFund

CrowdFund is a decentralized crowdfunding platform built on Ethereum — a collective of builders, artists, and philanthropists democratizing capital through transparent blockchain technology.

## Features

- **100% On-Chain Transparency** — Smart contracts release funds only when milestones are met.
- **Web3 Wallet Integration** — Connect via MetaMask or WalletConnect.
- **Decentralized Campaigns** — Launch or back projects in DeFi, Social Impact, Art, and more.
- **Email Notifications** — Automated campaign confirmation emails via EmailJS.
- **Firebase Auth** — Google Sign-In and email/password authentication.

## Prerequisites

- A modern browser (Chrome, Firefox, Brave)
- [MetaMask](https://metamask.io/download/) browser extension (for Web3 features)
- A [Firebase](https://firebase.google.com/) project with Authentication enabled
- An [EmailJS](https://www.emailjs.com/) account with a service and template configured

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/Harishram4106/CrowdFund.git
cd CrowdFund
```

### 2. Configure credentials

The project uses a `config.js` file (gitignored) to store API keys. You must create this file before running the app.

```bash
cp src/config.example.js src/config.js
```

Open `src/config.js` and replace all placeholder values:

```js
window.APP_CONFIG = {
  firebase: {
    apiKey: "YOUR_FIREBASE_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.firebasestorage.app",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID",
    measurementId: "YOUR_MEASUREMENT_ID"
  },
  emailjs: {
    publicKey: "YOUR_EMAILJS_PUBLIC_KEY",
    serviceId: "YOUR_EMAILJS_SERVICE_ID",
    templateId: "YOUR_EMAILJS_TEMPLATE_ID"
  }
};
```

> **Never commit `src/config.js`.** It is listed in `.gitignore`.

### 3. Firebase Setup

1. Go to [Firebase Console](https://console.firebase.google.com/) and create a project.
2. Enable **Authentication** → Sign-in methods → enable **Google** and **Email/Password**.
3. Add your domain to **Authentication → Settings → Authorized Domains** (include `127.0.0.1` for local dev).
4. Copy your Firebase config object into `config.js`.
5. Restrict your Firebase API key in [Google Cloud Console](https://console.cloud.google.com/) → APIs & Services → Credentials → restrict to your domain.

### 4. EmailJS Setup

1. Create an account at [emailjs.com](https://www.emailjs.com/).
2. Create an **Email Service** (Gmail recommended).
3. Create an **Email Template** with variables: `to_email`, `campaign_title`, `target_amount`, `message`.
4. Copy your **Public Key**, **Service ID**, and **Template ID** into `config.js`.
5. In the EmailJS dashboard, restrict your public key to your domain.

### 5. Run the project

Use the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) VS Code/Windsurf extension:

1. Right-click `src/login.html` → **Open with Live Server**
2. The app will open at `http://127.0.0.1:5501`

Or use Python:

```bash
cd src
python -m http.server 8080
# Open http://localhost:8080/login.html
```

## Project Structure

```
CrowdFund/
├── .gitignore
├── .vscode/
│   ├── launch.json         # Chrome debug config (port 8080)
│   └── settings.json       # Live Server port (5501)
├── README.md
└── src/
    ├── login.html          # Authentication page (entry point)
    ├── ccp02.html          # Main platform dashboard
    ├── cpp02.css           # All styles
    ├── config.example.js   # Configuration template (safe to commit)
    └── config.js           # Your local credentials (gitignored — DO NOT COMMIT)
```

## Technologies

- **HTML5 / CSS3** — Structure and styling
- **Vanilla JavaScript** — Application logic
- **Ethers.js v6.8** — Web3 wallet connection and transactions
- **Firebase v10.7** — Authentication (Google + Email/Password)
- **EmailJS v3** — Transactional email notifications

## Security Notes

- `src/config.js` is gitignored — credentials never enter version control.
- Restrict your Firebase API key to authorized domains in Google Cloud Console.
- Restrict your EmailJS public key to your domain in the EmailJS dashboard.
- Firebase security rules should be configured to protect user data.

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request.

> **Do not commit `config.js` or any file containing real API keys.**

## License

MIT License — see [LICENSE](LICENSE) for details.

## Mission

Our DAO delivers decentralized funding solutions empowering builders and communities to achieve goals trustlessly. We prioritize transparency, permissionless access, community ownership, and real-world impact.
