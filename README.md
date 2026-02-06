# 🌌 Chaos Vault: Titan Direct Cloud

![License](https://img.shields.io/badge/license-MIT-cyan)
![Version](https://img.shields.io/badge/version-1.0.0-00ffff)
![Tech](https://img.shields.io/badge/tech-Vanilla_JS-blue)

**Chaos Vault** is a minimalist, cyberpunk-inspired web terminal designed for secure Google Drive interactions. It utilizes "security through obscurity," hiding a functional cloud management suite behind a decoy "Chaos Grid."



---

## 🚀 Features

* **Decoy Interface:** 48 interactive "Data Nodes" that act as a front to deter unauthorized users.
* **Multi-Stage Authentication:** Access is granted only via a hidden click-sequence and a two-factor passphrase system.
* **Direct Stream Uplink:** Upload files of any type directly to Google Drive via the `Drive.file` API scope.
* **Cloud Fragments:** A terminal-style text sync tool for saving notes as `.txt` files to the cloud.
* **Responsive Terminal UI:** A mobile-friendly, high-contrast neon-cyan aesthetic.

---

## 🔐 The Access Protocol

To bypass the **Chaos Grid** and initialize the **Vault**:

1.  **Trigger:** Click the invisible 60x60px zone in the **bottom-right corner** exactly 3 times.
2.  **Cipher:** Enter the phrase `THE OG IS HERE` when prompted.
3.  **Override:** Use the system passcode `1111` to unlock the UI.
4.  **Handshake:** Authenticate with Google to establish the Direct Cloud link.

---

## 🛠️ Technical Implementation

The system is built on a serverless architecture using:
* **Google Identity Services (GIS):** For modern OAuth 2.0 credential management.
* **Google Drive REST API v3:** For handling multipart file uploads.
* **CSS Grid & Keyframes:** For the "Decoy" grid and security alert animations.

### Prerequisites
* A Google Cloud Project with the **Google Drive API** enabled.
* An OAuth 2.0 Client ID configured for your deployment domain.

---

## 📦 Installation & Deployment

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/your-username/chaos-vault.git](https://github.com/your-username/chaos-vault.git)
    ```
2.  **Configure API Keys:**
    Open `index.html` and update the following constants:
    ```javascript
    const CLIENT_ID = 'YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com';
    const TARGET_EMAIL = 'your-email@gmail.com';
    ```
3.  **Host Anywhere:**
    Since it's a single-file application, you can host it via GitHub Pages, Netlify, or even locally.

---

## 🛡️ Security & Privacy

* **Scoped Access:** This app uses the `https://www.googleapis.com/auth/drive.file` scope, meaning it can **only** access files that it creates. It cannot view your personal folders or photos.
* **Zero Data Retention:** No data is stored on external servers; the communication happens directly between your browser and Google’s servers.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

---

**Developed with ⚡ by [Team ChaosVault]**
