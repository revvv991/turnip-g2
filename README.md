# Turnip A735 drivers

Builds of Turnip, the Vulkan driver of [Mesa](https://mesa3d.org) for Adreno GPUs, made for the
**Adreno 735** of the **Retroid Pocket G2** (Snapdragon G2 Gen 2). They come as driver packages for
Android apps that load custom drivers, such as Eden, GameNative and Peanuts Native, and as a bundle
for DroidDeck.

**Download:** [Releases](../../releases/latest).

## What is different from upstream Turnip

On this GPU, upstream Turnip runs into faults in the kernel driver (KGSL) and in the GPU's command
processor. These builds work around them:

- **The app goes on after GPU faults.** After more than three GPU faults in two seconds, KGSL
  shuts down the GPU context and every later submission fails, so the app loses its Vulkan device
  and usually crashes. Here the driver moves to a new context and the app goes on; a frame may come
  out wrong.
- **Command stream workarounds.** The A735's command processor faulted while reading long draw
  command buffers (IB2s) and the second 4 KiB page of command buffers. Long IB2s are cut every 256
  dwords and that page stays unused. Command buffers also go below 4 GB of GPU address space,
  which upstream intends for a known firmware bug but did not achieve on KGSL before Mesa 27's
  own fix (from v8 the 27 package uses upstream's); with that in place, the faults stopped even
  without the other two workarounds.
- **Zero-timeout polls** (26.2 only; Mesa 27 has upstream's fix). KGSL takes a zero timeout as
  "wait forever", so a poll could block. A poll reads the GPU's progress instead.
- **Garbled varyings** (26.2 only; Mesa 27 has it). Upstream's fix for wrong rendering on the A7xx
  gen1 and gen2 GPUs, the A735 among them (Devil May Cry 5, for one).
- **Switches as Android properties.** Every switch can also be set as a `debug.mesa.*` property
  with adb (see [Switches](#switches)).
- **Patches from [rpg2-turnip](https://github.com/Drakfix/rpg2-turnip)** (27 only, from v8):
  no more `CP: AHB bus error` flood in the kernel log (render-backend registers are written by
  one pipe only); window buffers allocated UBWC-compressed, as Qualcomm's driver does, so the
  display can show them without an extra composition pass; rendering without tile memory
  (sysmem) preferred on the A735; and two fixes for block artifacts (no UBWC for 8-bit integer
  images, a cache flush on execution-only barriers). The 27 package is also built with Android 16
  as its platform version, so Mesa no longer hides extensions such as `VK_KHR_maintenance5` and
  `6`, and for the G2's Cortex-A720 CPU cores.
- **Newer Snapdragons** (from v8): the Adreno 825 (Snapdragon 8s Gen 4) is recognized, renders
  without tile memory by default, and leaves command buffers where KGSL puts them; window buffers
  of newer Qualcomm graphics allocators (Android 17) are read correctly. Less tested than on the
  A735.

The workarounds are on by default and each can be turned off. On other Adreno GPUs that Mesa
supports, the driver should behave like upstream Turnip with these workarounds on (untested).

## Which package

| File | Mesa | For |
|---|---|---|
| `turnip-a735-26.2-v<N>.zip` | 26.2.x, a stable release | Eden, GameNative, Peanuts Native: the safer choice |
| `turnip-a735-27-v<N>.zip` | main, 27.0.0-devel | Eden, GameNative, Peanuts Native: newer Turnip with the rpg2-turnip patches, tested less widely; extra switches |
| `turnip-a735-27-v<N>-droiddeck.zip` | main, 27.0.0-devel | DroidDeck: the 27 driver for Android and the same Mesa built for DroidDeck's Linux runtime |

Each package is a zip with `meta.json` and `libvulkan_freedreno.so`. It needs Android 13 or newer.
The DroidDeck bundle has an `android/` and a `linux/` folder. The checksums of each release are in
its `SHA256SUMS.txt`.

Installing a driver changes nothing on the system. The app loads it for itself, and removing it
in the app brings back the system driver.

## Install

**Eden.** Settings > GPU driver manager > Install, then pick the zip. It is added and selected
for all games. For one game only: the game's properties > GPU driver manager (this clears that
game's shader cache). In a game, the overlay shows "Turnip" as the driver when this one is loaded.
If loading fails, Eden silently falls back to the system driver ("Qualcomm"). Eden loads the
driver once per start: force-stop it after changing a switch.

**GameNative.** Settings > Emulation > Driver Manager > Import ZIP from device. Then for each
game: Edit container > Graphics: set Graphics Driver to "Wrapper", Graphics Driver Version to the
package's name, and turn on "Use Adrenotools Turnip". Only bionic containers load custom drivers
(the default on Adreno 7xx). New containers use the Gamescope display server, which passes the
driver through a closed shim; Display Server X11 is the plain path. To update, either delete the
old version in Driver Manager (its containers go back to the default driver) or import the new one
next to it.

**Peanuts Native.** Settings > Graphics > GPU driver > From a file > Pick a zip file, then pick
the 26.2 or the 27 zip (a zip copied into `Android/data/dev.nxnative.android.peanuts/files/gpu_drivers/`
is listed there with an Install button). It is installed and chosen as the app default, which
every game uses unless it has a driver of its own. For one game only: the game's page >
Performance > GPU driver, where the same Pick a zip file installs a driver for that game. A
change applies from the game's next start; the first start with a new driver prepares the game's
shaders again, which takes a few minutes.
Peanuts Native unpacks a driver zip without its folders, so the DroidDeck bundle does not fit it.
The app has requirements of its own, such as the amount of RAM: see
[What you need](https://github.com/igawa6/peanuts-native#what-you-need) in its README.

**DroidDeck.** DroidDeck has two driver slots:

- **Runtime driver:** a Linux driver that Steam, Proton and the games render with.
- **Display driver:** an Android driver that DroidDeck's compositor uses to show the frames.

Choose `turnip-a735-27-v<N>-droiddeck.zip` under either slot: the bundle fills both. The
runtime driver applies from the next session, the display driver after DroidDeck restarts. The
Linux driver needs glibc 2.38 or newer, and DroidDeck's Ubuntu runtime has a newer one.

GPU clock: this driver leaves the clock to the system, while DroidDeck's own DD-Turnip holds the
GPU at its top clock. For the same clock with any driver, turn on DroidDeck's Performance > GPU >
"Hold the GPU at its top clock". It applies from the next session and gives up to about 6% more
in GPU-bound games, at the cost of heat and battery.

## Switches

Each switch below is an environment variable, and so is Mesa's own `TU_DEBUG`. To set one:

- **Eden:** Freedreno Settings, global or per game. Names that are not in its list work too, they
  are just not shown.
- **GameNative:** the container's Environment tab.
- **Peanuts Native:** the game's page > Performance > Advanced > Extra environment, one
  `NAME=value` per line.
- **DroidDeck:** the Game environment of a game or of the Default profile. The bundle's Linux
  driver reads only environment variables.

| Variable | Default | What it does |
|---|---|---|
| `TU_KGSL_RECOVER=0` | on | Turns off the move to a new GPU context after faults |
| `TU_IB2_SPLIT=0` | on (256) | Keeps long draw IB2s whole; `=<dwords>` sets another size |
| `TU_PAGE1_SKIP=0` | on | Command buffers use their second page again |
| `TU_IB_LOW4G=0` | on | Command buffers may go anywhere in GPU memory (off on the Adreno 8xx unless `=1`) |
| `TU_KGSL_PWR_MAX=1` | off | Holds the GPU at its top clock: more heat and battery (27 only) |
| `TU_DESCRIPTOR_BUFFER=0` | on | Hides `VK_EXT_descriptor_buffer`, to check whether a game's problem in Eden comes from it (27 only) |
| `TU_RB_BR_ONLY=0` | on | Both pipes write the render-backend registers again, as upstream; the AHB bus errors come back (27 only) |
| `MESA_ANDROID_UBWC_SWAPCHAIN=0` | on | Linear window buffers, as upstream (27 only) |
| `TU_AUTOTUNE_ALGO=bandwidth` | `prefer_sysmem` on the A735 (27) | Mesa's own: upstream's choice between tile memory and sysmem rendering |
| `TU_UBWC_INT8=1` | on | 8-bit integer images get UBWC again (27 only) |
| `TU_EXEC_BARRIER_FLUSH=0` | on | No cache flush on execution-only barriers, as upstream (27 only) |
| `TU_A8XX_GMEM=1` | off | Adreno 8xx: lets the driver use tile memory again |
| `TU_DEBUG=sysmem` | off | Mesa's own: renders without the GPU's tile memory (GMEM) |

Every switch can also be set as an Android property with adb. The property name is
`debug.mesa.` plus the variable name in lower case, with dots for underscores. A property:

- applies to every app that loads Mesa;
- gives way to an environment variable of the same name;
- lasts until it is cleared or the device restarts.

Restart the app after a change:

    adb shell setprop debug.mesa.tu.kgsl.recover 0    # TU_KGSL_RECOVER=0
    adb shell setprop debug.mesa.tu.debug sysmem      # TU_DEBUG=sysmem
    adb shell "setprop debug.mesa.tu.debug ''"        # cleared

The driver writes its notes to the Android log with the tag `TU`: each switch set away from its
default, and each move to a new context. Read them with `adb logcat -s TU`. The Linux driver
writes its notes to the game's stderr.

## Reporting a problem

Open an [issue](../../issues/new/choose). Include:

- the package and version, the app and its version, and the game;
- whether it also happens with the system driver or another Turnip build;
- if you can, `adb logcat -s TU`, and the app's own log: Eden's
  `Android/data/dev.eden.eden_emulator/files/log/eden_log.txt`, or Peanuts Native's Settings >
  Share log.

## License

The drivers are Mesa, which is under the MIT license for nearly all of its code, with these
builds' patches, also MIT ([LICENSE](LICENSE)). Some parts come under other permissive licenses:
see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

This project is not affiliated with Qualcomm, Retroid, the Mesa project, or the developers of
Eden, GameNative, Peanuts Native or DroidDeck. Adreno and Snapdragon are trademarks of Qualcomm. Vulkan is a
trademark of the Khronos Group. These builds have not gone through Vulkan conformance testing.
They come with no warranty: use at your own risk.
