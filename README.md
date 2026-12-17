# Seeed Studio XIAO ESP32‑C3 ESPHome Device Builder Package

This repository contains a reusable **ESPHome Device Builder package** for the Seeed Studio XIAO ESP32‑C3 (esp32c3) boards. Several configurations are provided for you to choose from. Each configuration is covered below. The base and proxy configurations require ESPHome 2026.12.0 or newer.

Quick overview

- Layout:

  - `examples/Seeed XIAO ESP32-c3 base.yaml` — C3 base configuration (board, wifi, sensors, etc.), no Bluetooth proxy

  - `examples/Seeed XIAO ESP32-c3 IRK.yaml` — C3 board specifics designed to be used with my IRK Capture package (see below)

  - `examples/Seeed XIAO ESP32-c3 proxy.yaml` — C3 base configuration with customizable Bluetooth proxy functionality

  - `examples/Seeed XIAO ESP32-c3 remote.yaml` — Package definition designed to be used with a generic ESPHome Device Builder C3 device configuration. This will reference one of the above configurations and dynamically pull it in at compile time.

![Seeed XIAO ESP32-C3 PCB](docs/Seeed%20c3%20pcb.jpg)

**Key feature:** The XIAO ESP32-C3 is the simplest board in the Seeed XIAO ESP32 lineup — no onboard status LED, no RF antenna switch, just a single external antenna and reliable Wi-Fi 4 (802.11n) + BLE 5.0.

## Using with ESPHome Device Builder

This is an **ESPHome Device Builder package** designed to work seamlessly with the ESPHome Device Builder tool in Home Assistant. All configurations have been build-tested with ESPHome 2026.12.1. If you use Home Assistant, update it to 2026.9.0 or newer before you install firmware built with ESPHome 2026.12; an older version removes and recreates all of the device's entities. Follow these steps to create a new device with the custom Seeed Studio XIAO ESP32-C3 configuration:

1. Install the **ESPHome Device Builder** add-on from the Home Assistant Add-on Store
2. Go into the **ESPHome Device Builder** and in the upper right click on **+ Create device**
3. Select **Create new project**
4. Click on **ESP32-C3**, then type **Seeed** in the search boards field
5. Click **+ Select** on the **Seeed Studio XIAO ESP32C3** card
6. Enter a device name, click **Finish Setup**
7. Paste the contents of the C3 remote file to the bottom of your ESPHome Device Builder template [C3 Remote File](https://github.com/DerekSeaman/ESPHome-Seeed-Xiao-ESP32-c3-Config/blob/main/examples/Seeed%20XIAO%20ESP32-c3%20remote.yaml)
8. Depending on which version you want, modify **file:** as needed (proxy, base, IRK)
9. Modify any other settings as needed, then install to your Seeed Studio XIAO ESP32-C3 device.

Your configuration should look something like this, except your `ref:` should point to **main**.

![YAML Example](docs/YAML-config.jpg)

## IRK Configuration Details

I built a special C3 IRK configuration that is designed to be used with my IRK Capture package for ESPHome. It can be found at: [DerekSeaman/irk-capture](https://github.com/DerekSeaman/irk-capture). This eliminates some of the duplicate settings already built into my IRK Capture package and only adds the unique settings needed for the Seeed Studio XIAO ESP32-C3.

## Bluetooth Proxy

If you use the **proxy** configuration, your C3 will act as a Bluetooth proxy with three selectable BLE scan profiles:

- **Low**: 200ms interval, 18.75ms window (9% duty cycle) — minimal power consumption
- **Medium** (default): 200ms interval, 56.25ms window (28% duty cycle) — balanced performance
- **High**: 200ms interval, 100ms window (50% duty cycle) — maximum presence detection accuracy

Profile selection persists across reboots. If you are using the proxy with room-level presence detection, medium or high is recommended. Otherwise, low should be sufficient and will use less Wi-Fi bandwidth.

![BLE Scanner Profiles](docs/BLE-proxy.jpg)

## ESPHome Device Page

Here's what the proxy device looks like in Home Assistant's ESPHome integration:

![ESPHome Device Page](docs/screenshot-1.jpg)

The device page shows:

- **Device info**: Board type, firmware version, and MAC address
- **Controls**: BLE Scan Profile selector (Low/Medium/High)
- **Configuration**: Firmware management and OTA updates
- **Diagnostic**: BSSID, internal temperature, IP address, MAC address, SSID, uptime, Wi-Fi Channel, Wi-Fi disconnects (since boot), and Wi-Fi RSSI
