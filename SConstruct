#!/usr/bin/env python
import os
import sys
import hashlib
import re
import shutil
import subprocess
import tempfile
import urllib.request
import zipfile
from pathlib import PurePosixPath

from SCons.Variables import BoolVariable

GODOT_CPP_VERSION = "10.0.1-stable"
OPEN62541_VERSION = "v1.5.4"
OPEN62541_SHA256 = {
    "open62541.c": "9768d3f019ff67be0f9a815d0acd09a9e1906b0dcbb373512343aa41feecd87f",
    "open62541.h": "b6edbc3b2d213927750af9774adc13f3bb9bbfa52199aa46f9e57cf657186afe",
}

script_dir = Dir("#").abspath
thirdparty = os.path.join(script_dir, "thirdparty")
godot_cpp = os.path.join(thirdparty, "godot-cpp")
project_bin = os.path.join(script_dir, "bin")

def ensure_dependencies():
    os.makedirs(thirdparty, exist_ok=True)
    if not os.path.isfile(os.path.join(godot_cpp, "SConstruct")):
        if os.path.exists(godot_cpp):
            raise RuntimeError("Incomplete godot-cpp directory: " + godot_cpp)
        print("Downloading godot-cpp ({})...".format(GODOT_CPP_VERSION))
        url = "https://codeload.github.com/godotengine/godot-cpp/zip/refs/tags/" + GODOT_CPP_VERSION
        with tempfile.TemporaryDirectory(dir=thirdparty) as temp:
            archive = os.path.join(temp, "godot-cpp.zip")
            urllib.request.urlretrieve(url, archive)
            root = "godot-cpp-" + GODOT_CPP_VERSION
            with zipfile.ZipFile(archive) as zf:
                for entry in zf.infolist():
                    parts = PurePosixPath(entry.filename).parts
                    if not parts or parts[0] != root or ".." in parts or "\\" in entry.filename:
                        raise RuntimeError("Unexpected path in godot-cpp archive: " + entry.filename)
                zf.extractall(temp)
            extracted = os.path.join(temp, root)
            if not os.path.isfile(os.path.join(extracted, "SConstruct")):
                raise RuntimeError("Downloaded godot-cpp archive is incomplete")
            shutil.move(extracted, godot_cpp)

    files = ("open62541.c", "open62541.h")
    present = [os.path.isfile(os.path.join(thirdparty, name)) for name in files]
    if any(present) and not all(present):
        raise RuntimeError("Both open62541.c and open62541.h must be present in " + thirdparty +
                           "; restore the matching file or remove the remaining file to download both.")
    if not any(present):
        print("Downloading open62541 ({})...".format(OPEN62541_VERSION))
        url = "https://github.com/open62541/open62541/releases/download/{}/".format(OPEN62541_VERSION)
        with tempfile.TemporaryDirectory(dir=thirdparty) as temp:
            for name in files:
                path = os.path.join(temp, name)
                urllib.request.urlretrieve(url + name, path)
                with open(path, "rb") as source:
                    digest = hashlib.sha256(source.read()).hexdigest()
                if digest != OPEN62541_SHA256[name]:
                    raise RuntimeError("Checksum mismatch for " + name)

            # The upstream release targets POSIX and enables mbedTLS. Match the
            # existing portable, unencrypted amalgamation instead.
            header = os.path.join(temp, "open62541.h")
            with open(header, "rb") as source:
                contents = source.read()
            for definition in (b"UA_ARCHITECTURE_POSIX", b"UA_ENABLE_ENCRYPTION_MBEDTLS"):
                old = b"#define " + definition + b"\n"
                if contents.count(old) != 1:
                    raise RuntimeError("Unexpected open62541 configuration: " + definition.decode())
                contents = contents.replace(old, b"/* #undef " + definition + b" */\n")
            with open(header, "wb") as target:
                target.write(contents)
            for name in files:
                shutil.move(os.path.join(temp, name), os.path.join(thirdparty, name))

try:
    ensure_dependencies()
except (OSError, RuntimeError, zipfile.BadZipFile) as error:
    print("ERROR: Could not prepare build dependencies: {}".format(error))
    Exit(1)

# ── Additional variables ──────────────────────────────────────────────────────
# NOTE: iOS variables (ios_simulator, ios_min_version, IOS_TOOLCHAIN_PATH) are
# already defined by godot-cpp's own SConstruct, so they are not redeclared here.
opts = Variables([], ARGUMENTS)
opts.Add(BoolVariable(
    "xcframework",
    "iOS only: assemble an .xcframework from available slices after building",
    True))
env = SConscript(os.path.join(godot_cpp, "SConstruct"))
opts.Update(env)
Help(opts.GenerateHelpText(env))

build_version = os.environ.get("GODOT_OPCUA_BUILD_VERSION", "")
if not build_version:
    try:
        commit = subprocess.check_output(
            ["git", "rev-parse", "--short=12", "HEAD"],
            cwd=script_dir, stderr=subprocess.PIPE, text=True).strip()
        build_version = "dev-" + commit
    except (OSError, subprocess.CalledProcessError) as error:
        print("WARNING: Could not determine Git commit ({}); using dev-unknown. "
              "Set GODOT_OPCUA_BUILD_VERSION to identify this build.".format(error))
        build_version = "dev-unknown"
if not re.fullmatch(r"[A-Za-z0-9][A-Za-z0-9.+-]*", build_version):
    print("ERROR: Invalid GODOT_OPCUA_BUILD_VERSION: {!r}".format(build_version))
    Exit(1)

def write_version_header(target, source, env):
    with open(str(target[0]), "w", encoding="utf-8") as header:
        header.write('#define GODOT_OPCUA_VERSION "{}"\n'.format(source[0].get_contents().decode("utf-8")))
    return 0

version_header = env.Command(
    os.path.join(script_dir, "godot_opcua_version.gen.h"),
    env.Value(build_version),
    Action(write_version_header, "Generating $TARGET"))

# ── iOS host sanity check ─────────────────────────────────────────────────────
if env["platform"] == "ios" and sys.platform != "darwin":
    print("\nERROR: iOS builds require a macOS host with Xcode installed "
          "(current host: {}).\n".format(sys.platform))
    Exit(1)

# ── Windows: link WinSock ────────────────────────────────────────────────────
if env["platform"] == "windows":
    env.Append(LIBS=["ws2_32", "iphlpapi"])

if env["platform"] == "android":
    env.Append(LINKFLAGS=[
        "-Wl,--no-undefined", "-Wl,--no-gc-sections",
        "-Wl,-z,max-page-size=4096",
    ])

# ── open62541 amalgamation ────────────────────────────────────────────────────
env.Append(CPPPATH=[script_dir, thirdparty])

ua_env = env.Clone()

if env.get("is_msvc", False):
    ua_env.Append(CCFLAGS=["/w"])
else:
    ua_env.Append(CCFLAGS=[
        "-Wno-unused-parameter", "-Wno-unused-variable",
        "-Wno-unused-function",  "-Wno-missing-field-initializers",
        "-Wno-implicit-fallthrough", "-Wno-type-limits", "-Wno-pedantic",
        "-Wno-discarded-qualifiers",
        "-Wno-incompatible-pointer-types-discards-qualifiers",
    ])

    # SO_REUSEPORT handling. Key off the TARGET platform, not the host:
    # an iOS or macOS target needs _DARWIN_C_SOURCE; a Linux/Android target
    # falls back to SO_REUSEADDR for old kernels/bionic headers.
    if env["platform"] in ("macos", "ios"):
        ua_env.Append(CPPDEFINES=["_DARWIN_C_SOURCE"])
    elif env["platform"] != "windows":
        ua_env.Append(CPPDEFINES=[("SO_REUSEPORT", "SO_REUSEADDR")])

# iOS produces a static library, so build static objects there.
if env["platform"] == "ios":
    open62541_obj = ua_env.StaticObject(
        os.path.join(thirdparty, "open62541.c"))
else:
    open62541_obj = ua_env.SharedObject(
        os.path.join(thirdparty, "open62541.c"))

# ── Extension sources ─────────────────────────────────────────────────────────
if env["platform"] == "ios":
    godot_opcua_obj = env.StaticObject(os.path.join(script_dir, "src", "godot_opcua.cpp"))
else:
    godot_opcua_obj = env.SharedObject(os.path.join(script_dir, "src", "godot_opcua.cpp"))
env.Depends(godot_opcua_obj, version_header)

sources = [
    open62541_obj,
    os.path.join(script_dir, "opcua_node_id.cpp"),
    godot_opcua_obj,
    os.path.join(script_dir, "src", "register_types.cpp"),
]

# ── Output to bin/ ────────────────────────────────────────────────────────────
os.makedirs(project_bin, exist_ok=True)

if env["platform"] == "ios":
    # godot-cpp's env["suffix"] already contains ".ios.<target>.<arch>" and,
    # for simulator builds, ".simulator" — so device and simulator slices get
    # distinct file names and won't overwrite each other.
    lib_name = "libgodot_opcua{}.a".format(env["suffix"])
    lib_path = os.path.join(project_bin, lib_name)
    library  = env.StaticLibrary(lib_path, source=sources)

    # ── Automatic .xcframework packaging ──────────────────────────────────────
    # env["suffix"] looks like ".ios.template_release.arm64[.simulator]".
    # Derive the sibling slice file names from it so every slice for the same
    # target/flags is found regardless of which one this invocation built.
    cur_suffix = env["suffix"]
    core = cur_suffix[:-len(".simulator")] if cur_suffix.endswith(".simulator") else cur_suffix
    cur_arch = env["arch"]
    if not core.endswith("." + cur_arch):
        print("\nERROR: unexpected iOS suffix '{}'; cannot derive xcframework "
              "slice names.\n".format(cur_suffix))
        Exit(1)
    core_noarch = core[:-len("." + cur_arch)]

    def slice_path(arch, simulator):
        name = "libgodot_opcua{}.{}{}.a".format(
            core_noarch, arch, ".simulator" if simulator else "")
        return os.path.join(project_bin, name)

    xcf_path = os.path.join(project_bin, "godot_opcua{}.xcframework".format(core_noarch))

    def build_xcframework(target, source, env):
        for tool in ("xcodebuild", "lipo"):
            if shutil.which(tool) is None:
                print("ERROR: '{}' not found. Install Xcode command line tools.".format(tool))
                return 1

        device_lib = slice_path("arm64", False)
        sim_libs   = [p for p in (slice_path("arm64", True),
                                  slice_path("x86_64", True)) if os.path.isfile(p)]

        libraries = []
        if os.path.isfile(device_lib):
            libraries.append(device_lib)

        # xcframework allows one library per platform variant, so merge the
        # simulator architectures into a single fat archive when both exist.
        if len(sim_libs) == 2:
            fat = os.path.join(
                project_bin, "libgodot_opcua{}.universal.simulator.a".format(core_noarch))
            rc = subprocess.call(["lipo", "-create", "-output", fat] + sim_libs)
            if rc != 0:
                print("ERROR: lipo failed (exit {}).".format(rc))
                return rc
            libraries.append(fat)
        elif len(sim_libs) == 1:
            libraries.append(sim_libs[0])

        if not libraries:
            print("ERROR: no iOS slices found in {}.".format(project_bin))
            return 1

        # xcodebuild refuses to overwrite an existing xcframework.
        if os.path.isdir(xcf_path):
            shutil.rmtree(xcf_path)

        cmd = ["xcodebuild", "-create-xcframework"]
        for lib in libraries:
            cmd += ["-library", lib]
        cmd += ["-output", xcf_path]

        print("Creating xcframework from:")
        for lib in libraries:
            print("  " + lib)
        return subprocess.call(cmd)

    if env.get("xcframework", True):
        xcframework = env.Command(
            Dir(xcf_path), library, Action(build_xcframework, "Creating $TARGET"))
        AlwaysBuild(xcframework)   # sibling slices may have changed on disk
        Default(xcframework)
else:
    lib_name = "libgodot_opcua{}{}".format(env["suffix"], env["SHLIBSUFFIX"])
    lib_path = os.path.join(project_bin, lib_name)
    library  = env.SharedLibrary(lib_path, source=sources)

Default(library)

print("")
print("┌─ GodotOpcUa build ────────────────────────────────────────────────")
print("│  platform : {}".format(env["platform"]))
print("│  target   : {}".format(env["target"]))
print("│  arch     : {}".format(env.get("arch", "?")))
print("│  output   : {}".format(lib_path))

if env["platform"] == "ios":
    print("│")
    print("│  simulator    : {}".format(env.get("ios_simulator", "?")))
    print("│  min iOS ver  : {}".format(env.get("ios_min_version", "?")))
    print("│  xcframework  : {}".format(
        xcf_path if env.get("xcframework", True) else "disabled"))
    print("│  CC           : {}".format(env.get("CC", "?")))
    print("│  CXX          : {}".format(env.get("CXX", "?")))

print("└───────────────────────────────────────────────────────────────────")
print("")

# =============================================================================
# iOS packaging note
# -----------------------------------------------------------------------------
# The .xcframework is built automatically after each iOS build (disable with
# xcframework=no). A full device + simulator package needs three runs:
#
#   scons platform=ios arch=arm64  target=template_release
#   scons platform=ios arch=arm64  ios_simulator=yes target=template_release
#   scons platform=ios arch=x86_64 ios_simulator=yes target=template_release  # optional
#
# Result: bin/godot_opcua.ios.template_release.xcframework
# (re-created on every run from whichever slices are present; stale slices
#  from earlier builds are included, so rebuild all slices after source changes).
#
# Reference it in your .gdextension file:
#
#   [libraries]
#   ios.debug   = "res://bin/godot_opcua.ios.template_debug.xcframework"
#   ios.release = "res://bin/godot_opcua.ios.template_release.xcframework"
# =============================================================================
