The QRenderDoc UI is currently being completed and will replace the C# UI as the only UI implementation for RenderDoc. This will only happen once it is of equal (or better) quality, so that users on windows don't see a regression.

There is a [issue](https://github.com/baldurk/renderdoc/issues/494) currently tracking small things to do, some of which will be required before the switch can happen, but not necessarily all.

The timeline bar _won't_ be replicated initially, as it needs a careful rethink and rewrite.

Similarly, Python scripting is currently still on-going to allow time for proper construction of a python API for scripts, and Qt integration.

Apart from those provisos the UI is feature complete, and the [issue](https://github.com/baldurk/renderdoc/issues/494) lists remaining polish tasks.