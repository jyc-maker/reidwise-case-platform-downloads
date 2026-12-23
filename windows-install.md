# Install the Reid & Wise Case Platform on Windows

For Windows 10 and 11.

You don't need a GitHub account to download the app. You make your own account in the app with your @reidwise.com email address. Ask your administrator for the server address.

## Step 1. Download the installer

**[Download for Windows](https://github.com/jyc-maker/reidwise-case-platform-downloads/releases/latest/download/ReidWise-Case-Platform-Windows-Setup.exe)**

The file `ReidWise-Case-Platform-Windows-Setup.exe` saves to your Downloads folder.

## Step 2. Install the app

1. Open your Downloads folder and double-click `ReidWise-Case-Platform-Windows-Setup.exe`.
2. If Windows says "Windows protected your PC", choose **More info**, then **Run anyway**. Windows shows this because the app is not signed with a code-signing certificate yet.
3. Follow the installer. You don't need administrator rights.
4. Open **Reid and Wise Case Platform** from the Start menu.

## Step 3. Connect to the office

The app needs to reach your team's server.

Your administrator tells you which server address to use.

- **An address starting with `https://` or a number such as `http://192.168.1.20:7420`:** you don't need Tailscale. Enter that address in the app.
- **`http://case-server:7420`:** install Tailscale first. Download it from [tailscale.com/download/windows](https://tailscale.com/download/windows), install it, and sign in with the account your administrator gives you. Installing Tailscale on Windows needs administrator rights. Then enter the address in the app.

The first time, choose **Register** under **Sign in**. Enter your name, your @reidwise.com email address and a password of at least 8 characters, typed twice. The app signs you in and opens the cases. After that, sign in with the same email and password.

If your administrator already made your account, sign in with the email and password they gave you. If that is a starting password, the app asks you to choose a new one at first sign-in. After you sign in, you can change your password at any time. Choose **Change password** at the top of the app, type the current password, then the new one twice. The new password needs at least 8 characters. You stay signed in on this computer and are signed out everywhere else.

If the app says it can't reach the server, check that the server computer is on. If you use Tailscale, check that its icon in the taskbar shows "Connected".

## Step 4. Turn on USCIS status checks (one computer only)

Do this only on the office computer that runs the twice-daily USCIS checks.

1. Install [Google Chrome](https://www.google.com/chrome/) if it is not installed, and sign in to your everyday Chrome profile.
2. In the app, open **Status checks** and choose **Set up Chrome checks**.
3. In Chrome, open `chrome://extensions` and turn on **Developer mode** (top right). Choose **Load unpacked** and pick the folder the app shows you. Check that the extension id matches the one in the app.
4. In the app, turn on **Run USCIS status checks on this computer**.

If USCIS shows a "Verify you are human" check, the app stops and notifies you. Complete it yourself in Chrome. The app never clicks it.

## Update or uninstall

- **Update:** download and run the installer again from Step 1. It replaces the old version and keeps your settings.
- **Uninstall:** open **Settings > Apps**, find **Reid and Wise Case Platform** and choose **Uninstall**.

## Install with an AI assistant (git clone)

You can also have an AI coding assistant (Claude Code or Codex) download the source code with `git clone` and build the app on this computer. The source code is private, so this works only if your GitHub account has been given access to `jyc-maker/case-platform-reidwise`. Open your assistant in a terminal, paste the whole block below, and let it run. The first build is slow. Use this only if the download does not work for you, or if you were asked to build from source.

```text
Build and install the Reid & Wise Case Platform desktop app on this Windows computer from source. Do not change any code.

1. Make sure these are installed, and install what is missing with winget:
   - Git: winget install --id Git.Git -e
   - Node.js 22 or newer: winget install --id OpenJS.NodeJS.LTS -e
   - Rust: winget install --id Rustlang.Rustup -e
   - C++ build tools: winget install --id Microsoft.VisualStudio.2022.BuildTools -e --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
   Open a new terminal after installing so the new commands are found.
2. Download the source code (sign in to GitHub in the browser window if asked):
   git clone https://github.com/jyc-maker/case-platform-reidwise.git
   cd case-platform-reidwise
3. Build the installer:
   rustup target add wasm32-unknown-unknown
   cargo install wasm-pack --locked
   cd apps/desktop
   corepack enable
   pnpm install --frozen-lockfile
   pnpm wasm
   pnpm release:prepare
   pnpm tauri build --config src-tauri/tauri.release.conf.json --bundles nsis
4. Run the installer that the build put in target\release\bundle\nsis\ (in the case-platform-reidwise folder), then tell me it is installed.

If a step fails, stop and show me the error. Do not skip steps or change the code to get past an error.
```

After it finishes, continue with Step 3 above.

---

Setting up the team server is a separate job for the administrator. Follow the guide for the computer that will run it: [Windows PC](windows-server.md) or [Mac](mac-server.md).
