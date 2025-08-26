# Cobros Hawaii WebView App (Android)

Pequeña app Android tipo WebView que carga tu Laravel en: **https://tu-dominio.com**

## Cambia la URL
Edita en `app/src/main/java/com/cobroshawaii/app/MainActivity.kt`:
```kotlin
webView.loadUrl("https://tu-dominio.com")
```
pon tu dominio (ej. `https://app.cobroshawaii.com`).

## Construir
1. Abre este folder en **Android Studio** (Giraffe/Koala o superior).
2. Deja que sincronice Gradle.
3. Conecta un dispositivo o usa un emulador.
4. `Run` ▶ ó `Build > Build APK`.

Permite:
- JS, almacenamiento DOM, descargas (PDF), subida de archivos.
- Manejo de back (volver).
- URLs externas se abren en el navegador del sistema.

> Requiere **HTTPS** válido en tu dominio.
