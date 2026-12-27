# Blood on Intel Macs

Blood for Intel Macs (`x86_64-apple-darwin`) is experimental. CI doesn't build or test it.

If the [latest release](https://github.com/anomalyco/blood/releases/latest) has a
`blood-<version>-macos-x86_64.tar.gz`, [install it](../README.md#get-started). No release has one
yet, so build Blood yourself.

On 28 December 2026, 0.0.25 was built and run on one Intel Mac:

| Step | Result |
|---|---|
| Machine | Core i7-1060NG7, 16 GB, macOS 15.8.5, Apple clang 17 |
| Link `blood0` | 279 objects in 12 minutes, no source changes |
| Rebuild the compiler natively | 10 minutes, 3.5 GB peak memory |
| `std-store` and `blood-dev` | Built. The packaged archive passes `release-check --strict` |
| New program | `check`, `test`, `build` and run pass. A trap names its function, file and line |
| AppKit app through C FFI | Tests pass and its window opens |
| Two more stages match byte for byte | Not checked |

## What you need

- **An Intel Mac** with macOS 15 or newer.
- **Xcode Command Line Tools** (`xcode-select --install`), for Apple clang.
- **A second machine that runs Blood**, such as an Apple silicon Mac or Linux.
- **A checkout of the same commit** on both machines.

## Build it from source

The first compiler comes from the second machine.

1. There, write the compiler's LLVM IR from a minimal workspace. This needs over 4 GB of memory:

   ```sh
   sh tools/stage-bootstrap-ws.sh /tmp/blood-ws
   (cd /tmp/blood-ws && BLOOD_STD_STORE=0 BLOOD_CPU=x86-64 blood build blood.drive.main \
       --emit-ir --target x86_64-apple-darwin -o /tmp/ir-mac)
   ```

2. Copy `ir-mac` into the checkout on the Intel Mac and link the first compiler, `ir-mac/blood0`.
   Lower `JOBS` if memory runs short:

   ```sh
   CC=/usr/bin/clang JOBS=5 sh ir-mac/bootstrap.sh
   ```

3. In that checkout, build the real compiler and its standard library:

   ```sh
   export root="$PWD"
   mkdir -p target/intel
   sh tools/stage-bootstrap-ws.sh "$root/target/ws"
   (cd target/ws && export BLOOD_STD_STORE=0 &&
       "$root/ir-mac/blood0" build blood.drive.main -o "$root/target/intel/blood" &&
       "$root/target/intel/blood" build --std-store "$root/target/intel/std-store")
   export PATH="$root/target/intel:$PATH"
   ```

`blood` now works in this shell from any directory.

## Check it

To check that the compiler reproduces itself, build `bdev` and run three more stages. The last two
must match:

```sh
blood build bdev.main -o ./target/intel/bdev
./target/intel/bdev bootstrap --seed ./target/intel/blood --out-dir ./target/bootstrap
```
