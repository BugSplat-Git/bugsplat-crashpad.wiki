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
5. Run configure
```
./configure --disable-dependency-tracking
```
6. Run make