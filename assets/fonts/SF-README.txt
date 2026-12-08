Apple's SF (San Francisco) font - optional, not bundled.
Apple's license forbids redistributing SF, so the files are not in this repo.
To switch the app's font to SF, download "SF Pro" from https://developer.apple.com/fonts/
(sign in with your Apple ID), then drop the files into this folder with these exact names
(.ttf or .otf both work):
  SF-Regular   -> regular UI and body text
  SF-Medium    -> medium emphasis
  SF-SemiBold  -> semibold emphasis
  SF-Bold      -> bold text and large titles
Rebuild the APK after adding them. Any weight without a file keeps the bundled Inter font.
Clock faces keep their own decorative fonts either way.
