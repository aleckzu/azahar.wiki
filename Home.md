[Skip to content](https://github.com/azahar-emu/azahar/wiki/Building-From-Source#start-of-content)
Navigation Menu

    azahar-emu

    azahar

Code
Issues 220
Pull requests 30
Discussions
Actions
Wiki
Security

    Insights

Building from Source
OpenSauce edited this page Apr 1, 2025 · [6 revisions](https://github.com/azahar-emu/azahar/wiki/Building-from-Source/_history)
Building from Source
First Steps

Firstly, clone the Azahar repository using the following command:

git clone --recursive https://github.com/azahar-emu/azahar

After this has finished, use the following instructions depending on your operating system:
Windows
⠀⠀MSVC

⠀⠀MSYS2

MacOS

Ensure that the following are installed:

    CMake (brew install cmake)
    A recent version of Xcode and the Xcode command line tools

Then, follow these instructions:

    Make the build directory: mkdir build && cd build
    Make CMake files for your machine's architecture:
        ARM: cmake .. -DCMAKE_OSX_ARCHITECTURES="arm64"
        x86: cmake .. -DCMAKE_OSX_ARCHITECTURES="x86_64"
    Make executable: make -j$(sysctl -n hw.logicalcpu)
    Make a distributable executable with: make bundle

Linux
Introduction

Ensure that the following dependencies are installed for your distro.
Arch-based

sudo pacman -S --needed base-devel clang cmake qt6-base qt6-multimedia qt6-multimedia-ffmpeg sdl2

Install libc++ from the AUR.
Debian-based (Debian, Ubuntu, etc.)

sudo apt install build-essential clang clang-format cmake jackd libasound-dev libgl-dev libpipewire-0.3-dev libsndio-dev \
  libssl-dev libsdl2-dev libx11-dev libxext-dev qt6-base-dev qt6-base-private-dev qt6-l10n-tools qt6-multimedia-dev \
  qt6-tools-dev qt6-tools-dev-tools xorg-dev

Optional

echo "esound requires build from source: https://download.gnome.org/sources/esound/"

Fedora-based

sudo dnf install clang cmake gcc-c++ jack-audio-connection-kit-devel libX11-devel libXext-devel \
  openssl-devel pipewire-devel portaudio-devel qt6-qtbase-devel qt6-qtbase-private-devel \
  qt6-qtmultimedia-devel SDL2-devel xorg-x11-server-devel

Optional

sudo dnf -y copr enable andykimpe/shadow && sudo dnf -y install sndio  
sudo dnf install esound-devel

OpenSUSE

sudo zypper in clang cmake gcc-c++ libX11-devel libXext-devel libSDL2-devel libjack-devel openssl-devel \
  pipewire-devel portaudio-devel qt6-base qt6-multimedia xorg-x11-util-devel

Optional

sudo zypper in libesd0-devel sndio-devel

Dependency List

    SDL2
        Deb: sudo apt install libsdl2-dev
        Arch: pacman -S --needed sdl2
        Fedora: sudo dnf install SDL2-devel
        OpenSUSE: zypper in libSDL2-devel
    OpenSSL (Optional)
        Deb: sudo apt install libssl-dev
        Arch: pacman -S --needed openssl-1.0
        Fedora: sudo dnf install openssl-devel
        OpenSUSE: zypper in openssl-devel
    Qt 6.2+
        Deb: sudo apt install qt6-base-dev qt6-base-private-dev qt6-multimedia-dev
        For Translation Support: apt install qt6-l10n-tools qt6-tools-dev qt6-tools-dev-tools
        For WrapOpenGL Errors: apt install libgl-dev
        Arch: pacman -S --needed qt6-base qt6-multimedia qt6-multimedia-ffmpeg
        You also need a multimedia backend: qt6-multimedia-ffmpeg or qt6-multimedia-gstreamer
        Fedora: sudo dnf install qt6-qtbase-devel qt6-qtbase-private-devel qt6-qtmultimedia-devel
        OpenSUSE: zypper in qt6-base qt6-multimedia
    PortAudio
        Deb: sudo apt install libasound-dev
        Fedora: sudo dnf install portaudio-devel
        OpenSUSE Leap 15: zypper in portaudio-devel
        OpenSUSE Tumbleweed: zypper in portaudio-devel
    XORG
        Deb: sudo apt install xorg-dev libx11-dev libxext-dev
        Fedora: sudo dnf install xorg-x11-server-devel libX11-devel libXext-devel
        OpenSUSE Leap 15: zypper in xorg-x11-util-devel libX11-devel libXext-devel
        OpenSUSE Tumbleweed: zypper in xorg-x11-util-devel libX11-devel libXext-devel
    JACK Audio Connection Kit
        Deb: sudo apt install jackd
        Fedora: sudo dnf install jack-audio-connection-kit-devel
        OpenSUSE Leap 15: zypper in libjack-devel
        OpenSUSE Tumbleweed: zypper in libjack-devel
    PipeWire
        Deb: sudo apt install libpipewire-0.3-dev
        Fedora: sudo dnf install pipewire-devel
        OpenSUSE Leap 15: zypper in pipewire-devel
        OpenSUSE Tumbleweed: zypper in pipewire-devel
    sndio (Optional)
        Deb: sudo apt install libsndio-dev
        Fedora: sudo dnf -y copr enable andykimpe/shadow && sudo dnf -y install sndio
        OpenSUSE Leap 15: zypper in sndio-devel
        OpenSUSE Tumbleweed: zypper in sndio-devel
    Gnome ESound (Optional)
        Deb: echo "esound require build use source code https://download.gnome.org/sources/esound/"
        Fedora: sudo dnf install esound-devel
        OpenSUSE Leap 15: zypper in libesd0-devel
        OpenSUSE Tumbleweed: zypper in libesd0-devel
    Compiler (You only need one of these)
        GCC 11.0+
            Deb: apt install build-essential
            Arch: pacman -S --needed base-devel
            Fedora: dnf install gcc-c++
            OpenSUSE: zypper in gcc-c++
        Clang 18.0+
            Deb: apt install clang clang-format libc++-dev
            Arch: pacman -S --needed clang, libc++ is in the AUR. Use pacaur or yaourt to install it.
            Fedora: dnf install clang libcxx-devel
            OpenSUSE: zypper in clang
    CMake 3.22+
        Deb: apt install cmake
        Arch: pacman -S --needed cmake
        Fedora: dnf install cmake
        OpenSUSE: zypper in cmake extra-cmake-modules

Compilation Steps

Then, enter one of the following depending on your compiler:
GCC

mkdir build
cd build
cmake ../
cmake --build . -- -j"$(nproc)"
sudo make install (optional)

Clang

mkdir build
cd build
cmake .. -DCMAKE_CXX_COMPILER=clang++ \
    -DCMAKE_C_COMPILER=clang \
    -DCMAKE_CXX_FLAGS="-O2 -g -stdlib=libc++"
cmake --build . -- -j"$(nproc)"
sudo make install (optional)

If you get a compile error related to std::span conversions, make sure you are using clang and libc++ 15 or up. This is an issue with libc++ 14.
Installing newer Qt Version

If your distribution’s version of Qt is too old, there are a few places you may be able to find newer versions.

This Ubuntu PPA contains backports of Qt 6 to various older versions: https://launchpad.net/~savoury1/+archive/ubuntu/qt-6-2 This unofficial CLI installer allows downloading and installing the latest first-party builds of Qt to your system (whether it works against your distribution may vary): https://github.com/miurahr/aqtinstall
Android

Firstly, ensure that [Android Studio](https://developer.android.com/studio) is installed with NDK and CMake support enabled in the SDK tools.

Then, follow these instructions:

    Start Android Studio and on the startup dialog select 'Open'.
    Navigate to the azahar/src/android directory and click on 'Ok'
    Build the project with 'Build' > 'Make Project' or run it on an Android device with 'Run' > 'Run 'app''

OpenBSD (Unofficial)

OpenBSD, and by extension these instructions, are not officially supported. YMMV.

Firstly, install the required packages:

pkg_add cmake sdl2 qtbase

Then, follow these instructions:

    Make the build directory: mkdir build && cd build
    Export the Qt directory: export Qt5_DIR=/usr/local/lib/qt5/cmake/Qt5
    Make CMake files: cmake -DCMAKE_CXX_FLAGS='-I/usr/local/include -O2' -DCMAKE_EXE_LINKER_FLAGS='-z wxneeded' ..
    Make the executable: make

Add a custom footer
Pages 4

[Home](https://github.com/azahar-emu/azahar/wiki)
[Building from Source](https://github.com/azahar-emu/azahar/wiki/Building-from-Source)
[Dumping Games](https://github.com/azahar-emu/azahar/wiki/Dumping-Games)

    [Request for Switch homebrew build](https://github.com/azahar-emu/azahar/wiki/Request-for-Switch-homebrew-build)

    [Home](https://github.com/azahar-emu/azahar/wiki)
    [Building from Source](https://github.com/azahar-emu/azahar/wiki/Building-from-Source)
    [Compatibility List](https://github.com/azahar-emu/compatibility-list)
        [How to Contribute to the Compatibility List](https://github.com/azahar-emu/compatibility-list/blob/master/CONTRIBUTING.md)
    [Dumping Games](https://github.com/azahar-emu/azahar/wiki/Dumping-Games)
    [Milestones](https://github.com/azahar-emu/azahar/milestones)

Clone this wiki locally
Footer
© 2025 GitHub, Inc.
Footer navigation

    [Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
    [Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
    [Security](https://github.com/security)
    [Status](https://www.githubstatus.com/)
    [Docs](https://docs.github.com/)
    [Contact](https://support.github.com/?tags=dotcom-footer)

Request for Switch homebrew build · azahar-emu/azahar Wiki
