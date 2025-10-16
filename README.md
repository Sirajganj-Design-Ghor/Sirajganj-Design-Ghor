
# Sirajganj Design Ghor
Basic Vite + React demo site for selling visiting cards. Includes Capacitor instructions to build an Android APK locally.

## What's included
- Vite React app (src/)
- public/assets/ (3 placeholder product images)
- package.json (dev + deps)
- README with steps to run, deploy, and build Android APK using Capacitor.

## Quick local run (on your PC)
1. Install Node.js (>=18).
2. Extract the project.
3. In project folder, run:
   ```bash
   npm install
   npm run dev
   ```
4. Open http://localhost:5173

## Build for production
```bash
npm run build
# the production files will be in dist/
```

## Deploy to Netlify / Vercel
- For Netlify: Connect repo or drag 'dist' folder to Netlify deploy or set build command: `npm run build` and publish directory `dist`.
- For Vercel: `npm run build` and Vercel will serve the built app.

## Create Android APK (using Capacitor) - local steps
1. Install Capacitor CLI:
   ```bash
   npm install @capacitor/cli @capacitor/core
   ```
2. Build the web app:
   ```bash
   npm run build
   ```
3. Initialize Capacitor (run once):
   ```bash
   npx cap init sirajganj-design-ghor com.sirajganj.designghor
   ```
4. Copy web build to native:
   ```bash
   npx cap copy
   ```
5. Add Android platform:
   ```bash
   npx cap add android
   ```
6. Open Android project in Android Studio:
   ```bash
   npx cap open android
   ```
7. In Android Studio: build > Generate Signed Bundle / APK to produce your APK.

> Note: Building signed APK requires Android SDK and JDK installed on your PC. I cannot build the APK from here, but these steps will produce a working Android project ready to build locally.

## Payment integration (Bkash / Nagad)
This demo uses a client-side form only. To accept payments you must implement a server (Node/PHP) and integrate official Bkash/Nagad SDKs and credentials. I can help integrate those server-side endpoints.

Contact: mdsaimrana981@gmail.com
