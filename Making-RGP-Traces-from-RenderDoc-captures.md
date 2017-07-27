# Radeon GPU Profiler

RGP (Radeon GPU Profiler) is an advanced tool for visualising the tracing abilities built into GCN hardware, available for Vulkan and D3D12. You can download it and find out more information from the homepage: http://gpuopen.com/gaming-product/radeon-gpu-profiler-rgp/

# Opening from RenderDoc

Typically RGP traces are generated from the application directly and for the most accurate results there is no substitute. However it could be that you have a RenderDoc capture that you wish to view in RGP, or you have a RenderDoc workflow that you'd like to extend. Here's how you can easily open a trace of your frame from RenderDoc:

## Step 1: Configure RenderDoc for capturing

More documentation is available on the RGP site and in the docs/ folder in the RGP download, but first you must configure the UI program (either renderdocui or qrenderdoc) for **profiling** in the Radeon Developer Panel:

![image](https://user-images.githubusercontent.com/661798/28675956-4d183f00-72e1-11e7-8069-5ffc9b3ec18f.png)

## Step 2: Start RenderDoc and Open the capture

RenderDoc must be started after the profiling is enabled above (like any application with RGP). Once open, load the capture you wish to trace using RGP in RenderDoc. Note that RGP only supports Vulkan and D3D12, so these are the only RenderDoc captures that will work.

## Step 3: Open the Replay Loop

In the Tools menu in RenderDoc, select 'Start Replay Loop'.

This will pop up a new window that does nothing but replay the frame in a constant loop and display the final backbuffer. While this window is open, the rest of the RenderDoc UI will be inaccessible. To return to RenderDoc, simply close the window.

If you have successfully configured RGP, you should see the overlay text (which may overlap with overlay text in your program) saying that profiling is enabled:

![image](https://user-images.githubusercontent.com/661798/28676133-c1567cec-72e1-11e7-88fe-9536d7aaa0af.png)

## Step 4: Trigger the RGP capture

Back in the Radeon Developer Panel, the connection should now be active and showing the API in use. Clicking capture will generate a capture from the RenderDoc replay.

![image](https://user-images.githubusercontent.com/661798/28676762-6b343db6-72e3-11e7-934c-582004f2b628.png)

## Step 5: Open the trace and use RGP!

The capture is now available to load in RGP. All of your user markers will be present.

![image](https://user-images.githubusercontent.com/661798/28676415-835d8aa6-72e2-11e7-8171-1b0c981f176d.png)

Currently RenderDoc's book-keeping will be included in the capture as it's not separated from the frame replay itself. RenderDoc generates marker regions around its internal book-keeping to show the difference:

![image](https://user-images.githubusercontent.com/661798/28676585-ede02b72-72e2-11e7-860c-4fc44afcf8a8.png)