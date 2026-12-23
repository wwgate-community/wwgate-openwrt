# OpenWrt 25.12.7 для wwGate AX3000

Сборка `r33553-be3d18fc70`, ядро Linux `6.12.122`.

| Модель | Файл для обновления |
|---|---|
| wwGate AX3000 v1 | [Образ sysupgrade для v1](v1/openwrt-25.12.7-mediatek-filogic-wwgate_ax3000-squashfs-sysupgrade.bin) |
| wwGate AX3000 v2 | [Образ sysupgrade для v2](v2/openwrt-25.12.7-mediatek-filogic-wwgate_ax3000-v2-squashfs-sysupgrade.bin) |

Проверьте модель роутера перед скачиванием. Эти образы предназначены для обновления устройств с OpenWrt. Сохраните резервную копию настроек, затем загрузите образ своей модели через LuCI в разделе «Система → Восстановление / Обновление» или установите его по SSH командой `sysupgrade`.

## Изменения

- 5gmodem Full 4.2.26-r1 для управления USB-модемами из LuCI.
- Тема LuCI proton2025 обновлена до 1.5.0.1.
- Отдельный подписанный репозиторий пакетов wwGate для 25.12.7.
- [Общие изменения OpenWrt 25.12.7](https://openwrt.org/releases/25.12/changelog-25.12.7).

## Контрольные суммы

SHA-256 обоих образов указаны в [sha256sums.txt](sha256sums.txt). Из каталога `25.12.7` можно запустить:

```bash
sha256sum -c sha256sums.txt
```

Эти же образы доступны в [каталоге прошивок wwGate](https://update.wwgate.com/firmware/?dir=25.12.7).
