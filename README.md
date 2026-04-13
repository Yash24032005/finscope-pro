# 📊 FinScope Pro — Smart Finance Dashboard

## Files
- `index.html` → Login / Signup page
- `dashboard.html` → Main dashboard (after login)

## Firebase Setup
1. Go to https://console.firebase.google.com
2. Open your project: **finscope-89307**
3. Go to **Firestore Database** → Create database (Start in test mode)
4. Go to **Authentication** → Enable **Email/Password** provider

## How to Run
Simply open `index.html` in a browser. No server needed.
Or use VS Code Live Server for best results.

## Features
✅ Firebase Auth (Login / Signup)
✅ Firestore Database (Portfolio saved to cloud)
✅ Live market ticker (simulated prices)
✅ Buy / Sell stocks with balance tracking
✅ Portfolio P&L tracking
✅ Activity history
✅ Interactive Chart.js chart
✅ Responsive design

## Firestore Rules (paste in Firebase Console)
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```
