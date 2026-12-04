# ReverseNX-RT

Оверлей для переключения режима игры между портативным и доковым и изменения разрешения. Версия **2.2.3**: новая libryazhahand, компактные элементы и перенос строк состояния.

Скопируйте содержимое `ReverseNX-RT.zip` в корень SD-карты. Нужны Ryazhahand-Overlay и SaltyNX; для HOS 23 требуется SaltyNX 2.0.0 или новее.

Переводы находятся в `/config/ReverseNX-RT/lang/`, настройки игр — в `/SaltySD/plugins/ReverseNX-RT/<TID>.dat`. Формат настроек и протокол связи с SaltyNX сохранены.

Сборка: devkitA64, актуальный libnx и portlibs. Выполните `git submodule update --init --recursive`, затем `make`. GitHub Actions собирает закреплённый libnx с API HOS 23 и проверяет формат и подпись оверлея. Релизы публикуются только для тегов `v*`.

Оригинал: [masagrator/ReverseNX-RT](https://github.com/masagrator/ReverseNX-RT). Форк основан на версии ppkantorski с библиотекой [libryazhahand](https://github.com/Dimasick-git/libryazhahand-deko); поддержка — Dimasick-git. Лицензия находится в `LICENSE`.

<!--RYAZHENKA-ECOSYSTEM-->

## 🥛 Экосистема Ryazhenka

[![Ryazhenka CFW](https://img.shields.io/badge/Ryazhenka-CFW-c55a2b?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka)
[![экосистема все проекты](https://img.shields.io/badge/%D1%8D%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%B2%D1%81%D0%B5%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-3e6b48?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka#-экосистема)
[![Telegram сообщество](https://img.shields.io/badge/Telegram-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Ryazhenkacfw)

**ReverseNX-RT** — часть **Ryazhenka CFW**, раздел «🧩 Оверлеи и библиотека».

- **Использует:** [libryazhahand-deko](https://github.com/Dimasick-git/libryazhahand-deko).
- **Используется в:** [Ryazhenka](https://github.com/Dimasick-git/Ryzhenka).
- Карта связей и все проекты — в [хабе Ryzhenka](https://github.com/Dimasick-git/Ryzhenka#-экосистема).

EN: part of the [Ryazhenka CFW](https://github.com/Dimasick-git/Ryzhenka) ecosystem for Nintendo Switch.

<!--/RYAZHENKA-ECOSYSTEM-->
