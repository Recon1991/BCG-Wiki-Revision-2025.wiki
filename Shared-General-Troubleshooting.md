# General Troubleshooting

## Logs
How to find `latest.log` and crash reports.

1. In the Modpack launcher, navigate to the install folder:
   - **ATLauncher:** Instances → BigChadGuys Plus → Open Folder  
   - **Prism Launcher:** Right-click your instance → Folder  
   - **CurseForge Launcher:** Right-click your instance → Open Folder
2. Open the *logs* folder.
3. Locate the `latest.log` file
4. *(Recommended)* When sharing log files, upload them to [MC Logs](https://mclo.gs/) and share the mclog link.  MC logs removes critical personal information

---

## Common Fixes

### 1. Connection Lost — “Payload may not be larger than 1048578 bytes”  
**Fix:** Install the [Packet Fixer Mod](https://www.curseforge.com/minecraft/mc-mods/packet-fixer) in the modpack you are playing. Refer to [How to install mods](#)
> - **Why it Happens:** Minecraft’s default network packet size is too small for large modpacks. The mod safely raises this limit.

---

### 2. Game Crashes During Startup 
**Fix:** Ensure you are using **Java 17 or higher** and have **6–8 GB RAM** allocated.  
> - **Java 17 Download:** Recommended to use Adoptium Java - [Download Here](https://adoptium.net/temurin/releases/?os=windows&arch=x64&package=jdk&version=17)
> - **Alternative Launchers:** If using CurseForge Launcher, try [Prism Launcher](https://prismlauncher.org/) or [ATLauncher](https://atlauncher.com/).
> - **Why it Happens:** Outdated Java or low memory during Forge/Fabric initialization.

---

### 3. Missing Datapacks/Resourcepacks
**Fix:** Verify missing files and install missing files
> - **Why it Happens:** Mismatched or missing datapack/resourcepack. Modpack installation in launcher may have corrupted during install

---

### 4. Cannot connect to Public Servers
**Fix:** Verify the **Modpack version** *matches* the **Server version**.  
> - **Why it Happens:** Modpack version mismatch or service issue/outage
> - Visit and reach out to [Craft Down Under](https://discord.gg/playcdu) for the public server info and support help

---

### 5. Slow Downloads or Failed Connections to Servers
**Fix:** Check firewall or antivirus exclusions for your launcher and Java. 
> - **Why it Happens:** Network throttling or blocked ports from security software.

---

## 📚 Extra Resources
- [Performance and Optimization Guide](#)
- [Modpack Setup Checklist](#)
- [Submit a Bug Report](#)
