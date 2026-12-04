# AtomS3 Lite Bluetooth proxy

Use an M5Stack AtomS3 Lite to extend Home Assistant's Bluetooth Low Energy coverage. The board listens for advertisements and supports active BLE connections. It sends data over 2.4 GHz Wi-Fi using the encrypted ESPHome native API. After setup, a USB power supply is sufficient.

## Front LED

| Indicator | Meaning |
| --- | --- |
| Slow red blink | The board is waiting for Wi-Fi. |
| Steady amber | Wi-Fi is up and the board is waiting for a Bluetooth proxy subscriber. |
| Dim green | A client, typically Home Assistant, has subscribed to the Bluetooth proxy. |
| Brief blue pulse over green | The board received a BLE advertisement while subscribed. Pulses are limited to one every two seconds. |

The blue pulse reports reception at the board. Use Home Assistant's Bluetooth advertisement monitor to check delivery.

## Install

1. Connect the **AtomS3 Lite** to your computer with a USB data cable. This configuration targets the ESP32-S3 board with its built-in RGB LED on GPIO35.
2. Install ESPHome 2026.11.2 in a Python virtual environment. Copy `atoms3-lite.yaml` into a private local directory. In the same directory, create `secrets.yaml` with a unique 32-byte base64 API key. For example, on macOS or Linux, run the following once in that directory. The command creates a user-only file and fails if it already exists.

   ```sh
   python3 - <<'PY'
   import base64, os, secrets
   fd = os.open("secrets.yaml", os.O_CREAT | os.O_EXCL | os.O_WRONLY, 0o600)
   with os.fdopen(fd, "w") as stream:
       key = base64.b64encode(secrets.token_bytes(32)).decode()
       stream.write(f"proxy_api_key: {key}\n")
   PY
   ```

3. Run `esphome run atoms3-lite.yaml`, select the board's USB serial port, and wait for the upload to finish. Exit the serial log with Ctrl-C to release the port.
4. Open [ESPHome Web](https://web.esphome.io/) in a desktop browser with Web Serial support. Connect to the board, select **Configure Wi-Fi**, and enter credentials for your 2.4 GHz network. The device stores these locally. Dual-band networks work when they offer 2.4 GHz on the same SSID.
5. In Home Assistant, open **Settings → Devices & services** and add the discovered ESPHome device. If discovery does not cross VLANs, add the ESPHome integration manually using the board's IP address. Enter the API key from your private file. Home Assistant must be able to connect to the board on TCP port 6053.
6. Check for a green LED and open the Bluetooth integration's advertisement monitor. Select this proxy as the source to confirm reception in Home Assistant.

Keep the API key, builds and logs private. Compiled firmware contains the device key. Firmware updates for this configuration use USB.

[Board specifications](https://docs.m5stack.com/en/core/AtomS3-Lite) · [ESPHome Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/) · [Home Assistant ESPHome integration](https://www.home-assistant.io/integrations/esphome/)
