# GitHub issue draft — Affinity black menus / blank dialogs

## Title
Black right-click flyouts & blank (white) dialogs on KDE Wayland + NVIDIA — fix: set wined3d `renderer=vulkan`

## Labels (suggest)
bug, wayland, nvidia, troubleshooting

## Body

### Summary
On a Wine/ElementalWarrior setup where the Affinity **canvas renders correctly**, the **right-click tool flyouts render as solid black** and **floating dialogs (Open/Save) appear white/blank**. Root cause is that wined3d falls back to its OpenGL backend; forcing `renderer=vulkan` fixes it completely.

### Environment
- OS: CachyOS (Arch-based)
- Desktop: KDE Plasma 6, **Wayland** session (XWayland for Wine)
- GPU: dual NVIDIA (RTX 5060 Ti + RTX 4060, display on the 4060), proprietary driver 610.x
- Wine: ElementalWarrior Wine 11.0
- Affinity: 3.2.1.4425, launched via `AffinityHook.exe` (WineFix)

### Symptoms
- Main document canvas: ✅ renders fine (D3D12 → vkd3d-proton → Vulkan)
- Right-click tool flyouts: ❌ solid black boxes
- Open/Save and other floating dialogs: ❌ white/blank, especially on first paint

Representative log lines (sanitized):
```
DXRenderer.cpp(1014): error 0x80004001 (Not implemented.)
libEGL warning: egl: failed to create dri2 screen
libEGL warning: pci id for fd NN: 10de:XXXX, driver (null)
err:d3d:context_choose_pixel_format Trying to locate a compatible pixel format because an exact match failed.
```

### Root cause
The canvas uses D3D12 (vkd3d-proton → Vulkan) and works. But Affinity's menus, flyouts and dialogs use **D3D9/D3D11**, which route through Wine's **wined3d**. With wined3d on its default **OpenGL** backend, GL context creation fails on this dual-NVIDIA Wayland setup (the `dri2` / `pixel_format` errors above), so those windows paint black/blank. Switching wined3d to its **Vulkan** backend sidesteps the broken GL path.

### Fix
Set the wined3d renderer to Vulkan:
```sh
WINEPREFIX="$HOME/.AffinityLinux" \
  "$HOME/.AffinityLinux/ElementalWarriorWine/bin/wine" \
  reg add "HKEY_CURRENT_USER\Software\Wine\Direct3D" /v renderer /t REG_SZ /d vulkan /f
```
(Equivalent to enabling **renderer=vulkan** in `winecfg` → Staging/Graphics.)

Then fully restart the prefix:
```sh
WINEPREFIX="$HOME/.AffinityLinux" "$HOME/.AffinityLinux/ElementalWarriorWine/bin/wineserver" -k
```
After relaunch, logs show `wined3d_dll_init Using the Vulkan renderer.` and the black/blank windows render correctly.

### Note / possible regression trigger
A `wineboot --init` (e.g. triggered by clicking a `.desktop` launcher whose exe path doesn't resolve) can reset registry defaults and wipe this key, making the black menus reappear. Re-applying the `reg add` above restores it.

### What I'm unsure about
I didn't bisect exactly *why* wined3d's GL backend fails to get a context here (possibly Mesa-vs-NVIDIA libEGL selection inside Wine on dual-GPU Wayland). The Vulkan renderer avoids the issue rather than fixing the GL path itself. Happy to gather more logs if useful.

### Suggested doc change
Worth adding `renderer=vulkan` to the required winecfg steps in the install guide (it's easy to lose), plus a Troubleshooting entry keyed on "black menus / blank dialogs".
