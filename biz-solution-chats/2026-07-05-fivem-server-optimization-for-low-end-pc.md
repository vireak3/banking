# FiveM server optimization for low-end PC

- **Created:** 2026-07-05 16:36:10 UTC
- **Updated:** 2026-07-05 16:36:24 UTC
- **Messages:** 2

---

### You

i just try to make basic fivem server but my pc without getting too hot the fan noise too loud

### Claude

Running a FiveM server can spike CPU usage pretty hard, especially with resources that aren't optimized. Here's how to keep things cooler and quieter:

**Software-side (biggest impact)**

1. **Limit server resources/scripts** — Every extra resource (especially poorly coded Lua/JS scripts with `Citizen.Wait(0)` loops) burns CPU. Check your `server.cfg` and disable anything you're not actively testing.
2. **Set CPU affinity/priority** — Don't let `FXServer.exe` grab every core at "High" priority. In Task Manager (Windows), right-click the process → Set Priority → Normal, and optionally limit affinity to 2-4 cores instead of all of them.
3. **Cap tick rate** — If you're just testing locally, you don't need max tick rate. Lower `sv_maxclients` and avoid running heavy resources like advanced traffic/ped AI mods while testing.
4. **Run server + game client on same PC carefully** — This doubles the load (server process + GTA5.exe). If you're just testing scripts, consider a lighter test method, or close GTA when just checking server console/logs.
5. **Close background apps** — Chrome tabs, Discord overlay, OBS, etc. all add heat. Kill anything non-essential while testing.

**Hardware/environment-side**

6. **Check your cooling paste/dust** — If fans are already loud under normal load, dust buildup or dried thermal paste could be why. Worth checking if the PC is a few years old.
7. **Set a fan curve** — Use tools like MSI Afterburner (GPU) or your motherboard's fan control software so fans ramp up gradually instead of jumping to 100%.
8. **Undervolt CPU/GPU** — If you know your chip (e.g. Ryzen or Intel model), undervolting can cut heat significantly with little performance loss. Tell me your CPU model and I can give specific settings.
9. **Improve airflow** — Elevate laptop, add case fans, or point a desk fan at intake — sounds basic but helps a lot for sustained loads.

If you tell me your **specs (CPU, RAM, laptop or desktop)** and whether you're running the server **locally for personal testing** or **hosting for others to join**, I can give more targeted settings (e.g. specific `server.cfg` tweaks or txAdmin resource limits).
