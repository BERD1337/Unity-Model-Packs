# Unity Model Packs

Личная коллекция из 25 архивов. Внутри 13 592 файла моделей, из них 13 590 уникальных по содержимому. Повторяющиеся модели внутри наборов сохранены для совместимости с префабами.

В коллекции 12 582 префаба. Для быстрого старта попробуй **LowPolyMegapolis** для улиц, **Interior2** и **Furniture** для помещений, **Modular-Characters** для персонажей. Для поиска модели по имени открой список нужного пака.

## Как перенести на другой ПК

1. Войди в GitHub. Нажми на число моделей для просмотра списка или на название архива и затем **Download raw file** для скачивания. Для всей коллекции выбери **Code → Download ZIP** или клонируй через GitHub Desktop.
2. Распакуй выбранный архив во временную папку. Скопируй его папку **Assets** в корень проекта Unity рядом с **Packages**. Сохрани файлы .meta. При совпадении путей сначала проверь существующие файлы.
3. Открой проект и перетащи нужный префаб или модель из Project в сцену. Для проверки удобнее начать с пустого проекта.

| Набор | Список моделей | Префабы | МБ | Внешние GUID |
|---|---:|---:|---:|---:|
| [Atmospheric-Locations](Atmospheric-Locations.zip) | [201](Atmospheric-Locations.txt) | 211 | 5.7 | 2 |
| [CartoonLowPolyCity](CartoonLowPolyCity.zip) | [127](CartoonLowPolyCity.txt) | 126 | 5.9 | 2 |
| [City-1](City-1.zip) | [1016](City-1.txt) | 1041 | 81.3 | 5 |
| [City-2](City-2.zip) | [1738](City-2.txt) | 1838 | 47.4 | 5 |
| [City-3](City-3.zip) | [1221](City-3.txt) | 1352 | 47.2 | 4 |
| [City-4](City-4.zip) | [1372](City-4.txt) | 1421 | 41.4 | 4 |
| [Courtyard](Courtyard.zip) | [5](Courtyard.txt) | 1 | 95.7 | 7 |
| [FastMesh](FastMesh.zip) | [20](FastMesh.txt) | 20 | 0.9 | 2 |
| [Food](Food.zip) | [229](Food.txt) | 217 | 8.6 | 3 |
| [Free-City](Free-City.zip) | [28](Free-City.txt) | 28 | 1.3 | 2 |
| [Furniture](Furniture.zip) | [1580](Furniture.txt) | 1580 | 25.1 | 2 |
| [Interior2](Interior2.zip) | [2313](Interior2.txt) | 2131 | 58.8 | 3 |
| [Kitchen-Food](Kitchen-Food.zip) | [142](Kitchen-Food.txt) | 142 | 8.5 | 2 |
| [LowPolyFarm](LowPolyFarm.zip) | [271](LowPolyFarm.txt) | 272 | 10.4 | 3 |
| [LowPolyInterior](LowPolyInterior.zip) | [445](LowPolyInterior.txt) | 404 | 9.6 | 3 |
| [LowPolyMegapolis](LowPolyMegapolis.zip) | [577](LowPolyMegapolis.txt) | 525 | 27.0 | 2 |
| [LowPolyWeapons](LowPolyWeapons.zip) | [897](LowPolyWeapons.txt) | 283 | 32.2 | 3 |
| [Modular-Characters](Modular-Characters.zip) | [522](Modular-Characters.txt) | 12 | 37.1 | 15 |
| [Office](Office.zip) | [595](Office.txt) | 523 | 17.7 | 3 |
| [School](School.zip) | [68](School.txt) | 71 | 1.0 | 2 |
| [Simple-Foods](Simple-Foods.zip) | [19](Simple-Foods.txt) | 24 | 0.4 | 2 |
| [SimplePoly-City](SimplePoly-City.zip) | [100](SimplePoly-City.txt) | 138 | 2.3 | 2 |
| [Supermarket](Supermarket.zip) | [54](Supermarket.txt) | 180 | 90.1 | 2 |
| [Trees-Bushes](Trees-Bushes.zip) | [36](Trees-Bushes.txt) | 42 | 0.7 | 6 |
| [Vape](Vape.zip) | [16](Vape.txt) | 0 | 4.9 | 2 |

## Локации города

- **City-1** — airport (80), coffee house (80), diner (140), elevator (80), hot dog stand (42), jewelry shop (101), old town (103), police station (97), poly prison (213), roadside buildings (80).
- **City-2** — Postal office (50), bar (190), car showroom (97), dormitory area (109), gym (138), logistics center (83), open products (116), pizzeria and laundry (101), poly people (34), ranger station (99), school (211), space church (27), space tool store (483).
- **City-3** — Car Factory (173), POLY hospital (215), POLY street props (136), beach (94), donut shop (132), farm field (100), municipal equipment station (53), paintball poligon (65), pet Shop (128), road markings signs (98), shawarma shop (27).
- **City-4** — Butcher shop (102), HALF market (913), book Shop (91), cheese shop (82), coniferous forest (40), electronics store (144).

City-1 … City-4 содержат разные части одного города. Для полного набора объедини их папки Assets. Совпадающие файлы верхнего уровня достаточно скопировать один раз.

Последний столбец показывает число идентификаторов в материалах, префабах, контроллерах и метаданных, для которых в архиве нет соответствующего .meta. Среди них могут быть шейдеры из пакетов Unity, скрипты или ресурсы других частей набора. Проверка статическая, импорт в редакторе не тестировался. При розовых материалах проверь совместимость с Built-in, URP или HDRP.

Архивы содержат выбранные ресурсы без полных игровых проектов, сцен и C#-скриптов. Контрольные суммы ZIP находятся в SHA256SUMS. Сохраняй репозиторий закрытым и учитывай лицензии авторов при использовании сторонних паков.
