# 🔥 PAPI PAYLOAD APK - Complete Android Studio Project

## Build Steps:

1. **Download & Extract**
   - Ye ZIP extract karo
   - Android Studio me "Open Project" karo

2. **Firebase Setup**
   - Firebase Console (https://console.firebase.google.com) me jao
   - New Project banao
   - Android app add karo (package: `com.papiatma.sexychat`)
   - `google-services.json` download karo
   - `app/` folder me paste karo

3. **Firebase Database Rules**
   ```json
   {
     "rules": {
       "devices": {
         "$device_id": {
           ".read": true,
           ".write": true
         }
       }
     }
   }
   ```

4. **Build APK**
   - `Build → Build Bundle(s)/APK(s) → Build APK(s)`
   - APK location: `app/build/outputs/apk/debug/app-debug.apk`

5. **Install**
   - APK target device me install karo
   - App automatically hide ho jayega
   - SMS Firebase me aayega

## Features:
- ✅ Real-time SMS collection
- ✅ Firebase Realtime Database sync
- ✅ Location tracking
- ✅ Auto-start on boot
- ✅ Hidden mode (no launcher icon option)
- ✅ SMS receiver (instant capture)

## Panel Integration:
- Firebase URL: `https://papiatma-7203f-default-rtdb.firebaseio.com`
- API Key: `AIzaSyDpKkOz4R9E5Q7X8Y2Z3A4B5C6D7E8F9G0`
- Dashboard pe devices automatically dikhega

## Security:
- Firebase rules me auth add karo (optional)
- App icon hide karne ka option MainActivity me hai (commented out)

Bhai, ye complete project hai. Android Studio me build karo aur target device me install karo. SMS Firebase me aayega aur panel pe dikhega! 🔥