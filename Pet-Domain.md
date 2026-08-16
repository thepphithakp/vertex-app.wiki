# Pet Domain (Deep Dive) 🐈

The Pet Domain handles all interactions, data tracking, and health analysis for the user's pets. It is designed to be offline-first using `SwiftData` with a robust background synchronization strategy.

---

## 1. Data Mapping & Schema Tables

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

---

## 2. Feature: Pet Caching & List Loading

To maximize performance, the mobile app utilizes an in-memory cache managed by the `PetStore` environment object, paired with a Time-To-Live (TTL) mechanism of 1 day (86,400 seconds).

### Sequence Diagram: Fetching Pet List
```mermaid
sequenceDiagram
    actor User
    participant View as PetManagementView
    participant Store as PetStore
    participant Repo as RemotePetRepository
    participant API as Vertex Backend (k3s)

    User->>View: Opens "My Cats" or "Pet Hub"
    View->>Store: await loadAllPets(force: false)
    
    alt Cache is Valid (Not empty & TTL < 1 day)
        Store-->>View: Returns immediately
        View-->>User: Displays cached Pet list (0 ms delay)
    else Cache Expired or Empty
        Store->>Repo: fetchPets()
        Repo->>API: GET /api/v1/pets (with JWT Token)
        API-->>Repo: JSON Array [PetDTO]
        Repo-->>Store: Mapped [Pet] domain objects
        Store->>Store: updatePets() & reset lastFetchTime
        Store-->>View: State updated
        View-->>User: Renders fresh Pet list
    end

    opt User pulls to refresh
        User->>View: Pull-to-Refresh Gesture
        View->>Store: await loadAllPets(force: true)
        Note over Store: Bypasses TTL check
        Store->>Repo: fetchPets()
        Repo-->>Store: Returns updated [Pet]
        Store-->>View: State updated
    end
```

---

## 3. Feature: Smart Water Tracker

The Water Tracker prevents dehydration while protecting against overfeeding, based on standard Veterinary guidelines.

### Logic & Guidelines
1. **Daily Target:** `Weight (kg) * 50.0 ml`
2. **Safe Hourly Intake Limit:** `Weight (kg) * 15.0 ml`

### Flowchart: Water Overfeeding Protection Logic
```mermaid
flowchart TD
    Start([User inputs water amount e.g. +20 ml]) --> GetWeight
    GetWeight[Get Pet Weight<br>(Fallback to 4.0 kg if nil)] --> CalcHourlyMax
    CalcHourlyMax[Calculate Max Hourly Intake<br>Max = Weight * 15 ml] --> FetchRecent
    FetchRecent[Fetch WaterLogs from past 60 mins] --> SumLogs
    SumLogs[Calculate: Recent Total =<br>Sum(Recent Logs) + Input Amount] --> CheckCondition
    
    CheckCondition{Recent Total <br>> Max Hourly?}
    
    CheckCondition -- Yes --> FindOldest[Find oldest log in 60 min window]
    FindOldest --> CalcWait[Calculate Wait Time:<br>60 mins - Time since oldest log]
    CalcWait --> ShowWarning[Show Orange UI Warning:<br>Please wait X minutes to prevent vomiting]
    
    CheckCondition -- No --> CheckDaily{Daily Target Reached?}
    
    CheckDaily -- Yes --> ShowParty[Show Green UI Success:<br>Daily Goal Reached! 🎉]
    CheckDaily -- No --> ShowRemain[Show Orange UI Info:<br>Remaining Daily Target]
    
    ShowWarning --> AllowSave[Enable Save Button]
    ShowParty --> AllowSave
    ShowRemain --> AllowSave
    
    AllowSave --> End([User clicks Save -> Persist to SwiftData])
```

---

## 4. Feature: Litter & Bathroom Tracking

Allows users to log litter box activities (Pee, Poop, Vomit) to track urinary and digestive health.

### Sequence Diagram: Offline-First Synchronization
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
        Note right of SyncMgr: Error caught. Log remains safely in SwiftData.<br>Will sync later.
    end
```
