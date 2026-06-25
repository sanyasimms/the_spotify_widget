# SyncVibe — Step 1 Local Environment Setup

This brings up the Python/FastAPI backend and the Expo React Native client
so they can talk to each other on your local network, including a real
device for push-notification testing (the simulator/emulator can't receive
real APNs/FCM pushes for the Live Activity flow).

---

## 0. Prerequisites

- Python 3.11+
- Node.js 20+ and npm
- MongoDB running locally (or a free Atlas cluster — just swap `MONGO_URI`)
- A Cloudinary account (free tier is fine) for video hosting
- A Firebase project with a service-account JSON (Android push)
- An Apple Developer account with a `.p8` APNs Auth Key (iOS push) — this
  requires a paid Apple Developer Program membership; Live Activities
  cannot be pushed without it
- Xcode (for iOS) and/or Android Studio (for Android) installed if you want
  to run on simulators/emulators in addition to physical devices

---

## 1. Backend setup

```bash
cd syncvibe/backend

# Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure secrets
cp .env.example .env
# now edit .env and fill in:
#   - your local/Atlas MONGO_URI
#   - Cloudinary cloud name / key / secret
#   - paths to your Firebase service-account JSON and APNs .p8 key,
#     plus your APNS_KEY_ID and APNS_TEAM_ID from the Apple Developer portal

# Make sure MongoDB is actually running locally, e.g.:
#   brew services start mongodb-community   (macOS)
#   sudo systemctl start mongod              (Linux)

# Load .env into the process and start the API
export $(grep -v '^#' .env | xargs)   # or use python-dotenv / `uvicorn --env-file .env`
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Verify it's up:

```bash
curl http://localhost:8000/api/v1/health
```

**Find your machine's LAN IP** (you'll need this for the phone to reach
your laptop — `localhost` from the phone means the phone itself, not your
computer):

```bash
# macOS
ipconfig getifaddr en0
# Linux
hostname -I
# Windows
ipconfig
```

Note that IP (e.g. `192.168.1.42`) for the next step.

---

## 2. Mobile app setup

```bash
cd syncvibe/mobile

npm install

# Point the app at your backend using the LAN IP from step 1,
# NOT localhost — a physical phone can't resolve your laptop's localhost.
echo "EXPO_PUBLIC_API_BASE_URL=http://192.168.1.42:8000" > .env
```

Initialize NativeWind's Tailwind config (one-time):

```bash
npx tailwindcss init
```

Add this to the generated `tailwind.config.js`:

```js
module.exports = {
  content: ["./**/*.{js,jsx,ts,tsx}"],
  theme: { extend: {} },
  plugins: [],
};
```

### Generate native projects (required for Live Activities + native widgets)

Both `expo-apple-targets` and `react-native-android-widget` require native
code that Expo Go cannot run — you need a custom dev client / prebuilt
project from this point on, not Expo Go.

```bash
npx expo prebuild --clean
```

### Run on iOS (physical device required for real Live Activity push testing)

```bash
npx expo run:ios --device
```

In Xcode (which `prebuild` will have opened/generated), set your real Apple
Developer Team under the main app target AND under the
`SyncVibeWidget` extension target's Signing & Capabilities — both targets
need valid signing or the build will fail.

### Run on Android

```bash
npx expo run:android
```

---

## 3. Wiring up push tokens (manual step for local testing)

Since this build doesn't include the token-registration UI, register a
device manually after first launch by hitting your own backend from a
terminal once you have a real token printed to your Metro/Xcode console
(log it from wherever you call `Notifications.getDevicePushTokenAsync()`):

```bash
curl -X POST http://localhost:8000/api/v1/users/<user_id>/register-device \
  -F "token=<the_real_device_token>" \
  -F "platform=ios"   # or "android"
```

---

## 4. End-to-end smoke test

1. Create a group:
   ```bash
   curl -X POST http://localhost:8000/api/v1/groups/create \
     -H "Content-Type: application/json" \
     -d '{"group_name": "Test Circle", "creator_id": "usr_alice", "member_ids": ["usr_bob"]}'
   ```
2. Register both `usr_alice`'s and `usr_bob`'s real device tokens (step 3).
3. From the app logged in as Alice, record a 10s clip, pick a song, hit
   "Sync It."
4. Bob's device should receive the silent push and (Android) the home
   screen widget should refresh, or (iOS) a Live Activity should appear on
   the Lock Screen if one was already started, or start fresh on next
   foreground.

If nothing arrives: check the backend logs first (`fan_out_moment` logs a
warning per failed token) — a misconfigured `.p8`/Firebase credential is
the most common Step 1 failure, not the app code.
