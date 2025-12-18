# Sentry • Enterprise Password Leak Checker 🛡️

**Sentry** is a professional-grade, privacy-first cybersecurity tool designed to audit passwords against global breach databases. It runs entirely in the browser using **k-Anonymity** to ensure your sensitive data never leaves your device.

![Sentry UI](https://img.shields.io/badge/Status-Production-emerald?style=for-the-badge) ![Privacy](https://img.shields.io/badge/Privacy-k--Anonymity-indigo?style=for-the-badge) ![PWA](https://img.shields.io/badge/PWA-Installable-blue?style=for-the-badge)

## 🌟 Key Features

### 🔒 Core Security
*   **Real-Time Breach Detection**: Integrates with the **Have I Been Pwned** API (850M+ breached passwords).
*   **k-Anonymity Privacy**: We only send the first 5 characters of a SHA-1 hash. The API returns a list of matches, and the full comparison happens **locally on your device**.
*   **Deep Entropy Dashboard**: view real-time calculations of Entropy Bits, Character Pool size, and "Cost to Crack" (Brute-force estimated cost).

### 🏢 Enterprise Tools (New in v5.0)
*   **⚡ Bulk Scanner**: Audit lists of 100+ passwords instantly in a dedicated tab.
*   **📜 Security Certificates**: Generate and download professional HTML certificates for "Safe" passwords to prove audit compliance.
*   **📱 PWA / Offline Mode**: Install Sentry as an app on iOS, Android, macOS, and Windows. Works without internet (password generation only).

### 🎨 Premium Experience
*   **Stealth Mode (Boss Key)**: Press `ESC` or click the Ghost icon to instantly mask the screen as a fake "System Terminal".
*   **Cyberpunk UI**: Glassmorphism, 3D Tilt effects, Interactive Particle background, and Matrix-style decoding animations.
*   **Accessibility First**: High Contrast Mode, Screen Reader (ARIA) support, and Reduced Motion preferences.
*   **Smart Clipboard**: One-click copy with toast notifications.

---

## 🚀 Quick Start

### Option 1: Run Locally
1.  Download the repository.
2.  Open `standalone.html` in any modern web browser.
3.  **Done!** No Node.js, NPM, or Python required.

### Option 2: Install as App (PWA)
1.  Open the site (or `standalone.html`) in Chrome/Edge/Safari.
2.  **Desktop**: Click the "Install Sentry" icon in the address bar.
3.  **Mobile**: Tap "Share" -> "Add to Home Screen".
4.  Launch Sentry from your dock/home screen like a native app.

---

## 📂 Project Structure

*   `standalone.html`: The core application. Contains all HTML, CSS (Tailwind), and React logic in a single optimized file.
*   `manifest.json`: Metadata allowing the app to be installed (Name, Icons, Theme Color).
*   `sw.js`: Service Worker. Caches assets to enable Offline Mode and fast loading.

---

## 🛠️ Tech Stack

*   **Core**: HTML5, Modern JavaScript (ES6+).
*   **Framework**: React 18 (via CDN), Babel (In-browser compilation).
*   **Styling**: Tailwind CSS (via CDN), Custom CSS for Glassmorphism.
*   **Crypto**: `js-sha1` for local hashing.
*   **Effects**: `vanilla-tilt.js` for 3D interactions, HTML5 Canvas for particles.

---

## ⚖️ Privacy & Security

**Sentry does NOT store your data.**

1.  **Local Processing**: Your password input is hashed (`SHA-1`) immediately in your browser memory.
2.  **Zero-Knowledge Transmission**: Only the first 5 hex characters of the hash are sent to the API.
3.  **No Cookies/Tracking**: We do not use analytics or persistent storage cookies.

---

## 📄 License
Open Source. Free for personal and commercial usage.
&copy; 2025 Sentry Security.
