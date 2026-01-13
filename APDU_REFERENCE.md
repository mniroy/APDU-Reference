# Indonesian E-Money Card ISO-DEP Reference

This document serves as a comprehensive reference for the ISO-DEP (APDU) commands used to read various Indonesian E-Money banking cards. 

**Note:** All APDU commands are represented in **Hexadecimal** format.

---

## 1. Mandiri E-Money
*   **Source Reference**: `tstudio.a.c.a.java`
*   **Technology**: ISO-DEP (likely MIFARE DESFire or Java Card)
*   **Balance Encoding**: **Little Endian Integer** (4 bytes)

### Command Sequence

| Step | Command Name | APDU (Hex) | Expected Response (Success) | Description |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **SELECT Application** | `00 A4 04 00 08 00 00 00 00 00 00 00 01` | `90 00` | Selects the Mandiri E-Money applet. |
| 2 | **READ Record** | `00 B3 00 00 3F` | Data + `90 00` | Reads a record (likely transaction history or metadata). |
| 3 | **GET Balance** | `00 B5 00 00 0A` | Data + `90 00` | Requests the current card balance. |

### Parsing Logic
1.  Send `SELECT Application`. Ensure response status word (SW) is `90 00`.
2.  Send `GET Balance`.
3.  **Extract Balance**:
    *   Read the **first 4 bytes** of the response data.
    *   Interpret as a **Little Endian** 32-bit integer.
    *   *Example*:
        *   Response: `C3 50 00 00 90 00`
        *   Bytes: `C3 50 00 00`
        *   Little Endian Calculation: `0xC3 + (0x50 << 8) + (0x00 << 16) + (0x00 << 24)`
        *   Value: `20675` (IDR 20,675)

---no 

## 2. BCA Flazz
*   **Source Reference**: `tstudio.a.b.b.java`
*   **Technology**: ISO-DEP (Private Applet)
*   **Balance Encoding**: **Hex String to Integer** (Big Endian-ish text logic)

### Command Sequence

| Step | Command Name | APDU (Hex) | Expected Response (Success) | Description |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **SELECT Application** | `00 A4 04 00 08 A0 00 00 05 71 4E 4A 43` | `90 00` | Selects the BCA Flazz applet (AID: `A0000005714E4A43`). |
| 2 | **GET Balance** | `90 4C 00 00 04` | Data + `90 00` | Requests the balance information. |

### Parsing Logic
1.  Send `SELECT Application`.
2.  Send `GET Balance`.
3.  **Extract Balance**:
    *   Read the **first 4 bytes** of the response.
    *   Convert bytes directly to a **Hex String**.
    *   Parse that Hex String as a standard integer.
    *   *Example*:
        *   Response: `00 01 24 F8 90 00`
        *   Bytes: `00 01 24 F8`
        *   Hex String: `"000124F8"`
        *   Parse Int base 16: `75000` (IDR 75,000)

---

## 3. BRI Brizzi
*   **Source Reference**: `tstudio.a.f.a.java`
*   **Technology**: ISO-DEP
*   **Balance Encoding**: **Context Dependent** (Likely Little Endian based on similar cards)

### Command Sequence

| Step | Command Name | APDU (Hex) | Description |
| :--- | :--- | :--- | :--- |
| 1 | **Handshake 1** | `90 BD 00 00 07 00 00 00 00 17 00 00 00` | Initialization/Authentication Step 1. |
| 2 | **Handshake 2** | `90 BD 00 00 07 01 00 00 00 20 00 00 00` | Initialization/Authentication Step 2. |
| 3 | **Balance Init**| `90 BD 00 00 07 03 00 00 00 07 00 00 00` | Prepares card for balance retrieval. |
| 4 | **GET Balance** | `90 6C 00 00 01 00 00` | Retrieves the actual balance data. |

### Parsing Logic
1.  This card requires a strict sequence. You must send Handshake 1, then Handshake 2, then Balance Init, and finally GET Balance.
2.  Analyze the response of the final command for the balance value (typically first 4 bytes, Little Endian).

---

## 4. BNI TapCash
*   **Source Reference**: `tstudio.a.e.a.java`
*   **Technology**: ISO-DEP
*   **Balance Encoding**: **Integer**

### Command Sequence

| Step | Command Name | APDU (Hex) | Description |
| :--- | :--- | :--- | :--- |
| 1 | **SELECT (v1)** | `00 A4 04 00 08 A0 00 42 4E 49 10 00 01` | Try this first. Applet selection. |
| 1b | **SELECT (v2)** | `00 A4 04 00 08 A0 00 42 4E 49 99 99 99` | Use if v1 fails. New generation cards. |
| 2 | **GET Balance** | `90 32 03 00 00` | Retrieves balance. |

### Parsing Logic
1.  Try `SELECT (v1)`. If status word is not `90 00`, try `SELECT (v2)`.
2.  Send `GET Balance`.
3.  Parse response for balance integer.

---

## 5. MegaCash (Bank Mega)
*   **Source Reference**: `tstudio.a.d.a.java`
*   **Technology**: ISO-DEP

### Command Sequence

| Step | Command Name | APDU (Hex) | Description |
| :--- | :--- | :--- | :--- |
| 1 | **SELECT Applet** | `90 5A 00 00 03 00 88 00 00` | Selects MegaCash applet. |
| 2 | **GET Card Num** | `90 BD 00 00 07 01 00 00 00 0A 00 00 00` | Retrieves the visible card number. |
| 3 | **GET Balance** | `90 6C 00 00 01 02 00` | Retrieves the balance. |

---

## Technical Concepts

### 1. APDU Structure (ISO 7816-4)
*   **CLA** (Class Byte): Instruction Class (e.g., `00` or `90`).
*   **INS** (Instruction Byte): The specific command code (e.g., `A4` for Select).
*   **P1** (Parameter 1): Command parameter.
*   **P2** (Parameter 2): Command parameter.
*   **Lc** (Length Command): Length of data follows.
*   **Data**: The actual data payload.
*   **Le** (Length Expected): Max expected length of response.

### 2. Status Words (SW1 SW2)
Every response ends with 2 status bytes.
*   **90 00**: Success / OK.
*   **6A 82**: File/Application not found (wrong Applet ID).
*   **6D 00**: Instruction code not supported or invalid.

### 3. Endianness
*   **Little Endian**: The least significant byte is first. Used by Mandiri E-Money.
    *   `[01, 00, 00, 00]` -> `1`
*   **Big Endian**: The most significant byte is first. Used by standard networking and many smart cards.
    *   `[00, 00, 00, 01]` -> `1`

---

## Android Build Requirements (Capacitor/PhoneGap)

If implementing this solution on modern Android (Android 13+ / SDK 33+), specific configurations are required due to API changes.

### 1. Key Libraries
*   **Plugin**: `phonegap-nfc` (or `@awesome-cordova-plugins/nfc`)
    *   *Note*: This is the only stable plugin that provides raw `transceive` (APDU) capability for ISO-DEP.
    *   *Web NFC API*: **Cannot** be used (it blocks ISO-DEP commands).

### 2. Android Manifest
Permissions required in `AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.NFC" />
<uses-feature android:name="android.hardware.nfc" android:required="true" />
```

### 3. Build Configuration (Avoid Patching)
The `phonegap-nfc` plugin relies on APIs (Android Beam) that were removed in Android 14 (API 34). To build successfully **without modifying plugin code**, you must strictly configure your project to use **Android 13 (API 33)**.

In your `android/variables.gradle` (or `build.gradle`):
```groovy
ext {
    compileSdkVersion = 33
    targetSdkVersion = 33
    minSdkVersion = 24
}
```
