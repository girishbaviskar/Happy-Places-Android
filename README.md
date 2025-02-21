### Happy Places (Android • Kotlin)

An Android app to save and revisit your favorite places. Add a place with a title, description, date, photo, and location, then view it in a beautiful list and open it on Google Maps. Locations can be selected via Google Places Autocomplete or by using your current GPS location; latitude/longitude are reverse‑geocoded to a human‑readable address. Data is stored locally and persists across launches.

### Features

- **Add and edit places**: title, description, date, photo (gallery or camera), location
- **Persistent storage**: saved locally using SQLite
- **Google Maps integration**: view a place on the map with a marker and camera animation
- **Google Places Autocomplete**: search and pick an address; capture lat/lng
- **Use current location**: get GPS position via Fused Location Provider
- **Reverse geocoding**: convert lat/lng to a readable address
- **Swipe actions**: edit and delete directly from the list

### Tech stack

- **Language**: Kotlin
- **UI**: AndroidX, Material Components, RecyclerView
- **Maps/Places**: Google Maps SDK for Android, Google Places SDK
- **Location**: Fused Location Provider
- **Permissions**: Dexter runtime permissions helper
- **Images**: Camera intent, Gallery picker, internal storage, CircleImageView
- **Database**: SQLite via `SQLiteOpenHelper`

### Project structure

- **`app/src/main/java/com/happyplaces/activities/`**
  - `MainActivity` — list of places, add button, swipe to edit/delete
  - `AddHappyPlaceActivity` — create/edit a place, date picker, image picker, Places autocomplete, current location
  - `HappyPlaceDetailActivity` — detail view with image and description
  - `MapActivity` — shows the selected place on Google Maps
- **`app/src/main/java/com/happyplaces/adapters/`**
  - `HappyPlacesAdapter` — RecyclerView adapter with click/swipe support
- **`app/src/main/java/com/happyplaces/database/`**
  - `DatabaseHandler` — CRUD for the `HappyPlacesTable`
- **`app/src/main/java/com/happyplaces/models/`**
  - `HappyPlaceModel` — data class used across the app
- **`app/src/main/java/com/happyplaces/utils/`**
  - `GetAddressFromLatLng`, `SwipeToEditCallback`, `SwipeToDeleteCallback`

### Data model

```kotlin
data class HappyPlaceModel(
    val id: Int,
    val title: String,
    val image: String,
    val description: String,
    val date: String,
    val location: String,
    val latitude: Double,
    val longitude: Double
)
```

SQLite table created by `DatabaseHandler`:

```sql
CREATE TABLE HappyPlacesTable(
  _id INTEGER PRIMARY KEY,
  title TEXT,
  image TEXT,
  description TEXT,
  date TEXT,
  location TEXT,
  latitude TEXT,
  longitude TEXT
);
```

### Requirements

- Android Studio (Arctic Fox or newer recommended)
- Android SDK: compile/target SDK 29, min SDK 21
- Google Cloud project with enabled APIs: Maps SDK for Android and Places API

### Setup

1. **Clone and open** the project in Android Studio.
2. **Add your Google API key** (used for both Maps and Places):
   - In `app/src/main/res/values/strings.xml`, set a string resource named `google_maps_api_key` with your key.
   - The manifest references this key via `<meta-data android:name="com.google.android.geo.API_KEY" android:value="@string/google_maps_api_key"/>`.
3. **Sync Gradle** to download dependencies.
4. **Run** on a device/emulator with Google Play services.

### Permissions

Declared in `AndroidManifest.xml` and requested at runtime as needed:

- **Location**: `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` (current location, Maps)
- **Camera**: `CAMERA` (capture a photo)
- **Storage**: `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE` (pick/save images)

Runtime permission flows are handled by Dexter in `AddHappyPlaceActivity`.

### How it works

- **Create a place**: pick a date, choose/take a photo, search a location with Places or use current location, then save.
- **List view**: all saved places shown in a RecyclerView; tap to view details.
- **Map view**: from details, open the place on Google Maps with a marker.
- **Edit/Delete**: swipe list items to edit or remove; database updates reflect immediately.

### Build config (key deps)

- `com.google.android.libraries.places:places:2.1.0`
- `com.google.android.gms:play-services-location:17.0.0`
- `com.karumi:dexter:6.0.1`
- `de.hdodenhof:circleimageview:3.0.1`

### Notes

- Keystore, signing configs, and API keys should not be committed; see `.gitignore`.
- Images are stored in internal app storage; only the file path is persisted in SQLite.

### Screenshots (optional)

Add screenshots to a `docs/` folder and embed them here once available.
