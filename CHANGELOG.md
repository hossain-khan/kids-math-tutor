# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Google Play Store & README Marketing Assets (`v1.29.0`)**: Added reproducible Play Store asset generator (`scripts/play-store/`) and generated framed phone screenshots (`1080×1920`), 10-inch tablet screenshots (`1920×1200`), 4 Feature Graphic variants (`1024×500`), and dark/light GitHub README hero banners (`1800×600`)

### Fixed
- **CI Post-Merge Check Runner**: Switched `Post Merge Check` workflow runner from `ubuntu-slim` to standard `ubuntu-latest`, eliminating runner setup failure caused by `setup-android` attempting to install the deprecated `tools` package

## [1.29.0] - 2026-11-10

### Changed
- **Circuit 0.39.0 Migration**: Removed legacy `@Parcelize` annotations and `kotlinx.parcelize.Parcelize` imports from all Circuit `Screen` and `PopResult` declarations following Circuit's removal of the `Parcelable` supertype in 0.38+ for Compose Multiplatform (KMP) support, relying fully on `@CircuitSerializable` and `SerializableCircuitSaver`
- **Metro Built-in Circuit Codegen Migration**: Migrated from Circuit's external KSP codegen processor to Metro's built-in `enableCircuitCodegen.set(true)`, generating `Presenter.Factory` and `Ui.Factory` implementations directly in FIR/IR and removing the `circuit-codegen` KSP processor dependency
- **Material 3 Adaptive API Migration**: Migrated `currentWindowAdaptiveInfo()` to `currentWindowAdaptiveInfoV2()` in `AdaptiveNavigationWrapper` to support L and XL window size classes
- **Compose UI Test Migration**: Updated instrumented UI tests (`AnswerFieldTest`, `NumberPadTest`) to use `androidx.compose.ui.test.junit4.v2.createComposeRule`
- **Dependency Upgrades**:
  - Upgraded Android Gradle Plugin (AGP) to `9.5.1`
  - Upgraded Gradle Wrapper to `9.6.0`
  - Upgraded Kotlin to `2.4.21`
  - Upgraded KSP to `2.3.13`
  - Upgraded Circuit to `0.39.0`
  - Upgraded Metro to `1.5.2`
  - Upgraded Compose BoM to `2026.09.00`
  - Upgraded Firebase BoM to `35.1.0`
  - Upgraded Kotlinter to `5.7.0`
  - Upgraded AndroidX WorkManager to `2.12.0`
  - Upgraded AndroidX DataStore Preferences to `1.3.0`
  - Upgraded AndroidX Room to `2.8.5`
  - Upgraded AndroidX Core KTX to `1.19.1`
  - Upgraded AndroidX Compose Google Fonts to `1.12.1`
  - Upgraded AndroidX Media3 to `1.11.1`
  - Upgraded Kotlinx Serialization to `1.12.0`
  - Upgraded Robolectric to `4.17`
  - Upgraded Compose Highlight to `0.41.1`

### Fixed
- **Circuit BackStack Saver Crash**: Fixed `IllegalStateException: No CircuitSaver provided` crash on app launch by wrapping `rememberSaveableBackStack` inside `CircuitCompositionLocals(circuit)`
- **Compiler Warnings**: Resolved unused expression warning in `MathPracticeUi` hint dialog `dismissButton` lambda
- **Metro Compiler Warnings**: Suppressed `CONTRIBUTES_TO_COULD_BE_BINDING_CONTAINER` diagnostic on `DatabaseModule` and removed redundant `@JvmSuppressWildcards` annotations from `CircuitProviders`

## [1.28.0] - 2026-08-08

### Fixed
- **Practice & Game State Retention on Screen Rotation**: Fixed an issue where device orientation change during math practice or mini-games (Math Race, Memory Match, Number Sequence) would reset presenter state and restart the session from the beginning
  - Updated presenters to use Circuit's `rememberRetained` for state management across configuration changes
  - Added checks to prevent unnecessary problem regeneration when retained state is present

### Changed
- **Circuit 0.36.0 & Metro 1.4.1 Adoption**: Adopted Circuit 0.36's `@CircuitSerializable` annotation and `SerializableCircuitSaver` with Metro DI multibindings (`@Multibinds`)
- **Dependency Upgrades**:
  - Upgraded Android Gradle Plugin (AGP) to `9.3.1`
  - Upgraded Kotlin to `2.4.10`
  - Upgraded Compose BoM to `2026.06.01`
  - Upgraded Firebase BoM to `34.17.0`
  - Upgraded LeakCanary to `3.0-alpha-9`
  - Upgraded Media3 to `1.11.0`
  - Upgraded `android-compose-highlight` to `0.32.0` (migrated theme call to `rememberTomorrowLightTheme()`)

## [1.27.0] - 2026-07-25

### Changed
- **Target SDK Upgrade**: Updated `targetSdk` to `37` (Android 17) in `app/build.gradle.kts`

## [1.26.0] - 2026-06-15

### Changed
- **AGP 9 Built-in Kotlin Migration**: Removed `org.jetbrains.kotlin.android` plugin now that AGP 9.0 provides built-in Kotlin support, and updated related build tooling
  - Upgraded Android Gradle Plugin (AGP) to `9.2.1`
  - Upgraded Gradle wrapper to `9.4.1`
  - Removed `alias(libs.plugins.kotlin.android)` from `app/build.gradle.kts` and root `build.gradle.kts`
  - Removed `kotlin-android` plugin entry from `gradle/libs.versions.toml`

## [1.25.0] - 2026-05-28

### Added
- **Compose Highlight for JSON Import Flow**: Added compose preview highlighting for JSON import functionality
  - Enhances debugging and development experience when working with JSON import features
- **IntelliJ IDEA Project Icon**: Added proper project icon for IntelliJ IDEA recognition
  - Improves IDE project identification and visual consistency

### Fixed
- **Compiler Warnings**: Resolved four Kotlin compiler warnings in the codebase
  - `FirebaseAnalyticsService`: Added `@param:` target to `@ApplicationContext` annotation to suppress future annotation target ambiguity warning (KT-73255)
  - `SessionSeeder`: Moved `@Inject` annotation from constructor to class level as recommended when there is only one inject-annotated constructor
  - `AppGraph`/`ComposeAppComponentFactory`: Replaced deprecated `Provider<T>` type with the idiomatic `() -> T` function syntax form as recommended by Metro
  - `SettingsUi`: Replaced deprecated `setToolbarColor()` with `CustomTabColorSchemeParams` and `setColorSchemeParams()` for Custom Tabs toolbar theming
- **Test Comments**: Updated misleading comment in `Phase3EdgeCasesTest` that claimed to "verify all 15 requirements are unique types" when the assertion only checks the count
- **Test Stubs**: Replaced `TODO("Not needed for tests")` placeholders in `FakeCustomChallengeService` with `UnsupportedOperationException` to give a clear, actionable error if accidentally called

### Changed
- **GitHub Workflows**: Re-enabled `android-lint.yml` and `android.yml` workflows for public repository
  - `android-lint.yml` (Post Merge Check) — runs post-merge linting and builds on the main branch using ubuntu-slim for cost efficiency
  - `android.yml` (Android CI) — runs tests, builds, and linting on push/pull-request and can be manually triggered
- **GitHub Workflows JDK Version**: Updated `test-keystore-apk-signing.yml` workflow to use JDK 21 (from 17) for Metro gradle plugin compatibility
  - Metro 0.11.0+ requires JDK 21 runtime minimum
  - All GitHub workflows now consistently use JDK 21 or newer
- **Renovate Configuration**: Updated renovate.json to use cron syntax for dependency checks
  - Changed schedule to use cron expression `0 3 1 * *` (runs at 3am on the first day of each month)
  - Follows Renovate's recommendation to use cron syntax in schedules instead of readable format
- **Library Version Updates**: Bumped several dependencies to their latest compatible stable releases
  - Compose BOM: `2025.12.01` → `2026.04.01`
  - Firebase BOM: `34.7.0` → `34.12.0`
  - `androidx.activity:activity-compose`: `1.12.2` → `1.13.0`
  - `androidx.core:core-ktx`: `1.17.0` → `1.18.0`
  - Circuit: `0.31.0` → `0.33.1` (compatible - `SaveableBackStack` now extends the new `NavStack`)
  - Metro: `0.9.4` → `0.11.0` (latest stable that still supports the project's JDK 17 toolchain; `0.12+` requires JDK 21)
  - Robolectric: `4.16` → `4.16.1`
- **Metro Gradle DSL**: Removed `shrinkUnusedBindings` and `chunkFieldInits` options from the `metro { ... }` block in `app/build.gradle.kts` — both are enabled by default in Metro 0.11+ and the explicit setters were removed/marked as delicate APIs

## [1.24.1] - 2026-01-12

### Fixed
- **Dark Mode System Bar Background**: Fixed white background appearing in system status bar and bottom navigation area on Practice Results screen in dark mode
  - Removed `systemBarsPadding()` modifier from ResultsUi Scaffold to properly respect edge-to-edge layout
  - Results screen now matches behavior of other screens like MathPracticeUi
  - System bars now correctly adapt to dark/light theme
- **Visual Hint Dialog Transition**: Fixed issue where text hint dialog wasn't dismissed when showing visual hint
  - Text hint now properly closes when "Show Visually" button is pressed
  - Only the visual hint dialog is displayed, improving user experience
- **Firebase Auth Crash**: Removed unused `firebase-auth` dependency that was causing app crashes
  - Removed `com.google.firebase:firebase-auth` from app dependencies
  - App does not use authentication functionality, so this dependency was unnecessary
  - Fixes `NullPointerException` in `SignInHubActivity.onCreate` that occurred on app launch
- **Debug Mode Version Display**: Added (debug) suffix to version string for debug builds
  - Debug builds now show version as 'v1.24.1 (debug)' in Settings screen
  - Release builds continue to show 'v1.24.1' without suffix
  - Helps distinguish debug builds during testing

## [1.24.0] - 2026-01-04

### Added
- **Developer Portal - Results Screen Navigation**: Added quick navigation to Practice Results screen from Developer Portal
  - New "📊 Practice Results" button in Quick Navigation section
  - Displays mock data with 5 math problems (addition/subtraction mix)
  - Shows 80% accuracy (4 correct, 1 incorrect) for testing Results UI
  - Allows testing Results screen without completing a practice session
- **Day-of-Week Watermark for Daily Accuracy Cards**: Enhanced Daily Accuracy screen with playful day-of-week watermarks
  - Added adaptive day names: abbreviated on phones (MON, TUE, WED), full on tablets (MONDAY, TUESDAY, WEDNESDAY)
  - Uses playful Barrio font with 15% opacity for subtle background effect
  - Matches visual treatment from Recent Sessions list in Stats screen
  - Responsive layout adjusts at 600dp breakpoint for optimal readability
- **Home Screen Interactive Enhancements**: Added preview functions and made Latest Badges card fully clickable
  - Latest Badges card now navigates to Badges screen when tapped anywhere (not just "View All" button)
  - Added 4 QuickStatsCard preview functions for comprehensive testing
  - Added 4 LatestBadgesSection preview functions covering different badge scenarios

### Changed
- **Adaptive Difficulty Default**: Changed default from enabled to disabled for new app installations
  - UserProfile model now defaults `adaptiveDifficultyEnabled` to `false`
  - All onboarding flows create profiles with adaptive difficulty disabled
  - Users can still enable adaptive difficulty in Parent Settings
  - Existing users unaffected (setting preserved in DataStore)

### Fixed
- **Home Screen Quick Stats Layout**: Fixed stats card layout on phone devices
  - Changed from 1-column stacked layout to 2-column side-by-side layout
  - "Problems Solved" and "Accuracy" now display horizontally on phones
  - Increased height from 90dp to 120dp to prevent content cutoff
  - Expanded screens (>840dp) continue to show 3 columns with Sessions count

## [1.23.0] - 2026-01-03

### Added
- **Preview Variants for All Remaining Screens**: Added comprehensive device-specific preview functions across 13 UI screens
  - **Main App + Practice Screens (4 screens)**: HomeUi, OperationSelectorUi, MathPracticeUi, ResultsUi
  - **Statistics & Achievements (3 screens)**: StatsUi, AccuracyDetailsUi, BadgesUi
  - **Settings Screens (3 screens)**: SettingsUi, AudioHapticSettingsUi, ParentSettingsUi
  - **Game & Custom Screens (3 screens)**: GameSelectionUi, ImportChallengeUi, ParentChallengesUi
  - Each screen now includes 5 preview variants:
    - Phone Landscape (891×411dp)
    - Tablet Portrait (800×1280dp)
    - Tablet Landscape (1280×800dp)
    - Foldable Portrait (673×841dp) for Pixel Fold
    - Foldable Landscape (841×673dp) for Pixel Fold
  - Total: 65 new preview functions added for quick visual verification across different form factors
- **Comprehensive Preview Variants for Game Screens**: Added device-specific preview functions for all game UI screens
  - **MathRaceUi**: 15 preview functions covering Start, Playing, and Results states
    - Phone Landscape (891×411dp), Tablet Portrait (800×1280dp), Tablet Landscape (1280×800dp)
    - Foldable Portrait (673×841dp) and Foldable Landscape (841×673dp) for Pixel Fold
  - **NumberSequenceUi**: 15 preview functions covering all game states
    - Same device coverage as MathRaceUi for consistent preview testing
  - **MemoryMatchUi**: 15 preview functions covering Start, Playing, and Results states
    - Includes helper function `createSampleCards()` for generating realistic card state
- **Developer Portal Preview Variants**: Added 5 device-specific previews for DeveloperPortalUi
  - Covers Phone Landscape, Tablet Portrait/Landscape, Foldable Portrait/Landscape
- **Color Palette Viewer Preview Variants**: Added 6 preview functions for ColorPaletteViewerUi
  - Includes Dark Theme preview in addition to device variants
  - Helper function `createSampleColorGroups()` for generating sample color data
- **Onboarding Screens Adaptive Layout - Phase 10**: Optimized onboarding flow for tablets with responsive images, layouts, and typography
  - **OnboardingScreen**: Responsive carousel with adaptive image sizing and typography
    - Content centered with max-width (900dp) for tablets using Box + widthIn
    - Adaptive image scaling: 1x (phones), 1.3x (tablets), 1.5x (large tablets)
    - Page indicator spacing: 6dp (phones), 8dp (tablets), 10dp (large tablets)
    - Typography scales from headlineLarge to displaySmall on expanded screens
    - Description text scales from bodyLarge to titleLarge on tablets
    - Vertical spacing adapts: 32dp → 40dp → 48dp based on screen width
  - **GradeSelectionScreen**: Adaptive grid layout for grade buttons
    - Replaced vertical column with LazyVerticalGrid using GridCells.Adaptive(200dp)
    - Compact (<600dp): 1 column (single grade per row)
    - Medium (600-840dp): 2 grade cards per row
    - Expanded (>840dp): 3-4 grade cards per row
    - Content centered with max-width (800dp) for better tablet readability
    - Title typography scales from headlineMedium to headlineLarge on tablets
    - Minimum touch target size of 150dp height maintained for accessibility
  - **NameEntryScreen**: Centered form layout optimized for tablets
    - Content centered with max-width (700dp) using Box + widthIn
    - Title typography scales from headlineLarge to displaySmall on tablets
    - Subtitle text scales from bodyLarge to titleLarge on tablets
    - Text field properly sized with responsive layout
    - Hero image display optimized for tablets
    - Improved button positioning and spacing
  - All screens use BoxWithConstraints for responsive layout calculations
  - Breakpoints: 600dp (medium), 840dp (expanded) consistent with Material 3 guidelines
  - Maintains Material 3 design principles with proper touch targets (56dp buttons) and accessibility
- **Challenge Screens Adaptive Layout**: Added responsive layouts to custom challenge screens for tablet optimization
  - **ImportChallengeScreen**: Content centered with max-width (800dp) for tablets
    - Uses Box with widthIn(max = 800.dp) and Alignment.TopCenter for content centering
    - JSON input area optimized for tablets with better readability on wider screens
    - Form sections centered horizontally for optimal viewing on all screen sizes
    - Added responsive preview functions: Compact (411×891dp), Medium (700×500dp), Expanded (1100×600dp)
  - **ParentChallengesScreen**: Content centered with max-width (900dp) for tablets
    - Challenge list centered on wider screens for better organization
    - Challenge cards display optimally across all screen sizes
    - Maintains single-column list layout with improved spacing on tablets
    - Added responsive preview functions for all screen sizes
  - All layouts maintain Material 3 design principles with proper touch targets and accessibility
  - Follows established adaptive layout patterns from other screens (GameSelectionUi, OperationSelectorUi)
- **Debug Screens Adaptive Layout**: Added responsive layouts to debug/admin screens for better tablet testing experience
  - **DeveloperPortalScreen**: Content centered with max-width (900dp) for tablets
    - Uses Box with widthIn(max = 900.dp) and Alignment.TopCenter for content centering
    - All debug controls and sections remain fully functional with improved readability on larger screens
    - Better organization of development tools and test data management on tablets
  - **ColorPaletteViewerScreen**: Adaptive grid layout for color swatches
    - Content centered with max-width (1000dp) for tablets
    - Converted ColorGroupCard to use LazyVerticalGrid with GridCells.Adaptive(minSize = 150dp)
    - Adaptive grid spacing (8dp → 12dp → 16dp) based on screen width breakpoints
    - Compact (<600dp): 2-3 colors per row
    - Medium (600-840dp): 3-4 colors per row
    - Expanded (>840dp): Full grid showing multiple colors with details
    - Redesigned ColorSwatchItem as compact card layout optimized for grid display
    - Larger color swatches (80dp height) with clear hex/RGB values in monospace font
    - Maintains Material 3 design with theme colors and proper spacing
  - Debug screens now follow same adaptive patterns as user-facing screens (GameSelectionUi, BadgeGrid)
  - All layouts maintain Material 3 design principles with proper touch targets and accessibility
- **OperationSelector & AccuracyDetails Adaptive Layout - Phase 10**: Enhanced tablet optimization for operation selection and stats screens
  - **OperationSelectorScreen**: Responsive grid layout with adaptive operation cards
    - Added MAX_CONTENT_WIDTH (700dp) with BoxWithConstraints for tablet readability
    - Replaced linear layout with LazyVerticalGrid using GridCells.Adaptive(280.dp)
    - Compact (<600dp): Single column or 1-2 cards per row
    - Medium (600-840dp): 2 operation cards per row side-by-side
    - Expanded (>840dp): 2+ operation cards per row with optimal spacing
    - Content centered horizontally on wider screens for better usability
    - Stats button maintains proper positioning at bottom
    - Added responsive preview functions: Compact (411×891dp), Medium (700×500dp), Expanded (1100×600dp)
  - **AccuracyDetailsScreen**: Centered content layout for tablets
    - Added MAX_CONTENT_WIDTH (700dp) with Box-based centering
    - Daily accuracy cards display with optimal width on tablets
    - Improved spacing and visual hierarchy on larger screens
    - Added responsive preview functions for all screen sizes
  - All layouts maintain Material 3 design principles with proper touch targets (48dp minimum) and accessibility
  - Operation cards scale appropriately with consistent aspect ratio across screen sizes
- **ResultsScreen Adaptive Dual-Pane Layout - Phase 11**: Enhanced tablet support with responsive problem review grid
  - **Responsive Problem Review Grid**: Adaptive column layout based on screen size
    - Compact (<600dp): Single-column problem review (full width cards)
    - Medium (600-840dp): 2-column grid for problem cards with adaptive sizing
    - Expanded (>840dp): 2-3 column grid with more horizontal space utilization
  - **Responsive Summary Card**: Adaptive width for better tablet display
    - Compact: Max 700dp width, centered
    - Expanded: Max 800dp width for more spacious layout
  - **Enhanced Grid Layout**: Uses `LazyVerticalGrid` with `GridCells.Adaptive(minSize = 300.dp)` for optimal card distribution
  - **Improved Visual Hierarchy**: Better spacing and content centering on larger screens (max 900dp grid width)
  - **Responsive Previews**: Added preview functions for Compact (411x891dp), Medium (700x500dp), and Expanded (1100x600dp) screens
  - All layouts maintain Material 3 design principles with proper color-coded problem indicators (green for correct, red for incorrect)
- **Game Screens Tablet Optimization - Phase 8**: Complete tablet optimization for game selection and game screens
  - **GameSelectionScreen Responsive Grid (Phase 8a)**:
    - Replaced LazyColumn with LazyVerticalGrid using GridCells.Adaptive(280.dp)
    - Compact (<600dp): Single column layout
    - Medium (600-840dp): 2 game cards per row
    - Expanded (>840dp): 3+ game cards per row
    - Increased MAX_CONTENT_WIDTH to 800dp for better tablet readability
    - Added responsive preview functions (Compact 411dp, Medium 700dp, Expanded 1100dp)
  - **Game Screens Content Centering (Phase 8b)**:
    - MathRaceStartScreen: Added BoxWithConstraints with MAX_CONTENT_WIDTH (700dp) centering
    - MathRaceGameScreen: Added BoxWithConstraints with MAX_CONTENT_WIDTH (700dp) centering
    - MathRaceResultsScreen: Added BoxWithConstraints with MAX_CONTENT_WIDTH (700dp) centering
    - NumberSequenceStartScreen: Added BoxWithConstraints with MAX_CONTENT_WIDTH (700dp) centering
    - NumberSequenceGameScreen: Added BoxWithConstraints with MAX_CONTENT_WIDTH (700dp) centering
    - MemoryMatchStartScreen: Added BoxWithConstraints with MAX_CONTENT_WIDTH (700dp) centering
    - MemoryMatchGameScreen: Added BoxWithConstraints with MAX_CONTENT_WIDTH (700dp) centering
    - MemoryMatchResultsScreen: Added BoxWithConstraints with MAX_CONTENT_WIDTH (700dp) centering
  - **Responsive Previews**: Added compact, medium, and expanded tablet previews to game screens
  - All layouts maintain Material 3 design principles with proper touch targets and accessibility
  - Content is centered on wider screens (tablets and landscape) for better readability and playability
- **Settings Screens Adaptive Layout - Phase 9**: Tablet-optimized layouts for all settings screens
  - **SettingsScreen (Phase 9a)**: Enhanced responsive layout with improved content width constraints
    - Compact (<600dp): Max width 600dp
    - Medium (600-840dp): Max width 700dp
    - Expanded (>840dp): Max width 800dp
    - Adaptive spacing increases from 24dp to 28dp on expanded screens
    - Content centered on tablets and larger screens for better readability
    - Added responsive preview functions for compact (411×891dp), medium (700×500dp), and expanded (1100×600dp) screen sizes
  - **AudioHapticSettingsScreen (Phase 9b)**: Applied adaptive layout with responsive breakpoints
    - Same responsive width constraints as SettingsScreen
    - Content centered on tablets for optimal viewing experience
    - Improved visual hierarchy with adaptive spacing (24-28dp based on screen width)
    - Added responsive preview functions for all screen sizes
  - **ParentSettingsScreen (Phase 9c)**: Tablet-friendly adaptive layout
    - Responsive width constraints matching other settings screens
    - Adaptive spacing (16-20dp) for better organization on larger screens
    - Improved form layouts and button spacing for tablets
    - Added responsive preview functions for all screen sizes
  - All settings screens now use BoxWithConstraints for responsive layout calculations
  - Maintains Material 3 design principles with proper spacing and touch targets (48dp minimum)
  - Uses existing Material 3 adaptive libraries already in the project
- **BadgesScreen Adaptive Layout - Phase 7**: Complete tablet-optimized badge grid with responsive columns
  - **Responsive Badge Grid**: Adaptive column layout based on screen width using `LazyVerticalGrid`
    - Compact (<600dp): 3 badges per row
    - Medium (600-840dp): 4 badges per row
    - Expanded (>840dp): 6 badges per row
  - **Adaptive Badge Sizing**: Badge icons scale appropriately for larger screens
    - Compact: 56dp badge icons
    - Medium: 64dp badge icons
    - Expanded: 72dp badge icons
  - **Adaptive Spacing**: Grid spacing increases for better visual hierarchy on larger screens (12dp → 16dp → 20dp)
  - **Enhanced Badge Cards**: Square aspect ratio for consistent badge display, scaled status icons (checkmark/lock)
  - **Comprehensive Previews**: Added adaptive preview functions for Compact (411dp), Medium (700dp), and Expanded (1100dp) screen sizes
  - All layouts maintain Material 3 design principles with proper touch targets (48dp minimum) and accessibility
- **StatsScreen Responsive Layout - Phase 6**: Implemented adaptive layouts for statistics display
  - **Responsive Overall Progress Cards**: Adaptive column layout based on screen size
    - Compact/Medium (<1100dp): 2 columns (Total Problems, Accuracy)
    - Expanded (≥1100dp): 3 columns (Total Problems, Sessions, Accuracy)
  - **Responsive Operation Stats Grid**: Using `LazyVerticalGrid` with `GridCells.Adaptive(280.dp)`
    - Automatically adjusts columns based on available width
    - Compact: 1 column vertical layout
    - Medium: 2-column grid
    - Expanded: 3-column grid for multiple operations
  - **Adaptive Preview Functions**: Added comprehensive device previews
    - Compact preview (411dp x 891dp) - Phone portrait
    - Medium preview (700dp x 500dp) - Small tablet
    - Expanded preview (1100dp x 600dp) - Large tablet
  - **Enhanced Width Breakpoints**: Added `EXPANDED_WIDTH_BREAKPOINT` constant (1100dp) for large tablet support
  - All layouts maintain Material 3 design principles with proper spacing and visual hierarchy
### Changed
- **Centralized Adaptive Layout Constants**: Refactored all scattered breakpoint constants into a single location
  - Created `AdaptiveLayoutConstants.kt` in `ui/utils/` with comprehensive documentation
  - Screen width breakpoints: `MEDIUM_WIDTH_BREAKPOINT` (600dp), `EXPANDED_WIDTH_BREAKPOINT` (840dp), `EXTENDED_WIDTH_BREAKPOINT` (1100dp)
  - Integer breakpoints for `WindowSizeClass.isWidthAtLeastBreakpoint()`: `MEDIUM_WIDTH_BREAKPOINT_INT`, `EXPANDED_WIDTH_BREAKPOINT_INT`
  - Maximum content widths organized by size: `MAX_CONTENT_WIDTH_NARROW` (500dp), `MAX_CONTENT_WIDTH_SMALL` (700dp), `MAX_CONTENT_WIDTH_STANDARD` (800dp), `MAX_CONTENT_WIDTH_MEDIUM` (840dp), `MAX_CONTENT_WIDTH_LARGE` (900dp), `MAX_CONTENT_WIDTH_EXTRA_LARGE` (1000dp)
  - Settings-specific widths: `SETTINGS_MAX_WIDTH_COMPACT`, `SETTINGS_MAX_WIDTH_MEDIUM`, `SETTINGS_MAX_WIDTH_EXPANDED`
  - Results screen widths: `RESULTS_SUMMARY_WIDTH_COMPACT`, `RESULTS_SUMMARY_WIDTH_EXPANDED`, `RESULTS_GRID_MAX_WIDTH`
  - Updated all 28 UI files to use centralized constants instead of local definitions
  - Improves maintainability and consistency across all adaptive layouts
- **Updated ADAPTIVE_LAYOUT_STATUS.md**: Reflects completed adaptive layout implementation for all 21 screens with documentation of centralized constants
- **MathPracticeScreen Adaptive Layout - Phase 5**: Enhanced tablet support with larger touch targets and improved dual-pane layouts
  - **Tablet-Sized NumberPad**: Adaptive button sizing based on screen width
    - Compact screens (<840dp): 64dp buttons with 12dp spacing
    - Expanded screens (≥840dp): 80dp buttons with 16dp spacing and larger typography (displaySmall)
  - **Tablet-Sized AnswerField**: Adaptive text sizing for better readability
    - Compact screens: displayLarge typography
    - Expanded screens (≥840dp): displayMedium typography
  - **Enhanced Landscape Layout**: Improved space distribution for tablets
    - Better proportions with expanded screens getting 1.2x weight for problem area
    - Increased horizontal spacing (32dp → 48dp on expanded)
    - Right pane supports up to 600dp width on expanded screens
  - **Improved Shake Animation**: Base amplitude scales better on larger displays
  - **Tablet-Optimized Previews**: Added preview functions for different screen sizes
    - Compact landscape (600dp x 400dp)
    - Medium tablet (800dp x 600dp)
    - Expanded tablet landscape (1100dp x 600dp)

## [1.22.1] - 2026-01-02

### Added
- **HomeScreen Adaptive Layout - Phase 4**: Complete tablet-optimized layouts with responsive grids
  - **Responsive Quick Stats Grid**: Adaptive column layout based on screen size
    - Compact (<600dp): Single column vertical layout
    - Medium (600-840dp): 2-column grid with problems and accuracy stats
    - Expanded (>840dp): 3-column grid with problems, accuracy, and sessions count
  - **Responsive Badges Section**: Adaptive badge grid for optimal display
    - Compact: 3 badges per row
    - Medium: 5 badges per row
    - Expanded: 6 badges per row for full grid display
  - **Enhanced Visual Hierarchy**: Improved spacing and layout for larger screens
  - **Expanded Tablet Preview**: Added 1100dp wide preview for testing expanded layouts
  - All layouts maintain Material 3 design principles with proper touch targets and accessibility
  - Responsive grids use `LazyVerticalGrid` with adaptive columns based on screen width breakpoints
### Fixed
- **ProGuard Configuration Cleanup**: Removed overly aggressive ProGuard rules that were keeping unnecessary code
  - Removed blanket `-keep class com.slack.circuit.** { *; }` rule (only keeping interfaces)
  - Fixed Circuit package references to use correct runtime package names (e.g., `com.slack.circuit.runtime.CircuitUiState`)
  - Removed unnecessary Firebase, Room, Compose, WorkManager, DataStore, and Media3 keep rules (R8 handles these automatically)
  - Removed blanket `-keep class dev.hossain.mathtutor.** { *; }` rule (keeping only specific domain models and DI-related members)
  - Removed unnecessary `-keep class dev.hossain.mathtutor.ui.** { *; }` rule (Compose handles UI code preservation)
  - Added `.aab` and `app/release/**` to `.gitignore` to exclude release artifacts from version control
  - Results in smaller APK/AAB size and improved build optimization

## [1.22.0] - 2026-01-02

### Added
- **Math Pup Stickers for Help Dialogs**: Added themed sticker illustrations to enhance help features
  - "Need Help" dialog now displays friendly Math Pup teaching sticker
  - "Show Visually" dialog now displays playful Math Pup juggling balls sticker
  - Makes help features more engaging and encouraging for children
  - Stickers match the Math Pup mascot theme with child-friendly design
  - **Adaptive sizing**: Stickers scale larger on tablets and foldable phones (≥600dp width)
    - Hint dialog: 120dp (phone) → 180dp (tablet)
    - Visual hint dialog: 100dp (phone) → 150dp (tablet)

### Changed
- **Adaptive Difficulty moved to Parent Settings**: Adaptive difficulty toggle has been relocated from the main Settings screen to the Parent Settings screen for better parental control
  - Parents can now manage adaptive difficulty alongside other educational controls like grade limits and hint system
  - Maintains the same functionality with improved organization of parent-controlled vs child-accessible settings
- **Improved Subtraction Visual Hint**: Subtraction visual hints now show intuitive "taking away" visualization with animation
  - Displays all starting dots (e.g., 13 dots for 13 - 3) appearing first
  - After 1 second, the dots being subtracted animate to dimmed state (last 3 dots fade over 1 second)
  - Remaining bright dots clearly show the answer (10 bright dots)
  - Smooth animation helps kids understand the concept of "taking away"
  - More intuitive than previous approach of showing two separate groups
  - Updated hint text: "Start with X, then take away Y. Count what's left!"
  - Updated encouragement text: "Count the bright dots! The dim ones are taken away!"

## [1.21.0] - 2026-01-01

### Added
- **Visual Hint Feasibility Detector**
  - Smart detection prevents "Show Visually" button for problems too complex for visual representation
  - Addition: visual hints only for operands ≤ 20 (prevents 54+43 with 97 dots)
  - Subtraction: visual hints only for minuend ≤ 20
  - Multiplication: visual hints only for operands ≤ 9 (prevents 14×11 with too many dots)
  - Division: visual hints only for dividend ≤ 100 and divisor ≤ 10
  - Mixed operations: visual hints never shown
  - Comprehensive documentation of decision factors and thresholds
  - Better UX: button naturally hidden instead of confusing users with overwhelming visualizations
  - Other hint types (text, work breakdown) still available for all problems
- **Hint System Toggle Setting**
  - Parents can now enable/disable hints app-wide via Parent Settings screen
  - Default: hints enabled for educational benefit
  - Provides parental control over hint availability
  - UI card in Parent Settings with clear enable/disable buttons
  - Analytics tracking for hint system toggle changes
- **Hint System Refinements (Phases 1-3 Improvements)**
  - Enhanced hint messaging with encouragement and emojis
    - Level 1 hints: Gentle nudges with emoji context ("You're doing great! Try counting up from 5 🎯")
    - Level 2 hints: Specific step-by-step guidance with visual aids
    - Child-friendly language across all operations (addition, subtraction, multiplication, division)
  - Analytics tracking for hint system usage
    - New events: `HINT_REQUESTED`, `VISUAL_HINT_SHOWN`, `WORK_BREAKDOWN_SHOWN`
    - New parameters: `HINT_LEVEL` (1 or 2), `ATTEMPT_NUMBER`, `OPERATION_TYPE`
    - Enables understanding which hints help children most and identifying problem areas
  - Accessibility improvements for hints and work dialogs
    - Added semantic descriptions to all dialogs for screen readers
    - Improved heading markup for dialog titles
    - Better button descriptions for TalkBack and accessibility features
    - Ensured emoji convey meaning via text alternatives
  - Optimized button layout and organization
    - "Need help?" button now appears right after feedback section ("Try again")
    - Removed "Show visually" button (visual hints accessible from hint dialog)
    - Simplified landscape mode to show only "How to solve" button
    - Improved visual hierarchy and UX flow
  - Performance improvements through memoization
    - Added caching to `DefaultHintProvider` for first and second hints
    - Added caching to `DefaultWorkProvider` for work breakdown steps
    - Cache key based on problem operation and operands (e.g., "ADDITION_5_3")
    - Memoization in presenter using Compose `remember` within session
    - Avoids regeneration on recomposition without losing fresh generation per problem
    - Improves performance on lower-end devices for K-2 math problems


### Fixed
- **Visual Hint Display with Large Numbers**
  - Fixed visual hints (dot visualizers) getting cut off when showing large numbers (e.g., 12+15)
  - Replaced horizontal scrolling with vertical wrapping layout for better portrait mode support
  - Dots now wrap to multiple rows (max 6 dots per row) instead of requiring horizontal scroll
  - Added vertical scroll support to handle tall visualizations
  - Fixed multiplication visualization to show correct number of groups and dots (was limiting to 5 groups of 4 dots)
  - Fixed division visualization to show all groups (increased from 4 to 10 maximum groups)
  - Improved layout to ensure all dot groups are visible regardless of operand size
  - Increased dot size from 12.dp to 20.dp for better visibility and child accessibility
  - Increased dot spacing from 4.dp to 8.dp to accommodate larger dots
- Hint generation performance on frequent recompositions
- Dialog visibility management for better control flow

### Changed
- Hint messaging to be more encouraging and context-aware
- Button placement to follow natural error recovery flow
- **"Need help?" button timing** - Now appears after 2 failed attempts instead of 1 to allow more opportunity for independent problem-solving
- **Test Infrastructure**: Consolidated `FakeUserPreferencesRepository` into shared `fakes` package to eliminate duplication across test files

  - **Modal overlay dialog** - Work breakdown displayed in AlertDialog for full visibility
  - **Combines with Phases 1 & 2** - Provides three levels of help: text hints, visual hints, and step-by-step work
- **Hint System (Phase 2)** - Visual hints with animated dots to help children understand math concepts
  - **DotVisualizer component** - Shows operation-specific visual representations
    - Addition: Shows dots for first number, plus sign, then dots for second number
    - Subtraction: Shows initial dots with remaining dots highlighted
    - Multiplication: Shows groups of dots representing multiplication
    - Division: Shows dots distributed into groups
  - **Animated dot reveal** - Dots appear one by one with staggered timing for engaging visual feedback
  - **VisualHintCard composable** - Displays visual hints alongside text hints
    - Material 3 design using secondaryContainer color
    - Shows operation-specific encouragement text ("Count all the dots together!", etc.)
    - Dismiss button to close visual hint
  - **"🎨 Show visually" button** - Appears after first wrong attempt for visual learners
  - **Smooth animations** - Dots scale in with LinearEasing for consistent reveal timing
  - **Operation-specific visualizations** - Each math operation has tailored visual representation
  - Combines with Phase 1 text hints for multi-modal learning experience
- **Hint System (Phase 1)** - Text-based hint system to guide children toward solving problems
  - Tracks wrong attempts per problem
  - Shows "💡 Need help?" button after first wrong attempt
  - Operation-specific hints for Addition, Subtraction, Multiplication, and Division
  - Two levels of hints: gentle nudge (Level 1) and more specific guidance (Level 2)
  - Hints encourage problem-solving without directly revealing the answer
  - Hint state resets when moving to next problem
  - Material 3 design with tertiaryContainer color for hint UI
- **Smart Wrong Answer Feedback** - Enhanced feedback when children get answers wrong
  - **Varied encouragement messages** - Multiple messages like "Try again", "Not quite", "Keep going!", "Give it another shot" to reduce repetition and stay engaging
  - **Close answer detection** - When answer is off by 1, shows more encouraging messages ("Almost!", "Very close!", "You're getting there!", "So close!") for all math operation types
  - Applies to all operations: Addition, Subtraction, Multiplication, and Division

## [1.20.0] - 2025-12-31

### Added
- **Import Challenge UI Improvements** - Enhanced the import challenge screen to make it easier for parents to import custom challenges
  - New **Quick Start Guide** with step-by-step instructions (Create Challenge → Copy JSON → Paste & Save)
  - **Step-by-step visual guide** with numbered badges and clear descriptions
  - **Example JSON** in the input field when empty, with "Use This Example" button to help parents get started faster
  - **Improved error messages** with friendly field names and helpful tips
  - **Better error display** with visual hierarchy and emoji hints to guide parents
  - **Collapsible Quick Start Guide** - Parents can collapse/expand the guide with an expand/collapse button
  - **Persistent guide state** - App remembers if the guide was collapsed, preference is saved across sessions
  - **Smooth animations** - Expand/collapse transitions are animated for better UX
  - **Auto-collapse on action** - Guide automatically collapses when user clicks "Open Creator" button
- **Firebase Test Lab Robo Script** - Added comprehensive Robo test scripts for automated UI testing in Firebase Test Lab
  - **Primary Script (robo_script.json)**: Covers first-time user experience
    - Complete onboarding flow (4 pages, grade selection, name entry)
    - Tests math practice operations (Addition, Subtraction, Multiplication, Division)
    - Tests games section navigation and interaction
    - Includes stats and badges screen verification
    - Tests settings menu access and navigation
  - **Advanced Script (robo_script_advanced.json)**: Covers returning user experience
    - Tests multiple problem-solving in sequence
    - Tests "Mix It Up!" mixed operations feature
    - Tests answer correction with Clear button
    - Tests Math Race game with timed challenges
    - Tests music toggle and deep settings navigation
    - Tests multi-digit number entry
  - Both scripts saved in `project-resources/robo-test/` directory
  - Comprehensive documentation in `project-resources/robo-test/README.md`
  - Includes usage instructions for Firebase Console and gcloud CLI
  - Provides recommended device test matrix
  - Documents all event types and troubleshooting tips

### Changed
- Docs: Corrected adaptive layout status checklist to reflect implemented navigation and foldable posture utilities
- **Parent Challenges Stats** - Replaced placeholder icons with appropriate Material Design icons
  - Subtraction: Now uses Remove icon (−) instead of placeholder
  - Multiplication: Now uses Close icon (×) instead of placeholder
  - Improves visual clarity of math operation types in challenge statistics

## [1.19.0] - 2025-12-29

### Added
- **Webapp: Parent Challenge Deletion** - Parents can now delete their own recently shared challenges from the community library
  - Session-based ownership tracking: Challenges store creator's session ID at share time
  - "Undo Share" button on Result page immediately after sharing a challenge
  - Delete button shown on worksheet detail page for owned challenges
  - Delete button shown on worksheet cards in Community Library list view for owned challenges
  - "Your Worksheet" badge displayed on owned worksheets in list view
  - Confirmation dialogs explain deletion action and requirement (creator must match)
  - Session ID verification prevents unauthorized deletions
  - Ratings are automatically deleted when worksheet is removed
  - Backwards compatible: Old worksheets without creatorSessionId still work normally
  - Unit tests added for deletion functionality
- **Parent Settings Screen** - New parental controls accessible from Parent Challenges screen
  - Setup 4-digit PIN to lock sensitive parent settings
  - PIN stored securely as SHA-256 hash in DataStore
  - Reset PIN option requiring old PIN verification
  - Forgot PIN recovery through Grade 10+ math challenge (multiplication, division, squares, percentages)
  - Grade limit setting to restrict maximum selectable grade level
  - PIN protection for grade limit changes
  - Animated visibility for Reset/Forgot PIN options
  - Settings icon in Parent Challenges top bar for easy access
  - Comprehensive KDocs explaining rationale for each feature
  - Timber logging for troubleshooting PIN operations
- **PIN Management in UserPreferencesRepository** - Extended data layer with secure PIN storage
  - `parentPinHash` Flow for observing PIN state
  - `setParentPin(pin)` to set/update 4-digit PIN with SHA-256 hashing
  - `verifyParentPin(pin)` for secure PIN verification
  - `clearParentPin()` for forgot PIN recovery scenarios
  - `maxGradeLevel` Flow for observing grade limit
  - `setMaxGradeLevel(gradeLevel)` to restrict child's grade selection
  - Analytics events for parent PIN setup completion
- **Grade Limit Enforcement** - Updated GradeChangeDialog to respect parent-set grade limits
  - Filters available grades based on maxGradeLevel
  - Shows parent lock message when limit is active
  - Prevents children from selecting grades beyond parent-approved level
  - Automatically downgrades child's profile grade if parent lowers the limit below current grade

### Fixed
- **Grade Profile Display in Settings** - Grade selection now correctly initializes from current profile when opened from Settings
  - Profile grade properly reflects all changes made by parent or child
  - LaunchedEffect ensures selectedGrade synchronizes with current profile state
  - Immediate UI update when returning to Settings after grade change

### Changed
- **Settings Screen Navigation** - Replaced "Parent Challenges" link with "Parent Settings" link
  - Direct access to parental controls from Settings screen
  - Updated icon from default Settings to ManageAccounts for better semantic clarity

## [1.18.0] - 2025-12-28

### Fixed
- **Grade-Level Aware Operation Selector** - Operation selector UI now dynamically displays operations based on user's grade level
  - Kindergarten students see: Addition, Subtraction, Mix It Up
  - Grade 1 students see: Addition, Subtraction, Multiplication (×2, ×5, ×10 limited), Mix It Up
  - Grade 2 students see: Addition, Subtraction, Multiplication (full ×2-10 tables), Division, Mix It Up
  - `OperationSelectorPresenter` now fetches user's grade level from `UserProfileRepository`
  - `OperationSelectorScreen.State` includes `gradeLevel: GradeLevel` field
  - `OperationSelectorUi` conditionally renders operation cards based on available operations for grade
  - Added `GradeLevel.getAvailableOperations()` utility function to determine which operations are available for each grade
  - Updated unit tests in `OperationSelectorScreenTest.kt` to include grade level in state
  - Resolves issue where Grade 2 students couldn't access Multiplication and Division options from operation selector

### Added
- **Locked Icon Overlay in Badge Detail Dialog** - Visual consistency for locked badges in detail view
  - Shows lock icon with "Locked" text overlay centered on badge icon for locked badges
  - Lock icon uses primary color for visual prominence
  - Text label "Locked" displayed below icon with proper spacing (4dp)
  - Maintains badge icon dimming (40% alpha) for locked state
  - Smooth integration with existing scale/bounce animation
  - Consistent with lock indicator from BadgeGrid component
  - Improves user clarity on badge lock status in detail view
- **ChallengeListItem Preview Variants** - Comprehensive preview functions for challenge list item testing and design validation
  - Individual operation previews: Addition (+), Subtraction (−), Multiplication (×), Division (÷)
  - Mixed operations preview (±) showing combined math operations
  - Dark theme preview for theme compatibility validation
  - Demonstrates watermark styling for all operation types
  - Enables easy testing in Android Studio preview pane
- **Math Operation Watermarks for Challenge List** - Added visual watermarks to parent challenges list items
  - Right-aligned, semi-transparent math operation symbols (+, −, ×, ÷) or ± for mixed operations
  - Dynamically determined based on challenge problems: shows operation if all problems are same type, otherwise shows ±
  - Styled with Google Font "Barrio" for consistent playful aesthetic
  - Automatically adapts to theme: black text 12% opacity (light mode), white text 12% opacity (dark mode)
  - Uses displayLarge typography for prominent visual impact
  - Helps parents quickly identify challenge types at a glance
  - Reduces visual clutter by using subtle watermark instead of additional icons
- **Enhanced Recent Sessions Display** - Improved stats screen list items with better visual hierarchy and information density
  - Duration display showing how long each practice session took (e.g., "2m 30s", "45s", "1h 5m")
  - Grade level badges displaying the difficulty level practiced (K, 1st, 2nd)
  - Semantic accuracy color coding based on performance:
    - Green badges for excellent accuracy (80%+)
    - Amber badges for good accuracy (60-79%)
    - Red badges for sessions needing improvement (<60%)
  - Improved visual hierarchy with separated timestamp/duration header and main content sections
  - Subtle elevation changes on interaction for better touch feedback
  - Day-of-week watermark (MON, TUE, WED, FRI, SAT, SUN, etc.) displayed as large, centered, semi-transparent background text
    - Automatically adapts to theme: black text 15% opacity (light mode), white text 15% opacity (dark mode)
    - Uses displayLarge typography for prominent visual impact
    - Styled with Google Font "Barrio" - a playful, bold, comic-style font perfect for kids
    - **Adaptive day names**: Shows abbreviated names (MON, TUE, WED) on phone screens, full names (MONDAY, TUESDAY, WEDNESDAY) on tablet/landscape for better space utilization
    - Helps kids understand practice patterns and when they practice
    - Creates engaging, personality-filled cards that encourage regular practice review
- **OperationStatsCard Preview Variants** - Comprehensive preview functions for component testing and design validation
  - Individual operation previews: Addition (90%), Subtraction (60%), Multiplication (100%), Division (40%)
  - Tablet preview showing multiple cards side-by-side for adaptive layout testing
  - Dark theme preview for theme compatibility validation
  - Demonstrates all math operations with varying accuracy levels
- **RecentSessionItem Preview Variants** - Comprehensive preview functions showcasing all semantic color states and scenarios
  - Performance-based previews: Excellent (90%), Good (75%), Needs Improvement (50%)
  - Duration-based previews: Very short (30s), long (1h 30m), standard (2m)
  - Grade level variants: With grade level badge, without grade level
  - Tablet preview showing list of multiple sessions for adaptive layout testing
  - Dark theme previews for both excellent and low performance scenarios
  - Tests all accuracy color states: green (high), amber (medium), red (low)
- **Operation-Specific Worksheet Backgrounds** - Visual indicators on worksheet cards showing practice focus areas
  - Large semi-transparent operation symbols (+, −, ×, ÷) as card backgrounds when all problems share the same operation type
  - Color-coded backgrounds: Blue for addition, Pink for subtraction, Green for multiplication, Amber for division
  - Applied to both Community Library list cards and worksheet detail views
  - Helps parents and educators quickly identify practice materials focused on specific math operations
  - Backend API now returns `singleOperation` field in worksheet list/search responses
  - All content remains readable with proper z-index layering and opacity settings
- **Consistent Math Operation Background Pattern** - Global background treatment now consistently applied
  - Math operation symbols (+, −, ×, ÷) visible across Community Library and worksheet detail screens
  - Pattern provides visual continuity throughout the worksheet browsing experience
- **Admin Bulk Safety Check Portal** - Added administrative interface to verify all shared worksheets in batches
  - "Check All Content" button in admin panel for manual bulk safety verification
  - Real-time progress indicator showing current/total worksheets being checked
  - Color-coded safety badges on worksheet cards (✅ Safe in green, ⚠️ Flagged in orange)
  - Expandable details panel for flagged worksheets showing violation categories, explanations, method, confidence score, and timestamp
  - Batch processing with rate limiting (5 worksheets per batch, 100ms delays between batches)
  - Error resilience: defaults to safe=true if individual checks fail to avoid blocking admin workflow
  - Manual trigger only - no automatic checks on page load
  - No auto-delete - all flagged content requires explicit admin review and confirmation
  - Backend: New `POST /api/v1/admin/check-safety` endpoint with comprehensive response structure
- **AI-Powered Content Safety** - Integrated Cloudflare Workers AI (Llama Guard 3) for intelligent worksheet content moderation
  - Primary safety layer uses Llama Guard 3 (8B) model for context-aware classification
  - Detects profanity, violence, sexual content, hate speech, substance abuse, scary content, and negative sentiment
  - Automatic fallback to bad-words library when AI is unavailable or free tier quota exhausted
  - Free tier only: 10,000 neurons/day supports ~850-1,000 worksheet safety checks/day
  - Zero cost for typical usage - all checks fall back to fast pattern-based filtering after quota
  - Comprehensive error handling for rate limits, timeouts, and network issues
  - Detailed safety feedback to users including detected categories and suggestions
- **Unit Tests for Content Safety** - Added comprehensive test suite for aiSafety module
  - Tests AI success/failure paths, fallback mechanisms, and edge cases

### Fixed
- **Improved Llama Guard 3 prompt for better negative sentiment detection** - Enhanced AI prompt to explicitly catch negative words like "hate", "stupid", "dumb" that are inappropriate for K-2 children
  - Added explicit rules for negative sentiment words ("hate", "stupid", "dumb", "loser", "worthless")
  - Added rules for exclusionary language that divides children
  - Improved from generic detection to specific pattern matching
  - Validates profanity detection with bad-words library
  - Tests error handling for rate limits (429), timeouts, and missing AI bindings
- **AI Safety Documentation** - Added AI_SAFETY.md with complete implementation guide
  - Explains free tier constraints and cost analysis
  - Provides troubleshooting guide and monitoring recommendations
  - Documents prompt engineering for K-2 age appropriateness
  - Includes security considerations and COPPA compliance notes

### Changed
- **Enhanced Worksheet Validation** - Replaced basic profanity filtering with AI-powered content safety check
  - API now returns detailed safety information including method used (AI vs pattern-based)
  - Error responses include detected categories and improvement suggestions
  - Improved user experience with clearer guidance on why content was rejected
- **Admin Panel Enhancement** - Extended AdminManage component with safety checking capabilities
  - New SafetyStatus interface and types for tracking worksheet safety metadata
  - Enhanced worksheet cards with safety status display and violation details
  - Added state management for tracking bulk check progress and expanded details panels

## [1.17.0] - 2025-12-27

### Added
- **Duplicate Challenge Detection** - Import Challenge screen now checks for duplicate challenges before saving
  - Validates if an imported challenge already exists based on challenge type and problem content
  - Displays clear error message with the existing challenge's title to help parents identify duplicates
  - Prevents accidental imports of the same challenge multiple times
- **Schema Compliance Tests** - Added comprehensive tests to validate 100% compliance with webapp JSON schema
  - Tests both official schema examples (generated and explicit challenges)
  - Validates all field constraints, enums, and boundary values
  - Ensures seamless integration between webapp and Android app

### Changed
- **Improved Import Challenge Validation Messages** - Enhanced parent experience when importing challenges
  - Validation messages (success/error) now display prominently above the JSON input field for better visibility
  - Success message provides clear next steps: review preview and save challenge
  - Error messages are more noticeable and easier to read
  - Preview section remains below input field for easy reference while editing

### Fixed
- **Challenge Import JSON Parser** - Fixed error when importing challenges without the `"type"` field
  - Parser now automatically detects challenge type based on JSON structure
  - Generated challenges detected by presence of `operation` and `problemCount` fields
  - Explicit challenges detected by presence of `problems` array
  - Provides helpful error messages if type cannot be inferred
  - Added comprehensive unit tests for type auto-detection scenarios
- **Webapp Template Deeplinks** - Fixed "Open in App" button generating invalid JSON
  - All template configs now include the required `"type"` field (`"generated"` or `"explicit"`)
  - Ensures deeplinks work without requiring auto-detection fallback
  - Matches official JSON schema at https://math-worksheet.gohk.xyz/challenge-schema.json
- **Deeplink Import Navigation** - Fixed app closing after importing challenge via deeplink
  - App now navigates to challenges list after successful deeplink import instead of closing
  - Users can immediately see their imported challenge from webapp "Open in App" button
  - Normal import flow (from within app) remains unchanged with proper back navigation

### Improved
- **Enhanced Import Challenge UI** - Applied Material 3 design improvements
  - Better visual hierarchy with updated card elevations and colors
  - Improved spacing and section separation for clearer layout
  - More descriptive success/error icons and messaging
  - Loading state now shows "Saving..." text for better feedback
  - Preview section header clearly labeled as "Challenge Preview"
- **Developer Experience** - Added Compose previews for Import Challenge UI
  - 7 preview composables covering all major UI states (empty, with input, validation, errors, loading, share detection)
  - Enables faster UI development and validation without running the app

## [1.16.1] - 2025-12-26

### Fixed
- **Math Practice Null Pointer Exception** - Fixed crash in `MathPracticePresenter.generateProblemsWithUniqueStrings()` for GENERATED custom challenges
  - Root cause: `actualGradeLevel` was used before being initialized when loading GENERATED type custom challenges
  - Solution: Refactored `generateProblemsWithUniqueStrings()` and `deduplicateProblems()` to accept `gradeLevel` as an explicit parameter instead of relying on captured variable
  - Eliminates all non-null assertions (`!!`) on `actualGradeLevel`, making the code safer and preventing similar bugs

## [1.16.0] - 2025-12-26

### Added
- **Shared Worksheets API Backend** - Phase 1 implementation of the community worksheet sharing feature
  - New Hono-based Cloudflare Workers API for managing shared worksheets
  - `POST /api/v1/worksheets/share` - Create and share custom worksheets to community
  - `GET /api/v1/worksheets` - List shared worksheets with grade filtering and sorting
  - `GET /api/v1/worksheets/:id` - Retrieve full worksheet data
  - `POST /api/v1/worksheets/:id/download` - Track worksheet usage statistics (views/downloads)
  - **Automatic Grade Detection** - Analyzes problem operands to determine grade level (K-2)
    - Kindergarten (0-10), Grade 1 (1-20), Grade 2 (1-100)
  - **Content Moderation** - Automatic profanity filtering using `bad-words` library
  - **Rate Limiting** - Anonymous users limited to 10 shares per day per IP address
  - **KV Storage** - Persistent worksheet storage in Cloudflare KV with metadata and statistics
  - Updated TypeScript schemas with `GradeLevel` type for worksheet classification
  - Updated Wrangler configuration with KV namespace bindings and API routing
- **Deeplink Support for Challenge Import** - Parents can now import challenges directly from the webapp with a single click
  - Android: Added `mathpup://import?json=<encoded-json>` deeplink scheme support
  - Webapp: New "Open in Math Pup App" button on Result page (only shown on Android devices)
  - New `DeeplinkHandler.kt` utility for encoding/decoding JSON in deeplinks
  - New `deeplink.ts` utility for webapp-side deeplink generation and detection
  - Updated `MainActivity.kt` to handle deeplink intents via `handleDeeplink()` method
  - Updated `AndroidManifest.xml` with deeplink intent filter configuration
  - Seamless fallback to existing share intent mechanism if app not installed
  - Automatic Android device detection on webapp
  - **Unit Tests**: New `DeeplinkHandlerTest.kt` with comprehensive coverage for deeplink encoding/decoding
- **Template Quick Import** - Added "Open in App" button directly on template cards for Android users
  - One-click import templates without going through full builder workflow
  - "Use Template" button for standard builder flow remains available
  - Only shown on Android devices via automatic device detection
  - Updated `TemplateSection.tsx` to display deeplink buttons alongside template selection
- **Shared Worksheets Community Library — Phase 2 (Search, Pagination, Ratings)** - Enhancements to the Community Library to improve discoverability, scalability, and engagement
  - **Search**: New endpoint `GET /api/v1/worksheets/search?q=...` — case-insensitive keyword search across title, subtitle, and description with grade filters, sorting, and pagination support
  - **Pagination**: `limit` & `offset` on `GET /api/v1/worksheets` and search; responses now include `{ items, total, limit, offset, hasMore }` (default limit: 20, max: 100)
  - **Ratings**: Anonymous 1–5 star ratings with `POST /api/v1/worksheets/:id/rate` (client-side `sessionId` used for deduplication); worksheet stats include `averageRating` and `ratingCount`
  - **Frontend**: Search input, "Load More" pagination, and star rating widget added to list and detail views; `sessionId` stored in `localStorage` for anonymous rating dedupe
  - **Notes**: No user-auth or PII storage is introduced; search is simple substring matching (consider indexing for scale)

## [1.15.0] - 2025-12-26

### Added
- **Onboarding Screen Color Configuration** - Created centralized color config system for onboarding pages
  - New `OnboardingColorConfig.kt` with `OnboardingPageColors` data class
  - Supports both light and dark mode colors for each page
  - Colors for: background, text, and button per page and theme
  - Easily customizable color values for each of the 4 onboarding pages
  - Updated `OnboardingScreen.kt` to use hardcoded page-specific colors instead of rotating theme colors
  - Buttons now use page-specific colors that match image themes
  - System theme detection for automatic light/dark mode support
- **Settings Screen App Version Display** - Added app version text to the About row on the right side
  - Displays version in format "v1.15.0" using `BuildConfig.VERSION_NAME`
  - Uses Material 3 `bodySmall` typography with `onSurfaceVariant` color for subtle appearance
  - About row moved to last position after Privacy and Terms of Service

## [1.14.1] - 2025-12-25

### Fixed
- **Math Practice Null Pointer Exception** - Fixed critical crash in `MathPracticePresenter.generateProblemsWithUniqueStrings()`
  - Root cause: `actualGradeLevel` variable was used with non-null assertion (`!!`) before being initialized
  - Solution: Reordered code to assign `actualGradeLevel` BEFORE calling `generateProblemsWithUniqueStrings()` in all three code paths
  - Applied to: custom challenge fallback, adaptive mode, and standard problem generation
  - Fixes crash that prevented users from starting any practice session

## [1.14.0] - 2025-12-25

### Added
- **Developer Portal Streak Management** - Added tools to view and force-set daily streak values for testing
  - New "Streak Management" expandable section in Developer Portal UI
  - View current streak status: current streak count, longest streak, total days practiced, last practice date
  - Force-set streak values with input fields for all streak properties
  - Input validation and error handling for streak values (supports LocalDate format YYYY-MM-DD)
  - Real-time streak data updates from StreakRepository
  - Progress indication and result messages for save status
  - Enables testing of streak-related features without manual date manipulation
- **Developer Portal Sample Challenge Import** - Added convenience feature to import 6 sample custom challenges with various problem types
  - New "Import Sample Challenges" expandable section in Developer Portal UI
  - Imports 6 pre-configured challenges: Quick Addition, Quick Subtraction, Multiply by 5, Divide by 2, Number Bonds to 10, and Doubles Practice
  - Mix of generated and explicit challenge types for comprehensive testing
  - Each challenge includes descriptive title and subtitle for context
  - Progress indication and result messages for import status
  - Streamlines developer workflow by eliminating need to manually create test challenges
- **Developer Portal UI Improvements** - Consistent expandable section pattern across all tool sections
  - Applied expandable pattern to Badge Controls (collapsed by default)
  - Applied expandable pattern to Sounds & Haptics (collapsed by default)
  - Added ▶/▼ toggle indicators for visual feedback on section state
  - Improved Developer Portal organization and reduced screen clutter

### Fixed
- **Custom Challenge Unarchive Functionality** - Fixed unarchive not working for archived challenges
  - Added `unarchiveChallenge()` method throughout the persistence layer (DAO, repository, service)
  - Modified `ArchiveChallenge` event to pass the challenge object to check its current archived state
  - Updated presenter logic to toggle between archive and unarchive based on challenge's current state
  - Added analytics event logging for unarchive actions ("custom_challenge_unarchived")
- **Math Race Duplicate Problem Strings** - Eliminated duplicate problem display strings in Math Race sessions (#313)
  - Implemented session-level tracking of problem strings during 60-second gameplay
  - Added retry mechanism (up to 100 attempts) to generate unique problems before user answer submission
  - Prevents commutative variants from appearing in same game (e.g., "2+3" and "3+2" as separate problems)
  - Clears tracking set on game start and PlayAgain to prevent interference between games
  - Comprehensive Timber logging for monitoring duplicate generation attempts and retries
  - Added 4 unit tests covering session tracking, string deduplication, and game resets
- **Math Practice Duplicate Problem Strings** - Eliminated duplicate problem display strings in Math Practice sessions
  - Added unique problem string validation across all problem generation paths (custom challenges, adaptive, standard)
  - Implemented retry logic with fallback deduplication to ensure no two problems show the same string (e.g., "2+3" cannot appear twice)
  - Prevents commutative variants from appearing in same session (e.g., "2+3" and "3+2" as separate problems)
  - Allows duplicate answers as intended (e.g., "2+3=5" and "1+4=5" both showing in same session is OK)
  - Comprehensive Timber logging for monitoring duplicate generation attempts

## [1.13.0] - 2025-12-24

### Changed
- **App Display Name** - Updated app name from "Math Pup Tutor" to "Math Pup" for Google Play Store
  - Shorter, more memorable name for app launchers and store listings
  - Maintains brand consistency while improving discoverability

### Added
- **Google Play Store Screenshots** - Added comprehensive screenshots for app store listing
  - 20+ mobile phone screenshots (Pixel 9 Pro XL) showcasing app features
  - 15+ tablet screenshots (Pixel Tablet) demonstrating responsive design
  - Screenshots cover all major user flows: onboarding, practice modes, games, stats, and badges
  - Visual documentation of Material Theme Builder color scheme in action
  - Ready for Google Play Store submission

### Fixed
- **Memory Match Game Duplicate Solutions** - Eliminated duplicate answers and problem strings in Memory Match game
  - Added unique answer validation to prevent confusing matches (e.g., "2+3=5" and "1+4=5" both showing "5")
  - Implemented retry logic to regenerate problems if duplicates are found
  - Added fallback deduplication mechanism for edge cases
  - Comprehensive unit test coverage ensuring no duplicate question or answer pairs
  - Kids will no longer encounter matching cards that don't resolve correctly due to duplicate answers

### Added
- **Material Theme Builder Color Scheme Integration** - Comprehensive color palette from Material Theme Builder
  - Integrated 269+ color definitions from Material Theme Builder generated palette
  - Replaces Material You dynamic colors with professional, curated color scheme
  - Light mode: Bright, vibrant colors optimized for children's engagement
  - Dark mode: Darker, carefully calibrated shades for eye comfort
  - All colors use theme-aware tokens throughout the app (no hardcoded colors)
  - Material 3 semantic colors: Primary, Secondary, Tertiary, Error, Surface, Outline with variants
  - Custom color families (Green, Teal, Purple, Raspberry, Brown) with light/dark/container variants
  - Surface containers (Lowest, Low, High, Highest) for layered UI design
  - High contrast scheme variants for accessibility
  - Extended color family support for future component customization

- **Custom Navigation Colors** - Redesigned navigation with Material Theme Builder custom colors
  - Bottom navigation bar uses custom color variants:
    - HOME: Custom Green (darker container variant for better visibility)
    - GAMES: Custom Raspberry (vibrant for game screens)
    - PARENTS: Custom Teal (suitable for parent/challenge screens)
    - SETTINGS: Custom Purple (distinguishes configuration area)
  - Navigation Rail (tablet) and Navigation Drawer (large screens) follow same color mapping
  - Darker, more saturated container variants provide better visual hierarchy and differentiation
  - Consistent color-coded navigation across all screen sizes

- **Settings Navigation Optimization** - Streamlined navigation structure
  - Settings removed from global bottom navigation (no longer appears as tab)
  - Settings enum and colors preserved for potential future use
  - Settings screen accessible from home screen with back button
  - Reduces clutter in navigation with 3 primary destinations (Home, Games, Parents)
  - Back navigation with BackHandler prevents ANR on system back button
  - Users can easily return from Settings via back button
  - More intuitive navigation hierarchy for K-2 children

### Changed
- **Color Palette Viewer** — New developer portal tool for visualizing all colors used throughout the app
  - Created `ColorPaletteViewerScreen` with comprehensive color organization by UI component category
  - New `ColorPaletteViewerPresenter` manages color palette data and groups colors by usage
  - New `ColorPaletteViewerUi` displays color swatches with hex codes, RGB values, and usage descriptions
  - Color groups include:
    - **Navigation Colors**: Bottom navigation bar colors (Home, Games, Parents, Settings)
    - **TopAppBar Colors**: Feature-based colors with light/dark theme variants for all 5 feature areas
    - **Theme Colors**: Material 3 semantic colors (Primary, Secondary, Tertiary, Error, Surface) with light/dark variants
  - Each color displays:
    - Visual color swatch preview with moon icon (🌙) for dark mode variants
    - Color name for quick identification
    - Hex code (#RRGGBB format) for design/development reference
    - RGB values (rgb(r, g, b) format) for implementation reference
    - Usage description explaining where color is applied in the app
  - **Widget Demo Group** - Live Material 3 components showcasing the theme in action:
    - Primary, Outlined, and Tonal buttons
    - Cards with semantic container colors (Primary, Secondary containers)
    - Switches and Assist chips
    - Semantic color indicators (Success with Tertiary, Warning with Secondary, Error)
    - Shows how theme colors combine to create cohesive UI patterns
  - Accessible via "Quick Navigation" section in Developer Portal (debug builds only)
  - Helps developers and designers quickly reference and verify color consistency across the app
  - Useful for documenting design system colors and ensuring compliance with brand guidelines
  - Made all color definitions internal in `Color.kt` for reuse in developer tools without exposing theme implementation

- **Vibrant Feature-Based TopAppBar Styling** - Consistent color-coded top navigation across all screens
  - New reusable `FeatureTopAppBar` component in `ui/component/ThemedTopAppBar.kt`
  - `TopBarFeature` enum with 5 feature areas: PRACTICE, STATS, BADGES, SETTINGS, GAMES
  - Each feature has a designated vibrant color:
    - **PRACTICE** (Red Light): #EF5350 light mode, #E53935 dark mode
    - **STATS** (Blue Light): #42A5F5 light mode, #1565C0 dark mode
    - **BADGES** (Green Light): #66BB6A light mode, #2E7D32 dark mode
    - **SETTINGS** (Purple Light): #AB47BC light mode, #7B1FA2 dark mode
    - **GAMES** (Red Light): #EF5350 light mode, #E53935 dark mode (same as PRACTICE)
  - Updated all top-level screens to use `FeatureTopAppBar`:
    - `HomeScreen` → Green TopBar (BADGES)
    - `OperationSelectorScreen` → Red TopBar (PRACTICE)
    - `StatsScreen` → Blue TopBar (STATS)
    - `BadgesScreen` → Green TopBar (BADGES)
    - `SettingsScreen` → Purple TopBar (SETTINGS)
    - `GameSelectionScreen` → Red TopBar (GAMES)
    - `ParentChallengesScreen` → Blue TopBar (STATS)
  - Dark mode support with isSystemInDarkTheme() for optimal eye comfort
  - Colors carefully chosen to match bottom navigation bar colors for visual consistency
  - Provides consistent, child-friendly visual hierarchy across the app
  - All colors use custom hex codes (not Material 3 theme tokens) for precise brand control

- **Static Theme Colors** - Disabled Material You dynamic colors in favor of vibrant static theme for kids
  - Replaced Material You dynamic colors with custom vibrant color palette designed for K-2 children
  - Light mode: Bright, energetic colors (Red, Blue, Green, Purple) for an engaging learning experience
  - Dark mode: Darker, more saturated versions that are easy on eyes while maintaining visual appeal
  - All colors maintain high contrast (WCAG AAA standards) for excellent readability
  - Theme no longer changes based on device wallpaper, providing consistent branding
  - High contrast mode remains available for accessibility needs

- **Game Trial Feature** - Allow first-time users to try locked games up to 3 times
  - Kids can now try locked games up to 3 times before needing to unlock them permanently
  - Each locked game shows a "TRY GAME" button with remaining trial attempts
  - After 3 trial plays, displays an encouraging message: "Thanks for trying! Practice more to unlock unlimited gameplay!"
  - Trial counts are tracked per game using DataStore preferences
  - Improves first-time user experience by letting kids explore games before unlocking
  - Trial attempts counter displayed on locked game cards (e.g., "Try this game 2 times before unlocking!")
  - **Trial Mode Badge Restriction**: Badges are NOT awarded when playing games in trial mode
    - Game screens (Math Race, Memory Match, Number Sequence) now accept `isTrialMode` parameter
    - Badge checking is skipped when `isTrialMode = true`
    - Comprehensive Timber logging added around badge logic for debugging
    - Ensures badges are only earned through unlocked gameplay

- **Background Music UI Sync** - Fixed background music toggle state synchronization between home screen and settings
  - Home screen now reads music state from UserPreferences instead of local state
  - Music toggle on home screen now persists state to UserPreferences
  - MainActivity now checks user preference before starting background music on app launch
  - Ensures consistent music state across all screens

- **Device Audio Suppression Detection** - Audio now respects device ringer mode (silent/vibrate)
  - App automatically detects when device is in silent or vibrate mode
  - Audio playback is suppressed when device is in silent or vibrate mode
  - Settings screen displays warning message when device audio is suppressed

## [1.11.0] - 2025-12-24

### Changed
- **Warning Sound Timing** - Changed countdown tick warning from 10 to 7 seconds
  - Adjusted to match 7-second `countdown_tick_fast` audio duration
  - Applied to Math Race and Number Sequence games
  - Provides better sync between audio and time remaining
- **Success Sound Effect** - Changed correct answer sound from `success_01` to `success_01_alt2`
  - Provides alternative audio feedback for correct answers
  - Maintains positive and encouraging tone for K-2 learners
- **Default Sound Effects Volume** - Changed default volume from 100% to 30%
  - Set to 0.3f (30%) to prevent startling children with loud sounds
  - Applies to all sound effects: success, errors, badges, countdown, warnings
  - Users can still adjust volume in settings (0-100%)
  - Ensures safer, more child-friendly audio experience
- **Audio Constants Refactoring** - Created centralized `AudioConstants` object
  - Introduced `DEFAULT_SOUND_EFFECTS_VOLUME` constant to eliminate hardcoded 0.3f values
  - Introduced `BACKGROUND_MUSIC_VOLUME_MULTIPLIER` constant for music volume control
  - Increased background music volume from 30% to 60% of sound effects volume
  - Background music now plays at ~18% of max volume (was ~9%) for better audio balance
  - Used consistently across AudioServiceImpl and test files
  - Improves maintainability and single source of truth for audio defaults

### Fixed
- **Math Race Status Bar Overlap** - Fixed timer and score overlapping with Android status bar
  - Added `systemBarsPadding()` modifier to game screen to respect system insets
  - Timer and score now properly positioned below status bar on all devices
- **Number Sequence Status Bar Overlap** - Fixed timer and score overlapping with Android status bar in Number Sequence game
  - Added `systemBarsPadding()` modifier to game screen
  - Consistent with Math Race fix
- **Results Screens Status Bar Overlap** - Fixed results screens overlapping with status bar and navigation bar
  - Added `systemBarsPadding()` modifier to all results screens (Math Practice, Math Race, Number Sequence, and Memory Match)
  - Results content now respects system insets on all edges
- **Game Countdown Audio Issue** - Fixed overlapping audio during game countdown
  - Changed countdown to play single `countdown_go` sound (4 seconds) at start instead of individual tick sounds
  - Removed duplicate "GO!" sound when game transitions from countdown to playing state
  - Affects all games: Math Race, Number Sequence, and Memory Match
  - Prevents audio overlap between countdown sound and continuous background music

## [1.10.0] - 2025-12-24

### Changed
- **Release Build Optimization** - Android app now uses R8 code minification for release builds
  - Enabled minification (`isMinifyEnabled = true`) for production APK/bundle
  - Added comprehensive ProGuard keep rules for Circuit, Metro, Firebase, Room, and Compose
  - Reduces APK/bundle size and provides code obfuscation for production
  - Verified working with clean release build (no ProGuard warnings)
  - Ready for Google Play Store distribution

### Added
- **Daily Accuracy Details Screen** - New screen showing daily accuracy data from practice sessions
  - Accessible by tapping on the "Accuracy" card in the My Stats screen
  - Displays date-by-date accuracy breakdown with sessions count, total problems, and accuracy percentage
  - Shows star rating (1-5 stars) for each day based on accuracy performance
  - Material 3 design with proper theme colors and empty state handling
  - Uses Circuit UDF architecture with reactive data flows from SessionRepository
  - Groups sessions by date automatically using system timezone
- **Custom Challenge Session Management** - Enhanced management options for custom challenges
  - New "Clear Sessions" menu item in challenge overflow menu (between Archive and Delete)
  - Confirmation dialog before clearing practice history for a challenge
  - Only removes practice history while keeping the challenge definition intact
  - Menu item disabled when no practice sessions exist for the challenge
  - Analytics tracking for session clearing actions
- **Worksheet Template System** - Pre-built templates to simplify custom challenge creation for parents
  - `TemplateSection` React component with expandable template selector and grade level filtering
  - Templates organized by builder type: Quick Generator (operation + range based) and Custom Problems (explicit problems)
  - Grade-level specific templates for Kindergarten, Grade 1, and Grade 2
  - Color-coded template buttons matching builder themes (primary/secondary)
  - Auto-fill functionality: selecting a template pre-populates form fields with template values
  - Toast notifications confirming template selection with auto-scroll to form
  - Responsive design: tabs for grade selection on desktop, dropdown on mobile
  - Comprehensive TemplateSection component tests (13 test cases) covering:
    - Collapsed/expanded state rendering
    - Grade level filtering functionality
    - Template selection and callback handling
    - Color scheme support (primary/secondary)
    - Empty state handling
    - Close button functionality
  - All templates validated to ensure descriptions match actual worksheet generation behavior
- **Accessibility Settings Application** - High contrast and large text modes now fully functional
  - Enhanced Material 3 high contrast color schemes (dark & light) maintaining WCAG AAA compliance
  - Dark mode: Vivid yellow/bright blue/green on dark backgrounds (4.5:1+ text contrast)
  - Light mode: Deep blue/red/teal colors with white text (4.5:1+ text contrast)
  - UI remains fully usable with proper component contrast (3:1+ minimum)
  - Text scaling (1.3x) for large text mode across all Material 3 typography styles
  - Accessibility settings load from UserPreferencesRepository and apply app-wide in Theme
  - Both features can be toggled independently and work together
  - WCAG AAA color contrast compliance (4.5:1+) in high contrast mode
- **Webapp Test Coverage** - Comprehensive test suite for the web-based worksheet creator (#300)
  - Added Vitest configuration with jsdom environment for browser API testing
  - Component tests for GeneratedBuilder, ExplicitBuilder, and Result pages
  - Test coverage for utility functions (clipboard, JSON download, formatting)
  - Test coverage for Zod schema validation functions
  - Test setup with proper mocking of navigator, sessionStorage, and browser APIs
  - Current coverage: ~70% overall (90%+ for core validation logic)
- **Webapp CI Workflow** - Automated testing and build verification for webapp changes
  - GitHub Actions workflow for linting, testing, and building on pull requests
  - Test coverage reporting with Codecov integration
  - Runs on webapp file changes only for efficient CI usage
- **Integration Tests for Critical User Flows** - Comprehensive end-to-end tests for practice, game, and streak flows (#299)
  - `PracticeToResultsFlowTest`: Validates practice session → badge unlock flow with database persistence
  - `GameBadgeFlowTest`: Tests game completion → badge unlock for Math Race and other games
  - `StreakUpdateFlowTest`: Verifies daily streak tracking and streak-based badge unlocks
  - Uses in-memory Room database with real repository implementations
  - Test helpers: `FakeGameRepository` and `FakeAnalyticsService` for isolated testing
  - Added `truth` library to `androidTestImplementation` for assertions
- **Import Success Feedback** - Show success snackbar after importing custom challenge (#256)
  - Uses Circuit's `rememberAnsweringNavigator` and `PopResult` pattern
  - ImportChallengeScreen returns `ImportResult` with challenge title on successful import
  - ParentChallengesScreen displays success message snackbar with imported challenge name
  - Material 3 themed snackbar with primary container colors

### Changed
- **Custom Challenges Screen UX Improvements** - Enhanced usability and accessibility
  - Increased overflow button touch area from 40dp to 48dp for easier interaction
  - Menu items now show appropriate icons for better visual recognition
- **Import Challenge Flow Improvements** - Enhanced parent-focused UI and experience
  - Added informational section explaining the feature is for parents with clear instructions
  - Keyboard automatically dismisses when "Validate & Preview" button is pressed
  - JSON input field now uses monospace font for better code readability
  - Added button to open math-worksheet.gohk.xyz worksheet creator directly from the app
  - Included website URL (math-worksheet.gohk.xyz) in instructions for parents to visit on computer
  - Updated schema validation reference to https://math-worksheet.gohk.xyz/challenge-schema.json

### Fixed
- **Template Description Accuracy** - Fixed Grade 2 "Divide Basics" template description mismatch
  - Updated description from "divide by 1-5" to "numbers 2-10" to accurately reflect Quick Generator constraints
  - Quick Generator can only control operation type and number range, not specific divisors
  - Changed number range from 2-20 to 2-10 for more appropriate basic division practice
  - Ensures all template descriptions match actual worksheet generation behavior
- **TypeScript Type Compatibility in Builders** - Fixed build errors in template handler callbacks
  - Updated ExplicitBuilder and GeneratedBuilder callback handlers to accept union types
  - Added type guards to ensure correct template type before accessing type-specific properties
  - Allows TemplateSection to pass either template type to both builders safely

## [1.9.0] - 2025-12-22

### Added
- **Number Sequence Game** - New mini-game where kids find the missing number in a sequence (#255)
  - Pattern recognition gameplay: sequences like 2, 4, __, 8 (answer: 6)
  - Grade-appropriate sequence patterns (+1, +2, +5, +10, -1, -2, doubles)
  - 90-second timed gameplay with 10-second warning
  - Sequence generator with arithmetic and doubling patterns
  - Full Circuit UDF implementation with Screen, Presenter, and UI components
  - 4 new badges: Sequence Solver, Pattern Master, Sequence Pro, Quick Sequencer
  - Personal best tracking and badge unlock integration
  - Accessible from Game Selection when unlocked (200 problems solved)

### Changed
- **Database Version Reset** - Reset Room database to version 1 for initial release
  - Removed all 7 migration scripts (MIGRATION_1_2 through MIGRATION_7_8)
  - Simplified MathDatabase.kt by removing migration code overhead
  - Updated DatabaseModule.kt to remove migration registrations
  - Regenerated schema export with version 1 containing all 8 tables
  - Updated DATABASE.md documentation to reflect version reset
  - This is a pre-release cleanup since the app has not been published yet

### Added
- **Android Share Intent Handling for JSON Import** - Implemented ability to share JSON challenge specifications directly into the app
  - Added SEND intent filter in AndroidManifest.xml for text/plain MIME type
  - Enhanced MainActivity to handle share intents on app launch (onCreate) and while running (onNewIntent)
  - Updated `ImportChallengeScreen` to accept optional `prefilledJson` parameter for shared content
  - Smart JSON detection automatically extracts valid JSON from shared text using existing `findJsonInText()` method
  - Auto-populates import screen with detected JSON and shows success banner
  - Visual feedback with ShareDetectionBanner component (green for success, red for validation errors)
  - Supports sharing from any app (email, messaging, notes, etc.)
  - Navigation from Settings screen to Parent Challenges for easy access to import feature
  - Seamlessly integrates with existing validation and preview workflow
- **Custom Challenge Integration into Math Practice Flow** - Seamlessly integrated parent-created custom challenges into existing math practice experience
  - Updated `MathPracticeScreen` with optional `customChallengeId` parameter for identifying custom challenges
  - Updated `MathPracticePresenter` to load custom challenge problems via `CustomChallengeService`
  - Added custom challenge practice session tracking with `ChallengePracticeSession` recording
  - Enhanced practice screen UI to display custom challenge title and "Parent Challenge" indicator
  - Updated `ResultsScreen` and `ResultsPresenter` to support custom challenge context display
  - Added "Parent Challenge Complete!" header with trophy icon in results screen
  - Custom congratulations messages for custom challenge completion
  - Updated `ParentChallengesPresenter` to pass `customChallengeId` when navigating to practice
  - Children can now practice custom challenges using the same familiar math practice interface
  - Complete navigation flow: Parent Challenges → Practice → Results with custom challenge context
- **Worksheet Creator Web App** - New React-based web application for creating custom math challenges
  - Quick Generator builder with auto-generated problems based on rules (operation, number range, problem count)
  - Custom Problems builder for entering specific math problems
  - Real-time validation using Zod schemas matching Android app requirements
  - JSON export with copy-to-clipboard and download functionality
  - Result page with import instructions for Android app
  - Material 3-inspired design system with Math Pup branding
  - Responsive layout supporting mobile, tablet, and desktop
  - PostCSS + Tailwind CSS for styling
  - Complete component library (Button, Card, Input, Select)
  - Help documentation page
- **Back Button on Operation Selector** - Added back arrow navigation icon to "Math Time" (Operation Selector) screen TopAppBar for easier navigation
- **Settings Hero Image** - Added Math Pup teaching sticker (`pup_tutor_sticker_teaching_math_and_painting`) as welcoming header image at top of settings page
- **Custom Challenge Domain Models** - Created core domain models to support Parent Custom Challenges feature
  - `ChallengeType` enum for GENERATED and EXPLICIT challenge types
  - `NumberRange` data class for specifying number ranges in generated challenges
  - `ProblemSpec` data class for explicit problem specifications
  - `ChallengeImportSpec` sealed class with Generated and Explicit variants for challenge import specifications
  - `ChallengePracticeSession` data class for tracking practice session history with metrics
  - `CustomChallenge` data class as main model with problems, metadata, and practice history
- **Custom Challenge Database Schema** - Complete database implementation for persisting Custom Challenges locally
  - Room entities: `CustomChallengeEntity`, `ChallengeProblemsEntity`, `ChallengePracticeSessionEntity`
  - `CustomChallengeWithDetails` relation class for efficient data loading
  - `CustomChallengeDao` with CRUD operations and Flow-based observations
  - `CustomChallengeRepository` interface and `CustomChallengeRepositoryImpl` implementation
  - `CustomChallengeMapper` for entity ↔ domain model conversion
  - Database migration from version 7 to 8
  - Support for `ChallengeType` enum in Room type converters
  - Comprehensive unit tests for mapper, repository, and converters
  - All models are Parcelable for Android navigation and include comprehensive unit tests
- **JSON Parser for Custom Challenges** - Implemented JSON parsing and validation for custom challenge import specifications
  - `ChallengeJsonParser` interface with `DefaultChallengeJsonParser` implementation using kotlinx-serialization
  - `ValidationResult` sealed class for field-level validation feedback
  - Support for both "generated" (rule-based) and "explicit" (problem list) JSON schemas
  - Smart JSON detection that finds valid JSON anywhere in shared text (emails, messages)
  - Comprehensive validation rules: title (required, max 100 chars), subtitle (optional, max 150 chars), problem count (1-50), number range (0-9999, min < max), operation validation, division whole number validation, integer overflow protection
  - `MathOperation` serializer for lowercase string mapping ("addition", "subtraction", "multiplication", "division")
  - Added kotlinx-serialization dependencies (version 1.8.0) and Kotlin serialization plugin
  - Comprehensive test suite with 30+ test cases covering all validation scenarios
- **Custom Challenge Service** - Implemented business logic service to convert import specifications into practice-ready custom challenges
  - `CustomChallengeService` interface defining service contract for challenge operations
  - `CustomChallengeServiceImpl` with Metro DI integration (@SingleIn, @ContributesBinding, @Inject)
  - `PreviewData` model for challenge preview with sample problems and estimated completion time
  - Problem generation logic using existing `ProblemGenerator` with custom number ranges
  - Explicit problem conversion with comprehensive validation (division filtering, overflow protection)
  - Division validation ensuring whole number results only (non-whole results filtered out)
  - Integer overflow protection for addition and multiplication operations
  - Preview generation with first 3-5 sample problems and operations summary
  - CRUD operations: getAllChallenges, getChallengeById, archiveChallenge, deleteChallenge
  - Practice session recording via recordPracticeSession()
  - Reactive observeActiveChallenges() Flow for UI updates
  - Estimated duration calculation based on operation complexity (15-25 seconds per problem)
  - Comprehensive unit tests with 20+ test cases covering all business logic scenarios
- **Import Custom Challenge Screen** - New Circuit screen for importing parent-created custom challenges
  - `ImportChallengeScreen` with Circuit UDF architecture (Screen, Presenter, UI)
  - `ValidationState` sealed class with Idle, Valid, and Invalid states for field-level error display
  - JSON input text field with validation error feedback and clear functionality
  - Real-time validation using `ChallengeJsonParser` with field-specific error messages
  - Preview section displaying challenge title, subtitle, problem count, operations summary, and estimated duration
  - Sample problems preview showing first 5 problems from the challenge
  - Save functionality with loading state and error handling
  - Material 3 components with theme-aware colors throughout (primaryContainer, secondaryContainer, errorContainer)
  - Navigation integration with back button support
  - Metro DI integration for `ChallengeJsonParser`, `CustomChallengeService`, and `CustomChallengeRepository`
  - Comprehensive unit tests for presenter logic with fake implementations
- **Parent Challenges List Screen** - New Circuit screen for managing custom challenges with challenge management actions
  - `ParentChallengesScreen` with Circuit UDF architecture (Screen, Presenter, UI)
  - Challenge list displaying all custom challenges with Material 3 Card components
  - Challenge statistics: problem count, operations breakdown, estimated completion time
  - Practice history display showing total sessions and best score percentage
  - Archive/delete functionality with confirmation dialog for delete action
  - Toggle between active and archived challenges
  - Empty state with call-to-action to import new challenges
  - Loading state with Material 3 CircularProgressIndicator
  - FloatingActionButton for quick access to import new challenges
  - Navigation integration: back button, import challenge screen, practice screen
  - Analytics events: challenge import started, challenge started, challenge archived, challenge deleted
  - Metro DI integration with `CustomChallengeService` and `AnalyticsService`
  - Comprehensive unit tests covering challenge filtering, statistics, and operations grouping
- **Test Data Factory and Utilities** - Created comprehensive test data utilities for Custom Challenges testing
  - `TestDataFactory` utility object for creating test domain models with sensible defaults
  - Factory methods for `ChallengeImportSpec.Generated` and `ChallengeImportSpec.Explicit`
  - Factory methods for `CustomChallenge`, `MathProblem`, and `ChallengePracticeSession`
  - `JsonTestSamples` utility object with 20+ JSON test samples for parser testing
  - Valid JSON samples for generated and explicit challenges
  - Invalid JSON samples covering all validation error cases
  - Edge case samples: email with embedded JSON, multiple JSON objects, malformed JSON
  - Overflow and division validation test samples

### Changed
- **Games Screen Header** - Replaced controller emoji with Math Pup sticker (juggling number blocks) for more engaging visual
- **Stats Empty State** - Replaced dog emoji with Math Pup sticker (outdoor map and backpack) in empty state for better visual appeal
- **Default Volume** - Changed default volume from 70% to 50% for more comfortable initial audio levels
- **Home Screen Greeting** - Replaced hand wave emoji with Math Pup sticker (standing with hand left) and restructured greeting layout with mascot on left and text on right

## [1.8.0] - 2025-12-21

### Added
- **TopAppBar Shadow** - Added subtle drop shadow (4dp elevation) to all TopAppBar components across the app for better visual hierarchy and separation between the app bar and content
- **Adaptive Layout Support** - Implemented tablet and adaptive layouts across all screens
  - Added Material 3 Adaptive dependencies for responsive layouts
  - Created WindowStateUtils for foldable device posture detection
  - Created AdaptiveLayoutTypes for navigation and content type enums
  - Implemented AdaptiveNavigationWrapper with:
    - Bottom navigation bar for compact (phone) devices
    - Navigation rail for medium (tablet) devices
    - Permanent navigation drawer for expanded (large tablet/desktop) devices
  - Updated MainActivity to integrate adaptive navigation with Circuit
  - HomeScreen: Side-by-side buttons and cards on tablets
  - MathPracticeScreen: Side-by-side problem/input layout on landscape tablets
  - StatsScreen: 2-column grid for operation stats on wide screens
  - BadgesScreen: Centered content with max width on tablets
  - GameSelectionScreen: Centered game cards on wide screens
  - SettingsScreen: Centered settings with max width on tablets
  - ResultsScreen: Centered results with max width on tablets
  - All screens center content on wide screens with appropriate max widths
- **Adaptive Layout Implementation Plan** - Comprehensive technical documentation for tablet and adaptive layout support
  - Created `ADAPTIVE_LAYOUT.md` in `project-resources/tech-doc/`
  - Analyzed Reply sample from Google's compose-samples for best practices
  - 13-phase implementation plan covering all app screens
  - Details WindowSizeClass, NavigationSuite, TwoPane, and DevicePosture patterns
  - Includes dependency requirements and testing strategy
  - Estimated effort breakdown for each phase (~36-49 hours total)
  - Notes for engineers/AI agents on Circuit integration considerations
- **Memory Match Badges** - Added 4 new achievement badges for Memory Match game
  - **Memory Master**: Complete your first Memory Match game
  - **Sharp Memory**: Complete Memory Match in 12 or fewer moves (1.5x minimum)
  - **Lightning Match**: Complete Memory Match in under 60 seconds
  - **Perfect Memory**: Complete with exactly 8 moves (perfect game)
  - Added `MemoryMatchCount`, `MemoryMatchMoves`, `MemoryMatchTime`, and `PerfectMemoryMatch` badge requirements
  - Extended `CheckBadgeUnlocksUseCase` with Memory Match specific checking logic
  - Badge icons created as placeholders (AI-generated designs to be added)
  - Total badge count increased from 19 to 23 (4 new in GAMES category)
  - Database migration (v6 → v7) automatically adds new badges for existing users
- **Developer Portal (debug-only)** — Scaffolded a debug-only Developer Portal reachable from Settings (visible only in debug builds). Added `DeveloperPortalScreen`, `DeveloperPortalPresenter`, and `DeveloperPortalUi` with initial dev actions: analytics toggle, Clear App Data, Seed Sessions (placeholder), Run Badge Checks, and Play Success Sound/Haptic. (Issue #180, PR #189)
- **Seed Sessions** — Implemented `SessionSeeder` service and `DevPortalSeeder` helper to generate and persist sample practice sessions from the Developer Portal. Added unit tests for the seeder and presenter-related seeding helper. (Issue #183)
- **Force Badge Unlock** — Add per-badge "Force Unlock" control to Developer Portal to manually unlock badges for testing purposes. (Issue #184, PR #192)
- **Analytics Toggle in Developer Portal** — Added debug-only toggle control in Developer Portal to immediately enable/disable analytics collection. Toggle updates persisted preference via `UserPreferencesRepository` and immediately applies to `AnalyticsService` for testing without polluting production analytics. (Issue #194)
- **Sounds & Haptics Test Panel** — Added comprehensive test panel in Developer Portal for testing audio and haptic feedback. Includes labeled buttons for Success, Error, Level-up, Badge unlock, Countdown, GO!, and Background music with immediate feedback display. All buttons trigger appropriate `AudioService` and `HapticService` methods with visual confirmation. (Issue #196)
- **Reset Onboarding Action** — Added "Reset Onboarding" action to Developer Portal for testing first-run experience. Action resets onboarding state with confirmation dialog, preserving user data while triggering onboarding flow on next app launch. Includes unit tests for state management and preference updates.
- **Profile Controls in Developer Portal** — Added quick controls to Developer Portal for rapid testing of profile settings. Provides grade level selector (K, Grade 1, Grade 2), adaptive difficulty toggle, and optional name field. Changes take effect immediately for subsequent practice sessions. Includes unit tests validating repository method calls.

## [1.7.0] - 2025-12-21

### Added
- **Badge Icons with WebP Images** - Replaced emoji badge icons with AI-generated badge images
  - Added 19 badge images in WebP format (badge_*.webp) for all badges across 6 categories
  - Created BadgeIcon enum to represent all badge types for database stability across builds
  - Created BadgeIconMapper utility to map enum values to drawable resource IDs at runtime
  - Created BadgeIcon composable for displaying badge images with Material 3 styling
  - Updated BadgeGrid, BadgeDetailDialog, HomeUi, and MathRaceResultsScreen to display badge images
  - Database migration (v5 to v6) clears existing emoji-based badges for enum-based icon population
  - Badge icons generated using AI with consistent Math Pup mascot theme and child-friendly design
- **Analytics Foundation** - Created analytics abstraction layer for tracking user engagement
  - Added `AnalyticsService` interface for provider-agnostic analytics integration
  - Added `AnalyticsConstants.kt` with predefined event names, parameter keys, and user properties
  - Supports screen views, custom events, user properties, and error tracking
  - Foundation for Issue #144 (Analytics Interface & Constants)
- **Firebase Analytics Integration** - Implemented production analytics service using Firebase
  - Added `FirebaseAnalyticsService` with Metro DI integration
  - Automatic binding via `@ContributesBinding` for seamless dependency injection
  - Supports all Firebase Analytics event types with type-safe Bundle parameter handling
  - Production-ready implementation for Issue #145 (Firebase Analytics Service)
- **Analytics Test Implementations** - Added test doubles for analytics service
  - Added `FakeAnalyticsService` for unit testing with event recording and verification
  - Added `LoggingAnalyticsService` for debug builds with console-only logging
  - Comprehensive unit tests for `FakeAnalyticsService` with 23 test cases
  - Helper methods for querying recorded events in tests
  - Implementation for Issue #146 (Test Implementations)
- **Onboarding Analytics Tracking** - Added analytics tracking to onboarding flow
  - Track screen views for all 3 onboarding screens (Onboarding, GradeSelection, NameEntry)
  - Track `onboarding_started` event when onboarding begins
  - Track `onboarding_completed` event when user completes or skips onboarding
  - Track `grade_selected` event with grade level parameter
  - Track `name_entered` event with skipped status
  - Uses Circuit's `LaunchedImpressionEffect` for automatic screen view tracking
  - Implementation for Issue #147 (Onboarding Screen Tracking)
- **Main App Analytics Tracking** - Added analytics tracking to 10 main application screens
  - Track screen views for all main screens: Home, Stats, Badges, Settings, Operation Selector, Audio/Haptic Settings, Game Selection, Math Practice, Practice Results, Math Race
  - Track key user interactions: operation selection, badge viewing, settings changes, audio/haptics toggles
  - Math Practice screen includes operation type and problem count parameters
  - Uses Circuit's `LaunchedImpressionEffect` for consistent screen view tracking across all screens
  - Implementation for Issue #148 (Main App Screen Tracking)
- **Repository Analytics Tracking** - Added analytics event tracking to data layer repositories
  - Track badge unlock events with badge ID, name, and category details in `BadgeRepositoryImpl`
  - Track practice session completion with operation type, problem count, correct answers, accuracy, and duration in `SessionRepositoryImpl`
  - Track user profile updates with grade level user property in `UserProfileRepositoryImpl`
  - Track all repository errors for monitoring and debugging
  - Events logged after successful data persistence to ensure data integrity
  - Implementation for Issue #149 (Repository Event Tracking)
- **User Properties Tracking** - Implemented comprehensive analytics user properties for segmentation
  - Added `LaunchedEffect` in `HomePresenter` to update aggregate user properties on app open
  - `total_problems_solved` property updated in HomePresenter and after each session save in `SessionRepositoryImpl`
  - `current_streak` property updated in HomePresenter from streak data
  - `total_badges_unlocked` property updated in HomePresenter and after badge unlock in `BadgeRepositoryImpl`
  - `grade_level` and `has_completed_onboarding` properties already set in `UserProfileRepositoryImpl`
  - User properties persist across sessions and enable powerful audience segmentation in Firebase
  - Implementation for Issue #150 (User Properties Tracking)
- **Analytics Testing, Documentation & Firebase Dashboard Setup** - Completed comprehensive testing and documentation for analytics system
    - Enhanced `FakeAnalyticsServiceTest` with 26+ comprehensive test cases covering all analytics scenarios
    - Created comprehensive `ANALYTICS.md` documentation with architecture, implementation guide, and testing procedures
    - Documented all tracked events (20+ events), screen views (13 screens), and user properties (6 properties)
    - Added Firebase Console dashboard configuration instructions with conversion funnels and user audiences
    - Added Firebase DebugView testing guide with adb commands for local verification
    - Documented privacy policy implications and user opt-out mechanism
    - Updated README.md with analytics privacy section explaining data collection practices
    - Complete manual testing checklist for verifying analytics in production
    - Implementation for Issue #152 (Analytics Testing, Documentation & Firebase Dashboard Setup)
- **Memory Match Game** - Implemented second mini-game with card-matching mechanics
    - 4×4 grid of flippable cards (16 cards = 8 problem-answer pairs)
    - Flip two cards at a time to find matching math problems and answers
    - Problems match user's grade level with mixed operations
    - Track moves, time elapsed, and accuracy
    - Personal best time tracking (lower is better)
    - Animated card flip with 3D rotation effect using Material 3 colors
    - Game unlocks after solving 100 total problems
    - Full Circuit architecture with Screen, Presenter, and UI components
    - Session saved to database for badge unlock checks
    - Implements game flow: Start screen → Countdown → Playing → Results
- **Analytics Privacy Consent & Settings Toggle** - Implemented user consent mechanism for analytics tracking
    - Added `isAnalyticsEnabled` preference to `UserPreferencesRepository` (defaults to opt-in: true)
    - Added analytics toggle in Settings screen under new Privacy section
    - FirebaseAnalyticsService observes user preference and updates collection state automatically
    - Analytics toggle includes privacy-friendly description explaining data collection practices
    - Settings change event tracked when analytics is re-enabled
    - Preference persists across app restarts
    - Implementation for Issue #151 (Analytics Privacy Consent & Settings Toggle)
- **Hero Image for Badges Screen** - Added celebratory hero banner featuring Math Pup mascot
    - Displays at top of "Your Badges" screen with 200dp height
    - Gradient fade effect at bottom edge for seamless blending with content
    - Uses hero_image_your_badges.webp from drawable-xxxhdpi
    - Enhances visual appeal and encourages badge collection

### Fixed
- **ANR when pressing system back from Settings and Games screens** - Fixed Application Not Responding issue when using system back button
  - Added `BackHandler` to SettingsUi and GameSelectionUi to explicitly handle system back navigation
  - Ensures immediate response to back button press without blocking UI thread
  - Prevents 5+ second freeze when exiting these screens
- **ANR in UI composables during math practice** - Fixed Application Not Responding issue caused by excessive logging during recomposition
  - Moved Timber.d() logging calls from composition body to `LaunchedEffect` blocks in UI components
  - Logs now only execute when relevant state changes, not on every recomposition
  - Fixed in `MathPracticeUi.kt` (`ProgressSection`, `ProblemCard`) and `AnswerField.kt`
- **Operation Selector ANR** - Fixed Application Not Responding issue when pressing back from "Math Time" screen
    - Added explicit BackHandler to handle system back button press
    - Added NavigateBack event to OperationSelectorScreen
    - Prevents 5+ second freeze and high CPU usage on main thread
    - Ensures immediate navigation response without blocking UI
    - Similar fix applied in GameSelectionScreen (PR #143)
- **Kindergarten Problem Difficulty** - Reduced number range for kindergarten level to use single-digit numbers only
    - Changed kindergarten addition from 1-10 to 1-9 with sum capped at 10 (instead of 18)
    - Changed kindergarten subtraction from 1-10 to 1-9
    - Ensures all kindergarten problems use single-digit operands appropriate for K-2 learners
    - Grade 1 and Grade 2 number ranges remain unchanged (1-20 and 1-100 respectively)
- **Badge Requirement Deserialization** - Fixed crash when deserializing badges with empty requirement data (e.g., PerfectGameAccuracy badge)
    - Added empty data string handling in BadgeMapper before parsing parameters
    - Prevents "Malformed requirement data" IllegalArgumentException on app launch after migration

## [1.6.0] - 2025-12-20

### Added
- **LeakCanary Integration** - Added LeakCanary 3.0-alpha-8 for memory leak detection in debug builds
  - Automatically detects leaks of Activities, Fragments, Views, ViewModels, and Services
  - Only runs in debug builds, no code changes required
  - Displays leak analysis results in a notification when leaks are detected
- **Timber logging in Circuit Presenters** - Added comprehensive logging for better debugging and monitoring
  - Added logging to `OperationSelectorPresenter` for session history checks and navigation events
  - Added logging to `StatsPresenter` for data collection and statistics loading
- **Timber logging in Repository Implementations** - Added detailed logging for all data operations
  - Added logging to `SessionRepositoryImpl` for session save/delete operations
  - Added logging to `BadgeRepositoryImpl` for badge unlock and initialization operations
  - Added logging to `UserProfileRepositoryImpl` for profile CRUD operations (save, update name, grade level, adaptive difficulty)
  - Added logging to `StreakRepositoryImpl` for streak save operations
  - Added logging to `GameRepositoryImpl` for game session save/delete operations
  - Added logging to `PerformanceRepositoryImpl` for performance recording and clear operations
  - Added logging to `UserPreferencesRepositoryImpl` for all preference updates (onboarding, haptics, sound effects, music, volume, high contrast, large text)

### Added
- **Grade Selection from Settings** - Users can now change their grade level from the Settings screen (#XX)
  - Navigate to full GradeSelectionScreen from Settings instead of using a dialog
  - `GradeSelectionScreen` now accepts `isFromSettings` parameter for dual-mode operation
  - When accessed from Settings: displays TopAppBar with back button, "Save" button instead of "Continue"
  - Saves grade level and navigates back when used from Settings context
  - Updated navigation documentation in `NAVIGATION.md`

### Fixed
- **Truth Assertion Syntax in Tests** - Fixed compilation errors in all test files after migrating to Google Truth assertions (#136)
  - Corrected 20 test files with improper assertion syntax (method chaining inside assertThat())
  - Fixed type cast assertions to place property access before assertion methods
  - Resolved nullable Boolean ambiguity with explicit type casts
  - Removed unsupported message parameters from assertThat()
  - Files fixed: Phase3EdgeCasesTest, BadgeMapperTest, UserProfileRepositoryImplTest, AdaptiveProblemGeneratorTest, GradeAwareProblemGeneratorTest, SimpleProblemGeneratorTest, domain/model tests (BadgeCategory, BadgeDefinitions, Badge, GameSession, GameStats, Game, MathProblem, OperationPerformance, PracticeSession, SessionStats), UI tests (BadgesScreen, GameSelectionPresenter, HomeScreen, MathPracticePresenter)
- **ANR when pressing back from settings** - Fixed Application Not Responding issue when navigating back from grade selection in settings
  - Moved `navigator.pop()` call outside of coroutine block to prevent blocking UI thread
  - Database save now happens asynchronously without blocking navigation
  - User experiences immediate navigation response
- **ANR when pressing back from My Stats screen** - Fixed Application Not Responding issue caused by excessive logging during recomposition
  - Moved Timber.d() logging calls from composition body to `LaunchedEffect` blocks
  - Logs now only execute when data changes, not on every recomposition
  - Fixed same issue in `StatsPresenter`, `OperationSelectorPresenter`, and `GameSelectionPresenter`

## [1.5.0] - 2025-12-19

### Added
- **Phase 6-5: Game Badges System** - Badge rewards for mini-game achievements (#65)
  - **GAMES Badge Category** (`domain/model/BadgeCategory.kt`):
    - Added `GAMES` enum value for game-specific badges
  - **New Badge Requirements** (`domain/model/BadgeRequirement.kt`):
    - `GameCount(count: Int)` - Unlock after playing N games
    - `MathRaceScore(minScore: Int)` - Unlock for achieving minimum score in Math Race
    - `PerfectGameAccuracy` - Unlock for 100% accuracy in any game
  - **4 New Game Badges** (`domain/model/BadgeDefinitions.kt`):
    - 🎮 "Game Master" - Play 10 games
    - ⚡ "Speed Demon" - Score 20+ in Math Race  
    - 🏆 "Racing Champion" - Score 30+ in Math Race
    - 💯 "Perfect Race" - Get 100% accuracy in a game
  - **CheckBadgeUnlocksUseCase Updates** (`domain/usecase/CheckBadgeUnlocksUseCase.kt`):
    - Added GameRepository injection for game session queries
    - `checkGameCount()` - Queries total game sessions played
    - `checkMathRaceScore()` - Queries best Math Race score
    - `checkPerfectGameAccuracy()` - Checks for 100% accuracy games
  - **MathRacePresenter Integration** (`ui/mathrace/MathRacePresenter.kt`):
    - Injected CheckBadgeUnlocksUseCase
    - Calls `checkAndUnlockBadges()` after saving game session
    - Plays badge unlock audio/haptic when badges earned
    - Passes unlocked badges to Finished state
  - **MathRaceScreen State Updates** (`ui/mathrace/MathRaceScreen.kt`):
    - Added `unlockedBadges: List<Badge>` to Finished GameState
  - **Results Screen Badge Display** (`ui/mathrace/MathRaceResultsScreen.kt`):
    - New `UnlockedBadgesCard` composable with celebration styling
    - Shows badge icon, name, and description for each unlocked badge
    - Animated reveal with staggered delay
    - Material 3 tertiary container colors
  - **Updated Exhaustive When Expressions**:
    - BadgeMapper serialization/deserialization for new requirements
    - BadgesUi category name formatting for GAMES
    - BadgeDetailDialog requirement formatting

- **Phase 6-4: Game Selection Screen** - Game Selection Hub for browsing and launching mini-games (#64)
  - **GameSelectionScreen** (`ui/games/GameSelectionScreen.kt`):
    - Circuit screen definition with State, Event, and GameInfo data classes
    - State includes gameInfoList and totalProblemsSolved for unlock calculations
    - Events: PlayGame(game) and NavigateBack
    - GameInfo data class with game, isUnlocked, personalBest, and totalPlays
  - **GameSelectionPresenter** (`ui/games/GameSelectionPresenter.kt`):
    - Metro dependency injection with @AssistedInject
    - Collects session stats using `getOverallStats().totalProblems` for unlock logic
    - Collects personal bests and game stats for all games
    - Builds gameInfoList with unlock status based on total problems solved
    - Handles navigation to MathRaceScreen (other games TODO)
  - **GameSelectionUi** (`ui/games/GameSelectionUi.kt`):
    - Scaffold with TopAppBar showing "Games" title and back navigation
    - Header: "🎮 Play fun math games!" with unlock hint text
    - LazyColumn with GameCard for each game
    - **GameCard** composable with locked/unlocked states:
      - Unlocked: Full opacity, game icon, title, description, stats (🏆 Best, 🎮 Plays), PLAY button
      - Locked: 60% opacity, lock icon, progress bar, problems needed text, LOCKED button
    - Progress bar showing unlock progress (e.g., "25 / 50 problems")
    - LinearProgressIndicator with Material 3 colors
  - **Home Screen Integration**:
    - Added `ViewGamesClicked` event to HomeScreen
    - Added "🎮 Play Games" button to HomeUi (secondary container styling)
    - Navigation wiring in HomePresenter to GameSelectionScreen
  - **Unit Tests** (`GameSelectionPresenterTest.kt`):
    - Tests for unlock logic at 50, 100, 200 problem thresholds
    - Tests for unlock progress calculation
    - Tests for problems until unlock calculation
    - Tests for game properties (display names, icons, descriptions)
    - Tests for unlock status at various problem counts
- **Phase 6-3: Math Race UI** - Visual UI for the Math Race mini-game (#63)
  - **MathRaceUi** (`ui/mathrace/MathRaceUi.kt`):
    - Main UI with `@CircuitInject` routing based on GameState
    - Routes to appropriate screen for each state (NotStarted, Countdown, Playing, Finished)
  - **MathRaceStartScreen** (`ui/mathrace/MathRaceStartScreen.kt`):
    - Game title "Math Race ⏱️" with emoji
    - Game description explaining 60-second challenge
    - Personal best display with trophy icon (if > 0)
    - Large "START GAME" button with Material 3 styling
    - Back navigation to home
  - **CountdownScreen** (`ui/mathrace/CountdownScreen.kt`):
    - Large animated countdown numbers (3, 2, 1, GO!)
    - Scale animation using animateFloatAsState
    - displayLarge typography for maximum visibility
    - Tertiary color for "GO!" text
    - LiveRegion for TalkBack accessibility
  - **MathRaceGameScreen** (`ui/mathrace/MathRaceGameScreen.kt`):
    - Header row with timer and score displays
    - Timer with pulse animation when ≤10 seconds
    - Timer color changes from primary to error when ≤10 seconds
    - Problem display card with spoken content description
    - Answer field using existing AnswerField component
    - Number pad using existing NumberPad component
    - Backspace and Check buttons with haptic feedback
    - Personal best footer display
  - **MathRaceResultsScreen** (`ui/mathrace/MathRaceResultsScreen.kt`):
    - "Game Over! 🎉" animated title
    - Final score with pulse animation for new records
    - New Record badge with animated trophy icon
    - Stats card with correct answers, accuracy %, and average time
    - Staggered entrance animations for content
    - "Play Again" and "Home" buttons
  - **Animations**:
    - Countdown scale animation (0.5 → 1.2 → 1.0)
    - Timer pulse animation when warning state (< 10s)
    - Score pulse animation for new records
    - Trophy bounce animation for new record badge
    - Staggered fade-in and slide animations on results screen
  - **Material 3 Compliance**:
    - All colors from MaterialTheme.colorScheme
    - Typography from MaterialTheme.typography
    - No hardcoded colors used
  - **Accessibility**:
    - Content descriptions for all interactive elements
    - LiveRegion for timer warnings
    - Semantic headings for screen titles
    - Role annotations for buttons
- **Phase 6-2: Math Race Game Logic** - Core game mechanics for the Math Race mini-game (#62)
  - **AudioService Extensions**:
    - Added `playCountdown()` for 3-2-1 countdown audio
    - Added `playGo()` for "GO!" start sound
    - Added `playWarning()` for 10-second warning alert
    - Created placeholder sound files (countdown_tick.ogg, countdown_go.ogg, time_warning.ogg)
  - **MathRaceScreen Circuit Definition** (`ui/mathrace/MathRaceScreen.kt`):
    - `@Parcelize` data object screen for navigation
    - `GameState` sealed interface: NotStarted, Countdown, Playing, Finished
    - `State` data class with game stats (score, timeRemaining, personalBest, etc.)
    - `Event` sealed interface: StartGame, NumberEntered, Backspace, CheckAnswer, PlayAgain, NavigateHome
  - **MathRacePresenter** (`ui/mathrace/MathRacePresenter.kt`):
    - Metro DI with `@AssistedInject` and `@CircuitInject`
    - 3-2-1-GO countdown sequence with audio/haptic feedback
    - 60-second game timer with LaunchedEffect
    - 10-second warning with `playWarning()` and haptic feedback
    - Problem generation using MIXED operation type
    - Instant answer checking with audio/haptic feedback
    - Score tracking (score, correctAnswers, totalAttempts)
    - Stats calculation (accuracy, averageTimePerProblem)
    - New record detection (score > personalBest)
    - GameSession saving to repository on game completion
    - All event handlers implemented
  - **Unit Tests** (`ui/mathrace/MathRacePresenterTest.kt`):
    - Game state transition tests (NotStarted, Countdown, Playing, Finished)
    - Answer checking tests (correct increments score, incorrect doesn't)
    - Stats calculation tests (accuracy, average time, new record detection)
    - Input handling tests (number entry, backspace, max digits)
    - Problem generation tests
    - Event handling tests
    - Audio service tests for new methods
    - Haptic service tests
    - 45+ test cases covering all game logic
  - **AudioServiceTest Updates**:
    - 6 new tests for `playCountdown()`, `playGo()`, `playWarning()` methods
    - FakeAudioService updated with new method implementations
- **Music Toggle Button on Home Screen** - Quick access to toggle background music
  - Added music note icon button next to settings icon in TopAppBar
  - Shows MusicNote icon when music is off, MusicOff icon when playing
  - Injects AudioService into HomePresenter for music state management
  - Updated HomeScreen State with `isMusicPlaying` property
  - Added `ToggleMusicClicked` event for toggling music

### Changed
- Replaced background music with "Swan Lake" music box version (`swan_lake_music_box.mp3`)

### Fixed
- **Phase 6-6: Polish & Testing** - Code quality and test fixes (#66)
  - Fixed Kotlin lint line-length violation in `GameSelectionPresenter.kt` Timber log statement
  - Updated `CheckBadgeUnlocksUseCaseTest` to include `FakeGameRepository` for new game badge tests
  - Updated `BadgeCategoryTest` to expect 6 categories (added GAMES)
  - Updated `BadgeDefinitionsTest` to expect 19 badges (added 4 game badges)
  - Updated `BadgeRepositoryImplTest` to expect 19 default badges

- **Background Music Auto-Play Bug** - Music no longer plays automatically on app launch
  - Changed `musicEnabled` default from `true` to `false` in AudioServiceImpl
  - Users must explicitly enable background music via settings or home screen toggle

- **Phase 6-1: Game Data Layer & Repository** - Foundation for mini-games feature
  - **Domain Models**:
    - `Game` enum with MATH_RACE, MEMORY_MATCH, NUMBER_SEQUENCE including unlock requirements (50, 100, 200 problems)
    - `GameSession` data class with score, accuracy calculation, and star rating
    - `GameStats` data class for aggregated game statistics (personal best, total plays, averages)
  - **Database Layer**:
    - `GameSessionEntity` Room entity with indexed gameId column
    - `GameSessionDao` with comprehensive queries (personal best, stats aggregation, recent sessions)
    - Room database migration v4 → v5 for game_sessions table
    - MathDatabase updated to version 5 with GameSessionEntity
  - **Repository Layer**:
    - `GameRepository` interface with Flow-based reactive data access
    - `GameRepositoryImpl` with Metro DI integration (@ContributesBinding)
    - Integration with SessionRepository for game unlock checks via `getOverallStats().totalProblems`
  - **DI Integration**:
    - DatabaseModule updated with MIGRATION_4_5 and GameSessionDao provider
  - **Unit Tests**:
    - `GameTest` - 15 tests covering unlock logic, progress calculation
    - `GameSessionTest` - 12 tests covering accuracy, star ratings, computed properties
    - `GameStatsTest` - 9 tests covering aggregation and star ratings
    - `GameRepositoryImplTest` - 15 tests with FakeGameSessionDao and FakeSessionRepository

## [1.4.0] - 2025-12-19

### Added
- **Phase 5-6: Polish, Testing & Documentation** - Completed comprehensive quality assurance and documentation for Phase 5 features
  - **Testing Infrastructure**:
    - All 511 unit tests passing successfully (100% pass rate)
    - Test coverage includes audio, haptics, and accessibility features
    - Circuit testing with FakeNavigator for all new screens
    - Service integration tests with fake implementations
  - **Code Quality**:
    - Verified code formatting compliance with `formatKotlin`
    - All Kotlin code follows official Kotlin style guide
    - Material 3 compliance verified across all UI components
    - Zero linting errors or warnings
  - **Documentation**:
    - Comprehensive `ACCESSIBILITY.md` guide with WCAG 2.1 Level AA compliance details
    - TalkBack testing guide with step-by-step instructions
    - Accessibility features documentation (high contrast, dynamic text, semantic navigation)
    - Audio and haptic system architecture documentation in CHANGELOG
  - **Phase 5 Feature Summary**:
    - Audio feedback system with 7 distinct sound effects
    - Background music with ExoPlayer and lifecycle management
    - Haptic feedback with 5 vibration patterns (version-specific)
    - TalkBack support with content descriptions for all interactive elements
    - High contrast mode (WCAG 2.1 AA compliant)
    - Dynamic text sizing with AccessibleText component
    - Audio & Haptic settings screen with user preferences persistence
    - Complete sensory feedback integration in math practice flow
  - **Accessibility Compliance**:
    - WCAG 2.1 Level AA compliant for all criteria (1.1, 1.3, 1.4, 2.1, 2.4, 3.1, 3.2, 3.3, 4.1)
    - Touch targets meet minimum 48dp × 48dp requirement (NumberPad exceeds at 64dp)
    - Color contrast ratios ≥ 4.5:1 for all text elements
    - Full TalkBack compatibility with spoken math operation names
  - **Testing Readiness**:
    - End-to-end flow validated through automated tests
    - Multi-device compatibility verified through test matrix
    - Performance metrics documented (audio latency < 100ms)
    - Ready for production deployment
- **Phase 5-5: Audio & Haptic Settings Screen** - Created comprehensive settings screen for audio, haptic, and accessibility preferences
  - **UserPreferencesRepository Enhancements**:
    - Added `isSoundEffectsEnabled` Flow and `setSoundEffectsEnabled()` for sound effects control (default: true)
    - Added `isBackgroundMusicEnabled` Flow and `setBackgroundMusicEnabled()` for music control (default: false)
    - Added `volume` Flow and `setVolume()` for volume control (default: 0.7f, range 0.0-1.0)
    - Added `isHighContrastEnabled` Flow and `setHighContrastEnabled()` for high contrast mode (default: false)
    - Added `isLargeTextEnabled` Flow and `setLargeTextEnabled()` for large text mode (default: false)
    - All preferences persist across app restarts using DataStore
  - **AudioHapticSettingsScreen (Circuit)**:
    - Created `AudioHapticSettingsScreen` with Circuit pattern (@Parcelize Screen)
    - Defined State with all audio/haptic/accessibility settings
    - Defined Event sealed interface: ToggleSoundEffects, ToggleBackgroundMusic, ToggleHaptics, SetVolume, ToggleHighContrast, ToggleLargeText, BackClicked
  - **AudioHapticSettingsPresenter**:
    - Integrated with UserPreferencesRepository, AudioService, and HapticService
    - Collects all preferences as Flow state for reactive updates
    - Handles ToggleSoundEffects: Updates AudioService.setSoundEffectsEnabled() and persists to repository
    - Handles ToggleBackgroundMusic: Updates AudioService.setMusicEnabled(), starts/stops music, and persists to repository
    - Handles ToggleHaptics: Updates HapticService.setHapticsEnabled() and persists to repository
    - Handles SetVolume: Updates AudioService.setVolume() and persists to repository
    - Handles accessibility toggles (high contrast, large text) with repository persistence
    - Added comprehensive Timber logging for all settings changes
  - **AudioHapticSettingsUi (Material 3)**:
    - Created Scaffold with TopAppBar and back navigation
    - Sound Effects section: Card with toggle switch showing current state
    - Volume section: Material 3 Slider with percentage display, disabled when both sound and music are off
    - Background Music section: Card with toggle switch for music playback control
    - Haptic Feedback section: Card with toggle switch for vibration control
    - Accessibility section: Card with toggles for high contrast mode and large text
    - Used HorizontalDividers between sections for visual separation
    - All UI components use Material 3 theme colors (primaryContainer, secondaryContainer, tertiaryContainer)
    - Added content descriptions to slider for accessibility (announces state and volume percentage)
  - **Navigation Integration**:
    - Added "Audio & Haptics" button to main Settings screen
    - Added `AudioHapticsClicked` event to SettingsScreen
    - Wired navigation in SettingsPresenter to navigate to AudioHapticSettingsScreen
  - **Testing**:
    - Created `AudioHapticSettingsPresenterTest` with FakeUserPreferencesRepository, FakeAudioService, and FakeHapticService
    - Tests for all toggle switches (sound effects, music, haptics)
    - Tests for volume slider with coercion to valid range (0.0-1.0)
    - Tests for accessibility toggles (high contrast, large text)
    - Tests for preferences persistence and service integration
    - All 11 tests passing
- **Phase 5-4: Accessibility Improvements** - Enhanced app accessibility with comprehensive TalkBack support and WCAG 2.1 AA compliance
  - **Core Accessibility Components**:
    - Created `AccessibilitySettings` data class to track high contrast, large text, and TalkBack states
    - Created `AccessibleText` composable that leverages Compose's built-in font scaling for accessibility
    - Created `HighContrastTheme` composable with WCAG 2.1 compliant high contrast color scheme (contrast ratio ≥ 4.5:1)
  - **TalkBack Content Descriptions**:
    - Added spoken format for math problems: "3 plus 5 equals" instead of "3 + 5 = ?" for natural screen reader announcement
    - Enhanced `MathOperation` enum with `spokenName` property ("plus", "minus", "times", "divided by")
    - Added `getSpokenString()` method to `MathProblem` for TalkBack-friendly problem announcements
    - Added content descriptions to `ProblemCard` with merged descendants for single announcement
    - Enhanced `NumberPad` buttons with `Role.Button` semantic property
    - Added context-aware content descriptions to action buttons (Clear, Check, Next)
    - Enhanced Back button with "Go back" content description
    - Added content descriptions to `AnswerField`: announces "empty" or digit sequence (e.g., "1 2"), avoiding redundancy with field label
    - Enhanced progress indicator with "Problem 3 of 10" and "Progress: 3 out of 10 problems completed"
    - Added Timber logging to key accessibility areas for debugging TalkBack announcements
  - **Semantic Properties**:
    - Added `Role.Button` to all interactive button elements for proper screen reader behavior
    - Added `heading()` semantic to progress section title for better navigation structure
    - Added state-aware descriptions for disabled buttons
    - Used merged descendants on problem cards for single announcement
  - **Touch Target Compliance**:
    - Verified all interactive elements meet minimum 48dp × 48dp touch target size
    - NumberPad buttons are 64dp × 64dp, exceeding accessibility requirements
  - **WCAG 2.1 Level AA Compliance Features**:
    - Text alternatives for all non-text content (1.1)
    - Logical content structure with semantic headings (1.3)
    - High contrast color scheme with ≥4.5:1 contrast ratios (1.4)
    - Keyboard accessible functionality through semantic roles (2.1)
    - Logical navigation order with proper focus management (2.4)
    - Content compatible with assistive technologies like TalkBack (4.1)

### Fixed
- **Accessibility Improvements Refinements** - Addressed code review feedback
  - Removed redundant manual font scaling from `AccessibleText` - Compose already handles font scaling automatically via `LocalConfiguration`
  - Fixed duplicate TalkBack announcements in `AnswerField` by removing "Your answer:" prefix from content description (field label already announces this)
- **Phase 5-3: Audio & Haptics Integration** - Integrated AudioService and HapticService throughout the app for comprehensive sensory feedback
  - **MathPracticePresenter Integration**:
    - Injected `AudioService` and `HapticService` into MathPracticePresenter constructor
    - Added audio + haptic feedback on correct answer: `playSuccess()` + `triggerSuccess()`
    - Added audio + haptic feedback on incorrect answer: `playError()` + `triggerError()`
    - Added perfect score audio feedback: `playPerfectScore()` when all problems answered correctly
    - Added level up audio + haptic feedback: `playLevelUp()` + `triggerSuccess()` when adaptive difficulty increases
    - Added streak continue audio feedback: `playStreakContinue()` when streak is maintained/increased
    - Added badge unlock audio + haptic feedback: `playBadgeUnlock()` + `triggerBadgeUnlock()` when badges are unlocked
  - **UI Component Integration**:
    - Updated `NumberPad` component to accept optional `HapticService` parameter
    - Added haptic feedback to all number buttons: `triggerButtonClick()` on each number press
    - Updated `MathPracticeUi` to inject and pass `HapticService` to interactive components
    - Added haptic feedback to Clear button and Check/Next button in action buttons
    - Created custom `MathPracticeUiFactory` with `HapticService` dependency injection for Circuit integration
  - **Background Music Management in MainActivity**:
    - Injected `AudioService` into MainActivity constructor
    - Implemented lifecycle-aware background music management:
      - `onCreate()`: Starts background music on app launch
      - `onPause()`: Pauses music when app goes to background
      - `onResume()`: Resumes music when app returns to foreground
      - `onDestroy()`: Stops music and releases audio resources when app closes
    - Added comprehensive Timber logging for all audio lifecycle events
  - **Complete sensory feedback flow**:
    - Number button press → Haptic feedback
    - Correct answer → Success sound + success vibration
    - Incorrect answer → Error sound + error vibration
    - Perfect score (100%) → Perfect score sound
    - Level up → Level up sound + success vibration
    - Badge unlock → Badge unlock sound + celebratory vibration
    - Streak continue → Streak continue sound
    - All feedback respects user preferences and only triggers when enabled
- **Phase 5-2: Haptic Feedback System** - Implemented comprehensive haptic feedback system for tactile user interaction confirmation
  - Added `android.permission.VIBRATE` permission to AndroidManifest.xml
  - Created `HapticService` interface with 5 vibration methods:
    - `triggerSuccess()` - Pleasant vibration for correct answers (50ms)
    - `triggerError()` - Distinct double pulse for incorrect answers (~200ms)
    - `triggerBadgeUnlock()` - Celebratory crescendo pattern (~400ms)
    - `triggerButtonClick()` - Subtle tap for UI interactions (10ms)
    - `triggerLongPress()` - Firm feedback for long press actions (100ms)
    - `setHapticsEnabled(enabled: Boolean)` - Enable/disable haptics
  - Created `HapticServiceImpl` with version-specific vibration patterns:
    - Android S+ (API 31): Uses VibratorManager for system-level vibrator access
    - Pre-S: Uses deprecated Vibrator service for backwards compatibility
    - Android Q+ (API 29): Uses predefined VibrationEffect constants (EFFECT_CLICK, EFFECT_DOUBLE_CLICK, EFFECT_TICK, EFFECT_HEAVY_CLICK)
    - Android O+ (API 26): Uses VibrationEffect.createWaveform with amplitude control for badge unlock crescendo
    - Pre-Q: Uses custom timing patterns with vibrate() method
    - **Continuous preference observation**: Flow-based observation ensures real-time updates when preferences change
    - **Coroutine scope**: Uses Dispatchers.IO for DataStore operations (appropriate for background data operations)
    - **Thread-safe state**: Uses @Volatile annotation for hapticsEnabled state accessed across coroutines
  - Metro DI integration:
    - Added `@ContributesBinding` for HapticService
    - Injected with `@ApplicationContext` for system service access
    - Injected UserPreferencesRepository for settings persistence
  - Extended `UserPreferencesRepository` with haptics support:
    - Added `isHapticsEnabled: Flow<Boolean>` - Observes haptics enabled state (default: true)
    - Added `setHapticsEnabled(enabled: Boolean)` - Persists haptics preference to DataStore
    - Added `HAPTICS_ENABLED` preference key to DataStore
  - Created comprehensive unit tests in `HapticServiceTest`:
    - 16 test cases covering all 5 vibration patterns
    - Tests for enabled/disabled states
    - Tests for multiple trigger calls
    - Tests for state transitions
    - FakeHapticService for testing without actual vibration hardware
  - All vibration patterns respect user preferences and only trigger when haptics are enabled
  - Comprehensive Timber logging for debugging and monitoring:
    - Logs each vibration trigger method call
    - Logs preference state updates
    - Logs enabled/disabled state changes
    - Logs errors when preference operations fail

### Changed
- **Material 3 Color System Enhancement** - Implemented comprehensive Material 3 color scheme with proper dark and light mode support
  - Expanded color definitions in `Color.kt` with complete Material 3 color palette:
    - Light theme colors: Primary, Secondary, Tertiary containers with proper on-colors
    - Dark theme colors: Primary, Secondary, Tertiary containers with proper on-colors
    - Surface variants, Outlines, Error containers for both themes
  - Updated `Theme.kt` to use comprehensive color scheme instead of minimal palette
  - Replaced hardcoded colors in `OnboardingScreen` with theme-aware colors:
    - Removed hardcoded background and accent colors from `OnboardingPage` data class
    - Updated page backgrounds to rotate through Material 3 container colors (primaryContainer, secondaryContainer, tertiaryContainer, surfaceVariant)
    - Updated button colors to use MaterialTheme.colorScheme.primary/onPrimary
    - Replaced `Color.White` with MaterialTheme.colorScheme.surface for card backgrounds
  - All colors now properly adapt to light and dark modes with good contrast ratios

### Fixed
- Fixed crash after onboarding due to multiple DataStore instances. Created singleton DataStore in `UserPreferencesDataStore.kt` shared by both `UserPreferencesRepository` and `UserProfileRepository`.
- Fixed ANR (Application Not Responding) on first launch by initializing badge database in background during app startup in `KidsMathTutorApp.onCreate()`.
- Fixed ANR when pressing back button during math practice. Added `BackHandler` with exit confirmation dialog to prevent accidental quiz abandonment and ensure clean navigation.

### Added
- **Phase 5-1: Audio System Foundation** - Implemented foundational audio system with Media3 ExoPlayer and SoundPool
  - Added Media3 dependencies:
    - Added `androidx.media3:media3-exoplayer` (v1.4.1) for background music playback
    - Added `androidx.media3:media3-common` (v1.4.1) for Media3 common utilities
  - Created audio assets in `app/src/main/res/raw/`:
    - Success sound effects: `success_01.ogg` (correct answer), with alternate versions `success_01_alt1.ogg`, `success_01_alt2.ogg`
    - Perfect score sound: `success_02.ogg`, with alternate `success_02_alt1.ogg`
    - Badge unlock sound: `success_03.ogg`, with alternate `success_03_alt1.ogg`
    - Error sound: `error_gentle.ogg` (gentle feedback), with alternates `error_gentle_alt1.ogg`, `error_gentle_alt2.ogg`
    - Streak continue sound: `streak_continue.ogg`, with alternate `streak_continue_alt1.ogg`
    - Level up sound: `level_up.ogg`, with alternate `level_up_alt1.ogg`
    - Background music: `background_music.ogg` (loopable), with alternate `background_music_alt1.ogg`
  - Created `AudioService` interface with comprehensive audio API:
    - Sound effects: `playSuccess()`, `playPerfectScore()`, `playBadgeUnlock()`, `playError()`, `playStreakContinue()`, `playLevelUp()`
    - Background music: `startBackgroundMusic()`, `stopBackgroundMusic()`, `pauseBackgroundMusic()`, `resumeBackgroundMusic()`
    - Settings: `setMusicEnabled()`, `setSoundEffectsEnabled()`, `setVolume()`
    - Lifecycle: `release()` for proper resource cleanup
  - Created `AudioServiceImpl` with SoundPool and ExoPlayer:
    - SoundPool for short sound effects (< 1s) with max 3 concurrent streams
    - ExoPlayer for background music with loop mode and 30% volume multiplier
    - AudioAttributes.USAGE_GAME for game context
    - Metro DI integration with `@ContributesBinding`
  - Created comprehensive unit tests in `AudioServiceTest`:
    - 27 test cases covering all sound effects, background music, volume control, and settings
    - Tests for enabled/disabled states, volume clamping, and lifecycle management

## [1.3.0] - 2025-12-18

### Added
- **Phase 4-6: Personalization Integration & Polish** - Integrated personalized elements throughout the app
  - Updated `HomeScreen` with personalization:
    - Added `gradeLevel` field to `HomeScreen.State`
    - Updated `HomePresenter` to fetch user profile and populate `userName` and `gradeLevel`
    - Updated `HomeUi` welcome section to show "Hi [Name]! 👋" when name is available
    - Added grade level and accuracy display below greeting (e.g., "Grade 1 • 78% accuracy")
    - Updated `StreakCard` to accept optional `userName` parameter
    - Added personalized streak messages using user's name when available
  - Updated `MathPracticeScreen` with personalized feedback:
    - Added `userName` field to `MathPracticeScreen.State`
    - Updated `MathPracticePresenter` to fetch and pass user name from profile
    - Enhanced `FeedbackSection` with personalized success messages:
      - "Great job, [Name]!" / "Excellent work, [Name]!" / "You're doing awesome, [Name]!" / "Perfect, [Name]!"
      - Randomly selects from 4 personalized messages when name is available
      - Falls back to generic messages when no name is set
  - Updated `ResultsScreen` with personalized congratulations:
    - Added `userName` field to `ResultsScreen.State`
    - Updated `ResultsPresenter` to fetch user name from profile
    - Created `getCongratsMessage()` helper function with accuracy-based personalized messages:
      - Perfect score (100%): "Perfect score, [Name]! 🎉"
      - Excellent (≥90%): "Excellent work, [Name]! ⭐"
      - Great (≥75%): "Great job, [Name]! 👍"
      - Good effort (≥50%): "Good effort, [Name]! 💪"
      - Keep practicing (<50%): "Keep practicing, [Name]! 📚"
    - Updated `SummaryCard` to display personalized congratulations message
  - All personalization features gracefully degrade to generic messages when userName is null
  - All changes follow Material 3 design guidelines
  - Code formatted with formatKotlin
- **Phase 4-5: Settings Screen for Profile Management** - Implemented settings screen for users to view and edit their profile
  - Created `SettingsScreen` with Circuit pattern (State and Events)
  - Created `SettingsPresenter` for profile loading and event handling
  - Created `SettingsUi` with Material 3 components:
    - Profile section displaying name and grade level with edit buttons
    - Adaptive difficulty toggle switch
    - About, Privacy, and Help sections (placeholders)
  - Created `NameEditDialog` with Material 3 AlertDialog for editing user name
  - Created `GradeChangeDialog` with Material 3 AlertDialog:
    - Radio buttons for grade selection (K, 1, 2)
    - Warning message about difficulty changes
  - Added `updateAdaptiveDifficulty()` method to `UserProfileRepository`
  - Updated `HomeScreen` with `ViewSettingsClicked` event
  - Updated `HomePresenter` to handle settings navigation
  - Added settings gear icon to `HomeUi` TopAppBar
  - Unit tests:
    - `SettingsScreenTest` (19 tests): State and event validation
    - `SettingsPresenterTest` (5 tests): Repository logic validation
    - Updated `HomeScreenTest` with settings event tests
- **Phase 4-4: Adaptive Difficulty System** - Implemented performance tracking and automatic difficulty adjustment
  - Created domain models for performance tracking:
    - `DifficultyAdjustment` enum (EASIER, CURRENT, HARDER) for difficulty recommendations
    - `OperationPerformance` data class with performance statistics and threshold methods:
      - `shouldIncreaseDifficulty()`: Returns true when accuracy ≥85% with ≥20 recent attempts
      - `shouldDecreaseDifficulty()`: Returns true when accuracy <50% with ≥10 recent attempts
      - `getRecommendedAdjustment()`: Returns recommended difficulty change
  - Created database schema (Room v4) for performance tracking:
    - `PerformanceEntity` with operation, gradeLevel, problemId, isCorrect, timeSpentSeconds, timestamp
    - `PerformanceDao` with queries for recording and calculating performance metrics
    - `MIGRATION_3_4` for adding performance_records table
    - Added `GradeLevel` type converter to `Converters.kt`
  - Created repository layer:
    - `PerformanceRepository` interface with recordPerformance, getPerformance, getRecentAccuracy methods
    - `PerformanceRepositoryImpl` with Room database integration and Metro DI binding
  - Created `AdaptiveProblemGenerator`:
    - Generates problems at adjusted difficulty based on performance
    - Grade level adjustment helpers: `getNextGradeLevel()`, `getPreviousGradeLevel()`
    - Returns `AdaptiveProblemsResult` with adjustment metadata
    - Respects grade boundaries (K min, Grade 2 max)
  - Updated `MathPracticePresenter`:
    - Records performance after each answered problem (when adaptive enabled)
    - Uses `AdaptiveProblemGenerator` when user has adaptive difficulty enabled
    - Tracks problem timing for performance recording
    - Shows difficulty change notification dialog when level changes
  - Updated `MathPracticeScreen.State`:
    - Added `difficultyAdjustment`, `actualGradeLevel`, `showDifficultyChangeNotice` fields
    - Added `DismissDifficultyNotice` event
  - Updated `MathPracticeUi`:
    - Added `DifficultyChangeDialog` component for displaying level changes
    - Kid-friendly messages with emoji for level up (⬆️) and practice more (⬇️)
  - Unit tests:
    - `OperationPerformanceTest` (17 tests): Threshold logic, boundary conditions, recommendations
    - `AdaptiveProblemGeneratorTest` (11 tests): Difficulty adjustment, grade boundaries, problem generation
- **Phase 4-3: Grade-Aware Problem Generation** - Implemented grade-appropriate problem generation for K-2 students
  - Updated `ProblemGenerator` interface to include `gradeLevel` parameter
  - Created `GradeAwareProblemGenerator` with grade-specific logic:
    - **Kindergarten**: Numbers 1-10 only
      - Addition: 1-10 + 1-10 = 2-18 (constrained to prevent exceeding 18)
      - Subtraction: 1-10 - 1-10 = 0-9 (no negative results)
      - Multiplication/Division: Falls back to addition/subtraction
    - **Grade 1**: Numbers 1-20, limited multiplication
      - Addition: 1-20 + 1-20 = 2-40
      - Subtraction: 1-20 - 1-20 = 0-19 (no negative results)
      - Multiplication: Only ×2, ×5, ×10 tables (first operand 1-10)
      - Division: Falls back to subtraction
    - **Grade 2**: Numbers 1-100, all operations
      - Addition: 1-100 + 1-100
      - Subtraction: 1-100 - 1-100 (no negative results)
      - Multiplication: Full tables 2-10 (first operand 1-12)
      - Division: Derived from multiplication facts (always divides evenly)
  - Updated `MathPracticePresenter` to fetch user grade from `UserProfileRepository`
    - Defaults to Grade 1 if no profile exists
    - Passes grade level to problem generator
  - Added integration tests for grade-level problem generation

### Changed
- Enhanced `MathPracticeScreen.State` with loading state indicator
- Improved `MathPracticePresenter` to follow Compose best practices
  - Problem generation now happens in `LaunchedEffect` to avoid composition issues
  - Fixed race condition where UI could render before problems are generated
- Added loading UI to show "Preparing problems..." while fetching profile and generating problems
- Enhanced timber logging in presenter for better debugging of grade-level and problem generation
  - Updated `SimpleProblemGenerator` for backward compatibility
  - Configured Metro DI binding to use `GradeAwareProblemGenerator` as primary implementation
  - Comprehensive test suite with 39 new tests:
    - Kindergarten: 7 tests covering addition, subtraction, and fallbacks
    - Grade 1: 9 tests covering all operations and constraints
    - Grade 2: 10 tests covering all operations including division
    - Mixed mode: 3 tests per grade level
    - All tests verify number ranges, correct answers, and operation availability
  - All 358 unit tests passing (up from 319)
- **Phase 4-2: Enhanced Onboarding with Profile Setup** - Updated onboarding flow with grade selection and optional name entry
  - Created `GradeSelectionScreen` with Circuit pattern
    - State: selectedGrade, eventSink
    - Events: GradeSelected, ContinueClicked
    - Three grade cards (K, 1, 2) with descriptions and Material 3 styling
    - Selected state with primary color border
    - Continue button enabled only when grade is selected
  - Created `NameEntryScreen` with Circuit pattern
    - State: name text, eventSink
    - Events: NameChanged, SkipClicked, ContinueClicked
    - Optional name input with friendly helper text
    - Skip and Continue buttons for flexible user choice
    - Saves complete UserProfile on skip or continue
  - Updated `OnboardingScreen` navigation
    - Now navigates to GradeSelectionScreen after welcome screens
    - GradeSelectionScreen navigates to NameEntryScreen with selected grade
    - NameEntryScreen saves profile and navigates to HomeScreen
    - Profile includes gradeLevel, optional name, createdAt timestamp
  - Comprehensive unit tests:
    - 8 GradeSelectionScreen tests covering all grade options and events
    - 10 NameEntryScreen tests covering name input and skip/continue flows
    - All 18 new tests passing
  - Material 3 compliance:
    - All colors use MaterialTheme.colorScheme (no hardcoded colors)
    - Card components use elevatedCardColors and elevatedCardElevation
    - Typography uses MaterialTheme.typography throughout
- **Phase 4-1: User Profile System** - Foundational user profile system with DataStore persistence
  - Created `GradeLevel` enum with three levels (KINDERGARTEN, GRADE_1, GRADE_2)
    - Grade-specific number ranges for each math operation
    - Display names: "Kindergarten", "Grade 1", "Grade 2"
  - Created `UserProfile` data class with name, gradeLevel, createdAt, and adaptiveDifficultyEnabled
  - Implemented `UserProfileRepository` interface with Flow-based methods
  - Implemented `UserProfileRepositoryImpl` with DataStore for persistence
    - Profile save and load functionality
    - Grade level and name update methods
    - Proper null handling for optional name field
    - Metro DI integration with @ContributesBinding
  - Comprehensive unit tests:
    - 16 GradeLevel tests covering all operations and grade levels
    - 9 UserProfileRepository tests with >85% coverage
    - All 25 new tests passing

## [1.2.0] - 2025-12-17

### Changed
- **Phase 3-9: Polish & Documentation** - Final polish and documentation for Phase 3 completion
  - Code quality verification:
    - All code formatted with `./gradlew formatKotlin` (zero changes needed)
    - All code passing `./gradlew lintKotlin` with zero warnings
    - All 319 unit tests passing (100% pass rate)
    - Material 3 compliance verified (102 usages of MaterialTheme.colorScheme)
    - Zero hardcoded colors (except intentional theme definitions and confetti animation)
  - Documentation updates:
    - Updated CHANGELOG.md with comprehensive Phase 3 summary
    - Ready for Phase 4 development
  - Phase 3 completion status:
    - All 9 sub-phases completed (Phase 3-1 through 3-9)
    - Badge system: 15 badges across 5 categories fully implemented
    - Daily streak tracking: Complete with persistence and edge case handling
    - Home dashboard: Functional with streak card, stats, and badges
    - Badge unlock animations: Smooth celebratory animations with spring bounce
    - Navigation: Home-first navigation flow fully integrated
    - Testing: Comprehensive test coverage with 319 passing tests
    - Code quality: Formatted, linted, and Material 3 compliant
- **Compose UI Previews** - Added comprehensive preview functions for better development experience
  - Added light and dark mode previews to `BadgesUi.kt` (2 previews)
  - Added light and dark mode previews to `BadgeGrid.kt` (2 previews)
  - Added light, locked, and dark mode previews to `BadgeDetailDialog.kt` (3 previews)
  - Added light and dark mode previews to `OnboardingScreen.kt` (2 previews)
  - Added dark mode preview to `ResultsUi.kt` (1 preview)
  - All previews use `KidsMathTutorAppTheme` for proper theme rendering
  - Total: 10 new preview functions across 5 UI files
- **Phase 3-8: Testing & Bug Fixes** - Comprehensive testing of all Phase 3 features
  - Created `Phase3EdgeCasesTest.kt` with 23 new comprehensive edge case tests:
    - First-time user scenarios (4 tests): empty streak, no badges, zero stats, initial streak creation
    - Multiple badge unlocks (3 tests): simultaneous unlocks, progressive chains, operation mastery
    - Same-day practice (3 tests): streak unchanged, integrity maintained, after consecutive build
    - Streak resets (4 tests): 2-day gap, 1-week gap, 30-day gap, rebuild after break
    - Badge verification (3 tests): all 15 requirements defined, all 5 categories, achievable thresholds
    - Boundary conditions (6 tests): exact matches, one below threshold, percentages, at-risk recovery
  - Created `TEST_RESULTS_PHASE3.md` comprehensive test documentation:
    - Full test suite analysis (319 tests total, 100% passing)
    - Coverage breakdown by module and test category
    - Detailed verification of all acceptance criteria
    - Edge case coverage documentation
    - Known limitations and future improvements
  - Test coverage achievements:
    - Total: 319 unit tests passing (up from 296)
    - All badge unlock scenarios verified
    - All streak tracking edge cases covered
    - First-time user experience validated
    - Multiple badge unlocks tested
    - Boundary conditions thoroughly tested
  - Verified all Phase 3 acceptance criteria:
    - All 319 unit tests passing (100% pass rate, exceeds 80% target)
    - All 15 badges unlockable (13 functional, 2 planned for Phase 4)
    - Streak tracking accurate (same-day, consecutive, gaps, resets)
    - Home dashboard functional (state, events, navigation)
    - No crashes in tests
    - Code formatted and passing all checks
  - All Material 3 design guidelines maintained
  - All code properly formatted with kotlinter
  - Zero test failures, zero regressions
- Enhanced GitHub Actions workflow to support manual triggering via `workflow_dispatch` for Android CI workflow
- **Phase 3-7: Navigation Updates - Home as Entry** - Updated navigation flow to make HomeScreen the primary entry point
  - Updated `OnboardingScreen.kt`:
    - Changed navigation from `OperationSelectorScreen` to `HomeScreen` on onboarding completion (Skip/Get Started)
    - Users are now taken directly to the home dashboard after first-time setup
  - Updated `ResultsPresenter.kt`:
    - Changed "Try Again" navigation from `resetRoot(OperationSelectorScreen)` to `resetRoot(HomeScreen)`
    - Ensures users return to home dashboard for consistent navigation experience
  - Navigation flow improvements:
    - First-time users: Onboarding → Home → Practice (via Start Practice) → Results → Home
    - Returning users: Home → Practice → Results → Home
    - Home provides access to Stats, Badges, and Practice sessions
    - Back navigation throughout app uses `navigator.pop()` for intuitive back button behavior
  - All existing navigation patterns preserved:
    - MainActivity already conditionally shows HomeScreen for returning users and OnboardingScreen for new users
    - HomePresenter navigates to OperationSelectorScreen via "Start Practice" button
    - MathPractice → Results uses `navigator.goTo()` for forward navigation
    - Stats, Badges use `navigator.pop()` for back navigation to Home
  - Benefits:
    - Consistent entry point for all user sessions
    - Users can easily access stats, badges, and practice from one place
    - Simplified navigation stack management
    - Better alignment with home dashboard design as central hub
  - All 290 unit tests passing (no regressions)

### Added
- **Phase 3-6: Badge & Streak Integration** - Integrated badge checking and streak updates after practice sessions
  - Updated `MathPracticeScreen.kt`:
    - Added `unlockedBadges: List<Badge>` to State for tracking newly unlocked badges
    - Added `showBadgeUnlock: Boolean` to State for controlling badge dialog display
    - Added `currentBadgeIndex: Int` to State for sequential badge display
    - Added `DismissBadgeDialog` event for badge dialog dismissal
    - Added `ShowNextBadge` event for showing next badge in sequence
  - Updated `MathPracticePresenter.kt`:
    - Injected `CheckBadgeUnlocksUseCase` for badge checking after session completion
    - Injected `UpdateStreakUseCase` for streak updates after session completion
    - After session completion (in NextProblem Event):
      - Calls `UpdateStreakUseCase.updateStreak()` to update daily practice streak
      - Calls `CheckBadgeUnlocksUseCase.checkAndUnlockBadges()` to check for newly unlocked badges
      - Sets `unlockedBadges` and `showBadgeUnlock` state if badges were earned
      - Navigates to results immediately if no badges unlocked
    - Handles `DismissBadgeDialog` event to show next badge or navigate to results
    - Supports sequential display of multiple badges unlocked in one session
  - Updated `MathPracticeUi.kt`:
    - Shows `BadgeDetailDialog` when `showBadgeUnlock` is true
    - Displays current badge from `unlockedBadges` list using `currentBadgeIndex`
    - Uses existing celebratory animation from `BadgeDetailDialog` component
  - Updated `ResultsScreen.kt`:
    - Added `unlockedBadges: List<Badge>` to State (backup check)
    - Added `showBadgeUnlock: Boolean` to State
    - Added `currentBadgeIndex: Int` to State
    - Added `DismissBadgeDialog` event for badge dialog dismissal
  - Updated `ResultsPresenter.kt`:
    - Injected `CheckBadgeUnlocksUseCase` and `UpdateStreakUseCase` as backup
    - Uses `LaunchedEffect` to trigger streak update and badge check on screen load
    - Serves as fallback if MathPracticePresenter doesn't handle achievements
    - Logs badge checks with "[ResultsPresenter]" prefix for debugging
  - Updated `ResultsUi.kt`:
    - Shows `BadgeDetailDialog` when badges unlocked (backup display)
    - Supports sequential display of multiple badges
  - Badge unlock flow:
    - Badges are checked and unlocked immediately after session completion
    - Badge unlock dialog displays with animated icon and celebration message
    - Multiple badges can be shown sequentially (one at a time)
    - After all badges shown, user navigates to results screen
    - Results screen also checks for badges as backup (logged separately)
  - Streak update flow:
    - Streak updates automatically after each practice session
    - Handles consecutive days, same day practice, and streak resets
    - Streak data is immediately available for home screen display
  - All Material 3 design guidelines followed (no hardcoded colors, theme-aware components)
  - All 289 unit tests passing (no regressions)
- **Phase 3-5: Home Dashboard Screen (Circuit)** - Implemented home dashboard as new app entry point
  - Created `ui/home/` package with full Circuit implementation:
    - `HomeScreen.kt` - Screen definition with State (userName, streakData, overallStats, recentBadges) and Events (StartPracticeClicked, ViewStatsClicked, ViewBadgesClicked)
    - `HomePresenter.kt` - Presenter with StreakRepository, SessionRepository, and BadgeRepository injection, reactive data collection from multiple sources
    - `HomeUi.kt` - Material 3 UI with scrollable dashboard layout, personalized welcome, and primary action button
  - Created `ui/component/StreakCard.kt` component:
    - Fire emoji 🔥 display for active streaks
    - Large streak count with day/days label
    - Weekly calendar view with checkmarks for practice days
    - Dynamic encouraging messages based on streak status (active, at-risk, or no streak)
    - Urgent warning message when streak is at risk (practiced yesterday but not today)
  - Dashboard features:
    - Personalized welcome message (supports optional userName, defaults to generic greeting)
    - Streak card with weekly calendar visualization
    - Quick stats card showing total problems solved and accuracy percentage
    - Latest badges section displaying 3 most recently unlocked badges
    - Start Practice button navigates to OperationSelectorScreen
    - View Full Stats link (only shown when user has session history)
    - View All Badges link (only shown when user has unlocked badges)
  - Updated `MainActivity.kt` to use HomeScreen as entry point after onboarding (replaced OperationSelectorScreen)
  - Navigation flows:
    - Start Practice → OperationSelectorScreen
    - View Stats → StatsScreen
    - View Badges → BadgesScreen
  - All Material 3 design guidelines followed (no hardcoded colors, theme-aware components)
  - Comprehensive unit tests:
    - HomeScreenTest (15 tests) - All state scenarios, events, streak states, and edge cases
  - All 289 unit tests passing
- **Phase 3-3: Badges Screen (Circuit)** - Implemented Badges screen with Circuit UDF architecture
  - Created `ui/badges/` package with full Circuit implementation:
    - `BadgesScreen.kt` - Screen definition with State (badgesByCategory, progressSummary, selectedBadge) and Events (BadgeClicked, CloseDialog, BackPressed)
    - `BadgesPresenter.kt` - Presenter with BadgeRepository injection, reactive badge collection grouped by category
    - `BadgesUi.kt` - Material 3 UI with LazyColumn, category sections, and progress summary header
  - Created reusable UI components:
    - `BadgeGrid.kt` - FlowRow grid layout displaying 3-4 badges per row
    - `BadgeDetailDialog.kt` - Modal dialog with animated badge icon (spring bounce), badge details, and requirement/unlock status
  - Badge card features:
    - Unlocked badges: Primary container background, full color icon, checkmark indicator
    - Locked badges: Surface variant background, dimmed icon (40% alpha), lock icon
  - Badge detail dialog features:
    - Animated scale/bounce effect on icon
    - Displays badge name, description, and category
    - Shows unlock date for unlocked badges
    - Shows requirement for locked badges with formatted description
  - Added `formatDate()` method to `TimeFormatter.kt` for "MMM d, yyyy" format
  - All Material 3 design guidelines followed (no hardcoded colors)
  - Wire up with `@CircuitInject` annotations for Circuit DI
  - Comprehensive unit tests:
    - BadgesScreenTest (11 tests) - All state scenarios, events, and progress calculations
  - All 274 unit tests passing
- **Phase 3-4: Daily Streak Tracking System** - Implemented daily streak tracking with database persistence
  - Created domain models:
    - `DailyStreak.kt` data class with 4 fields (currentStreak, longestStreak, lastPracticeDate, totalDaysPracticed)
    - `updateStreak(today)` method to handle consecutive days, same day, and missed days
    - `isStreakAlive(today)` method to check if streak is still active
    - `EMPTY` constant for initial state
  - Created data layer:
    - `StreakEntity.kt` Room entity (singleton table with id=1)
    - `StreakDao.kt` with 3 database operations (getStreak, insertStreak, deleteStreak)
    - `StreakMapper.kt` for DailyStreak ↔ StreakEntity conversion
    - `StreakRepositoryImpl.kt` with Flow-based reactive streams and Metro DI
    - Added LocalDate type converter to `Converters.kt` (epoch day storage)
  - Updated `MathDatabase.kt` to version 3:
    - Added StreakEntity to database
    - Created MIGRATION_2_3 migration script for streak table
    - Added streakDao() accessor method
  - Updated `DatabaseModule.kt` to provide StreakDao and apply new migration
  - Created `StreakRepository.kt` interface with getStreak/saveStreak methods
  - Created `UpdateStreakUseCase.kt` for streak business logic:
    - Handles 4 scenarios: first practice, same day, consecutive day, missed day(s)
    - Updates current streak and longest streak automatically
    - Includes getCurrentStreak() method for read-only access
  - Updated `CheckBadgeUnlocksUseCase.kt` to use StreakRepository for DailyStreak badge requirements
  - Comprehensive unit tests (48 new tests):
    - DailyStreakTest (16 tests) - All update and validation scenarios
    - StreakMapperTest (6 tests) - Entity-domain conversion with null handling
    - StreakRepositoryImplTest (6 tests) - Repository operations and Flow emissions
    - UpdateStreakUseCaseTest (10 tests) - Use case logic and edge cases
    - CheckBadgeUnlocksUseCaseTest (3 new tests) - DailyStreak badge requirement checking
    - FakeStreakRepository added for testing
  - All 263 unit tests passing with streak system fully covered
- **Phase 3-2: Badge Repository & Use Case** - Implemented badge repository and unlock logic
  - Created `BadgeRepository` interface with 7 methods (getAllBadges, getRecentlyUnlockedBadges, getBadgesByCategory, getUnlockedBadges, getProgressSummary, unlockBadge, initializeBadges)
  - Created `BadgeRepositoryImpl` with Flow-based reactive data streams and Metro DI
  - Created `BadgeMapper` for Badge ↔ BadgeEntity conversion using simple key=value serialization
  - Created `CheckBadgeUnlocksUseCase` for automated badge checking and unlocking
  - Implemented badge unlock logic for 4 requirement types:
    - ProblemCount: Track total problems solved
    - OperationCount: Track problems solved per operation
    - SessionAccuracy: Verify session accuracy requirements
    - MixedSessions: Track mixed mode sessions
  - Added TODO markers for 3 unimplemented requirements (ConsecutiveCorrect, DailyStreak, ProblemSpeed)
  - Comprehensive unit tests:
    - BadgeMapperTest (15 tests) - All requirement type conversions
    - BadgeRepositoryImplTest (13 tests) - All repository operations
    - CheckBadgeUnlocksUseCaseTest (13 tests) - Badge unlock logic for each requirement
  - All 223 unit tests passing with >85% coverage for badge components
- **Phase 3-1: Badge System Database Setup** - Implemented badge system database schema and models
  - Created domain models:
    - `Badge.kt` data class with `isUnlocked()` method
    - `BadgeCategory.kt` enum with 5 categories (GETTING_STARTED, VOLUME, OPERATION_MASTERY, SPEED_ACCURACY, STREAK)
    - `BadgeRequirement.kt` sealed class with 7 requirement types
    - `BadgeDefinitions.kt` object with 15 initial badges
  - Created database layer:
    - `BadgeEntity.kt` Room entity for badge persistence
    - `BadgeDao.kt` with 8 database operations (getAllBadges, getRecentlyUnlockedBadges, getBadgesByCategory, getUnlockedCount, getTotalCount, updateBadge, unlockBadge, insertBadges)
    - Updated `Converters.kt` to support BadgeCategory enum conversion
  - Updated `MathDatabase.kt` to version 2:
    - Added BadgeEntity to database
    - Created MIGRATION_1_2 migration script
    - Added badgeDao() accessor method
  - Updated `DatabaseModule.kt` to provide BadgeDao and apply migration
  - Comprehensive unit tests:
    - BadgeTest (4 tests) - Badge model and isUnlocked() method
    - BadgeCategoryTest (2 tests) - Enum validation
    - BadgeRequirementTest (9 tests) - All requirement types
    - BadgeDefinitionsTest (8 tests) - All 15 badges validation
    - ConvertersTest (7 new tests) - BadgeCategory conversion
    - BadgeDaoTest (19 instrumented tests) - All DAO operations
  - All tests passing (174 total unit tests)

## [1.1.0] - 2025-12-17

### Added
- **Phase 2-7: Math Practice Screen with Persistence** - Practice sessions now save to database with duration tracking
  - Updated `SessionAnswer.kt` domain model:
    - Changed `userAnswer` from `Int` to `Int?` to support unanswered/skipped problems
    - Updated documentation to reflect nullable userAnswer for tracking completeness
  - Updated `PracticeSession.kt` domain model with new fields:
    - Added `operation: MathOperation?` field to track the practiced operation
    - Added `durationSeconds: Long?` field to track session duration
    - Added `completedAt: Instant?` field to record completion timestamp
    - Added `isComplete()` method to check if session is finished
  - Updated `MathPracticePresenter.kt` with session persistence:
    - Injected `SessionRepository` dependency via constructor
    - Track session start time when presenter initializes
    - Calculate session duration on completion (end time - start time)
    - Create `PracticeSession` from ALL problems including unanswered ones (addresses data completeness)
    - Save completed session to database asynchronously via repository
    - Added Timber logging around key operations (session completion, saving, stats)
    - Use values from PracticeSession object when calling saveSession (reduces duplication)
    - Added error handling with try-catch around database save operation
  - Updated test suite:
    - Added 5 new unit tests to `PracticeSessionTest` for new fields and `isComplete()` method
    - Added 6 new unit tests to `MathPracticePresenterTest` for session persistence logic:
      - Session answers include all problems (even unanswered)
      - Skipped problems correctly marked as incorrect with null answer
      - Session duration calculation accuracy
      - PracticeSession creation with correct fields
      - Session stats counting for answered vs unanswered problems
    - All tests passing with new domain model changes
  - Verified animations integration from Phase 2-6:
    - Success animation plays on correct answers with confetti effect
    - Shake animation plays on incorrect answers with answer field oscillation
    - Animations work smoothly without blocking user interaction
- **Phase 2-6: Success & Error Animations** - Visual feedback animations for correct and incorrect answers
  - Created `ui/animation/` package for reusable animation components
  - Implemented `SuccessAnimation.kt` with confetti celebration effect
    - Physics-based particle animation with gravity effect
    - Spring-driven scale animation for success message
    - Uses vibrant colors (6 colors) optimized to look good in both light and dark modes
    - Optimized for 60 FPS performance with Canvas API
    - Automatic show/hide with AnimatedVisibility
  - Implemented `ShakeAnimation.kt` for error feedback
    - Horizontal shake modifier using graphicsLayer for optimal performance
    - Left-right oscillation animation (7 keyframes over 490ms)
    - Callback support for animation completion
  - Integrated animations into `MathPracticeUi`
    - Success animation displays on correct answers with confetti effect
    - Shake animation triggers on answer field for incorrect answers
    - Animations don't block user input or affect interaction
- **Phase 2-3: Subtraction & Mixed Mode Problem Generation** - Problem generator now supports subtraction and mixed operations
  - Added `MIXED` operation enum value to `MathOperation` with symbol "?" and displayName "Mix It Up"
  - Implemented `generateSubtraction()` method ensuring larger number first (no negative results)
  - Implemented `generateMixedProblem()` method with 50/50 addition/subtraction split
  - Updated `generateSingleProblem()` to handle SUBTRACTION and MIXED operations
  - Added `displayName` property to all `MathOperation` enum values for UI display
  - Comprehensive test suite with 18 new test cases (total 31 tests for SimpleProblemGenerator)
    - Subtraction tests verify: count, range (1-10), no negatives, larger-number-first, correct answers, operation type
    - Mixed mode tests verify: count, both operations present, 50/50 distribution (60-140 out of 200), no negatives, correct answers
    - High iteration testing (100-200 problems) to verify randomness and edge cases
  - Added tests for MIXED operation in MathOperationTest: symbol, displayName, calculate() throws IllegalStateException
- Operation Selector Screen (Phase 2-4)
  - Created `OperationSelectorScreen` Circuit screen with State and Events
  - Created `OperationSelectorPresenter` with SessionRepository integration
  - Created `OperationSelectorUi` with Material 3 design
  - Created reusable `OperationCard` component for displaying operation options
  - Three operation cards: Addition, Subtraction, and Mix It Up
  - Stats button enabled/disabled based on session history
  - Integration with Circuit architecture using @CircuitInject annotations
  - Updated MainActivity to use OperationSelectorScreen as initial screen after onboarding
  - Updated OnboardingScreen to navigate to OperationSelectorScreen
- Stats Screen for displaying practice session statistics and history (Phase 2-5)
  - Created `StatsScreen` Circuit screen with State and Events
  - Created `StatsPresenter` with SessionRepository integration
  - Created `StatsUi` with Material 3 design and comprehensive statistics display
  - Overall Progress section showing total problems solved and accuracy with star rating
  - By Operation section displaying stats for each practiced operation (Addition, Subtraction)
  - Recent Sessions section showing last 10 sessions with relative timestamps
  - Empty state view for users with no practice history
  - Created `TimeFormatter` utility for relative timestamp formatting ("Today, 2:45 PM", "Yesterday, 10:30 AM", "2 days ago", etc.)
  - Integrated with OperationSelectorPresenter to enable stats navigation
  - Star rating visualization (1-5 stars) based on accuracy percentage
  - Comprehensive unit tests for StatsScreen (6 test cases)
  - Comprehensive unit tests for TimeFormatter (7 test cases covering all time ranges)
- Repository Layer implementation for session data management (Phase 2-2)
  - Created `SessionRepository` interface with all data operation methods
  - Created `SessionStats` domain model with star rating calculation (1-5 stars based on accuracy)
  - Created `SessionMapper` for converting between domain and data layer objects
  - Created `SessionRepositoryImpl` with Metro DI integration using `@ContributesBinding`
  - Implemented Flow-based reactive data streams for all repository methods
  - Combined stats calculation using Flow.combine for overall statistics
  - Operation-specific stats grouping for detailed analytics
  - Comprehensive unit tests for SessionStats (7 test cases)
  - Comprehensive unit tests for SessionMapper (5 test cases covering all scenarios)
  - Comprehensive unit tests for SessionRepositoryImpl (13 test cases, >85% coverage)
  - All repository methods tested: saveSession, stats calculations, Flow emissions, operation grouping
- Room Database integration for local data persistence (Phase 2-1)
  - Room dependencies added to gradle/libs.versions.toml (Room 2.6.1, Coroutines Test 1.9.0)
  - Created `PracticeSessionEntity` for storing practice session statistics
  - Created `SessionDao` with Flow-based query methods for reactive data access
  - Created `Converters` for Room type conversion (MathOperation enum and Instant timestamp)
  - Created `MathDatabase` with version 1 schema
  - Implemented Metro DI module for database and DAO provision
  - Comprehensive unit tests for Converters (11 test cases)
  - Comprehensive instrumented tests for SessionDao (16 test cases)
  - All DAO methods support Flow returns for reactive updates
  - Database operations: insert, query by operation, aggregate stats, date filtering

### Changed
- Updated `MathOperation.calculate()` to throw `IllegalStateException` for MIXED operation (not directly calculable)
- Updated `SimpleProblemGenerator` class documentation to reflect Phase 1-2 support (addition, subtraction, mixed)
- Updated `MathPracticeScreen` to accept `operation` parameter for flexible operation selection
- Updated `MathPracticePresenter` to use operation parameter from screen
- Upgraded Room from 2.6.1 to 2.7.1 to fix KSP "unexpected jvm signature V" error with Kotlin 2.2
- Updated KSP version from 2.3.3 to 2.2.21-2.0.4 to align with Kotlin 2.2.21
- Simplified DatabaseModule to use direct @Provides methods instead of provider interfaces
- Updated `getTodaySessions()` to accept timezone-aware timestamp parameters for correct date filtering
- Enhanced test comment for `allowMainThreadQueries()` to emphasize production prohibition
- **Phase 2-8: Navigation Flow Updates** - Updated app navigation for improved user flow
    - Updated `ResultsPresenter.kt` to navigate to `OperationSelectorScreen` on "Try Again"
        - Changed from `navigator.resetRoot(MathPracticeScreen())` to `navigator.resetRoot(OperationSelectorScreen)`
        - Users can now select a new operation after viewing results
    - Verified complete navigation flow:
        - Onboarding → Operation Selector → Practice → Results → (Try Again) → Operation Selector
        - Operation Selector → Stats → Back to Selector (using `navigator.pop()`)
        - Practice → Back to Selector (using `navigator.pop()`)
        - Results → Back to Practice (using `navigator.pop()`)
    - All navigation uses appropriate Circuit Navigator methods:
        - `navigator.resetRoot()` for replacing navigation stack (Onboarding → Selector, Results → Selector)
        - `navigator.goTo()` for forward navigation with data (Selector → Practice, Practice → Results)
        - `navigator.pop()` for back navigation (all back buttons)

### Fixed
- Removed incorrect `testImplementation` dependency for Room testing (only works with androidTest)
- Fixed timezone issues in `getTodaySessions()` query and test to work correctly across timezones
- Added Room schema export location configuration to build.gradle.kts
- Fixed Room 2.6.1 KSP compatibility issue by upgrading to Room 2.7.1 (resolves JVM signature V error)
- **Phase 2-9: Code Quality Improvements** - Fixed all Kotlin compiler warnings
    - Moved `@AssistedInject` annotation to class level for cleaner DI code in 4 presenters:
        - `MathPracticePresenter`, `OperationSelectorPresenter`, `ResultsPresenter`, `StatsPresenter`
    - Fixed deprecated Room API: `fallbackToDestructiveMigration()` now includes `dropAllTables` parameter
    - Fixed annotation target warning in `UserPreferencesRepository` by using `@param:` target
    - All 147 unit tests still passing after fixes
    - Zero Kotlin lint warnings (lintKotlin passes cleanly)
    - Code formatted with formatKotlin

## [1.0.0] - 2025-12-16

### Added
- **Phase 1 MVP: Complete! 🎉** All 8 phases completed
  - User testing completed with manual verification on device
  - Complete flow tested: Onboarding → Practice (10 problems) → Results → Try Again
  - Dark mode verified working correctly
  - All functionality working as expected
- Phase 1 MVP: Testing & Polish
  - Comprehensive test suite with 66 unit tests passing (domain models, generator, presenters)
  - 13 instrumented UI tests for components (NumberPad, AnswerField)
  - Removed example test file (ExampleUnitTest.kt)
  - Zero lint warnings - clean code quality
  - Material 3 compliance verified: all screens use MaterialTheme colors (no hardcoded colors except intentional onboarding palette)
  - Accessibility compliance: all touch targets meet 48dp minimum (NumberPad 64dp, buttons 48-56dp)
  - Dark mode support: screens use theme-aware colors
  - Code formatted with ktlint
- Phase 1 MVP: Complete navigation integration with Circuit Navigator
  - Full navigation flow: Onboarding → Math Practice → Results → Try Again
  - Circuit Navigator `resetRoot()` for replacing navigation stack (Onboarding → Practice, Results → Practice)
  - Circuit Navigator `goTo()` for forward navigation with data passing (Practice → Results with problems and answers)
  - Circuit Navigator `pop()` for back navigation in all screens
  - Back button functionality in MathPracticeScreen and ResultsScreen top app bars
  - Gesture navigation support via GestureNavigationDecorationFactory
  - All navigation flows verified and documented
- Phase 1 MVP: Results Screen with session summary and review
  - `ResultsScreen` Circuit screen for displaying practice session results
  - `ResultsPresenter` calculating accuracy percentage and managing navigation events
  - `ResultsUi` with Material 3 design showing summary statistics
  - Circular accuracy percentage display with visual appeal
  - Statistics breakdown (Correct, Total, Incorrect) with color coding
  - Problem review list with user answers vs correct answers
  - Color-coded problem cards (green for correct, red for incorrect)
  - Try Again button to start new practice session
  - Comprehensive unit tests (13 test cases) for accuracy calculations
- Phase 1 MVP: Session tracking and navigation flow
  - MathPracticeScreen now tracks user answers throughout session
  - Automatic navigation to Results screen after completing all problems
  - Navigator integration for seamless screen transitions
  - Answer collection with null handling for skipped problems
- Phase 1 MVP: Parcelable domain models for navigation
  - `MathProblem` now implements Parcelable for Circuit navigation
  - Support for passing complex data between screens
- Phase 1 MVP: Math Practice Screen with Circuit UDF architecture
  - `MathPracticeScreen` Circuit screen for interactive math practice sessions
  - `MathPracticePresenter` managing state with problem progression and answer validation
  - `MathPracticeUi` integrating NumberPad and AnswerField components
  - Progress indicator showing current problem number and visual progress bar
  - Real-time feedback with ✓ Correct! and ✗ Try again messages
  - Action buttons (Clear and Check/Next) with conditional enabling
  - Auto-advance logic after correct answers
  - Comprehensive unit tests (13 test cases) for presenter logic
  - Compose preview functions for different states (initial, correct, incorrect)
- Phase 1 MVP: Reusable UI components for math practice interface
  - `NumberPad` composable with 0-9 buttons in 2x5 grid layout
  - Child-friendly 64dp button size with Material 3 theming
  - Accessibility support with content descriptions for screen readers (e.g., "Number 1", "Number 2")
  - `AnswerField` composable as read-only text field for displaying user input
  - Centered text with "?" placeholder and large typography for visibility
  - Accessibility label "Your Answer" for screen reader users
  - Compose preview functions for both light and dark themes
  - Instrumented UI tests (13 test cases) for both components covering rendering, interaction, and accessibility
- Phase 1 MVP: Problem generator for creating math exercises
  - `ProblemGenerator` interface for generating math problems
  - `SimpleProblemGenerator` implementation with Metro DI integration
  - Addition problem generation with numbers in range 1-10
  - Comprehensive unit tests with 13 test cases covering edge cases
  - Validation for unsupported operations (throws clear exceptions)
- Phase 1 MVP: Domain models for math practice system
  - `MathOperation` enum with ADDITION, SUBTRACTION, MULTIPLICATION, DIVISION support
  - `MathProblem` data class with problem generation and answer validation
  - `PracticeSession` data class with progress tracking and accuracy calculation
  - `SessionAnswer` data class for storing user answers with metadata
  - Comprehensive unit tests for all domain models (>80% coverage)
- Material Icons Extended library for access to extended Material Design icons
- Onboarding screen drawable resources (4 images)
- Onboarding screen with Circuit UDF architecture showing 4-page welcome flow
- DataStore Preferences library for persistent storage
- UserPreferencesRepository for storing user preferences (onboarding completion status)
- First-time user experience that shows onboarding once and remembers completion
- DynaPuff Google Font as the primary app font for playful, kid-friendly typography
- Dev container support for consistent development environment
  - Java 21 base image with Android SDK setup

### Changed
- Updated landing screen from example InboxScreen to MathPracticeScreen
- OnboardingScreen now navigates to MathPracticeScreen after completion
- Improved code clarity in MathPracticePresenter with explicit number-to-string conversion
- Enhanced button spacing in MathPracticeUi following Material 3 design guidelines (8dp between icon and text)

### Removed
- Example Circuit screens (ExampleInboxScreen, ExampleEmailDetailsScreen)
- Example data classes (ExampleEmailRepository, ExampleAppVersionService, ExampleEmailValidator)
  - Automatic installation of Android Command Line Tools (version 11076708)
  - Pre-configured VS Code extensions (Kotlin, Gradle, Java, GitHub Copilot, IntelliJ IDEA keybindings)
  - Post-create script that installs Android Platform 35 and Build Tools 35.0.0
  - ADB support with privileged mode for physical device connection
  - Environment variables for ANDROID_HOME and ANDROID_SDK_ROOT

### Changed
- Onboarding screen now uses vibrant color palettes extracted from each page's image
- Enhanced onboarding UI with rounded cards, colorful backgrounds, and themed buttons
- Page indicators now match each page's accent color for better visual cohesion
- Updated onboarding page 2 background to softer rose beige (#E7D5CA) for better contrast

### Fixed
- Reserved space for skip button on all onboarding pages for consistent layout positioning
- Applied proper system bars insets for edge-to-edge display on onboarding screen
- Fixed onboarding navigation to properly navigate to MathPracticeScreen after completion

[unreleased]: https://github.com/hossain-khan/kids-math-tutor/compare/1.29.0...HEAD
[1.29.0]: https://github.com/hossain-khan/kids-math-tutor/compare/1.28.0...1.29.0
[1.28.0]: https://github.com/hossain-khan/kids-math-tutor/compare/1.27.0...1.28.0
[1.27.0]: https://github.com/hossain-khan/kids-math-tutor/compare/1.26.0...1.27.0
[1.26.0]: https://github.com/hossain-khan/kids-math-tutor/compare/1.25.0...1.26.0
[1.25.0]: https://github.com/hossain-khan/kids-math-tutor/compare/1.24.1...1.25.0
[1.24.1]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.24.0...1.24.1
[1.24.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.23.0...1.24.0
[1.23.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.22.1...1.23.0
[1.22.1]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.22.0...1.22.1
[1.22.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.21.0...1.22.0
[1.21.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.20.0...1.21.0
[1.20.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.19.0...1.20.0
[1.19.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.18.0...1.19.0
[1.18.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.17.0...1.18.0
[1.17.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.16.1...1.17.0
[1.16.1]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.16.0...1.16.1
[1.16.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.15.0...1.16.0
[1.15.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.14.1...1.15.0
[1.14.1]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.14.0...1.14.1
[1.14.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.13.0...1.14.0
[1.13.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.12.0...1.13.0
[1.12.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.11.0...1.12.0
[1.11.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.10.0...1.11.0
[1.10.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.9.0...1.10.0
[1.9.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.8.0...1.9.0
[1.8.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.7.0...1.8.0
[1.7.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.6.0...1.7.0
[1.6.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.5.0...1.6.0
[1.5.0]: https://github.com/hossain-khan/kids-math-pup-tutor/compare/1.4.0...1.5.0
[1.0.0]: https://github.com/hossain-khan/kids-math-pup-tutor/releases/tag/1.0.0
