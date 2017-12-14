> #### Android support is still not final, and is only supported on the `v1.x` branch. Update to code after 78890e9c on 2017-12-14 for the best experience.

RenderDoc contains support for Android for both Vulkan and OpenGL ES. It requires a couple of extra steps more than capturing on a desktop.

Feedback is welcome and if you run into any problems please [open an issue](https://github.com/baldurk/renderdoc/issues/new).

# Quick Start

Android is supported by using Remote Contexts to debug applications on your device from a host computer. To begin, look at the bottom left of the normal RenderDoc UI to see the remote context selection dropdown:

![Remote Context Selection](https://user-images.githubusercontent.com/661798/33998224-d5e20350-e0de-11e7-96f8-e7558f8db8fb.png)

By default when you start up, this is set to "Local" which means all capture and replay happens on the host computer. To switch to a connected android device, click the drop-down and select your device from the options:

![Available Android Hosts](https://user-images.githubusercontent.com/661798/33998328-16f2de64-e0df-11e7-8896-9604db206454.png)

> _NOTE_: If you don't see your android device listed, try restarting the program as available devices are scanned on startup.

Each device listed will likely have a :x: next to it, indicating that RenderDoc's capture & replay app is not yet running on the device. Select a device, and RenderDoc will check that RenderDoc's app is installed and run it.

![Running Remote Server](https://user-images.githubusercontent.com/661798/33998418-534280a4-e0df-11e7-94b5-6a2a6f7991da.png)

Once RenderDoc's app is running, you are ready to capture and replay on android, and the drop-down will indicate the new active connection.

![Connected to Android device](https://user-images.githubusercontent.com/661798/33998498-911ab0e0-e0df-11e7-9c84-caeef82e4e66.png)

You can now use the RenderDoc UI as normal, and the entire workflow is exactly the same as you are used to on desktop, except that the capture and replay will happen on the selected android device. For example, when you click browse for an executable to run, it will list the installed packages.

![Selecting Android package to run](https://user-images.githubusercontent.com/661798/33998780-7e751c04-e0e0-11e7-8a94-1c90cd77ccb8.png)

If you see a message about the package not being set up for RenderDoc capture, [see below in Package Requirements](#package-requirements)

Then once connected, you can trigger captures and open them as normal.

![Capturing a frame](https://user-images.githubusercontent.com/661798/33998814-9db7abae-e0e0-11e7-9f3b-c3c3bed283fe.png)

# Package requirements

RenderDoc cannot capture from any package installed on the device, the package must be configured first. When you select a package, RenderDoc will show a message indicating that it is scanning for the configuration:

![Scanning for RenderDoc configuration](https://user-images.githubusercontent.com/661798/33998955-06f94b18-e0e1-11e7-96c9-da1dc2154815.png)

If everything is OK, the message will disappear and you're good to go.

If the package is not configured, you'll see this warning:

![Configuration problem detected](https://user-images.githubusercontent.com/661798/33999027-3578718a-e0e1-11e7-9b42-bb8bd1099f9a.png)

Clicking on the message will give more details. How to fix this depends on whether you're using Vulkan or OpenGL ES.

## Vulkan

For Vulkan, in most cases RenderDoc can patch the package to enable capture without any further effort. If you click on the warning message above, you will be prompted if you want to patch the package.

> _NOTE_: Patching the package involves pulling it from the device, adding the RenderDoc layer library, and re-signing it. The signing happens with a debug key, and so might cause problems with applications that check their integrity or download data based on the key.

If all goes well, the patched package will now be ready to capture. You can try launching and following along the quick start above.

If there's a problem with the patching process, or your package will not work if it's re-signed, you must insert the RenderDoc vulkan layer during your package build process. In the RenderDoc distribution (e.g. `C:\Program Files\RenderDoc` or `/usr/share/renderdoc`) you'll find an `android` subdirectory that contains Android support files. Within you'll find `lib/<abi>/libVkLayer_GLES_RenderDoc.so` which you must add into your package at build time.

## OpenGL ES

OpenGL ES unfortunately requires a link-time change to your package, and so it is impossible for the patching process to work. Note that since it can't be determined whether your package uses OpenGL ES or Vulkan the UI will still prompt to patch, but it will not work.

Instead you have to change your linking process to *remove* any references to linking to `libEGL.so` or `libGL.so` (i.e. remove `-lEGL` or `-lGL`) and instead link to `libVkLayer_GLES_RenderDoc.so`, which can be found in the RenderDoc distribution (e.g. `C:\Program Files\RenderDoc` or `/usr/share/renderdoc`) under an `android` subdirectory.

RenderDoc will provide all the same symbols as `libEGL` but now will support capturing when you run the package.

Since this happens at link time, to disable RenderDoc you must re-link without referencing its library.

# Avoiding timeouts on certain packages

If your package can take a long time to startup, you can go to `Tools > Settings > Android` and increase the `Max Connection Timeout`.

# Troubleshooting

RenderDoc assumes your device is configured for debugging. Check that it appears in `adb devices`. [See here](https://developer.android.com/studio/run/device.html) for instructions on how to configure that.

RenderDoc does its best to locate or provide necessary android tools. On windows, these tools are shipped with the distributions and all that's required is `java` - either in your `PATH` or via the `JAVA_HOME` environment variable. If these tools aren't present then RenderDoc searches through `PATH` and other variables like `ANDROID_HOME` or `ANDROID_SDK_ROOT` to find the SDK. If you don't have those variables set, you can browse to the SDK and JDK folders via `Tools > Settings > Android`.

If something goes wrong with these steps, please file an issue! The process should be as smooth as possible given Android's platform limitations, so if you encounter problems it's a bug.

Often when an operation fails, more information is available via `Help > View Diagnostic Log`.