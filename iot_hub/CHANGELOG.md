## 1.6.0 (2026-12-16)
- More Sonoff types: MINI-1GSP, SWV water valve, S60ZBTPF, Zigbee temperature/humidity (UIID 7062), plus types from the eWeLink protocol: cold/warm and ceiling lights, 3-speed humidifier, GSM switches, energy meters, Matter metering switches, Zigbee plug and smoke sensor
- Tuya climate (aircons): fan speed, swing, target humidity and heating/cooling state
- Tuya humidifiers, dehumidifiers, sirens, water valves, alarm panels and robot vacuums get their proper Home Assistant entity type
- Tuya IR: a Wi-Fi IR blaster learns codes from any remote (device page -> IR codes); every saved code is a button in Home Assistant. Aircon remotes set up in the Smart Life app become a climate entity
- Existing entities and their IDs are unchanged
- Docker Image: [cbothma/iot-hub:1.6.0](https://hub.docker.com/r/cbothma/iot-hub/tags)

## 1.5.1 - Ingress (2026-10-13)
- Home Assistant Ingress: the Web UI opens inside Home Assistant (sidebar panel **IOT Hub**), so it also works away from home through Home Assistant Cloud / Nabu Casa
- Only Home Assistant's own proxy can use the Ingress connection; you are already logged in through Home Assistant, so the hub's Web UI password is not asked there
- The direct port (default 3000) keeps working on your home network
- After updating the repository: on the add-on page use **Rebuild** so the add-on picks this up

## 1.5.1 (2026-10-13)
- New option **port** (default 3000): the port the Web UI listens on. Fixes the add-on failing to start with "address already in use :::3000" when something else on the host already uses port 3000
- The add-on runs on the host network, where the port box under **Network** has no effect; change **port** under **Configuration** instead, and set the **Network** port to the same number so the **Open Web UI** button points at it
- Docker Image: [cbothma/iot-hub:1.5.1](https://hub.docker.com/r/cbothma/iot-hub/tags)

## 1.5.0 (2026-10-12)
- First release as a Home Assistant add-on
- Compact device cards: name, Sonoff/Tuya marker, Online/Offline and LAN/Cloud at a glance, one-tap switching; tap a device for all its details
- Connects to Home Assistant through the Supervisor, no token needed
- Docker Image: [cbothma/iot-hub:1.5.0](https://hub.docker.com/r/cbothma/iot-hub/tags)
