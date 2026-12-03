# SX3Native

**SX3Native** is an Android ARM64 PlayStation 3 emulator project built on the ARMSX3/RPCS3 codebase.

The project keeps its own repository identity while retaining upstream copyright notices, file-level licenses, and the applicable GPL-2.0-only terms. SX3Native is an independent community project and is not affiliated with Sony Interactive Entertainment.

## Project scope

- Android `arm64-v8a` target.
- ARMv8.2-A build target as supported by the current upstream build configuration.
- Native Android application with a separately built emulator core.
- MediaTek and Mali compatibility/performance work is a development goal; device-specific performance and game compatibility must be measured and verified rather than assumed.

## Build requirements

Use:

- Android SDK and NDK r27 or newer.
- CMake 3.30 or newer.
- JDK 17.
- Ninja and the Android command-line build tools.

The build below follows the current Android project layout. The UI directory is still named `android/armsx3-ui` internally; this legacy directory name is intentionally retained to avoid breaking existing build scripts and source references.

## Get the source

Clone this repository with its submodules, then fetch the two third-party checkouts that are not configured as submodules:

```sh
git clone --recursive https://github.com/suisuisui734-spec/SX3Native.git
cd SX3Native

git clone https://github.com/SnowflakePowered/librashader 3rdparty/librashader
git clone https://github.com/bylaws/libadrenotools android/armsx3-ui/app/src/main/cpp/libadrenotools
```

## Build the emulator core

Set `ANDROID_HOME` to your installed Android SDK directory. Replace `<ndk-version>` with the installed NDK directory name.

```sh
export ANDROID_HOME="$HOME/Android/Sdk"

cmake -B build-android -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE="$ANDROID_HOME/ndk/<ndk-version>/build/cmake/android.toolchain.cmake" \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-31 \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo

cmake --build build-android --target armsx3-core -j"$(nproc)"
```

Strip the resulting library and copy it into the Android app's JNI library directory:

```sh
llvm-strip --strip-unneeded build-android/android/libarmsx3-core.so
mkdir -p android/armsx3-ui/app/src/main/jniLibs/arm64-v8a
cp build-android/android/libarmsx3-core.so \
  android/armsx3-ui/app/src/main/jniLibs/arm64-v8a/
```

## Build the Android app

```sh
cd android/armsx3-ui
./gradlew :app:assembleGithubRelease
```

The exact Gradle task and output path can vary with the checked-in Android Gradle Plugin configuration. Inspect available tasks with `./gradlew :app:tasks` if the named variant is not available. The emulator core is built separately; Gradle does not compile it automatically.

The core library must be rebuilt and copied again after changes under `rpcs3/` or `android/src/`.

## Optional third-party components

The Discord Social SDK is proprietary and is not included in this repository. Do not commit or redistribute its SDK files. Configure the local SDK only if you have the appropriate developer access and intend to enable that optional integration. The build can omit the feature when the SDK is absent, as supported by the current Gradle configuration.

## Firmware and games

SX3Native does not include PS3 firmware or commercial game files. Users must provide firmware and games they are legally entitled to use. No Sony firmware, game data, or other Sony-owned content is distributed by this project.

## Upstream credits and licensing

SX3Native is derived from the official [ARMSX3](https://github.com/ARMSX2/ARMSX3) Android ARM64 port and [RPCS3](https://github.com/RPCS3/rpcs3). Their developers retain copyright in their respective contributions.

The main project license is **GPL-2.0-only**, consistent with the upstream project. Some files and bundled third-party components may have different licenses; check each file's header and the relevant third-party license before modifying or redistributing them. Preserve existing copyright and license notices, identify your modifications, and comply with the applicable license terms.

## Trademarks

PlayStation, PS3, and XMB are trademarks or registered trademarks of Sony Interactive Entertainment Inc. SX3Native is not affiliated with, endorsed by, or sponsored by Sony Interactive Entertainment.
