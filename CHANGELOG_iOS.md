# Changelog

## [1.101.65](https://github.com/brave/brave-browser/releases/tag/v1.101.65)

### Web3

 - [Security] Added a warning in Brave Wallet when a site requests approval to manage all NFTs ("setApprovalForAll") in a collection. ([#61924](https://github.com/brave/brave-browser/issues/61924))
 - Fixed Brave Wallet icon sizing in the URL bar for non-English locales. ([#59698](https://github.com/brave/brave-browser/issues/59698))

### General

 - Added "Enable Toolbar Gestures" preference to Settings. ([#62487](https://github.com/brave/brave-browser/issues/62487))
 - Added "Picture in Picture” option to the browser menu. ([#60416](https://github.com/brave/brave-browser/issues/60416))
 - [Security] Disabled autofill on CSP-sandboxed (opaque origin) pages as reported on HackerOne by syarif07. ([#62150](https://github.com/brave/brave-browser/issues/62150))
 - [Security] Removed metadata for staged attached tabs when sharing Leo conversations as reported on HackerOne by givmeinj. ([#61846](https://github.com/brave/brave-browser/issues/61846))
 - [Security] Updated shortcut links to respect Private Browsing Only mode as reported on HackerOne by syarif07. ([#60279](https://github.com/brave/brave-browser/issues/60279))
 - [Security] Fixed navigations from Reader Mode to privileged URLs as reported on HackerOne by miauuu. ([#60256](https://github.com/brave/brave-browser/issues/60256))
 - Updated the "Clear data" button copy in Privacy Hub. ([#61593](https://github.com/brave/brave-browser/issues/61593))
 - Fixed importing News Feed OPML files exported from Brave Desktop on Linux. ([#60131](https://github.com/brave/brave-browser/issues/60131))
 - Fixed saving PDFs created from blobs or createObjectURL. ([#53681](https://github.com/brave/brave-browser/issues/53681))
 - Fixed swipe to go back not working on iPadOS 26 with Stage Manager enabled. ([#47194](https://github.com/brave/brave-browser/issues/47194))
 - Upgraded Chromium to 159.0.8154.59. ([#62427](https://github.com/brave/brave-browser/issues/62427))([Changelog for 159.0.8154.59](https://chromium.googlesource.com/chromium/src/+log/158.0.8127.92..159.0.8154.59?pretty=fuller&n=10000))

## [1.100.61](https://github.com/brave/brave-browser/releases/tag/v1.100.61)

 - [Security] Sanitized Reader Mode language parameters as reported on HackerOne by miauuu. ([#60004](https://github.com/brave/brave-browser/issues/60004))
 - Updated AI Chat models. ([#59884](https://github.com/brave/brave-browser/issues/59884))
 - Improved the "Report a broken site" panel height to see the full page. ([#59891](https://github.com/brave/brave-browser/issues/59891))
 - Fixed New Tab button/icon being misaligned on the bottom toolbar. ([#62209](https://github.com/brave/brave-browser/issues/62209))
 - Fixed grouped content blocker lists not being recompiled immediately. ([#60185](https://github.com/brave/brave-browser/issues/60185))
 - Upgraded Chromium to 158.0.8127.92. ([#62129](https://github.com/brave/brave-browser/issues/62129))([Changelog for 158.0.8127.92](https://chromium.googlesource.com/chromium/src/+log/157.0.8103.79..158.0.8127.92?pretty=fuller&n=10000))

## [1.99.58](https://github.com/brave/brave-browser/releases/tag/v1.99.58)

 - Added QuickView tab support. ([#53565](https://github.com/brave/brave-browser/issues/53565))
 - Added support for Chromium's upstream HTTPS upgrades. ([#58838](https://github.com/brave/brave-browser/issues/58838))
 - Added support for Leo to suggest the user's next prompt. ([#59650](https://github.com/brave/brave-browser/issues/59650))
 - Added support for user-choice tooling in Leo conversation follow-ups. ([#59649](https://github.com/brave/brave-browser/issues/59649))
 - Updated Top Sites and Favorites on the New Tab Page to match Desktop and Android platforms. ([#58980](https://github.com/brave/brave-browser/issues/58980))
 - Updated manual Shred to close tabs in all windows. ([#59918](https://github.com/brave/brave-browser/issues/59918))
 - Updated the dismiss button copy to "Got it" in the "Add to Dock" explainer when launched from "Settings". ([#59732](https://github.com/brave/brave-browser/issues/59732))
 - Fixed a crash when prompt(), alert(), or confirm() was called from an opaque origin. ([#60189](https://github.com/brave/brave-browser/issues/60189))
 - Fixed page translation being triggered by the OS language instead of the app language setting. ([#59642](https://github.com/brave/brave-browser/issues/59642))
 - Upgraded Chromium to 157.0.8103.79. ([#61746](https://github.com/brave/brave-browser/issues/61746))([Changelog for 157.0.8103.79](https://chromium.googlesource.com/chromium/src/+log/156.0.8078.80..157.0.8103.79?pretty=fuller&n=10000))

## [1.98.64](https://github.com/brave/brave-browser/releases/tag/v1.98.64)

 - Added Brave shortcuts to the custom controls area. ([#58091](https://github.com/brave/brave-browser/issues/58091))
 - Added a "New Tab" button to the toolbar for iPad. ([#59312](https://github.com/brave/brave-browser/issues/59312))
 - [Security] Fixed CSP meta tag parsing in Reader Mode as reported on HackerOne by miauuu. ([#59269](https://github.com/brave/brave-browser/issues/59269))
 - Enabled new Shields panel UI by default. ([#59147](https://github.com/brave/brave-browser/issues/59147))
 - Updated Night Mode to exclude WebUI screens. ([#59117](https://github.com/brave/brave-browser/issues/59117))
 - Updated AI Chat models. ([#58477](https://github.com/brave/brave-browser/issues/58477))
 - Fixed automatically closed tabs not being shred when Auto Shred is set to "Site Tabs Closed". ([#59461](https://github.com/brave/brave-browser/issues/59461))
 - Fixed site data not being shred for "Site Tabs Closed” option when terminating the app. ([#59578](https://github.com/brave/brave-browser/issues/59578))
 - Upgraded Chromium to 156.0.8078.80. ([#60306](https://github.com/brave/brave-browser/issues/60306))([Changelog for 156.0.8078.80](https://chromium.googlesource.com/chromium/src/+log/155.0.8059.85..156.0.8078.80?pretty=fuller&n=10000))

## [1.97.60](https://github.com/brave/brave-browser/releases/tag/v1.97.60)

 - Added support for self-service account deletion in Brave Accounts. ([#58719](https://github.com/brave/brave-browser/issues/58719))
 - Added support for background downloads on iOS 26+. ([#58098](https://github.com/brave/brave-browser/issues/58098))
 - [Security] Fixed an XSS vulnerability when using Reader Mode as reported on HackerOne by miauuu. ([#58735](https://github.com/brave/brave-browser/issues/58735))
 - Enabled opening links with open URL params disposition in new tabs. ([#58839](https://github.com/brave/brave-browser/issues/58839))
 - Updated Shields panel UI. ([#56479](https://github.com/brave/brave-browser/issues/56479))
 - Updated New Tab Page (NTP) UI. ([#37214](https://github.com/brave/brave-browser/issues/37214))
 - Fixed downloads not starting when using QuickView. ([#59093](https://github.com/brave/brave-browser/issues/59093))
 - Upgraded Chromium to 155.0.8059.85. ([#59971](https://github.com/brave/brave-browser/issues/59971))([Changelog for 155.0.8059.85](https://chromium.googlesource.com/chromium/src/+log/154.0.8037.98..155.0.8059.85?pretty=fuller&n=10000))

## [1.96.62](https://github.com/brave/brave-browser/releases/tag/v1.96.62)

### Leo

 - Added Leo AI voice input support to homescreen and lockscreen widgets. ([#58183](https://github.com/brave/brave-browser/issues/58183))
 - Added support for rendering mathematical equations in Leo responses. ([#56523](https://github.com/brave/brave-browser/issues/56523))
 
### General

 - Added support for new GPC API on iOS 27. ([#55958](https://github.com/brave/brave-browser/issues/55958))
 - Added variable blur effect to the top of the webview on iOS 26+. ([#58418](https://github.com/brave/brave-browser/issues/58418))
 - [Security] Fixed Private Browsing Only mode being bypassed when opening deep links as reported on HackerOne by syarif07. ([#59400](https://github.com/brave/brave-browser/issues/59400))
 - Removed playlist icon in the URL bar from being displayed on the YouTube homepage. ([#58718](https://github.com/brave/brave-browser/issues/58718))
 - Updated the New Tab Page background to be extended to the screen edges for iOS 26+. ([#58450](https://github.com/brave/brave-browser/issues/58450))
 - Updated filter lists to use full permissions. ([#59112](https://github.com/brave/brave-browser/issues/59112))
 - Fixed Instagram reels not working when forwarded via direct message. ([#54921](https://github.com/brave/brave-browser/issues/54921))
 - Fixed "Site Tabs Closed" being truncated in the shields panel's Shred detail view. ([#58585](https://github.com/brave/brave-browser/issues/58585))
 - Upgraded Chromium to 154.0.8037.98. ([#59587](https://github.com/brave/brave-browser/issues/59587))([Changelog for 154.0.8037.98](https://chromium.googlesource.com/chromium/src/+log/153.0.8010.53..154.0.8037.98?pretty=fuller&n=10000))
 
## [1.95.104](https://github.com/brave/brave-browser/releases/tag/v1.95.104)

### Web3

 - Added Zcash Ironwood migration banner. ([#58493](https://github.com/brave/brave-browser/issues/58493))
 - Fixed spacing for asset loading skeleton on the "Accounts" page. ([#57871](https://github.com/brave/brave-browser/issues/57871))

### Leo

 - Added the ability to share a Leo conversation. ([#56444](https://github.com/brave/brave-browser/issues/56444))
 - Removed 15 word limit when using Leo voice input. ([#57829](https://github.com/brave/brave-browser/issues/57829))

### General

 - Added option to reset the Rewards profile in "Brave Rewards” settings page. ([#40768](https://github.com/brave/brave-browser/issues/40768))
 - Updated tab tray UI. ([#57053](https://github.com/brave/brave-browser/issues/57053))
 - Updated the design of the VPN promo callout in "Settings" menu. ([#57587](https://github.com/brave/brave-browser/issues/57587))
 - Fixed crashes related to the cosmetic filtering tab helper. ([#58967](https://github.com/brave/brave-browser/issues/58967))
 - Fixed regional filter lists not being enabled by default for certain locales. ([#58808](https://github.com/brave/brave-browser/issues/58808))
 - Fixed media being downloaded twice when adding to Playlist. ([#57523](https://github.com/brave/brave-browser/issues/57523))
 - Fixed blank screen being shown when opening the Brave app using CarPlay. ([#55775](https://github.com/brave/brave-browser/issues/55775))
 - Upgraded Chromium to 153.0.8010.53. ([#59125](https://github.com/brave/brave-browser/issues/59125))([Changelog for 153.0.8010.53](https://chromium.googlesource.com/chromium/src/+log/152.0.7977.83..153.0.8010.53?pretty=fuller&n=10000))

## [1.94.122](https://github.com/brave/brave-browser/releases/tag/v1.94.122)

 - [Security] Fixed minibar eliding issue as reported on HackerOne by z3phyrus. ([#57393](https://github.com/brave/brave-browser/issues/57393))
 - [Security] Fixed parsing dir/meta tags in the Reader Mode as reported on HackerOne by nishimunea. ([#58095](https://github.com/brave/brave-browser/issues/58095))
 - Enabled "Find Selection" from page context menu for web views. ([#53391](https://github.com/brave/brave-browser/issues/53391))
 - Updated default AI models in Brave Leo. ([#56011](https://github.com/brave/brave-browser/issues/56011) & [#49879](https://github.com/brave/brave-browser/issues/49879))
 - Updated PopArt alternative icon names. ([#56819](https://github.com/brave/brave-browser/issues/56819))
 - Updated "Manage Passwords" settings UI to match new designs. ([#52212](https://github.com/brave/brave-browser/issues/52212))
 - Fixed issue where VPN support email could not be sent due to email configuration error. ([#55428](https://github.com/brave/brave-browser/issues/55428))
 - Fixed Playlist capture being allowed from non-playable pages which produced permanently broken items. ([#55010](https://github.com/brave/brave-browser/issues/55010))
 - Upgraded Chromium to 152.0.7977.83. ([#58701](https://github.com/brave/brave-browser/issues/58701))([Changelog for 152.0.7977.83](https://chromium.googlesource.com/chromium/src/+log/151.0.7922.137..152.0.7977.83?pretty=fuller&n=10000))

## [1.93.136](https://github.com/brave/brave-browser/releases/tag/v1.93.136)

 - Added QuickView toolbar actions. ([#53568](https://github.com/brave/brave-browser/issues/53568))
 - Enabled implicit playlist caching by default. ([#57582](https://github.com/brave/brave-browser/issues/57582))
 - Enabled Liquid Glass by default on iOS 26. ([#56438](https://github.com/brave/brave-browser/issues/56438))
 - [Security] Improved sanitization of values in Brave Wallet as reported on HackerOne by z3phyrus. ([#57613](https://github.com/brave/brave-browser/issues/57613))
 - Removed opaque toolbar/navigation bar backgrounds. ([#56315](https://github.com/brave/brave-browser/issues/56315))
 - Updated adblock-rust to 0.13.0. ([#57042](https://github.com/brave/brave-browser/issues/57042))
 - Updated "Swap" and "Bridge" token selectors to filter out hidden tokens. ([#56385](https://github.com/brave/brave-browser/issues/56385))
 - Replaced hardcoded colors & fonts in the "Install VPN Profile" screen. ([#56335](https://github.com/brave/brave-browser/issues/56335))
 - Migrated hardcoded color values to Nala values. ([#56194](https://github.com/brave/brave-browser/issues/56194))
 - Fixed YouTube videos not being able to enter fullscreen when "Desktop site" is enabled. ([#57823](https://github.com/brave/brave-browser/issues/57823))
 - Fixed 1Password app SSO login not redirecting back to the 1Password app. ([#57440](https://github.com/brave/brave-browser/issues/57440))
 - Fixed users being unable to log in to Premium search in Private windows. ([#56790](https://github.com/brave/brave-browser/issues/56790))
 - Fixed toolbar in Brave Talk not remaining visible. ([#56524](https://github.com/brave/brave-browser/issues/56524))
 - Fixed the "Add tab" button showing the wrong color in the tabs bar on iPads in private mode. ([#56468](https://github.com/brave/brave-browser/issues/56468))
 - Fixed blocked query parameters not being removed for values like "=". ([#55924](https://github.com/brave/brave-browser/issues/55924))
 - Upgraded Chromium to 151.0.7922.137. ([#58062](https://github.com/brave/brave-browser/issues/58062))([Changelog for 151.0.7922.137](https://chromium.googlesource.com/chromium/src/+log/150.0.7871.186..151.0.7922.137?pretty=fuller&n=10000))

## [1.92.144](https://github.com/brave/brave-browser/releases/tag/v1.92.144)

### Web3

 - Added alert toast notification after account creation. ([#55222](https://github.com/brave/brave-browser/issues/55222))
 - Updated "Native Asset" to be prioritized at the top of the "Select Token" modal. ([#55500](https://github.com/brave/brave-browser/issues/55500))
 - Updated "Import Account" modal UI. ([#55185](https://github.com/brave/brave-browser/issues/55185))
 - Updated "Create Account" modal UI. ([#55180](https://github.com/brave/brave-browser/issues/55180))
 - Updated "Create Account Selector" modal UI. ([#54947](https://github.com/brave/brave-browser/issues/54947))

### Leo

 - Fixed issue where attaching files did not show progress while they were being processed. ([#55694](https://github.com/brave/brave-browser/issues/55694))
 - Fixed task UI displaying each time a tool is used. ([#55382](https://github.com/brave/brave-browser/issues/55382))
 - Fixed focus stealing loop which could occur in certain cases. ([#55319](https://github.com/brave/brave-browser/issues/55319))

### General

 - Implemented cache-first playback for Playlist. ([#56793](https://github.com/brave/brave-browser/issues/56793))
 - [Security] Fixed Content-Security-Policy (CSP) handling when Reader Mode is enabled as reported on HackerOne by nishimunea. ([#56472](https://github.com/brave/brave-browser/issues/56472))
 - [Security] Fixed FaceID lock screen being bypassed for private tabs using deep links as reported on HackerOne by lohigowda. ([#56187](https://github.com/brave/brave-browser/issues/56187))
 - Removed Playlist related toggles from the "Clear Private Data" settings. ([#51414](https://github.com/brave/brave-browser/issues/51414))
 - Improved cosmetic filtering by injecting scriptlets into isolated scopes. ([#56797](https://github.com/brave/brave-browser/issues/56797))
 - Improved visibility of the data shredding animation while using dark mode. ([#54759](https://github.com/brave/brave-browser/issues/54759))﻿
 - Updated Shred to include removing search history when "Shred Removes History" toggle is enabled. ([#55148](https://github.com/brave/brave-browser/issues/55148))
 - Updated Shred settings UI. ([#55004](https://github.com/brave/brave-browser/issues/55004))
 - Updated Manage Passwords settings UI. ([#52211](https://github.com/brave/brave-browser/issues/52211))
 - Fixed Origin feature switch state not being retained when quickly restarting after toggling on/off. ([#56699](https://github.com/brave/brave-browser/issues/56699))
 - Fixed issue when redeeming a promo code on Origin paywall. ([#56702](https://github.com/brave/brave-browser/issues/56702))
 - Fixed webpage alerts not working for restored tabs. ([#55184](https://github.com/brave/brave-browser/issues/55184))
 - Fixed Playlist media being re-downloaded even though it appears as cached. ([#54342](https://github.com/brave/brave-browser/issues/54342))﻿
 - Fixed UI in "Tabs on Other Devices" displaying unwanted elements when tab syncing is already enabled. ([#57046](https://github.com/brave/brave-browser/issues/57046))
 - Upgraded Chromium to 150.0.7871.186. ([#57490](https://github.com/brave/brave-browser/issues/57490))([Changelog for 150.0.7871.186](https://chromium.googlesource.com/chromium/src/+log/149.0.7827.201..150.0.7871.186?pretty=fuller&n=10000))

## [1.91.181](https://github.com/brave/brave-browser/releases/tag/v1.91.181)

- Fixed videos not streaming in Playlist after being added in certain EU regions. ([#56709](https://github.com/brave/brave-browser/issues/56709))
- Fixed Origin setting page not being displayed when loading credentials via "Verify Brave Origin Purchase" flow. ([#56700](https://github.com/brave/brave-browser/issues/56700))
- Upgraded Chromium to 149.0.7827.201. ([#57490](https://github.com/brave/brave-browser/issues/57490))([Changelog for 149.0.7827.201](https://chromium.googlesource.com/chromium/src/+log/149.0.7827.196..149.0.7827.201?pretty=fuller&n=10000))

## [1.91.179](https://github.com/brave/brave-browser/releases/tag/v1.91.179)

### Web3

 - Added "Get Started" section to the "Portfolio" page. ([#54029](https://github.com/brave/brave-browser/issues/54029))
 - Added the ability to view "Asset Distribution" in "Portfolio". ([#54028](https://github.com/brave/brave-browser/issues/54028))

### Leo

 - Fixed crash in Leo when using tools in certain cases. ([#55438](https://github.com/brave/brave-browser/issues/55438))
 - Fixed Leo using the incorrect context for tab history and bookmarks. ([#55736](https://github.com/brave/brave-browser/issues/55736))

### General

 - Added support for Brave Origin. ([#37129](https://github.com/brave/brave-browser/issues/37129))
 - [Security] Fixed address bar URL display issue when redirecting from Safe Browsing interstitial page as reported on HackerOne by b4dc4t. ([#54756](https://github.com/brave/brave-browser/issues/54756))
 - [Security] Fixed origin indicator incorrectly displaying RTL domains as reported on HackerOne by severusstalin. ([#54539](https://github.com/brave/brave-browser/issues/54539))
 - Updated Sync chain device limit to 50. ([#54452](https://github.com/brave/brave-browser/issues/54452))
 - Increased the time range for displaying search history, which prevented history from appearing if no searches were made recently. ([#55837](https://github.com/brave/brave-browser/issues/55837))
 - Fixed issue when linking in-app premium purchase receipt to the Brave account site. ([#56589](https://github.com/brave/brave-browser/issues/56589))
 - Fixed full screen not working properly when in landscape for Playlist media. ([#55984](https://github.com/brave/brave-browser/issues/55984))
 - Fixed layout issue when scrolling webpages with "Find in Page" UI enabled. ([#54973](https://github.com/brave/brave-browser/issues/54973))
 - Upgraded Chromium to 149.0.7827.196. ([#56598](https://github.com/brave/brave-browser/issues/56598))([Changelog for 149.0.7827.196](https://chromium.googlesource.com/chromium/src/+log/148.0.7778.217..149.0.7827.196?pretty=fuller&n=10000))

## [1.90.130](https://github.com/brave/brave-browser/releases/tag/v1.90.130)

 - Removed Playlist offline caching. ([#56276](https://github.com/brave/brave-browser/issues/56276))

## [1.90.129](https://github.com/brave/brave-browser/releases/tag/v1.90.129)

 - Fixed blank screen being shown when launching Brave in certain cases. ([#55815](https://github.com/brave/brave-browser/issues/55815))
 - Upgraded Chromium to 148.0.7778.217. ([#55781](https://github.com/brave/brave-browser/issues/55871))([Changelog for 148.0.7778.217](https://chromium.googlesource.com/chromium/src/+log/148.0.7778.119..148.0.7778.217?pretty=fuller&n=10000))

## [1.90.126](https://github.com/brave/brave-browser/releases/tag/v1.90.126)

### Web3

 - Added new network selection UI in wallet onboarding. ([#37740](https://github.com/brave/brave-browser/issues/37740))
 - Fixed crash when copying private key. ([#55085](https://github.com/brave/brave-browser/issues/55085))
 - Updated buttons in wallet to have rounded corners. ([#54096](https://github.com/brave/brave-browser/issues/54096))

### Leo

 - Added tool support for Bring Your Own Model (BYOM) in Leo. ([#53418](https://github.com/brave/brave-browser/issues/53418))
 - Fixed crash when uploading large images as attachments via photo picker/camera. ([#54938](https://github.com/brave/brave-browser/issues/54938))
 - Fixed crash when pasting an image larger than 1024 x 768 pixels from the clipboard into the chatbox. ([#54936](https://github.com/brave/brave-browser/issues/54936))

### General

 - Added support for Slovenian language. ([#55068](https://github.com/brave/brave-browser/issues/55068))
 - Added a new "regex-path-template" debounce action type. ([#18756](https://github.com/brave/brave-browser/issues/18756))
 - [Security] Fixed XSS vulnerability in Reader Mode as reported on HackerOne by nishimunea. ([#55263](https://github.com/brave/brave-browser/issues/55263))
 - [Security] Fixed lock screen being bypassed when opening Playlist items in a private tab as reported on HackerOne by aaront. ([#54935](https://github.com/brave/brave-browser/issues/54935))
 - Disabled "Favorites" preset on New Tab Page (NTP) and omnibox onboarding for new users. ([#55378](https://github.com/brave/brave-browser/issues/55378))
 - Disabled inline word suggestions when entering code words to join an existing Sync Chain. ([#53872](https://github.com/brave/brave-browser/issues/53872))
 - Updated Shields panel to include the current Auto-Shred level description. ([#53286](https://github.com/brave/brave-browser/issues/53286))
 - Updated "Add a Computer" screen in the Sync Chain flow to include mode selection for both options when adding other devices. ([#53871](https://github.com/brave/brave-browser/issues/53871))
 - Fixed crash when logging into captive portals. ([#55084](https://github.com/brave/brave-browser/issues/55084))
 - Upgraded Chromium to 148.0.7778.179. ([#55653](https://github.com/brave/brave-browser/issues/55653))([Changelog for 148.0.7778.179](https://chromium.googlesource.com/chromium/src/+log/147.0.7727.117..148.0.7778.179?pretty=fuller&n=10000))

## [1.89.144](https://github.com/brave/brave-browser/releases/tag/v1.89.144)

### Web3

 - Added Cardano support. ([#52339](https://github.com/brave/brave-browser/issues/52339))
 - Added "Unshield funds" button on the token menu. ([#53718](https://github.com/brave/brave-browser/issues/53718))
 
### Leo

 - Added "Brave Ocelot" summarization model. ([#52788](https://github.com/brave/brave-browser/issues/52788))
 - Improved Leo performance and responsiveness during periods of high CPU usage. ([#52934](https://github.com/brave/brave-browser/issues/52934))
 - Updated default model list for Brave Leo. ([#52904](https://github.com/brave/brave-browser/issues/52904))
 - Fixed a crash when pasting images into the input field in Leo WebUI. ([#54899](https://github.com/brave/brave-browser/issues/54899))

### General 

 - Added ability to switch user agents via Griffin. ([#52858](https://github.com/brave/brave-browser/issues/52858))
 - Improved logic when hiding server-side 302 redirects. ([#54479](https://github.com/brave/brave-browser/issues/54479))
 - [Security] Fixed origin mismatch when opening link preview page as reported on HackerOne by b4dc4t. ([#53203](https://github.com/brave/brave-browser/issues/53203))
 - Fixed Playlist links opening in normal tabs when "Private Browsing Mode" is enabled. ([#52804](https://github.com/brave/brave-browser/issues/52804))
 - Fixed white bar being shown at the bottom of the page when scrolling with Top Bar mode enabled. ([#54808](https://github.com/brave/brave-browser/issues/54808))
 - Fixed "Force Paste" not working when pasting into elements within iframes. ([#53367](https://github.com/brave/brave-browser/issues/53367))
 - Upgraded Chromium to 147.0.7727.117. ([#54850](https://github.com/brave/brave-browser/issues/54850))([Changelog for 147.0.7727.117](https://chromium.googlesource.com/chromium/src/+log/146.0.7680.164..147.0.7727.117?pretty=fuller&n=10000))

## [1.88.137](https://github.com/brave/brave-browser/releases/tag/v1.88.137)

 - Added WebUI support for Brave Leo. ([#49449](https://github.com/brave/brave-browser/issues/49449))
 - Added the ability to "Bring Your Own Model" (BYOM) to Brave Leo. ([#52290](https://github.com/brave/brave-browser/issues/52290))
 - Added “Site and Shields Settings” toggle switch under “Clear Private Data” section in "Brave Shields & Privacy" settings. ([#50771](https://github.com/brave/brave-browser/issues/50771))
 - Improved session data cleanup to prevent unused session files from accumulating in storage. ([#53506](https://github.com/brave/brave-browser/issues/53506))
 - Updated OS version in user agent to be aligned with Safari browser. ([#51990](https://github.com/brave/brave-browser/issues/51990))
 - Updated DarkReader version for Night Mode. ([#51766](https://github.com/brave/brave-browser/issues/51766))
 - Updated "Recently Closed Tabs" to include tabs that were bulk closed via “Close All Other Tabs” context menu. ([#53157](https://github.com/brave/brave-browser/issues/53157))
 - [Security] Fixed Brave Wallet prompt not showing the correct origin in certain cases as reported on HackerOne by b4dc4t. ([#53105](https://github.com/brave/brave-browser/issues/53105))
 - Fixed URL bar from disappearing when foregrounding the app with “Cross-Fade Animations” accessibility option enabled. ([#53610](https://github.com/brave/brave-browser/issues/53610))
 - Fixed query parameters being shown in URL when using "Copy Clean Link" in certain cases. ([#53481](https://github.com/brave/brave-browser/issues/53481))
 - Upgraded Chromium to 146.0.7680.164. ([#53876](https://github.com/brave/brave-browser/issues/53876))([Changelog for 146.0.7680.164](https://chromium.googlesource.com/chromium/src/+log/145.0.7632.160..146.0.7680.164?pretty=fuller&n=10000))

## [1.87.192](https://github.com/brave/brave-browser/releases/tag/v1.87.192)

 - Improved adblocking. ([#51063](https://github.com/brave/brave-browser/issues/51063))
 - Upgraded Shields. ([#48249](https://github.com/brave/brave-browser/issues/48249)) & ([#46884](https://github.com/brave/brave-browser/issues/46884))
 - Updated "Qwen" model labels and removed "Gemma" and "Deepseek R1" models. ([#51790](https://github.com/brave/brave-browser/issues/51790))
 - Updated text color for the “Close” button in the tab tray when it's disabled in dark mode theme. ([#51764](https://github.com/brave/brave-browser/issues/51764))
 - Updated vCard files to be displayed in the native contact modal instead of being downloaded. ([#51435](https://github.com/brave/brave-browser/issues/51435))
 - [Security] Fixed filenames being incorrectly encoded when displayed in the download prompt as reported on HackerOne by severusstalin. ([#52135](https://github.com/brave/brave-browser/issues/52135))
 - [Security] Fixed prompt for external app launch showing incorrect host in certain cases as reported on HackerOne by b4dc4t. ([#51773](https://github.com/brave/brave-browser/issues/51773))
 - [Security] Fixed incorrect URL being displayed in the context menu when long pressing web links as reported on HackerOne by syarif07. ([#51102](https://github.com/brave/brave-browser/issues/51102))
 - Fixed version comparison logic for upgrading adblock engine resources. ([#52498](https://github.com/brave/brave-browser/issues/52498))
 - Fixed incorrect scriptlet exception filtering for custom filter rules. ([#52464](https://github.com/brave/brave-browser/issues/52464))
 - Fixed browsing mode toggle being visible in "Private Browsing Only" mode. ([#51945](https://github.com/brave/brave-browser/issues/51945))
 - Fixed tab tray not scrolling to the selected tab after switching back from private mode. ([#51363](https://github.com/brave/brave-browser/issues/51363))
 - Fixed Shred button being shown when switching to private mode. ([#51362](https://github.com/brave/brave-browser/issues/51362))
 - Fixed Face ID being bypassed when opening "Open a New Private Tab" via Siri Shortcut from the home screen. ([#51069](https://github.com/brave/brave-browser/issues/51069))
 - Fixed Touch ID being bypassed when selecting "Private New Tab" when long pressing tab button. ([#49650](https://github.com/brave/brave-browser/issues/49650))
 - Upgraded Chromium to 145.0.7632.160. ([#53338](https://github.com/brave/brave-browser/issues/53338))([Changelog for 145.0.7632.160](https://chromium.googlesource.com/chromium/src/+log/144.0.7559.97..145.0.7632.160?pretty=fuller&n=10000))

## [1.86.144](https://github.com/brave/brave-browser/releases/tag/v1.86.144)

 - Implemented the ability to dismiss/close the "Brave Shields & Privacy" settings modal using swiping gesture when accessed from the Brave Shields panel. ([#50774](https://github.com/brave/brave-browser/issues/50774))
 - Added several new premium models in Brave Leo. ([#49218](https://github.com/brave/brave-browser/issues/49218))
 - Added "Auto-Open Keyboard" setting that automatically brings up the keyboard when opening new tabs. ([#50031](https://github.com/brave/brave-browser/issues/50031))
 - Improved cosmetic filtering performance for mutated elements. ([#48517](https://github.com/brave/brave-browser/issues/48517))
 - Updated the tabs in tab tray to be larger when viewed in landscape for iPad users. ([#49081](https://github.com/brave/brave-browser/issues/49081))
 - Fixed Private Tabs being visible in the app switcher when tab tray is opened. ([#52144](https://github.com/brave/brave-browser/issues/52144))
 - Fixed not being able to dismiss the wallet backup modal after other Brave Wallet screens were shown. ([#51270](https://github.com/brave/brave-browser/issues/51270))
 - Fixed QR code camera view from rotating 90 degrees when sync flow is launched in landscape mode. ([#50206](https://github.com/brave/brave-browser/issues/50206))
 - Fixed the share icon opacity in the toolbar during hide transition. ([#50645](https://github.com/brave/brave-browser/issues/50645))
 - Upgraded Chromium to 144.0.7559.97. ([#52147](https://github.com/brave/brave-browser/issues/52147))([Changelog for 144.0.7559.97](https://chromium.googlesource.com/chromium/src/+log/143.0.7499.110..144.0.7559.97?pretty=fuller&n=10000))

## [1.85.116](https://github.com/brave/brave-browser/releases/tag/v1.85.116)

 - Added “Ask Brave” option to the Shortcuts widget and Shortcut button. ([#49773](https://github.com/brave/brave-browser/issues/49773))
 - Added Hindi language support. ([#48578](https://github.com/brave/brave-browser/issues/48578))
 - Added preference in Auto Shred settings to exclude history from being removed when using Shred. ([#49815](https://github.com/brave/brave-browser/issues/49815))
 - Added recently closed tabs to the list of items excluded from Shred by default and enabling the “Shred Removes History” toggle will also remove recently closed tabs when shredding. ([#50460](https://github.com/brave/brave-browser/issues/50460))
 - Added the ability to disable the Playlist via admin policy. ([#49011](https://github.com/brave/brave-browser/issues/49011))
 - Added “Browser not supported” option to the list of categories in the "Report a Broken Site" form. ([#49865](https://github.com/brave/brave-browser/issues/49865))
 - Disabled “Cancel” button while custom filter changes are being saved. ([#49651](https://github.com/brave/brave-browser/issues/49651))
 - Removed “Block Cookie Consent Notices” preference from "Shields & Privacy" settings. ([#50047](https://github.com/brave/brave-browser/issues/50047))
 - Removed “Search Web” from the web context menu options. ([#49623](https://github.com/brave/brave-browser/issues/49623))
 - Updated adblock to version 0.11.1. ([#50641](https://github.com/brave/brave-browser/issues/50641))
 - Updated Guardian SDK to 2.1.1. ([#49108](https://github.com/brave/brave-browser/issues/49108))
 - Fixed "Passwords” sync toggle being disabled when relaunching browser. ([#51284](https://github.com/brave/brave-browser/issues/51284))
 - Fixed UI issue when opening new regular tab outside of Brave while in private browsing mode. ([#45820](https://github.com/brave/brave-browser/issues/45820))
 - Fixed per-site Shred setting not being respected when applying Auto Shred globally. ([#46560](https://github.com/brave/brave-browser/issues/46560))
 - Fixed error message displayed in certain cases when connected to EVM accounts in Brave Wallet. ([#51244](https://github.com/brave/brave-browser/issues/51244))
 - Fixed scaling and titles for Favorites when selecting “Show More” on NTP. ([#47067](https://github.com/brave/brave-browser/issues/47067))
 - Fixed “Force Paste” option not being displayed in context menu when there's no text selected. ([#49636](https://github.com/brave/brave-browser/issues/49636))
 - Upgraded Chromium to 143.0.7499.110. ([#51374](https://github.com/brave/brave-browser/issues/51374))([Changelog for 143.0.7499.110](https://chromium.googlesource.com/chromium/src/+log/142.0.7444.163..143.0.7499.110?pretty=fuller&n=10000))
 
## [1.84.140](https://github.com/brave/brave-browser/releases/tag/v1.84.140)

 - Added the ability to disable P3A and usage ping via Admin policy. ([#48638](https://github.com/brave/brave-browser/issues/48638))
 - Enabled hamburger menu panel to be lowered using gestures when in landscape orientation. ([#48846](https://github.com/brave/brave-browser/issues/48846))
 - Enabled password syncing by default for new Brave Sync instances. ([#49454](https://github.com/brave/brave-browser/issues/49454))
 - Disabled User Referral Program reporting when "Automatically send daily usage ping to Brave” is toggled off. ([#50268](https://github.com/brave/brave-browser/issues/50268))
 - [Security] Fixed address bar URL being updated after viewing download link preview as reported on HackerOne by b4dc4t. ([#50482](https://github.com/brave/brave-browser/issues/50482))
 - [Security] Fixed download prompt dialog to show the correct host as reported on HackerOne by severusstalin. ([#50341](https://github.com/brave/brave-browser/issues/50341))
 - Updated Safari data importer to use the Chromium implementation. ([#48914](https://github.com/brave/brave-browser/issues/48914))
 - Updated icons in menus to use Nala icons. ([#49078](https://github.com/brave/brave-browser/issues/49078))
 - Updated adblock to version 0.10.3. ([#49347](https://github.com/brave/brave-browser/issues/49347))
 - Fixed an intermittent crash when tapping on the tabs button. ([#45760](https://github.com/brave/brave-browser/issues/45760))
 - Fixed a crash when opening links in Brave using the share extension on iOS 26. ([#50529](https://github.com/brave/brave-browser/issues/50529))
 - Fixed the share sheet action icons being displayed with incorrect aspect ratio. ([#48777](https://github.com/brave/brave-browser/issues/48777))
 - Fixed tab audio leak when background audio is enabled. ([#50566](https://github.com/brave/brave-browser/issues/50566))
 - Fixed the translate button being shown in the URL bar for unsupported websites. ([#50746](https://github.com/brave/brave-browser/issues/50746))
 - Fixed duplicate items being shown when searching bookmarks. ([#48873](https://github.com/brave/brave-browser/issues/48873))
 - Fixed “Manage Website Data” setting tappable area to enable the full row. ([#49562](https://github.com/brave/brave-browser/issues/49562))
 - Upgraded Chromium to 142.0.7444.163. ([#50768](https://github.com/brave/brave-browser/issues/50768))([Changelog for 142.0.7444.163](https://chromium.googlesource.com/chromium/src/+log/141.0.7390.108..142.0.7444.163?pretty=fuller&n=10000))
 
## [1.83.118](https://github.com/brave/brave-browser/releases/tag/v1.83.118)

 - Added a new set of iOS 26 compatible Brave app icons. ([#46799](https://github.com/brave/brave-browser/issues/46799))
 - Added ability to select multiple tabs in the new tab tray. ([#48037](https://github.com/brave/brave-browser/issues/48037))
 - Added the ability to disable the Brave VPN admin policy. ([#48400](https://github.com/brave/brave-browser/issues/48400))
 - Added the ability to disable the Brave News admin policy. ([#48384](https://github.com/brave/brave-browser/issues/48384))
 - Added the ability to disable the Brave Talk admin policy. ([#48352](https://github.com/brave/brave-browser/issues/48352))
 - Added the ability to disable the Rewards admin policy. ([#48318](https://github.com/brave/brave-browser/issues/48318))
 - Added the ability to disable the Brave Leo admin policy. ([#48245](https://github.com/brave/brave-browser/issues/48245))
 - Added the ability to disable the Brave Wallet admin policy. ([#48113](https://github.com/brave/brave-browser/issues/48113))
 - Enabled the search bar to remain fixed at the top when using the new tab tray. ([#49521](https://github.com/brave/brave-browser/issues/49521))
 - Removed from the query string filter one campaign-level parameter and added four potentially user-identifying parameters. ([#47387](https://github.com/brave/brave-browser/issues/47387), [#48226](https://github.com/brave/brave-browser/issues/48226), & [#48228](https://github.com/brave/brave-browser/issues/48228))
 - Removed the "nacl" script previously used as a dependency for audio farbling. ([#48378](https://github.com/brave/brave-browser/issues/48378))
 - Migrated some Brave Shield preferences to content settings. ([#47350](https://github.com/brave/brave-browser/issues/47350))
 - Improved UX when adding a custom filter rule by showing a loading spinner to indicate an “in progress” state. ([#49120](https://github.com/brave/brave-browser/issues/49120))
 - Updated JitsiMeetSDK to version 11.4.0 lite. ([#45417](https://github.com/brave/brave-browser/issues/45417))
 - [Security] Fixed invalid URLs being rendered in Brave Leo as reported on HackerOne by canalun. ([#47906](https://github.com/brave/brave-browser/issues/47906))
 - Fixed the "Find in Page” shortcut not working when using an attached keyboard for iPad. ([#48407](https://github.com/brave/brave-browser/issues/48407))
 - Fixed closed tabs not appearing in "Recently Closed Tabs" list when Reader mode has been enabled. ([#48124](https://github.com/brave/brave-browser/issues/48124))
 - Upgraded Chromium to 141.0.7390.108. ([#50161](https://github.com/brave/brave-browser/issues/50161))([Changelog for 141.0.7390.108](https://chromium.googlesource.com/chromium/src/+log/140.0.7339.213..141.0.7390.108?pretty=fuller&n=10000))

## [1.82.174](https://github.com/brave/brave-browser/releases/tag/v1.82.174)

 - Fixed WebKit crash when compiling content blockers for iOS 26. ([#49722](https://github.com/brave/brave-browser/issues/49722))
 - Fixed a crash involving using the URL bar when playlist items have an invalid duration. ([#49507](https://github.com/brave/brave-browser/issues/49507))
 - Fixed website data not being deleted when using auto-shred on app exit. ([#49464](https://github.com/brave/brave-browser/issues/49464))
 - Upgraded Chromium to 140.0.7339.213. ([#49643](https://github.com/brave/brave-browser/issues/49643))([Changelog for 140.0.7339.213](https://chromium.googlesource.com/chromium/src/+log/140.0.7339.186..140.0.7339.213?pretty=fuller&n=10000))

## [1.82.171](https://github.com/brave/brave-browser/releases/tag/v1.82.171)

 - Implemented modern tab tray UI which can be enabled via brave://flags. ([#47435](https://github.com/brave/brave-browser/issues/47435))
 - Added "Gemma 3 12B" to the list of pre-loaded models. ([#46411](https://github.com/brave/brave-browser/issues/46411))
 - Added customization options for the items in the main menu. ([#47625](https://github.com/brave/brave-browser/issues/47625))
 - Added ability to shred all tabs from the tab tray. ([#47942](https://github.com/brave/brave-browser/issues/47942))
 - Added ability to access private tab related settings from the new tab tray UI. ([#47751](https://github.com/brave/brave-browser/issues/47751))
 - Added an "issue" category dropdown to the webcompat reporter. ([#47507](https://github.com/brave/brave-browser/issues/47507))
 - Enabled Brave Translate feature flag by default. ([#47383](https://github.com/brave/brave-browser/issues/47383))
 - Removed "Llama Vision" from the default model list. ([#47577](https://github.com/brave/brave-browser/issues/47577))
 - Improved syncing tabs to desktop by also including inactive tabs. ([#47054](https://github.com/brave/brave-browser/issues/47054))
 - Improved adblocking. ([#46292](https://github.com/brave/brave-browser/issues/46292), [#46290](https://github.com/brave/brave-browser/issues/46290), & [#46289](https://github.com/brave/brave-browser/issues/46289))
 - Updated the logic for the "Highest Quality Playback” media setting to reduce video quality when using mobile data. ([#47426](https://github.com/brave/brave-browser/issues/47426))
 - [Security] Fixed prompt not displaying the correct URL when using “switch to external application” as reported on HackerOne by severusstalin. ([#47986](https://github.com/brave/brave-browser/issues/47986))
 - [Security] Fixed improper URL handling when using “Open in Brave” from the share sheet as reported on HackerOne by severusstalin. ([#49146](https://github.com/brave/brave-browser/issues/49146))
 - Fixed a crash occurring in Leo in certain cases. ([#48304](https://github.com/brave/brave-browser/issues/48304))
 - Fixed a crash when removing a custom URL filter list. ([#49277](https://github.com/brave/brave-browser/issues/49277))
 - Fixed shuffle preference not persisting after disconnecting and then reconnecting to CarPlay. ([#46631](https://github.com/brave/brave-browser/issues/46631))
 - Fixed debouncing not working as expected with Chromium Web Embedder enabled. ([#48763](https://github.com/brave/brave-browser/issues/48763))
 - Fixed query parameters not being stripped from URL when using "Copy Clean Link”. ([#48601](https://github.com/brave/brave-browser/issues/48601))
 - Fixed NTT not being shown after clearing ads data. ([#44966](https://github.com/brave/brave-browser/issues/44966))
 - Fixed reader mode UI being shown in other tabs when changing device orientation. ([#47272](https://github.com/brave/brave-browser/issues/47272))
 - Fixed missing “Add to reading list” context item in the share menu. ([#47252](https://github.com/brave/brave-browser/issues/47252))
 - Fixed issue where a white flash would sometimes appear when closing or opening a new tab. ([#47026](https://github.com/brave/brave-browser/issues/47026))
 - Upgraded Chromium to 140.0.7339.186. ([#49381](https://github.com/brave/brave-browser/issues/49381))([Changelog for 140.0.7339.186](https://chromium.googlesource.com/chromium/src/+log/139.0.7258.66..140.0.7339.186?pretty=fuller&n=10000))

## [1.81.134](https://github.com/brave/brave-browser/releases/tag/v1.81.134)

### Web3 

 - Added support for resolving new Unstoppable Domains TLDs including .brave TLD. ([#46271](https://github.com/brave/brave-browser/issues/46271))
 - Added a Brave proxy for Zcash mainnet endpoint. ([#46266](https://github.com/brave/brave-browser/issues/46266))
 - Enabled ZCash feature flag by default. ([#48171](https://github.com/brave/brave-browser/issues/48171))
 - Fixed issue with web views not reloading when default Solana Wallet provider is changed. ([#47676](https://github.com/brave/brave-browser/issues/47676))

### General

 - Implemented the ability to block YouTube distracting elements and remove Shorts. ([#37966](https://github.com/brave/brave-browser/issues/37966))
 - Added support for Serbian and Bulgarian languages. ([#47384](https://github.com/brave/brave-browser/issues/47384))
 - Added standalone synced tabs UI. ([#46478](https://github.com/brave/brave-browser/issues/46478))
 - Added "Survey Panelists" feature which allows users to opt-in to surveys from Brave. ([#45990](https://github.com/brave/brave-browser/issues/45990))
 - Added light theme option for UI when private browsing. ([#46371](https://github.com/brave/brave-browser/issues/46371))
 - Improved performance by offloading background tab data updates from the main thread. ([#46551](https://github.com/brave/brave-browser/issues/46551))
 - Improved performance when handling attribution referral code generation. ([#46501](https://github.com/brave/brave-browser/issues/46501))
 - Improved performance when fetching all recently closed tabs after each navigation. ([#46504](https://github.com/brave/brave-browser/issues/46504))
 - Improved performance by removing speech recognizer offline availability checks from the main thread. ([#46413](https://github.com/brave/brave-browser/issues/46413))
 - Improved reliability for procedural filtering with better error handling and compatibility support. ([#46294](https://github.com/brave/brave-browser/issues/46294)
 - Updated UI in sync settings. ([#46625](https://github.com/brave/brave-browser/issues/46625)
 - [Security] Fixed file extensions not being shown when downloading files with long names as reported on HackerOne by severusstalin. ([#45988](https://github.com/brave/brave-browser/issues/45988))
 - Fixed open tab appearing blank after clearing site data. ([#47576](https://github.com/brave/brave-browser/issues/47576))
 - Fixed several items missing from the highlight context menu when using standard web views. ([#47503](https://github.com/brave/brave-browser/issues/47503))
 - Fixed “Open in Brave” sharesheet action item being incorrectly translated. ([#46878](https://github.com/brave/brave-browser/issues/46878))
 - Upgraded Chromium to 139.0.7258.66. ([#48048](https://github.com/brave/brave-browser/issues/48048))([Changelog for 139.0.7258.66](https://chromium.googlesource.com/chromium/src/+log/138.0.7204.101..139.0.7258.66?pretty=fuller&n=10000))
 
## [1.80.121](https://github.com/brave/brave-browser/releases/tag/v1.80.121)

 - Fixed sync related crash when browser is launched. ([#47375](https://github.com/brave/brave-browser/issues/47375))
 - Upgraded Chromium to 138.0.7204.101. ([#47476](https://github.com/brave/brave-browser/issues/47476))([Changelog for 138.0.7204.101](https://chromium.googlesource.com/chromium/src/+log/138.0.7204.97..138.0.7204.101?pretty=fuller&n=10000))

## [1.80.116](https://github.com/brave/brave-browser/releases/tag/v1.80.116)

 - Added "Recently Closed Tabs” section to History UI. ([#45679](https://github.com/brave/brave-browser/issues/45679))
 - Added eTLD+1 extension on URL and baseDomain improvements. ([#44214](https://github.com/brave/brave-browser/issues/44214))
 - Enabled new onboarding UI for all regions. ([#47061](https://github.com/brave/brave-browser/issues/47061))
 - Dropped support for iOS 16. ([#45702](https://github.com/brave/brave-browser/issues/45702))
 - Removed “Show in Address Bar” preference from Leo settings. ([#47091](https://github.com/brave/brave-browser/issues/47091))
 - Updated Playlist UI by replacing seek interval with previous/next buttons in the main controls. ([#46104](https://github.com/brave/brave-browser/issues/46104))
 - [Security] Fixed launching external app links with Chromium Web Views enabled as reported on HackerOne by syarif07. ([#46854](https://github.com/brave/brave-browser/issues/46854))
 - [Security] Fixed URL bar text not being reverted in certain cases when a new frame is loaded as reported on HackerOne by frozzipies. ([#47107](https://github.com/brave/brave-browser/issues/47107))
 - Fixed quick searches accessed via search history opening the incorrect search engine. ([#45384](https://github.com/brave/brave-browser/issues/45384))
 - Fixed “Original Text” string being shown when using Translate on https://api-dashboard.search.brave.com/app/documentation/web-search/get-started with Reader Mode enabled. ([#46446](https://github.com/brave/brave-browser/issues/46446))
 - Fixed “:matches-path()” type selector hiding the entire webpage when used in the beginning of a procedural filter script. ([#46220](https://github.com/brave/brave-browser/issues/46220))
 - Fixed "Chinese, Simplified" and "Chinese, Traditional" providing the exact same translation for websites. ([#45946](https://github.com/brave/brave-browser/issues/45946))
 - Fixed tabs being opened in private mode when launching a new Private Window. ([#45827](https://github.com/brave/brave-browser/issues/45827))
 - Fixed issue where Leo is allowed to be launched via the Shortcut button when private browsing. ([#46423](https://github.com/brave/brave-browser/issues/46423))
 - Fixed the suggestion sections in the omnibox being blocked by the keyboard. ([#45803](https://github.com/brave/brave-browser/issues/45803))
 - Fixed URLs with “blob” or “data” schemes not opening if triggered as pop-up using window.open. ([#45647](https://github.com/brave/brave-browser/issues/45647))
 - Upgraded Chromium to 138.0.7204.97. ([#47276](https://github.com/brave/brave-browser/issues/47276))([Changelog for 138.0.7204.97](https://chromium.googlesource.com/chromium/src/+log/137.0.7151.104..138.0.7204.97?pretty=fuller&n=10000))

## [1.79.124](https://github.com/brave/brave-browser/releases/tag/v1.79.124)

 - Added search omnibox UI upgrades. ([#44257](https://github.com/brave/brave-browser/issues/44257))
 - Added "Deepseek R1" model to Leo for premium users. ([#45454](https://github.com/brave/brave-browser/issues/45454))
 - Updated procedural filtering to be applied on mutated elements. ([#46046](https://github.com/brave/brave-browser/issues/46046)), ([#46358](https://github.com/brave/brave-browser/issues/46358))
 - Updated procedural filtering being applied to mutated elements with dynamically added child elements. ([#46208](https://github.com/brave/brave-browser/issues/46208))
 - [Security] Fixed share sheet title showing two URLs instead of one as reported on HackerOne by severusstalin. ([#46178](https://github.com/brave/brave-browser/issues/46178))
 - Fixed crash occurring when files are being downloaded for users using iOS 16.0-16.3. ([#46682](https://github.com/brave/brave-browser/issues/46682))
 - Fixed the order in the Quick-Search engine scroll view being offset when Leo is disabled. ([#46421](https://github.com/brave/brave-browser/issues/46421))
 - Fixed downloads failing to start when triggered in a new tab. ([#46323](https://github.com/brave/brave-browser/issues/46323))
 - Fixed the translate button being shown on webpages with invalid languages. ([#45779](https://github.com/brave/brave-browser/issues/45779))
 - Fixed an issue for iPad users where the Shortcut button was not being hidden. ([#45612](https://github.com/brave/brave-browser/issues/45612))
 - Fixed articles not being loaded when tapping on the Brave News widget thumbnail. ([#45609](https://github.com/brave/brave-browser/issues/45609))
 - Fixed og:image meta data from being requested for all sites. ([#45268](https://github.com/brave/brave-browser/issues/45268))
 - Fixed playback time in Playlist displaying incorrectly for longer videos. ([#45033](https://github.com/brave/brave-browser/issues/45033))
 - Fixed Japanese videos that contain Japanese titles failing to save offline in Playlist. ([#46236](https://github.com/brave/brave-browser/issues/46236))
 - Fixed tabs being incorrectly switched to either Normal or Private mode when using Shred. ([#45001](https://github.com/brave/brave-browser/issues/45001))
 - Fixed New Tab Page (NTP) background images not being loaded immediately when switching tabs. ([#46379](https://github.com/brave/brave-browser/issues/46379))
 - Upgraded Chromium to 137.0.7151.104. ([#46712](https://github.com/brave/brave-browser/issues/46712))([Changelog for 137.0.7151.104](https://chromium.googlesource.com/chromium/src/+log/136.0.7103.113..137.0.7151.104?pretty=fuller&n=10000))

## [1.78.104](https://github.com/brave/brave-browser/releases/tag/v1.78.104)

 - Fixed script blocking affecting other websites when enabled in shields panel for particular webpage. ([#46155](https://github.com/brave/brave-browser/issues/46155))
 - Fixed page zoom having no effect on the webpage when active. ([#46200](https://github.com/brave/brave-browser/issues/46200))

## [1.78.103](https://github.com/brave/brave-browser/releases/tag/v1.78.103)

 - Implemented Picture-in-Picture animation when setting default browser in the onboarding flow. ([#44182](https://github.com/brave/brave-browser/issues/44182))
 - Added new custom app icon designs. ([#44587](https://github.com/brave/brave-browser/issues/44587))
 - Added localization enhancements to the default browser onboarding animation for UK and Japan users. ([#44183](https://github.com/brave/brave-browser/issues/44183))
 - Added shuffle button to the Brave Playlist player in CarPlay. ([#43691](https://github.com/brave/brave-browser/issues/43691))
 - Added page loading indicator to the VPN region selection screen. ([#45371](https://github.com/brave/brave-browser/issues/45371))
 - Added privacy warning dialog when submitting Leo chat feedback. ([#45947](https://github.com/brave/brave-browser/issues/45947))
 - Re-enabled toggle visibility for “Block All Cookies” setting and also moved it into “Other Privacy Settings”. ([#45457](https://github.com/brave/brave-browser/issues/45457))
 - Removed dialog from being displayed for successfully exporting bookmarks. ([#44654](https://github.com/brave/brave-browser/issues/44654))
 - Improved support for downloading bundled Apple Wallet passes. ([#43338](https://github.com/brave/brave-browser/issues/43338))
 - Improved Leo chat operations by increasing the limit for associated content length in responses. ([#43928](https://github.com/brave/brave-browser/issues/43928))
 - Improved Playlist video downloading with an additional background fallback method. ([#44652](https://github.com/brave/brave-browser/issues/44652)) 
 - [Security] Fixed issue where file extensions for downloaded files are being hidden as reported on HackerOne by b4dc4t. ([#45433](https://github.com/brave/brave-browser/issues/45433))
 - [Security] Fixed issue with Tel: protocol prompts showing other origin as reported on HackerOne by frozzipies. ([#44719](https://github.com/brave/brave-browser/issues/44719))
 - [Security] Fixed links not opening in a private tab when using private browsing mode. ([#45389](https://github.com/brave/brave-browser/issues/45389))
 - Fixed “Block Scripts” and “Block Fingerprinting” toggle being shown as disabled after toggling Brave Shields. ([#43968](https://github.com/brave/brave-browser/issues/43968))
 - Fixed VPN not enabling in the case where the server is manually selected from the list. ([#45370](https://github.com/brave/brave-browser/issues/45370))
 - Fixed VPN server country not being updated after connecting. ([#45364](https://github.com/brave/brave-browser/issues/45364))
 - Fixed VPN connection status not displaying correctly in region selection screen. ([#45365](https://github.com/brave/brave-browser/issues/45365))
 - Fixed P3A onboarding page content from being clipped when using accessibility zoom. ([#44646](https://github.com/brave/brave-browser/issues/44646))
 - Fixed videos with non-Latin characters failing to save offline in Playlist. ([#42764](https://github.com/brave/brave-browser/issues/42764))
 - Upgraded Chromium to 136.0.7103.113. ([#46065](https://github.com/brave/brave-browser/issues/46065))([Changelog for 136.0.7103.113](https://chromium.googlesource.com/chromium/src/+log/135.0.7049.84..136.0.7103.113?pretty=fuller&n=10000))

## [1.77.98](https://github.com/brave/brave-browser/releases/tag/v1.77.98)

 - Implemented an exception list for Night Mode. ([#44213](https://github.com/brave/brave-browser/issues/44213))
 - Improved the performance of searching using URL bar for users with many bookmarks, tabs and history items. ([#43703](https://github.com/brave/brave-browser/issues/43703))
 - Improved search results filtering and auto-complete when using the URL bar. ([#44842](https://github.com/brave/brave-browser/issues/44842))
 - Improved cosmetic filtering performance. ([#42530](https://github.com/brave/brave-browser/issues/42530))
 - Updated default search engine to Yahoo! JAPAN for new installations in Japan region. ([#43311](https://github.com/brave/brave-browser/issues/43311))
 - Updated Brave Translate to hide "contribution" element in reader mode. ([#44835](https://github.com/brave/brave-browser/issues/44835))
 - Updated Brave Translate onboarding. ([#44650](https://github.com/brave/brave-browser/issues/44650))
 - Updated the “Enable Global Privacy Control” settings toggle placement to be at the bottom of the advanced settings page. ([#43690](https://github.com/brave/brave-browser/issues/43690))
 - [Security] Fixed several issues relating to blob URL spoofing as reported on HackerOne by b4dc4t and frozzipies. ([#43654](https://github.com/brave/brave-browser/issues/43654))
 - Fixed crash when clearing a large amount of history. ([#44981](https://github.com/brave/brave-browser/issues/44981))
 - Fixed normal tabs being removed when disabling the “Keep Private Tabs” setting toggle. ([#45350](https://github.com/brave/brave-browser/issues/45350))
 - Fixed an issue where tabs are not blocking pop-ups after switching from another tab. ([#44419](https://github.com/brave/brave-browser/issues/44419))
 - Fixed "Default Model View" page not loading under Brave Leo hamburger settings. ([#44072](https://github.com/brave/brave-browser/issues/44072))
 - Fixed audio continuing to play for users that closed a tab which showed a JavaScript alert. ([#43699](https://github.com/brave/brave-browser/issues/43699))
 - Fixed “Shred Site Data” not working while using reader mode. ([#43663](https://github.com/brave/brave-browser/issues/43663))
 - Fixed URL auto-complete issue when using Hindi transliteration keyboard. ([#43270](https://github.com/brave/brave-browser/issues/43270))
 - Upgraded Chromium to 135.0.7049.84. ([#45297](https://github.com/brave/brave-browser/issues/45297))([Changelog for 135.0.7049.84](https://chromium.googlesource.com/chromium/src/+log/134.0.6998.95..135.0.7049.84?pretty=fuller&n=10000))

## [1.76.77](https://github.com/brave/brave-browser/releases/tag/v1.76.77)

 - Added Brave Translate for page translations. ([#40782](https://github.com/brave/brave-browser/issues/40782))
 - Added generalization for the model names in Leo chat. ([#44195](https://github.com/brave/brave-browser/issues/44195))
 - Added warning text in the setting description when user enables “Block all cookies”. ([#42295](https://github.com/brave/brave-browser/issues/42295))
 - Added the ability to select custom app icons for Brave. ([#43141](https://github.com/brave/brave-browser/issues/43141))
 - Disabled TLS 1.0 and TLS 1.1 due to versions being deprecated. ([#43819](https://github.com/brave/brave-browser/issues/43819))
 - Fixed crash when enabling "Open Tabs" syncing. ([#44380](https://github.com/brave/brave-browser/issues/44380))
 - Fixed parent tab permission pop-ups being shown on child tabs as reported on HackerOne by b4dc4t. ([#44061](https://github.com/brave/brave-browser/issues/44061))
 - Fixed URL being incorrectly displayed when scanning QR codes as reported on HackerOne by roland_hack. ([#42559](https://github.com/brave/brave-browser/issues/42559))
 - Fixed text resizing issue for old.reddit.com posts when in Night Mode. ([#43096](https://github.com/brave/brave-browser/issues/43096))
 - Fixed background color for New Tabs when in Dark Mode. ([#44270](https://github.com/brave/brave-browser/issues/44270))
 - Fixed clipboard lookups when searching from the URL bar using the Kana Japanese keyboard. ([#42526](https://github.com/brave/brave-browser/issues/42526))
 - Fixed UI error when comparing cached content blocker rule list versions. ([#44156](https://github.com/brave/brave-browser/issues/44156))
 - Upgraded Chromium to 134.0.6998.95. ([#44589](https://github.com/brave/brave-browser/issues/44589))([Changelog for 134.0.6998.95](https://chromium.googlesource.com/chromium/src/+log/133.0.6943.98..134.0.6998.95?pretty=fuller&n=10000))

## [1.75.179](https://github.com/brave/brave-browser/releases/tag/v1.75.179)

### Web3

 - Added new updates to the transaction status screen. ([#26146](https://github.com/brave/brave-core/pull/26146))
 - Added “Speed up” button on wallet transaction status screen. ([#41800](https://github.com/brave/brave-browser/issues/41800))
 - Added “Cancel Transaction” button on wallet transaction status screen. ([#41799](https://github.com/brave/brave-browser/issues/41799))
 - Added support for resolving new Unstoppable Domains TLDs. ([#42368](https://github.com/brave/brave-browser/issues/42368))

### General

 - Added new customizable hamburger menu (being rolled out in phases using Griffin starting at 15%). ([#42836](https://github.com/brave/brave-browser/issues/42836))
 - Added Smart-Proxy and Kill-Switch support for Brave VPN. ([#42275](https://github.com/brave/brave-browser/issues/42275))
 - Added Shred feature to the contextual menu. ([#42240](https://github.com/brave/brave-browser/issues/42240))
 - Added support for custom site distillers. ([#40794](https://github.com/brave/brave-browser/issues/40794))
 - Added brave://ads-internals page for managing ads data. ([#40952](https://github.com/brave/brave-browser/issues/40952))
 - Added brave://flags/#block-all-cookies-toggle to enable the ability to block all cookies. ([#42061](https://github.com/brave/brave-browser/issues/42061))
 - Added new ”Store contact information for future broken site reports” toggle under the WebCompat reporter which is enabled by default. ([#40021](https://github.com/brave/brave-browser/issues/40021))
 - Implemented new version of onboarding flow for United Kingdom and Japan locales. ([#43020](https://github.com/brave/brave-browser/issues/43020))
 - Implemented 3-second timer before falling back to HTTP when upgrading to HTTPS. ([#42684](https://github.com/brave/brave-browser/issues/42684))
 - Implemented search for local items saved in Playlist. ([#42437](https://github.com/brave/brave-browser/issues/42437))
 - Removed external app prompts for “tel:”, “facetime:” and “facetime-audio:” schemes. ([#43065](https://github.com/brave/brave-browser/issues/43065))
 - Updated the country flag in the “VPN Region Changed” card to be aligned with the heading. ([#41916](https://github.com/brave/brave-browser/issues/41916))
 - [Security] Fixed issue with notifications pop-up not being displayed when profile is downloaded as reported on HackerOne by b4dc4t. ([#43092](https://github.com/brave/brave-browser/issues/43092))
 - [Security] Fixed address bar not displaying URL for “about:blank” pages as reported on HackerOne by b4dc4t. ([#43016](https://github.com/brave/brave-browser/issues/43016))
 - [Security] Fixed “tel:” pop-up not being shown on the correct page as reported on HackerOne by b4dc4t. ([#42986](https://github.com/brave/brave-browser/issues/42986))
 - Fixed crash when closing tabs in tab view while in landscape orientation. ([#42601](https://github.com/brave/brave-browser/issues/42601))
 - Fixed issue with content filtering in local frames. ([#40649](https://github.com/brave/brave-browser/issues/40649))
 - Fixed ads or metadata being shown in YouTube videos intermittently. ([#43454](https://github.com/brave/brave-browser/issues/43454))
 - Fixed location not being shown in the “VPN Region Changed” card. ([#41915](https://github.com/brave/brave-browser/issues/41915))
 - Fixed issue with “VPN Region Changed” card getting stuck on screen when quickly navigating out of the settings page. ([#41831](https://github.com/brave/brave-browser/issues/41831))
 - Fixed the VPN advanced server selection list not being displayed after relaunching Brave. ([#40855](https://github.com/brave/brave-browser/issues/40855))
 - Fixed losing position of video after exiting Playlist. ([#42620](https://github.com/brave/brave-browser/issues/42620))
 - Fixed not being able to add new videos in Playlist. ([#41555](https://github.com/brave/brave-browser/issues/41555))
 - Fixed control labels being shown for the Playlist controls for iOS 16 users. ([#42509](https://github.com/brave/brave-browser/issues/42509))
 - Fixed issue with video duration not shown correctly in the Playlist drawer view. ([#42569](https://github.com/brave/brave-browser/issues/42569))
 - Fixed the Leo “suggest questions” button causing UI to be unresponsive when clicked. ([#43366](https://github.com/brave/brave-browser/issues/43366))
 - Fixed issue where files with the same name couldn't be downloaded multiple times. ([#41284](https://github.com/brave/brave-browser/issues/41284))
 - Fixed blank screen being displayed when loading “https://dillards.com/” when shields are raised. ([#43286](https://github.com/brave/brave-browser/issues/43286))
 - Fixed rendering websites in dark mode which set a transparent background color. ([#43214](https://github.com/brave/brave-browser/issues/43214))
 - Fixed tabs bar disappearing with 2 or more tabs. ([#42272](https://github.com/brave/brave-browser/issues/42272))
 - Fixed tabs bar not being scrollable for some users. ([#41562](https://github.com/brave/brave-browser/issues/41562))
 - Fixed Readermode not working intermittently under Brave’s RSS feed. ([#43034](https://github.com/brave/brave-browser/issues/43034))
 - Fixed screen flashing white when loading content when in Dark/Night mode. ([#42929](https://github.com/brave/brave-browser/issues/42929))
 - Upgraded Chromium to 133.0.6943.98. ([#43927](https://github.com/brave/brave-browser/issues/43927))([Changelog for 133.0.6943.98](https://chromium.googlesource.com/chromium/src/+log/132.0.6834.83..133.0.6943.98?pretty=fuller&n=10000))

## [1.74.49](https://github.com/brave/brave-browser/releases/tag/v1.74.49)

### Web3

 - Updated 0x "Swap" API to v2. ([#41891](https://github.com/brave/brave-browser/issues/41891))

### General

 - Added the ability to scrub anywhere when playing videos in full screen in Playlist. ([#42442](https://github.com/brave/brave-browser/issues/42442))
 - Added some system player functionality on the device locked screen including support for play/pause and next/previous track on AirPods. ([#42370](https://github.com/brave/brave-browser/issues/42370))
 - Updated Yandex as default search engine for Uzbekistan region rather than Tanzania. ([#42023](https://github.com/brave/brave-browser/issues/42023))
 - Fixed crash in Brave Playlist when adding very short GIF videos. ([#42638](https://github.com/brave/brave-browser/issues/42638))
 - Fixed subscription status sometimes showing “Monthly Subscription” after purchasing Leo Premium yearly subscription. ([#42507](https://github.com/brave/brave-browser/issues/42507))
 - Fixed playlist UI not updating when moving, re-ordering or deleting items in player queue. ([#42355](https://github.com/brave/brave-browser/issues/42355))
 - Fixed playback speed buttons not working in Playlist fullscreen for iPad. ([#41892](https://github.com/brave/brave-browser/issues/41892))
 - Fixed VPN allowing profile to be installed when subscription is not purchased. ([#41887](https://github.com/brave/brave-browser/issues/41887))
 - Fixed “Share Private & Anonymous Product Insights” toggle being re-enabled after opening the “Learn more…” hyperlink in the onboarding flow. ([41777](https://github.com/brave/brave-browser/issues/41777))
 - Fixed “Advanced Settings” in Leo menu not being shown after upgrading app for certain premium subscribers. ([#41579](https://github.com/brave/brave-browser/issues/41579))
 - Upgraded Chromium to 132.0.6834.83. ([#43183](https://github.com/brave/brave-browser/issues/43183))([Changelog for 132.0.6834.83](https://chromium.googlesource.com/chromium/src/+log/131.0.6778.108..132.0.6834.83?pretty=fuller&n=10000))

## [1.73.97](https://github.com/brave/brave-browser/releases/tag/v1.73.97)

### Web3

 - Improved Solana swap failure rate. ([#42434](https://github.com/brave/brave-browser/issues/42434))

### General

 - Added 7 day trial and annual subscription support for Leo. ([#37961](https://github.com/brave/brave-browser/issues/37961))
 - Added customization to "Shortcut" button in the toolbar. ([#41031](https://github.com/brave/brave-browser/issues/41031))
 - Added support for Hebrew, Vietnamese and Thai languages. ([#42181](https://github.com/brave/brave-browser/issues/42181))
 - Added French, German, Italian and Spanish language support for Leo system prompts. ([#41554](https://github.com/brave/brave-browser/issues/41554))
 - Added support for procedural cosmetic filtering. ([#16935](https://github.com/brave/brave-browser/issues/16935))
 - Added “Copy Clean Link” option to the context menu in the URL bar for selected text. ([#41302](https://github.com/brave/brave-browser/issues/41302))
 - Improved Playlist UI responsiveness by converting some fetch operations to be asynchronous. ([#42501](https://github.com/brave/brave-browser/issues/42501))
 - Updated the “Edit” button to “Done” when editing custom search engines. ([#39552](https://github.com/brave/brave-browser/issues/39552))
 - Updated sizing for some icons in the toolbar to be more uniform. ([#41405](https://github.com/brave/brave-browser/issues/41405))
 - Fixed crash when accessing Leo when feature flag is disabled. ([#42150](https://github.com/brave/brave-browser/issues/42150))
 - Fixed crash in Leo when sending queries using “REWRITE” options in slash tools. ([#42443](https://github.com/brave/brave-browser/issues/42443))
 - Fixed crash when purchasing Leo subscription after VPN is purchased. ([#42268](https://github.com/brave/brave-browser/issues/42268))
 - Fixed Playlist crashing in the background due to excessive CPU usage. ([#42408](https://github.com/brave/brave-browser/issues/42408))
 - Fixed Playlist items not deleting due to having invalid cache. ([#41252](https://github.com/brave/brave-browser/issues/41252))
 - Fixed not being able to re-order Playlist items when users have multiple folders. ([#42318](https://github.com/brave/brave-browser/issues/42318))
 - Fixed a leak resulting in two Playlist items playing at once in the background. ([#42344](https://github.com/brave/brave-browser/issues/42344))
 - Fixed Playlist audio being paused momentarily when locking/unlocking device. ([#42468](https://github.com/brave/brave-browser/issues/42468))
 - Fixed URL being opened in normal tab first when choosing "Open In New Private Tab" via long-press context menu in Playlist. ([#42357](https://github.com/brave/brave-browser/issues/42357))
 - Fixed VPN Region shortcut to update the active region when changing servers. ([#41051](https://github.com/brave/brave-browser/issues/41051))
 - Fixed opening bookmarks via the URL bar searches for the website via default search engine rather than directly opening the bookmarked website. ([#41910](https://github.com/brave/brave-browser/issues/41910))
 - Fixed HTTP scheme being shown when loading insecure websites. ([#42070](https://github.com/brave/brave-browser/issues/42070))
 - Fixed missing favicon on NTP in private browsing. ([#40935](https://github.com/brave/brave-browser/issues/40935))
 - Fixed generic cosmetic filter list rules not being applied on certain websites. ([#42471](https://github.com/brave/brave-browser/issues/42471))
 - Fixed Night Mode not working on sites such as https://community.brave.app and https://old.reddit.com. ([#41888](https://github.com/brave/brave-browser/issues/41888))
 - Upgraded Chromium to 131.0.6778.108. ([#42639](https://github.com/brave/brave-browser/issues/42639))([Changelog for 131.0.6778.108](https://chromium.googlesource.com/chromium/src/+log/130.0.6723.116..131.0.6778.108?pretty=fuller&n=10000))

## [1.71.125](https://github.com/brave/brave-browser/releases/tag/v1.71.125)

### Web3

 - Added support for resolving new UD TLDs. ([#40543](https://github.com/brave/brave-browser/issues/40543))
 - Fixed inability to send any non-compressed Solana NFT from Brave Wallet. ([#40424](https://github.com/brave/brave-browser/issues/40424))

### General

 - Implemented local vector search for the selection of key text segments of page and video context in Brave Leo. ([#36801](https://github.com/brave/brave-browser/issues/36801))
 - Added support for running Brave in compatibility mode on VisionOS. ([#40579](https://github.com/brave/brave-browser/issues/40579))
 - Added Italy and Argentina support for Brave News. ([#40996](https://github.com/brave/brave-browser/issues/40996))
 - Added ability to cancel action when deleting all history. ([#41148](https://github.com/brave/brave-browser/issues/41148))
 - Added support for editing Leo responses in chat. ([#40208](https://github.com/brave/brave-browser/issues/40208))
 - Added additional locale support to Top News Widgets. ([#40298](https://github.com/brave/brave-browser/issues/40298))
 - Removed known tracking parameter "_bhlid" from URLs. ([#40716](https://github.com/brave/brave-browser/issues/40716))
 - Removed known tracking parameter "srsltid" from URLs. ([#40912](https://github.com/brave/brave-browser/issues/40912))
 - [Security] Fixed Reader mode leaking meta data to cross-origin image URLs as reported on HackerOne by newfunction. ([#41444](https://github.com/brave/brave-browser/issues/41444))
 - Updated Playlist UI. ([#40911](https://github.com/brave/brave-browser/issues/40911))
 - Fixed crash when requesting media permissions on certain websites. ([#41639](https://github.com/brave/brave-browser/issues/41639))
 - Fixed crash when loading bundled favicon in certain cases. ([#41697](https://github.com/brave/brave-browser/issues/41697))
 - Fixed crash in Playlist when deleting offline data. ([#41232](https://github.com/brave/brave-browser/issues/41232))
 - Fixed crash when loading interstitial pages in certain cases. ([#42162](https://github.com/brave/brave-browser/issues/42162))
 - Fixed “Refresh your credentials” button not working intermittently for premium users. ([#38086](https://github.com/brave/brave-browser/issues/38086))
 - Upgraded Chromium to 130.0.6723.116. ([#42088](https://github.com/brave/brave-browser/issues/42088))([Changelog for 130.0.6723.116](https://chromium.googlesource.com/chromium/src/+log/129.0.6668.100..130.0.6723.116?pretty=fuller&n=10000))

## [1.70.133](https://github.com/brave/brave-browser/releases/tag/v1.70.133)

 - [Security] Added warning message when submitting transactions containing system program instructions as reported on HackerOne by topenga. ([#41820](https://github.com/brave/brave-browser/issues/41820))
 - Fixed crash when dismissing Brave News opt-in dialog on New Tab Page for iOS 18 users. ([#41858](https://github.com/brave/brave-browser/issues/41858))

## [1.70.131](https://github.com/brave/brave-browser/releases/tag/v1.70.131)

### Web3

 - Updated "Confirm Transactions" page to display contract address as hyperlink. ([#39720](https://github.com/brave/brave-browser/issues/39720))

### General

 - Implemented search for "Content Filtering" settings page. ([#36036](https://github.com/brave/brave-browser/issues/36036))
 - Added option to force update filter lists in "Content Filtering" settings page. ([#35982](https://github.com/brave/brave-browser/issues/35982))
 - Added support for Dark Mode and Tinted icons on iOS 18. ([#41088](https://github.com/brave/brave-browser/issues/41088))
 - Added Leo to the Home Screen shortcuts widget. ([#39886](https://github.com/brave/brave-browser/issues/39886))
 - Added support for modifying user prompt in Leo. ([#39831](https://github.com/brave/brave-browser/issues/39831))
 - Added skipping debouncing if canonicalized URL’s hostname doesn’t match unescaped URLs hostname. ([#39866](https://github.com/brave/brave-browser/issues/39866))
 - Added ability to edit custom search engines after being added in "Search Engines" settings page. ([#39552](https://github.com/brave/brave-browser/issues/39552))
 - Added DarkReader support when Night Mode is enabled. ([#39786](https://github.com/brave/brave-browser/issues/39786))
 - Added handling for potential infinite redirect loop with HTTPS upgrades. ([#40346](https://github.com/brave/brave-browser/issues/40346))
 - Added right-to-left (RTL) language support. ([#40471](https://github.com/brave/brave-browser/issues/40471))
 - Updated "Manage Website Data" to remove ads data as well when clearing browsing history. ([#39051](https://github.com/brave/brave-browser/issues/39051))
 - Updated icon for starting a new conversation in Leo. ([#39818](https://github.com/brave/brave-browser/issues/39818))
 - Updated input box to be in focus when Leo is opened. ([#39858](https://github.com/brave/brave-browser/issues/39858))
 - Updated copy in Brave Rewards panel for non-connected users. ([#40909](https://github.com/brave/brave-browser/issues/40909))
 - [Security] Fixed issue with URL formatting as reported in HackerOne by renwa. ([#41716](https://github.com/brave/brave-browser/issues/41716))
 - [Security] Fixed issue involving interstitial pages not showing deceptive site warning as reported in HackerOne by renwa. ([#41803](https://github.com/brave/brave-browser/issues/41803))
 - Fixed crash when launching Brave via Home Screen shortcuts widget search button. ([#41457](https://github.com/brave/brave-browser/issues/41457))
 - Fixed crash when tapping on search icon to open search settings after opening URL bar. ([#39136](https://github.com/brave/brave-browser/issues/39136))
 - Fixed crash for some users when loading internal pages. ([#41445](https://github.com/brave/brave-browser/issues/41445))
 - Fixed crash when the block summary pop-up is displayed for Japan users. ([#41443](https://github.com/brave/brave-browser/issues/41443))
 - Fixed crash in Playlist when saving data offline with internet connection disabled. ([#41388](https://github.com/brave/brave-browser/issues/41388))
 - Fixed bookmark count to show correctly when adding "Saved Tabs" via tab icon. ([#38340](https://github.com/brave/brave-browser/issues/38340))
 - Fixed not being able to open links from X app using "Open in Brave" from share menu. ([#41296](https://github.com/brave/brave-browser/issues/41296))
 - Upgraded Chromium to 129.0.6668.100. ([#41494](https://github.com/brave/brave-browser/issues/41494))([Changelog for 129.0.6668.100](https://chromium.googlesource.com/chromium/src/+log/128.0.6613.138..129.0.6668.100?pretty=fuller&n=10000))

## [1.69.172](https://github.com/brave/brave-browser/releases/tag/v1.69.172)

 - Fixed content failing to be saved after downloading. ([#41073](https://github.com/brave/brave-browser/issues/41073))

## [1.69.170](https://github.com/brave/brave-browser/releases/tag/v1.69.170)

### Web3

 - Enabled Bitcoin by default in Brave Wallet. ([#38775](https://github.com/brave/brave-browser/issues/38775))

### General

 - Added per-site adblocking in the Brave Shields panel. ([#39573](https://github.com/brave/brave-browser/issues/39573))
 - Added advanced server selection for Brave VPN. ([#36409](https://github.com/brave/brave-browser/issues/36409))
 - Added country server details to the VPN “Server Region” page. ([#39824](https://github.com/brave/brave-browser/issues/39824))
 - Improved standard mode shields logic to allow some ads that were being hidden. ([#40967](https://github.com/brave/brave-browser/issues/40967))
 - Updated model names in Brave Leo models menu. ([#40464](https://github.com/brave/brave-browser/issues/40464))
 - Updated adblock-rust to v0.8.11 which applies “removeparam” to document/subdocument/xhr by default. ([#36039](https://github.com/brave/brave-browser/issues/36039))
 - Updated the Leo input box UI. ([#38960](https://github.com/brave/brave-browser/issues/38960))
 - Fixed prompt spoofing issue as reported on HackerOne by Imnarendrabhati. ([#40709](https://github.com/brave/brave-browser/issues/40709))
 - Fixed sandbox iframe configuration vulnerability as reported on HackerOne by imnarendrabhati. ([#40846](https://github.com/brave/brave-browser/issues/40846))
 - Fixed issues with Requestblockingscript.js which caused some delays in page loading on certain sites. ([#39546](https://github.com/brave/brave-browser/issues/39546))
 - Upgraded Chromium to 128.0.6613.138. ([#40972](https://github.com/brave/brave-browser/issues/40972))([Changelog for 128.0.6613.138](https://chromium.googlesource.com/chromium/src/+log/127.0.6533.120..128.0.6613.138?pretty=fuller&n=10000))

## [1.68.145](https://github.com/brave/brave-browser/releases/tag/v1.68.145)

 - Added feature flag for strict mode in HTTPS by Default. ([#40634](https://github.com/brave/brave-browser/issues/40634))
 - Fixed SSL interstitial pages being displayed incorrectly in certain cases. ([#40617](https://github.com/brave/brave-browser/issues/40617))

## [1.68.134](https://github.com/brave/brave-browser/releases/tag/v1.68.134)

### Web3

 - Added the ability to import BTC accounts (BIP84) into Brave Wallet. ([#38546](https://github.com/brave/brave-browser/issues/38546))
 - Added support to "Send" BTC from iOS. ([#37958](https://github.com/brave/brave-browser/issues/37958))
 - Updated default account names to differentiate between Filecoin mainnet and testnet accounts. ([#38526](https://github.com/brave/brave-browser/issues/38526))
 - Updated “Show Zero Balances” button to be always shown on "Select a Token to Send” screen. ([#38452](https://github.com/brave/brave-browser/issues/38452))
 - Updated network setting to show/hide all networks similar to Brave Wallet on desktop. ([#37741](https://github.com/brave/brave-browser/issues/37741))

### General

 - Added HTTPS strict mode to “Upgrade Connections to HTTPS” setting in “Brave Shields & Privacy”. ([#36408](https://github.com/brave/brave-browser/issues/36408))
 - Added transcription support for Jitsi SDK. ([#38368](https://github.com/brave/brave-browser/issues/38368))
 - Added "Refresh your credentials" button for Leo and VPN if a user has an active subscription purchased on another device. ([#38086](https://github.com/brave/brave-browser/issues/38086))
 - Added "Claude 3 Haiku" (free) and "Claude 3 Sonnet" (premium) models to the Brave Leo model selection list. ([#37989](https://github.com/brave/brave-browser/issues/37989))
 - Added ability to use quick actions via "/" under Brave Leo panel. ([#37297](https://github.com/brave/brave-browser/issues/37297))
 - Added support for conversation API in Leo. ([#39331](https://github.com/brave/brave-browser/issues/39331))
 - Added UI views to handle premium disconnected states in Leo chat. ([#39231](https://github.com/brave/brave-browser/issues/39231))
 - Added name indicator beside the avatar for each message in the Leo chat. ([#37793](https://github.com/brave/brave-browser/issues/37793))
 - Added the ability to close all tabs except active tab using “Close All Other Tabs” in the tab tray context menu. ([#37069](https://github.com/brave/brave-browser/issues/37069))
 - Implemented blocking non-HTTP/HTTPS URLs from loading when opened via Shortcuts. ([#39836](https://github.com/brave/brave-browser/issues/39836))
 - Implemented displaying Sync code expiry when showing the pairing codes. ([#38020](https://github.com/brave/brave-browser/issues/38020))
 - Updated ads service preferences to disable fetching when Brave Rewards/Brave News is disabled. ([#39621](https://github.com/brave/brave-browser/issues/39621))
 - Updated displaying items on History page by handling certain title cases. ([#39550](https://github.com/brave/brave-browser/issues/39550))
 - Updated settings icon design in the Leo chat header. ([#39460](https://github.com/brave/brave-browser/issues/39460))
 - Updated the design for the Leo opt-in notice. ([#38742](https://github.com/brave/brave-browser/issues/38742))
 - Updated Leo chat prompt to add new line instead of submitting the message when pressing “enter” key. ([#39351](https://github.com/brave/brave-browser/issues/39351))
 - Updated the title in the Leo chat product header to “Leo AI”. ([#36917](https://github.com/brave/brave-browser/issues/36917))
 - Fixed issue with Leo chat window being unresponsive after using app switcher while the Leo menu is open. ([#39109](https://github.com/brave/brave-browser/issues/39109))
 - Fixed buttons not working to dismiss the premium upgrade card in Leo chat. ([#39061](https://github.com/brave/brave-browser/issues/39061))
 - Fixed a crash when opening CarPlay without a main Brave window open. ([#38612](https://github.com/brave/brave-browser/issues/38612))
 - Fixed issue with incorrect count being shown when bookmarking all tabs via long pressing on tab tray icon. ([#38340](https://github.com/brave/brave-browser/issues/38340)
 - Fixed issue with tabs bar showing multiple active tabs at once. ([#36102](https://github.com/brave/brave-browser/issues/36102))
 - Fixed issue with the ‘X’ button being grayed out in the current active bar after closing previous active tab. ([#37064](https://github.com/brave/brave-browser/issues/37064))

## [1.67.127](https://github.com/brave/brave-browser/releases/tag/v1.67.127)

### Web3

 - Added support for retrying transactions on the Solana network. ([#37443](https://github.com/brave/brave-browser/issues/37443))
 - Removed “Brave Fee” for all “Swap” transactions in Brave Wallet. ([#38566](https://github.com/brave/brave-browser/issues/38566))
 - Updated token price rounding to more accurate decimal values for smaller balances. ([#36163](https://github.com/brave/brave-browser/issues/36163))
  
### General

 - Added the ability for navigation history URLs to be opened in a new tab or in a new private tab via the context menu. ([#36988](https://github.com/brave/brave-browser/issues/36988))
 - Updated default search engine to Brave Search for new installations in Italy. ([#38192](https://github.com/brave/brave-browser/issues/38192))
 - Updated Leo defaults by deprecating Claude Instant in favor of Claude Haiku. ([#37988](https://github.com/brave/brave-browser/issues/37988))
 - Updated labeling on certain language models listed in Brave Leo. ([#35611](https://github.com/brave/brave-browser/issues/35611))
 - Fixed an issue with the Reddit redirect feature redirecting users incorrectly when using shortened Reddit links from third-party apps. ([#36122](https://github.com/brave/brave-browser/issues/36122))
 - Fixed an issue with the URL bar connection state showing insecure connection during a network change. ([#38671](https://github.com/brave/brave-browser/issues/38671))
 - Upgraded Chromium to 126.0.6478.126. ([#39329](https://github.com/brave/brave-browser/issues/39329))([Changelog for 126.0.6478.126](https://chromium.googlesource.com/chromium/src/+log/126.0.6478.114..126.0.6478.126?pretty=fuller&n=1000))

## [1.66.124](https://github.com/brave/brave-browser/releases/tag/v1.66.124)

 - Fixed memory usage issues for users with large playlists resulting in failures to load Brave. ([#39146](https://github.com/brave/brave-browser/issues/39146))

## [1.66.123](https://github.com/brave/brave-browser/releases/tag/v1.66.123)

 - Removed “Brave Fee” for all “Swap” transactions in Brave Wallet. ([#38566](https://github.com/brave/brave-browser/issues/38566))
 - Fixed a crash when dismissing alerts/share sheet menu in certain cases. ([#38651](https://github.com/brave/brave-browser/issues/38651))
 - Fixed "Add to Calendar" prompt not displaying when invite URLs are pasted into the URL bar or clicked via website links. ([#38548](https://github.com/brave/brave-browser/issues/38548))
 - Fixed download prompts appearing in certain cases when switching tabs. ([#38551](https://github.com/brave/brave-browser/issues/38551))
 - Fixed playlist items not deleting after being saved offline. ([#38665](https://github.com/brave/brave-browser/issues/38665))
 - Upgraded Chromium to 125.0.6422.165. ([#38803](https://github.com/brave/brave-browser/issues/38803)) ([Changelog for 125.0.6422.165](https://chromium.googlesource.com/chromium/src/+log/125.0.6422.147..125.0.6422.165?pretty=fuller&n=1000))

## [1.66.113](https://github.com/brave/brave-browser/releases/tag/v1.66.113)

### Web3

 - Added support to Retry, Cancel and Speed Up transactions. ([#36627](https://github.com/brave/brave-browser/issues/36627))
 - Fixed missing import legacy wallet option when restoring wallet in onboarding. ([#38123](https://github.com/brave/brave-browser/issues/38123))
 - Fixed inability to add/edit a custom network with chain ID below 16. ([#37863](https://github.com/brave/brave-browser/issues/37863))
 - Fixed user visible assets to be only shown in Account token list. ([#36806](https://github.com/brave/brave-browser/issues/36806))

### General

 - Implemented using cached ad-blocking results after changing shields settings. ([#37090](https://github.com/brave/brave-browser/issues/37090))
 - Implemented New Tab Page (NTP) video ads. ([#36435](https://github.com/brave/brave-browser/issues/36435))
 - Added Claude 3 Haiku and Claude 3 Sonnet model support for Leo. ([#36802](https://github.com/brave/brave-browser/issues/36802))
 - Added Brave to be an AutoFill Provider. ([#36028](https://github.com/brave/brave-browser/issues/36028))
 - Added support for Czech, Slovak, Danish, Finnish, Croatian, Bosnian, Swiss German, Greek and Portuguese variant languages. ([#37637](https://github.com/brave/brave-browser/issues/37637))
 - Added support for Base64 and Regex (multi) for debouncing. ([#37026](https://github.com/brave/brave-browser/issues/37026))
 - Added unification for ad-block engines by merging all filter lists. ([#36035](https://github.com/brave/brave-browser/issues/36035))
 - Added caching for DAT files during launch. ([#36539](https://github.com/brave/brave-browser/issues/36539))
 - Updated ad-blocking lists to use first party list. ([#35210](https://github.com/brave/brave-browser/issues/35210))
 - Updated debounce service to use brave-core instead of custom iOS service. ([#36033](https://github.com/brave/brave-browser/issues/36033))
 - Upgraded Chromium to 125.0.6422.76. ([#38465](https://github.com/brave/brave-browser/issues/38465)) ([Changelog for 125.0.6422.76](https://chromium.googlesource.com/chromium/src/+log/125.0.6422.60..125.0.6422.76?pretty=fuller&n=1000))

## [1.65.122](https://github.com/brave/brave-browser/releases/tag/v1.65.122)

### Web3

 - Fixed “Allow Biometrics Toggle” not being updated in Wallet settings. ([#36669](https://github.com/brave/brave-browser/issues/36669))

### General

 - Added support for Dutch language. ([#36939](https://github.com/brave/brave-browser/issues/36939))
 - Added support for marketplace URI scheme. ([#37650](https://github.com/brave/brave-browser/issues/37650))
 - Updated search result attribution to be more unified. ([#33469](https://github.com/brave/brave-browser/issues/33469))
 - Fixed crash related to quickly opening and closing many tabs. ([#37224](https://github.com/brave/brave-browser/issues/37224))
 - Fixed crash when quickly closing New Tab Page with sponsored images after its created. ([#36587](https://github.com/brave/brave-browser/issues/36587))
 - Fixed "page not found" error page being displayed when navigating through content blocked pages. ([#36378](https://github.com/brave/brave-browser/issues/36378))
 - Upgraded Chromium to 124.0.6367.82. ([#37814](https://github.com/brave/brave-browser/issues/37814)) ([Changelog for 124.0.6367.82](https://chromium.googlesource.com/chromium/src/+log/124.0.6367.60..124.0.6367.82?pretty=fuller&n=1000))

## [1.64.123](https://github.com/brave/brave-browser/releases/tag/v1.64.123)

### Web3

 - Implemented caching balances for assets in “Portfolio” page. ([#35986](https://github.com/brave/brave-browser/issues/35986))
 - Removed decimal values for NFTs on “Send” screen. ([#36771](https://github.com/brave/brave-browser/issues/36771))
 - Removed “Swap” option from all Filecoin Accounts. ([#37167](https://github.com/brave/brave-browser/issues/37167))

### General

 - Added support for Catalan language. ([#36261](https://github.com/brave/brave-browser/issues/36261))
 - Updated “Ask Leo” option in search overlay to be at the bottom. ([#37263](https://github.com/brave/brave-browser/issues/37263))
 - Fixed URL bar from falsely showing insecure state in some cases. ([#36951](https://github.com/brave/brave-browser/issues/36951))
 - Fixed a crash when opening “View all version info.” in landscape mode and switching to portrait. ([#36098](https://github.com/brave/brave-browser/issues/36098))
 - Fixed broken tab bar interaction after it becomes visible. ([#36591](https://github.com/brave/brave-browser/issues/36591))
 - Fixed YouTube videos from showing a black screen after unlocking the device. ([#36064](https://github.com/brave/brave-browser/issues/36064))
 - Upgraded Chromium to 123.0.6312.58. ([#36938](https://github.com/brave/brave-browser/issues/36938)) ([Changelog for 123.0.6312.58](https://chromium.googlesource.com/chromium/src/+log/122.0.6261.128..123.0.6312.58?pretty=fuller&n=1000))

## [1.63.183](https://github.com/brave/brave-browser/releases/tag/v1.63.183)

### Web3

 - Implemented v2 UI for "Account" details in Brave Wallet. ([#8663](https://github.com/brave/brave-ios/issues/8663))
 - Implemented v2 UI for “Accounts” tab in Brave Wallet. ([#8600](https://github.com/brave/brave-ios/issues/8600))
 - Fixed transaction status not updating automatically in "Transaction Details" page. ([#36468](https://github.com/brave/brave-browser/issues/36468))

### General

 - Added Brave Leo - AI for questions and answers leveraging page context. ([#36585](https://github.com/brave/brave-browser/issues/36585))
 - Added “Copy Clean Link” to the share menu. ([#8070](https://github.com/brave/brave-ios/issues/8070))
 - Added interstitial pages when blocking top-level domain pages. ([#8096](https://github.com/brave/brave-ios/issues/8096))
 - Added “Open in Brave” to iOS Share Sheet menu. ([#8516](https://github.com/brave/brave-ios/issues/8516))
 - Removed the limit on the number of filter lists that can be selected at once under “Content Filtering” settings page. ([#8656](https://github.com/brave/brave-ios/issues/8656))
 - Updated “Scan QR Code” to open scanned URLs in a new tab from the "Home Screen" context menu. ([#8594](https://github.com/brave/brave-ios/issues/8594))
 - Updated Webcompat report to use the site URL instead of using internal://local. ([#8667](https://github.com/brave/brave-ios/issues/8667))
 - Fixed an issue with muting/unmuting when Brave Talk is minimized. ([#8717](https://github.com/brave/brave-ios/issues/8717))
 - Fixed an issue with the search suggestions button not updating when pressed in the search field. ([#8630](https://github.com/brave/brave-ios/issues/8630))
