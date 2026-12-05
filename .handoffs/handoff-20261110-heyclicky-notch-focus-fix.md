# Handoff: HeyClicky Notch Overlay, Shrink Animation & Focus Detection Fix

**Date:** Nov 10, 2026 · **Repository:** [`kareemzein/Handy`](https://github.com/kareemzein/Handy) · **Branch:** `main` (commit `0b754d34`)  
**Installed Target:** `/Applications/Handy.app`  
**Local Repository Path:** `/Users/kareemzein/Documents/Claude Personal/Handy`  
**Active Workspace Symlink:** `/Users/kareemzein/Documents/Claude Personal/Random personal Stuff/Handy`  

---

## 1. What Was Completed & Shipped

### A. HeyClicky Audio Feedback
- Replaced default Handy audio cues with HeyClicky's clean sounds (`clicky-text-open.wav` and `clicky-text-receive.wav`).
- Assets embedded into `src-tauri/resources/resources/`.

### B. Top Notch / Dynamic Island Overlay
- Overhauled `src/overlay/RecordingOverlay.css` and `src-tauri/src/overlay.rs`.
- Set `OVERLAY_TOP_OFFSET: 0.0` so the overlay hugs the physical MacBook camera notch directly.
- Background styled to pure pitch black (`#000000`), flush top corners (`border-top-left-radius: 0; border-top-right-radius: 0;`), with smooth curved bottom corners (`border-radius: 0 0 20px 20px`).
- Monotone navy/blue waveform and indicator dot.

### C. "Copied to Clipboard" Countdown & Shrink-Back Animation
- **Trigger:** Dictating when no active text box is focused (e.g., bare macOS desktop, Dock, Finder background) diverts text to the system clipboard instead of dropping keystrokes into nowhere.
- **Card UI:** Displays a floating card with a circular SVG countdown ring (3.5 seconds) and the label:  
  *"Copied to your clipboard — Click Cmd + V to paste it"*.
- **Shrink-Back Animation:** When the 3.5s countdown completes or when the user clicks the card, it does not abruptly vanish:
  - **Top Notch position:** Smoothly shrinks up into the notch camera via `transform: translateY(-100%) scale(0.55); opacity: 0;` (280ms cubic-bezier curve).
  - **Bottom position:** Smoothly shrinks downward into the bottom screen edge (`translateY(100%) scale(0.55)`).
- Implemented in `src/overlay/RecordingOverlay.css`, `src/overlay/RecordingOverlay.tsx`, and `src-tauri/src/overlay.rs`.

### D. Focus Detection Fix (Antigravity, Claude Desktop & Third-Party Apps)
- **Root Cause:** Chromium and Electron-based applications (Antigravity, Claude Desktop, VS Code) and certain third-party apps (e.g., Muse) either disable their accessibility trees (`AXUIElement`) or return non-standard focus states, causing `AXUIElementCreateSystemWide()` to return `kAXErrorCannotComplete` (-25204) and erroneously divert dictation to the clipboard.
- **Fix in `src-tauri/src/accessibility_check.rs` (`2126bf78`, `477ad594`, `0b754d34`):**
  1. Queries the frontmost application bundle identifier via `NSWorkspace.sharedWorkspace().frontmostApplication()` inside an `autoreleasepool` with `CFTypeID` verification.
  2. **System Shell & Handy Only:** Focus-element inspection is constrained to macOS system shell processes (`com.apple.finder`, `com.apple.dock`, `com.apple.windowmanager`, `com.apple.systemuiserver`) and Handy itself (e.g., checking for an active `AXTextField` when renaming a file). If no text field is active there, it returns `false` to trigger clipboard mode.
  3. **Immediate Paste for All Other Apps:** All third-party apps (Antigravity, Claude Desktop, IDEs, terminals, Muse, browsers, etc.) immediately return `true`, ensuring direct keystroke injection (`⌘V`) always executes.

### E. Asset Embedding, Activation Policy & Permission Polling (`477ad594`)
- Enabled `custom-protocol` by default in `src-tauri/Cargo.toml` so release builds embed frontend `dist/` assets automatically.
- Promoted macOS activation policy to `Regular` before unminimizing, showing, and focusing the main window.
- Fixed onboarding permission polling on initial mount and auto-completed `ReturningPermissions` once granted.
- Adjusted overlay notch and copied-card heights (`src-tauri/src/overlay.rs`) to prevent shadow/pill clipping.

---

## 2. Local Environment & Build Architecture

### Build Toolchain (Local M1 Pro)
We moved away from GitHub Actions cloud runners (which suffered 15+ minute queue timeouts) to local compilation on the user's M1 Pro Mac:
- **Bun:** `v1.4.4` (manages frontend dependencies & `bun run build`).
- **Rust / Cargo:** `v1.99.1` (`~/.cargo/bin`, stable `aarch64-apple-darwin`).
- **CMake:** `4.4.5` (via Homebrew).
- **Compilation Speed:** Incremental Rust builds complete in ~30–45 seconds. Full release builds complete in ~5 minutes.

### Local Repositories & Artifacts
- **Git Repo:** `/Users/kareemzein/Documents/Claude Personal/Handy` (remote: `git@github.com:kareemzein/Handy.git`).
- **Antigravity Left Pane Symlink:** `/Users/kareemzein/Documents/Claude Personal/Random personal Stuff/Handy`.
- **Installed App:** `/Applications/Handy.app` (ad-hoc signed Mach-O arm64 thin binary).
- **Cleaned Up:** Removed temporary `/Users/kareemzein/Downloads/Handy-Custom` folder.
- **Disk Space Preservation:** Build tools (`~/.cargo`, `~/.rustup`) are preserved on disk for fast future iterations per user preference. Can be removed if disk space is needed later (`rm -rf ~/.cargo ~/.rustup /tmp/handy-repo`).

---

## 3. How to Make Future Changes & Recompile

To modify and recompile Handy locally:

```bash
# 1. Enter the repository
cd "/Users/kareemzein/Documents/Claude Personal/Handy"

# 2. If frontend files were modified (src/):
bun run build

# 3. Compile the release binary using the local Rust toolchain:
# IMPORTANT: `--features tauri/custom-protocol` is required so Tauri embeds `dist/`
# into the binary instead of pointing webviews at localhost:1420!
source "$HOME/.cargo/env"
cd src-tauri
cargo build --release --target aarch64-apple-darwin --features tauri/custom-protocol

# 4. Install and re-sign with entitlements:
# IMPORTANT: `--entitlements Entitlements.plist` is required so macOS grants microphone access!
pkill -f "/Applications/Handy.app/Contents/MacOS/handy" || true
cp target/aarch64-apple-darwin/release/handy /Applications/Handy.app/Contents/MacOS/handy
codesign --force --deep --sign - --entitlements Entitlements.plist /Applications/Handy.app
open /Applications/Handy.app
```

### Resetting macOS Permissions (If Prompt Appears Stuck)
If macOS fails to recognize ad-hoc signature changes:
```bash
tccutil reset Accessibility com.pais.handy
tccutil reset ListenEvent com.pais.handy
pkill -f "/Applications/Handy.app/Contents/MacOS/handy" || true
open /Applications/Handy.app
open "x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility"
```

---

## 4. Key Commits
- `0b754d34`: `fix: immediately allow pasting in third-party apps like Muse and constrain focus checks to system shell and Handy`
- `477ad594`: `fix: embed assets with custom-protocol, fix activation policy and permission polling`
- `2126bf78`: `fix: fail-open focus detection for text-first apps (Antigravity, Claude, IDEs)`
- `07cd9eb6`: `feat: shrink copied notice back into top notch or bottom edge on dismiss`
- `0f7a04bb`: `ci: revert to macos-latest (active arm64 image)`
