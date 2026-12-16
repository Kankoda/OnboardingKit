# Release notes

[OnboardingKit](https://github.com/Kankoda/OnboardingKit) honors semantic versioning, with the following strategy:

* Deprecations can happen at any time.
* Deprecations are removed in `major` updates.
* Breaking changes should only occur in `major` updates.
* Breaking changes *can* occur in `minor` and `patch` updates, if the alternative is worse.

Beta version tags are removed after the next minor or major version. 

These release notes only cover the current major version.



## 0.4.7

This version updates `LicenseKit` to 2.4.3.



## 0.4.6

This patch makes `OnboardingWelcomeScreen` match the native iOS design.

### 📺 Screens

* `OnboardingWelcomeScreen` now uses large, bold titles and a primary-colored text on iOS as well.



## 0.4.5

This patch makes `OnboardingWelcomeScreen` match the native macOS design.

### 📺 Screens

* `OnboardingWelcomeScreen` is now leading-aligned on macOS, with large, bold titles and a primary-colored text.
* `OnboardingWelcomeScreen` now places its text in the title stack, right below the titles, on all platforms.
* `OnboardingWelcomeScreenStyle` has new, optional `welcomeTitleColor`, `titleColor` and `textColor` overrides.
* `OnboardingWelcomeScreenStyle` has a new `textSpacing` between the titles and the text.
* `OnboardingWelcomeScreenAlignment` has a new, platform-specific `.standard` alignment.



## 0.4.4

This patch makes USP list item style align icons and texts.



## 0.4.3

This patch makes USP list item style use icon fonts instead of sizes.



## 0.4.1

This patch makes "what's new" items be explicitly marked as viewed.

### 💡 Onboardings

* `Onboarding.WhatsNew` no longer marks items as viewed when it's presented.
* `Onboarding.WhatsNew` is now presented each time it's triggered, until its items are marked as viewed.

### 📺 Screens

* `OnboardingWhatsNewScreen` now marks all items as viewed when it disappears.
* `OnboardingWhatsNewScreen` now keeps listing its items after they're marked as viewed.

### 🐛 Bug Fixes

* `OnboardingWhatsNewScreen` no longer shows an empty list when it's presented by an `Onboarding.WhatsNew`.



## 0.4

This version makes the SDK dynamic, and adds new buttons.

### ✨ Features

* `OnboardingActionButtonGroup` is a new view. 
* `OnboardingNextButton` is a new view. 
* `OnboardingSettingsButton` is a new view. 


## 0.3

This version makes it easier to register a license.

### 🎟️ License

* `OnboardingKitLicenseModifier` is a new view modifier that can be used to register a license.
* `View` has a new `.onboardingKitLicense(...)` extension that calls this modifier in a clean way. 


## 0.2

This renames and polishes some types, and adds a new feature page.

### 💡 Onboardings

* `Onboarding.Sequence` is a new type that presents the next onboarding in a list.
* `Onboarding.tryPresent(after:action:)` now provides the onboarding to the action.

### ➡️ Flows

* `OnboardingPageView` has been renamed to `OnboardingPageFlow`.

### 📺 Screens

* `OnboardingCoverScreen` is a new launch screen with a full-screen background.
* `OnboardingPromoScreen` is a new screen that can promote a feature or an offer.
* `OnboardingWhatsNewScreen` now wraps an `OnboardingWelcomeScreen` by default.
* `OnboardingWelcomeScreen` can be leading-aligned with `.onboardingWelcomeScreenAlignment(.leading)`.

## ✅ USPs

* `OnboardingUspList` can be created with a custom content builder.



## 0.1

This is the first OnboardingKit beta release, to verify that everything works.

This version adds models, views, documentation, etc.
