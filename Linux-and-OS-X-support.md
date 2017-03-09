This page has been substantially rewritten/revamped as of the start of 2017 to reflect the current status. You can check the history for the original version.

# Linux

On linux the UI is now [Qt-based](QRenderDoc-Notes), which will soon be the only UI with the C# UI being deprecated.

Aside obviously from D3D, all APIs and features are supported on linux natively. Hooking works with LD_PRELOAD when not using e.g. Vulkan's layer system.

# OS X

The Qt UI for linux also runs fine on OS X, but currently capture and replay is not supported. There are a few main roadblocks:

* For GL, something needs to implement the platform hooking to intercept both window-system and GL function calls. This is the equivalent of LD_PRELOAD hooking & glX wrapping on linux, or IAT hooking & wgl wrapping on windows.
* Also for GL, even though the replay has very few extension requirements beyond GL 3.2 (all software, with no hw dependency), these extensions are not supported on OS X so someone would need to remove the requirement for them.
* Realistically, most people on OS X are probably now using Metal as GL on apple has been abandoned and is buggy/unsupported. So for useful OS X support then metal hooking and capture/replay support would be needed.