Telegram Auto Downloader: TDLib personal account edition (source prototype)
Version 0.3 adds a SQLite-backed persistent queue, re-fetches queued messages after TDLib login, and exports completed documents to Downloads/TelegramAutoDownloader using MediaStore on Android 10+. A manual retry button and queue summary are included.
This replaces the Bot API polling MVP with a personal Telegram account integration using TDLib JNI. You can sign in with phone, login code and optional 2-step password; list chats/channels; select monitored chats; and automatically request downloads for new document messages, including ZIP and RAR archives. A foreground service keeps the TDLib client active while the app UI is not visible.
Important: TDLib native dependency is NOT included
This is a source prototype, not a ready-to-build APK. TDLib's Java API and native .so libraries must be built for Android and supplied separately. This repository intentionally does not include third-party binaries or API credentials. Without them Gradle compilation will fail.
Obtain api_id and api_hash at https://my.telegram.org under API development tools.
Follow official TDLib Android build: https://github.com/tdlib/td/tree/master/example/android . Build Java JNI interface, not JSON interface.
Package generated org.drinkless.tdlib.Client and TdApi Java classes into app/libs/tdlib.jar.
Copy libtdjni.so and any required native dependencies into app/src/main/jniLibs/<abi>/ for each ABI you target (e.g. arm64-v8a).
Check API compatibility: TDLib Java constructors change across versions. Adapt SetTdlibParameters, GetChats and Client.create if the generated bindings differ from this prototype.
Open in Android Studio, sync and compile; install on device; enter credentials; complete login; refresh chats; select checkboxes.
Known limitations / production TODO
Service is started by a user action, with persistent notification. Android may stop it; Android 15+ foreground data-sync services have time limits. Not guaranteed 24/7 background monitoring. Implement recovery and Android-compliant job scheduling for production.
Only new document messages observed while TDLib is connected are processed. No backfill/history scan yet. Existing messages and messages received during downtime are not guaranteed to download.
Completed downloads are exported to public Downloads on Android 10+. Android 8-9 export is not implemented.
Chat selection and queue records persist. Recovery retries unfinished items after authorization; automatic service restart is not guaranteed and recovery of messages no longer accessible can fail.
Login flows requiring QR confirmation, email, account registration or unusual auth states are not implemented.
A basic queue summary is available; there is no full progress UI, pause/resume control, encrypted API-hash storage, or automated tests.
Interrupted MediaStore exports are retried, but a crash between writing the file and marking the queue complete can produce a duplicate export.
TDLib's download behavior and native build must be verified on a real Android device before release.
Never commit Telegram session files, credentials or downloaded content to GitHub.
GitHub
Upload this source tree, then follow the TDLib dependency steps above. See .gitignore for excluded local artifacts.
Sources
https://core.telegram.org/tdlib/docs/
https://github.com/tdlib/td/tree/master/example/android
https://github.com/tdlib/td/blob/master/example/java/org/drinkless/tdlib/example/Example.java
https://core.telegram.org/api/obtaining_api_id
https://developer.android.com/develop/background-work/services/fgs/timeout
v0.3 recovery design
The SQLite queue is keyed by chat ID and message ID. On TDLib authorization, unfinished messages are fetched again, their current file IDs are refreshed, and downloads requested. Completed file updates trigger a MediaStore export; only after a successful export is the queue row marked done.
