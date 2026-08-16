# Getting Started 🛠️

Follow these instructions to build and run the Vertex App locally.

## Prerequisites
- Xcode 15.0 or newer
- iOS 17.0 SDK or newer
- Swift 5.9+

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/thepphithakp/vertex-app.git
   ```
2. Open the Xcode workspace/project:
   ```bash
   open Vertex.xcodeproj
   ```
3. Resolve dependencies (Wait for Swift Package Manager to finish downloading).

## Configuration
The app uses an environment-based configuration system.
To change the API Endpoint, open `Core/Network/AppConfig.swift` and modify the `currentEnvironment`:
```swift
var currentEnvironment: AppEnvironment = .development
```
*Note: The development server uses a TrueDDNS endpoint and custom self-signed SSL delegates for testing.*

## Google Sign-In Setup
The Google Client ID is safely committed in `Info.plist`. To run on a physical device, ensure you update the **Bundle Identifier** and **Signing Team** in the Xcode project settings, and that the new Bundle ID is registered in the Google Cloud Console.

## Running on Device
If running on a physical iPhone for the first time:
1. Build and Run via Xcode.
2. If you see an "Untrusted Developer" error, go to your iPhone's **Settings > General > VPN & Device Management**.
3. Tap your Apple ID and select **Trust**.
4. Run the app again.
