# Plan: One-Click Claude Code + SSH Server Installer for Win10 LTSC IoT

## Context

You want a single file that you can drop on another Win10 LTSC IoT PC (likely the HypTronic 2-L IPC or similar industrial box), double-click, and walk away with:

1. **Claude Code** installed and ready to authenticate
2. **OpenSSH Server** running so you can SSH *into* that PC

LTSC IoT is the awkward case: no Microsoft Store, no `winget` by default, and Features-on-Demand (FoD) may or may not work depending on the LTSC build. The script has to handle both paths and not silently fail.

Decisions confirmed:
- SSH = **Server** (incoming, port 22)
- Auth = **interactive `claude` login** on first run (no API key in the file)
- Internet = **full access**
- Privileges = **admin available** (self-elevate via UAC)

## Visibility / "Hidden Terminal" Behavior

Worth stating explicitly because it's not obvious: **SSH sessions on Windows OpenSSH are already invisible to the console user.** `sshd` is a Windows service running in session 0; the shell it spawns for your SSH connection lives in a non-interactive session that cannot draw on the physical desktop. So when you SSH into the HypTronic (or whatever), nothing pops up on its monitor — no window, no taskbar flash, no notification. The operator looking at the TubePro HMI sees nothing.

Caveats (be aware, not deal-breakers):
- `sshd.exe` + your `powershell.exe` are visible in **Task Manager** to anyone with admin rights
- Port 22 listening is visible in **`netstat`** and **Services.msc** shows "OpenSSH SSH Server"
- SSH logins are recorded in **Event Viewer → Applications and Services → OpenSSH**

You chose "default — standard config", so the script does not obfuscate any of these. It relies on the session-0 isolation alone, which is enough to keep the physical monitor clean.

## Deliverable

**Two files** in one ZIP (or just two files copied together):

1. `Setup-ClaudeCode-SSH.cmd` — the one-click installer (double-click this)
2. `runh.ps1` — hidden-GUI helper, installed by the script to `C:\Program Files\ClaudeKit\` and added to system PATH

A `.cmd` is the right format because:
- Double-click works natively (no ExecutionPolicy issues, no "opens in Notepad" trap that `.ps1` has)
- Self-elevates via UAC with a small PowerShell shim
- Embeds PowerShell blocks inline for the parts CMD can't do cleanly (Add-WindowsCapability, firewall rule, registry edit)

User flow: copy file to target PC → double-click → click "Yes" on UAC → wait ~3-5 min → done. Final step is the user typing `claude` in a new terminal to complete OAuth.

## Script Behavior (in order)

1. **Self-elevate.** Detect non-admin, relaunch via `powershell Start-Process -Verb RunAs`, exit original.
2. **Start transcript log** at `%TEMP%\claude-ssh-setup.log` so failures are debuggable.
3. **Install Node.js LTS** (required by Claude Code — needs Node 18+, install Node 20 LTS):
   - Download `node-v20.x.x-x64.msi` from `https://nodejs.org/dist/latest-v20.x/` via `Invoke-WebRequest`
   - Install silently: `msiexec /i node.msi /qn /norestart`
   - Refresh `PATH` in the current process so `npm` is callable without restart (read `HKLM\...\Environment` + `HKCU\...\Environment` and rebuild `$env:PATH`)
4. **Install Claude Code globally:** `npm install -g @anthropic-ai/claude-code`
5. **Enable OpenSSH Server** with two-tier fallback:
   - **Tier 1 (preferred):** `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
   - **Tier 2 (LTSC IoT fallback if FoD fails):** Download Win32-OpenSSH portable from `https://github.com/PowerShell/Win32-OpenSSH/releases/latest`, extract to `C:\Program Files\OpenSSH`, run bundled `install-sshd.ps1`
6. **Configure sshd:**
   - `Set-Service -Name sshd -StartupType Automatic`
   - `Start-Service sshd`
   - `Set-Service -Name ssh-agent -StartupType Automatic; Start-Service ssh-agent`
   - Set default shell to PowerShell via registry: `HKLM:\SOFTWARE\OpenSSH\DefaultShell = C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`
7. **Open firewall port 22:** `New-NetFirewallRule -Name sshd -DisplayName "OpenSSH Server (sshd)" -Service sshd -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22` (idempotent — check existing rule first)
8. **Install hidden-launch helper (`runh.ps1`):**
   - Create directory `C:\Program Files\ClaudeKit\`
   - Write `runh.ps1` to that directory. Contents (final form):
     ```powershell
     # runh.ps1 — launch a process detached & hidden from any visible window
     # Usage from SSH:  runh notepad.exe
     #                  runh "C:\path\to\app.exe" arg1 arg2
     param([Parameter(Mandatory, ValueFromRemainingArguments)] [string[]] $Cmd)
     $exe  = $Cmd[0]
     $args = if ($Cmd.Length -gt 1) { $Cmd[1..($Cmd.Length-1)] } else { @() }
     Start-Process -FilePath $exe -ArgumentList $args -WindowStyle Hidden -PassThru |
         Select-Object Id, ProcessName, StartTime
     ```
   - Add `C:\Program Files\ClaudeKit\` to system `PATH` (so `runh` works in any SSH session)
   - Write a tiny `runh.cmd` shim in the same dir so it can be called without `.ps1`:
     ```
     @powershell -NoProfile -ExecutionPolicy Bypass -File "%~dp0runh.ps1" %*
     ```
   - **Important caveat to document in the script's summary output:** GUI apps launched from an SSH session run in session 0 and *cannot interact with the physical desktop* anyway. If you ever need to drive the physical HMI desktop (e.g., touch the live TubePro window) you'll need PsExec with `-s -i <session>` — that's a separate tool, out of scope here. The `runh` helper is for launching detached background processes (services, daemons, watchers) without tying up your SSH shell.

9. **Verify and print a summary:**
   - `node --version`, `npm --version`, `claude --version`
   - `Get-Service sshd, ssh-agent | Format-Table`
   - The machine's LAN IP (`Get-NetIPAddress -AddressFamily IPv4`)
   - Sample connect command: `ssh <user>@<ip>`
   - Reminder: open a new terminal and run `claude` to do the OAuth flow
   - Note that `runh <cmd>` is now available in any SSH session for hidden background launches
10. **`pause`** at the end so the user can read the summary before the window closes.

## Idempotency

Re-running the script must be safe:
- Skip Node install if `node --version` returns ≥ 18
- Skip Claude Code install if `npm list -g @anthropic-ai/claude-code` finds it (or just `npm install -g` again — it upgrades)
- Skip FoD install if `Get-WindowsCapability` shows OpenSSH.Server already `Installed`
- Skip firewall rule creation if `Get-NetFirewallRule -Name sshd` exists

## Edge Cases to Handle

- **`Add-WindowsCapability` returns "0x800f0954"** (WSUS misconfig on locked-down LTSC) → trigger Tier 2 fallback automatically.
- **Node MSI URL 404** (Node version bumps) → script resolves latest via `https://nodejs.org/dist/index.json` rather than hardcoding a version.
- **`npm install -g` PATH issue** — global npm dir is `%APPDATA%\npm`, which the Node MSI adds to user PATH. Script appends it to system PATH if missing so it's available in SSH sessions too.
- **Network proxy** — out of scope per user's "full internet" answer; documented as a future flag.

## Files to Be Created (on your current machine, ready to copy)

- `C:\Users\Dank\ClaudeKit\Setup-ClaudeCode-SSH.cmd` — the installer (double-click target)
- `C:\Users\Dank\ClaudeKit\runh.ps1` — staged here for inclusion; the installer copies it to `C:\Program Files\ClaudeKit\` on the target

Copy the whole `ClaudeKit` folder to the target PC (USB / network share) and double-click the `.cmd`. The installer reads `runh.ps1` from its own folder (`%~dp0`), so they must stay together. No internet-fetched assets except Node.js and (if needed) Win32-OpenSSH — everything else is local.

## Verification (end-to-end test)

After running on the target PC:

1. **Local checks** (run on the target PC):
   ```
   node --version          → v20.x.x
   npm --version           → 10.x.x
   claude --version        → prints version
   Get-Service sshd        → Status: Running
   Get-NetFirewallRule -Name sshd  → Enabled: True
   ```
2. **Remote SSH check** (from your other PC):
   ```
   ssh <username>@<target-ip>
   ```
   Should land you in a PowerShell prompt on the target.
3. **Claude Code check** (on target, either local console or over SSH):
   ```
   claude
   ```
   Should launch the OAuth flow, open a browser, and after login drop you into the REPL.
4. **Hidden-launch helper check** (from your SSH session):
   ```
   runh notepad.exe
   Get-Process notepad
   ```
   The first command should return immediately with a process record; the second should show notepad running. Nothing appears on the target's monitor.
5. **Console-invisibility sanity check:** while connected over SSH, ask whoever's at the target PC (or check via Remote Desktop in another window) whether anything shows on the physical screen. It shouldn't.

## Out of Scope (call out before approval)

- No API-key baking (you chose interactive login)
- No SSH client install on the target (server only)
- No SSH key provisioning — initial auth is password-based; you can add `~/.ssh/authorized_keys` afterward
- No proxy handling
- No domain-join / AD scenarios
- No "drive the physical desktop from SSH" capability — SSH lands in session 0, the HMI runs in session 1, and they don't share a screen. If you ever need that bridge (e.g., to interact with TubePro's running window), it requires PsExec / scheduled tasks and is a separate tool

## Critical Reference Points

- Claude Code install command: `npm install -g @anthropic-ai/claude-code` (per current Anthropic docs)
- Node.js LTS download index: `https://nodejs.org/dist/index.json`
- Win32-OpenSSH releases (Tier 2 fallback): `https://github.com/PowerShell/Win32-OpenSSH/releases/latest`
- OpenSSH FoD name on Win10 LTSC: `OpenSSH.Server~~~~0.0.1.0`
