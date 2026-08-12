# StoreBarcode Android V2

نسخة Android مخصصة لقراءة باركود المنتجات بكاميرا الهاتف وإرسال الرقم إلى برنامج الكمبيوتر عبر Wi-Fi/LAN.

## Codemagic
- Branch: main
- Workflow: android-debug
- Artifact: app/build/outputs/apk/debug/app-debug.apk

## الاتصال
اكتب في التطبيق عنوان الكمبيوتر، مثال:
http://192.168.1.20:5000

التطبيق يرسل:
POST /api/mobile/scan

JSON:
{"barcode":"6223001234567"}
