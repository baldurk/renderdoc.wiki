> #### Android support is only supported on the `v1.x` branch. Update to code after 768e812e on 2018-02-03 for the best experience. Earlier versions may not support this workflow below.

RenderDoc contains support for Android for both Vulkan and OpenGL ES. It requires a couple of extra steps more than capturing on a desktop.

Feedback is welcome and if you run into any problems please [open an issue](https://github.com/baldurk/renderdoc/issues/new).

# Quick Start

Android is supported by using Remote Contexts to debug applications on your device from a host computer. To begin, look at the bottom left of the normal RenderDoc UI to see the remote context selection dropdown:

![Remote Context Selection](https://user-images.githubusercontent.com/661798/33998224-d5e20350-e0de-11e7-96f8-e7558f8db8fb.png)

By default when you start up, this is set to "Local" which means all capture and replay happens on the host computer. To switch to a connected android device, click the drop-down and select your device from the options:

![Available Android Hosts](https://user-images.githubusercontent.com/661798/33998328-16f2de64-e0df-11e7-8896-9604db206454.png)

> _NOTE_: If you don't see your android device listed, try waiting a few seconds as available devices are scanned every so often.

Each device listed will likely have a :x: next to it, indicating that RenderDoc's capture & replay app is not yet running on the device. Select a device, and RenderDoc will check that RenderDoc's app is installed and run it.

![Running Remote Server](https://user-images.githubusercontent.com/661798/33998418-534280a4-e0df-11e7-94b5-6a2a6f7991da.png)

Once RenderDoc's app is running, you are ready to capture and replay on android, and the drop-down will indicate the new active connection.

![Connected to Android device](https://user-images.githubusercontent.com/661798/33998498-911ab0e0-e0df-11e7-9c84-caeef82e4e66.png)

You can now use the RenderDoc UI as normal, and the entire workflow is exactly the same as you are used to on desktop, except that the capture and replay will happen on the selected android device. For example, when you click browse for an executable to run, it will list the installed packages. Your package must be installed and **must be debuggable**.

![Selecting Android package to run](https://user-images.githubusercontent.com/661798/33998780-7e751c04-e0e0-11e7-8a94-1c90cd77ccb8.png)

If your package is not debuggable, you will not generally be able to capture it with RenderDoc. Instead build a development copy of your package that has the debuggable flag. In UE4 this is done by unchecking "For Distribution" and in Unity this is done by building a "Development Mode" build.

Then once connected, you can trigger captures and open them as normal.

![Capturing a frame](https://user-images.githubusercontent.com/661798/33998814-9db7abae-e0e0-11e7-9f3b-c3c3bed283fe.png)

# Avoiding timeouts on certain packages

If your package can take a long time to startup, you can go to `Tools > Settings > Android` and increase the `Max Connection Timeout`.

# Troubleshooting

RenderDoc assumes your device is already configured for debugging. Check that it appears in `adb devices`. [See here](https://developer.android.com/studio/run/device.html) for instructions on how to configure that.

If you have Android Studio open, it will interfere with RenderDoc's debugging by attaching to the package itself. Either close it or disable adb integration in "Tools -> Android -> Enable ADB integration".

RenderDoc does its best to locate or provide necessary android tools. On windows, these tools are shipped with the distributions and all that's required is `java` - either in your `PATH` or via the `JAVA_HOME` environment variable. If these tools aren't present then RenderDoc searches through `PATH` and other variables like `ANDROID_HOME` or `ANDROID_SDK_ROOT` to find the SDK. If you don't have those variables set, you can browse to the SDK and JDK folders via `Tools > Settings > Android`.

If something goes wrong with these steps, please file an issue! The process should be as smooth as possible given Android's platform limitations, so if you encounter problems it's a bug.

Often when an operation fails, more information is available via `Help > View Diagnostic Log`.