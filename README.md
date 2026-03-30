# I.G Stock - Inventory Management Android App

An Android application for inventory and stock management (Inventaire et Gestion de Stock), developed by the ENSAM Casablanca e-Logistics Teaching Team.

## Overview

I.G Stock enables warehouse and logistics operators to perform inventory operations using three data input methods:

- **Manual entry** - Select product, supplier/client, and quantity via dropdowns
- **Barcode scanning** - Automatically process 13-digit barcodes
- **RFID / NFC** - Read and write product data to/from NFC tags

All operations are synchronized with a backend REST API server.

## Features

- Connect to a configurable backend server
- Receive and deliver products (reception / livraison)
- Perform inventory counts
- Read product data from NFC tags
- Write product data to NFC tags (JSON format)
- Barcode-triggered automatic operations

## Project Structure

```
Inventaire/
└── app/src/main/
    ├── java/ensam/hain/com/inventaire/
    │   ├── HomeActivity.java        # Login/connection screen
    │   ├── MenuActivity.java        # Main menu
    │   ├── ManuelActivity.java      # Manual entry mode
    │   ├── BarsActivity.java        # Barcode scanning mode
    │   ├── RFIDActivity.java        # RFID reading mode
    │   ├── RFIDWriterActivity.java  # RFID writing mode
    │   └── services/
    │       ├── Service.java         # Utility helpers
    │       └── APIService.java      # API service (placeholder)
    ├── res/
    │   ├── layout/                  # XML UI layouts
    │   ├── drawable/                # Images and icons
    │   └── values/                  # Strings, colors, styles
    └── AndroidManifest.xml
```

## Requirements

- Android SDK 28 (target) / API 19+ (minimum)
- NFC-enabled Android device (for RFID features)
- Java JDK compatible with Gradle 3.1.3
- Backend server (default: `http://invent1.herokuapp.com`)

## Getting Started

### Build

```bash
cd Inventaire
./gradlew assembleDebug     # Build debug APK
./gradlew assembleRelease   # Build release APK
```

### Run Tests

```bash
./gradlew test                    # Unit tests
./gradlew connectedAndroidTest    # Instrumented tests (requires device/emulator)
```

### Clean

```bash
./gradlew clean
```

## Usage

1. Install the APK on an Android device (API 19+)
2. Launch the app — the connection screen appears
3. Enter the server address (or use the default)
4. Tap **Connect**
5. Choose an operation mode from the menu:
   - **Manuel** — select product, supplier/client, and quantity manually
   - **Codes à barres** — scan a 13-digit barcode to trigger the operation
   - **RFID** — hold an NFC tag to the device to read and process its data
   - **RFID Writer** — write updated product data to an NFC tag

## API Endpoints

The app communicates with a REST backend using the following endpoints:

| Endpoint | Method | Description |
|---|---|---|
| `/connect` | POST | Authenticate / connect to server |
| `/manuel/reception` | POST | Manual reception of goods |
| `/manuel/livraison` | POST | Manual delivery of goods |
| `/bars/reception` | POST | Barcode-based reception |
| `/bars/livraison` | POST | Barcode-based delivery |
| `/product/api/*` | GET | Fetch product list |
| `/product/bar/api/*` | GET | Fetch product by barcode |

## NFC Tag Data Format

Product data stored on NFC tags uses JSON:

```json
{
  "code": "PRODUCT_CODE",
  "fournisseur": "SUPPLIER_NAME",
  "title": "PRODUCT_TITLE",
  "codeRFID": "RFID_CODE"
}
```

## Dependencies

| Library | Version | Purpose |
|---|---|---|
| Android AppCompat | 28.0.0 | Compatibility support |
| Android Design | 28.0.0 | Material Design components |
| Constraint Layout | 1.1.3 | Flexible UI layouts |
| Volley | 1.1.1 | HTTP networking |
| JUnit | 4.12 | Unit testing |
| Espresso | 3.0.2 | UI/instrumented testing |

## License

Developed for educational purposes by the e-Logistics Teaching Team, ENSAM Casablanca (2018).
