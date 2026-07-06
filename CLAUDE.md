# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this project is

**PortaPack Mayhem External Module Developer Kit ("MDK")** — hardware + software for an
ESP32-S3-based expansion module that plugs into a [HackRF + PortaPack H4](https://github.com/portapack-mayhem/mayhem-firmware).

The module extends the PortaPack with extra peripherals (UART, IR, Wi-Fi, sensors, etc.).
It talks to the PortaPack over **I2C**, where the ESP32-S3 is the I2C **slave** and the
PortaPack firmware is the **master**.

The repo has three concerns:
- **PCB / hardware design** — `pcb/` (KiCad project + JLCPCB production files)
- **Standalone PortaPack apps** — ARM Cortex-M0 UI apps that run *on the PortaPack* but are
  stored in and served by the ESP32 module (`src/uart`, `src/tir`, `src/sattrack`, …)
- **ESP32-S3 firmware** — the module's own firmware (`src/portapack-external-module/`)

## The two-part software model (read this first)

The single most important thing to understand: **a feature is usually two programs.**

1. A **standalone app** (ARM, `Cortex-M0`, Thumb) — the on-screen UI. Compiled with
   `gcc-arm-none-eabi` into a raw binary blob (`.ppmp`), then converted into a C header
   (`.h`) containing an `unsigned char <name>[]` array.
2. The **ESP32-S3 firmware** — embeds that header, registers the app with `PPHandler`, and
   implements the "backend" (talking to real hardware, handling custom I2C commands).

Flow: the PortaPack, at runtime, pulls the standalone app binary from the ESP32 over I2C and
executes it. The app then issues I2C commands back to the ESP32 to do actual work.

```
 standalone app (ARM)          ESP-IDF firmware (Xtensa)          PortaPack (ARM, master)
 src/uart/*.cpp   --build-->   embeds uart_app.h                  runs the app binary
   |  cmake + arm-none-eabi      PPHandler::add_app(uart_app)       |  i2c_read(cmd,...)
   v                             PPHandler::add_custom_command()  <-+
 build/uart_app.ppmp  --create_header.py-->  build/uart_app.h --> #include in main.cpp
```

Because the app binary is embedded in the firmware, **the standalone app must be built
*before* the ESP32 firmware** (the firmware's `CMakeLists.txt` includes `../../uart/build`).

## Repository layout

```
pcb/                              KiCad hardware design; pcb/production/ = JLCPCB fab files
docs/                             Images, schematics, ESP32-S3 datasheets/reference manuals
src/
  common/                         Shared code for ALL standalone apps
    standalone_application.hpp    The app <-> firmware ABI (API struct + app info struct)
    pp_commands.hpp               Registry of I2C command IDs (0xa000+). Do not reuse.
    standaloneviewmirror.*        NavigationView bridge used by the standalone runtime
    ui/                           UI framework ported from mayhem-firmware (widgets, fonts,
                                  FatFs `ff.h`, painter, geomap, text entry, theme, …)
    config/                       Toolchain + build tooling (see below)
      arm-none-eabi-toolchain.cmake
      rules.cmake                 ChibiOS-style compile/link rules
      standalone_application_linker_script.ld
      Dockerfile                  Debian + gcc-arm-none-eabi build image
      create_header.py            .ppmp binary -> C header (pads to multiple of 128)
  <appname>/                      One directory per standalone app (see "App anatomy")
  portapack-external-module/      The ESP32-S3 ESP-IDF firmware project
    main/main.cpp                 app_main(): registers apps + custom commands, runs UART demo
    main/ppi2c/                   PPHandler (I2C slave protocol) + i2c_slave_driver
    sdkconfig                     ESP-IDF config
    .devcontainer/                ESP-IDF dev container
```

### Standalone apps present

| Dir | Purpose |
|-----|---------|
| `src/uart` | Reference/example app — displays UART data from module pin 14 |
| `src/tir` | IR transmit/receive (Flipper `.ir` file support) |
| `src/sattrack` | Satellite tracking |
| `src/map` | **Test-only** app for the geomap UI. Not shipped anywhere. |
| `src/aboutrain` | Demo app |
| `src/wifisettings` | Wi-Fi STA/AP configuration |
| `src/espmanager` | ESP manager (airplane mode) |
| `src/espapps` | On-device app manager |

## App anatomy (standalone apps)

Every standalone app directory follows the same shape:

- `standalone_application_entry.cpp` — declares the `_standalone_application_information`
  struct placed in the `.standalone_application_information` linker section. This is the
  app's manifest: name (≤16 bytes), 16×16 monochrome icon bitmap (32 bytes), `icon_color`
  (RGB565), `menu_location`, and function pointers (`initialize`, `on_event`, `shutdown`,
  `PaintViewMirror`, `OnTouchEvent`, `OnFocus`, `OnKeyEvent`, `OnEncoder`, `OnKeyboad`).
- `<app>.hpp` / `<app>.cpp` — the `ui::View` subclass with the actual UI and logic.
- `CMakeLists.txt` — near-identical across apps; only `project(<name>_app ...)` changes.
  Globs all `*.c`/`*.cpp` (including `common/`), targets `cortex-m0` + Thumb, C++20 (falls
  back to C++17), `-fno-rtti -fno-exceptions`, and post-build runs objcopy → `create_header.py`.
- `build.sh` — Docker build (build image → cmake → make). `prebuild.sh` — builds the image only.
- `Readme.md` — per-app build notes.

The ABI version is `CURRENT_STANDALONE_APPLICATION_API_VERSION` in
`src/common/standalone_application.hpp` (currently **4**). Apps call into the firmware/PortaPack
through the `_api` pointer (`standalone_application_api_t`): memory, drawing, `i2c_read`,
FatFs file ops, screen size, `exit_app`, etc. When extending the ABI, add fields **only at the
end** under a new `// Version N` block and bump the version — do not reorder existing fields.

`menu_location` values (`app_location_t`): `UTILITIES, RX, TX, DEBUG, HOME, SETTINGS, GAMES, TRX`.

## Building

### Standalone apps (ARM)

Requires `gcc-arm-none-eabi` (same toolchain as mayhem-firmware). The recommended path is
Docker, so no host toolchain is needed.

Native:
```bash
cd src/uart
cmake -DCMAKE_TOOLCHAIN_FILE=../common/config/arm-none-eabi-toolchain.cmake -B build -S.
make -C build
```

Docker (from an app dir):
```bash
./prebuild.sh   # builds the arm-docker-build image once
./build.sh      # runs cmake + make inside the container
```

Build products land in `build/`: `<name>_app.ppsi.elf`, `<name>_app.ppmp` (raw binary),
`<name>_app.h` (embeddable header), plus `.map` and `.objdump.txt`.

Note: some apps (`espapps`, `espmanager`, `wifisettings`) reference the toolchain/config with
paths relative to their own dir (`config/...`) rather than `../common/config/...`. Follow each
app's own `Readme.md` for the exact invocation.

### ESP32-S3 firmware (ESP-IDF)

```bash
cd src/portapack-external-module
idf.py -p <PORT> flash monitor    # exit monitor with Ctrl-]
```

Or use the VS Code **ESP-IDF extension** (open `src/portapack-external-module`, then
build/flash/monitor).

> **Critical version constraint:** ESP-IDF **5.4** introduced a breaking change in the I2C
> subsystem. Use the **latest 5.3.x**, not 5.4+.

Because the firmware `#include`s `uart_app.h` from `../../uart/build`, **build the uart
standalone app first** (and any other app whose header the firmware embeds).

## I2C protocol & conventions

- ESP32-S3 is the I2C **slave** at address `0x51`; `SDA=GPIO6`, `SCL=GPIO5` (see `main.cpp`).
- `PPHandler` (`main/ppi2c/pp_handler.hpp`) is the firmware-side protocol engine. It:
  - serves app binaries to the PortaPack (`add_app`; **app size must be a multiple of 32
    bytes** — enforced by `static_assert` in `main.cpp`, header is zero-padded to satisfy it),
  - dispatches **custom commands** registered via `add_custom_command(cmd, got_cb, send_cb)`,
  - exposes optional sensor callbacks (GPS, orientation, environment, light, shell).
- **All `PPHandler` callbacks run in ISR context** — keep them minimal and fast; avoid
  blocking calls, allocation-heavy work, or anything not ISR-safe.
- **Command ID registry:** reserved/known commands live in `src/common/pp_commands.hpp`
  (range `0xa000+`). App-specific "user" commands start at `0x7F01` (`USER_COMMANDS_START`).
  Both the standalone app (`enum class Command`) and the firmware `#define`s must agree on the
  numeric value — keep the two sides in sync when adding a command.
- Apps invoke commands with `_api->i2c_read((uint8_t*)&cmd, 2, data.ptr, data.len)`; a command
  is 2 bytes little-endian. See `src/uart/uart.hpp` + `src/portapack-external-module/main/main.cpp`
  for a complete request/response example (baud rate get/inc/dec, chunked data reads).

## Conventions & gotchas

- **License headers:** most source files carry the GPL v2+ header ("This file is part of
  PortaPack"). Preserve it; add it to new files that mirror existing ones.
- **No RTTI, no exceptions** in standalone apps (compiler flags). Don't introduce `dynamic_cast`
  or `throw` in `src/<app>`/`src/common`. (The ESP-IDF firmware side is a normal C++ project.)
- **`common/` is shared** across every app via CMake globbing. A change there affects all apps —
  much of it is vendored from mayhem-firmware, so keep it aligned rather than diverging.
- **Adding a new standalone app:** copy an existing app dir (e.g. `uart`), rename the
  `project(...)` in `CMakeLists.txt`, edit `standalone_application_entry.cpp` (name, icon,
  menu location, callbacks), implement the `View`, then build and embed the resulting `.h` in
  the firmware via `PPHandler::add_app(...)`.
- **Adding an I2C command:** pick an unused ID (extend `pp_commands.hpp` for shared ones, or
  use the `0x7F01+` user range), define it identically on both sides, register it with
  `add_custom_command`, and remember the callback is ISR context.
- `.gitignore` excludes `**/build/` and `.vscode` — build outputs are not committed.

## Where to look

- Standalone ABI / app manifest: `src/common/standalone_application.hpp`
- Reference app (UI + I2C usage): `src/uart/`
- Firmware entry / app registration / command handlers: `src/portapack-external-module/main/main.cpp`
- I2C slave protocol: `src/portapack-external-module/main/ppi2c/`
- Build tooling: `src/common/config/`
- Hardware, pinout, schematics: `README.md` + `docs/`
