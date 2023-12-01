Welcome to the libftdi wiki!

Reference: how to mirror
https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository

```
PS C:\work\libusb\libftdi> git clone --mirror git://developer.intra2net.com/libftdi libftdi_mirror
Cloning into bare repository 'libftdi_mirror'...
remote: Counting objects: 4432, done.
remote: Compressing objects: 100% (2669/2669), done.
Receiving objects:  99% (4388/4432), 1.18 MiB | 183.00 KiB/s
Receiving objects: 100% (4432/4432), 1.31 MiB | 153.00 KiB/s, done.
Resolving deltas: 100% (2973/2973), done.
PS C:\work\libusb\libftdi> cd .\libftdi_mirror\
PS C:\work\libusb\libftdi\libftdi_mirror> git remote set-url --push origin https://github.com/mcuee/libftdi.git
PS C:\work\libusb\libftdi\libftdi_mirror> git fetch -p origin
PS C:\work\libusb\libftdi\libftdi_mirror> git push --mirror
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/mcuee/libftdi.git
 - [deleted]         origin/HEAD
 - [deleted]         origin/cmake-refactoring
 - [deleted]         origin/cmake-swig-updates
 - [deleted]         origin/ft232h-group1
 - [deleted]         origin/libftdi-0.x
 - [deleted]         origin/master
 - [deleted]         origin/staging
 * [new branch]      cmake-refactoring -> cmake-refactoring
 * [new branch]      cmake-swig-updates -> cmake-swig-updates
 * [new branch]      ft232h-group1 -> ft232h-group1
 * [new branch]      libftdi-0.x -> libftdi-0.x
 * [new branch]      staging -> staging
```