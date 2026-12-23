# Install the server on a Windows office PC

Setting this up needs administrator rights on the PC. If you don't have them, [run the server on a Mac](mac-server.md) instead.

You need one PC that stays on during office hours, and two files. Download [case-server.exe](https://github.com/jyc-maker/reidwise-case-platform-downloads/releases/latest/download/case-server.exe) and [install-server.ps1](https://github.com/jyc-maker/reidwise-case-platform-downloads/releases/latest/download/install-server.ps1). Put them in a folder of their own outside any user folder, for example `C:\CaseServer`. The install script in step 4 locks that folder so only administrators can change it.

## 1. Name the PC case-server and install Tailscale

1. Download Tailscale for Windows from tailscale.com/download and install it on the server PC. Sign in to your firm's tailnet. Install it on each teammate's computer too, with the same account.
2. Open the Tailscale admin console, Machines, find the server PC, and rename it to `case-server`. Teammates then connect to `http://case-server:7420`. If you move the server to another PC later, give the new PC this name.
3. Do not forward port 7420 on the router. If Windows Firewall asks about `case-server.exe`, allow the private network only.

## 2. Install Postgres

1. Download the Postgres 16 installer for Windows from the EDB download page (enterprisedb.com/downloads/postgres-postgresql-downloads).
2. Run it with the default components. Choose a password for the `postgres` user and write it down. Keep port 5432. You do not need Stack Builder.
3. Create an empty database. In PowerShell:
   ```powershell
   & "C:\Program Files\PostgreSQL\16\bin\psql.exe" -U postgres -c "CREATE DATABASE case_platform"
   ```

Postgres runs as a Windows service and starts at boot by itself.

## 3. Create the team (first install only)

```powershell
cd C:\CaseServer
$env:DATABASE_URL = "postgres://postgres:YOUR_PASSWORD@localhost:5432/case_platform"
.\case-server.exe migrate
.\case-server.exe init --team "Your Firm" --email you@yourfirm.example --name "Your Name"
```

When you are moving from another PC, skip `init`. On the old PC, stop the server and save a backup (set `DATABASE_URL` first, as above):

```powershell
Stop-ScheduledTask CaseServer
.\case-server.exe backup --out $HOME\case-backup.json.gz
```

Copy the file to your user folder on the new PC and load it there instead of running `init`. It holds every client name and case detail, so keep it private and delete the copies when you are done.

```powershell
.\case-server.exe restore --from $HOME\case-backup.json.gz
```

Add each member in the same window. The role is `attorney`, `staff` or `admin`.

```powershell
.\case-server.exe add-member --email name@yourfirm.example --name "Full Name" --role staff
```

## 4. Run the server at startup

Open PowerShell as administrator:

```powershell
cd C:\CaseServer
Unblock-File .\install-server.ps1
Set-ExecutionPolicy -Scope Process RemoteSigned -Force
.\install-server.ps1 -DatabaseUrl "postgres://postgres:YOUR_PASSWORD@localhost:5432/case_platform"
```

The `Unblock-File` and `Set-ExecutionPolicy` lines let this window run the downloaded script. They don't change the setting for other windows.

This lets only administrators and the system change the folder (the task runs its files as SYSTEM; other users can still read and run them), writes `case-server.env` (readable by administrators and the system only), registers a scheduled task named `CaseServer` that runs `case-server serve` at startup, and starts it. Logs go to `case-server.log` in the same folder.

- Change the address with `-Bind 127.0.0.1:7420` (for example) or the database with a new `-DatabaseUrl`. Running the script again replaces the task and the env file.
- Check it: `curl http://localhost:7420/v1/health`.
- Stop and start: `Stop-ScheduledTask CaseServer`, `Start-ScheduledTask CaseServer`.
- Remove the task: `.\install-server.ps1 -Uninstall`. The env file and the database stay.

Alternative: if you prefer a Windows service, `nssm install CaseServer C:\CaseServer\case-server.exe serve` works too. Set `DATABASE_URL` in nssm's Environment tab. Do not use both.

Use only letters, numbers, `-` and `_` in the database password. The install script refuses some other characters, and the rest can break the database address.

## 5. Install the desktop app

On each computer, follow [windows-install.md](windows-install.md) or [mac-install.md](mac-install.md). Each person signs in with the server address `http://case-server:7420`.
