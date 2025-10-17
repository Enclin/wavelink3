# 🎧 Wave Link Service Control Scripts

### 🧩 Short Description
Windows batch scripts to **stop or restart the Elgato Wave Link service**, allowing you to **restore default Windows audio devices** when Wave Link causes crashes, missing outputs, or driver conflicts (especially with interfaces like the **EVO4**).



## ⚙️ Repository Contents

| File | Description |
|------|--------------|
| **`StopWaveLinkService.bat`** | Stops the `WaveLinkSEService` and restores default Windows audio devices. |
| **`StartWaveLinkService.bat`** | Restarts the Wave Link service cleanly. |



## 🧭 Installation

1. Download both `.bat` files from this repository.  
2. Copy them into a convenient folder, e.g. `C:\Tools\WaveLinkFix`.  
3. *(Optional)* Create desktop shortcuts for quick access.  



## ▶️ Usage

### 🔹 To **disable Wave Link** and return to default Windows devices:
1. Right-click `StopWaveLinkService.bat` → **Run as administrator**  
2. Wait a few seconds — the `WaveLinkSEService` will stop and Windows will re-enable your default playback and recording devices.  

### 🔹 To **restart Wave Link**:
1. Right-click `StartWaveLinkService.bat` → **Run as administrator**  
2. The Wave Link service will restart, bringing back your virtual Elgato channels.  



## 🧰 Notes

- Administrator rights are required since the scripts control Windows services.  
- These scripts **do not uninstall** anything — they only stop or restart the Wave Link service.  
- Handy when:
  - Wave Link crashes or fails to open  
  - Audio devices disappear after using external interfaces (e.g., EVO4)  
  - Windows defaults are not restored properly  



## 💡 Example Use Case

> 1 You plug in your EVO4 and Wave Link 3 crashes —  
> simply run **`StopWaveLinkService.bat`** to recover normal audio output,  
> and **`StartWaveLinkService.bat`** when you need Wave Link again.

> 2 You close Wave Link 3, but your system or web browser audio stays silent —
>sound is still routed to the Wave Link virtual interface instead of your default speakers.
> In this case, simply run StopWaveLinkService.bat.

>This script stops the Elgato Wave Link service and forces Windows to reassign your default audio output (usually your speakers or headphones).

Once the sound is back, you can relaunch Wave Link later with StartWaveLinkService.bat when you need it again.

## 🧱 Requirements
- Windows 10 or 11  
- Elgato Wave Link installed  
- Administrator privileges  



## 🏷 License
MIT License © 2025  



### 💬 Author
Created by **Cyril F.** – practical fix for audio routing conflicts between **Elgato Wave Link** and **internal or external mic/soundcard**.
