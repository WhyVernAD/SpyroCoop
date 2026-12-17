# Spyro 1 Co-op Mod (`SpyroCoopNative`) — Build Guide

This folder contains the full C++ source code for **SpyroCoopNative** (Spyro the Dragon — Reignited Trilogy, Part 1) and the optional Steam Friends/Relay helper **SpyroCoopSteam**.

All paths in the build scripts and commands below are relative to this folder.

---

## Directory Layout

```text
SpyroCoop-Part1-Source/
├── BUILD.md                  # This build guide
├── build_mod.bat             # Configures & builds SpyroCoopNative.dll -> .\out\main.dll
├── build_steam_helper.bat    # Builds SpyroCoopSteam.exe -> .\out\SpyroCoopSteam.exe
├── deps/                     # (Created in Step 1) RE-UE4SS dependency
│   └── RE-UE4SS/
├── mod/
│   └── SpyroCoopNative/      # Native UE4SS C++ mod source & CMakeLists.txt
│       ├── CMakeLists.txt
│       └── src/
├── steam/
│   └── SpyroCoopSteam.cpp    # Standalone Steam helper (AppID 480 / Spacewar relay)
└── out/                      # (Created on build) Compiled binaries
```

---

## Prerequisites

1. **Windows 10/11 (64-bit)**
2. **Visual Studio 2022** (Community, Pro, Enterprise, or Build Tools) with the **Desktop development with C++** workload (MSVC x64 toolset + Windows 10/11 SDK).
3. **CMake** (3.22+) and **Ninja** (both are included if you check *C++ CMake tools for Windows* in the Visual Studio Installer, or install via `winget install Kitware.CMake Ninja-build.Ninja`).
4. **Git** (`git` on `PATH`).
5. **Rust / Cargo** (only required by RE-UE4SS's `patternsleuth_bind` sub-build — install via https://rustup.rs/).

---

## Step 1: Clone `RE-UE4SS` Inside This Folder

Open **Command Prompt** or **PowerShell** inside this `SpyroCoop-Part1-Source` folder and run:

```bat
git clone --recursive https://github.com/UE4SS-RE/RE-UE4SS.git deps\RE-UE4SS
git -C deps\RE-UE4SS checkout b4cefa1
git -C deps\RE-UE4SS submodule update --init --recursive
```

> **Note:** Commit `b4cefa1` is the exact UE4SS v3.0.1-beta revision tested with Spyro Reignited Trilogy and this mod.

---

## Step 2: Build `SpyroCoopNative.dll`

Run the included batch script from this folder:

```bat
build_mod.bat
```

What `build_mod.bat` does automatically:
1. Locates Visual Studio 2022 (`vcvars64.bat`) via `vswhere.exe`.
2. Patches `deps\RE-UE4SS\cppmods\CMakeLists.txt` (once) to add the `SPYRO_COOP_NATIVE_DIR` subdirectory hook.
3. Configures CMake into `deps\RE-UE4SS\build_cmake_Game__Shipping__Win64` with `-DCMAKE_BUILD_TYPE=Game__Shipping__Win64` and `-DSPYRO_COOP_NATIVE_DIR=".\mod\SpyroCoopNative"`.
4. Compiles the `SpyroCoopNative` target (the first build also builds UE4SS static libs and takes a few minutes; subsequent incremental rebuilds take ~15–25 seconds).
5. Copies the resulting DLL to:
   ```text
   .\out\main.dll
   ```

### Manual CMake Commands (Alternative)

If you prefer running CMake manually from an **x64 Native Tools Command Prompt for VS 2022** inside this folder:

```bat
cmake -S deps\RE-UE4SS -B deps\RE-UE4SS\build_cmake_Game__Shipping__Win64 -G "Ninja" ^
  -DCMAKE_BUILD_TYPE=Game__Shipping__Win64 ^
  -DSPYRO_COOP_NATIVE_DIR="%CD%\mod\SpyroCoopNative"

cmake --build deps\RE-UE4SS\build_cmake_Game__Shipping__Win64 --target SpyroCoopNative --parallel
```

The built binary will be at:
```text
deps\RE-UE4SS\build_cmake_Game__Shipping__Win64\Game__Shipping__Win64\bin\SpyroCoopNative.dll
```

---

## Step 3: Build `SpyroCoopSteam.exe` (Optional — for Steam Friends / Relay)

`SpyroCoopSteam.exe` is **only needed if you want to invite Steam friends and route packets through Valve's Steam Relay** (no port forwarding required). It is compiled as a standalone `.exe` because Spyro Reignited Trilogy already initializes its own Steam session (AppID `996580`) with an older 2018 `steam_api64.dll` that lacks `ISteamNetworkingMessages`; Steamworks does not allow opening a second AppID (`480` / Spacewar) in the same process.

If you only play over **LAN / Direct IP / Radmin VPN / ZeroTier**, you can skip this step completely — `SpyroCoopNative` works without `SpyroCoopSteam.exe`.

No Steamworks SDK headers are required to compile it (it loads flat C functions from `steam_api64.dll` dynamically at runtime). Run from this folder:

```bat
build_steam_helper.bat
```

Output:
```text
.\out\SpyroCoopSteam.exe
```

> At runtime, place a modern 64-bit `steam_api64.dll` (Steamworks SDK 1.50+) next to `SpyroCoopSteam.exe`.

---

## Step 4: Installing the Compiled Files

Copy the compiled files into your Spyro Reignited Trilogy UE4SS mods directory:

```text
<GameRoot>\Falcon\Binaries\Win64\ue4ss\Mods\SpyroCoopNative\dlls\main.dll
<GameRoot>\Falcon\Binaries\Win64\ue4ss\Mods\SpyroCoopNative\dlls\SpyroCoopSteam.exe   (optional)
<GameRoot>\Falcon\Binaries\Win64\ue4ss\Mods\SpyroCoopNative\dlls\steam_api64.dll      (optional)
```

Make sure `SpyroCoopNative : 1` is enabled in:
```text
<GameRoot>\Falcon\Binaries\Win64\ue4ss\Mods\mods.txt
```
