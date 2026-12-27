# Blood on Intel Macs

Blood for Intel Macs (`x86_64-apple-darwin`) is experimental. CI doesn't build or test it.

If the [latest release](https://github.com/anomalyco/blood/releases/latest) has a
`blood-<version>-macos-x86_64.tar.gz`, [install it](../README.md#get-started). No release has one
yet, so build Blood yourself.

**TODO(bootstrap):** fill in this table from the real run.

| Step | Result |
|---|---|
| Mac, macOS and Apple clang versions | TODO(bootstrap) |
| Link `blood0` | TODO(bootstrap) |
| Native `blood`, `std-store` and `bdev` | TODO(bootstrap) |
| Stage 2 and stage 3 match | TODO(bootstrap) |

## What you need

- **An Intel Mac** with macOS 15 or newer.
- **Xcode Command Line Tools** (`xcode-select --install`), for Apple clang.
- **A second machine that runs Blood**, such as an Apple silicon Mac or Linux.
- **A checkout of the same commit** on both machines.

## Build it from source

The first compiler comes from the second machine.

1. There, write the compiler's LLVM IR from the checkout:

   ```sh
   blood load --stage-only .
   blood build blood.drive.main --emit-ir --target x86_64-apple-darwin -o ir-mac
   ```

2. Copy `ir-mac` into the checkout on the Intel Mac, and link the first compiler. The script
   compiles the IR and writes `ir-mac/blood0`.

   **TODO(bootstrap):** confirm this link command from the real run.

   ```sh
   CC=/usr/bin/clang sh ir-mac/bootstrap.sh
   ```

3. In that checkout, build the real compiler, its standard library and `bdev`:

   ```sh
   ./ir-mac/blood0 load --stage-only .
   ./ir-mac/blood0 build blood.drive.main -o ./blood
   ./blood build --std-store ./std-store
   export BLOOD_STD_STORE="$PWD/std-store"
   ./blood build bdev.main -o ./bdev
   export PATH="$PWD:$PATH"
   ```

`blood` now works in this shell from any directory.

## Check it

To check that the compiler reproduces itself, run three more stages. The last two must match:

```sh
./bdev bootstrap --seed ./blood --out-dir ./target/bootstrap
```
