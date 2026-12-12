# Robinhood Kernel

Custom kernel for **POCO X8 Pro Max / Redmi Turbo 5 Max (`dash`)**.

By **@dv_Achraf** (Telegram).

| | |
|---|---|
| Version | **v1.0** |
| Linux | **6.6.118** (HyperOS) / **6.6.163** (AOSP) |
| Root | KernelSU-Next |
| ROM | HyperOS 3, AOSP ROMs (Evolution X) |

## Features

- One zip for HyperOS and AOSP ROMs: the right kernel is picked automatically
- ColorOS ports support
- Power profile: less heat, better battery
- ADIOS I/O scheduler
- Baseband-guard: protects critical partitions from root apps
- KernelSU-Next built in
- Flash with Kernel Flasher or recovery
- Kernel name: `6.6.118-Robinhood-v1.0` / `6.6.163-Robinhood-v1.0`

## Download

See **Releases**.

## Flash

1. Bootloader unlocked. **Keep your stock `boot.img`** (same ROM version) on a PC.
2. Flash the zip with **Kernel Flasher** or a custom recovery.
3. If it does not boot: `fastboot flash boot boot.img`.

Only for dash.

## License

GPL-2.0, same as the Linux kernel.
