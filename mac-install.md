# Install the Reid & Wise Case Platform on a Mac

For Macs with Apple silicon (M1 or newer) on macOS 11 or later. To check, open the Apple menu > **About This Mac**. The "Chip" line should say Apple M1 or a later chip.

You don't need a GitHub account to download the app. You make your own account in the app with your @reidwise.com email address. Ask your administrator for the server address.

## Step 1. Download the app

**[Download for Mac](https://github.com/jyc-maker/reidwise-case-platform-downloads/releases/latest/download/ReidWise-Case-Platform-Mac.dmg)**

The file `ReidWise-Case-Platform-Mac.dmg` saves to your Downloads folder.

## Step 2. Install the app

1. Double-click `ReidWise-Case-Platform-Mac.dmg` in Downloads.
2. In the window that opens, drag **Reid and Wise Case Platform** onto the **Applications** folder.
3. Open **Applications** and double-click **Reid and Wise Case Platform**.
4. The app is not signed with an Apple Developer certificate yet, so macOS blocks the first launch. Choose **Done** (or **OK**), then open **System Settings > Privacy & Security**, scroll down, and choose **Open Anyway** next to the app's name. Confirm with your Mac password. You only do this once.

If macOS instead says the app "is damaged and can't be opened", open **Terminal** (in Applications > Utilities), paste this line, press Return, and open the app again:

```
xattr -dr com.apple.quarantine "/Applications/Reid and Wise Case Platform.app"
```

## Step 3. Connect to the office

The app needs to reach your team's server.

Your administrator tells you which server address to use.

- **An address starting with `https://` or a number such as `http://192.168.1.20:7420`:** you don't need Tailscale. Enter that address in the app.
- **`http://case-server:7420`:** install Tailscale first, from the [Mac App Store](https://apps.apple.com/app/tailscale/id1475387142) or [tailscale.com/download/mac](https://tailscale.com/download/mac), and sign in with the account your administrator gives you. Then enter the address in the app.

The first time, choose **Register** under **Sign in**. Enter your name, your @reidwise.com email address and a password of at least 8 characters, typed twice. The app signs you in and opens the cases. After that, sign in with the same email and password.

If your administrator already made your account, sign in with the email and password they gave you. If that is a starting password, the app asks you to choose a new one at first sign-in. After you sign in, you can change your password at any time. Choose **Change password** at the top of the app, type the current password, then the new one twice. The new password needs at least 8 characters. You stay signed in on this computer and are signed out everywhere else.

If the app says it can't reach the server, check that the server computer is on. If you use Tailscale, check that it shows "Connected" in the menu bar.

## Step 4. Turn on USCIS status checks (one computer only)

Do this only on the office computer that runs the twice-daily USCIS checks.

1. Install [Google Chrome](https://www.google.com/chrome/) in Applications, and sign in to your everyday Chrome profile.
2. In the app, open **Status checks** and choose **Set up Chrome checks**.
3. In Chrome, open `chrome://extensions` and turn on **Developer mode** (top right). Choose **Load unpacked** and pick the folder the app shows you. Check that the extension id matches the one in the app.
4. In the app, turn on **Run USCIS status checks on this computer**.

If USCIS shows a "Verify you are human" check, the app stops and notifies you. Complete it yourself in Chrome. The app never clicks it.

## Update or uninstall

- **Update:** quit the app, then repeat Steps 1 and 2 and choose **Replace** when asked.
- **Uninstall:** if you set up status checks, first paste this into Terminal:

  ```
  "/Applications/Reid and Wise Case Platform.app/Contents/MacOS/case-status-host" --unregister
  ```

  Then quit the app and drag it from Applications to the Trash.

## Install with an AI assistant (git clone)

You can also have an AI coding assistant (Claude Code or Codex) download the source code with `git clone` and build the app on this computer. The source code is private, so this works only if your GitHub account has been given access to `jyc-maker/case-platform-reidwise`. Open your assistant in a terminal, paste the whole block below, and let it run. The first build is slow. Use this only if the download does not work for you, or if you were asked to build from source.

```text
Build and install the Reid & Wise Case Platform desktop app on this Mac from source. Do not change any code.

1. Make sure these are installed, and install what is missing:
   - Xcode command line tools: xcode-select --install (wait for the installer window to finish)
   - Node.js 22 or newer: from https://nodejs.org (LTS installer), or brew install node if Homebrew is installed
   - Rust: curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y, then source "$HOME/.cargo/env"
   Git comes with the Xcode command line tools.
2. Download the source code. If git asks for a password, use a GitHub personal access token, or run "gh auth login" first if the GitHub CLI is installed:
   git clone https://github.com/jyc-maker/case-platform-reidwise.git
   cd case-platform-reidwise
3. Build the app:
   rustup target add wasm32-unknown-unknown
   cargo install wasm-pack --locked
   cd apps/desktop
   corepack enable
   pnpm install --frozen-lockfile
   pnpm wasm
   pnpm release:prepare
   pnpm tauri build --config src-tauri/tauri.release.conf.json --bundles app
4. Copy the app into Applications and open it:
   cp -R "../../target/release/bundle/macos/Reid and Wise Case Platform.app" /Applications/
   open "/Applications/Reid and Wise Case Platform.app"
   Then tell me it is installed.

If a step fails, stop and show me the error. Do not skip steps or change the code to get past an error.
```

After it finishes, continue with Step 3 above. An app you build yourself opens without the security prompt in Step 2.

---

## For administrators: a test server on this Mac

Use this only to try the app before the office server is set up.

1. Download **[case-server for Mac](https://github.com/jyc-maker/reidwise-case-platform-downloads/releases/latest/download/case-server-mac)**.
2. Install Postgres 16 with [Homebrew](https://brew.sh) and start it:

   ```
   brew install postgresql@16
   export PATH="$(brew --prefix postgresql@16)/bin:$PATH"
   brew services start postgresql@16
   createdb case_platform
   ```

3. In Terminal:

   ```
   cd ~/Downloads
   xattr -d com.apple.quarantine ./case-server-mac
   chmod +x ./case-server-mac
   export DATABASE_URL="postgres://$(whoami)@localhost:5432/case_platform"
   export CASE_BIND="127.0.0.1:7420"
   ./case-server-mac migrate
   ./case-server-mac init --team "Test team" --email you@yourfirm.example --name "Your Name"
   ./case-server-mac serve
   ```

   `CASE_BIND=127.0.0.1:7420` keeps the test server reachable from this Mac only. Leave the window open while you test.

4. In the app, sign in with server address `http://localhost:7420` and the email and password from `init`.

To set up the real team server, follow the guide for the computer that will run it: [Windows PC](windows-server.md) or [Mac](mac-server.md) (administrators only).
