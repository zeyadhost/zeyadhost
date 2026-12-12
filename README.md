<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zeyadhost/kui-website/main/assets/kui-wordmark-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/zeyadhost/kui-website/main/assets/kui-wordmark-light.png">
    <img src="https://raw.githubusercontent.com/zeyadhost/kui-website/main/assets/kui-wordmark-light.png" width="260" alt="kui">
  </picture>
</p>

I'm Zeyad, in Cairo. I write kernels and emulators, mostly to get software running somewhere it has no support.

## kui

An x86-64 operating system in Rust. It brings up its own desktop and its own shell, runs static Linux binaries, and has no Linux underneath.

At `main`, commit `6a06db4`:

- 38,154 lines of Rust under `kernel/src`
- 87 tests passing in `cargo test`
- release v0.2.0 is one 28.3 MB ISO, BIOS and UEFI

The desktop is part of the kernel too: window manager, task switcher, file manager and file viewers. It reads OpenUI Lang, so a prompt on the host can draw a window, and the guest evaluates and redraws it without further help from the host.

The shell runs in ring 3, and its pipelines use real `pipe`, `fork`, `dup2`, `execve` and `wait4`, with job control and a BusyBox ash login shell on top. Inside QEMU the guest can hand desktop layers and 3D scenes to the host GPU. On the laptop it still rasterizes on the CPU, because the Intel driver there reads registers and validates firmware but stops before submitting work.

[kui](https://github.com/zeyadhost/kui) · [download and boot guide](https://kernelui.pages.dev) · [Burn The Chat entry](https://www.burnthechat.com/?project=f0910e2a-63fe-4180-8d26-2dbf78d54237)

## The rest of it

- [cupertab](https://github.com/zeyadhost/cupertab). touchHLE built to WebAssembly with a small emulated kernel, so you can hand the page your own iOS 4.2.1 IPSW and watch Apple's SpringBoard boot in a tab. Live at [cupertab.dino.icu](https://cupertab.dino.icu).
- [plistcheck](https://github.com/zeyadhost/plistcheck). Runs OpenCore's own `ocvalidate` as WebAssembly against a `config.plist` and adds hardware rules, in the browser, nothing uploaded. Live at [zeyad.is-a.dev/plistcheck](https://zeyad.is-a.dev/plistcheck/).
- [picogb](https://github.com/zeyadhost/picogb). A Game Boy and Game Boy Color emulator for the Hack Club Sprig, an RP2040 handheld, loading games from its SD card with no extra hardware.
- [verispeed](https://github.com/zeyadhost/verispeed). An ESP32-S3 MIDI controller with 12 keys and two knobs. The board is designed and the firmware sends notes over USB. The PCB is not fabricated yet.
- [latitude-5450-meteor-lake-macos](https://github.com/zeyadhost/latitude-5450-meteor-lake-macos). Getting Xe graphics working on macOS on a Latitude 5450. No Mac used Meteor Lake, so the driver is retargeted from other people's trees, and the port plan and build scripts for what runs today live here.

## Right now

kui is the daily work: the shell and the file system. The v0.2.0 ISO was tagged 7 commits behind `main` on 12 December.

## Reach

Open an issue on anything above, mail [zeyadhost@duck.com](mailto:zeyadhost@duck.com), or read [zeyad.is-a.dev](https://zeyad.is-a.dev).
