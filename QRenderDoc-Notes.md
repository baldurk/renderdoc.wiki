The QRenderDoc UI is currently being completed and will replace the C# UI as the only UI implementation for RenderDoc. This will only happen once it is of equal (or better) quality, so that users on windows don't see a regression.

There is a [issue](https://github.com/baldurk/renderdoc/issues/494) currently tracking small things to do, some of which will be required before the switch can happen.

Larger tasks still remaining (there might be some overlap with the above issue), largely a list of which panels remain to be completed:

* [x] Buffer Viewer
* [x] Statistics Viewer
* [x] Options window
* [x] Debug message list
* [x] Remote host support
* [x] Pixel History view
* [ ] Shader Editing
* [ ] Shader Debugging

The timeline bar _won't_ be replicated initially, as it needs a careful rethink and rewrite.

Similarly, Python scripting will be deferred to allow time for proper construction of a python API for scripts, and Qt integration.

Once these have been checked off then the UI will be more or less feature complete, and the issue above will list remaining polish tasks.