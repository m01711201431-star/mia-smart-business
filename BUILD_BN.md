# MIA SMART BAKI KHATA Android build guide (বাংলা)

এই ফোল্ডারটি Android Studio project। এই পরিবেশে Android SDK/Gradle build tool নেই, তাই APK binary তৈরি/পরীক্ষা করা হয়নি।

1. Android Studio ইনস্টল করুন এবং এই ফোল্ডারটি Open করুন।
2. SDK Manager থেকে Android SDK Platform 35 ও Build Tools ইনস্টল করুন।
3. Gradle sync শেষ হলে Build > Build Bundle(s) / APK(s) > Build APK(s) চাপুন।
4. APK সাধারণত `app/build/outputs/apk/debug/app-debug.apk` এ তৈরি হবে।

Firebase-এর configuration এই web app-এর config ফাইলে রয়েছে। APK build হওয়া মানেই Firebase sign-in/sync বা database security পরীক্ষা সম্পন্ন নয়। বাস্তব কাস্টমার তথ্য ব্যবহারের আগে security rules ও multi-device sync পরীক্ষা করুন।
