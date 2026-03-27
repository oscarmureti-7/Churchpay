# ✝ ChurchPay — Church Contribution Management System

A complete church financial management web app with M-Pesa integration, member management, contribution tracking, and reports.

---

## 🚀 STEP-BY-STEP DEPLOYMENT GUIDE

### Option 1: Deploy to Vercel (FREE — Recommended, 5 minutes)

1. **Create GitHub account** at github.com (free)
2. **Create new repository** → upload all files in this folder
3. **Go to vercel.com** → Sign up free → "Add New Project"
4. **Import your GitHub repo** → Click **Deploy**
5. ✅ Your live URL: `https://churchpay-xxxx.vercel.app`
6. **Custom domain** (optional): In Vercel → Settings → Domains → Add `churchpay.co.ke`

### Option 2: Deploy to Netlify (FREE — Also great)

1. Go to **netlify.com** → Sign up free
2. Drag and drop the **build/** folder (run `npm run build` first)
3. ✅ Live instantly at `https://churchpay.netlify.app`

---

## 📱 GOOGLE PLAY STORE GUIDE

### Prerequisites
- Google Play Developer Account: **$25 one-time** at play.google.com/console
- Node.js installed on your computer

### Steps
```bash
# 1. Install Expo (React Native framework)
npm install -g expo-cli eas-cli

# 2. Create new Expo project
npx create-expo-app ChurchPayMobile
cd ChurchPayMobile

# 3. Copy your App.js logic and adapt for React Native
# 4. Login to Expo
eas login

# 5. Build Android APK
eas build --platform android

# 6. Upload the .aab file to Google Play Console
# 7. Fill in store listing, screenshots, description
# 8. Submit → Review takes 3-7 days
```

---

## 💰 GOOGLE ADSENSE SETUP (Web Ads)

1. Go to **adsense.google.com**
2. Sign in with your Google account
3. Add your website: `https://yourchurchpay.vercel.app`
4. Copy your **Publisher ID** (looks like: `ca-pub-1234567890123456`)
5. Open `public/index.html` and uncomment the AdSense script block
6. Replace `ca-pub-XXXXXXXXXXXXXXXX` with your actual Publisher ID
7. Wait 1-3 days for AdSense approval
8. Once approved, ads will appear in the AdBanner slots in the app

## 📱 ADMOB SETUP (Mobile App Ads)

1. Go to **admob.google.com**
2. Create account → Add App → Android
3. Get your **App ID** (ca-app-pub-XXXX~YYYY)
4. Install: `npm install react-native-google-mobile-ads`
5. Add to `app.json`:
```json
{
  "plugins": [
    ["react-native-google-mobile-ads", {
      "androidAppId": "ca-app-pub-XXXX~YYYY"
    }]
  ]
}
```

---

## 📡 M-PESA LIVE INTEGRATION (Safaricom Daraja)

### Get Credentials
1. Go to **developer.safaricom.co.ke**
2. Create account → Create App
3. Get: `Consumer Key`, `Consumer Secret`, `Shortcode`, `Passkey`

### STK Push API Call (Node.js Backend)
```javascript
// Install: npm install axios
const axios = require('axios');

async function sendMpesaSTKPush({ phone, amount, ref }) {
  // 1. Get access token
  const auth = Buffer.from(`${CONSUMER_KEY}:${CONSUMER_SECRET}`).toString('base64');
  const tokenRes = await axios.get('https://api.safaricom.co.ke/oauth/v1/generate?grant_type=client_credentials', {
    headers: { Authorization: `Basic ${auth}` }
  });
  const token = tokenRes.data.access_token;

  // 2. Generate password
  const timestamp = new Date().toISOString().replace(/[^0-9]/g,'').slice(0,14);
  const password  = Buffer.from(`${SHORTCODE}${PASSKEY}${timestamp}`).toString('base64');

  // 3. Send STK Push
  const res = await axios.post('https://api.safaricom.co.ke/mpesa/stkpush/v1/processrequest', {
    BusinessShortCode: SHORTCODE,
    Password: password,
    Timestamp: timestamp,
    TransactionType: 'CustomerPayBillOnline',
    Amount: amount,
    PartyA: phone,
    PartyB: SHORTCODE,
    PhoneNumber: phone,
    CallBackURL: 'https://yourapp.vercel.app/api/mpesa-callback',
    AccountReference: ref,
    TransactionDesc: 'Church Contribution'
  }, { headers: { Authorization: `Bearer ${token}` } });

  return res.data;
}
```

---

## 🛠 LOCAL DEVELOPMENT

```bash
# Install dependencies
npm install

# Start dev server (opens at http://localhost:3000)
npm start

# Build for production
npm run build
```

---

## 📋 FEATURES

- ✅ Church Registration (name, reg number, pastor, location)
- ✅ Member Management (add, search, activate/deactivate, cell groups)
- ✅ Contribution Recording (M-Pesa STK Push, Cash, Bank, Cheque)
- ✅ M-Pesa Integration UI with confirmation flow
- ✅ Contribution Categories (Tithe, Offering, Building Fund, Welfare, Missions)
- ✅ Filtering by method, category, status
- ✅ Dashboard with real-time totals & charts
- ✅ Reports with member rankings and category breakdowns
- ✅ Google AdSense integration points
- ✅ Mobile responsive design

---

## 🌐 WEBSITE NAME

**ChurchPay** — `churchpay.co.ke` or `churchpay.vercel.app`

---

© 2025 ChurchPay · Built with React · M-Pesa by Safaricom Daraja
