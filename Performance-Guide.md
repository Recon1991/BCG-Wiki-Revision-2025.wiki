# Performance Guide

This is your go‑to page for squeezing more performance out of any BCG modpack. 
If things feel slow, laggy, or crashy—try these.

---

## Starting Points

- Always use **Java 17+** for modpacks using Minecraft 1.18+.  Our go-to are the Adoptium Java Builds.  You can check them out [Here](https://adoptium.net/temurin/releases/?package=jdk&version=17&os=windows) - [Adoptium Download](https://adoptium.net/temurin/releases/?package=jdk&version=17&os=windows)
- Make sure you’ve got a **64‑bit Java** install.  
- Allocate sufficient RAM—but **don’t max out your system**. Leave ~1‑2 GB for the OS & background apps, especially on lower specs.
- Windows 11 has shown to apply 'power saving' which often times uses the CPU onboard graphics. Resulting it lower and lesser performance. If you have a Graphics card, make sure Minecraft is set to use it.  

---

## Aikar’s JVM Flags & Startup Tweaks

These JVM Flags can be placed in your modpacks startup arguments.
These aim to improve GC(Garbage Collection) behavior, reduce lag spikes, and stabilize performance:

```
‑Xms8192M ‑Xmx8192M ‑XX:+UseG1GC ‑XX:+ParallelRefProcEnabled ‑XX:MaxGCPauseMillis=200 ‑XX:+UnlockExperimentalVMOptions ‑XX:+DisableExplicitGC ‑XX:+AlwaysPreTouch ‑XX:G1NewSizePercent=30 ‑XX:G1MaxNewSizePercent=40 ‑XX:G1HeapRegionSize=8M ‑XX:G1ReservePercent=20 ‑XX:G1HeapWastePercent=5 ‑XX:InitiatingHeapOccupancyPercent=15 ‑XX:G1MixedGCLiveThresholdPercent=90 ‑XX:G1RSetUpdatingPauseTimePercent=5 ‑XX:SurvivorRatio=32 ‑XX:+PerfDisableSharedMem ‑XX:MaxTenuringThreshold=1
```

> 🔍 *Notes:*  
> • For low RAM (e.g. 4‑6 GB), scale flags accordingly.  
> • Be careful using `‑XX:+AlwaysPreTouch` on restricted/container hosts (can increase startup time).  
> • Don’t forget some overhead: OS + mod loader + background stuff.

---

## Mod / Modpack Optimizations

- Spread automated farms / machines out away from each other. 
- Limit how many tile/entities/machines are active in dense areas. Things like Item frames, Signs, Mobs, etc.
- Pregenerate frequently used world areas (spawn, main bases) to reduce lag from chunk generation.  The Chunky mod can be used to pregenerate chunks.  

---

## Client‑Side Tuning

If you're playing from a weaker PC:

- Drop render distance to 6‑8 chunks.  
- Turn off or reduce fancy lighting, shaders and shadows.  
- Reduce particle effects, turn off VSync.  
- Ensure your GPU drivers are up to date. Heavy mods that add fancy visual effects can lag even with good hardware.

---

## Monitoring, Profiling & Logs

- Use mods/tools like **Spark** to profile lag / CPU usage / memory usage.  
- Enable GC logging if you notice long pauses.  
- Check your `latest.log` (or crash logs) to identify mod conflicts, memory leaks, or errors.  

---

## Hardware & System Tips

- Install Minecraft/Modpacks to an SSD rather than HDD – chunk loading and world save performance suffer drastically on HDD.  
- Close unnecessary and/or unused background programs (Discord overlays, streaming software, Browser Tabs, etc.).  
- Look into upgrading hardware. RAM / CPU / storage — depends on budget & use case.

---

## External Resources

- [Server JVM Flags](https://flags.sh/)
- [Adoptium Java 17](https://adoptium.net/temurin/releases/?os=any&arch=any&package=jdk&version=17)

---

## Common Issues

- Allocating way more RAM than needed
- Misusing experimental flags can cause instability.  
- Using heavy visual mods/shaders without considering GPU/VRAM limits.
- Windows 11 'Power Saving' settings
- FTB Chunk Overlay being enabled causes a significant amount of lag on larger servers
- 
