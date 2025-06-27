# Windows
1. Download [msys2](https://www.msys2.org/)
2. Update packages
```
pacman -Syu
```
3. Install a compiler
```
# MinGW shell
pacman -S mingw-w64-x86_64-gcc
# or
# Clang shell
pacman -S mingw-w64-clang-x86_64-clang
```
4. Install make
```
pacman -S make
```
5. Run configure, ensuring the build is 64-bit (otherwise loading 64-bit msdia140.dll will fail)
```
./configure --prefix=/clang64 --host=x86_64-w64-mingw32 CXXFLAGS="-fshort-wchar" CC=clang CXX=clang++ --disable-dependency-tracking
```
6. Run make
```
make
```

### Dump Syms
1. Copy msdia140.dll into the same folder as dump_syms
2. Make sure you're using the 32-bit version (2019 or earlier) of msdia140.dll if you're using the prebuilt dump_syms.exe