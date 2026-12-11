# Customizing Orbita Mobile

A short tour of what you change to make Orbita Mobile your own store. All UI and logic live in the
shared Kotlin module, so each change applies to Android and iOS together.

> This preview repository has no source code. The paths below refer to the project you download from
> [Codester](https://www.codester.com/items/78241/orbita-mobile-kmp-shopping-app-ui-kit).

## Where things live

| What | Where |
|---|---|
| Brand name, tagline, support email, hero image | `KitConfig.Brand` |
| Image CDN for product photos | `KitConfig.imageBaseUrl` |
| Data source (Mock / Http / Custom), API base URL, endpoints | `KitConfig.dataSource`, `KitConfig.Api` |
| Currencies, tax, free-shipping threshold, return window | `KitConfig.Commerce` |
| WhatsApp number, support hours | `KitConfig.Support` |
| Colours (light + dark), type scale | `ui/theme/Theme.kt` (`LightTokens`, `DarkTokens`, `typography()`) |
| Texts (English + Arabic) | `ui/i18n/Strings.kt` |
| In-app logo mark | `BrandMark` in `ui/components/Components.kt` |
| Android app ID / name / icon | `androidApp/build.gradle.kts`, `res/values/strings.xml`, `res/drawable/ic_launcher_foreground.xml` |
| iOS bundle ID / name / team / icon | `iosApp/Configuration.xcconfig`, `Assets.xcassets/AppIcon.appiconset` |

`KitConfig.kt` is the only file most buyers need to edit.

## 1. Brand

```kotlin
object KitConfig {
    object Brand {
        const val NAME = "Northwind"
        const val TAGLINE = "Shoes for the long way round"
        const val SUPPORT_EMAIL = "help@northwind.example"
        const val HERO_IMAGE = "/assets/hero/spring.webp"
    }
    const val imageBaseUrl: String = "https://cdn.northwind.example"
}
```

## 2. Colours

Every screen reads the token set, so changing it restyles the whole app in both themes:

```kotlin
val LightTokens = OrbitaColors(
    accent = Color(0xFF0B3D2E),   // buttons, selected chips, active tab
    sale = Color(0xFFD9480F),     // sale prices and badges
    bg = Color(0xFFF7F5F0),
    surface = Color(0xFFFFFFFF),
    // …
    isDark = false,
)
```

Check both themes under **Account → Settings → Theme**.

## 3. Texts and languages

English is `open class Strings`, and Arabic is `object ArabicStrings : Strings()`. To add a language:

1. Create `object HindiStrings : Strings() { override val shopNow = "अभी खरीदें" … }`.
   Strings you don't override fall back to English.
2. Add `Hindi("hi")` to `AppLanguage` in `data/store/Stores.kt`.
3. Map it in `App.kt` and add a chip on the Settings screen.

For a right-to-left language add `override val isRtl = true` and the whole layout mirrors.

## 4. Connect your backend

```kotlin
val dataSource: DataSource = DataSource.Mock   // Mock | Http | Custom
```

- **Mock:** bundled JSON. Works offline, and orders and reviews created in the app are saved on the device.
- **Http:** a ready Ktor REST adapter. Set `KitConfig.Api.BASE_URL`. It sends `Authorization: Bearer <token>`,
  and a 4xx `{ "message", "field" }` response becomes an inline form error.
- **Custom:** implement only the repositories you need (for example `ProductRepository`) and bind them
  in `data/custom/CustomAdapters.kt`. Everything you don't bind falls back to the mock, so you can move
  one screen at a time.

```kotlin
val customDataModule: Module = module {
    single { createApiClient(get()) }
    single<ProductRepository> { MyProductRepository(get()) }
}
```

The API contract matches the Orbita web storefront, so one backend can serve the website and both apps.

## 5. App icon

- **Android:** an adaptive icon. Replace `res/drawable/ic_launcher_foreground.xml`
  (Android Studio → New → Image Asset) and change the `orbita_bg` colour.
- **iOS:** replace `AppIcon.appiconset/AppIcon-1024.png` with a 1024×1024 PNG that has no transparency.

## 6. Build

```bash
./gradlew :androidApp:assembleDebug       # Android APK
open iosApp/iosApp.xcodeproj               # iOS: pick a simulator or device, press Run
./gradlew :shared:testAndroidHostTest :shared:iosSimulatorArm64Test   # tests
```

For release, use your own Android keystore (keep it out of git) and set your Apple team in
`Configuration.xcconfig`.

---

**[Get Orbita Mobile on Codester](https://www.codester.com/items/78241/orbita-mobile-kmp-shopping-app-ui-kit)**
