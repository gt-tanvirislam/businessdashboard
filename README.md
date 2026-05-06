# 🧵 BD Fashion Dashboard

Bangladesh Clothing Business — Sales, Orders, Profit & Customer Dashboard

Built with **React + Vite** (Web) and **React Native / Expo** (Phone App)

---

## 🌐 Web Version — Run করার নিয়ম

### Step 1: Node.js install করুন
👉 https://nodejs.org থেকে **LTS version** download করুন

### Step 2: Project download করুন
```bash
git clone https://github.com/YOUR_USERNAME/bd-fashion-dashboard.git
cd bd-fashion-dashboard
```

### Step 3: Dependencies install করুন
```bash
npm install
```

### Step 4: Start করুন
```bash
npm run dev
```
Browser এ যান: **http://localhost:5173**

### Step 5: Build করুন (Deploy করতে)
```bash
npm run build
```
`dist/` folder টি Netlify / Vercel এ upload করুন — **FREE hosting!**

---

## 📱 Phone App বানানোর নিয়ম (React Native + Expo)

### Step 1: Expo CLI install করুন
```bash
npm install -g expo-cli
```

### Step 2: নতুন Expo project বানান
```bash
npx create-expo-app BDFashionApp
cd BDFashionApp
```

### Step 3: Dependencies install করুন
```bash
npx expo install react-native-svg
npm install victory-native recharts
npm install @react-navigation/native @react-navigation/bottom-tabs
npx expo install react-native-screens react-native-safe-area-context
```

### Step 4: AsyncStorage install করুন (data save রাখতে)
```bash
npx expo install @react-native-async-storage/async-storage
```

### Step 5: App চালু করুন
```bash
npx expo start
```
আপনার phone এ **Expo Go** app install করুন (Play Store থেকে), তারপর QR code scan করুন।

### Step 6: APK বানান (Android phone এ install করতে)
```bash
npx expo build:android
# অথবা নতুন পদ্ধতি:
npx eas build --platform android
```

---

## 🆓 FREE Deploy করুন

### Web (Browser):
| Platform | Link | কীভাবে |
|----------|------|--------|
| **Netlify** | netlify.com | `dist/` folder drag & drop |
| **Vercel** | vercel.com | GitHub connect করুন |
| **GitHub Pages** | pages.github.com | Free hosting |

### Phone App (Android APK):
| Platform | Link | কীভাবে |
|----------|------|--------|
| **Expo EAS** | expo.dev | Free APK build |
| **Play Store** | play.google.com | $25 one-time fee |

---

## 📁 Project Structure

```
bd-fashion-dashboard/
├── index.html                  # Web entry point
├── package.json                # Dependencies
├── vite.config.js              # Build config
├── README.md                   # এই file
└── src/
    ├── main.jsx                # App entry (storage setup)
    └── components/
        └── SalesDashboard.jsx  # Main dashboard (সব কিছু এখানে)
```

---

## ✅ Features

- 📊 Dashboard with charts (Revenue, Profit, Sales Trend)
- 📦 Order management + status update
- 👕 Product inventory + low stock alert
- 👥 Customer insights + top buyers
- 💳 bKash / Nagad / COD payment breakdown
- 🔍 Search + Filter (date, category, payment)
- ⬇️ Export CSV
- 💾 Data সবসময় save থাকে (localStorage)

---

## 🛠️ Tech Stack

| Part | Technology |
|------|-----------|
| Web UI | React 18 + Vite |
| Charts | Recharts |
| Storage (Web) | localStorage |
| Storage (App) | AsyncStorage |
| Phone App | React Native + Expo |
| Styling | Inline CSS (no extra library) |

---

## 📞 Support

কোনো সমস্যা হলে GitHub Issues এ জানান।

Made with ❤️ for Bangladesh 🇧🇩
