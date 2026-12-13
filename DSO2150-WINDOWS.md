# DSO-2150 Windows build

This experimental build is based on the `Fixes` revision of coozoo/openhantek,
which shares history with the original OpenHantek project. It includes fixes
for DSO-2150 capture length initialization and reading the complete device
offset calibration table, along with Windows MinGW build changes and diagnostic
logging.

The DSO-2150 was tested on Windows 11 with memory integrity enabled. WinUSB was
installed for both USB identities: `04b4:2150` before firmware upload and
`04b5:2150` after firmware upload. The original Hantek software may not work
while WinUSB is selected.

The device displayed a test waveform, but CH1 showed a nonzero reading with the
probe shorted and its voltage accuracy has not been verified. This is a debug
build, not a calibrated measurement instrument. Verify readings against a
trusted instrument before relying on them. The executable is unsigned.

## Building with MSYS2 UCRT64

Install the UCRT64 GCC, CMake, Ninja, Qt 5 base and tools, Qt 5 SVG, FFTW and
libusb packages. From a UCRT64 terminal:

```sh
cmake -S . -B build-debug -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build build-debug
```

Qt and other runtime libraries are required next to the executable or on PATH.
The release archive includes the runtime libraries used for the Windows test.