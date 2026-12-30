# Datalogger HPVC 150v: página web

Página para conectarse al datalogger del HPVC 150v (ESP32 + microSD) por Bluetooth desde **Chrome en Android** o **Chrome/Edge en el PC**.

Desde la página se pueden ver la presión y la temperatura en vivo, revisar el reloj y la tarjeta SD, descargar los archivos de registro (verificados con CRC32) y poner en hora el datalogger.

**Uso:** empareja "Datalogger-HPVC" en el Bluetooth del equipo, abre la página en Chrome, pulsa **Conectar** y elige el datalogger.

La página no guarda ni envía datos a ningún servidor: los archivos van directo del datalogger al equipo que los descarga.

No funciona en iPhone ni iPad (Apple no permite la API Web Serial).
