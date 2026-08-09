# 🛠️ The Settlers: New Allies - Crash Fix (`state.cfg`)

Easily fix startup crashes and instant Crash-to-Desktop (CTD) issues in **The Settlers: New Allies**.

---

## 🛑 Why the Game Crashed (Root Cause)
* **Display Mode Conflict:** Fullscreen and windowed settings were set to conflicting values.
* **Corrupted Refresh Rate:** Invalid Hz numerators (e.g. 239757 Hz) broke screen initialization.
* **Disabled Autodetect:** Hardware autodetection was disabled, forcing corrupted values.
* **DirectX & Buffer Mismatch:** Invalid DX12 and buffer flags caused instant crashes to desktop.

---

## 🚀 How to Fix (Simple 3-Step Guide)

### Step 1: Download the File
Download the fixed [`state.cfg`](state.cfg) file from this repository.

### Step 2: Open the Game Folder
1. Press **`Windows Key + R`** on your keyboard to open the **Run** dialog.
2. Copy and paste the following line, then press **Enter**:
   ```text
   %USERPROFILE%\Documents\My Games\The Settlers
   ```
   *(This will automatically open the correct folder on your PC)*

### Step 3: Replace the File
1. Drag and drop the downloaded **`state.cfg`** file into that folder.
2. When Windows asks, choose **Replace the file in the destination**.
3. **Launch your game!** 🎮

---

## 📄 License & Disclaimer
This is a free community-made configuration fix and guide. *The Settlers: New Allies* is a trademark of Ubisoft. Free for public use.
