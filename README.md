**English** | [Русский](README.ru.md)

# Teto GRUB

![preview](preview.png)

Teto is an icon who should be visible on every device at once. Her soothing dark pink hair, together with the minimalist look of the whole bootloader, makes for a calm boot screen.

## Installation

1. Clone the repository:
```bash
git clone https://github.com/muln-kasane/Teto-GRUB.git
cd Teto-GRUB
```

2. Copy the theme to the GRUB themes folder:
```bash
sudo mkdir -p /boot/grub/themes
sudo cp -r theme /boot/grub/themes/teto-grub
```
On Fedora and openSUSE the path is `/boot/grub2/themes/`.

3. Open `/etc/default/grub` and set the theme for your screen resolution:

| Resolution | `GRUB_GFXMODE` | `GRUB_THEME` |
|---|---|---|
| HD | `1280x720` | `/boot/grub/themes/teto-grub/teta_s_bolshimisiskami.txt.exe.nevirusHD.txt` |
| Full HD | `1920x1080` | `/boot/grub/themes/teto-grub/teta_s_bolshimisiskami.txt.exe.nevirusFullHD.txt` |
| QHD | `2560x1440` | `/boot/grub/themes/teto-grub/teta_s_bolshimisiskami.txt.exe.nevirusQHD.txt` |

Example for Full HD:
```
GRUB_GFXMODE=1920x1080
GRUB_THEME="/boot/grub/themes/teto-grub/teta_s_bolshimisiskami.txt.exe.nevirusFullHD.txt"
```

4. Update the GRUB config:
```bash
sudo update-grub                                # Debian/Ubuntu
sudo grub-mkconfig -o /boot/grub/grub.cfg       # Arch
sudo grub2-mkconfig -o /boot/grub2/grub.cfg     # Fedora
```

5. Reboot.

## License

Theme code and configuration: MIT, see [LICENSE](LICENSE). This does not cover the artwork and the font, the rights to which belong to their authors.

## Credits

- Font: https://www.behance.net/shebestova
- Artwork: https://x.com/BByong403