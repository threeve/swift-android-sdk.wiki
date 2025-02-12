This guide explores how to debug Swift code running on Android from a remote host.
A typical app developer will be running their code in an Android virtual or attached device and want to debug it from the host system, such as their macOS or Linux dev machine.
There are a number of rough edges and manual processes involved but a tolerable level of functionality is available.

## Assumptions

- You already know how to compile your app or library with a Swift Android SDK
- You have experience with running `adb` commands
- This guide shows debugging a standalone executable, but the same principles apply to debugging a library used in an Android app
- This has only been tested with AVDs, there may need to be some tweaks to arguments or commands to make it work with a real device

## Android Studio

Currently, using LLDB from within Android Studio seems to always use the LLDB binary from the Android NDK.
Swift requires a verson of LLDB that is compiled to support Swift, and so the NDK version will not work.
It might be possible to configure Android Studio to launch a different version of LLDB, but I have not yet figured out how.
The NDK version will attach, but it understands nothing about Swift so expect very little functionality and a frustrating experience.

## Command Line Remote Debugging

Instead of using Android Studio, let's first use `lldb` from the command line.
Remote debugging with LLDB uses a client-server model.
For Android the emulator or device where the executable being debugged runs is the server, and the developer machine doing the debugging is the client.
For this example, our executable `hello` is pushed to the device at `/data/local/tmp`:

```sh
swift build --swift-sdk ...
adb push .build/debug/hello /data/local/tmp
# ... also push necessary shared libraries from the SDK/NDK
```

We also need to push the `lldb-server` binary, which is found in the NDK.
Make sure to use the correct version for the architecture of your emulator or device.

```sh
adb push ${ANDROID_NDK_ROOT}/toolchains/llvm/prebuilt/darwin-x86_64/lib/clang/18/lib/linux/aarch64/lldb-server /data/local/tmp
```

Then start the `lldb-server` on the Android device to being accepting connections.
If debugging an app, you may need to include `run-as <packagename>` in the commands.

```sh
adb shell
cd /data/local/tmp
./lldb-server platform --server --listen unix-abstract:///data/local/tmp/debug.socket
```

Leave the server running, and open a new terminal for the client.
You want to make sure you execute the `lldb` client binary from the Swift Toolchain you used to build.
On Linux this may be the one in your path, on macOS you can either ensure you've set the `TOOLCHAINS` environment variable, or just use the full path.

```sh
/Library/Developer/Toolchains/swift-DEVELOPMENT-SNAPSHOT-2025-02-06-a.xctoolchain/usr/bin/lldb
```

We will instruct `lldb` to remotely connect to the server running on the Android device.
LLDB has built-in support for remotely debugging Android, we only need to tell it how to connect.

```sh
platform select remote-android
platform connect unix-abstract-connect:///data/local/tmp/debug.socket
```

Now that the `lldb` client is connected, we can tell it what executable we want to debug, set breakpoints, and launch it!
Just in case the shared libraries in your SDK do not have the correct RPATH set, you also should tell `lldb` to set the `LD_LIBRARY_PATH` in the environment before launching the process.

```sh
env LD_LIBRARY_PATH=/data/local/tmp
file /data/local/tmp/hello
b main
run
```

Inspecting variables in the local frame works, as does viewing the backtrace:

```sh
frame variables
bt
```

Unfortunately, expression execution (the Swift repl) does not work.
It's not immediately clear if this is just a configuration issue, or if the `lldb-server` binary needs to be built with Swift support as well as the client.
This is an area to explore in more detail as having expression evaluation is critical to a good overall experience.

```sh
(lldb) p "hello"
error: Error while searching for Xcode SDK: Unrecognized SDK type: Android.sdk

error: could not create a Swift AST context
```

The full sequence including typical output is shown here:

```sh
/Library/Developer/Toolchains/swift-DEVELOPMENT-SNAPSHOT-2025-02-06-a.xctoolchain/usr/bin/lldb
(lldb) platform select remote-android
  Platform: remote-android
 Connected: no
(lldb) platform connect unix-abstract-connect:///data/local/tmp/debug.socket
  Platform: remote-android
    Triple: aarch64-unknown-linux-android
OS Version: 35 (6.6.30-android15-8-gdd9c02ccfe27-ab11987101-4k)
  Hostname: localhost
 Connected: yes
WorkingDir: /data/local/tmp
    Kernel: #1 SMP PREEMPT Tue Jun 18 20:50:32 UTC 2024
    (lldb) env LD_LIBRARY_PATH=/data/local/tmp
(lldb) file /data/local/tmp/hello
warning: (aarch64) /Users/jason/.lldb/module_cache/remote-android/.cache/BB1360F0-EAE5-74E0-4D1E-293E6681CEA3/libdl.so No LZMA support found for reading .gnu_debugdata section
warning: (aarch64) /Users/jason/.lldb/module_cache/remote-android/.cache/7515DF3D-E0B0-624D-CB5D-6D1450A557E7/liblog.so No LZMA support found for reading .gnu_debugdata section
warning: (aarch64) /Users/jason/.lldb/module_cache/remote-android/.cache/C28F1EDC-AA86-BB1B-AC48-5783F100E50C/ld-android.so No LZMA support found for reading .gnu_debugdata section
warning: (aarch64) /Users/jason/.lldb/module_cache/remote-android/.cache/53E0091D-25A7-8880-2D2D-3A5324F79B52-7DF4913F/libc++.so No LZMA support found for reading .gnu_debugdata section
Current executable set to '/data/local/tmp/hello' (aarch64).
(lldb) b main
Breakpoint 1: 2 locations.
(lldb) run
Process 5707 launched: '/Users/jason/.lldb/module_cache/remote-android/.cache/F1705FE9-427A-712C-4E8E-6D4EFB98D634-FA12509F/hello' (aarch64)
warning: (aarch64) /Users/jason/.lldb/module_cache/remote-android/.cache/5D1DE9DD-144B-DF49-DFC5-1ABA35E715D3/libm.so No LZMA support found for reading .gnu_debugdata section
warning: (aarch64) /Users/jason/.lldb/module_cache/remote-android/.cache/50AB50AA-C6A3-1393-1504-862268CEC278/libnetd_client.so No LZMA support found for reading .gnu_debugdata section
Process 5707 stopped
* thread #1, name = 'hello', stop reason = breakpoint 1.2
    frame #0: 0x000000555555e574 hello`hello_main at foo.swift:0
-> 1   	// The Swift Programming Language
   2   	// https://docs.swift.org/swift-book
   3
   4   	func double(_ x: Int) {
   5   	  x * 2
   6   	}
   7
Note: this address is compiler-generated code in function hello_main that has no source code associated with it.
Target 0: (hello) stopped.
(lldb) frame variable
(@thin hello.Foo.Type) self = hello.Foo
(Int) x = 10
(lldb) bt
* thread #1, name = 'hello', stop reason = breakpoint 1.1
  * frame #0: 0x000000555555e394 hello`static Foo.main() at foo.swift:14:11
    frame #2: 0x000000555555e580 hello`hello_main at foo.swift:0
    frame #3: 0x0000007ff34ba2d0 libc.so`__libc_init + 120
```

## Using VSCode and LLDB

Armed with the knowledge of how to use `lldb` from the command line, let's explore using it from Visual Studio Code.
We'll use the Code-LLDB extension that is most common, but similar steps should work with `lldb-dap`.

First up is to ensure that Code-LLDB is set up to use the right LLDB library.
The vscode-swift extension may detect your toolchain and set this automatically, but if not verify that it is correct.

In your `settings.json`:

```json
{
    "lldb.library": "/Library/Developer/Toolchains/swift-DEVELOPMENT-SNAPSHOT-2025-02-06-a.xctoolchain/System/Library/PrivateFrameworks/LLDB.framework/Versions/A/LLDB",
}
```

Next, create a launch configuration and include the necessary steps to connect to the remote `lldb-server`:

In `.vscode/launch.json`:

```json
{
    "configurations": [
        {
            "name": "Remote Debug",
            "type": "lldb",
            "request": "launch",
            "cwd": "/data/local/tmp",
            "program": "/data/local/tmp/hello",
            "env": {
                "LD_LIBRARY_PATH": "/data/local/tmp"
            },
            "initCommands": [
                "platform select remote-android",
                "platform connect unix-abstract-connect:///data/local/tmp/debug.socket",
            ]
        },
    ]
}
```

This assumes you have already built and pushed the executable to the device, and that `lldb-server` is running and listening for connections.

Then set a breakpoint, hit `Start Debugging` from the Debug tab, and you should soon be debugging your Swift code in VSCode!

<img width="1152" alt="Screenshot 2025-02-11 at 8 35 01 PM" src="https://github.com/user-attachments/assets/b1219736-ba38-4b61-8488-7e17a9925721" />

## TODO

Show how to debug a library used by a Kotlin app.
This is possible, but requires slightly different commands.
In particular, I'm not sure how to launch the app through `lldb` yet, but launching the app through `adb` then attaching to the pid works just fine, but makes it hard to debug startup/initialization code.

## Future Enhancements

- Extend vscode-swift to support Android, or create a companion extension
- Configure the swift build config to use the Android SDK
- Automatically create an appropriate launch config
- Support pushing the built binary to the device
- Support attaching by pid
- Support launching apps vs standalone executables
- Integrate with xctest/swift testing to debug tests
- Make the Swift repl work
- Get Android Studio to use `lldb` from the Swift toolchain
  - probably also teach Android Studio about swift, so it can load source, set breakpoints, etc.