[English](README.md) | **Русский**

# Teto GRUB

![preview](preview.png)

Тето является иконой, которая должна быть видна на всех устройствах сразу. Приятный тёмно-розовый цвет волос Тето успокаивает, а вместе с ним и минималистичный вид всего загрузчика.

## Установка

1. Скачай репозиторий:
```bash
git clone https://github.com/muln-kasane/Teto-GRUB.git
cd Teto-GRUB
```

2. Скопируй тему в папку тем GRUB:
```bash
sudo mkdir -p /boot/grub/themes
sudo cp -r theme /boot/grub/themes/teto-grub
```
На Fedora и openSUSE путь `/boot/grub2/themes/`.

3. Открой `/etc/default/grub` и укажи тему под своё разрешение экрана:

| Разрешение | `GRUB_GFXMODE` | `GRUB_THEME` |
|---|---|---|
| HD | `1280x720` | `/boot/grub/themes/teto-grub/theme-720p.txt` |
| Full HD | `1920x1080` | `/boot/grub/themes/teto-grub/theme-1080p.txt` |
| QHD | `2560x1440` | `/boot/grub/themes/teto-grub/theme-1440p.txt` |

Пример для Full HD:
```
GRUB_GFXMODE=1920x1080
GRUB_THEME="/boot/grub/themes/teto-grub/theme-1080p.txt"
```

4. Обнови конфиг GRUB:
```bash
sudo update-grub                                # Debian/Ubuntu
sudo grub-mkconfig -o /boot/grub/grub.cfg       # Arch
sudo grub2-mkconfig -o /boot/grub2/grub.cfg     # Fedora
```

5. Перезагрузись.

## Лицензия

Код и конфигурация темы: MIT, см. [LICENSE](LICENSE). Это не относится к рисунку и шрифту, права на них принадлежат их авторам.

## Благодарности

- Шрифт: https://www.behance.net/shebestova
- Рисунок: https://x.com/BByong403