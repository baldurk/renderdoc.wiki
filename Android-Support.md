RenderDoc contains early support for Android for both Vulkan and OpenGL ES.  It requires a few manual steps, but is working well and will continue to get better as we add more first class support for it.

Android is supported by using Remote Contexts to debug applications on your device from a host computer, similar to using a network connection, but talking over adb.

# Vulkan

RenderDoc supports debugging Vulkan applications on Android by using the layer infrastructure.

## Getting started

Download a nightly (not release) build for your host OS from the [Builds page](https://renderdoc.org/builds). Android bits will be in <code class="docutils literal"><span class="pre">android</span></code> directory.

Or, you can build from source for each platform by following the (soon to be posted) steps on [github](https://github.com/baldurk/renderdoc/blob/master/CONTRIBUTING.md).

## Set up your APK for debugging

In order to capture APIs from a package, the APK needs to be compiled with the following manifest permissions:

```
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.INTERNET"/>
```

It also must contain the RenderDoc Vulkan layer. You must provide the layer for the ABI you are going to target, or the layer will not be loaded, i.e.:

```
 $ jar tf game.apk | grep libVkLayer_RenderDoc
 lib/armeabi-v7a/libVkLayer_RenderDoc.so
 lib/arm64-v8a/libVkLayer_RenderDoc.so
 lib/x86/libVkLayer_RenderDoc.so
 lib/x86_64/libVkLayer_RenderDoc.so
 lib/mips/libVkLayer_RenderDoc.so
 lib/mips64/libVkLayer_RenderDoc.so
```

You can add the layer to your APK in many ways. One easy way is using <code class="docutils literal"><span class="pre">aapt</span></code>, which can be downloaded using Android Studio.

```
aapt add game.apk lib/armeabi-v7a/libVkLayer_RenderDoc.so
aapt add game.apk lib/arm64-v8a/libVkLayer_RenderDoc.so
```

You may also need to re-sign your APK in order to install it.  The following steps provide an example of signing with a debug key:

```
mv game.apk game-unaligned.apk
zip -d game-unaligned.apk META-INF/*
jarsigner -verbose -keystore ~/.android/debug.keystore -storepass android -keypass android game-unaligned.apk androiddebugkey
zipalign 4 game-unaligned.apk game.apk
```

## Set up your Android device

RenderDoc uses an APK on the target in order to capture and replay Vulkan events. To install it, determine your target architecture and then install both APKs:

```
adb install -r --abi <target abi> RenderDocCmd.apk
adb install -r --abi <target abi> game.apk
```

## Steps to use RenderDoc UI for Android

1. In <code class="docutils literal"><span class="pre">Tools &gt; Options &gt; Android</span></code>, set the path to your <code class="docutils literal"><span class="pre">adb</span></code> executable.
2. Connect your Android device and look for <code class="docutils literal"><span class="pre">"Allow USB debugging?"</span></code> on its screen. Click <code class="docutils literal"><span class="pre">OK</span></code>
   * You may need to enable Developer Mode for this prompt to appear.
   * Check that your device is listed using <code class="docutils literal"><span class="pre">adb devices</span></code>
3. Restart the RenderDoc UI.
4. Your device will be automatically listed in the Remote Hosts menu in the bottom left. It will appear Offline until the following step.
5. Start the RenderDoc server by clicking on <code class="docutils literal"><span class="pre">Tools -> Start Android Remote Server</span></code>. You have to keep the device unlocked to make sure you see the popup, see below for more details
6. Check your device's screen and <code class="docutils literal"><span class="pre">Allow</span></code> RenderDocCmd to access files on your device.
   * This is required to store capture files on <code class="docutils literal"><span class="pre">/sdcard/</span></code>
7. Change your current Replay Context to your device using the bottom left menu, which should now show your device as Online.
8. In the capture executable tab, there is a button on the right of <code class="docutils literal"><span class="pre">Executable Path</span></code> that lets you select an installed Android package for capture.
9. Select your package and press the <code class="docutils literal"><span class="pre">Launch</span></code> button in the bottom right of the tab to start the package on the device.
10. If everything went successfully, a new tab will open with a button to Trigger captures.
11. If any of these operations failed, (e.g. you dont have the RenderDocCmd.apk installed), you can see adb command output in <code class="docutils literal"><span class="pre">Help &gt; View Diagnostic Log File</span></code>

## Troubleshooting

* If you see <code class="docutils literal"><span class="pre">Didn't get proper handshake</span></code> in your log, that may the RenderDoc layer wasn't loaded properly, which is critical for this workflow. Double check the following:
  * Ensure your APK was packaged with the required permissions.
    * They will be granted automatically by the RenderDoc UI.
  * Ensure you have inserted the layer into the correct location in the APK, i.e. correct ABI.
  * Ensure you installed the correct ABI of both APKs, RenderDocCmd and target.
  * Check the device's screen and ensure RenderDocCmd.apk has been granted permissions.

* If you see <code class="docutils literal"><span class="pre">No API detected</span></code> error in the UI:
  * Be sure to launch the application via the RenderDoc "Capture Executable" tab, rather than try to attach to an application that is already running.

### Avoiding timeouts on certain games
* Navigate to <code class="docutils literal"><span class="pre">Tools -> Options -> Android</span></code> and set <code class="docutils literal"><span class="pre">Max Connection Timeout</span></code> to 60. The reason for that is because on some games, e.g. HIT, the Vulkan instance takes a long time to initialize (i.e. more than 30 seconds) 
# OpenGL ES

Support for debugging OpenGL ES on Android is in early stages, but you can give them a try:

* Build librenderdoc.so for your target ABI (i.e. armeabi-v7a)
* Remove linking to libEGL.so/libGL.so from your application, and link to librenderdoc.so which will shim GL calls
* Install RenderDocCmd.apk on the device and start remote server.

We will update these steps as OpenGL ES debugging improves. 