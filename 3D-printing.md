Собственно нюанс только в калибровке - когда ось Z выставлена в 0 (выставляется вручную с использованием кнопки выключения питания на шаговых двигателях) отправляем команду ```M415```

Профиль принтера

```
Baud Rate: 115200
Reset when connecting:Close
Reset on Emergency:Send emergency command+DTR high->low ( If failed to connect, please try other options )
Diameter: 0.4
circle printer
Print area radius: 80mm
Print area height: 150mm
Travel feed rate: 4800 mm/min
Z-Axis FEed Rate: 100
Manual Extrusion Speed: 20 mm/s
Default Extruder Temperature: 200 C
Default Heated Bed Temperature: 55 C

```