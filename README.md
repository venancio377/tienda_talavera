# Talavera Dolores: tienda móvil completa

Catálogo, carrito, pagos, perfil de usuario y "Ver en tu espacio" con realidad aumentada.

**Autor:** Jonathan Venancio Aguilar Hernandez  
**Materia:** Desarrollo Móvil Integral · UTNG  
**Basado en:** Manual paso a paso con TDD del Prof. Anastacio Rodríguez García

## Descripción

Para esta actividad armé una tienda móvil de artesanías de talavera de Dolores Hidalgo con Flutter, siguiendo el manual paso a paso con TDD. La app tiene catálogo, carrito, pago, perfil de usuario y la pantalla "Ver en tu espacio", que muestra el jarrón en 3D y lo pone en realidad aumentada con el plugin `model_viewer_plus`.

El proyecto va en tres capas: dominio puro (reglas del negocio en Dart, sin Flutter), datos (memoria, `shared_preferences` y `flutter_secure_storage`) y presentación (ViewModels con `ChangeNotifier` y pantallas). El dinero se maneja en centavos enteros, la tarjeta se valida con el algoritmo de Luhn y el pago pasa por una pasarela simulada con idempotencia, ya que nunca se procesa dinero real.

## Estructura del proyecto

```text
tienda_talavera/
  (raíz)
    pubspec.yaml
  lib/
    dependencias.dart  main.dart
  lib/datos/
    almacenes.dart  auth_simulada.dart  catalogo_memoria.dart  pasarela_simulada.dart
  lib/dominio/
    bloqueo_intentos.dart  carrito.dart  contratos.dart  dinero.dart  direccion.dart  excepciones.dart  orden.dart  producto.dart  servicio_checkout.dart  tarjeta.dart  usuario.dart  validadores.dart
  lib/presentacion/pantallas/
    pantalla_carrito.dart  pantalla_catalogo.dart  pantalla_checkout.dart  pantalla_detalle.dart  pantalla_perfil.dart  pantalla_ver_en_tu_espacio.dart
  lib/presentacion/vm/
    carrito_vm.dart  catalogo_vm.dart  checkout_vm.dart  sesion_vm.dart
  test/
    dominio_test.dart  servicios_test.dart  viewmodels_test.dart
```

## Cómo correrlo

Todo esto se corre desde la terminal de Visual Studio Code, parado en la carpeta de la app. El repo trae solo el código (`lib/`, `test/` y `pubspec.yaml`), por eso el primer paso es generar la plataforma Android:

```bash
flutter create .
flutter pub get
flutter test
flutter run
```

`flutter create .` no pisa el código de `lib/`; solo agrega las carpetas `android/`, `ios/` y las demás que faltan. Si `flutter pub get` se queja de alguna versión, borra esa línea del `pubspec.yaml` y mete el paquete con `flutter pub add`, que siempre elige una versión compatible.

### Configuración de Android

En `android/app/src/main/AndroidManifest.xml` metes el permiso de internet fuera de `<application>`:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

Si pruebas con un servidor local por http, dentro de `<application>` agregas `android:usesCleartextTraffic="true"`. Solo para desarrollo; en producción se usa https.

El modo AR usa Scene Viewer, así que necesita un teléfono compatible con ARCore y la app "Google Play Services for AR". En el emulador se ve el visor 3D, pero el botón de AR no abre la cámara.

El `minSdkVersion` lo checas en la documentación vigente de `model_viewer_plus` (históricamente 21 o superior).

## Generar el APK para el teléfono

Ya con la configuración de Android lista, desde la misma carpeta:

```bash
flutter build apk
```

El archivo queda en `build\app\outputs\flutter-apk\app-release.apk`. Lo pasas al teléfono (cable USB, Drive o como prefieras), lo abres y aceptas instalar apps de origen desconocido. Igual, con el teléfono conectado y la depuración USB activa, puedes correrla directo con `flutter run`.

## Capturas de la app funcionando

Capturas tomadas en el celular con la app corriendo:

<img src="capturas/app/app_1.jpg" alt="Detalle del producto con ver en AR" width="240">
<img src="capturas/app/app_2.jpg" alt="Catálogo de productos" width="240">

## Pruebas con TDD, ronda por ronda

Cada ronda sigue el ciclo del manual: primero la prueba falla en rojo porque el código todavía no existe, luego se escribe lo mínimo para que pase en verde y al final se ordena sin romper nada.

### Ronda 1. Preparar el proyecto

**Código:** `pubspec.yaml`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 2. Dinero y producto

**Código:** `lib/dominio/dinero.dart`, `lib/dominio/producto.dart`

**Pruebas:** `test/dominio_test.dart`

```bash
flutter test test/dominio_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 2 en rojo](capturas/fases/fase_02_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 2 en verde](capturas/fases/fase_02_verde.png)

### Ronda 3. Excepciones y carrito

**Código:** `lib/dominio/excepciones.dart`, `lib/dominio/carrito.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 4. Validaciones, dirección y usuario

**Código:** `lib/dominio/validadores.dart`, `lib/dominio/direccion.dart`, `lib/dominio/usuario.dart`, `lib/dominio/orden.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 5. La tarjeta: Luhn, marcas y PCI

**Código:** `lib/dominio/tarjeta.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 6. Contratos, pasarela e idempotencia

**Código:** `lib/dominio/contratos.dart`, `lib/datos/pasarela_simulada.dart`

**Pruebas:** `test/servicios_test.dart`

```bash
flutter test test/servicios_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 6 en rojo](capturas/fases/fase_06_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 6 en verde](capturas/fases/fase_06_verde.png)

### Ronda 7. El checkout y la revalidación de precios

**Código:** `lib/dominio/servicio_checkout.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 8. Cuentas y perfil de usuario

**Código:** `lib/dominio/bloqueo_intentos.dart`, `lib/datos/auth_simulada.dart`, `lib/datos/almacenes.dart`, `lib/datos/catalogo_memoria.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 9. ViewModels

**Código:** `lib/presentacion/vm/catalogo_vm.dart`, `lib/presentacion/vm/carrito_vm.dart`, `lib/presentacion/vm/sesion_vm.dart`, `lib/presentacion/vm/checkout_vm.dart`, `lib/dependencias.dart`

**Pruebas:** `test/viewmodels_test.dart`

```bash
flutter test test/viewmodels_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 9 en rojo](capturas/fases/fase_09_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 9 en verde](capturas/fases/fase_09_verde.png)

### Ronda 10. Las pantallas

**Código:** `lib/main.dart`, `lib/presentacion/pantallas/pantalla_catalogo.dart`, `lib/presentacion/pantallas/pantalla_detalle.dart`, `lib/presentacion/pantallas/pantalla_carrito.dart`, `lib/presentacion/pantallas/pantalla_checkout.dart`, `lib/presentacion/pantallas/pantalla_perfil.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 11. "Ver en tu espacio" con realidad aumentada

**Código:** `lib/presentacion/pantallas/pantalla_ver_en_tu_espacio.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Suite completa en verde

Al terminar todas las rondas corrí `flutter test` sobre el proyecto completo y pasaron todas las pruebas.

![Suite de pruebas completa en verde, con el nombre del autor](capturas/flutter_test_final.png)

![Todas las pruebas en verde, corridas con --concurrency=1](capturas/fases/fase_final_verde.png)

## Nota

El código está tal cual viene en el manual. Lo único que cambié fue la sangría, que venía con espacios especiales del Word y rompe el YAML y Dart.
