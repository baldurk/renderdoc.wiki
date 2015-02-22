# Platform Support

* Windows support is as complete as it gets, not quite on par with D3D11 yet but approaching it as things improve.
* Linux support is limited. Capturing is supported only via the renderdoccmd command line tool, and since there is not a native UI you can copy the log to windows and load it there. Network replay is supported but undocumented at the moment.
* OS X support does not exist yet, but in theory is not far beyond Linux support.

# Current Status

* At the moment RenderDoc should support almost all of OpenGL 3.2 - 4.5 core. Persistent mapped buffers a la AZDO aren't fully supported yet. Non-coherent persistent mapped buffers might partially work but that remains to be tested.
* Only core profiles of 3.2 and above are supported, so old compatibility features like fixed function, assembly shaders etc etc are not supported. Where possible, if supporting a compatibility feature is simple (like emulating luminance/intensity/alpha textures with modern formats + texture swizzling) it will be done, but only where it has a small code footprint.
  * There are no plans at all to support compatibility/old features. Core 3.2 is a hard cutoff in how far back support will ever go.
* EXT extensions are supported case-by-case depending on ease of implementation and how commonly used they are. Things like EXT_direct_state_access, EXT_texture_compression and other common ones are supported.
  * RenderDoc modifies the extension glGet* results, so unsupported extensions are not returned to the program. You can see a full list of supported, planned, and will-not-support extensions (assuming driver support also, of course) in the code.
* Vendor extensions probably will not be supported unless there's heavy demand, and will be supported case-by-case if so.
* On replay we currently assume a certain amount of hardware and software support - e.g. certain extensions like EXT_direct_state_access are assumed to be present, and we assume we can successfully create a 4.3 core context. If this fails no log will open - even a 3.2 log that didn't use those extensions.
  Likewise we assume that any extensions or functionality used on capture is also present on replay - which may limit log portability.
  * This may or may not change in future - hardware support for this is widespread, and it's only really software support to worry about. In which case it might not be worth supporting less support on replay - especially since we use 4.3 core features for analysis tools.

I'm currently testing as many programs as I can get my hands on to get application compatibility improved. If you have a Core 3.2 application (or even compatibility that mostly only uses core) please test it out and let me know how it goes!

Then I'm going to improve the replay application with as many features and kinds of support are missing.

# To do

* As above, persistent mapped buffers is the only remaining feature not supported up to core 4.5.
* Multiple frame capture
* Support multiple windows/multiple contexts used simultaneously
* No shader debugging :).
* Pixel history is unimplemented
* Listing resource usage (ie. this texture is used here as a framebuffer attachment, here as a texture and here as an image) isn't gathered yet.
* Plenty of optimisation, there are a lot of slow functions that could be vastly sped up. Likewise the logs are wasteful as there isn't yet proper resource dependency tracking to strip out unused resources.
* Triple check handling of cubemaps - are they stored inverted in textures compared to usual? (on top of the usual bottom left origin of GL textures)
* Probably many other things, but these are the big ones.
* Lots of testing and bugfixing, no doubt!

# Current hacks/bugs/workarounds

I've had to work around a few weird or inconsistent behaviours, or bugs (confirmed or otherwise) on different vendors. I'm listing them here although they're all centrally located in the code, just for visibility.

* GL_VERTEX_BINDING_BUFFER isn't recognised on AMD, but fortunately there's another bug that means GL_VERTEX_ATTRIB_ARRAY_BUFFER_BINDING behaves incorrectly and does what we want.
  * [Known/reported bug](http://devgurus.amd.com/message/1306745#1306745).
  * Detected by doing this query and checking for error. To work around use GL_VERTEX_ATTRIB_ARRAY_BUFFER_BINDING instead.
* I've seen a case where querying for the compressed size of GL_TEXTURE_CUBE_MAP_POSITIVE_X will return the size of the whole cubemap, not just that face. I haven't seen this recently so I'm not sure if it was a bug in my code, but I was fairly sure it happened. It's harmless to have the check in, so I've left it.
  * Not reported until I can reproduce consistently.
  * Detected by querying for the size of a known dimension cubemap, and looking at the returned size. If it's returned the cubemap size, divide by 6 whenever doing future queries.
* GL_POLYGON_MODE is incorrectly reported as removed from core profile on AMD.
  * [Known/reported bug](http://devgurus.amd.com/message/1306745#1306745).
  * Detected by doing this query and checking for error. To work around just assume GL_FILL always instead (pretty safe assumption, but could be wrong in rare circumstances).
* Doing a glCopyImageSubData on compressed mips less than the block size throws GL_INVALID_VALUE on AMD. I'm not sure based on the spec exactly how you should copy these, but the only sane way seems to be to specify their size in texels even when it's not a whole block size.
  * [Known/reported bug](http://devgurus.amd.com/message/1307132#1307132).
  * Detected by doing a copy on a 1x1 compressed texture and checking for error. If detected we do a slow readback to the CPU and reupload to GPU for those mips. Maybe there's another way to copy on the GPU.
* On some implementations, FBOs or VAOs are shared between contexts. This might not be a bug but just a weird quirk of EXT_framebuffer_object specifying them as shared.
  * Not reported, might be valid.
  * We detect this by creating shared contexts and seeing if glIs<Object> returns true on the shared context for FBOs/VAOs created on the main context. To work around we just treat them as shared objects, like we do for textures etc.
* On nvidia, copying a D32_S8 texture with glCopyImageSubData can cause extreme problems.
  * Reported (via email).
  * We can't detect this given the nature of the problems, so for now we don't copy these textures until I can find a workaround.
* On nvidia at least (not tested the others much) mixing and matching old style glVertexAttrib*Pointer functions and new vertex attrib + vertex buffer binding functions seems buggy.
  * Not reported (need solid repro and at the moment it's just 'in renderdoc').
  * Can't easily be detected, so we just use the spec definition of those functions in terms of the new vertex attrib + vertex buffer semantics, and apply that definition ourselves manually.
* AMD doesn't report entry point glVertexArrayVertexAttribDivisorEXT for EXT_direct_state_access + ARB_vertex_attrib_binding.
  * Not reported (trivial, easy to work around)
  * If the function isn't present just do it manually by push/popping VAO binding.
* AMD throws an error when calling glGetProgramPipelineiv with pname=GL_COMPUTE_SHADER.
  * [Known/reported bug](http://devgurus.amd.com/message/1307133#1307133).
  * We just detect if this query fails on startup, and skip doing it. It's only used to find the program to fetch uniform subroutine values and no-one uses them anyway. If we needed to, we could fetch the program for that stage ourselves from our cached data.

# Assumptions and limitations

* We don't actually check for core vs compatibility profile but just go on assuming only core functionality will be used. This is fine and is a bit more app-compatible, but could run into problems down the line which would require being stricter.
* We assume that all objects that can be shared are shared - this means every context is assumed to share with every other via some set of connections. There's support in there to potentially handle isolated groups of shared objects, but it's not supported right now.
* As above, only Core 3.2+ is supported - there are a couple of simple concessions to compatibility mode like using VAO 0 and LUMINANCE textures, but by and large the compatibility profile will not be supported.
* As above, we assume that the replay application can create a Core 4.3 profile and have available EXT_direct_state_access. This is on top of any extensions used in the captured frame itself.

# Tested support

## Sample packs/tutorials/demos

* g_truc sample pack. Mostly working, except several 440- demos that use persistent mapped buffers. Windows and linux tested.
* Superbible 6 samples. All working, windows and linux tested.
* bgfx samples. All working aside from [bkaradzic/bgfx#209](https://github.com/bkaradzic/bgfx/issues/209). Windows tested.

## Games

### Uses currently unsupported functionality

* **RAGE** - uses compatibility functions, fails to start - possibly due to functions it needs not being returned by renderdoc.
* **Wolfenstein: The new Order** - uses a couple of compatibility functions. A few allowances were made for luminance/alpha/intensity functions, but loading up in game shows completely black (before capturing), so something else is broken.

### Still to test

* **The Evil Within** - Another id tech 5 game. Pending testing, as I don't own the game.

### Captures & replays, some problems

* **Tropico 5** - Captures & replays mostly successfully, a few minor bugs with UI text.
* **Metro Redux** - captures & replays successfully. Although several errors and problems are encountered, it replays fine. Captured from linux as it's unknown if the opengl back end is usable on windows.
* **Planetary Annihilation** - captures & replays successfully, but uses persistent coherent maps so is likely buggy.

### Captures & replays, no known problems

* **Starbound** - Tested on windows.
* **UE4** - captures & replays successfully provided UBO and VB direct writes (persistent mapped buffers) are disabled. Elemental demo tested, windows and linux tested. (Linux captures replay on linux & windows).
* **Clockwork Empires** - captures & replays successfully as of [a974380](https://github.com/baldurk/renderdoc/commit/a974380dfba8da700cc465b78637de32f0f23aaa), windows tested.