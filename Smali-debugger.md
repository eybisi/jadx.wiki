### Smali debugger support in jadx-gui

For debugging, you must have:
1. 	`adb`
2. 	a debuggable app, or a rooted device/emulator that can make apps debuggable.

Debugger will search ANDROID_HOME and PATH to look for `adb`.

**Features:**

- single step
- set breakpoint
- modify register value
- modify fields of object

**Shortcuts:**

- `F2` set/remove breakpoint
- `F7` step into
- `F8` step over
- `Shift + F8` step out
- `F9` run

**Usage:**

1. Setting up an app to debug:

![debugger_present_wait](https://user-images.githubusercontent.com/66319139/111582887-759f2280-87f6-11eb-80e2-9003d5c0db06.gif)

2. Adb usage:

![debugger_present_adb](https://user-images.githubusercontent.com/66319139/111583040-bf880880-87f6-11eb-8b8c-326df6b8cbf3.gif)

3. Debugging:

![debugger_present_debug2](https://user-images.githubusercontent.com/66319139/111583140-e8a89900-87f6-11eb-828e-07aec85786bc.gif)


	

