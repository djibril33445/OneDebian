# OneDebian

**A real Debian 13 desktop (KDE Plasma) on a Samsung Galaxy S24, with nothing flashed.**

OneDebian starts a Debian ARM64 container on top of the phone's One UI kernel ("temp root"): the image, the layers and the logs stay in `userdata`, One UI stays installed, and you return to it by holding **Volume Up + Volume Down for 3 s**. It is a fork of the `x400` branch of [OneOS](https://github.com/fahadalijaved/OneOS), itself derived from [OneLineage](https://github.com/WeWaffles/OneLineage); see [CREDITS.md](CREDITS.md). The previous README is kept in [docs/README-OneOS-upstream.md](docs/README-OneOS-upstream.md).

> [!WARNING]
> **Experimental, never tested on a real S24.** It replaces parts of a running system as root and sets SELinux to permissive during the session. Back up your data, remove the screen lock before starting, and only use a phone you can afford to reset.

## Target

| | |
|---|---|
| Device | Samsung Galaxy S24 (Exynos 2400, SM-S921B), kernel android14-6.1 |
| Requirements | Root (KernelSU), One UI fully booted |
| Display | 1080x2340, 120 Hz, fixed portrait |
| GPU | Xclipse 940 through `/dev/dri/renderD128`: Mesa RADV + Zink |
| Desktop | Debian 13, KDE Plasma 6.3, virtual KWin, PipeWire |
| Fallback | llvmpipe (CPU) if RADV/Zink fails to start, never a black screen |

## How it works

1. `oneos_switch.sh` sets SELinux to permissive right at the start (and restores it if the preflight refuses), stops One UI and pivots into the container.
2. `x400-debian/oneos/guest_start.sh` bind-mounts `/dev/dri` and `/dev/dma_heap` into the rootfs, applies `chmod 666`, writes the display profile and starts the session.
3. `session-inner.sh` configures Zink (`MESA_LOADER_DRIVER_OVERRIDE=zink`, `WLR_DRM_DEVICES=/dev/dri/card0`, RADV ICD), probes it, and starts KWin at 1080x2340@120.
4. `capture` sends KWin's frames to a SurfaceControl layer; `inputd` injects touch input.

Details, variables and risks: [x400-debian/S24.md](x400-debian/S24.md). Original plan: [PLAN-linux-x400.md](PLAN-linux-x400.md).

## Build and run

On the PC (sudo, debootstrap, qemu-user-static, gcc-aarch64-linux-gnu, NDK 28.2, javac/d8, adb):

```
sh x400-debian/build-rootfs.sh        # out/debian-rootfs.ext4
sh x400/input/build.sh                # inputd, keys, pend
sh x400-debian/input/build.sh         # KWin shims (input, 120 Hz)
sh x400/display/build.sh              # x400-display.dex + libx400display.so
sh x400-debian/display/build.sh       # capture (needs out/rootfs-plasma: sh x400/build-rootfs-plasma.sh)
sh x400-debian/oneos/deploy.sh        # pushes everything to the S24, starts nothing
```

On the phone, with One UI settled:

```
adb shell su -c 'ONEOS_RETURN_MODE=inplace sh /data/local/tmp/oneos/oneos_switch.sh'
```

Back to One UI: Volume Up + Volume Down for 3 s, or the "Volver a One UI" icon. Logs: `/data/local/tmp/oneos/data/x400/logs/` (`gpu-choice.txt` says which GPU the desktop got).

## Settings

`X400_GPU=drm|venus|sw` (default `drm`), `X400_W`, `X400_H`, `X400_HZ`, `X400_SHARE=0|ro|rw`, `X400_PLASMA_MOBILE=1`, `X400_THERMAL_CAP=<°C>|0`, `X400_ROTATE=1`.

## Check first

RADV needs an amdgpu-compatible kernel driver behind `/dev/dri/renderD128`. Samsung's Xclipse 940 driver is proprietary, so check `ls -l /dev/dri; cat /sys/class/drm/renderD128/device/uevent`. If it does not answer, the desktop runs on llvmpipe.

## License

Apache 2.0 (`LICENSE`, `NOTICE`), credits in [CREDITS.md](CREDITS.md).
