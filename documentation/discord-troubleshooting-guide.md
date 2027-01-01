# Discord Troubleshooting Guide

Troubleshooting steps for missing embeds, display problems, and a missing or unresponsive send button on Discord mobile.

Try the simplest steps first, and test Discord after each change. These steps may help, but they are not guaranteed fixes for every issue.

## 1. Clear Discord's Desktop Cache

Clearing temporary cache files may help with images, embeds, or interface elements that are loading or displaying incorrectly.

Before you begin:

- Fully quit Discord before deleting cache folders.
- Delete only the folders listed below—not the entire Discord folder.
- Skip any listed folder that does not exist.
- If a folder is in use, make sure Discord is no longer running before trying again.

### Windows

1. Right-click Discord's icon in the system tray near the clock and select **Quit Discord**. Closing the window alone may leave Discord running.
2. Press `Win + R` to open the Run dialog.
3. Enter the following path and press Enter:

   ```text
   %appdata%\discord
   ```

4. Delete these folders, if present:
   - `Cache`
   - `Code Cache`
   - `GPUCache`
5. Reopen Discord and check whether the issue is resolved.

### macOS

1. Quit Discord with `Cmd + Q`.
2. Open Finder and press `Cmd + Shift + G` to open **Go to Folder**.
3. Enter the following path and press Return:

   ```text
   ~/Library/Application Support/discord
   ```

4. Move these folders to the Trash, if present:
   - `Cache`
   - `Code Cache`
   - `GPUCache`
5. Reopen Discord and test again.

### Linux

These instructions apply to a typical native installation. Sandboxed packages, such as Flatpak or Snap, may store application data elsewhere.

1. Fully quit Discord, including any background or tray process.
2. Open your file manager and navigate to:

   ```text
   ~/.config/discord
   ```

3. Delete these folders, if present:
   - `Cache`
   - `Code Cache`
   - `GPUCache`
4. Reopen Discord and test again.

If the directory does not exist, check the data location for your installation method rather than deleting unrelated folders.

### Using Discord in a browser?

The desktop folders above do not apply to the web version. Try clearing your browser's cached files, then reload Discord. Review the browser's cleanup options carefully: clearing cookies or site data can sign you out.

## 2. Missing or Unresponsive Send Button on Mobile

If Discord's send arrow is missing, hidden, or unresponsive while you are composing a message, work through the steps below.

Do not assume the problem is a confirmed Discord bug. First check whether it affects one channel, one server, or the entire app.

### Step 1: Try Quick Interface Checks

1. Copy any unsent message somewhere safe before switching screens or restarting.
2. Tap the message field and enter a short test message.
3. Dismiss the keyboard, then tap the message field again.
4. Switch to another channel or DM, then return to the original conversation.
5. If you are using landscape mode, try portrait mode.
6. Fully close Discord and reopen it.
7. If the problem continues, restart your phone or tablet.

These are troubleshooting checks, not guaranteed fixes.

### Step 2: Check Whether the Channel Allows Messages

If the issue happens only in one channel or server, check for a permissions or access restriction before reinstalling the app.

- Ask a moderator to confirm that you can send messages in the affected channel.
- Threads use a separate **Send Messages in Threads** permission.
- Check whether you need to complete the server's verification requirements.
- Check for a timeout or a slowmode countdown.

A restriction can prevent sending messages even when the app itself is working normally. It does not necessarily explain a disappearing button.

### Step 3: Update Discord

Open the Google Play Store on Android or the App Store on iPhone/iPad and install any available Discord update. Reopen Discord and test again.

Also check for an operating-system update supported by your device. Menu names vary by manufacturer and OS version.

### Step 4: Clear Cache or Reinstall

#### Android

1. Fully close Discord.
2. Open your device's **Settings**.
3. Go to **Apps > Discord > Storage** or **Storage & cache**.
4. Tap **Clear cache**.
5. Reopen Discord and test again.

Menu names vary by device. Do not select **Clear storage** or **Clear data** for this step; those options reset local app data and can require you to sign in again.

#### iPhone / iPad

Offloading an app is not the same as resetting its data: Apple's **Offload App** option preserves documents and data.

If simpler steps have not helped, delete Discord and reinstall it from the App Store. Before doing so, make sure you can sign back in and access your authentication method or recovery codes if required. Save any unsent text or other local information you need first.

#### If Android Cache Clearing Does Not Help

Uninstall Discord, restart your device, and reinstall it from Google Play. Have your sign-in details and authentication method ready before uninstalling.

### Step 5: Test the Keyboard

If the issue appears connected to the on-screen keyboard, temporarily switch to your device's built-in keyboard and test again. Treat this as a way to narrow down the cause, not proof that your keyboard is responsible.

## 3. Still Having Trouble?

When asking XGC staff for help, include:

- Device model and operating system version.
- Discord app version.
- A short description of what happens and what you expected instead.
- Whether it happens in every channel, only in XGC, or in one specific channel or thread.
- Whether the same issue occurs on another device or in Discord's web version.
- The troubleshooting steps you have already tried.
- A screenshot or short screen recording, if useful.

Do not share passwords, login tokens, authentication codes, recovery codes, or private messages. Hide personal information before posting screenshots.

If the issue continues beyond XGC, contact [Discord Support](https://support.discord.com/hc/en-us/requests/new).

---

> Dave / Xieon — XGC Lead

## Further Reading

- [Discord Troubleshooting Guide](https://support.discord.com/hc/en-us/articles/31623498041623-Discord-Troubleshooting-Guide)
- [Clearing Discord Cache on Desktop and Mobile](https://www.howtogeek.com/686597/how-to-clear-discord-cache-files-on-desktop-and-mobile/)
- [Discord Channel Permissions](https://support.discord.com/hc/en-us/articles/10543994968087-Channel-Permissions-Settings-101)
- [Discord Threads FAQ](https://support.discord.com/hc/en-us/articles/4403205878423-Threads-FAQ)
- [Apple: Check Storage and Understand Offloading](https://support.apple.com/en-us/108429)
