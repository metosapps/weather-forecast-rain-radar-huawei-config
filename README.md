# Rain Radar for AppGallery

Public app settings for `com.weather_forecast.accurate_live_weather.huawei`. Keep this file free of credentials. The Android app reads this repository's `main/config.json` over HTTPS and checks the application, store, schema and revision before applying it.

Once the matching app and ad placements exist in Petal Publisher Center, put the approved Banner, Native and Interstitial IDs in the matching fields. Set each placement's `enabled` flag, the `ads.enabled` flag and `kill_switches.ads_enabled` to `true`, then increment `revision`. Disabling the global switch stops ad requests. The bundled defaults keep ads off until a valid production configuration is available. A device's app-level advertising choice and SDK availability also affect whether it can request ads.

The other controls are the video link, support and policy links, the maintenance screen and AppGallery update messages. Leave the minimum version unchanged until the required version is available in AppGallery. [Privacy](PRIVACY.md) · [Terms](TERMS.md)

For Huawei builds with In-App Purchases, set `kill_switches.iap_checkout_enabled` to `false` and increment `revision` to pause new checkouts. Existing verified purchases can still remove ads and be restored. AppGallery Connect sets product availability and localized prices. The app verifies purchases against the public payment key from its AppGallery build configuration.
