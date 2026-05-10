# ESP-IDF Example: Blink

This is a minimal ESP-IDF example project that blinks an LED on GPIO2.

## Requirements

- **ESP-IDF v5.5.4** or later

## Installation

### 1. Install ESP-IDF

Use the official installer for your OS:
- **Windows**: https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32/get-started/windows-setup.html
  
### 2. Set IDF_PATH environment variable

**Windows (PowerShell):**

```powershell
$env:IDF_PATH = "C:\Espressif\frameworks\esp-idf-v5.5.4"
```

## Build

```bash
idf.py set-target esp32
idf.py build
```

# Flash

```bash
idf.py -p COM4 flash
```


## Flash (without pressing buttons)

```bash
python -m esptool --chip esp32 -p COM4 -b 460800 write_flash 0x1000 build/bootloader/bootloader.bin 0x10000 build/esp32_example.bin 0x8000 build/partition_table/partition-table.bin
```

## Monitor

```bash
idf.py -p COM4 monitor
```

Replace `COM4` with your ESP32 port.

The code toggles GPIO2 every 500 ms.