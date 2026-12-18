# frozenOS-NEXT ❄️

Кастомный атомарный Linux-дистрибутив на базе **Fedora Silverblue 44** с рабочим окружением **GNOME**, преднастроенными расширениями и браузером **Chromium** из коробки.

## ✨ Особенности сборки
* **База:** Fedora Silverblue 44 (`ghcr.io/ublue-os/silverblue-main`) с поддержкой атомарных обновлений и отката системы.
* **Окружение GNOME:** предустановлены `gnome-tweaks`, а также расширения *Blur my Shell*, *Dash to Dock*, *AppIndicator* и *GSConnect*.
* **Софт из коробки (Flatpak):** Chromium, Extension Manager, VLC и Flatseal.
* **Утилиты в системе:** `fastfetch`, `distrobox`, `zsh`, `git`, `curl`, `htop`.

---

## 📥 Установка

### Способ 1: Установка с нуля через ISO
1. Перейдите в раздел **[Releases](https://github.com/michaelvenchenko-del/frozenOS-NEXT)** и скачайте актуальный файл `frozenos-next-x86_64.iso`.
2. Запишите образ на флешку (через Rufus / BalenaEtcher / Ventoy) или подключите в виртуальной машине (**обязательно включите режим загрузки UEFI**).
3. Пройдите стандартную установку.

### Способ 2: Переход с обычной Fedora Silverblue (Rebase)
Если у вас уже установлена чистая Fedora Silverblue 44, переключите её на **frozenOS-NEXT** двумя командами в терминале:

```bash
# 1. Переключение на неподписанный образ (первый шаг для импорта ключей)
sudo rpm-ostree rebase ostree-unverified-registry:ghcr.io/michaelvenchenko-del/frozenos-next:44

# Перезагрузите компьютер, а затем включите проверку подписи:
sudo rpm-ostree rebase ostree-image-signed:docker://ghcr.io/michaelvenchenko-del/frozenos-next:44
```

---

## 🔄 Обновление системы
Обновления выходят автоматически при изменении конфигурации в репозитории. Чтобы обновить установленную систему, выполните в терминале:
```bash
rpm-ostree upgrade
```
