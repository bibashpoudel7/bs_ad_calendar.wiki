# Welcome to the bs_ad_calendar wiki!

> A fully customizable **Nepali (Bikram Sambat)** and **English (Gregorian)** calendar widget for Flutter.
> **Zero external dependencies** — Flutter SDK only.

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Installation](#installation)
4. [Architecture](#architecture)
5. [Calendar Modes](#calendar-modes)
6. [Widgets](#widgets)
   - [NepaliCalendarWidget](#nepalicalendarwidget)
   - [GregorianCalendarWidget](#gregoriancalendarwidget)
7. [Date Pickers](#date-pickers)
   - [Single Date Picker](#single-date-picker)
   - [Date Range Picker](#date-range-picker)
8. [Range Selection (Inline)](#range-selection-inline)
9. [Event Markers](#event-markers)
10. [Date Conversion API](#date-conversion-api)
11. [NepaliDate Model](#nepalidate-model)
12. [NepaliDateRange Model](#nepalidaterange-model)
13. [Theming](#theming)
    - [NepaliCalendarThemeData (one-stop)](#nepalicalendarthemedata-one-stop)
    - [Granular Style Overrides](#granular-style-overrides)
    - [Range Style](#range-style)
14. [Locale Options](#locale-options)
15. [Date Priority](#date-priority)
16. [Year / Month Picker](#year--month-picker)
17. [Supported Date Range](#supported-date-range)
18. [Testing](#testing)
19. [Changelog](#changelog)
20. [Contributing](#contributing)
21. [License](#license)

---

## Overview

`bs_ad_calendar` is a Flutter package that provides dual-mode calendar widgets supporting both the **Bikram Sambat (BS)** Nepali calendar and the **Gregorian (AD)** English calendar. It handles date conversion between the two systems across a wide historical and future range (BS 1970–2250), and offers extensive theming and localization options.

**Package:** [`bs_ad_calendar` on pub.dev](https://pub.dev/packages/bs_ad_calendar)  
**Repository:** [github.com/bibashpoudel7/bs_ad_calendar](https://github.com/bibashpoudel7/bs_ad_calendar)  
**Test App:** [github.com/bibashpoudel7/calendar_test_app](https://github.com/bibashpoudel7/calendar_test_app)  
**Author:** Bibash Poudel — Sr. Full Stack Developer ([pdlbibash77@gmail.com](mailto:pdlbibash77@gmail.com))

---

## Features

- **Dual calendar modes** — Nepali (Bikram Sambat) or Gregorian display
- **AD ↔ BS date conversion** covering BS 1970–2250 (AD 1913–~2193)
- **Interactive monthly calendar widget** with tap-to-jump year/month picker
- **Single-date picker dialog** (`showNepaliDatePicker`)
- **Date range picker dialog** (`showNepaliDateRangePicker`)
- **Range selection mode** with highlighted start/end caps and in-range bar
- **Tri-locale** — English (`Baisakh`), Nepali (`बैशाख`), or both simultaneously
- **Optional dual date display** — show both calendar systems at once
- **`DatePriority`** — choose whether BS or AD is the large primary number
- **Secondary date color customization** for selected/today states
- **One-stop theme object** (`NepaliCalendarThemeData`)
- **Event markers** with custom builder
- **Zero extra dependencies** — Flutter SDK only

---

## Installation

Add the package to your `pubspec.yaml`:

```yaml
dependencies:
  bs_ad_calendar: ^1.0.1
```

Then run:

```bash
flutter pub get
```

Import in your Dart files:

```dart
import 'package:bs_ad_calendar/bs_ad_calendar.dart';
```

**Requirements:**
- Dart SDK: `>=3.0.0 <4.0.0`
- Flutter: `>=3.10.0`

---

## Architecture

The package is organized into four layers inside `lib/src/`:

```
lib/
├── bs_ad_calendar.dart          ← Public barrel export
└── src/
    ├── converter/
    │   └── nepali_date_converter.dart   ← AD ↔ BS conversion engine
    ├── models/
    │   ├── calendar_mode.dart           ← CalendarMode enum
    │   └── nepali_date.dart             ← NepaliDate value object
    ├── styles/
    │   ├── nepali_calendar_style.dart   ← Day cell style
    │   ├── nepali_days_of_week_style.dart
    │   ├── nepali_header_style.dart
    │   └── nepali_range_style.dart      ← Range selection style
    ├── theme/
    │   └── nepali_calendar_theme.dart   ← NepaliCalendarThemeData
    └── widgets/
        ├── gregorian_calendar_widget.dart
        ├── nepali_calendar_widget.dart
        ├── nepali_date_picker.dart      ← showNepaliDatePicker()
        └── nepali_date_range_picker.dart ← showNepaliDateRangePicker()
```

The conversion engine uses a **verified lookup table** for BS 1970–2100 and a **91-year Bikram Sambat cycle algorithm** for the extended range BS 2101–2250.

---

## Calendar Modes

The package offers two calendar modes, controlled by which widget you use:

| Mode | Widget | Primary Structure | Optional Secondary |
|---|---|---|---|
| **Nepali (BS)** | `NepaliCalendarWidget` | Baisakh → Chaitra months | AD dates as sub-labels |
| **Gregorian (AD)** | `GregorianCalendarWidget` | January → December months | BS dates as sub-labels |

---

## Widgets

### NepaliCalendarWidget

Displays a Bikram Sambat monthly calendar. Supports single and range selection, event markers, dual date display, and full theming.

**Full parameter reference:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `initialDate` | `NepaliDate?` | today | Month shown on first render |
| `selectedDate` | `NepaliDate?` | `null` | Controlled selected date (single mode) |
| `firstDate` | `NepaliDate` | `NepaliDate(1970,1,1)` | Earliest selectable date |
| `lastDate` | `NepaliDate` | `NepaliDate(2250,12,30)` | Latest selectable date |
| `locale` | `NepaliLocale` | `.english` | Label language |
| `theme` | `NepaliCalendarThemeData?` | `null` | One-stop theme object |
| `calendarStyle` | `NepaliCalendarStyle?` | `null` | Day cell overrides |
| `headerStyle` | `NepaliHeaderStyle?` | `null` | Header overrides |
| `daysOfWeekStyle` | `NepaliDaysOfWeekStyle?` | `null` | Weekday row overrides |
| `selectionMode` | `NepaliSelectionMode` | `.single` | Single or range selection |
| `rangeStartDate` | `NepaliDate?` | `null` | Pre-selected range start |
| `rangeEndDate` | `NepaliDate?` | `null` | Pre-selected range end |
| `rangeStyle` | `NepaliCalendarRangeStyle` | red defaults | Range highlight style |
| `eventLoader` | `List<Object> Function(NepaliDate)?` | `null` | Provide events per day |
| `markerBuilder` | `Widget Function(...)?` | `null` | Custom event marker widget |
| `onDaySelected` | `void Function(NepaliDate, DateTime)?` | `null` | Single-mode tap callback |
| `onRangeSelected` | `void Function(NepaliDateRange)?` | `null` | Range-mode complete callback |
| `onPageChanged` | `void Function(int year, int month)?` | `null` | Month navigation callback |

**Basic usage:**

```dart
NepaliCalendarWidget(
  initialDate: NepaliDateConverter.today(),
  locale: NepaliLocale.english,
  theme: NepaliCalendarThemeData(
    primaryColor: Colors.indigo,
    showEnglishDate: true,
    datePriority: DatePriority.nepali,
    dayFontSize: 14,
  ),
  onDaySelected: (NepaliDate bsDate, DateTime adDate) {
    print('BS: $bsDate, AD: $adDate');
  },
)
```

---

### GregorianCalendarWidget

Displays a standard Gregorian monthly calendar with optional Nepali date sub-labels.

**Parameter reference:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `initialDate` | `DateTime` | required | Month shown on first render |
| `selectedDate` | `DateTime?` | `null` | Pre-selected date |
| `firstDate` | `DateTime` | `DateTime(1900)` | Earliest selectable date |
| `lastDate` | `DateTime` | `DateTime(2100)` | Latest selectable date |
| `theme` | `NepaliCalendarThemeData` | required | Calendar theme |
| `showNepaliDate` | `bool` | `false` | Show BS dates as sub-labels |
| `onDaySelected` | `void Function(DateTime, NepaliDate)?` | `null` | Day tap callback |

**Basic usage:**

```dart
GregorianCalendarWidget(
  initialDate: DateTime.now(),
  theme: NepaliCalendarThemeData(
    primaryColor: Colors.deepPurple,
    dayFontSize: 14,
    showNepaliDate: true,
    secondaryDateColor: Colors.grey,
    selectedSecondaryDateColor: Colors.white,
    todaySecondaryDateColor: Colors.white,
  ),
  onDaySelected: (DateTime adDate, NepaliDate bsDate) {
    print('AD: $adDate, BS: $bsDate');
  },
)
```

---

## Date Pickers

### Single Date Picker

Opens a modal dialog for picking a single date. Returns a `NepaliDatePickerResult?` containing both `.bsDate` (`NepaliDate`) and `.adDate` (`DateTime`).

```dart
final result = await showNepaliDatePicker(
  context: context,
  initialDate: NepaliDateConverter.today(),
  locale: NepaliLocale.english,
  theme: NepaliCalendarThemeData(
    primaryColor: Colors.indigo,
    showEnglishDate: true,
    dayFontSize: 14,
  ),
);

if (result != null) {
  print('BS : ${result.bsDate}');                        // 2081-04-15
  print('Readable : ${result.bsDate.toReadableStringEn()}'); // 15 Shrawan, 2081
  print('AD : ${result.adDate}');                        // 2024-07-30
}
```

---

### Date Range Picker

Opens a modal dialog for picking a date range. Returns a `NepaliDateRangePickerResult?` containing:
- `.bsRange` — a `NepaliDateRange` with `.start` and `.end`
- `.adStart` — `DateTime`
- `.adEnd` — `DateTime`

```dart
final result = await showNepaliDateRangePicker(
  context: context,
  locale: NepaliLocale.english,
  theme: NepaliCalendarThemeData(primaryColor: Colors.teal),
  rangeStyle: NepaliCalendarRangeStyle(
    rangeStartDecoration: BoxDecoration(
      color: Colors.teal,
      shape: BoxShape.circle,
    ),
    rangeEndDecoration: BoxDecoration(
      color: Colors.teal,
      shape: BoxShape.circle,
    ),
    inRangeDecoration: BoxDecoration(
      color: Color(0x2200897B), // 13% teal
    ),
    inRangeTextStyle: TextStyle(color: Colors.teal),
  ),
);

if (result != null) {
  print('BS start : ${result.bsRange.start}');  // 2081-04-10
  print('BS end   : ${result.bsRange.end}');    // 2081-04-20
  print('AD start : ${result.adStart}');
  print('AD end   : ${result.adEnd}');
}
```

---

## Range Selection (Inline)

Range selection is available directly inside `NepaliCalendarWidget` by setting `selectionMode: NepaliSelectionMode.range`.

**Interaction flow:**
1. **First tap** — sets the start date, highlights it with a circle cap.
2. **Second tap** — sets the end date (auto-swaps if end < start), highlights the bar between them, and fires `onRangeSelected`.
3. **Third tap** — resets and starts a new range.

```dart
NepaliCalendarWidget(
  selectionMode: NepaliSelectionMode.range,
  rangeStyle: NepaliCalendarRangeStyle(
    rangeStartDecoration: BoxDecoration(
      color: Colors.red,
      shape: BoxShape.circle,
    ),
    rangeEndDecoration: BoxDecoration(
      color: Colors.red,
      shape: BoxShape.circle,
    ),
    inRangeDecoration: BoxDecoration(
      color: Color(0x33E53935),
    ),
  ),
  onRangeSelected: (NepaliDateRange range) {
    print('Start: ${range.start}');
    print('End  : ${range.end}');
    print('Contains 2081-04-15: ${range.contains(NepaliDate(2081, 4, 15))}');
  },
)
```

---

## Event Markers

Supply events via `eventLoader` and customize the marker UI via `markerBuilder`:

```dart
NepaliCalendarWidget(
  eventLoader: (NepaliDate day) => myEvents[day] ?? [],
  markerBuilder: (context, day, events) {
    return Container(
      width: 6,
      height: 6,
      decoration: const BoxDecoration(
        color: Colors.orange,
        shape: BoxShape.circle,
      ),
    );
  },
  onDaySelected: (bs, ad) {},
)
```

---

## Date Conversion API

`NepaliDateConverter` is a static utility class for all date arithmetic and conversions.

| Method | Signature | Description |
|---|---|---|
| `adToBs` | `NepaliDate adToBs(DateTime ad)` | Convert Gregorian → Bikram Sambat |
| `bsToAd` | `DateTime bsToAd(NepaliDate bs)` | Convert Bikram Sambat → Gregorian |
| `today` | `NepaliDate today()` | Today's date in BS |
| `daysInMonth` | `int daysInMonth(int year, int month)` | Days in a given BS month |
| `toReadableEn` | `String toReadableEn(DateTime ad)` | AD date → BS readable string in English |
| `toFormatted` | `String toFormatted(DateTime ad)` | AD date → `YYYY-MM-DD` BS string |

**Examples:**

```dart
// AD → BS
final bs = NepaliDateConverter.adToBs(DateTime.now());
print(bs.toReadableStringEn());  // "30 Shrawan, 2081"
print(bs.toReadableStringNp());  // "३० साउन, २०८१"

// BS → AD
final ad = NepaliDateConverter.bsToAd(NepaliDate(2081, 4, 15));
print(ad);   // 2024-07-30

// Days in a month
print(NepaliDateConverter.daysInMonth(2081, 1));  // 31 (Baisakh)
print(NepaliDateConverter.daysInMonth(2081, 4));  // 32 (Shrawan)

// Today in BS
final today = NepaliDateConverter.today();
```

**Error handling:** Both `adToBs` and `bsToAd` throw `ArgumentError` for dates outside the supported range.

---

## NepaliDate Model

`NepaliDate` is an immutable value object representing a date in the Bikram Sambat calendar.

**Constructor:**
```dart
const NepaliDate(int year, int month, int day)
// e.g.
const NepaliDate(2081, 4, 15)
```

**Properties:**

| Property | Type | Example |
|---|---|---|
| `year` | `int` | `2081` |
| `month` | `int` | `4` |
| `day` | `int` | `15` |
| `monthNameEn` | `String` | `"Shrawan"` |
| `monthNameNp` | `String` | `"साउन"` |

**Methods:**

```dart
date.toFormattedString()        // "2081-04-15"
date.toReadableStringEn()       // "15 Shrawan, 2081"
date.toReadableStringNp()       // "१५ साउन, २०८१"

date.isSameDay(other)           // bool
date.isBefore(other)            // bool
date.isAfter(other)             // bool
date.isAtOrAfter(other)         // bool
date.isAtOrBefore(other)        // bool
date.copyWith(year: 2082)       // NepaliDate

NepaliDate.toNepaliNumerals(2081)   // "२०८१"
NepaliDate.toNepaliNumerals(15)     // "१५"
```

---

## NepaliDateRange Model

Represents a range of BS dates.

```dart
NepaliDateRange(
  start: NepaliDate(2081, 4, 10),
  end:   NepaliDate(2081, 4, 20),
)
```

**Properties & methods:**

| Member | Type | Description |
|---|---|---|
| `start` | `NepaliDate` | Start of range |
| `end` | `NepaliDate` | End of range |
| `isSingleDay` | `bool` | `true` if start == end |
| `contains(date)` | `bool` | Whether date falls within range (inclusive) |
| `toString()` | `String` | `"2081-04-10 – 2081-04-20"` |

---

## Theming

### NepaliCalendarThemeData (one-stop)

The easiest way to theme the calendar. Pass it as the `theme` argument.

```dart
NepaliCalendarWidget(
  theme: NepaliCalendarThemeData(
    primaryColor: Colors.deepPurple,
    dayFontSize: 14,
    showEnglishDate: true,
    datePriority: DatePriority.nepali,
    headerBackgroundColor: Colors.deepPurple.shade50,
    weekdayRowBackgroundColor: Colors.deepPurple.shade50,
    todayCellShape: BoxShape.circle,
    selectedCellShape: BoxShape.circle,
    secondaryDateColor: Colors.grey,
    selectedSecondaryDateColor: Colors.white,
    todaySecondaryDateColor: Colors.white,
  ),
  onDaySelected: (bs, ad) {},
)
```

**Key `NepaliCalendarThemeData` fields:**

| Field | Default | Description |
|---|---|---|
| `primaryColor` | `Colors.blue` | Accent color for today, selected, chevrons |
| `dayFontSize` | `14` | Day number font size |
| `showEnglishDate` | `false` | Show AD day as sub-label |
| `showNepaliDate` | `true` | Show BS day as sub-label (Gregorian widget) |
| `datePriority` | `DatePriority.nepali` | Which date number is large |
| `headerBackgroundColor` | transparent | Header row background |
| `weekdayRowBackgroundColor` | transparent | Weekday label row background |
| `todayCellShape` | `BoxShape.circle` | Shape of today's cell |
| `selectedCellShape` | `BoxShape.circle` | Shape of selected cell |
| `secondaryDateColor` | `Colors.black54` | Sub-date color on normal days |
| `selectedSecondaryDateColor` | `Colors.white` | Sub-date color when selected |
| `todaySecondaryDateColor` | `Colors.white` | Sub-date color on today |

---

### Granular Style Overrides

For fine-grained control, use individual style classes instead of (or alongside) `NepaliCalendarThemeData`:

```dart
NepaliCalendarWidget(
  calendarStyle: NepaliCalendarStyle(
    showEnglishDate: true,
    datePriority: DatePriority.english,
    cellSize: 42.0,
    todayDecoration: BoxDecoration(color: Colors.blue, shape: BoxShape.circle),
    selectedDecoration: BoxDecoration(color: Colors.blue.shade200, shape: BoxShape.circle),
    defaultTextStyle: TextStyle(fontSize: 14),
    englishDateTextStyle: TextStyle(fontSize: 9, color: Colors.grey),
  ),
  headerStyle: NepaliHeaderStyle(
    titleTextStyle: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
    leftChevronIcon: Icon(Icons.arrow_back_ios, color: Colors.blue),
    rightChevronIcon: Icon(Icons.arrow_forward_ios, color: Colors.blue),
  ),
  daysOfWeekStyle: NepaliDaysOfWeekStyle(
    weekdayTextStyle: TextStyle(fontSize: 13, color: Colors.black54),
    weekendTextStyle: TextStyle(fontSize: 13, color: Colors.red),
    rowHeight: 32,
  ),
  onDaySelected: (bs, ad) {},
)
```

**Style class summary:**

| Class | Controls |
|---|---|
| `NepaliCalendarStyle` | Day cell decorations, text styles, `showEnglishDate`, `datePriority`, cell size |
| `NepaliHeaderStyle` | Month/year title, chevron icons, background colour |
| `NepaliDaysOfWeekStyle` | Weekday label styles, row height, background |
| `NepaliCalendarRangeStyle` | Range start/end cap decorations, in-range bar colour and text styles |

---

### Range Style

```dart
NepaliCalendarRangeStyle(
  rangeStartDecoration: BoxDecoration(
    color: Color(0xFFE53935),
    shape: BoxShape.circle,
  ),
  rangeEndDecoration: BoxDecoration(
    color: Color(0xFFE53935),
    shape: BoxShape.circle,
  ),
  inRangeDecoration: BoxDecoration(
    color: Color(0x33E53935), // ~20% opacity red
  ),
  rangeStartTextStyle: TextStyle(color: Colors.white, fontWeight: FontWeight.bold),
  rangeEndTextStyle: TextStyle(color: Colors.white, fontWeight: FontWeight.bold),
  inRangeTextStyle: TextStyle(color: Color(0xFFE53935)),
  useRoundedRangeBar: true,
)
```

---

## Locale Options

| Value | Weekday headers | Month title |
|---|---|---|
| `NepaliLocale.english` | Sun, Mon … Sat | Baisakh 2081 |
| `NepaliLocale.nepali` | आइत, सोम … शनि | बैशाख २०८१ |
| `NepaliLocale.both` | Two-line: Nepali top, English below | Baisakh 2081 / बैशाख २०८१ |

```dart
NepaliCalendarWidget(
  locale: NepaliLocale.both,
  onDaySelected: (bs, ad) {},
)
```

---

## Date Priority

Controls which calendar system's number is rendered large when dual date display is active.

| `DatePriority` | Large (primary) | Small (secondary) |
|---|---|---|
| `DatePriority.nepali` *(default)* | BS day | AD day |
| `DatePriority.english` | AD day | BS day (or hidden) |

**Four display variants:**

**Variant 1 — BS only (default)**
```dart
NepaliCalendarWidget(onDaySelected: (bs, ad) {})
```

**Variant 2 — BS large, AD small**
```dart
NepaliCalendarWidget(
  theme: NepaliCalendarThemeData(
    showEnglishDate: true,
    datePriority: DatePriority.nepali,
  ),
  onDaySelected: (bs, ad) {},
)
```

**Variant 3 — AD large, BS small**
```dart
NepaliCalendarWidget(
  theme: NepaliCalendarThemeData(
    showEnglishDate: true,
    datePriority: DatePriority.english,
  ),
  onDaySelected: (bs, ad) {},
)
```

**Variant 4 — AD only (no BS sub-label)**
```dart
NepaliCalendarWidget(
  theme: NepaliCalendarThemeData(
    showEnglishDate: true,
    datePriority: DatePriority.english,
    showNepaliDate: false,
  ),
  onDaySelected: (bs, ad) {},
)
```

---

## Year / Month Picker

Tapping the header title opens an interactive picker with:
- A scrollable **4-column year grid** (respects `firstDate` and `lastDate`, auto-scrolls to the current year)
- A **12-button month grid**

No additional configuration is required — this is built into the header.

---

## Supported Date Range

| Calendar | From | To |
|---|---|---|
| BS | 1970/01/01 | 2250/12/30 |
| AD | 1913/04/13 | ~2193 |

**Conversion strategy:**
- BS 1970–2100: Verified lookup table (high accuracy)
- BS 2101–2250: 91-year Bikram Sambat cycle algorithm

Known reference points:
- AD 1913-04-13 = BS 1970-01-01
- AD 1943-04-14 = BS 2000-01-01
- AD 2024-04-13 = BS 2081-01-01 (Nepali New Year 2081)

---

## Testing

The package includes unit tests covering the conversion engine, helper methods, and the `NepaliDate` model.

Run tests with:
```bash
flutter test
```

**Test coverage areas:**

- `NepaliDateConverter – AD to BS`: Reference point conversions, known date conversions, out-of-range error handling
- `NepaliDateConverter – BS to AD`: Reference point conversions, known date conversions, out-of-range error handling
- **Round-trip conversion**: AD → BS → AD and BS → AD → BS for historical, current, and future dates (including the algorithmic-range year 2150)
- **Helpers**: `daysInMonth`, `toReadableEn`, `toFormatted`
- **NepaliDate model**: `isSameDay`, `isBefore`, `isAfter`, `toNepaliNumerals`, `toReadableStringEn`, `toReadableStringNp`, `copyWith`

---

## Changelog

### v1.0.1
- Documentation update with badges and demo section
- Added link to test app repository
- Added demo video documentation
- Updated package metadata for pub.dev discoverability

### v1.0.0 — Initial Release
- `GregorianCalendarWidget` and `NepaliCalendarWidget`
- `NepaliDateConverter` with lookup table (1970–2100) and cycle algorithm (2101–2250)
- Dual date display with `DatePriority`
- `showNepaliDatePicker()` and `showNepaliDateRangePicker()`
- Range selection mode with cap decorations and in-range bar
- `NepaliCalendarThemeData` one-stop theme
- Granular overrides: `NepaliCalendarStyle`, `NepaliHeaderStyle`, `NepaliDaysOfWeekStyle`, `NepaliCalendarRangeStyle`
- Tri-locale: English, Nepali, Both
- Event markers with `eventLoader` / `markerBuilder`
- Interactive year/month picker on header tap
- Zero external dependencies

---

## Contributing

1. Fork the repository at [github.com/bibashpoudel7/bs_ad_calendar](https://github.com/bibashpoudel7/bs_ad_calendar)
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and add tests
4. Run `flutter test` to verify all tests pass
5. Submit a pull request

Report issues at the [issue tracker](https://github.com/bibashpoudel7/bs_ad_calendar/issues).

---

## License

MIT © [Bibash Poudel](mailto:pdlbibash77@gmail.com)

See the full [LICENSE](https://github.com/bibashpoudel7/bs_ad_calendar/blob/main/LICENSE) file for details.
