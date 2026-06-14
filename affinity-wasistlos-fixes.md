# Wine fixes: Affinity 3 black menus + WasIstLos crash (CachyOS / KDE Wayland / dual NVIDIA)

Environment: CachyOS (Arch), KDE Plasma 6 on Wayland, dual NVIDIA (RTX 5060 Ti + RTX 4060, display on the 4060), NVIDIA 610.x driver. Affinity 3 via ElementalWarrior Wine 11.0.

---

## 1. Affinity: canvas works, but right-click flyouts are black & dialogs (Open/Save) are white/blank

### Symptom
- Main document canvas renders fine.
- Right-click tool flyouts render as solid **black boxes**.
- Floating dialogs (Open image, etc.) appear **white/blank** initially.
- Log spam:
  ```
  DXRenderer.cpp(1014): error 0x80004001 (Not implemented.)
  libEGL warning: egl: failed to create dri2 screen
  libEGL warning: pci id for fd NN: 10de:XXXX, driver (null)
  err:d3d:context_choose_pixel_format Trying to locate a compatible pixel format because an exact match failed.
  ```

### Cause
Affinity's **canvas** uses D3D12 → vkd3d-proton → Vulkan (fine). But its **menus, flyouts and dialogs** use D3D9/D3D11, which go through Wine's **wined3d**. If wined3d's renderer isn't set to Vulkan, it falls back to its **OpenGL** backend — and that GL path fails to create a usable context here (the `dri2`/`pixel_format` errors), so those windows draw black/blank.

### Fix
Set wined3d to use the Vulkan renderer (works even where the GL backend is broken):
```sh
WINEPREFIX="$HOME/.AffinityLinux" \
  "$HOME/.AffinityLinux/ElementalWarriorWine/bin/wine" \
  reg add "HKEY_CURRENT_USER\Software\Wine\Direct3D" /v renderer /t REG_SZ /d vulkan /f
```
(Equivalent to ticking **renderer=vulkan** in `winecfg`'s Staging/Graphics tab.)
Then fully restart the prefix so it takes effect:
```sh
WINEPREFIX="$HOME/.AffinityLinux" "$HOME/.AffinityLinux/ElementalWarriorWine/bin/wineserver" -k
```

### Gotcha (why it can come back)
A `wineboot --init` (e.g. triggered by clicking a broken `.desktop` launcher whose exe path doesn't resolve) can reset registry defaults and wipe this key. If black menus suddenly return after a launch, re-apply the reg command above.

---

## 2. Affinity: app "won't launch" from the menu (but terminal launch works)

### Symptom
Clicking the app icon does nothing; launching the same command in a terminal works.

### Causes & fixes
- **Broken `.desktop` Exec line** — a relative path / stray quote makes Wine silently fail (and may fire a `wineboot --init`, see above). Ensure `Exec` uses the absolute exe path, e.g.:
  ```
  Exec=env WINEPREFIX=/home/USER/.AffinityLinux .../wine "/home/USER/.AffinityLinux/drive_c/Program Files/Affinity/Affinity/AffinityHook.exe"
  ```
- **Only one Affinity instance runs at a time** — a stuck `Affinity.exe` (from a crashed/backgrounded launch) silently **blocks all new launches with no error**. Clear it:
  ```sh
  pkill -9 Affinity.exe
  WINEPREFIX="$HOME/.AffinityLinux" .../wineserver -k
  ```

---

## 3. WasIstLos (unofficial WhatsApp): crashes on start under Wayland

### Symptom
```
Gdk-Message: Error 71 (Protocol error) dispatching to Wayland display.
Failed to create GBM buffer of size 1280x720: Invalid argument
```

### Cause
WebKitGTK's DMA-BUF renderer fails on this Wayland/NVIDIA setup.

### Fix
Disable the DMA-BUF renderer. Add to the launch command / `.desktop` Exec:
```
env WEBKIT_DISABLE_DMABUF_RENDERER=1 wasistlos %u
```
Put the override in a user copy at `~/.local/share/applications/` so package updates don't clobber it, then `update-desktop-database ~/.local/share/applications/`.

---

### Before sharing logs
Strip personal data: remove any `--annotation=token=...` (crash-reporter token), and replace your home dir with `$HOME`/`/home/USER`.
