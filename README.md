# Azahar RF Gyro

**A personal-use Android fork of [Azahar](https://github.com/azahar-emu/azahar) focused on playing _Kirby: Triple Deluxe_ with a physical controller, including on phones without a gyroscope.**

This project is maintained for personal use and experimentation. It is not an official Azahar build, is not affiliated with Nintendo, and is not intended to be a general-purpose replacement for the upstream emulator.

## AI disclosure

**This project was made with the assistance of artificial intelligence (AI).** AI tools were used during development to help with code work, troubleshooting, research, and documentation. The project is an AI-assisted effort, not a claim that all code was written autonomously by AI. Changes are applied and tested as part of the project's development.

## Project goals

The main goal is to make _Kirby: Triple Deluxe_ more practical to play on Android:

- Use a physical Bluetooth or USB controller for normal gameplay.
- Make motion-related gameplay possible on devices that do not have a physical gyroscope, using the emulator's motion-emulation input rather than relying exclusively on the phone's sensors.
- Improve graphics performance and rendering behavior on supported Adreno-based Android devices.
- Keep the project small in scope: changes are selected primarily for this personal use case and may not benefit every game or device.

## How it works

Azahar is a Nintendo 3DS emulator. This fork builds on its Android input system and graphics backend.

### Controller input

The Android frontend receives buttons and analog-stick events from compatible controllers and maps them to 3DS inputs. Configure the controller from the emulator's input settings. A controller handles the game's regular buttons and movement; it does not need to contain motion sensors.

### Motion without a phone gyroscope

The emulator includes a software motion-emulation input device. Instead of reading only the phone's physical accelerometer and gyroscope, this input device can generate the 3DS motion state from emulated pointer movement (tilt/look input). This provides an alternative for devices that do not expose a gyroscope.

The availability and exact behavior of motion input depend on the game's requirements and the input configuration. This project does not add a physical sensor to the phone, and it cannot guarantee that every motion-controlled game will behave identically to real hardware.

### Graphics and performance

This fork also carries experimental changes in the graphics and Android presentation paths. Depending on the device and game, these changes can improve GPU utilization, rendering efficiency, frame pacing, latency, or high-resolution rendering.

Results are hardware- and game-dependent. They are not guaranteed performance improvements, and some changes may introduce visual glitches or compatibility regressions. The current Android target is Adreno-based devices; other GPU families are not supported or tested.

## Intended use and limitations

- **Primary target:** _Kirby: Triple Deluxe_ on Android.
- **Input:** physical controller for standard gameplay; software motion emulation for motion input where needed.
- **GPU:** Adreno-based Android devices.
- **Status:** experimental personal project. Builds may change, regress, or contain bugs.
- **Compatibility:** not every 3DS title, controller, Android version, or device has been tested.

This repository does not include games, game updates, system files, keys, or copyrighted Nintendo content. You must provide any game files you use and comply with the laws applicable to you.

## Building and downloads

Android builds are intended to be distributed through this repository's [GitHub Releases](https://github.com/Fe2rr/azahar-rf-gyro/releases). Source code and build workflows are available in this repository.

Because this is a personal-use fork, releases may be infrequent and support is not guaranteed. Please do not report issues from this fork to the upstream Azahar project unless you can reproduce them on an unmodified official build.

## License

The main project code is distributed under the **GNU General Public License, version 3 or later (GPL-3.0-or-later)**. See [LICENSE.txt](LICENSE.txt) for the full license text.

Some individual files and bundled components have their own copyright notices and license terms. In particular:

- Android motion-sensor integration includes files marked **GPL-2.0-or-later**.
- Third-party libraries and Git submodules retain their respective upstream licenses.
- The license of a component does not change simply because it is included in this fork.

When redistributing binaries, make sure to comply with the applicable license terms, including providing the corresponding source code and preserving required copyright and license notices. This README is a summary, not a substitute for the license files shipped with the project.

## Credits and acknowledgements

- **[Azahar Emulator Project](https://github.com/azahar-emu/azahar)** — the emulator this project is based on, and its maintainers and contributors.
- **[Citra Emulator Project](https://github.com/citra-emu)** — the original project and substantial upstream work inherited by Azahar.
- **[RFandango](https://github.com/rfandango)** — upstream Azahar RF work and related graphics, performance, and Android improvements used as a foundation for this fork.
- **[Mesa / Turnip](https://gitlab.freedesktop.org/mesa/mesa)** and the Adreno driver community — open-source graphics-driver work relevant to the Android Adreno ecosystem.
- All contributors to the third-party libraries and tools listed in the repository's submodules and build files.

Please consult the upstream projects and individual dependency repositories for their full contributor lists and license notices.

## Disclaimer

Azahar RF Gyro is an independent, unofficial project. It is not endorsed by, sponsored by, or affiliated with the Azahar or Citra projects, Nintendo, or any hardware manufacturer. Nintendo, 3DS, and Kirby are trademarks of their respective owners. _Kirby: Triple Deluxe_ is mentioned solely to describe the project's intended personal-use target.
