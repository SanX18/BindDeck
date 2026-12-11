Corrección de cierres y de la pérdida de datos hacia el BindDeck.

- La app guarda ahora un registro en `BindDeck.log` (y los cierres bruscos en `BindDeck_crash.log`) junto al .exe.
- El envío de datos al ESP32 ya no se detiene cuando la GPU devuelve valores no válidos (NaN) ni por otros errores puntuales.
- Ya no se conecta por error a puertos COM de Bluetooth de otros dispositivos; reconecta solo al desenchufar y enchufar el USB.
- El actualizador ya no falla al sustituir el .exe (antes podía reabrir la versión antigua sin avisar).
- Corregida una fuga de recursos gráficos al cargar la lista de aplicaciones que podía hacer que la ventana fallara y se cerrara.

Solo actualiza la app de PC; el firmware del ESP32 no cambia.
