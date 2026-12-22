# ulib

ulib stands for "user library". This is a runtime library for [Cronus Desktop](https://github.com/DSystemDev/desktop) userland written in D language. Most of it is a code ported directly from [RTLD](https://github.com/gecko0307/rtld), so it provides a rich functionality for writing applications: memory allocators and a memory profiler, atomic operations, xxHash, dynamic arrays, hash maps, formatted output, type conversion, Unicode, lexical analysis, ownership system, file API, thread API, synchronization primitives, date-time API, high-precision timer, logger, RNG, fast JSON parser, DEFLATE/zlib, vector and matrix math, and even a software 3D rendering API.

RTLD module structure is kept, just replace `rtld` package with `ulib` in imports. For example, `import ulib.core.memory;` or `import ulib.container.array;`. Because Phobos/druntime are not available under Cronus, some code discipline is required to manage memory properly. Also keep in mind that ulib/RTLD API is not a drop-in Phobos replacement, so porting existing programs may be a challenge.

ulib also provides a micro-subset of libc, a bare minimum necessary for RTLD implementation. libc functions use C calling convention and can be used from non-D programs by static linking with `libulib.a`. See `ulib.libc` package.
