# 💬 WABOT — Chat Private. Chat Live.

[Wabot Icon](wabot-icon.png)

**Wabot** is a modern, real-time texting app built for private and group chats.
No phone number needed. Just your name + a Private Code to start chatting.

🔗 **Live App:** Open the Wabot app from this repo deployment
🔗 **Demo:** Use the Share button on the app page to share it

---

## ✨ Features

### 🔐 Login
- Email + Password Login / Sign Up (Name + Email + Password)
- Anonymous / Guest Login — just enter your **Name**
- No phone number anywhere
- Firebase Authentication + Realtime Database

### 🆕 New Chat — Private Code
- Every user gets a unique **6-digit Private Code** (e.g. `482913`)
- **New Chat → Enter Private Code → Start Chat**
- This is NOT a phone number — it is only for finding someone inside Wabot
- Your code is shown on New Chat screen and in **Settings > My Private Chat Code**
- Copy + Regenerate your code from Settings

### 💬 Live One-on-One
- Real-time 1-to-1 private chat
- Online now / Last seen
- Typing... indicator
- Sent ✓ / Delivered ✓✓ / Seen (blue ticks)
- Unread badges
- Live pill when both users are online

### 👥 Group Chat Live
- Press **Group Chat Live** to enter the group
- WhatsApp-style group: names, avatars, time, your messages on the right
- Create your own group: **New Group → Name → Pick Members**
- My Groups list

### 🎨 Themes & Wallpapers
- **Settings > Theme:** Purple (default), Dark, Light, Green, Blue, Pink
- **Settings > Chat Wallpaper:** Purple Gradient, Dark Dots, Light, Green Leaves, Blue Waves, Pink + solid colors
- Theme + wallpaper save per user

### 🤖 Bot Chat
- Wabot Bot with auto-replies
- Quick replies: Hi, Price list, How it works, Talk to human
- Toggle auto-reply in Settings

---

## 🚀 How It Works

```
Intro Screen (Wabot Icon)
   ↓ Get Started
Login (Email / Sign Up / Anonymous + Name)
   ↓
New Chat (Home)
   ↓ Enter Private Code
Live One-on-One Chat
```

> After login, Wabot takes you to **New Chat**, NOT Group Chat or Live Chat.
> Group / Live are only opened when you press them.

---

## 🛠️ Tech Stack

- HTML / CSS / JavaScript (Single-page app)
- Firebase Authentication (Email/Password + Anonymous)
- Firebase Realtime Database
- Firebase Hosting / GitHub Pages ready

---

## 📦 Setup For GitHub

### 1. Clone / Download
```bash
git clone https://github.com/<your-username>/wabot.git
cd wabot
```

### 2. Files in this repo
```
index.html          # Main Wabot app
wabot-icon.png      # App icon (purple robot + crown + W bubble)
README.md           # This file
```

### 3. Firebase Setup (Important)
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a project (or use your existing project)
3. Go to **Authentication > Sign-in method** and enable:
   - **Email/Password**
   - **Anonymous**
4. Go to **Realtime Database > Create Database > Start in test mode** (for demo)
5. Go to **Project Settings > Your apps > Web** and copy your `firebaseConfig`
6. Paste it into `index.html` where you see:
```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT-default-rtdb.firebaseio.com",
  projectId: "YOUR_PROJECT",
  storageBucket: "YOUR_PROJECT.firebasestorage.app",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

> ⚠️ Do NOT commit a real production API key with open database rules to a public repo if you are going live. Use Firebase Rules to lock it down.

### 4. Run Locally
Just open `index.html` in your browser, or:
```bash
npx serve .
# or
python -m http.server 8000
```

### 5. Deploy to GitHub Pages
1. Push to GitHub
2. Go to **Settings > Pages**
3. Source: **Deploy from a branch** → `main` → `/ (root)`
4. Save — your link will be `https://<your-username>.github.io/wabot/`

---

## 📱 How To Use

1. Open the app → See **Intro** → Tap **Get Started**
2. Login with Email or **Anonymous + Your Name**
3. You land on **New Chat**
4. Copy your **Private Code** and send it to a friend
5. Ask your friend for their code → Enter it → **Start Chat**
6. Chat live one-on-one
7. For group: Tap **Group Chat Live**

---

## 🔒 Privacy

- No phone number is collected
- Private Code is not a phone number
- Private chats are only between the 2 users who started them
- No video / camera in this version — text only

---

## 🗺️ Roadmap

- [x] Intro + Login (Email + Anonymous + Name)
- [x] Private Code to start New Chat
- [x] Live One-on-One
- [x] Group Chat Live
- [x] Themes + Wallpapers
- [x] Bot Chat
- [ ] Voice notes
- [ ] Image messages
- [ ] Group Admin controls

---

## 👤 Author

**Wareez / Wabot**
Built for private, fast, live chatting.

---

## 📄 License

MIT License — free to use, modify and share.
