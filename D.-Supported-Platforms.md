supported platforms:

The C macros and runtime library parts is portable to any platform
support C. the messaging layer written by assembly also can be port
to any platform which have good document of ABI. Currently these 
CPU and OS compiler is supported.

[CPUArch/OS/Compiler]

IA-32/FreeBSD/clang ----------------------- On Working

IA-32/Linux/gcc&clang --------------------- OK

IA-32/MacOS/gcc&clang --------------------- No Test

IA-32/Windows7(MinGW-32bit)/mingw-gcc ----- OK

X86-64/FreeBSD/clang ---------------------- OK

X86-64/Linux/gcc&clang -------------------- OK

X86-64/MacOS/gcc&clang -------------------- OK

X86-64/Windows7(MinGW-32bit)/mingw-gcc ---- OK

ARM32/FreeBSD/clang ----------------------- On Working (RaspberryPi)

ARM32/Linux/gcc&clang --------------------- OK (RaspberryPi/Debian)

ARM32/iOS/clang --------------------------- OK

ARM32/Android/clang ----------------------- OK (NDK build)

ARM64/Linux/gcc&clang --------------------- On Working

ARM64/iOS/clang --------------------------- On Working

PowerPC64/FreeBSD/clang ------------------- On Working (iMac G5)
