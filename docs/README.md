# MealBurn legal pages

This folder is ready to publish as a static site. It contains:

- `index.html` — legal landing page
- `privacy.html` — Privacy Policy
- `terms.html` — Terms of Use
- `styles.css` — responsive MealBurn light/dark styling

## Publish with GitHub Pages

1. Push this repository to GitHub.
2. Open **Repository Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose the release branch and the `/docs` folder, then save.

The app is already configured for these URLs:

- Privacy: `https://zxapps1993.github.io/MealBurn/privacy.html`
- Terms: `https://zxapps1993.github.io/MealBurn/terms.html`
- Legal landing page: `https://zxapps1993.github.io/MealBurn/`

The app also shows this text in Settings (`MealBurn/Views/Profile/Model/LegalDocument.swift` in the app repo). Update both together.

Add the Privacy URL to the App Store Connect **Privacy Policy URL** field. Keep the Terms and Apple Standard EULA links accessible inside the app and on any subscription purchase screen.

## Release compliance checklist

The documents disclose the shipped app: Gemini AI (scan and Type) through Firebase AI Logic, Firebase Analytics, Crashlytics and App Check, Open Food Facts, AdMob (banner, native, interstitial and rewarded ads), and MealBurn Pro. Disclosures must always match the shipped binary.

- **Google Gemini:** Use a paid Cloud project for the production Gemini API if meal photos may contain personal data. Google's unpaid-service terms allow product-improvement use and human review. Keep the in-app pre-upload disclosure and consent clear.
- **Open Food Facts:** Register the app's API use, keep a descriptive User-Agent with a working contact, respect current rate limits, attribution, and ODbL terms, and update legacy endpoints when required.
- **Google AdMob:** The app shows Google's consent message (User Messaging Platform) before it requests ads, then the App Tracking Transparency prompt, and adds **Settings > Privacy choices** where a way to change consent is required. The message only appears once a GDPR message is published for the app in AdMob under **Privacy & messaging**; keep it published, and keep the child-directed and under-age settings correct.
- **Ad technology partners:** Disclose the actual partner list selected in AdMob's Privacy & messaging controls. Mediation partners require their own SDK, privacy-manifest, consent, and App Store privacy review.
- **App Store privacy labels:** Update App Store Connect for every data category and purpose used by the final AdMob, consent, analytics, subscription, and AI configuration.
- **Subscriptions:** Show the product name, duration, localized price, renewal terms, Privacy Policy, and Terms of Use before purchase. Implement Restore Purchases and a way to manage subscriptions. Do not request ads for users with an active ad-free entitlement.
- **Apple Health:** Never use HealthKit information for advertising or share it with ad or AI providers. Keep Health permissions granular and optional.
- **Policy updates:** Replace conditional language such as “may use” when a provider is enabled, update the effective date, and have qualified counsel review the final documents for every launch country.

No privacy policy can by itself guarantee App Review approval or prevent a provider suspension. Consent flows, SDK configuration, App Store disclosures, API usage, and the published policy must all agree.
