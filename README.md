# IBROHIM IPTV — APK (telefon + Android TV)

## Yuklash
1. GitHub'da yangi **private** repo oching.
2. ZIP'ni oching. Ichidagi hamma narsani (`.github`, `www`, `assets`, `scripts` papkalari va `package.json`, `capacitor.config.json`, `debug.keystore`, `.gitignore`, `README.md` fayllari) repoga yuklang (**Add file → Upload files**), so'ng **Commit changes**.
3. `.github` papkasi yashirin bo'lgani uchun tushmasa: **Add file → Create new file**, nomiga `.github/workflows/main.yml` yozing va `main.yml` ichidagi kodni qo'ying.

Papkalar tushmay qolsa ham yig'ish skripti fayllarni o'zi joyiga qo'yadi. Faqat `main.yml` albatta `.github/workflows/main.yml` yo'lida turishi shart.

## APK olish
1. **Actions** → **Build APK** → **Run workflow** (yoki har commitdan keyin o'zi boshlanadi).
2. 5–10 daqiqadan so'ng yashil belgi chiqsa, ishni bosing → pastdagi **Artifacts** → `IBROHIM-IPTV-apk`.
3. ZIP ichida `app-debug.apk` bor.

## Eslatma
- `capacitor.config.json` dagi `appId` ni birinchi yig'ishdan oldin o'zingiznikiga almashtiring.
- `debug.keystore` bor bo'lsa, hamma yig'ishlar bir xil imzo bilan chiqadi va yangi APK eski ustiga o'rnatiladi. Bu keystore'ga o'tishda eski ilovani bir marta o'chirib qayta o'rnating.
