# EasyWallet

Keep track of what you subscribe to, what it costs, and when the next payment is due.

[![App Store](https://img.shields.io/badge/App_Store-Download-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/6478509715)
[![Google Play](https://img.shields.io/badge/Google_Play-Download-414141?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=io.github.coho04.easy_wallet)

EasyWallet is a Flutter app that collects your recurring payments in one place. It stores everything on the device, reminds you before money leaves your account, and shows what your subscriptions add up to over a month or a year. Optional sync via iCloud or Google Drive carries the data between your devices.

---

## Features

### Subscriptions

Each subscription holds a title, an amount, a start date, a billing rate (monthly or yearly), a payment method, a reminder cycle, optional notes, and a website. The website is used to fetch the service's icon, which is why entries show up with their real logo.

- **Optional end date** — a cancelled subscription runs until that day and is not billed afterwards. The day itself still counts.
- **Pause** — keeps the entry but stops billing and reminders.
- **Pin** — keeps important entries at the top.
- **Search and sort** — by name, price, or days remaining.

### Categories

Free-form categories with a colour of your choice. A subscription can belong to several. Categories drive the colour coding in the calendar and can be hidden entirely if you do not use them.

### Calendar

A month grid showing which subscriptions are billed on which day, drawn with their icons and ringed in their category colour. Below the grid, the selected day is listed in full; above it, the total for the displayed month.

Billing dates are derived from the subscription itself, so nothing has to be maintained twice. Month ends are handled without drift: a subscription starting on the 31st falls on the 28th in February and returns to the 31st in March.

### Statistics

- Remaining costs until the end of the month and of the year
- The most expensive subscriptions
- Cost distribution as a pie chart
- Monthly trend
- Totals since installation, and active versus paused

Paused and expired subscriptions are left out of these figures.

### Reminders

Local notifications before a payment is due — on the day, one day, two days, or a week ahead, configurable per subscription. Scheduling runs in the background, so it works without opening the app. Optionally the amount is included in the notification.

### Sync and privacy

Data lives in a local SQLite database on the device. Sync to iCloud or Google Drive is optional and off by default.

The app can be locked so that subscriptions are only shown after a successful face scan. The lock requires face recognition specifically — devices offering only a fingerprint, and the device passcode, are not accepted as a fallback.

### Settings

Notifications on/off, amounts in notifications, notification time, biometric lock, currency (more than 40 supported), a monthly budget limit with a warning banner once you pass it, and whether categories are shown at all.

---

## Platforms

| Platform | Status |
| --- | --- |
| iOS | Published on the [App Store](https://apps.apple.com/app/6478509715) |
| Android | Published on [Google Play](https://play.google.com/store/apps/details?id=io.github.coho04.easy_wallet) |
| macOS, Windows, Linux, Web | Build targets exist in the repository; they are not published |

The interface is available in German and English and follows the system language.

---

## Under the hood

| | |
| --- | --- |
| Framework | Flutter 3.47.1 (pinned identically in CI and Xcode Cloud) |
| UI | Cupertino only — the app uses no Material widgets |
| Storage | sqflite, schema version 5, migrated with `ALTER TABLE` on upgrade |
| State | `provider` (`SubscriptionProvider`, `CategoryProvider`, `CurrencyProvider`) |
| Localisation | `intl` with `intl_utils`, sources in `lib/l10n/*.arb` |
| Notifications | `flutter_local_notifications` with `background_fetch` and `workmanager` |
| Charts | `fl_chart` and `syncfusion_flutter_charts` |
| Error reporting | Sentry |

### Where things live

| Path | Contents |
| --- | --- |
| `lib/model/` | `Subscription`, `Category`, and their SQL |
| `lib/provider/` | Application state |
| `lib/class/` | Pure logic without I/O, such as billing date expansion and amount formatting |
| `lib/views/main/` | The five tabs: subscriptions, categories, calendar, statistics, settings |
| `lib/views/components/` | Reusable widgets |
| `lib/managers/` | Background work and notification scheduling |
| `lib/l10n/` | Translation sources |
| `test/` | Unit and widget tests |

---

## Building it yourself

```bash
git clone https://github.com/Coho04/EasyWallet.git
cd EasyWallet
flutter pub get
flutter run
```

Use Flutter **3.47.1**. Other versions may fail to resolve dependencies — the version is pinned in `.github/workflows/build.yml` and in `ios/ci_scripts/ci_post_clone.sh`, and both should be changed together.

```bash
flutter test              # unit and widget tests
flutter analyze           # static analysis
```

Translations are generated, not written by hand. After editing `lib/l10n/intl_de.arb` or `intl_en.arb`:

```bash
dart pub global run intl_utils:generate
```

---

## Contributing

Issues and pull requests are welcome. Please see [CONTRIBUTING.md](https://github.com/Coho04/EasyWallet/blob/main/CONTRIBUTING.md) and the [Code of Conduct](https://github.com/Coho04/EasyWallet/blob/main/CODE_OF_CONDUCT.md) in the repository, and report security findings the way [SECURITY.md](https://github.com/Coho04/EasyWallet/blob/main/SECURITY.md) describes.

- [Report a bug or request a feature](https://github.com/Coho04/EasyWallet/issues)