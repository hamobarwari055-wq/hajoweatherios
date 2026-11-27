# HAJO Weather (iOS 17+, SwiftUI)

This is SOURCE CODE, not an installable app. To get a real HAJOWeather.ipa:

1. Create a GitHub repo, push everything in this folder (keep the .github folder).
2. Actions tab -> "Build HAJO Weather IPA" -> Run workflow.
3. Download the `HAJOWeather-ipa` artifact, unzip it -> HAJOWeather.ipa.
4. Install it with Sideloadly or AltStore (they sign it with your Apple ID).
   An unsigned IPA cannot be installed directly from Files/Safari.

Or on a Mac: `brew install xcodegen && xcodegen generate && open HAJOWeather.xcodeproj`,
pick your Team under Signing & Capabilities, and Run on your iPhone.
