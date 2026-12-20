MY STOCK MANAGER — ANDROID APK PROJECT

ဒီ ZIP သည် Android APK ထုတ်ရန် Capacitor project source ဖြစ်သည်။ APK ဖိုင်ကိုယ်တိုင် မဟုတ်သေးပါ။

အရေးကြီး — Firebase config မထည့်ရသေးပါ။ www/firebase-config.js ကိုဖွင့်ပြီး Firebase Console မှ Web App config အမှန်များဖြင့် အစားထိုးပါ။ YOUR_API_KEY စသည့် placeholder များကို မထားပါနှင့်။

Firebase လိုအပ်ချက်များ
1) Firebase Console > Project settings > General > Your apps > Add app > Web (</>) ကို Register လုပ်ပါ။ Android app ကိုလည်း သီးခြားထားနိုင်သည်။
2) Web app ၏ firebaseConfig ကို www/firebase-config.js ထဲထည့်ပါ။
3) Authentication > Sign-in method > Email/Password ကို Enable လုပ်ပါ။
4) Firestore Database ဖန်တီးပါ။
5) firestore.rules ကို Firestore Rules ထဲ Publish လုပ်ပါ။
6) Authentication ထဲ Admin/Staff accounts ဖန်တီးပြီး users collection တွင် UID document တစ်ခုစီ ထည့်ပါ။ role field ကို admin သို့မဟုတ် staff သတ်မှတ်ပါ။

APK Build (Windows / Mac / Linux)
လိုအပ်သည်: Node.js LTS, Android Studio, Android SDK, Android SDK Platform/Build Tools.

1) ZIP ကို ကွန်ပျူတာတွင် Extract လုပ်ပါ။
2) Project folder ထဲ Terminal / Command Prompt ဖွင့်ပါ။
3) Run: npm install
4) Run: npx cap add android
5) Run: npx cap sync android
6) Run: npx cap open android
7) Android Studio တွင် Gradle Sync ပြီး Build > Build Bundle(s) / APK(s) > Build APK(s) ကိုရွေးပါ။
8) APK ကို android/app/build/outputs/apk/debug/app-debug.apk တွင် ရနိုင်ပါမည်။

မှတ်ချက်
- ဒီ project သည် သင့်လက်ရှိ Stock Manager HTML app ကို Android WebView app အဖြစ် ထည့်သွင်းထားသည်။
- Firebase SDK သည် internet ချိတ်ဆက်မှု လိုအပ်သည်။
- APK ကို ဒီနေရာတွင် compile မလုပ်ရသေးပါ။ Android SDK/Gradle build environment မရှိသဖြင့် source project ကိုသာ ပြင်ဆင်ထားသည်။
- Package ID ကို Firebase Android registration တွင် ပြထားသော com.nazco.warehouse အတိုင်း သတ်မှတ်ထားသည်။


STAFF SELF-REGISTRATION (AUTO-APPROVED)
- Login စာမျက်နှာမှ Staff Account အသစ်ဖွင့်ရန် ကိုနှိပ်ပြီး Email/Password ဖြင့် Register လုပ်နိုင်သည်။
- Register အောင်မြင်လျှင် users/{uid} တွင် role=staff ကို အလိုအလျောက် ဖန်တီးမည်။
- အရေးကြီး: ဤ ZIP ထဲရှိ firestore.rules အသစ်ကို Firebase Console > Firestore Database > Rules တွင် အစားထိုးပြီး Publish လုပ်ပါ။ Rules မတင်ရသေးလျှင် Registration profile ဖန်တီးမှု permission-denied ဖြစ်မည်။
- Self-registration သည် staff role သာ ဖန်တီးခွင့်ရှိပြီး client မှ admin role သတ်မှတ်ခြင်းကို Rules က ပိတ်ထားသည်။
