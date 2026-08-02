# Hotspot Devices

Hotspot Devices is a small Android utility for finding IPv4 devices connected to the phone's own Wi-Fi hotspot without root access or a Termux dependency.

## Current state

Version **1.0.1** is an installable working prototype. It:

- detects likely hotspot interfaces and derives the local CIDR;
- accepts a manually entered CIDR when automatic detection is unsuitable;
- scans up to 1,024 IPv4 addresses using ordinary unprivileged network probes;
- lists responding IP addresses and checks a set of common TCP services;
- supports manual scanning, ten-second auto-refresh while open, copying addresses, opening HTTP/HTTPS endpoints, and sharing a text report;
- applies system-bar insets and responsive layout changes for narrow screens, large font scaling, landscape displays, and tablets.

## Android limitations

Modern Android versions restrict ordinary applications from reading hotspot DHCP lease data, ARP tables, and neighbour tables. The app therefore discovers clients actively rather than reading the authoritative hotspot client list.

Consequences:

- a device that ignores ICMP and all tested TCP probes may not be detected;
- MAC addresses and device names are generally unavailable;
- the app reports devices it can reach, not an Android system-level list of associated stations.

## Build

The project requires Java 17 and Android SDK 36. The GitHub Actions workflow builds a debug-signed APK, creates a single-APK XAPK container, generates SHA-256 checksums, and uploads them as workflow artifacts.

Local build:

```bash
gradle :app:assembleDebug
mkdir -p dist
cp app/build/outputs/apk/debug/app-debug.apk dist/HotspotDevices-v1.0.1.apk
python3 scripts/make_xapk.py
```

Debug signing is suitable for testing. Reproducible upgradeable releases should use a persistent release keystore supplied through secure CI secrets rather than committing a keystore to the repository.
