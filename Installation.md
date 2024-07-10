# Installation

Table of contents;
- [Arch Linux](https://github.com/LivacoNew/CrabFetch/wiki/Installation#arch-linux)
- [Debian](https://github.com/LivacoNew/CrabFetch/wiki/Installation#debian)
- [(Manual) Release Binaries](https://github.com/LivacoNew/CrabFetch/wiki/Installation#manual-release-binaries)
- [(Manual) From Source](https://github.com/LivacoNew/CrabFetch/wiki/Installation#manual-building-from-source)


## Arch Linux
I maintain two AUR packages for CrabFetch;
- https://aur.archlinux.org/packages/crab-fetch
- https://aur.archlinux.org/packages/crab-fetch-git

If you don't have an AUR helper and just want a quick install, run the following;
```sh
sudo pacman -S base-devel
git clone https://aur.archlinux.org/crab-fetch.git
cd crab-fetch
makepkg -si
```
This will automatically build and install the latest stable version of CrabFetch.

## Debian
.deb packages are distributed in releases. Go to the [latest release](https://github.com/LivacoNew/CrabFetch/releases/latest) and download the .deb file from it, and either install it via your desktop environment's GUI (e.g Discover) or open a terminal and run;
```sh
sudo apt install ./crabfetch.deb
```

## (Manual) Release Binaries
> [!WARNING]
> If you are using release binaries, ensure you have the required [dependencies](https://github.com/LivacoNew/CrabFetch/wiki/Dependencies)
>
If none of the above apply to you and your distro is not already packaging CrabFetch by itself, go to the [latest release](https://github.com/LivacoNew/CrabFetch/releases/latest) and download the binary.
From there, simply move it into something like `/usr/local/bin`.
```sh
cp crabfetch-x86-64 /usr/local/bin/crabfetch
```
**Be aware that this means your package manager will not be aware of CrabFetch.**  
To uninstall, simply re-delete the binary from the directory;
```sh
rm /usr/local/bin/crabfetch
```

## (Manual) Building from Source.
> [!WARNING]
> If you are building from source, ensure you have the required [dependencies](https://github.com/LivacoNew/CrabFetch/wiki/Dependencies)
>
Only recommended if your either a security nerd or are a developer and want to change things around.  
Either way clone the repo, build it with cargo and either use cargo install to put it into `~/.cargo/bin` or move the release manually into `/usr/local/bin`.  
If you want the `music` module and your compiling on a systemd system, be sure to enable the `music` feature flag!
```sh
# Ensure you've got ~/.cargo/bin in your $PATH for this!!
git clone git@github.com:LivacoNew/CrabFetch.git
cd CrabFetch

cargo install --path .
# Or if you want the Music module...
cargo install --path . -F music
```
_or..._
```sh
# If you want to manually move the binary into /usr/local/bin
git clone git@github.com:LivacoNew/CrabFetch.git
cd CrabFetch

cargo build -r
# Or if you want the Music module...
cargo build -r -F music

cd ./target/release
mv ./crabfetch /usr/local/bin/crabfetch
```