# PLANTA BLE Test
Proyecto independiente. No contiene credenciales ni controla actuadores. Requiere Android 8 o superior según la versión de Capacitor 8.

1. Crear un repositorio privado vacío en GitHub, rama main.
2. Subir index.html, package.json, capacitor.config.json y src/main.js conservando rutas.
3. Crear `.github/workflows/build.yml` desde Add file > Create new file si la subida web omite la carpeta oculta. Pegar el contenido del archivo incluido.
4. Actions > Compilar APK PLANTA BLE > Run workflow. Descargar el artifact PLANTA-BLE-Test del run exitoso, descomprimir e instalar el APK.
5. Conceder permisos de dispositivos cercanos (y ubicación si Android lo solicita), buscar BLE, conectar exclusivamente a periféricos propios de prueba. El ESP32 de producción aún no anuncia BLE.
6. Para actualizaciones, subir los archivos modificados. El APK debug se firma con una clave temporal del runner: puede requerir desinstalar el anterior antes de instalar otro.

No se requiere Android Studio local. La compilación y prueba física quedan por realizar. No subir el HTML de producción con secretos.
