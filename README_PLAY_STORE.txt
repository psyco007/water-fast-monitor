WATER FAST MONITOR - GOOGLE PLAY STORE BUILD GUIDE
====================================================

1. PREREQUISITES (on a Windows, Mac, or Linux computer):
   - Install Node.js (https://nodejs.org)
   - Install Android Studio (https://developer.android.com/studio)

2. BUILD THE ANDROID PROJECT:
   Unzip this folder, open a Terminal / Command Prompt inside it, and run:
     npm install
     npx cap add android
     npx cap sync android
     npx cap open android

3. IN ANDROID STUDIO:
   - Right-click 'app' -> New -> Image Asset -> select 'icon_512.png' to set the launcher icon.
   - Go to Build -> Generate Signed Bundle / APK -> Android App Bundle (.aab).
   - Save your keystore file safely (never lose it—Google Play requires the same key for future updates).

4. IN GOOGLE PLAY CONSOLE (https://play.google.com/console):
   - Create App -> App Name: Water Fast Monitor | Category: Health & Fitness | Free.
   - Under Monetize -> Products -> In-app products -> Create product:
       Product ID: water_fast_pro_499
       Price: INR 499 (One-time)
   - Connect RevenueCat (https://www.revenuecat.com) with entitlement ID: pro
     and Google Play product ID: water_fast_pro_499.
   - Upload your .aab, icon_512.png, and at least 2 phone screenshots.
   - Complete Data Safety (No data collected/shared; all logs stored on-device) and Health Apps declaration.
   - Run Closed Testing (12 testers for 14 days if required for new personal accounts), then submit to Production!
