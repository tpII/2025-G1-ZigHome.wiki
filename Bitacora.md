Perfecto 🙌, con todo lo que me compartiste del historial y tu borrador, te armo la **bitácora completa y pulida en Markdown**, lista para entregar en la materia. Incluye tanto la parte técnica (Raspberry, Docker, Home Assistant, Zigbee) como los errores y aprendizajes.

---

# Bitácora del Proyecto ZigHome

**Fecha de inicio:** Septiembre 2025

---

## Actividades realizadas

### Investigación inicial (hasta 23/09/2025)

* Revisión de dispositivos Zigbee (sensores de movimiento, bombillas, interruptores).
* Análisis de compatibilidad con Home Assistant.
* Comparación de integraciones: **Zigbee2MQTT** vs **ZHA (Zigbee Home Automation)**.
* Evaluación de sistemas operativos: **Raspberry Pi OS** vs **Home Assistant OS**.

📌 **Resultado:** se decidió comenzar con **Raspberry Pi OS** y ejecutar Home Assistant en contenedor Docker para tener mayor flexibilidad.

---

### Instalación del entorno base (24–26/09/2025)

* Instalación de Raspberry Pi OS en la Raspberry Pi.
* Actualización inicial con:

  ```bash
  sudo apt update && sudo apt upgrade -y
  ```
* Instalación y configuración de Docker:

  ```bash
  sudo apt install docker.io -y
  sudo systemctl enable docker
  sudo systemctl start docker
  ```
* Primer intento de lanzar Home Assistant con volumen mal especificado:

  ```bash
  -v /PATH/EN/TU/PI:/config
  ```

  ❌ **Error:** se usó literalmente `/PATH/EN/TU/PI`.
  ✅ **Solución:** se creó el directorio persistente `/srv/homeassistant` y se corrigió el comando.

---

### Ejecución de Home Assistant en Docker (26/09/2025)

* Se ejecutó correctamente el contenedor con:

  ```bash
  sudo docker run -d --name homeassistant \
    --privileged \
    --restart=unless-stopped \
    -e TZ=America/Argentina/Buenos_Aires \
    -v /srv/homeassistant:/config \
    --network=host \
    ghcr.io/home-assistant/home-assistant:stable
  ```
* Se accedió a la interfaz en `http://<IP_RPI>:8123`.
* Se configuró el usuario inicial, zona horaria y ubicación.

---

### Conexión del dongle Zigbee (27–28/09/2025)

* Se conectó el **Sonoff Zigbee 3.0 USB Dongle Plus**.
* Identificación del puerto:

  ```bash
  ls -l /dev/serial/by-id/
  ```
* ❌ Problema: el paquete `modemmanager` bloqueaba el dispositivo.
  ✅ Solución:

  ```bash
  sudo apt purge modemmanager
  ```
* Se reinició el contenedor mapeando el dispositivo USB:

  ```bash
  --device=/dev/serial/by-id/usb-XXXX:/dev/ttyUSB0
  ```

---

### Configuración de la red Zigbee en ZHA (29/09/2025)

* Integración añadida desde *Settings → Devices & Services → Add Integration → ZHA*.
* Selección de *Radio type:* EZSP (Silicon Labs EmberZNet).
* Selección del puerto serie correspondiente al dongle.
* Creación de una nueva red Zigbee.

📌 Resultado: el dongle quedó configurado como coordinador de la red Zigbee.

---

### Emparejamiento de dispositivos Zigbee (29–30/09/2025)

**Bombilla Zigbee**

* Duda inicial: si debía conectarse a 220V.
  ✅ Respuesta: sí, se alimenta con 220V.
* Se realizó el reset encendiendo/apagando varias veces.
* La bombilla fue detectada y añadida en Home Assistant como `light.lampara_living`.

**Sensor de movimiento**

* Se inició el emparejamiento desde ZHA (*Add device*).
* Se presionó el botón de pairing del sensor 5–10 segundos.
* Se añadieron las entidades:

  * `binary_sensor.motion_sensor_xxx` (detección).
  * `sensor.motion_sensor_battery` (nivel de batería).
* Se verificó el cambio de estado en Developer Tools.

---

### Creación de la primera automatización (30/09/2025)

* **Objetivo:** encender la bombilla al detectar movimiento y apagarla tras 30s sin movimiento.
* Elementos de la automatización:

  * *Trigger:* `binary_sensor.motion_sensor_xxx` de off → on.
  * *Action:* `light.turn_on` sobre `light.lampara_living`.
  * *Delay:* 30 segundos.
  * *Action final:* `light.turn_off`.
* YAML equivalente guardado en `automations.yaml`.
* Verificación: la secuencia funcionó correctamente.

---

## Errores y aprendizajes clave

1. **Volumen mal montado en Docker**

   * Generó pérdida de persistencia.
   * Se resolvió creando `/srv/homeassistant`.

2. **Puerto bloqueado por modemmanager**

   * El dongle no era accesible.
   * Se solucionó eliminando `modemmanager`.

3. **Selección del radio type**

   * Había dudas iniciales.
   * Confirmado: para el Sonoff Zigbee 3.0 corresponde *EZSP*.

4. **Emparejamiento de la bombilla**

   * Error conceptual sobre la necesidad de 220V.
   * Se aclaró y se pudo completar el emparejamiento.

5. **Automatización básica**

   * Primera validación de la red Zigbee: bombilla responde al sensor.

---

## Estado actual (30/09/2025)

* Raspberry Pi 3+ corriendo Home Assistant en Docker.
* Dongle Sonoff Zigbee 3.0 configurado como coordinador.
* 1 bombilla Zigbee emparejada y funcionando.
* 1 sensor de movimiento emparejado y reportando estados.
* 1 automatización activa (encendido/apagado automático por movimiento).

📌 **Próximo paso:** expandir la red con más dispositivos y probar Zigbee2MQTT para comparar con ZHA.

---

¿Querés que te lo prepare también en **versión resumida (media página)** por si el profe no quiere tanta extensión?
