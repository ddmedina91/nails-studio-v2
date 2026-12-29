# Nails Studio Manager v2.0 (APK + Web Booking)

Arquitectura oficial de Fase 1:
- `www/`: Código de la aplicación y portal público de reservas (`?reservar=1`).
- `resources/`: Íconos de alta resolución y pantalla de carga para compilación nativa Android.
- `capacitor.config.json` & `package.json`: Configuración nativa Android (`com.nailsstudio.app`).
- `vercel.json`: Configuración automática para publicar `www/` en Vercel sin marcas de agua.
- `.github/workflows/build-apk.yml`: Fábrica automática en la nube que compila y firma `Nails-Studio-v2.apk`.
