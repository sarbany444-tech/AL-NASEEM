# AL-NASEEM (النسيم) — پاکێجی بڵاوکردنەوە لە App Store و Google Play

## زانیارییە گرنگەکان بۆ پڕکردنەوەی فۆڕمەکانی Apple و Google
- **Bundle ID (iOS) / Package Name (Android):** `app.alnaseem.islamic`
- **App Name:** AL-NASEEM — النسيم
- **لینکی ئەپەکە:** https://ais-dev-fmug44a272at3f5f2mbvnn-768852578776.europe-west1.run.app
- **Privacy Policy URL:** https://ais-dev-fmug44a272at3f5f2mbvnn-768852578776.europe-west1.run.app/privacy
- **Terms of Service URL:** https://ais-dev-fmug44a272at3f5f2mbvnn-768852578776.europe-west1.run.app/terms
- **Support URL (App Store):** https://ais-dev-fmug44a272at3f5f2mbvnn-768852578776.europe-west1.run.app/support
- **Account Deletion URL (Google Play):** https://ais-dev-fmug44a272at3f5f2mbvnn-768852578776.europe-west1.run.app/delete-account
- **ئیمەیڵی پشتگیری:** taneshtbany@gmail.com
- **ئایکۆنی App Store (1024x1024 بێ شەفافیەت):** `icons/app-icon-1024.png`

---

## هەنگاوەکانی بڵاوکردنەوە لە Apple App Store (لەسەر Mac + Xcode)

1. ئەم فایلە ZIP ـە لەسەر کۆمپیوتەرێکی **Mac** بکەرەوە.
2. Terminal لە ناو فۆڵدەری `al-naseem-appstore-package` بکەرەوە و ئەم فەرمانانە لێبدە:
   ```bash
   npm install
   npm run setup:ios
   npm run open:ios
   ```
3. لە Xcode:
   - لە بەشی **Signing & Capabilities** هەژماری Apple Developer ـەکەت هەڵبژێرە و دڵنیابە Bundle Identifier یەکسانە بە `app.alnaseem.islamic`.
   - لە `ios/App/App/Assets.xcassets/AppIcon` وێنەی `icons/app-icon-1024.png` دابنێ.
   - لە `ios/App/App/Info.plist` ڕێگەپێدانەکانی ناو فایلی `ios-Info-plist-permissions.xml` زیاد بکە.
4. لە سەرەوەی Xcode بڕۆ سەر **Any iOS Device (arm64)** ← کلیک لە **Product → Archive** ← **Distribute App → App Store Connect**.
5. لە App Store Connect پەڕەکانی Privacy/Support/Terms ـی سەرەوە دابنێ و بینێرە بۆ پێداچوونەوە (Submit for Review).

---

## هەنگاوەکانی بڵاوکردنەوە لە Google Play Store (Android Studio)

1. لە ناو فۆڵدەری `al-naseem-appstore-package` ئەم فەرمانانە لێبدە:
   ```bash
   npm install
   npm run setup:android
   npm run open:android
   ```
2. لە Android Studio:
   - ڕێگەپێدانەکانی ناو `android-permissions.xml` بخەرە ناو `AndroidManifest.xml`.
   - ئایکۆنەکانی ناو فۆڵدەری `icons/` دابنێ بە **File → New → Image Asset**.
   - بڕۆ سەر **Build → Generate Signed Bundle / APK → Android App Bundle (.aab)**.
3. فایلی `.aab` لە **Google Play Console** ئەپلۆد بکە.
