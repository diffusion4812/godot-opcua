# godot-opcua

OPC UA integration for Godot 4.3 and newer.

## Building

Install Python, SCons and a C/C++ toolchain for the target platform. From this
directory, run:

```sh
scons
scons target=template_release
```

The built extension exposes its version to GDScript as
`GodotOpcUa.get_version()`. Release builds embed the release tag (for example
`v1.2.3`); other builds use `dev-` followed by the abbreviated Git commit.
Local builds without Git use `dev-unknown` and print a warning. A local build
can set an explicit identifier using the `GODOT_OPCUA_BUILD_VERSION`
environment variable. Local uncommitted changes are not reflected in the
commit-based identifier.

The first invocation downloads godot-cpp `godot-4.3-stable` and the open62541
`v1.5.4` amalgamation into `thirdparty/`. Subsequent builds reuse those files,
including any existing local copies. If only one of `open62541.c` and
`open62541.h` is present, restore its matching file or remove the remaining
file to download the pair again. An incomplete `thirdparty/godot-cpp`
directory must be removed or repaired manually.

The downloaded open62541 header is configured for automatic platform
detection and **without encryption**, matching the existing local
configuration. Encrypted OPC UA connections require a separately configured
open62541 build and its crypto dependencies.

Build output goes to `bin/`, matching the paths in `godot_opcua.gdextension`.
For example:

```sh
scons platform=windows arch=x86_64 target=template_debug
scons platform=android arch=arm64 target=template_release android_api_level=21
scons platform=ios arch=arm64 target=template_release
scons platform=ios arch=arm64 ios_simulator=yes target=template_release
```

Android builds need the Android NDK configured for godot-cpp, using
`ANDROID_NDK_ROOT` or `ANDROID_HOME`. iOS builds require macOS and Xcode.
They create an xcframework from the available device and simulator slices;
use `xcframework=no` to skip packaging. Rebuild all slices after source
changes to avoid packaging stale slices. The iOS extension also requires the
matching godot-cpp static library referenced by the `.gdextension` file.

The GitHub Actions release-build workflow uploads a separate `bin/` artifact
for each platform and architecture. Its iOS artifact contains the device
slice only; build simulator slices locally when they are needed. The workflow
caches the godot-cpp library per build configuration and runner image; the
extension itself is rebuilt on every run.

## Releasing

Release versions follow semantic versioning and use Git tags such as
`v0.1.0` or `v1.0.0-rc.1`. Push a tag to build that commit and publish a
GitHub Release containing the compiled assets. Prerelease tags create
prereleases. To rerun a release manually, run the publish workflow with an
existing tag or version and select **Publish a GitHub Release**. The build
and packaged extension descriptor both come from the tagged commit.
