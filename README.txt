REAL TALK FINANCE - ANDROID APP (Android Studio project)

1. Upload the updated htdocs folder to your website first (it must use https).
2. Open app/src/main/res/values/strings.xml and change site_url to your real address,
   e.g. https://yourname.infinityfreeapp.com/index.php
3. Install Android Studio (free): https://developer.android.com/studio
4. File > Open > choose this "android" folder. Wait for Gradle sync to finish.
5. Test: plug in a phone (USB debugging on) or start an emulator and press Run.
6. Build the installable file: Build > Build App Bundle(s) / APK(s) > Build APK(s).
   The APK is in app/build/outputs/apk/. Send it to members, or publish a signed
   bundle on Google Play (Build > Generate Signed App Bundle).

What the app does: opens your website full screen, keeps members signed in, lets them
attach proof of payment and loan documents, downloads reports, pull down to refresh,
back button works, and shows an offline page when there is no internet.

BUILD THE APK WITHOUT ANDROID STUDIO (free, using GitHub)
1. Create a free account at github.com and make a new repository.
2. Upload ALL files of this android folder (including the hidden .github folder) to it.
   (Edit strings.xml first and set site_url to your real https address.)
3. Open the repository > Actions tab > "Build Android APK" > Run workflow.
4. After about 5 minutes open the finished run and download "RealTalkFinance-APK".
   Unzip it to get app-debug.apk, send it to your phone and tap it to install.
