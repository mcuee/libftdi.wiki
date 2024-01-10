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

Another way:
https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository#mirroring-a-repository
```
C:\work\libusb> git clone --bare git://developer.intra2net.com/libftdi libftdi_mirror
Cloning into bare repository 'libftdi_mirror'...
remote: Counting objects: 4438, done.
remote: Compressing objects: 100% (2675/2675), done.
Receiving objects: 100% (4438/4438), 1.31 MiB | 402.00 KiB/s, done.

Resolving deltas: 100% (2977/2977), done.
C:\work\libusb> cd .\libftdi_mirror\
C:\work\libusb\libftdi_mirror [BARE:master]> git push --mirror https://github.com/mcuee/libftdi.git
Enumerating objects: 11, done.
Counting objects: 100% (11/11), done.
Delta compression using up to 12 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (6/6), 608 bytes | 608.00 KiB/s, done.
Total 6 (delta 4), reused 4 (delta 2), pack-reused 0
remote: Resolving deltas: 100% (4/4), completed with 4 local objects.
To https://github.com/mcuee/libftdi.git
   abd19b7..de9f01e  master -> master
```
