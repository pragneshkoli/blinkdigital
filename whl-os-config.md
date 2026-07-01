# Device Compatibility & Requirements Report

This document outlines the system requirements, minimum operating system versions, and hardware capabilities required to install and run the **Blink Digital VI (WHL-VI)** mobile application.

---

## 📱 Operating System Compatibility

The application is built using modern framework standards to ensure security, high performance, and compatibility with the latest mobile features.

| Platform | Minimum Supported Version | Recommended Version | Target SDK Version |
| :--- | :--- | :--- | :--- |
| **Android** | Android 7.0 (API Level 24 / Nougat) | Android 11.0 or higher | Android 16 (API Level 36) |
| **iOS** | iOS 17.0 | iOS 17.0 or higher | iOS 17.0 |

> [!NOTE]
> Android version 7.0 and iOS version 17.0 represent the baseline configurations. Devices running older operating system versions will not be able to search for or install the application from the Google Play Store or Apple App Store.

---

## ⚙️ Hardware & System Requirements

To utilize all features of the application (including vehicle appraisals, digital signatures, and offline data sync), the device must support the following hardware capabilities:

| Component | Requirement | Purpose in Application |
| :--- | :--- | :--- |
| **Camera** | Front and Rear Camera with Auto-focus | Capture high-quality vehicle inspection photos, upload appraisal videos, and scan barcodes/documents. |
| **GPS / Location Services** | High-Accuracy Location Services | Tag vehicle inspections and customer signatures with precise coordinates for verification. |
| **Biometric Hardware** | Fingerprint Scanner (Android) / Touch ID & Face ID (iOS) | Enable secure, quick authentication for appraisers and drivers. |
| **Network Connectivity** | Active Internet Connection (Wi-Fi or 4G/5G Cellular Data) | Real-time synchronization of appraisal data, media uploads, and API operations. |

---

## 🔒 Required Device Permissions

Upon first launch, the application will request permissions for the following system features. These must be allowed for full app functionality:

* **Camera Access:** Required to take pictures/videos of vehicles.
* **Location Services:** Required to record coordinates for appraisal reports.
* **Storage Access:** Required to temporarily cache images, videos, and PDFs locally before uploading.
* **Biometric Auth:** Optional permission for quick login functionality.

---

## 💡 Why These Versions Are Required

Our choice of baseline OS versions is driven by a commitment to security, stability, and key technical capabilities:
1. **Google ML Kit Integration:** The app uses Google's advanced Machine Learning Kit for text recognition (OCR) and document parsing, which requires modern system libraries.
2. **Enhanced Security & Biometrics:** Operating systems like iOS 17 and Android 7+ offer robust security runtimes that protect sensitive inspection data and customer signatures.
3. **Appraisal Video Compression:** High-performance video compression and uploading require advanced media codecs built into newer OS versions.
