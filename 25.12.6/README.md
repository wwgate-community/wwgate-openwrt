# OpenWrt 25.12.6 для wwGate AX3000

Сборка `r33311-981c978eff`, ядро Linux `6.12.112`.

| Модель | Файл для обновления |
|---|---|
| wwGate AX3000 v1 | [Образ sysupgrade для v1](v1/openwrt-25.12.6-mediatek-filogic-wwgate_ax3000-squashfs-sysupgrade.bin) |
| wwGate AX3000 v2 | [Образ sysupgrade для v2](v2/openwrt-25.12.6-mediatek-filogic-wwgate_ax3000-v2-squashfs-sysupgrade.bin) |

Проверьте модель роутера перед скачиванием. Эти образы предназначены для обновления устройств с OpenWrt. Сохраните резервную копию настроек, затем загрузите образ своей модели через LuCI в разделе «Система → Восстановление / Обновление» или установите его по SSH командой `sysupgrade`.

## Изменения

- 5gmodem для управления USB-модемами из LuCI.
- Обновления и доработки темы proton2025.
- [Общие изменения OpenWrt 25.12.6](https://openwrt.org/releases/25.12/notes-25.12.6).

## Контрольные суммы

SHA-256 обоих образов указаны в [sha256sums.txt](sha256sums.txt). Из каталога `25.12.6` можно запустить:

```bash
sha256sum -c sha256sums.txt
```

Эти же образы доступны в [каталоге прошивок wwGate](https://update.wwgate.com/firmware/?dir=25.12.6).
