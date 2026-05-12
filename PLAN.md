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
3. **Network smoke test.** `Test-NetConnection nodejs.org -Port 443 -InformationLevel Quiet` and the same for `github.com`. If either fails, write the error, pause, exit non-zero — better to fail loud and early than half-install.
4. **Install Node.js LTS** (Claude Code requires Node 18+; we install **Node 22 LTS** — Node 20 hit EOL 2026-04-30, Node 22 is Maintenance LTS until 2027-04-30 and the safest current target for LTSC IoT):
   - Resolve exact filename via `https://nodejs.org/dist/index.json` (avoid hardcoded version drift), then download `node-v22.x.x-x64.msi` from `https://nodejs.org/dist/latest-v22.x/` via `Invoke-WebRequest`
   - Install silently: `msiexec /i node.msi /qn /norestart`
   - Refresh `PATH` in the current process and persist cleanly with dedup + `WM_SETTINGCHANGE` broadcast:
     ```powershell
     function Refresh-Path {
       $m = [Environment]::GetEnvironmentVariable('Path','Machine')
       $u = [Environment]::GetEnvironmentVariable('Path','User')
       $env:PATH = (($m, $u) -join ';')
     }
     function Add-ToMachinePath([string]$Dir) {
       $cur = [Environment]::GetEnvironmentVariable('Path','Machine')
       $parts = $cur -split ';' | Where-Object { $_ -and ($_ -ne $Dir) }
       $new = (($parts + $Dir) -join ';')
       if ($new -ne $cur) {
         [Environment]::SetEnvironmentVariable('Path', $new, 'Machine')
         $sig = '[DllImport("user32.dll", SetLastError=true, CharSet=CharSet.Auto)] public static extern IntPtr SendMessageTimeout(IntPtr hWnd, uint Msg, UIntPtr wParam, string lParam, uint fuFlags, uint uTimeout, out UIntPtr lpdwResult);'
         $type = Add-Type -MemberDefinition $sig -Name NativeMethods -Namespace Win32 -PassThru
         [UIntPtr]$out = [UIntPtr]::Zero
         [void]$type::SendMessageTimeout([IntPtr]0xffff, 0x1A, [UIntPtr]::Zero, 'Environment', 2, 5000, [ref]$out)
       }
       Refresh-Path
     }
     ```
     Call `Add-ToMachinePath 'C:\Program Files\nodejs\'` after the MSI completes (safety net in case the MSI's own PATH edit didn't take), then `Refresh-Path` so `npm` is callable in the current process.
5. **Install Claude Code globally:** `npm install -g @anthropic-ai/claude-code` (always — npm upgrades cleanly, so re-runs are safe and we always end on the current version).
6. **Enable OpenSSH Server** with verified two-tier fallback. The trigger for fallback is **outcome verification**, not exit code alone — LTSC IoT has been observed to report capability install success while leaving the `sshd` service unregistered.
   - **Tier 1 (preferred):** `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`, wrapped in `try/catch`. Then re-query state. Fall through to Tier 2 if any of:
     - The call threw.
     - `Get-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0` doesn't report `State : Installed`.
     - `Get-Service sshd -ErrorAction SilentlyContinue` returns `$null`.

     Known LTSC failure codes to log for diagnostics: `0x800f0954` (WSUS-managed update channel), `0x800f081f` (source files missing), `0x800f0950`, `0x80073701`.
   - **Tier 2 (LTSC IoT fallback):** Fetch the `OpenSSH-Win64.zip` asset via `https://api.github.com/repos/PowerShell/Win32-OpenSSH/releases/latest` (parse JSON, match `assets[].browser_download_url` ending in `OpenSSH-Win64.zip`). `Expand-Archive` to `C:\Program Files\OpenSSH`. Run `& 'C:\Program Files\OpenSSH\install-sshd.ps1'`. Verify `Get-Service sshd` exists before proceeding.
7. **Configure sshd:**
   - `Set-Service -Name sshd -StartupType Automatic`
   - `Start-Service sshd`
   - `Set-Service -Name ssh-agent -StartupType Automatic; Start-Service ssh-agent`
   - Set default shell to PowerShell via registry: `HKLM:\SOFTWARE\OpenSSH\DefaultShell = C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`
8. **Open firewall port 22:** `New-NetFirewallRule -Name sshd -DisplayName "OpenSSH Server (sshd)" -Service sshd -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22` (idempotent — check existing rule first)
9. **Install hidden-launch helper (`runh.ps1`):**
   - Create directory `C:\Program Files\ClaudeKit\`
   - Write `runh.ps1` to that directory. Contents (final form):
     ```powershell
     # runh.ps1 — launch a process detached & hidden from any visible window
     # Usage from SSH:  runh notepad.exe
     #                  runh "C:\path\to\app.exe" arg1 arg2
     param([Parameter(Mandatory, ValueFromRemainingArguments)] [string[]] $Cmd)
     $exe  = $Cmd[0]
     $rest = if ($Cmd.Length -gt 1) { $Cmd[1..($Cmd.Length-1)] } else { @() }
     $sp = @{ FilePath = $exe; WindowStyle = 'Hidden'; PassThru = $true }
     if ($rest.Count -gt 0) { $sp.ArgumentList = $rest }
     Start-Process @sp | Select-Object Id, ProcessName, StartTime
     ```
     (Renamed `$args` → `$rest` so we don't shadow PowerShell's automatic `$args`; only set `ArgumentList` when there are args, since `Start-Process` throws on an empty array in some Windows PowerShell builds.)
   - Add `C:\Program Files\ClaudeKit\` to system `PATH` via `Add-ToMachinePath` (defined in Step 4) so `runh` works in any SSH session
   - Write a tiny `runh.cmd` shim in the same dir so it can be called without `.ps1`:
     ```
     @powershell -NoProfile -ExecutionPolicy Bypass -File "%~dp0runh.ps1" %*
     ```
   - **Important caveat to document in the script's summary output:** GUI apps launched from an SSH session run in session 0 and *cannot interact with the physical desktop* anyway. If you ever need to drive the physical HMI desktop (e.g., touch the live TubePro window) you'll need PsExec with `-s -i <session>` — that's a separate tool, out of scope here. The `runh` helper is for launching detached background processes (services, daemons, watchers) without tying up your SSH shell.

10. **Verify and print a summary:**
    - `node --version`, `npm --version`, `claude --version`
    - `Get-Service sshd, ssh-agent | Format-Table`
    - The machine's LAN IP (`Get-NetIPAddress -AddressFamily IPv4`)
    - Sample connect command: `ssh <user>@<ip>`
    - Reminder: open a new terminal and run `claude` to do the OAuth flow
    - Note that `runh <cmd>` is now available in any SSH session for hidden background launches
    - **Password-set check:** parse `net user $env:USERNAME | Select-String 'Password required'`. If "No", print a loud warning that **OpenSSH password auth refuses blank-password accounts** — the user must either run `net user $env:USERNAME *` to set one or drop an `~/.ssh/authorized_keys` for key-based auth. (LTSC IoT boxes commonly ship with autologin + blank password.)
11. **`pause`** at the end so the user can read the summary before the window closes.

## Idempotency

Re-running the script must be safe:
- Skip Node install if `node --version` returns **≥ 22** (previously `≥ 18` — would have left an EOL Node 20 in place on a re-run).
- Always run `npm install -g @anthropic-ai/claude-code` — npm upgrades cleanly and the call is cheap; simpler than parsing `npm list -g --json`.
- Skip Tier 1 attempt if `Get-WindowsCapability` already shows `OpenSSH.Server` as `Installed` **and** `Get-Service sshd` exists. Otherwise run Tier 1 and verify the outcome (Step 6); fall through to Tier 2 on any failure mode.
- Skip firewall rule creation if `Get-NetFirewallRule -Name sshd -ErrorAction SilentlyContinue` returns a rule.
- Always overwrite `C:\Program Files\ClaudeKit\runh.ps1` and `runh.cmd` — cheap, and ensures bug fixes to the helper actually ship on re-run.
- PATH appends use `Add-ToMachinePath` (Step 4), which dedups before writing, so re-runs don't grow PATH.

## Edge Cases to Handle

- **`Add-WindowsCapability` returns "0x800f0954"** (WSUS misconfig on locked-down LTSC) → trigger Tier 2 fallback automatically.
- **Node MSI URL 404** (Node version bumps) → script resolves latest via `https://nodejs.org/dist/index.json` rather than hardcoding a version.
- **`npm install -g` PATH issue** — npm's global dir is `%APPDATA%\npm` (per-user). The Node MSI adds it to user PATH, so SSH sessions logging in as the same user pick it up automatically. If a sysadmin SSHes in as a different account, they'll need `npm config get prefix` to find binaries, or we'd have to install Claude Code to a machine-wide location via `npm config set prefix 'C:\Program Files\npm-global'` first — out of scope for this build but worth noting.
- **Network proxy** — out of scope per user's "full internet" answer; documented as a future flag.

## Files to Be Created (on your current machine, ready to copy)

- `C:\Users\Dank\ClaudeKit\Setup-ClaudeCode-SSH.cmd` — the installer (double-click target)
- `C:\Users\Dank\ClaudeKit\runh.ps1` — staged here for inclusion; the installer copies it to `C:\Program Files\ClaudeKit\` on the target

Copy the whole `ClaudeKit` folder to the target PC (USB / network share) and double-click the `.cmd`. The installer reads `runh.ps1` from its own folder (`%~dp0`), so they must stay together. No internet-fetched assets except Node.js and (if needed) Win32-OpenSSH — everything else is local.

## Verification (end-to-end test)

After running on the target PC:

1. **Local checks** (run on the target PC):
   ```
   node --version          → v22.x.x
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
