# 🚀 Splash Screen en Flutter con `flutter_native_splash`

Este proyecto implementa una **pantalla de carga (Splash Screen)** utilizando el paquete [`flutter_native_splash`](https://pub.dev/packages/flutter_native_splash).  
La configuración permite generar automáticamente el splash tanto en **Android** como en **iOS**.

> 📖 Basado en el tutorial de **FlutterCraft**: [Cómo crear Splash Screen en Flutter](https://www.youtube.com/watch?v=U1BErwaE3zo)

---

## 📦 Instalación del paquete

1. Abre tu archivo `pubspec.yaml`.
2. Añade la dependencia en la sección de **dev_dependencies**: (la version puede variar, utiliza la más reciente)

```yaml
dev_dependencies:
    flutter_native_splash: ^2.4.6 
```

3. Activa los assets en el archivo `pubspec.yaml` si utilizas imágenes personalizadas como logo:

```yaml
flutter:
    assets:
    - assets/logo.png
    - assets/branding.png
    - assets/dark_logo.png
    - assets/dark_branding.png
    - assets/android_logo.png
    - assets/android_branding.png
```

4. Ejecuta el siguiente comando en la terminal para aplicar los cambios:

```bash
flutter pub get
```

5. Crea el archivo `splash_screen.yaml` en la raíz de tu proyecto y añade la siguiente configuración:

```yaml
flutter_native_splash:
  android: true
  ios: true
  web: false
  # general for IOS
  image: assets/logo.png
  color: "#d4e4ed"
  branding: assets/branding.png
  # dark mode
  image_dark: "assets/logo_dark.png"
  color_dark: "#1c1c1c"
  branding_dark: "assets/branding_dark.png"
  # especific for android 12
  android_12:
    image: "assets/android_logo.png"
    color: "#d4e4ed"
    branding: "assets/android_branding.png"
```

6. Ejecuta el siguiente comando para generar el splash screen:

```bash
dart run flutter_native_splash:create --path=splash_screen.yaml
```

6. Cada vez que realices modificaciones en el splash_screen.yaml, ejecuta nuevamente el siguiente comando:

```bash
dart run flutter_native_splash:create --path=splash_screen.yaml
```

7. ¡Listo! Ahora puedes ejecutar tu aplicación y deberías ver la pantalla de carga personalizada al iniciar la app.

8. Si deseas realizar más cambios en la pantalla de carga, simplemente edita el archivo `splash_screen.yaml` y repite el paso 6.

9. Si deseas eliminar la pantalla de carga, simplemente elimina el archivo `splash_screen.yaml` y ejecuta el siguiente comando:

```bash
dart run flutter_native_splash:remove
```

## 📝 Resultado

- **Android:** se generan recursos en `android/app/src/main/res/`
- **iOS:** se actualiza automáticamente el `LaunchScreen.storyboard`
- **Flutter:** no necesitas escribir código extra; la splash se muestra al iniciar la aplicación