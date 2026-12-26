# Ride Pro Plus — मोबाइल से Cloud Build

यह पैकेज आपके पुराने Android source project को GitHub Actions पर build करने के लिए तैयार किया गया है। यह अभी repaired/verified APK नहीं है। Build तभी सफल होगा जब पुराने dependencies और source code compile होंगे।

## मोबाइल से APK बनाने के चरण
1. Chrome में https://github.com खोलें और sign in करें (खाता न हो तो बनाएं)।
2. New repository बनाएं, नाम `ridepro-driver-test` रखें, Private चुनें।
3. Repository में Add file → Upload files चुनकर इस ZIP को पहले अपने फोन में extract करें, फिर उसके अंदर की सभी project files/folders upload करें। ZIP file को सीधे repository में upload न करें।
4. Commit changes करें।
5. Repository के Actions tab में `Build Ride Pro Plus APK` चुनें और Run workflow दबाएं।
6. Build सफल होने पर workflow run खोलें। नीचे Artifacts में `ride-pro-plus-debug-apk` डाउनलोड करें और ZIP खोलकर `app-debug.apk` फोन में install करें।

## जरूरी सावधानियां
- यह debug/test APK होगा, Play Store या public distribution के लिए signed release APK नहीं।
- APK में Firebase configuration मौजूद है; Firebase Realtime Database और Storage Rules को सुरक्षित किए बिना असली customer/driver data के साथ टेस्ट न करें।
- इस workflow से build कराने का अर्थ यह नहीं कि app के सभी runtime bugs ठीक हो गए। Login, OTP, location, booking, notifications और Firebase access को अलग-अलग test करना होगा।
- अगर build fail हो, Actions run का पूरा error log भेजें; उसी error के आधार पर अगला fix किया जाएगा।
