# ESP32-C5 5GHz SoftAP Minimal Example

A minimal ESP-IDF project that configures the **ESP32-C5** as a **5 GHz Wi-Fi Access Point** using channel 149.

## Quick Start

```bash
git clone https://github.com/your-username/esp32c5-5ghz-softap.git
cd esp32c5-5ghz-softap
idf.py set-target esp32c5
idf.py build
idf.py -p COM3 flash monitor
```

| Parameter | Value |
|-----------|-------|
| SSID | `ESP32-C5_5GHz` |
| Password | `12345678` |
| Channel | 149 (5 GHz) |
| Encryption | WPA2-PSK |
| Bandwidth | 20 MHz |
| Max Clients | 4 |
| IP | `192.168.4.1` |

## Prerequisites

- **Hardware**: ESP32-C5 development board
- **ESP-IDF**: v5.4+ (tested on v6.0.1)

### Install ESP-IDF (Windows via EIM)

```cmd
winget install Espressif.EIM-CLI
eim install -t esp32c5
```

Then open a new CMD and activate the environment:

```cmd
call "C:\Espressif\tools\Microsoft.v6.0.1_profile.bat"
```

## How 5 GHz AP Works on ESP32-C5

ESP32-C5 is one of the few Espressif chips that supports **dual-band Wi-Fi 6** (2.4 GHz + 5 GHz). To enable 5 GHz AP mode, three API calls are required beyond the standard SoftAP initialization:

```c
// 1. Select 5 GHz band only
esp_wifi_set_band_mode(WIFI_BAND_MODE_5G_ONLY);

// 2. Set 5 GHz bandwidth (20 MHz or 40 MHz)
wifi_bandwidths_t bws = {0};
bws.ghz_5g = WIFI_BW20;
esp_wifi_set_bandwidths(WIFI_IF_AP, &bws);

// 3. Set 5 GHz protocols (802.11a/n/ac/ax)
wifi_protocols_t proto = {0};
proto.ghz_5g = WIFI_PROTOCOL_11A | WIFI_PROTOCOL_11N | WIFI_PROTOCOL_11AC | WIFI_PROTOCOL_11AX;
esp_wifi_set_protocols(WIFI_IF_AP, &proto);
```

Without these three calls, the ESP32-C5 defaults to 2.4 GHz and channel 149 will be rejected (channels > 14 are 5 GHz only).

## Expected Output

```
I (1143) 5G_AP: AP started. SSID:ESP32-C5_5GHz channel:149
I (1133) esp_netif_lwip: DHCP server started on interface WIFI_AP_DEF with IP: 192.168.4.1
```

## Adjusting Parameters

Edit the `#define` values at the top of `main/main.c`:

| Macro | Description | Valid Range |
|-------|-------------|-------------|
| `WIFI_SSID` | Network name | 1-32 chars |
| `WIFI_PASS` | Password | 8-63 chars |
| `WIFI_CHANNEL` | Channel | 1-14 (2.4G), 36-165 (5G) |
| `MAX_STA_CONN` | Max connected stations | 1-10 |

### 5 GHz Channel Reference

Common non-DFS channels: 36, 40, 44, 48, 149, 153, 157, 161, 165.

## Troubleshooting

### `python.exe doesn't exist!` after `eim install`

EIM's generated activation script does not set `IDF_TOOLS_PATH` or `IDF_PYTHON_ENV_PATH`. Edit your profile batch file (e.g. `C:\Espressif\tools\Microsoft.v6.0.1_profile.bat`) and add right below `set ESP_IDF_VERSION=...`:

```bat
set IDF_PATH=E:\your\path\to\esp-idf
set IDF_TOOLS_PATH=C:\Espressif\tools
set IDF_PYTHON_ENV_PATH=C:\Espressif\tools\python\v6.0.1\venv
```

### `MACSTR` compilation error

In ESP-IDF v6.0.x, the `MACSTR` and `MAC2STR` macros from `esp_mac.h` may conflict with the `LOG_FORMAT` macro expansion. Use plain format strings instead:

```c
// This may fail:
ESP_LOGI(TAG, "station " MACSTR " join, AID=%d", MAC2STR(event->mac), event->aid);

// This works:
ESP_LOGI(TAG, "station connected, AID=%d", event->aid);
```

### Channel rejected / AP doesn't start

Make sure all three 5 GHz API calls are made **before** `esp_wifi_set_config()` and `esp_wifi_start()`. The order matters.

### Flash size mismatch warning

```
W (316) spi_flash: Detected size(8192k) larger than the size in the binary image header(2048k)
```

This is harmless. Adjust via `idf.py menuconfig` → `Serial flasher config` → `Flash size`.

## Project Structure

```
esp32c5_5g_ap/
├── CMakeLists.txt          # Project CMake root
├── sdkconfig.defaults       # Default Kconfig overrides
├── main/
│   ├── CMakeLists.txt      # Component CMake
│   └── main.c              # Application source
├── build/                  # Build artifacts (git-ignored)
└── sdkconfig               # Generated config (git-ignored)
```

## References

- [ESP32-C5 Get Started Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/get-started/index.html)
- [ESP-IDF Wi-Fi API Reference](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-reference/network/esp_wifi.html)
- [FTM Example (5 GHz AP reference)](https://github.com/espressif/esp-idf/tree/master/examples/wifi/ftm)
- [ESP-IDF Installation Manager (EIM)](https://docs.espressif.com/projects/idf-im-ui/en/latest/)

## License

MIT — see the official [ESP-IDF softAP example](https://github.com/espressif/esp-idf/tree/master/examples/wifi/getting_started/softAP) for original license terms.
