# Changelog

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
