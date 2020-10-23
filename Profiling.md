RenderDoc is not a profiler, it is a debugger. Currently there are no plans to make RenderDoc support profiling workflows as this would be a very large amount of work and there's currently no resources to do so. Without commitment to fully and properly support profiling, adding features in piece-meal is not desired so at the moment profiling features are actively rejected. If at some point in the future that situation changes, profiling would be a welcome addition.

The remaining following text was written in April 2014, as a plan for future features were more resources available to work on them:

-------------------------------------

The main portal into profiling information that I'm imagining will be a separate window with profiling information displayed as a bar graph, with the ability to run different analyses for different hardware timers. We'll need some way of querying for which timers are available, some will be available by standard on any hardware, but most of the interesting ones I believe will be IHV specific.

On top of this we can pre-package different experiments to make changes to the pipeline either for a draw, series of draws or across the frame. Anything from the classic "1x1 viewport", "1x1 textures", "nop pixel shader" to more complicated tests.

The organisation would be similar to the timeline bar as it stands - the frame would be laid out horizontally with free ability to zoom in and out. Individual drawcalls would be shown as bars on the graph, with markers initially coalescing to a single bar, but with the ability to expand to show its children. This tree though would grow upwards from the bottom rather than down from the top.

The bars would show the different values that have been selected - for example shader use, vertex count, etc. Vertically it would be scaled depending on the value that it shows, horizontally the bars would be scaled by their duration.

Some of this concept might seem familiar :). I think this design is a good one and I wouldn't be surprised if it's been done before somewhere, I don't claim this is original or unique - just that I think it's a good design.