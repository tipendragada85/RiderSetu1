# RideSetu

RideSetu is an admin-only Android ride-management starter with a PHP 8/MySQL API.
It is intended for local development with XAMPP and Android Studio.

## Included
- Android admin app: login, dashboard metrics, refresh and logout
- PHP REST-style API: authentication, dashboard, drivers, rides and fare settings
- MySQL schema
- GitHub Actions workflow that installs Gradle and builds/uploads a debug APK
- No Firebase dependency and no `google-services.json` requirement

## 1. Android build (GitHub Actions)
1. Push this repository to GitHub.
2. Open **Actions** → **RideSetu Android APK** → **Run workflow**.
3. Download the `RideSetu-debug-apk` artifact when the workflow completes.

The workflow uses Gradle 8.9 and JDK 17. It intentionally invokes the installed `gradle`
command rather than `./gradlew`; this repository does not need a wrapper JAR or executable
permission, avoiding the earlier `gradlew: No such file or directory` error.

## 2. Android build (local)
Install JDK 17, Android SDK (API 35), and Gradle 8.9. From this folder run:
```bash
gradle :app:assembleDebug
```
APK output:
`app/build/outputs/apk/debug/app-debug.apk`

## 3. Backend on XAMPP
1. Copy `backend` into `C:\xampp\htdocs\ridesetu\backend`.
2. Start Apache and MySQL in XAMPP.
3. Open phpMyAdmin and import `backend/database/ridesetu.sql`.
4. Create the first admin from a terminal:
   ```bash
   cd C:\xampp\htdocs\ridesetu\backend
   C:\xampp\php\php.exe tools\create_admin.php admin "ChangeThisPassword!"
   ```
   Choose a strong password. The command refuses to run through a web server.
5. Check the API:
   `http://localhost/ridesetu/backend/api/index.php?action=health`

## 4. Connect the Android app
The default API URL is for the Android emulator:
`http://10.0.2.2/ridesetu/backend/api/`

For a physical Android phone, change `API_BASE_URL` in `app/build.gradle.kts` to your computer's
LAN address, for example:
`http://192.168.1.20/ridesetu/backend/api/`
The phone and computer must be on the same Wi-Fi network, and Windows Firewall must allow Apache.
For production, use HTTPS and change the app's API URL to your deployed HTTPS endpoint.

## API endpoints
All endpoints accept JSON. Protected endpoints require `Authorization: Bearer <token>`.

- `POST index.php?action=login` — `{"username":"admin","password":"..."}`
- `GET index.php?action=dashboard`
- `GET index.php?action=drivers`
- `POST index.php?action=drivers` — create driver
- `GET index.php?action=rides`
- `GET index.php?action=settings`
- `POST index.php?action=settings` — update base fare, per-km fare, per-minute fare, commission

## Important deployment notes
- This is a development starter, not a production-ready ride-hailing platform.
- Configure HTTPS, backups, rate limiting, audit logs, secure admin password policy and server-side
  validation before public deployment.
- Do not commit real production secrets or customer/driver personal data.
- Online payments are not integrated; the backend records cash/online as payment methods only.
- Live GPS, maps, push notifications, driver/customer apps and payment-gateway settlement are
  intentionally outside this first admin module.
