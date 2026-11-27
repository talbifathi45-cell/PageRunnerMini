# PageRunner Mini

Test app: pastes a prompt into the Gemini app and presses Send.

## Build
1. Install Android Studio. Open this folder (File > Open). Let Gradle sync.
2. Plug in the phone (USB debugging on) and press Run, or Build > Build APK(s).

## Use
1. Open the app, paste a prompt, press "Run test".
2. First time: it opens Accessibility settings. Enable "PageRunner Mini", go back, press "Run test" again.
3. Gemini opens, the prompt is typed and sent. Come back to the app to read the status and log.

If a button is not found, the log lists the clickable nodes (text, description, id). Send that list so the selectors can be fixed.

## Build without a computer (GitHub Actions)
1. Create a free GitHub account and a new repository named PageRunnerMini.
2. Upload ALL the files of this folder, including the hidden .github folder, to the repository (branch main).
3. Open the Actions tab, run "Build APK" (or it starts by itself after the upload).
4. When it is green, open the run, download the artifact "PageRunnerMini-apk" (a ZIP), unzip it and install app-debug.apk on the phone (allow "install unknown apps").
