# Remote access Claude phone to PC

- **Created:** 2026-04-02 14:33:28 UTC
- **Updated:** 2026-04-02 14:48:16 UTC
- **Messages:** 16

---

### You

I WANT TO REMOTE CLAUDE FROM MY PHONE TO MY PC

### Claude

Here are the main ways to access Claude from your phone and have it help with things on your PC:

**Option 1: Use Claude on both devices (simplest)**
Just open Claude on your phone at claude.ai or the mobile app — your conversations sync across devices, so you can start on phone and continue on PC.

**Option 2: Claude Code (for dev/terminal control)**
If you want Claude to actually run commands on your PC, Claude Code lets you run an AI agent in your PC's terminal. You'd SSH into your PC from your phone to interact with it.

**Option 3: Screen sharing + Claude**
Use a remote desktop app (like AnyDesk, TeamViewer, or RustDesk) on your phone to control your PC screen, then use Claude in the browser on your PC — effectively "remoting" Claude's full desktop interface.

---

What are you actually trying to do? For example:

- **Run code or terminal commands** on your PC from your phone?
- **Continue a Claude conversation** across devices?
- **Automate tasks** on your PC?

Knowing your goal will help me point you to the right setup.

### You

OPTION 2

### Claude

Here's how to set up **Claude Code via SSH** so you can control your PC terminal from your phone:

---

## What You Need

1. **Your PC** — with Claude Code installed
2. **Your phone** — with an SSH client app
3. **Both on the same network** (or port forwarding for remote access)

---

## Step 1: Install Claude Code on Your PC

Open your PC terminal and run:

```bash
npm install -g @anthropic/claude-code
```

Then authenticate:

```bash
claude
```

It will prompt you to log in with your Anthropic account.

---

## Step 2: Enable SSH on Your PC

**Windows:**
- Go to **Settings → System → Optional Features → Add a feature**
- Install **OpenSSH Server**
- Then in PowerShell (as Admin):
```powershell
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

**Linux:**
```bash
sudo apt install openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
```

**Mac:**
- Go to **System Settings → General → Sharing**
- Enable **Remote Login**

---

## Step 3: Find Your PC's Local IP

**Windows:** Run `ipconfig` → look for `IPv4 Address`
**Linux/Mac:** Run `ip a` or `ifconfig`

Example: `192.168.1.105`

---

## Step 4: Install SSH App on Your Phone

| Platform | Recommended App |
|----------|----------------|
| Android | **JuiceSSH** or **Termius** |
| iOS | **Termius** or **SSH Files** |

---

## Step 5: Connect from Your Phone

In your SSH app:
- **Host:** `192.168.1.105` (your PC's IP)
- **Port:** `22`
- **Username:** your PC username
- **Password:** your PC password

Once connected, just run:

```bash
claude
```

And you're controlling Claude Code on your PC from your phone!

---

## Bonus: Access from Outside Your Home Network

If you want to connect from **anywhere** (not just home Wi-Fi), you'll need either:
- **Port forwarding** on your router (forward port 22 to your PC)
- Or use **Tailscale** (easiest — free VPN mesh, no port forwarding needed)

---

Want help with any specific step?

*[Claude used a tool]*

### You

npm install -g @anthropic/claude-code
npm error code E404
npm error 404 Not Found - GET https://registry.npmjs.org/@anthropic%2fclaude-code - Not found
npm error 404
npm error 404  The requested resource '@anthropic/claude-code@*' could not be found or you do not have permission to access it.
npm error 404
npm error 404 Note that you can also install from a
npm error 404 tarball, folder, http url, or git url.
npm error A complete log of this run can be found in: C:\Users\admin\AppData\Local\npm-cache\_logs\2026-04-02T14_34_21_129Z-debug-0.log

### Claude

The package name changed. Use this instead:

```bash
npm install -g @anthropic-ai/claude-code
```

That's `@anthropic-ai` not `@anthropic`. Try that and let me know if it works!

### You

CLAUDE CODE REMOTE FROM PHONE TO VSCODE

### Claude

For controlling **Claude Code in VS Code from your phone**, here's the best approach:

---

## Best Option: VS Code Server + SSH from Phone

### Step 1: Install Claude Code Extension in VS Code
In VS Code, go to Extensions and search:
```
Claude Code
```
Install the official **Claude Code** extension by Anthropic.

---

### Step 2: Enable VS Code Remote / Code Server on PC

**Option A — VS Code Tunnel (Easiest, no SSH needed):**

In VS Code, press `Ctrl+Shift+P` and type:
```
Remote Tunnels: Turn on Remote Tunnel Access
```
- Sign in with GitHub or Microsoft account
- VS Code gives you a **tunnel URL**
- Open that URL on your phone browser — full VS Code in browser!

Then just use the **Claude Code panel** inside VS Code from your phone browser.

---

**Option B — SSH into PC + open VS Code terminal:**

Same SSH setup as before, but once connected run:
```bash
cd your-project-folder
claude
```
Claude Code runs in the terminal, you type from your phone.

---

## Recommended: VS Code Tunnel

This is the cleanest approach because:
- ✅ No port forwarding needed
- ✅ Full VS Code UI on phone browser
- ✅ Claude Code sidebar works
- ✅ See files, terminal, everything

### Quick Start:
1. In VS Code on PC → `Ctrl+Shift+P` → `Remote Tunnels: Turn on Remote Tunnel Access`
2. Sign in with GitHub
3. On your phone, go to: **[vscode.dev](https://vscode.dev)**
4. Connect to your tunnel
5. Open terminal in VS Code → run `claude`

---

Want me to walk through any of these steps in more detail?

*[Claude used a tool]*

### You

NOW I RUN CLAUDE ON MY PROJECT BUT HOW I TELL IT FROM MY PHONE

### Claude

Once Claude Code is running on your PC (via SSH or VS Code tunnel), you just **type your instructions directly in the terminal from your phone.**

---

## How It Works

Once connected via SSH on your phone and you ran `claude` inside your project folder:

Your phone SSH terminal becomes the **input** — just type what you want Claude to do:

```
> add a search filter to the transaction report
> fix the bug in paging_a2a.php line 45
> explain what this function does
> create a new API endpoint for merchant list
```

Claude reads your project files, makes changes, and shows you the output — all on your PC, controlled from your phone.

---

## Tips for Typing from Phone

| Tip | Detail |
|-----|--------|
| **Keep instructions clear** | Type exactly what file and what change |
| **Use short commands** | `fix login bug in auth.php` |
| **Ask before it changes** | Start with `explain...` before `edit...` |
| **Undo if needed** | Claude Code uses git — run `git diff` to review |

---

## Example Workflow from Your Phone

```
# You type on phone:
> look at report_detail_paginated.php and explain the caching logic

# Claude reads the file and explains it

> now add a 30-second cache expiry to the file cache

# Claude edits the file on your PC automatically
```

---

That's it — your phone SSH terminal **is** the Claude interface. No special app needed beyond your SSH client.

Want help with a specific task you want to run on your project?

### You

HOW

### Claude

On your phone SSH app (e.g. Termius or JuiceSSH):

## 1. Connect to your PC
Fill in:
- **Host:** your PC IP (e.g. `192.168.1.105`)
- **Port:** `22`
- **Username:** your Windows username
- **Password:** your Windows password

Hit **Connect.**

---

## 2. Navigate to your project
```bash
cd C:/xampp/htdocs/your-project-folder
```

---

## 3. Run Claude
```bash
claude
```

---

## 4. Start typing instructions
```
> fix the pagination in paging_a2a.php
```

Claude will read and edit files on your PC in real time.

---

**That's the whole flow.** Which step are you stuck on?

### You

RUN FROM THE FUCKING PHONE I TELL MY TO RUN

### Claude

You want to **start Claude Code FROM your phone** — no touching the PC at all.

---

## On Your Phone (Termius/JuiceSSH):

**1. Connect to PC via SSH**

**2. Go to your project:**
```bash
cd C:/xampp/htdocs/your-project-folder
```

**3. Run Claude:**
```bash
claude
```

**4. Now just type your instruction:**
```
fix the pagination in paging_a2a.php
```

---

That's it. Your phone keyboard = Claude's input. Everything happens on your PC automatically.

**Are you getting an error when you run `claude` or are you not connected yet?**

### You

ARE SERACH ON INTERNET YET HOW ABOUT /REMOTE LIKE THAT WHY NOT TELL

### Claude

You're right, let me search for the correct command!

*[Claude used a tool]*

Sorry for not knowing this earlier! There is an **official built-in command** for this. Here's how:

---

## On Your PC — Run This in Terminal:

```bash
claude --remote-control
```

Or the short version:
```bash
claude --rc
```

This starts a Remote Control session. It displays a **session URL** and you can press **Spacebar** to show a **QR code** for quick phone access.

---

## On Your Phone:

1. **Scan the QR code** with your phone camera
2. **Claude app opens** automatically
3. Tap **sidebar → Code** → find your session
4. Start typing instructions!

---

## Requirements:

- Claude Code **v2.1.52 or later** — check with `claude --version`
- **Claude Max subscription** ($100/month) — Pro access coming soon

---

## Already Inside a Claude Session?

Type `/remote-control` or `/rc` inside the session — it carries over your current conversation and shows the QR code.

---

That's it — no SSH needed! Do you have a Claude Max subscription?
