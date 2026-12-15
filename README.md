# Skeddy Search

Android search client for the [Skeddy platform](https://github.com/TrembitaLogs/skeddy-backend). It runs on a dedicated device, applies driver preferences locally and reports ride offers to the backend. Drivers manage searches through the separate [main app](https://github.com/TrembitaLogs/skeddy-mobile-main).

## How offers are processed

- [RideFilter](app/src/main/java/com/skeddy/filter/RideFilter.kt) evaluates offers against driver preferences. The [filter tests](app/src/test/java/com/skeddy/filter/RideFilterTest.kt) show which offers qualify.
- [RideDataMapper](app/src/main/java/com/skeddy/network/models/RideDataMapper.kt) converts ride data into the reporting format.
- [SkeddyApi](app/src/main/java/com/skeddy/network/SkeddyApi.kt) defines the calls for reporting rides and sending device heartbeats.

## Stack

Kotlin · Android (minSdk 28, targetSdk 34) · Coroutines · Room · WorkManager · Retrofit · OkHttp · kotlinx.serialization · EncryptedSharedPreferences · Play Services Location · Material · GitHub Actions · Contabo Object Storage

## Status

Source published for transparency. Closed to external contributions.

## License

Proprietary. All rights reserved. See [LICENSE](LICENSE).
