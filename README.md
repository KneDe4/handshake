# handshake — ESP32-S3 EAPOL/PMKID Sniffer
КААААО ПАААОА
Passive WPA2 handshake capture tool for ESP32-S3 N16R8.  
Runs a captive web UI at `http://192.168.4.1/` over its own AP.

## Features
- Passive EAPOL sniffer — captures M1/M2/M3/M4 and PMKID
- Active deauth to force handshake exchange
- PCAP download — open directly in Wireshark
- Hashcat 22000 export — crack with `hashcat -m 22000`
- JSON metadata export
- Captive portal — auto-opens UI on connect (iOS, Android, Windows, macOS)

## Repo structure
```
handshake.ino               ← sketch (all-in-one)
.github/
  workflows/
    build.yml               ← GitHub Actions CI — auto-compiles on push
```

## Build (GitHub Actions)
Push to `main` or `master` — Actions auto-compiles and uploads the firmware as an artifact.

Download the `.merged.bin` from the **Actions → your run → Artifacts** section.

## Flash
```bash
esptool.py --chip esp32s3 --port /dev/ttyUSB0 --baud 921600 \
  write_flash --flash_mode qio --flash_freq 80m --flash_size 16MB \
  0x0 handshake.ino.merged.bin
```

## Board settings (Arduino IDE)
| Setting | Value |
|---|---|
| Board | ESP32S3 Dev Module |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | Huge APP (3MB No OTA / 1MB SPIFFS) |
| PSRAM | OPI PSRAM |
| USB Mode | Hardware CDC and JTAG |
| USB CDC On Boot | **Disabled** ← critical |
| CPU Frequency | 240MHz |

## Connect
- **AP SSID:** `HandshakeSniffer`
- **Password:** `sniff1234`
- **Web UI:** `http://192.168.4.1/`
