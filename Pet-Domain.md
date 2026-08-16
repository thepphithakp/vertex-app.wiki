# Pet Domain (Deep Dive) 🐈

The Pet Domain is one of the most feature-rich modules in the Vertex app, primarily focused on feline health and routine management.

## 💧 Smart Water Tracker
A highly interactive module designed to ensure pets stay hydrated securely.
- **AI Health Analysis**: Calculates the exact hydration percentage against a daily target of `50 ml / kg` of body weight and gives real-time feedback on kidney health and blood viscosity.
- **Overfeeding Protection (Veterinary Standard)**: Analyzes logs in a sliding 1-hour window. If the user attempts to feed more than `15 ml / kg / hour` (safe limit), it issues a dynamic warning calculating exactly how many minutes the user must wait before feeding again to prevent vomiting/aspiration.
- **Hourly Status UI**: Displays live statistics of recent intake versus remaining hourly capacity.

## ⚡ Caching Mechanism
To optimize performance and minimize backend load:
- The `PetStore` environment object acts as an in-memory cache for the user's pet list.
- **Time-To-Live (TTL)**: Configured at `86,400 seconds (1 day)`.
- **Pull-to-Refresh**: Users can bypass the TTL by dragging down the Pet Hub or My Cats list, forcing a synchronous fetch from the remote backend.
- Result: Instantaneous screen transitions with zero loading spinners under normal use.

## 📱 UI/UX Details
- **Haptic Feedback**: The `WaterAddButton` triggers varying intensities of haptic feedback based on volume (`+5ml` = light, `+20ml` = heavy).
- **Custom Pickers**: Features a custom-built `WeightRulerPicker` using `ScrollView` and `GeometryReader` mimicking a real-world measuring tape for precise weight inputs.
