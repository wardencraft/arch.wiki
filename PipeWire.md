sudo pacman -S pipewire pipewire-alsa pipewire-pulse pipewire-jack wireplumber pavucontrol

systemctl --user enable --now wireplumber.service

sudo pacman -S alsa-utils alsa-plugins sof-firmware
