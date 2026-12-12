# Changelog

## v8 (2026-12-12)

Three packages, as in v5:

- `turnip-a735-26.2-v8.zip`: Mesa 26.2.6 (`8e87a503eb`), Vulkan 1.4.354.
- `turnip-a735-27-v8.zip`: Mesa main of 2026-12-12, 27.0.0-devel (`34f66dd5a0`), Vulkan 1.4.370.
- `turnip-a735-27-v8-droiddeck.zip`: the 27 driver for Android, and the same Mesa built for
  DroidDeck's Linux runtime.

New in the 27 package:

- Mesa main moves from 2026-11-03 to 2026-12-12. Upstream now places command buffers below 4 GB
  on KGSL itself; `TU_IB_LOW4G` still turns that off, and with no room there a buffer goes where
  KGSL puts it instead of failing.
- Five patches of [rpg2-turnip](https://github.com/Drakfix/rpg2-turnip), on by default: no
  `CP: AHB bus error` flood in the kernel log (`TU_RB_BR_ONLY`), UBWC window buffers
  (`MESA_ANDROID_UBWC_SWAPCHAIN`), sysmem rendering preferred on the A735 (`TU_AUTOTUNE_ALGO`), no
  UBWC for 8-bit integer images (`TU_UBWC_INT8`), a cache flush on execution-only barriers
  (`TU_EXEC_BARRIER_FLUSH`).
- Built with Android 16 as its platform version (extensions such as `VK_KHR_maintenance5` and
  `6` no longer hidden) and for the Cortex-A720 cores without SVE.
- Measured in Zelda: Tears of the Kingdom on Peanuts Native, same scene: about 5% less GPU time a
  frame than the same patches on the previous Mesa, the same picture, and no AHB bus errors
  (v5 had about 900 a second).

In both packages:

- The Adreno 825 (Snapdragon 8s Gen 4) is recognized; on the Adreno 8xx the driver renders
  without tile memory by default (`TU_A8XX_GMEM=1` lets it choose) and leaves command buffers
  where KGSL puts them (`TU_IB_LOW4G=1` asks for the 4 GB rule).
- Window buffers of newer Qualcomm graphics allocators (Android 17) are read correctly.

v6 and v7 were not public.

## v5 (2026-11-04)

The first public release. Three packages:

- `turnip-a735-26.2-v5.zip`: Mesa 26.2.6 (`8e87a503eb`), Vulkan 1.4.354.
- `turnip-a735-27-v5.zip`: Mesa main of 2026-11-03, 27.0.0-devel (`98a55f454d`), Vulkan 1.4.367.
- `turnip-a735-27-v5-droiddeck.zip`: the 27 driver for Android, and the same Mesa built for
  DroidDeck's Linux runtime (glibc 2.38+, Wayland and X11).

What they carry, on by default:

- Moves to a new GPU context after KGSL shuts one down for repeated GPU faults, so the app does
  not lose its Vulkan device (`TU_KGSL_RECOVER`).
- Command stream workarounds for the A735's command processor: long draw IB2s cut every 256
  dwords (`TU_IB2_SPLIT`), the second 4 KiB page of command buffers left unused
  (`TU_PAGE1_SKIP`), command buffers below 4 GB on KGSL (`TU_IB_LOW4G`).
- Switches readable from `debug.mesa.*` Android properties; the driver's notes in the Android
  log under the tag `TU`.
- 26.2 only (Mesa 27 has them): zero-timeout polls no longer block on KGSL, and upstream's fix
  for garbled varyings on A7xx gen1/gen2.
- Linux driver of the DroidDeck bundle: `/dev/kgsl-3d0` reported through
  `VK_EXT_physical_device_drm`, which DroidDeck's gamescope session needs.

Off by default (27 only): `TU_KGSL_PWR_MAX=1` holds the GPU at its top clock;
`TU_DESCRIPTOR_BUFFER=0` hides `VK_EXT_descriptor_buffer`.

Versions up to v4 were not public.
