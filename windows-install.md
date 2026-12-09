# Install the Reid & Wise Case Platform on Windows

For Windows 10 and 11. It takes about 10 minutes, and you don't need to know GitHub.

## Before you start

Anyone can download the app; you don't need a GitHub account. To sign in and use it, you need an account on your team's server, which your administrator sets up for you.

## Step 1. Download the installer

**[Download for Windows](https://github.com/jyc-maker/reidwise-case-platform-downloads/releases/latest/download/ReidWise-Case-Platform-Windows-Setup.exe)**

The file `ReidWise-Case-Platform-Windows-Setup.exe` saves to your Downloads folder.

## Step 2. Install the app

1. Open your Downloads folder and double-click `ReidWise-Case-Platform-Windows-Setup.exe`.
2. If Windows says "Windows protected your PC", choose **More info**, then **Run anyway**. This appears because the app is not yet signed with a paid certificate.
3. Follow the installer. You don't need administrator rights.
4. Open **Reid and Wise Case Platform** from the Start menu.

## Step 3. Connect to the office

The app talks to the team server in the office over Tailscale, a private network.

1. Download Tailscale from [tailscale.com/download/windows](https://tailscale.com/download/windows) and install it.
2. Sign in to Tailscale with the account your administrator gives you.
3. In the app, enter the server address `http://case-server:7420`, then your work email and the password your administrator set for you.

If the app says it can't reach the server, check that the Tailscale icon in the taskbar shows "Connected" and that the office server PC is on.

## Step 4 (one office computer only). Turn on USCIS status checks

Only the one computer that runs the twice-daily USCIS checks needs this. Skip it on every other computer.

1. Install [Google Chrome](https://www.google.com/chrome/) if it is not installed, and sign in to your everyday Chrome profile.
2. In the app, open **Status checks** and choose **Set up Chrome checks**.
3. In Chrome, open `chrome://extensions` and turn on **Developer mode** (top right). Choose **Load unpacked** and pick the folder the app shows you. Check that the extension id matches the one in the app.
4. In the app, turn on **Run USCIS status checks on this computer**.

If USCIS shows a "Verify you are human" check, the app stops and notifies you. Complete it yourself in Chrome; the app never clicks it.

## Update or uninstall

- **Update:** download and run the installer again from Step 1. It replaces the old version and keeps your settings.
- **Uninstall:** open **Settings > Apps**, find **Reid and Wise Case Platform** and choose **Uninstall**.

## Install with an AI assistant (git clone)

You can also have an AI coding assistant (Claude Code or Codex) download the source code with `git clone` and build the app on this computer. The source code is private: this works only if your GitHub account has been given access to `jyc-maker/case-platform-reidwise`. Open your assistant in a terminal, paste the whole block below, and let it run. It takes 15 to 30 minutes, most of it the first build. Use this only if the download above does not work for you, or if you were asked to build from source.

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

Setting up the team server on the office PC is a separate job for the administrator: see the [server guide](https://github.com/jyc-maker/case-platform-reidwise/blob/main/docs/windows-server.md) (administrators only).
