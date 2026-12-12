# ReverseNX-RT

Оверлей для Nintendo Switch, который через SaltyNX переключает игровой режим между портативным и доковым и позволяет задавать разрешение отдельно для каждого режима. Версия 2.2.4-sys-quick показывает живой размытый фон, который обновляется с каждым кадром; если эффект отключен или захват кадра недоступен, используется обычная отрисовка.

## Установка

Скачайте [последний ZIP-релиз](https://github.com/Dimasick-git/ReverseNX-RT/releases/latest) и распакуйте его в корень SD-карты. Отдельно установите Ryazhahand-Overlay и SaltyNX. При использовании Atmosphère 1.10.0+ требуется SaltyNX 1.6.0 или новее. Для размытого фона нужны Ryzhand 2.5.2 и nx-ovlloader 2.0.3-deko3d; после установки nx-ovlloader перезагрузите консоль.

Переводы находятся в `/config/ReverseNX-RT/lang/`, настройки игр — в `/SaltySD/plugins/ReverseNX-RT/<TID>.dat`. Настройки сохраняются отдельно для каждой игры.

## Сборка

Для сборки нужны devkitA64, libnx и portlibs. Выполните `git submodule update --init --recursive`, затем `make`. Подробные инструкции есть в [руководстве по сборке](docs/RU/build.md). GitHub Actions собирает проект с API HOS 23 и проверяет формат и подпись оверлея.

Кодовая база происходит от [masagrator/ReverseNX-RT](https://github.com/masagrator/ReverseNX-RT) через версию [ppkantorski/ReverseNX-RT](https://github.com/ppkantorski/ReverseNX-RT); форк использует [libryazhahand-deko](https://github.com/Dimasick-git/libryazhahand-deko). О проблемах форка и правилах участия см. [CONTRIBUTING.md](CONTRIBUTING.md). Лицензия указана в `LICENSE`.

<!--RYAZHENKA-ECOSYSTEM-->

## Экосистема Ryazhenka

[![Ryazhenka CFW](https://img.shields.io/badge/Ryazhenka-CFW-c55a2b?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka)
[![экосистема все проекты](https://img.shields.io/badge/%D1%8D%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%B2%D1%81%D0%B5%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-3e6b48?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka#-экосистема)
[![Telegram сообщество](https://img.shields.io/badge/Telegram-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Ryazhenkacfw)

**ReverseNX-RT** — часть **Ryazhenka CFW**, раздел «Оверлеи и библиотека».

- **Использует:** [libryazhahand-deko](https://github.com/Dimasick-git/libryazhahand-deko).
- **Используется в:** [Ryazhenka](https://github.com/Dimasick-git/Ryzhenka).
- Карта связей и все проекты — в [хабе Ryzhenka](https://github.com/Dimasick-git/Ryzhenka#-экосистема).

EN: part of the [Ryazhenka CFW](https://github.com/Dimasick-git/Ryzhenka) ecosystem for Nintendo Switch.

<!--/RYAZHENKA-ECOSYSTEM-->
