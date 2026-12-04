# Zeeshan Bill Printer (Android APK)

iTech portable thermal printer par bill print karne wali app.

## APK kaise banayen (GitHub par)

1. GitHub par new repository banao (Public ya Private).
2. Is folder ki saari files upload karo (`.github` folder samet).
3. Repository me **Actions** tab kholo -> **Build APK** -> **Run workflow**
   (ya code push karte hi khud chal jata hai).
4. 4-6 minute baad run complete hoga. Run kholo, neeche **Artifacts** me
   `zeeshan-bill-printer-apk` download karo.
5. Zip khol kar `app-debug.apk` phone me install karo
   (Settings me "Install unknown apps" allow karna hoga).

## Use

- Printer ON karo aur phone Bluetooth me ek bar pair karo.
- App me Bill tab par items likho, Preview tab par **Print via Bluetooth**.
- Pehli bar printer list se chunna hoga, agli bar khud connect hoga.
- Printer badalna ho to **Change printer** dabao.
- Saare bills SQLite database me phone par save hote hain (History tab).

## App badalna

Saara code `www/index.html` me hai. Isay edit karke push karo, naya APK ban jayega.
