# Run the team server on a Mac

Use this when the office PC can't run the server, for example because installing Postgres or Tailscale there needs administrator rights you don't have. A Mac you control runs the server instead. Computers that can't install Tailscale connect over Tailscale Funnel, which gives the server a public HTTPS address.

The Mac must be Apple silicon, stay on, and stay awake during office hours.

## Pick how other computers connect

| The office PC and the Mac are... | Use | Tailscale on the office PC? | Server reachable from the internet? |
|---|---|---|---|
| On the same office network | The Mac's local address, `http://<Mac's IP>:7420` | No | No |
| In different places | Tailscale Funnel, `https://case-server.<tailnet>.ts.net` | No | Yes, behind the app's sign-in |

The local address is the safer choice: nothing is exposed to the internet. Use Funnel only when the Mac is not on the office network.

With Funnel, the sign-in page is on the public internet. Anyone who finds the address can try passwords. The server limits repeated sign-in attempts, but give every member a long, unique password. Everyone uses the same `https://` address, whether or not they have Tailscale.

## 1. Install Postgres and the server

1. Install [Homebrew](https://brew.sh) if it is not installed.
2. In Terminal:

   ```
   brew install postgresql@16
   echo 'export PATH="$(brew --prefix postgresql@16)/bin:$PATH"' >> ~/.zprofile
   export PATH="$(brew --prefix postgresql@16)/bin:$PATH"
   brew services start postgresql@16
   createdb case_platform
   ```

   Homebrew doesn't add Postgres 16's commands to your PATH on its own. The `export` lines fix that, so `createdb` and the other Postgres commands work in this window and in new ones.

3. Download [case-server for Mac](https://github.com/jyc-maker/reidwise-case-platform-downloads/releases/latest/download/case-server-mac) and move it into a folder of its own:

   ```
   mkdir -p ~/CaseServer
   mv ~/Downloads/case-server-mac ~/CaseServer/case-server
   cd ~/CaseServer
   xattr -d com.apple.quarantine ./case-server
   chmod +x ./case-server
   ```

## 2. Create the team (first time only)

```
cd ~/CaseServer
export DATABASE_URL="postgres://$(whoami)@localhost:5432/case_platform"
./case-server migrate
./case-server init --team "Your Firm" --email you@yourfirm.example --name "Your Name"
```

You choose this email. `init` asks for a password twice. That email and password are the admin sign-in for the app. Use a long password, because with Funnel the sign-in page is public.

Add each member with the command below. In a new Terminal window, run the `cd` and `export` lines above first.

```
./case-server add-member --email name@yourfirm.example --name "Full Name" --role staff
```

The role is `attorney`, `staff` or `admin`. Each person can replace their password with **Change password** at the top of the app.

To give new members the same starting password, set it in the same Terminal window before you run `add-member`:

```
export CASE_DEFAULT_PASSWORD="YOUR_STARTING_PASSWORD"
./case-server add-member --email name@yourfirm.example --name "Full Name" --role staff
```

The app makes each person choose their own password at first sign-in. Until someone signs in for the first time, anyone who knows their email and the starting password can sign in as them, so add people just before they start. Update the server and the apps before you use this.

If someone forgets their password, reset it:

```
cd ~/CaseServer
export DATABASE_URL="postgres://$(whoami)@localhost:5432/case_platform"
unset CASE_DEFAULT_PASSWORD
./case-server reset-password --email name@yourfirm.example
```

The command asks you for a temporary password. Make up a different one each time and give it only to that person. Don't reuse the starting password here: everyone at the firm may know it, and could sign in as them first. The reset signs the person out everywhere and makes them choose a new password at the next sign-in.

If you are moving from another server, skip `init` and run `./case-server restore --from <backup file>` instead.

## 3. Start the server at login

1. Save this as `~/Library/LaunchAgents/com.caseplatform.server.plist`. Replace `YOURNAME` with your Mac user name (run `whoami` to see it). For the local-network option, change `127.0.0.1:7420` to `0.0.0.0:7420`.

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
   <plist version="1.0">
   <dict>
     <key>Label</key><string>com.caseplatform.server</string>
     <key>ProgramArguments</key>
     <array><string>/Users/YOURNAME/CaseServer/case-server</string><string>serve</string></array>
     <key>EnvironmentVariables</key>
     <dict>
       <key>DATABASE_URL</key><string>postgres://YOURNAME@localhost:5432/case_platform</string>
       <key>CASE_BIND</key><string>127.0.0.1:7420</string>
       <key>CASE_TRUST_PROXY</key><string>true</string>
     </dict>
     <key>RunAtLoad</key><true/>
     <key>KeepAlive</key><true/>
     <key>StandardOutPath</key><string>/Users/YOURNAME/CaseServer/case-server.log</string>
     <key>StandardErrorPath</key><string>/Users/YOURNAME/CaseServer/case-server.log</string>
   </dict>
   </plist>
   ```

   `CASE_TRUST_PROXY` lets the server see each person's own address when they sign in through Funnel. Without it, everyone behind Funnel looks like one address, so a few wrong passwords from one person could make everyone wait. It only trusts Funnel running on the same Mac, so leaving it on for the local-network option does no harm.

2. Load it and check it:

   ```
   launchctl load ~/Library/LaunchAgents/com.caseplatform.server.plist
   curl http://localhost:7420/v1/health
   ```

3. Keep the Mac awake. In **System Settings > Energy** (or **Battery > Options** on a laptop), turn on the setting that prevents automatic sleeping when the display is off. A laptop must stay plugged in.

To stop the server: `launchctl unload ~/Library/LaunchAgents/com.caseplatform.server.plist`.

## 4a. Local-network option

1. Find the Mac's address in **System Settings > Wi-Fi** (or **Network**) **> Details**, for example `192.168.1.20`.
2. If macOS asks whether `case-server` may accept incoming connections, choose **Allow**.
3. On the office PC, sign in to the app with `http://192.168.1.20:7420` (your Mac's address).

Ask whoever runs the office router to give the Mac a fixed address, or the address can change.

## 4b. Funnel option

1. Install Tailscale on the Mac and sign in. Tailscale recommends the [Standalone download](https://pkgs.tailscale.com/stable/#macos). The [Mac App Store](https://apps.apple.com/app/tailscale/id1475387142) version also works for this.
2. In the [Tailscale admin console](https://login.tailscale.com/admin/machines), rename the Mac to `case-server`. In [DNS settings](https://login.tailscale.com/admin/dns), turn on MagicDNS and HTTPS certificates if they are off.
3. In Terminal, run the command below. If Terminal says `tailscale: command not found`, run `alias tailscale=/Applications/Tailscale.app/Contents/MacOS/Tailscale` first.

   ```
   tailscale funnel --bg 7420
   ```

   The first time, it may open a browser page asking you to allow Funnel for your tailnet. Allow it, then run the command again.
4. Run `tailscale funnel status`. It prints the public address, for example `https://case-server.your-tailnet.ts.net`.
5. On the office PC, open that address followed by `/v1/health` in a browser, for example `https://case-server.your-tailnet.ts.net/v1/health`. A short line of text means the server can be reached. If the page doesn't load, run `tailscale funnel status` on the Mac again and check that the Mac is awake.
6. Install the app on the office PC with the [Windows install guide](windows-install.md). It installs for your Windows account only, so it doesn't need administrator rights. In the app, enter the `https://` address, then your email and password. The office PC does not need Tailscale.

Funnel keeps running after the Mac restarts, as long as Tailscale opens at login. Click the Tailscale icon in the menu bar, open **Settings**, and turn on the option to start Tailscale at login.

To turn Funnel off: `tailscale funnel --https=443 off`.

## Use the app in a browser

The server can also serve the app itself, so teammates can open it in Chrome, Edge or Safari without installing anything. It is the same app as the desktop version and shows the same cases, live. Two things stay in the desktop app: the automatic USCIS checks (they need Chrome on the office computer) and the agents (they need each person's own Claude Code or Codex sign-in). Their results still show in the browser.

1. Download [case-web.zip](https://github.com/jyc-maker/reidwise-case-platform-downloads/releases/latest/download/case-web.zip).
2. In Terminal:

   ```
   mkdir -p ~/CaseServer/web
   unzip -o ~/Downloads/case-web.zip -d ~/CaseServer/web
   launchctl unload ~/Library/LaunchAgents/com.caseplatform.server.plist
   launchctl load ~/Library/LaunchAgents/com.caseplatform.server.plist
   ```

   The server finds the `web` folder beside it when it starts. The log (`~/CaseServer/case-server.log`) says "serving the web app from".
3. Open the Funnel address (for example `https://case-server.your-tailnet.ts.net`) in a browser and sign in with your email and password. Send teammates the same address. Each person signs in with the account you made for them with `add-member`.

After each new release, repeat steps 1 and 2 to update the browser version.

## Back up

Run this weekly and keep the file somewhere private:

```
cd ~/CaseServer
DATABASE_URL="postgres://$(whoami)@localhost:5432/case_platform" ./case-server backup --out ~/CaseServer/backup-$(date +%Y-%m-%d).json.gz
```

The file holds every client name, receipt number and case detail. Don't email it or put it in a shared folder.
