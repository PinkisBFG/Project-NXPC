<p align="center"><img src="nxpc.png" width="72" alt=""></p>
<h1 align="center">Project NXPC</h1>
<p align="center"><strong>Портативный эмулятор Nintendo Switch для Windows x64</strong><br>
1.0 &nbsp;·&nbsp; Vulkan &nbsp;·&nbsp; NVN HLE &nbsp;·&nbsp; GPL-3.0-or-later</p>

<p align="center">
  <a href="https://github.com/PinkisBFG/Project-NXPC/releases"><strong>Скачать для Windows</strong></a> &nbsp;·&nbsp;
  <a href="GUIDE.ru.md">Руководство</a> &nbsp;·&nbsp;
  <a href="OPEN_SOURCE.ru.md">Как устроен NXPC</a> &nbsp;·&nbsp;
  <a href="README.md">English</a>
</p>

Project NXPC объединяет доработанный движок **suyu** и лаунчер для ПК с небольшим объёмом оперативной памяти. Движок переводит поддерживаемые графические вызовы NVN в команды Vulkan. В лаунчере можно снизить нагрузку в людных местах, изменив количество персонажей на экране или разрешение их теней.

Версия 1.0 рассчитана на **Pokémon Scarlet** и **Pokémon Violet**. Лаунчер сам выбирает сборку под игру и масштаб рендеринга. Совместимость с другими играми Switch не проверялась.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="library-violet.png">
    <img src="library-scarlet.png" width="700" alt="Выбор картриджа в библиотеке Project NXPC на Windows">
  </picture>
</p>

## Одна библиотека, три слота на игру

| [Начни второе прохождение](GUIDE.ru.md#возможности-лаунчера) | [Настрой графику в сложной сцене](GUIDE.ru.md#диагностика) |
| --- | --- |
| [![Слоты и резервное копирование](saves.png)](saves.png) | [![Дальность отображения, анимация и тени](enhancements.png)](enhancements.png) |
| Скопируй сохранение в свободный слот или сделай резервную копию. Настройки, сохранения и альбом можно перенести вместе. | Измени дальность отображения персонажей, частоту анимации или качество теней. Нажми **F3** и сравни показатели в одной и той же сцене. |

[Настройка управления](controls.png) · [Перенос сохранений](GUIDE.ru.md#обновление-и-перенос-сохранений) · [Отчёт об ошибке](GUIDE.ru.md#диагностика)

## Системные требования

Ориентиры даны для **масштаба 1×**. Violet 3.0.1 с DLC проверяли на Core i7-4790 и Radeon RX 580 2048SP с 8 ГБ видеопамяти. Остальные модели в таблице подобраны по характеристикам. Частота кадров зависит от сцены, драйвера и модов.

| Компонент | Минимум | Рекомендуется |
| --- | --- | --- |
| Windows x64 | [Windows 10 версии 1809 или новее](https://doc.qt.io/qt-6.12/windows.html) | Windows 11 |
| Процессор | Уровень Core i5-4590, набор инструкций Haswell | Core i7-4790, i7-4770, Xeon E3-1231 v3 или уровень Ryzen 5 2600 |
| ОЗУ | 8 ГБ, экспериментальный режим для Violet | От 16 ГБ, особенно для Scarlet |
| Видеокарта с драйвером Vulkan | 4 ГБ видеопамяти · RX 560 (16 CU) или GTX 1050 Ti | 4–8 ГБ · RX 570, RX 580 2048SP, GTX 1650 SUPER или GTX 1060 6 ГБ |
| Накопитель | HDD с NTFS и 4 ГиБ под кэш | SSD для NXPC и от 6 ГиБ под кэш |

> [!WARNING]
> Сборке для Windows нужны инструкции Haswell, включая AVX2, BMI2 и FMA. Процессоры AMD FX с ней несовместимы. Во время долгой игры в Scarlet на ПК с 8 ГБ закончился системный резерв памяти и Windows перезапустила диспетчер рабочего стола. Для Scarlet рекомендуем от 16 ГБ.

Свободное место нужно **после** установки контента на томе с `engine/user/cache`. Отдельно оставь место для файла подкачки Windows. Мод Dynamic FPS может ускорять некоторые действия. Если это мешает, отключи его.

## С чего начать

[Скачай архив для Windows x64](https://github.com/PinkisBFG/Project-NXPC/releases) и открой [руководство по первому запуску](GUIDE.ru.md#первый-запуск). Игры, прошивка, ключи и моды в комплект не входят. Используй только те материалы, на которые у тебя есть права.

[Исходники и сборка](OPEN_SOURCE.ru.md) · [Лицензия](LICENSE) · [Сообщить об ошибке](https://github.com/PinkisBFG/Project-NXPC/issues/new)

Project NXPC — независимый проект, не связанный с Nintendo, The Pokémon Company и Game Freak.
