# Electronics Calculator

A native Kotlin Android scientific calculator powered by [`MathParser.org-mXparser`](https://mathparser.org/) (`5.2.1`) and built with Android XML Views and Material 3 dark styling.

**Portfolio Page:** [shivamkumarmehta64-sketch.github.io/all-websites-3d/#electronics-calculator](https://shivamkumarmehta64-sketch.github.io/all-websites-3d/#electronics-calculator)

---

## Features

- **Arithmetic & Grouping:** Addition (`+`), subtraction (`-`), multiplication (`×`), division (`÷`), decimal point (`.`), parentheses `(`, `)`, clear all (`AC`), single-character backspace (`⌫`), and expression evaluation (`=`).
- **Trigonometry (Degrees Mode):** `sin`, `cos`, and `tan` configured via `mXparser.setDegreesMode()` so angle inputs evaluate in degrees.
- **Logarithms, Powers & Combinatorics:** Base-10 logarithm (`log` → `log10(`), natural logarithm (`ln` → `ln(`), exponentiation (`x^y` → `^`), reciprocal (`1/x` → `^(-1)`), and factorial (`x!` → `!`).
- **Mathematical Constants:** Direct insertion of `π` (`pi`) and Euler's number `e`.
- **Context-Aware Percentage (`%`):**
  - Preceded by `+` or `-`: evaluates the left-hand base expression and computes `base * percent / 100`.
  - Standalone or preceded by `×` or `÷`: converts the trailing number to `percent / 100`.
- **Error Handling:** Safely catches `NaN` / malformed expressions from `Expression.calculate()` and displays `Error` (`R.string.error`) in the result readout.

---

## Architecture & Tech Stack

| Layer | Details |
|---|---|
| **Language & Toolchain** | Kotlin (built-in Kotlin via Android Gradle Plugin `9.0.0`), Java `11` source/target compatibility, Gradle `9.1.0` Wrapper (`gradle/libs.versions.toml`) |
| **Android SDK** | `minSdk 24` (Android 7.0 Nougat+), `compileSdk 36`, `targetSdk 36` |
| **UI Framework** | Classic Android XML Views (`AppCompatActivity` + vertical `LinearLayout` + 5-column `GridLayout`) with `Theme.Material3.DayNight.NoActionBar` and custom rounded XML shape drawables (`#000000` canvas, `#222222` scientific keys, `#f44336` clear button, `#ff9800` full-width equals pill, `#4CAF50` result display) |
| **Expression Engine** | `org.mariuszgromada.math:MathParser.org-mXparser:5.2.1` (`MainActivity.kt` in `com.example.electronixcalculator` translates UI labels such as `×`, `÷`, `log`, `x^y`, and `π` into mXparser tokens before calling `Expression.calculate()`) |
| **AndroidX & UI Libraries** | `androidx.core:core-ktx:1.17.0`, `androidx.appcompat:appcompat:1.7.1`, `com.google.android.material:material:1.13.0`, `androidx.activity:activity:1.12.3`, `androidx.constraintlayout:constraintlayout:2.2.1` |

### Keypad Layout (`5 × 7 GridLayout`)

| Row | Keys |
|---|---|
| **1** | `sin` · `cos` · `tan` · `x!` · `AC` |
| **2** | `log` · `ln` · `(` · `)` · `⌫` |
| **3** | `x^y` · `1/x` · `π` · `e` · `÷` |
| **4** | `7` · `8` · `9` · `%` · `×` |
| **5** | `4` · `5` · `6` · `+` · `-` |
| **6** | `1` · `2` · `3` · `0` · `.` |
| **7** | `=` (spans 5 columns) |

---

## Repository Structure

```text
Electronics_Calculator/
├── app/
│   ├── build.gradle.kts                                   # App module config (minSdk 24, compile/targetSdk 36, mXparser)
│   └── src/main/
│       ├── AndroidManifest.xml                            # Registers .MainActivity launcher entry point
│       ├── java/com/example/electronixcalculator/
│       │   └── MainActivity.kt                            # Keypad bindings, token mapping, % logic, mXparser evaluation
│       └── res/
│           ├── drawable/                                  # Custom rounded button background shapes
│           ├── layout/activity_main.xml                   # Expression/result TextViews + 5-column GridLayout keypad
│           └── values/                                    # Material3 DayNight theme, button styles, strings, colors
├── gradle/
│   ├── libs.versions.toml                                 # Dependency & AGP 9.0.0 version catalog
│   └── wrapper/gradle-wrapper.properties                  # Gradle 9.1.0 distribution wrapper
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew / gradlew.bat
└── LICENSE
```

---

## Build & Run

### Prerequisites
- **Android Studio** (recommended) or **JDK 11+** with **Android SDK Platform 36** installed.
- An Android device or emulator running **Android 7.0 (API 24)** or higher.

### 1. Clone the repository
```bash
git clone https://github.com/shivamkumarmehta64-sketch/Electronics_Calculator.git
cd Electronics_Calculator
```

### 2. Build the Debug APK
- **macOS / Linux:**
  ```bash
  ./gradlew assembleDebug
  ```
- **Windows:**
  ```bat
  gradlew.bat assembleDebug
  ```
The generated APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

### 3. Run Unit Tests
```bash
./gradlew testDebugUnitTest
```

### 4. Install & Launch
- **Android Studio:** Open the project directory and click **Run** on an emulator or physical device.
- **ADB:**
  ```bash
  adb install app/build/outputs/apk/debug/app-debug.apk
  ```

---

## Portfolio & License

- **Portfolio:** [3D Portfolio — Electronics Calculator](https://shivamkumarmehta64-sketch.github.io/all-websites-3d/#electronics-calculator)
- **License:** [MIT](LICENSE)