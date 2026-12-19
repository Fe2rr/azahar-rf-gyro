# Azahar RF Gyro

**A personal-use Android fork of [Azahar](https://github.com/azahar-emu/azahar) focused on playing _Kirby: Triple Deluxe_ with a physical controller, using the controller's C-stick for gyro-style input.**

This project is maintained for personal use and experimentation. It is not an official Azahar build, is not affiliated with Nintendo, and is not intended to be a general-purpose replacement for the upstream emulator.

## AI disclosure

**This project was made with the assistance of artificial intelligence (AI).** AI tools were used during development to help with code work, troubleshooting, research, and documentation. The project is an AI-assisted effort; this does not mean that all code was generated autonomously by AI.

## Project goal

The main goal is to make _Kirby: Triple Deluxe_ more practical to play on Android with a physical controller, including on phones without a gyroscope.

The only feature added by this fork is **C-stick gyro emulation**: the controller's right analog stick (C-stick) is used to provide gyro-style input to the game. This allows motion-related controls to be operated with a controller instead of requiring the phone's physical gyroscope.

## How it works

Azahar is a Nintendo 3DS emulator. This fork builds on Azahar's existing Android and controller input support and adds the C-stick gyro functionality.

### Controller input

Compatible Bluetooth or USB controllers can be configured in the emulator's input settings. The controller handles the game's regular buttons and analog-stick controls.

### C-stick gyro

The C-stick gyro feature maps movement of the controller's right analog stick to the emulated motion input expected by the game. It is intended for _Kirby: Triple Deluxe_ and provides an alternative to using the phone's physical motion sensors.

The behavior may differ from using a real gyroscope, and compatibility with other games or controller configurations is not guaranteed.

## Intended use and limitations

- **Primary target:** _Kirby: Triple Deluxe_ on Android.
- **Main addition:** C-stick gyro emulation using a controller's right analog stick.
- **Status:** experimental personal project. Builds may change or contain bugs.
- **Compatibility:** not every 3DS title, controller, or Android device has been tested.

This repository does not include games, game updates, system files, keys, or copyrighted Nintendo content. You must provide any game files you use and comply with the laws applicable to you.

## Building and downloads

Android builds are intended to be distributed through this repository's [GitHub Releases](https://github.com/Fe2rr/azahar-rf-gyro/releases). Source code and build workflows are available in this repository.

Because this is a personal-use fork, releases may be infrequent and support is not guaranteed. Please do not report issues from this fork to the upstream Azahar project unless you can reproduce them on an unmodified official build.

## License

The main project code is distributed under the **GNU General Public License, version 3 or later (GPL-3.0-or-later)**. See [LICENSE.txt](LICENSE.txt) for the full license text.

Some individual files and bundled components have their own copyright notices and license terms. Third-party libraries and Git submodules retain their respective upstream licenses. The license of a component does not change simply because it is included in this fork.

When redistributing binaries, make sure to comply with the applicable license terms, including providing the corresponding source code and preserving required copyright and license notices. This README is a summary, not a substitute for the license files shipped with the project.

## Credits and acknowledgements

- **[Azahar Emulator Project](https://github.com/azahar-emu/azahar)** — the emulator this project is based on, and its maintainers and contributors.
- **[Citra Emulator Project](https://github.com/citra-emu)** — the original project and substantial upstream work inherited by Azahar.
- **[RFandango](https://github.com/rfandango)** — related Azahar RF work.
- All contributors to the third-party libraries and tools listed in the repository's submodules and build files.

Please consult the upstream projects and individual dependency repositories for their full contributor lists and license notices.

## Disclaimer

Azahar RF Gyro is an independent, unofficial project. It is not endorsed by, sponsored by, or affiliated with the Azahar or Citra projects, Nintendo, or any hardware manufacturer. Nintendo, 3DS, and Kirby are trademarks of their respective owners. _Kirby: Triple Deluxe_ is mentioned solely to describe the project's intended personal-use target.
