# Warzone Mobile Recompiled

Community preservation project for **Call of Duty: Warzone Mobile 3.10** with the **Lab mod**, playable offline with bots now that the official servers are gone:

- **PC (Windows):** a static recompilation of the Android game into a native Windows program, with keyboard + mouse and controller support, PC-style menus and graphics settings.
- **Android:** the same mod features added to the Lab mod APK: a launcher at start, PC-style menus when a controller is connected, more settings and automatic mod updates.

Both versions have local matches with bots (multiplayer modes and Battle Royale), loadouts and operators, and hosting or joining games by IP address.

> **No game files are distributed here.** You need your own copy of the Warzone Mobile 3.10 Lab mod `.apks`. The PC version is built from it on your PC and the Android version is patched from it on your phone. The game's content is downloaded from the game's own servers. Not affiliated with Activision.

---

## PC (Windows)

**You need:**
- Windows 10 / 11, 64-bit;
- a GPU with Vulkan;
- about 10 GB free for the install plus about 16 GB for the game content;
- your Warzone Mobile 3.10 Lab `.apks`.

**Install:**

1. Download the newest `WZM-RCxx.zip` from [Releases](../../releases/latest) and unzip it anywhere.
2. Start **`WZM Launcher.exe`**.
3. Drop your `.apks` onto the launcher (or press Browse), then press **Install**. Install runs three steps:
   - the compiler (about 1 GB, downloaded once);
   - building the game from your `.apks` (20–60 minutes, depending on the CPU);
   - downloading the game content (about 16 GB free needed; it resumes where it stopped).
4. Press **Play**.

**Updates:** the launcher shows new releases and installs them for you.

**In the game:** **F10** opens the PC settings (graphics, mouse, keys, controller).

---

## Android

**You need:**
- the phone or handheld you play the Lab mod on (64-bit ARM);
- your Warzone Mobile 3.10 Lab `.apks` on that device;
- [SAI – Split APKs Installer](https://github.com/Aefyr/SAI) to install it.

**Install:**

1. On the phone, open the **patcher**: **https://warzone-mobile-recompiled.github.io/wzm-releases/android/**
2. **PICK FILE(S)** → choose your Lab `.apks` (or select all of its `.apk` files).
3. **PATCH**: adds the mod and signs the APKs with your own key, kept in the browser. It takes a few minutes. Everything happens on the phone; nothing is uploaded.
4. **SAVE .APKS**, then open the saved file with **SAI** and install it.
   - If the Lab app is already installed with a different signature, uninstall it first. The game then downloads its content again on the first start.
5. Start the game. The **launcher** shows the patch notes, the mod and content status, and **PLAY**.

**Updates:** mod updates download by themselves; the launcher shows them, and they apply at the next start. You only need to patch again for a new APK.

**Keep your key:** in the patcher, **EXPORT KEY** saves your signing key. With the same key, a later patched APK installs over the old one without uninstalling.

---

## Downloads

| What | Where |
|---|---|
| PC release (launcher + build files) | [Latest release](../../releases/latest): `WZM-RCxx.zip` |
| Android patcher | https://warzone-mobile-recompiled.github.io/wzm-releases/android/ |
| Android mod bundle (used by the game's updater) | [`android` release](../../releases/tag/android) |
