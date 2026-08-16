# Pet Domain (Technical Documentation) 🐈

The Pet Domain handles all interactions, data tracking, and health analysis for the user's pets. It is heavily modularized within the Vertex Super App. This documentation serves as a guide for developers and maintainers to understand the data models, caching logic, and offline-first synchronization mechanisms.

---

## 1. Feature: My Cats (Pet Management)

**"My Cats"** is the core profile management system where users can add, delete, and manage multiple pets. 

### Key Behaviors & UI/UX Logic
- **Custom UI Components**: Uses a custom `WeightRulerPicker` (a ScrollView imitating a measuring tape) for intuitive weight entry.
- **Haptics**: Leverages `UIImpactFeedbackGenerator` during weight scrolling to provide mechanical, lifelike ticks.
- **Image Avatar**: Binary image data (`avatarData`) is captured natively via `ImagePicker` and cached locally to prevent constant image downloading.

### Pet List Caching (TTL Logic)
To maximize performance, the mobile app utilizes an in-memory cache managed by the `PetStore` environment object, paired with a **Time-To-Live (TTL)** mechanism of 1 day (86,400 seconds).

```mermaid
sequenceDiagram
    actor User
    participant View as Pet Hub / My Cats
    participant Store as PetStore (Cache)
    participant Repo as RemotePetRepository
    participant API as Vertex Backend (k3s)

    User->>View: Opens screen
    View->>Store: await loadAllPets(force: false)
    
    alt Cache Valid (TTL < 1 day) & Not Empty
        Store-->>View: Returns immediately
        View-->>User: Displays cached Pet list (0 ms delay)
    else Cache Expired or Empty
        Store->>Repo: fetchPets()
        Repo->>API: GET /api/v1/pets
        API-->>Repo: JSON Array [PetDTO]
        Repo-->>Store: Mapped [Pet] domain objects
        Store->>Store: updatePets() & reset TTL
        Store-->>View: State updated
    end

    opt User pulls to refresh
        User->>View: Pull-to-Refresh Gesture
        View->>Store: await loadAllPets(force: true)
        Note over Store: Bypasses TTL check
        Store->>Repo: fetchPets()
    end
```

---

## 2. Feature: Smart Water Tracker

The Water Tracker prevents dehydration while protecting against overfeeding, based on standard Veterinary guidelines.

### Logic & Guidelines
1. **Daily Target:** `Weight (kg) * 50.0 ml`
2. **Safe Hourly Intake Limit:** `Weight (kg) * 15.0 ml`

### Water Overfeeding Protection Flowchart
*(This logic runs in real-time as the user presses the `+X ml` buttons, before the data is saved).*

```mermaid
flowchart TD
    Start(["User clicks +20 ml button"]) --> GetWeight
    GetWeight["Get Pet Weight (Fallback to 4.0 kg if nil)"] --> CalcHourlyMax
    CalcHourlyMax["Calculate Max Hourly Intake (Weight * 15 ml)"] --> FetchRecent
    FetchRecent["Fetch WaterLogs from past 60 mins"] --> SumLogs
    SumLogs["Calculate: Recent Total = Sum(Recent Logs) + Input Amount"] --> CheckCondition
    
    CheckCondition{"Recent Total > Max Hourly?"}
    
    CheckCondition -- Yes --> FindOldest["Find oldest log in 60 min window"]
    FindOldest --> CalcWait["Calculate Wait Time: 60 mins - Time since oldest log"]
    CalcWait --> ShowWarning["Show Orange UI Warning: Please wait X minutes"]
    
    CheckCondition -- No --> CheckDaily{"Daily Target Reached?"}
    
    CheckDaily -- Yes --> ShowParty["Show Green UI Success: Daily Goal Reached! 🎉"]
    CheckDaily -- No --> ShowRemain["Show Orange UI Info: Remaining Daily Target"]
    
    ShowWarning --> AllowSave["Enable Save Button"]
    ShowParty --> AllowSave
    ShowRemain --> AllowSave
    
    AllowSave --> End(["User clicks Save -> Persist to SwiftData"])
```

---

## 3. Feature: Litter Box (Waste Tracking)

The Litter Box feature allows users to log bathroom habits to track urinary and digestive health (Pee, Poop, Vomit).

### Offline-First Architecture
Because users might log bathroom habits in areas with poor internet (e.g. bathroom, basement), the Litter Box relies on an **Offline-First Synchronization** strategy. 

1. **Local Persist First:** When the user hits "Save", the log is immediately persisted to `SwiftData` locally. The UI instantly updates, making the app feel extremely responsive.
2. **Background Sync:** A background task (`Task { ... }`) attempts to push the data to the backend via `LitterSyncManager`.
3. **Resilience:** If the network fails, the API call throws an error and fails silently, but the data remains safe in `SwiftData`. When the app regains connectivity or on the next app launch, a synchronization script can push pending items.

```mermaid
sequenceDiagram
    actor User
    participant View as LitterDashboardView
    participant SyncMgr as LitterSyncManager
    participant DB as SwiftData (Local)
    participant API as Vertex Backend

    User->>View: Logs "Pee", status "Normal"
    View->>SyncMgr: saveLog(type: "Pee", status: "Normal")
    
    SyncMgr->>DB: Context.insert(newLog)
    Note right of DB: Log is instantly visible on screen
    View-->>User: Success Haptic Feedback
    
    SyncMgr-)API: Async Task: POST /api/v1/litter (Background)
    alt Network Success
        API-->>SyncMgr: 201 Created
        Note right of SyncMgr: Silent success
    else Network Failure
        API-->>SyncMgr: 500 / Network Error
        Note right of SyncMgr: Error caught. Log remains safely in SwiftData.<br/>Will sync later.
    end
```

---

## 4. Data Mapping & Schema

To maintain Domain-Driven Design (DDD), the app maps local `SwiftData` models to Network `DTOs` (Data Transfer Objects). This prevents database migrations from breaking API compatibility and vice-versa.

### `Pet` (SwiftData Model) -> `PetDTO` (Backend)
| SwiftData Property | Type | Backend DTO Field | Description |
|--------------------|------|-------------------|-------------|
| `id` | UUID | `id` (String) | Unique identifier for the pet |
| `ownerId` | UUID? | `ownerId` (String) | ID of the user who owns the pet |
| `name` | String | `name` | Pet's name |
| `species` | String | `species` | "Cat", "Dog", etc. |
| `breed` | String | `breed` | Breed name |
| `birthDate` | Date | `birthDate` | Date of birth for age calculation |
| `currentWeight`| Double?| `currentWeight`| Weight in kg (default 4.0 if nil)|
| `avatarData` | Data? | `avatarData` | Binary image data for the avatar|

### `WaterLog` (SwiftData Model)
| SwiftData Property | Type | Description |
|--------------------|------|-------------|
| `id` | UUID | Unique identifier for the log |
| `date` | Date | Timestamp of when water was given |
| `amount` | Int | Amount of water in **ml** |
| `pet` | Pet? | Relationship link back to the Pet model |

### `LitterLog` (SwiftData Model)
| SwiftData Property | Type | Description |
|--------------------|------|-------------|
| `id` | UUID | Unique identifier for the log |
| `date` | Date | Timestamp of the event |
| `type` | String | "pee", "poop", "vomit" |
| `status` | String | Describes quality (e.g. "normal", "diarrhea") |
| `amount` | Int | (Optional) Size metric if applicable |
| `notes` | String | User provided custom description |
| `pet` | Pet? | Relationship link back to the Pet model |
