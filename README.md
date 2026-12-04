# SSO-25 on YUP (test port)

The SSO-25 organ (Lowrey Festival) built on [YUP](https://github.com/kunitoki/yup) instead of JUCE.
A test, kept apart from the main repository. The sound engine (`Source/dsp`) is the JUCE version's
code, unchanged; the parameters, MIDI, MIDI learn, factory presets, `.fxp` preset files (shared with the
JUCE version) and the saved state work as in the JUCE version. The console is redrawn with YUP's GPU
renderer: real soft shadows, and tabs that tip over a few frames.

## Build

```
cmake -G Ninja -B build -DCMAKE_BUILD_TYPE=Release [-DYUP_DIR=/path/to/yup]
cmake --build build
```

Left empty, `YUP_DIR` makes CMake clone the YUP commit this port was made with. Targets: VST3, CLAP,
LV2, standalone, and `EngineTest` (the engine on its own; it writes demo WAVs to the folder you give it).
Only built and tried on Linux (x86_64).
