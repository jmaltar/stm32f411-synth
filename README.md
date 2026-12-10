# stm32f411-synth

A real-time polyphonic synthesizer on an STM32F411 (Cortex-M4 at 96 MHz), built on the [synth](https://github.com/jmaltar/synth) engine, which is included as a git submodule. It runs bare-metal: the entire signal path runs in the DMA interrupt, without allocations. The board appears as a USB MIDI device: send notes from a DAW or route a MIDI keyboard with `aconnect`, and the sound comes out of a PCM5102A DAC at 48 kHz.

The voice type, its envelope and the number of voices are compile-time settings (see [Configuration](#configuration)), and the board keeps up with up to 11 FM voices or 27 voices of the simple type (see [Measured](#measured)). The other units of the engine, i.e., the plucked-string voice, several voice types in one synthesizer, the delay and the reverberator, can be used in this firmware as well; the README of the engine shows how.

The same engine runs in [stm32h723-synth](https://github.com/jmaltar/stm32h723-synth) (Cortex-M7), [esp32-s3-synth](https://github.com/jmaltar/esp32-s3-synth) (Xtensa LX7) and [desktop-synth](https://github.com/jmaltar/desktop-synth) (Linux).

## Hardware

- **Board**: WeAct STM32F411CEU6 (BlackPill)
- **CPU**: ARM Cortex-M4 @ 96 MHz (HSE 25 MHz, PLL to 96 MHz)
- **Audio**: PCM5102A DAC via I2S2 (SPI2), 48 kHz stereo 16-bit, Philips standard (I2S PLL: 25 MHz / 25 x 192 / 5 = 38.4 MHz, which gives exactly 48 kHz)
- **MIDI**: USB OTG FS (TinyUSB device, appears as USB MIDI)
- **Debug**: UART1 @ 115200 baud (e.g. via [WeAct MiniDebugger](https://github.com/WeActStudio/WeActStudio.MiniDebugger))

### I2S wiring (to PCM5102A)

![STM32F411 setup](imgs/stm32f411.JPEG)

| STM32 pin | Function | PCM5102A pin |
|-----------|----------|--------------|
| PB12 | I2S2_WS | LCK |
| PB13 | I2S2_CK | BCK |
| PB15 | I2S2_SD | DIN |

PCM5102A configuration pins:

| PCM5102A pin | Connect to |
|--------------|------------|
| FMT | GND |
| SCL | GND |
| DMP | GND |
| FLT | GND |
| GND | GND |
| VCC | 5V |
| XMT | 3.3V |

### USB

Connect the USB port of the board to a computer. It enumerates as a USB MIDI device. Send notes from a DAW, or route a hardware MIDI keyboard through the PC with `aconnect`:

```bash
# list MIDI ports
aconnect -l

# route a MIDI keyboard (e.g. client 24) to the synth (e.g. client 28)
aconnect 24:0 28:0
```

### UART debug

| STM32 pin | Function |
|-----------|----------|
| PA9 | USART1 TX |
| PA10 | USART1 RX |

Baud rate: 115200 8N1. The firmware prints two lines at boot and one line for every MIDI message it receives.

## How it works

On boot, the synth engine computes its tables when the global `synth` object is constructed, i.e., before `main`. The firmware then initializes the system clock (96 MHz via PLL) and the peripherals (I2S, DMA, UART, USB). The I2S peripheral starts a circular DMA transfer from a double-buffered audio buffer.

The DMA triggers two callbacks:
- **Half-complete** -- fills the first half of the buffer with fresh samples
- **Full-complete** -- fills the second half

Each callback calls `synth(buffer)`, which renders one block of audio (16 mono samples, written as 16 stereo frames = 32 int16 values) by summing all active voices. The whole DMA buffer holds 64 int16 values, i.e., 32 stereo frames.

In the main loop, `tud_task()` polls the USB stack and `midi_task()` reads incoming MIDI packets. Note on/off events are forwarded to the synth with interrupts briefly disabled to prevent races with the DMA callbacks.

## Toolchain

- `gcc-arm-none-eabi` with C++20 support (built with 14.2)
- CMake >= 3.22 and Ninja
- [TinyUSB](https://github.com/hathach/tinyusb) sources. By default the copy that comes with the Pico SDK 2.3.1 is used, in `~/.pico-sdk/sdk/2.3.1/lib/tinyusb/src`
- OpenOCD (for flashing via ST-Link)

Install on Ubuntu/Debian:

```bash
sudo apt install gcc-arm-none-eabi cmake ninja-build openocd
```

## Build

Clone with submodules:

```bash
git clone --recurse-submodules https://github.com/jmaltar/stm32f411-synth.git
```

Build:

```bash
cmake --preset Release -S .
cmake --build build/Release -j$(nproc)
```

The Release build compiles every source file with `-O2`, without `-ffast-math` and without link-time optimization. The C++ sources are compiled with `-std=c++20`, without compiler extensions. Release is also the build type when none is given.

For debug (`-O0 -g3`):

```bash
cmake --preset Debug -S .
cmake --build build/Debug -j$(nproc)
```

To build against another checkout of the engine instead of the submodule:

```bash
cmake --preset Release -S . -DSYNTH_DIR=/path/to/synth
```

To use TinyUSB from another location:

```bash
cmake --preset Release -S . -DTINYUSB_DIR=/path/to/tinyusb/src
```

VS Code tasks: **Build Release** (the default build task), **Build Debug**.

Note: clangd is configured to use `build/Release/compile_commands.json`, so build Release at least once for IDE features (go-to-definition, diagnostics) to work. After building, run **clangd: Restart language server** from the VS Code command palette.

## Flash

Connect a [WeAct MiniDebugger](https://github.com/WeActStudio/WeActStudio.MiniDebugger) (or any ST-Link V2 compatible probe) to the SWD header, then:

```bash
openocd -f interface/stlink.cfg -f target/stm32f4x.cfg \
  -c 'program build/Release/stm32f411-synth.elf verify reset exit'
```

VS Code tasks: **Flash Debug**, **Flash Release**, **Clean Debug**, **Clean All (wipe build/)**.

## Configuration

- `SYNTH_N_VOICES=6` -- the number of voices that can sound together (set in `CMakeLists.txt`)
- The voice type is set in `Core/Src/main.cpp`, e.g., `SimpleVoice<...>` instead of `FMVoice<...>`, or `FMVoice<..., ADSR_Ramp>` for the other envelope. The block length (16 mono samples per DMA callback) is `buffer_length_div_4` in `constants.h` of the engine
- I2S DMA buffer: 64 int16 values (32 stereo frames), refilled in two halves of 16 frames
- DMA interrupt priority: 1. `MX_DMA_Init()` in `main.cpp` sets 13, but `HAL_I2S_MspInit()` in `stm32f4xx_hal_msp.c` runs after it and sets 1. The USB interrupt has priority 2, so it cannot interrupt the audio callback; the SysTick has priority 15. The UART is used without an interrupt

## Measured

With the measurement firmware in the directory `bench` of the [engine](https://github.com/jmaltar/synth), the build settings described above, `float` samples and blocks of 16 samples:

| Voice | Envelope | Cycles per voice and block | Share of the block period | Largest number of voices |
|-------|----------|---------------------------:|--------------------------:|-------------------------:|
| `FMVoice` | `ADSR_LI` | 2,895 | 9.05 % | 9 |
| `FMVoice` | `ADSR_Ramp` | 2,477 | 7.74 % | 11 |
| `SimpleVoice` | `ADSR_LI` | 1,200 | 3.75 % | 22 |
| `SimpleVoice` | `ADSR_Ramp` | 989 | 3.09 % | 27 |

The largest number of voices is the one up to which no block was missed, with notes added one at a time.
