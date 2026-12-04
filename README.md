# ألعاب عاصم جاد | Asem Gad Games

ألعاب أندرويد صغيرة من قناة **Asem Gad** على يوتيوب (@asemgad677).
Small Android games from the **Asem Gad** YouTube channel (@asemgad677).

- بدون إعلانات | No ads
- بدون جمع بيانات | No data collected
- الألعاب الثلاثة الأولى بدون أي صلاحيات ومن غير إنترنت | The first three games request no permissions and work fully offline
- لعبة الرماية بتطلب إذن الإنترنت بس عشان تحمّل خط Cairo من Google Fonts، وبتشتغل من غيره | The shooting game requests the internet permission only to load the Cairo font from Google Fonts, and works without it

## التحميل | Download

| اللعبة / Game | تحميل مباشر / Direct download | SHA-256 |
|---|---|---|
| اجري يا بطل / Run, Hero! | [run.apk](https://github.com/asemgad677/asem-games/releases/download/run-v1.0/run.apk) | `6c36ded058397208fadb3c492b8e0c2183693d3ce704e2521f6173e10fe2d814` |
| حزّورة / Riddle | [riddle.apk](https://github.com/asemgad677/asem-games/releases/download/riddle-v1.0/riddle.apk) | `5031eafa2d7670538860bb0f620b8cdb4726c43150c1c8770013f5aa9f743969` |
| عويجه الطيّار / Awaija the Pilot | [awaija.apk](https://github.com/asemgad677/asem-games/releases/download/awaija-v1.0/awaija.apk) | `197e7a303e5d8688446e77008ccd3b070740845a17b98cd9699bd2088a3318a1` |
| لعبة الرماية / Shooting Game | [shooting.apk](https://github.com/asemgad677/asem-games/releases/download/shooting-v1.0/shooting.apk) | `a6c794a10e790629fb200ada412cd6743df94e3eeec65e65575345bda478f12e` |

## التثبيت (أندرويد) | Install (Android)

1. اضغط على رابط اللعبة من موبايلك لتنزيل ملف `.apk`.
2. افتح الملف. لو طلب منك، اسمح بالتثبيت من "مصادر غير معروفة" لتطبيق المتصفح أو مدير الملفات.
3. ممكن تظهر رسالة تحذير من Google Play Protect. ده طبيعي لأن الألعاب موقّعة توقيعاً ذاتياً (لعبة الرماية نسخة debug بتوقيع تجريبي) ومش منزّلة من Google Play. اختار "تثبيت على أي حال".
4. لو حبيت تتأكد إن الملف سليم، قارن بصمة SHA-256 من الجدول فوق.

1. Tap a game's link on your phone to download the `.apk` file.
2. Open it. If asked, allow installs from unknown sources for your browser or file manager.
3. Google Play Protect may show a warning. This is expected: the games are self-signed and are not distributed through Google Play. Choose "Install anyway".
4. To check the file, compare its SHA-256 with the table above.

## الكود | Source

`games/shooting.html` هي صفحة لعبة الرماية (اللي بتتغلّف جوه الـ APK). مفتاح التوقيع مش جزء من المستودع.
`games/shooting.html` is the shooting game's page, which its APK wraps. The signing key is not part of this repository.

كل لعبة ليها Release مستقل | Each game has its own Release: [run-v1.0](https://github.com/asemgad677/asem-games/releases/tag/run-v1.0), [riddle-v1.0](https://github.com/asemgad677/asem-games/releases/tag/riddle-v1.0), [awaija-v1.0](https://github.com/asemgad677/asem-games/releases/tag/awaija-v1.0), [shooting-v1.0](https://github.com/asemgad677/asem-games/releases/tag/shooting-v1.0).
