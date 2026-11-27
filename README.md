# sWinRemote Companion

The free Windows app that lets **sWinRemote** on your iPhone control your PC: a mouse with a joystick, a keyboard with shortcuts, a scroll wheel, voice typing and your own custom keys.

The iPhone app sends input; this small companion app runs in the taskbar tray on your PC and performs the mouse moves, clicks and key presses.

**[⬇ Download sWinRemote-Companion.exe](https://github.com/Sephraih/sWinremore-Companion/releases/latest/download/sWinRemote-Companion.exe)** (Windows 10 or 11, 64-bit, about 50 MB, no installation needed)

---

## Setup

1. **Download** `sWinRemote-Companion.exe` (link above) and put it somewhere permanent, for example in `Documents` or `C:\Tools`. It's a single file and doesn't need to be installed.
2. **Start it.** Windows may show *"Windows protected your PC"* the first time: click **More info**, then **Run anyway** (see the [FAQ](#windows-protected-your-pc) for why).
3. **Allow it through the firewall.** When Windows Firewall asks, tick **Private networks** and click **Allow**.
4. **Check your network type.** In Windows *Settings → Network & internet → Wi-Fi or Ethernet*, your home network should be set to **Private network**. On a *Public* network, Windows blocks the iPhone.
5. **Open sWinRemote on your iPhone.** Connect the iPhone to the same Wi-Fi as the PC. Your PC appears in the list by itself; tap it.
6. **Pair.** The PC shows a 6-digit code; type it into the iPhone. This is only needed once per iPhone.

A PC connected by network cable works too, as long as it's on the same router as the iPhone's Wi-Fi.

## The tray menu

The companion lives in the taskbar tray (bottom right, possibly under the **^** arrow). Right-click its icon for:

| Item | What it does |
|---|---|
| Status and address | Whether an iPhone is connected, and the PC's IP address (for adding the PC by hand) |
| Paired iPhones | The iPhones that may connect; remove one to revoke its access |
| Start with Windows | Starts the companion when you log in |
| Restart as administrator | Lets the iPhone control admin windows such as Task Manager, until the next restart |
| Always run as administrator | The same, permanently: starts with admin rights at every login (asks Windows once) |
| Exit | Closes the companion |

## FAQ

### "Windows protected your PC"?
Windows shows this for programs that haven't been downloaded by many people yet or aren't signed with a paid certificate. Click **More info → Run anyway**. The download's SHA-256 checksum is listed on each [release](https://github.com/Sephraih/sWinremore-Companion/releases), if you want to check the file is the original.

### The iPhone doesn't find my PC
- Make sure the companion is running (tray icon).
- iPhone and PC must be on the same network (same router). Guest Wi-Fi networks usually keep devices apart.
- Your Windows network must be **Private**, and the firewall must allow the companion on private networks. If you clicked *Cancel* on the firewall prompt: *Windows Security → Firewall & network protection → Allow an app through firewall*, find **sWinRemote Companion** (or *WinRemote*) and tick **Private**.
- On the iPhone: *Settings → Privacy & Security → Local Network* must be on for sWinRemote.
- Still not listed? Add the PC by its IP address in the app. The address is shown in the tray menu.

### Task Manager (or another window) ignores the iPhone
Windows doesn't let normal programs control windows that run as administrator, and Task Manager always does. Use **Restart as administrator** or **Always run as administrator** in the tray menu.

### Can it unlock my PC or press Ctrl+Alt+Del?
No. Windows protects the lock screen, Ctrl+Alt+Del and the "Do you want to allow this app…" prompts from all remote input. The **Task Mgr** key in the app opens Task Manager directly instead.

### Keys stay pressed after the connection dropped?
They shouldn't: when the iPhone disconnects (Wi-Fi lost, app closed), the companion releases every key and mouse button the iPhone was holding.

### Is it secure?
- Only paired iPhones can control the PC. Pairing needs the 6-digit code shown on the PC, and you can remove iPhones in the tray menu at any time.
- Everything stays in your local network. Nothing is sent to the internet, and there are no accounts, no analytics, no ads.
- Input travels unencrypted inside your home network, like most PC remote apps. Don't use it on untrusted networks (hotels, public Wi-Fi).

### Which port does it use?
TCP port **47821**, plus Bonjour (mDNS) so the iPhone can find the PC.

### How do I uninstall it?
1. In the tray menu, untick **Always run as administrator** and **Start with Windows** (if you turned them on).
2. Click **Exit** and delete the `.exe`.
3. Optionally delete the folder `%APPDATA%\WinRemote`, which holds the list of paired iPhones.

## Support

Questions or problems: [open an issue](https://github.com/Sephraih/sWinremore-Companion/issues).

[Privacy policy](PRIVACY.md) · [Terms of use](TERMS.md)
