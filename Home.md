# Dobot Magician Russian Wiki

## Характеристики

| характеристика  | значение |
| ------------- | ------------- |
| Размер рабочего поля  | 320 мм в радиусе [чертёж](https://i.imgur.com/ko5Moez.png) |
| Точность позиционирования  | 0.2 мм |
| Количество осей | 4 |
| Полезная нагрузка | до 0.5 кг |
| Интерфейсы управления | мышь, тачпад, джойстик ([Gamesir](http://gamesir.hk/)), голос, жесты ([LeapMotion](https://www.leapmotion.com/)), нейроинтерфейс |
| Вакуумный зажим | SDA16-30 0.1-0.7 MPa |
| Лазерный диод | 405 nm 500mW |
| Программируемые порты ввода-вывода | 10 шт |
| Подключение к ПК | USB /WIFI / Bluetooth |
| USB <-> UART конвертер | [CH340](https://www.olimex.com/Products/Breadboarding/BB-CH340T/resources/CH340DS1.PDF)/[CH341](http://data.oomipood.ee/drivers//ch341a_programmer/CH341_chip.pdf) |
| Материал корпуса | алюминий 6061 |
| Совместимость с Arduino | да |
| Нативно поддерживаемые форматы | *.svg, *.plt, *.gcode |

## Совместимое ПО

* [Repetier Host](https://www.repetier.com/)
* [Cura](https://ultimaker.com/en/products/cura-software)
* [Slic3r](http://slic3r.org/)
* [LaserWeb](http://openhardwarecoza.github.io/LaserWeb2/) - перевод растровых изображений в g-код
* [GrblController](https://github.com/zapmaker/GrblHoming/releases)

## Применение

* Лазерная гравировка и резка бумаги
* Печать на еде (нужен end tool)
* 3D печать 
* Снятие готовых деталек с кроватки 3D принтера
* Сверловка мягких материалов (нужен end tool)
* Безопасное проведение химических реакций
* Каллиграфия
* Помощь в массовом производстве небольших печатных плат

## Подключение

### USB

Определяется в ```lsusb``` как
```
Bus 003 Device 007: ID 1a86:7523 QinHeng Electronics HL-340 USB-Serial adapter
```

### WiFi

Всё просто - подключаем модуль, запускаем Dobot Studio, идём в Tools -> WiFi, вводим SSID и пароль сети к которой хотим подключиться, дожидаемся когда загорится зеленый светодиод, отключаем USB и работаем по воздуху :)

### Bluetooth

Из готовых решений пока только [мобильное приложение под iOS](https://itunes.apple.com/us/app/id1172772548). Для Android у меня не заработало.

Виден как девайс ```USR-BLE100```

### Stick controller kit

По умолчанию идёт джойстик Gamesir G3S

Включается он нажатием клавиши Home, выключается удержанием этой же клавиши в теч 5 секунд



