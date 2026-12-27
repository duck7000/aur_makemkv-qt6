Personal Mirror for makemkv-qt6 when makemkv.com is unreachable

First install all dependencies:
yay -S expat ffmpeg glibc hicolor-icon-theme libgcc libstdc++ openssl qt6-base zlib
Optional dependency qt6-wayland (for wayland sessions)

git clone https://github.com/duck7000/aur_makemkv-qt6.git

cd aur_makemkv-qt6

makepkg -si
