# LunaReach user guide

LunaReach is for helping someone on their Windows computer from a distance. The person being helped approves every connection on their own screen, and the helper can do only what was allowed.

## Install

1. Download `LunaReach_Setup_vX.Y.Z.exe` from lunasoft.az or from the GitHub Releases page.
2. Choose the setup language and follow the steps. The "unattended access service" option is needed only if you want to reach this computer when nobody is at it (LunaReach Pro).
3. After setup LunaReach opens and shows your 9-digit ID.

For one-time help there is also `LunaReach.QuickSupport_vX.Y.Z.exe`, which needs no installation. It shows only the ID and the approval window, keeps nothing on the computer and gets a new ID every time it starts.

## Get support

1. On **Get support**, tell your helper the digits under **Your ID**, or send them with **Copy**.
2. When the helper connects, the **Connection request** window opens. It shows who is connecting and what they ask for: seeing your screen (always), **Control with mouse and keyboard**, **Files and clipboard**, a TCP tunnel and a direct connection.
3. Compare the verification code with the code on your helper's screen. If the codes differ, choose **Reject**.
4. Keep only the permissions you want and choose **Allow**. If you do not answer, the request is rejected automatically after a short time.

While a session runs, the "Your screen is being shared" bar stays at the top of the screen. From it you can stop control, files or the tunnel separately, extend the session or end it with **Stop**. Ctrl+Alt+End also ends the session at once.

**Stay safe:** give your ID only to a helper you called yourself. Anyone who calls you as a "bank", "Microsoft" or "police" employee and asks to connect to your computer is a scammer. Close such a request with **Block** and **Block and report as a scam**.

## Give support

1. On **Give support**, type the 9 digits into **Computer ID**.
2. Choose the permissions you need: **Control**, **Files and clipboard**, **TCP tunnel**.
3. Choose **Connect** and read the verification code on your screen to the other person.
4. After approval the session window opens.

In the session window:

- **Monitor**: switch monitors, **Fit to window**, **Actual size (1:1)**, zoom in and out.
- **Special keys**: Task Manager, Win, Win+R, Alt+Tab, Alt+F4 and more. If the keyboard layouts differ, turn on **Type characters**.
- **Files**: copy a file or folder on your computer and paste it on the remote one (or the other way round). Transfers can be paused and cancelled.
- **Chat**: encrypted messages that are gone when the session ends.
- **Full screen** (F11) and **End**.

Computers you connect to stay in the **Address book**. You can name them, add them to favorites or remove them. Removing one also removes its saved password and trusted key, so the next connection checks the computer again.

## TCP tunnel

When the helper needs to reach one device in the network (for example a PLC or a web panel):

1. On the computer being helped: **Settings** > **Network** > **Allow a TCP tunnel**, then enter the device's IP address and port under **Tunnel destination**.
2. On the helper's computer: **Local port for tunnels** (for example 1502).
3. The helper connects with the **TCP tunnel** permission and points their program at `127.0.0.1:1502`.

The tunnel opens only to the address the person being helped entered.

## Unattended access (Pro)

To reach your own computers, or computers you look after, when nobody is at them:

1. Connect the two computers once the normal way, with approval.
2. On the remote computer: **Settings** > **Unattended access** > **Allow access with a password**, then set a password of at least 12 characters. Under **Who may use the password**, list the IDs that may use it.
3. **Mouse and keyboard** and **Files and clipboard** are turned on separately for password sessions.
4. The helper types the password when connecting. With **Remember password** it is not asked again.

After five wrong passwords that device is locked out for a while. **Lock the computer when a session ends** locks the computer after a password session.

## Free edition and LunaReach Pro

- **Free:** attended support, 30 minutes a day on the computer giving support. When the time is used up the session ends; it starts again the next day.
- **Pro:** no time limit, unattended password access, file transfer, TCP tunnels and several sessions at once.

A license is per computer. Enter the key under **Settings** > **General** > **License** and choose **Activate**. To move a license to another computer, free it in your lunasoft.az account. The license works offline and is checked online from time to time.

## Settings

- **General**: start with Windows, automatic updates, version, license, help and support.
- **Security**: session length (15 minutes to 8 hours), this computer's fingerprint, saved passwords, blocked computers.
- **Network**: direct connections, TCP tunnel.
- **Advanced**: video compression with the graphics card, administrator mode, diagnostic report, session history (CSV).

## Troubleshooting

- **"No connection to the LunaReach service"**: check the internet connection and the firewall. LunaReach uses HTTPS (port 443).
- **Video is slow**: set the quality to **Speed** in the session window or lower the video limit.
- **Programs running as administrator do not respond**: on the computer being helped, **Settings** > **Advanced** > **Administrator mode** > **Restart**.
- **Contact support**: **Settings** > **Advanced** > **Diagnostic report** > **Export**, and send the file through lunasoft.az/contact. The report contains no passwords and no screen content.
