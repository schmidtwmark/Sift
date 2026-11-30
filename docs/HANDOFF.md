# Handoff: picking up work on Sift

This was written on 2026-11-29 to move work on Sift to a new Mac and a new agent. Read it alongside the [README](../README.md), which covers what Sift does and how it maps onto Fastmail. This file covers:

- where things stand;
- what the last stretch of work changed;
- what's still open;
- how Mark likes to work;
- how to set up the new Mac.

## Where things stand

- **Code:** `main` builds, and is pushed to GitHub. The latest feature commit is b8bbce0, "All Unread moves from the toolbar into the sidebar list".
- **Apple apps:** the iPhone and Mac builds are installed from that commit on Mark's own iPhone and Mac. Mark uses them every day with a real Fastmail account.
- **Tests:** SiftKit has 109 tests, and they all pass.
- **Android:** the port in `android/` hasn't changed since the first commit (95e55e1, Oct 24). Every later commit is Apple-only (see [Open work](#open-work)).

## What changed from Oct 18 to Nov 28

`git log` has the details. In short:

- **Mac app.**
  - `scripts/install-mac.sh` and the **Sift (Install to Applications)** scheme install a Release copy to `/Applications`.
  - It follows Mac conventions: real menus, several windows, multi-select, dragging to folders, undo, and Settings tabs.
  - ⌘R gets new mail; Reply is ⌥⌘R.
  - The sidebar and list have minimum widths.
- **Default mail app.**
  - Sift handles `mailto:` links. The Mac has a setting to make Sift the default.
  - iOS needs Apple's `com.apple.developer.mail-client` entitlement, which has to be requested from Apple.
- **Home screen and labels.**
  - The Inbox is a wide tile with a teal unread badge. The labels below it are tiles, two per row, with names beside their icons when every name fits.
  - Each label has a custom icon, stored as a note on its contact group.
  - Rearranging works like the Home Screen: hold to wiggle, drag to move, tap to change an icon, and a New Label tile.
  - Labels and the rest of the list don't collapse.
- **Screener.**
  - The Screener lives in a toolbar button with a count, so the list never shifts.
  - Opening a Screener email shows the whole message, with Screen In and Screen Out at the bottom.
  - Mail you screen in becomes an ordinary conversation you can reply to.
  - The menus are custom, because the system ones shifted their contents.
- **Sort a Folder.**
  - The preview expands from destination to senders to messages, with the reason for each.
  - Unmatched mail goes to the Inbox, not Archive.
- **Compose**, rebuilt to work like Apple Mail:
  - address tokens, plus Cc, Bcc and From;
  - attachments from Photos, Files, dropping or pasting;
  - drafts saved in Fastmail;
  - Undo Send;
  - links kept, and Add Link (⌘K on the Mac);
  - replies that start at the top, with the quote set apart (teal, and sent as a blockquote).
- **Reading.**
  - Rendering fixes, including dark recoloring and templates that make the page 100% tall.
  - Trackpad scrolling works.
  - Saving an attachment to Photos asks for permission instead of crashing.
- **Bubble Up**, as in Hey (see the README).
- **Spam.**
  - Mail from screened-in senders is taken out of Spam, except mail that fails DMARC.
  - **Not Spam** screens the sender in.
- **Sync.**
  - Sift opens straight to saved mail and shows a small "Checking for mail…" while it checks.
  - The bar shows "Updated <time>".
  - Dropped reads are retried quietly, with a Try Again button if they still fail.
  - Unread counts are taken after new mail is sorted.
  - Sift launches only once, however many windows ask it to.
- **Routing fix:** a newcomer's reply in an existing conversation stays in the Inbox instead of going to the Screener.
- **Search:** picking a sidebar item while searching ends the search and shows that item.
- **Mail to yourself** shows once. Sift groups the copies by Message-ID (`SiftKit/Sources/SiftKit/Store/MessageCopies.swift`). Replying to your own message goes to the people you wrote to. Sending during an autosave no longer leaves a draft behind.
- **All Unread** (the newest feature).
  - **Where:** it's the first row of the sidebar list, above Everything, with an unread count. ⌘5 opens it too.
  - **What it shows:** every unread message outside the Screener, Screened Out, Spam and Trash, each in its own section, newest first.
  - **While you read:** each message is marked read when it appears, but stays on the page. Older unread mail joins the bottom. Mail that arrives meanwhile waits behind an "N New Messages" button.
  - **Actions:** each message has Reply and Archive. "N in Conversation" opens the whole conversation: pushed on iPhone, in the reader column on iPad and Mac.
  - **Code:** `Sift/Views/AllUnreadView.swift`, plus `SiftKit/Sources/SiftKit/Store/UnreadMail.swift` and its tests.

## Open work

These are roughly in priority order.

1. **Android parity.** Android is at the Oct 24 state and was already missing Bubble Up then.
   - **What to port:** everything in `git log 95e55e1..main -- Sift SiftKit`, plus Bubble Up.
   - **Most visible:** All Unread, the home tiles and rearranging, Spam rescue, the Screener changes, the compose and reply changes, and the fixes for mail to yourself.
   - **Compatibility:** keep the contact-group uids and names, the `Sift icon:` notes and the `$siftrouted` / `$siftbubble` keywords exactly as they are, so every platform shares the same rules.
2. **Check All Unread on iPad and Mac.** Nobody has looked at it there yet.
   - On those devices it fills the middle column, which is narrower than a reader. The conversation opens in the reader column.
   - **Possible rough edge:** archiving a message from All Unread leaves its conversation open in the reader.
3. **Unconfirmed assumptions.** These have never been confirmed on a real account or on the Mac by eye. None is a known bug.
   - **Delayed sending:** Undo Send and Bubble Up depend on Fastmail's delayed sending (`maxDelayedSend` / FUTURERELEASE). Its limits on a real account weren't measured.
   - **Spam rescue:** it assumes Fastmail's Authentication-Results header contains `dmarc=fail`. How Fastmail treats `$notjunk` is unknown.
   - **Mac by eye:** the compose window, the Add Link button and ⌘K, pasting, the reply view, the "Updated" subtitle, and label names at narrow sidebar widths.
   - **iOS compose:** the edit menu shows Format options that may do nothing, because compose allows links only.
4. **Deferred by choice.** See the README's "Not yet verified or built" section for the full list.
   - Real-time iOS push. Fastmail offers only EventSource, so it would need a relay server.
   - OAuth sign-in.
   - An offline change queue.
   - Rich formatting.
5. **Demo-only issue.** The fake server sometimes delays delivering a second message you send to yourself. It's a race between release and `deliverDue` in `SiftKit/Sources/SiftKit/Demo/DemoServer.swift`.

## How Mark likes to work

- **Committing:** commit and push only when Mark asks. Commit subjects are short sentences about what changed for the user, such as "Mail to yourself shows once, and replies to it go on". The body says why.
- **Installing:** install builds when asked ("rebuild onto my phone", "retry install"). Only install on the iPhone named **Mark's iPhone 17 Pro** and on Mark's Mac. Other people's iPhones can show up in `xcrun devicectl list devices`; never install on them.
- **Testing:**
  - Mark tests on real devices with the real account, and reports problems with screenshots.
  - Agents test in the simulator with `-demo`, never with Mark's Fastmail token.
  - If a token ever appears in chat or a log, don't use it, and tell Mark to revoke it.
- **The Mac UI:** Mark has declined to give agents screen control of the Mac. Verify UI in the iOS simulator, compile-check the Mac build, and give Mark a short list of things to check on the Mac.
- **Messages:** Mark often checks in from a phone. End each turn with a short summary of what's true now and one clear question, such as "Install it?" or "Push it?".
- **Design:**
  - Native and calm.
  - The Mac follows Mac conventions, and the iPhone borrows iOS interactions such as the Home Screen's.
  - Apple Mail is the reference for compose and reading.
  - When a system control misbehaves, build a custom one.
- **Code style:** comments are plain sentences about what the user sees and why. Match the existing files.

## Setting up the new Mac

1. **Clone the repo** somewhere iCloud doesn't sync, for example:

   ```bash
   git clone https://github.com/schmidtwmark/Sift.git ~/Developer/Sift
   ```

   On the old Mac the repo lived in `~/Documents`, which iCloud syncs; that's why build output goes to `~/Library/Caches`. If `~/Documents` syncs between the two Macs, don't work in that copy from both.
2. **Xcode:** use Xcode 27.1 or later (the deployment target is iOS and macOS 26.0). Sign in to Xcode with the Apple ID on the project's team (Settings → Accounts). The first build with `-allowProvisioningUpdates` creates a development certificate for this Mac and registers the Mac with the team.
3. **iPhone:** connect it once by cable and trust the Mac. Then `xcrun devicectl list devices` shows its UDID.
4. **Fastmail:** Sift keeps the API token in iCloud Keychain, so a new install should sign itself in. If it doesn't, Mark pastes the token into Sift directly, never into the agent.
5. **Android:**
   - Install Homebrew's `openjdk@21` and the Android SDK with platform 35.
   - Create `android/local.properties` with `sdk.dir=…`. Git ignores this file.
   - Make an emulator; the old one was an AVD named `sift`.

## Commands

All build output goes to `~/Library/Caches` on purpose.

```bash
# SiftKit tests
cd SiftKit && swift test --scratch-path ~/Library/Caches/Sift/SiftKit-build

# Simulator: find an iPhone 17 Pro simulator's id, then build, install and run the demo
xcrun simctl list devices available | grep "iPhone 17 Pro"
xcodebuild -project Sift.xcodeproj -scheme Sift -destination 'platform=iOS Simulator,id=<SIM_ID>' \
  -derivedDataPath ~/Library/Caches/Sift-Sim build
xcrun simctl install <SIM_ID> ~/Library/Caches/Sift-Sim/Build/Products/Debug-iphonesimulator/Sift.app
xcrun simctl launch --terminate-running-process <SIM_ID> com.markschmidt.Sift -demo

# Mark's iPhone
xcodebuild -project Sift.xcodeproj -scheme Sift -destination 'generic/platform=iOS' \
  -derivedDataPath ~/Library/Caches/Sift-iOS -allowProvisioningUpdates build
xcrun devicectl device install app --device <IPHONE_UDID> ~/Library/Caches/Sift-iOS/Build/Products/Debug-iphoneos/Sift.app
xcrun devicectl device process launch --device <IPHONE_UDID> com.markschmidt.Sift

# Mac: Release build into /Applications (log: ~/Library/Logs/Sift-install.log)
scripts/install-mac.sh

# Mac compile check without signing
xcodebuild -project Sift.xcodeproj -scheme Sift -destination 'platform=macOS' \
  -derivedDataPath ~/Library/Caches/Sift-Mac-check CODE_SIGNING_ALLOWED=NO build

# Android: see android/README.md
cd android && export JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home
./gradlew :core:test :app:assembleDebug
```

## Lessons learned the hard way

- **A dev build that "crashes on open"** without a crash log is a signing problem when `devicectl device process launch` reports `Launchd job spawn failed (NSPOSIXErrorDomain error 85)`. The certificate is expired or revoked.
  - The keychain still calls revoked certificates valid, so check with OCSP (`openssl ocsp`) instead.
  - The fix is to rebuild with `-allowProvisioningUpdates` and reinstall.
  - CoreDeviceError 4016 means the phone is locked or out of reach.
- **iCloud-synced folders** break `.xctest` signing, and their " 2" duplicate files break Gradle. Keep build output in `~/Library/Caches`.
- **Fastmail limits.**
  - Apps can't create address books, so rules live as contact groups in the default address book.
  - There are no push subscriptions for third-party apps.
  - Its spam filter runs before Sift's client-side routing.
- **Mail to yourself** is two Email objects with the same Message-ID: the Sent copy is read and the Inbox copy is unread. Group copies by `messageIdHeader` everywhere, and count messages with `count(DISTINCT coalesce(messageIdHeader, id))`.
- **Retries:** JMAP calls are POSTs, which CFNetwork never retries by itself. Sift retries only read-only calls (`/get`, `/query`, `/changes`) and never resends `/set` or uploads.
- **SwiftUI navigation:** in a collapsed NavigationSplitView (iPhone), a `NavigationLink(value:)` inside a pushed view finds only destinations declared on that view. See `AllUnreadView` and `ThreadRoute`.
- **Other platform quirks:**
  - Two GRDB `DatabasePool`s on the same file cause SQLITE_BUSY.
  - Email templates that set `html, body { height: 100% }` echo the WKWebView's own height back, so set `height: auto` before measuring.
  - AppKit list rows clip their content, so leave inset room for badges.
- **Simulator:**
  - Screenshots lag one action behind.
  - The first tap after launch is often dropped.
  - The demo reopens the last sidebar item, so on iPhone tap Back to reach the home screen.
