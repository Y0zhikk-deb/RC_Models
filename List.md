# Каталог моделей

Габариты X × Y × Z приведены в миллиметрах по осям файлов CAD, включая выводы и маркировку. Для корпусов, где это указано в примечании, отдельно сверены размеры корпуса, размах или шаг выводов. У всех 120 пар исходник SolidCraft и повторно импортированный STEP совпали по общим габаритам и числу тел. Сверка охватывает указанные механические размеры. Посадочные места, допуски всех элементов и электрическая распиновка требуют отдельной проверки.

Для универсальных моделей пассивных компонентов источник размеров указан по обозначению корпуса в [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d). В таблице приведены печатные страницы издания 2014 года. Для даташитов приведены номера страниц PDF. Совпадение геометрии и архивных документов подтверждает применимость указанных чертежей для сверенных размеров. История создания существующих файлов не задокументирована, поэтому точный источник моделирования остаётся неподтверждённым. Отдельно указано, когда официальная публикация архивной версии не найдена.

В таблице ГОСТ для CAPT обозначения H₁ и H₂ противоречат рисунку 15: в таблице значение H₁ больше H₂, а на рисунке H₂ обозначает полную высоту. Поэтому для CAPT длина и ширина сверены по диапазонам ГОСТ, а высота сопоставлена с большим числом в таблице без вывода о допуске. [KYOCERA AVX TAJ, TDS-PTNO-0024 Rev 3, PDF стр. 1](https://datasheets.kyocera-avx.com/TAJ.pdf#page=1) показывает, как предел высоты меняется у вариантов одного типоразмера.

## Обозначения

| Обозначение | Что означает |
| --- | --- |
| RES | Прямоугольный чип-резистор SMD |
| RESM | Цилиндрический безвыводной резистор SMD, корпус MELF |
| CAPC | Многослойный керамический чип-конденсатор (MLCC) |
| CAPF | Плёночный чип-конденсатор SMD |
| CAPH | Алюминиевый электролитический конденсатор SMD, горизонтальное исполнение |
| CAPT | Танталовый чип-конденсатор SMD |
| CAPV | Алюминиевый электролитический конденсатор SMD, вертикальное исполнение. H в имени обозначает вариант высоты |
| IND | Безвыводной чип-дроссель SMD |
| SC, SOT | Семейства компактных корпусов SMD, в каталоге используются для транзисторов |
| TO | Семейство транзисторных корпусов, в том числе выводные TO-92 и TO-220, а также SMD DPAK и D2PAK |
| MICRO8 | Восьмивыводной корпус Micro8 |
| PDIP | Пластмассовый корпус с двумя рядами выводов для монтажа в отверстия |
| SOIC | Корпус микросхемы для поверхностного монтажа с двумя рядами выводов |
| TSSOP | Тонкий корпус микросхемы для поверхностного монтажа с двумя рядами выводов |
| WB | Суффикс варианта корпуса в имени файла. Для SOIC означает Wide Body. У TSSOP16WB проверенная ширина корпуса 4,40 мм |
| LESS13 | Корпус с отсутствующим выводом 13 |
| USB_C_SMD | Розетка USB Type-C для поверхностного монтажа |
| DO | Семейство диодных корпусов: осевой DO-41 и SMD DO-214 |
| SOD | Компактный корпус диода для поверхностного монтажа |
| LED | Одноцветный чип-светодиод SMD |
| LEDBI | Двухцветный светодиод SMD бокового свечения, в каталоге LEDBI1208 |
| LEDP | Светодиод для освещения, серия Cree LED XLamp или J Series |
| LEDRGB | Трёхцветный светодиод RGB, включая вариант со встроенным контроллером |
| LEDS | Светодиод SMD бокового свечения, в каталоге двухцветный LEDS1204 |

## Резисторы

| Модель | SolidCraft | STEP | Даташит или стандарт | Ревизия или дата | Стр. | X × Y × Z, мм | Сверка |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RES0402 | [.sc](RC_Models/RESISTORS/RES0402.sc) | [.step](RC_Models/RESISTORS/RES0402.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 1005 | Изд. 2014 | 4 | 1 × 0,5 × 0,35 | L, W и H в пределах таблицы, S 0,55 мм, T 0,225 мм |
| RES0603 | [.sc](RC_Models/RESISTORS/RES0603.sc) | [.step](RC_Models/RESISTORS/RES0603.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 1608 | Изд. 2014 | 4 | 1,6 × 0,8 × 0,45 | L, W и H в пределах таблицы, S 1 мм, T 0,3 мм |
| RES0805 | [.sc](RC_Models/RESISTORS/RES0805.sc) | [.step](RC_Models/RESISTORS/RES0805.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 2012 | Изд. 2014 | 4 | 2 × 1,25 × 0,55 | L, W и H в пределах таблицы, S 1,2 мм, T 0,4 мм |
| RES1206 | [.sc](RC_Models/RESISTORS/RES1206.sc) | [.step](RC_Models/RESISTORS/RES1206.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 3216 | Изд. 2014 | 4 | 3,2 × 1,6 × 0,55 | L, W и H в пределах таблицы, S 2,2 мм, T 0,5 мм |
| RES1210 | [.sc](RC_Models/RESISTORS/RES1210.sc) | [.step](RC_Models/RESISTORS/RES1210.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 3225 | Изд. 2014 | 4 | 3,2 × 2,5 × 0,55 | L, W и H в пределах таблицы, S 2,2 мм, T 0,5 мм |
| RES2010 | [.sc](RC_Models/RESISTORS/RES2010.sc) | [.step](RC_Models/RESISTORS/RES2010.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 5025 | Изд. 2014 | 4 | 5 × 2,5 × 0,55 | L, W и H в пределах таблицы, S 3,8 мм, T 0,6 мм |
| RES2512 | [.sc](RC_Models/RESISTORS/RES2512.sc) | [.step](RC_Models/RESISTORS/RES2512.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 6332 | Изд. 2014 | 4 | 6,3 × 3,2 × 0,55 | L, W и H в пределах таблицы, S 5,1 мм, T 0,6 мм |
| RESM0604 | [.sc](RC_Models/RESISTORS/RESM0604.sc) | [.step](RC_Models/RESISTORS/RESM0604.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 1610 | Изд. 2014 | 7 | 1,575 × 1,05 × 1,05 | длина и диаметр в пределах таблицы, S 0,925 мм, T 0,325 мм |
| RESM0805 | [.sc](RC_Models/RESISTORS/RESM0805.sc) | [.step](RC_Models/RESISTORS/RESM0805.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 2012 | Изд. 2014 | 7 | 2 × 1,25 × 1,25 | длина и диаметр в пределах таблицы, S 1,05 мм, T 0,475 мм |
| RESM1406 | [.sc](RC_Models/RESISTORS/RESM1406.sc) | [.step](RC_Models/RESISTORS/RESM1406.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 3514 | Изд. 2014 | 7 | 3,5 × 1,4 × 1,4 | длина и диаметр в пределах таблицы, S 2,1 мм, T 0,7 мм |
| RESM2309 | [.sc](RC_Models/RESISTORS/RESM2309.sc) | [.step](RC_Models/RESISTORS/RESM2309.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 5922 | Изд. 2014 | 7 | 5,9 × 2,2 × 2,2 | длина и диаметр в пределах таблицы, S 3,9 мм, T 1 мм |

## Конденсаторы

| Модель | SolidCraft | STEP | Даташит или стандарт | Ревизия или дата | Стр. | X × Y × Z, мм | Сверка |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CAPC0402 | [.sc](RC_Models/CAPACITORS/CAPC0402.sc) | [.step](RC_Models/CAPACITORS/CAPC0402.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 1005 | Изд. 2014 | 11 | 1 × 0,5 × 0,55 | L, W и H в пределах таблицы, S 0,55 мм, T 0,225 мм |
| CAPC0603 | [.sc](RC_Models/CAPACITORS/CAPC0603.sc) | [.step](RC_Models/CAPACITORS/CAPC0603.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 1608 | Изд. 2014 | 11 | 1,6 × 0,8 × 0,9 | L, W и H в пределах таблицы, S 0,9 мм, T 0,35 мм |
| CAPC0805 | [.sc](RC_Models/CAPACITORS/CAPC0805.sc) | [.step](RC_Models/CAPACITORS/CAPC0805.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 2012 | Изд. 2014 | 11 | 2 × 1,25 × 1,35 | L, W и H в пределах таблицы, S 1,2 мм, T 0,4 мм |
| CAPC1206 | [.sc](RC_Models/CAPACITORS/CAPC1206.sc) | [.step](RC_Models/CAPACITORS/CAPC1206.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 3216 | Изд. 2014 | 11 | 3,2 × 1,6 × 1,75 | L, W и H в пределах таблицы, S 2,1 мм, T 0,55 мм |
| CAPC1210 | [.sc](RC_Models/CAPACITORS/CAPC1210.sc) | [.step](RC_Models/CAPACITORS/CAPC1210.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 3225 | Изд. 2014 | 11 | 3,2 × 2,5 × 2 | L, W и H в пределах таблицы, S 2,1 мм, T 0,55 мм |
| CAPC1812 | [.sc](RC_Models/CAPACITORS/CAPC1812.sc) | [.step](RC_Models/CAPACITORS/CAPC1812.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 4532 | Изд. 2014 | 11 | 4,5 × 3,2 × 2 | L, W и H в пределах таблицы, S 3,1 мм, T 0,7 мм |
| CAPC2220 | [.sc](RC_Models/CAPACITORS/CAPC2220.sc) | [.step](RC_Models/CAPACITORS/CAPC2220.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 5750 | Изд. 2014 | 11 | 5,7 × 5 × 2 | L, W и H в пределах таблицы, S 4 мм, T 0,85 мм |
| CAPF0805 | [.sc](RC_Models/CAPACITORS/CAPF0805.sc) | [.step](RC_Models/CAPACITORS/CAPF0805.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 2012 | Изд. 2014 | 28 | 2 × 1,25 × 1,2 | L, W и H в пределах таблицы, S 1,3 мм |
| CAPF1206 | [.sc](RC_Models/CAPACITORS/CAPF1206.sc) | [.step](RC_Models/CAPACITORS/CAPF1206.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 3216 | Изд. 2014 | 28 | 3,2 × 1,6 × 1,6 | L, W и H в пределах таблицы, S 2,5 мм |
| CAPF1210 | [.sc](RC_Models/CAPACITORS/CAPF1210.sc) | [.step](RC_Models/CAPACITORS/CAPF1210.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 3225 | Изд. 2014 | 28 | 3,2 × 2,5 × 2,2 | L, W и H в пределах таблицы, S 2,5 мм |
| CAPF2218 | [.sc](RC_Models/CAPACITORS/CAPF2218.sc) | [.step](RC_Models/CAPACITORS/CAPF2218.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 5745 | Изд. 2014 | 29 | 5,7 × 4,5 × 2,7 | L, W и H в пределах таблицы, S 4,1 мм |
| CAPF3021 | [.sc](RC_Models/CAPACITORS/CAPF3021.sc) | [.step](RC_Models/CAPACITORS/CAPF3021.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 7754 | Изд. 2014 | 29 | 7,7 × 5,4 × 3,1 | L, W и H в пределах таблицы, S 6,1 мм |
| CAPF4026 | [.sc](RC_Models/CAPACITORS/CAPF4026.sc) | [.step](RC_Models/CAPACITORS/CAPF4026.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 10267 | Изд. 2014 | 29 | 10,2 × 6,7 × 3,3 | L, W и H в пределах таблицы, S 8,6 мм |
| CAPH10435 | [.sc](RC_Models/CAPACITORS/CAPH10435.sc) | [.step](RC_Models/CAPACITORS/CAPH10435.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 90W265L | Изд. 2014 | 24 | 26,5 × 9 × 9 | L, W и полная высота H в пределах таблицы |
| CAPH2512 | [.sc](RC_Models/CAPACITORS/CAPH2512.sc) | [.step](RC_Models/CAPACITORS/CAPH2512.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 31W63L | Изд. 2014 | 24 | 6,3 × 3,1 × 3 | L, W и полная высота H в пределах таблицы |
| CAPH2514 | [.sc](RC_Models/CAPACITORS/CAPH2514.sc) | [.step](RC_Models/CAPACITORS/CAPH2514.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 36W63L | Изд. 2014 | 24 | 6,3 × 3,6 × 3,5 | L, W и полная высота H в пределах таблицы |
| CAPH2516 | [.sc](RC_Models/CAPACITORS/CAPH2516.sc) | [.step](RC_Models/CAPACITORS/CAPH2516.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 41W63L | Изд. 2014 | 24 | 6,3 × 4,1 × 4 | L, W и полная высота H в пределах таблицы |
| CAPH2518 | [.sc](RC_Models/CAPACITORS/CAPH2518.sc) | [.step](RC_Models/CAPACITORS/CAPH2518.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 46W63L | Изд. 2014 | 24 | 6,3 × 4,6 × 4,5 | L, W и полная высота H в пределах таблицы |
| CAPH3318 | [.sc](RC_Models/CAPACITORS/CAPH3318.sc) | [.step](RC_Models/CAPACITORS/CAPH3318.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 46W83L | Изд. 2014 | 24 | 8,3 × 4,6 × 4,5 | L, W и полная высота H в пределах таблицы |
| CAPH4118 | [.sc](RC_Models/CAPACITORS/CAPH4118.sc) | [.step](RC_Models/CAPACITORS/CAPH4118.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 46W103L | Изд. 2014 | 24 | 10,3 × 4,6 × 4,5 | L, W и полная высота H в пределах таблицы |
| CAPH5218 | [.sc](RC_Models/CAPACITORS/CAPH5218.sc) | [.step](RC_Models/CAPACITORS/CAPH5218.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 46W133L | Изд. 2014 | 24 | 13,3 × 4,6 × 4,5 | L, W и полная высота H в пределах таблицы |
| CAPH6735 | [.sc](RC_Models/CAPACITORS/CAPH6735.sc) | [.step](RC_Models/CAPACITORS/CAPH6735.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 90W171L | Изд. 2014 | 24 | 17,1 × 9 × 9 | L, W и полная высота H в пределах таблицы |
| CAPH8535 | [.sc](RC_Models/CAPACITORS/CAPH8535.sc) | [.step](RC_Models/CAPACITORS/CAPH8535.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 90W215L | Изд. 2014 | 24 | 21,5 × 9 × 9 | L, W и полная высота H в пределах таблицы |
| CAPT0805 | [.sc](RC_Models/CAPACITORS/CAPT0805.sc) | [.step](RC_Models/CAPACITORS/CAPT0805.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 2012 | Изд. 2014 | 15 | 2 × 1,25 × 1,2 | L, W₂, A, W₁ и S в пределах таблицы. См. примечание о H₁ и H₂ |
| CAPT1206 | [.sc](RC_Models/CAPACITORS/CAPT1206.sc) | [.step](RC_Models/CAPACITORS/CAPT1206.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 3216 | Изд. 2014 | 15 | 3,2 × 1,6 × 1,8 | L, W₂, A, W₁ и S в пределах таблицы. См. примечание о H₁ и H₂ |
| CAPT1411 | [.sc](RC_Models/CAPACITORS/CAPT1411.sc) | [.step](RC_Models/CAPACITORS/CAPT1411.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 3528 | Изд. 2014 | 15 | 3,5 × 2,8 × 2,1 | L, W₂, A, W₁ и S в пределах таблицы. См. примечание о H₁ и H₂ |
| CAPT2412 | [.sc](RC_Models/CAPACITORS/CAPT2412.sc) | [.step](RC_Models/CAPACITORS/CAPT2412.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 6032 | Изд. 2014 | 15 | 6 × 3,2 × 2,8 | L, W₂, A, W₁ и S в пределах таблицы. См. примечание о H₁ и H₂ |
| CAPT2917 | [.sc](RC_Models/CAPACITORS/CAPT2917.sc) | [.step](RC_Models/CAPACITORS/CAPT2917.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 7343 | Изд. 2014 | 15 | 7,3 × 4,3 × 3,1 | L, W₂, A, W₁ и S в пределах таблицы. См. примечание о H₁ и H₂ |
| CAPV1313H20 | [.sc](RC_Models/CAPACITORS/CAPV1313H20.sc) | [.step](RC_Models/CAPACITORS/CAPV1313H20.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 33W52H | Изд. 2014 | 19 | 3,9 × 3,3 × 5,2 | размах L₁, ширина основания и H в пределах таблицы, зазор и ширина контактов в допусках |
| CAPV1717H17 | [.sc](RC_Models/CAPACITORS/CAPV1717H17.sc) | [.step](RC_Models/CAPACITORS/CAPV1717H17.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 43W44H | Изд. 2014 | 19 | 4,9 × 4,3 × 4,4 | размах L₁, ширина основания и H в пределах таблицы, зазор и ширина контактов в допусках |
| CAPV1717H20 | [.sc](RC_Models/CAPACITORS/CAPV1717H20.sc) | [.step](RC_Models/CAPACITORS/CAPV1717H20.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 43W52H | Изд. 2014 | 19 | 4,9 × 4,3 × 5,2 | размах L₁, ширина основания и H в пределах таблицы, зазор и ширина контактов в допусках |
| CAPV1717H22 | [.sc](RC_Models/CAPACITORS/CAPV1717H22.sc) | [.step](RC_Models/CAPACITORS/CAPV1717H22.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 43W57H | Изд. 2014 | 19 | 4,9 × 4,3 × 5,7 | размах L₁, ширина основания и H в пределах таблицы, зазор и ширина контактов в допусках |
| CAPV2121H17 | [.sc](RC_Models/CAPACITORS/CAPV2121H17.sc) | [.step](RC_Models/CAPACITORS/CAPV2121H17.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 53W44H | Изд. 2014 | 19 | 5,9 × 5,3 × 4,4 | размах L₁, ширина основания и H в пределах таблицы, зазор и ширина контактов в допусках |
| CAPV2121H20 | [.sc](RC_Models/CAPACITORS/CAPV2121H20.sc) | [.step](RC_Models/CAPACITORS/CAPV2121H20.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 53W52H | Изд. 2014 | 19 | 5,9 × 5,3 × 5,2 | размах L₁, ширина основания и H в пределах таблицы, зазор и ширина контактов в допусках |
| CAPV2121H22 | [.sc](RC_Models/CAPACITORS/CAPV2121H22.sc) | [.step](RC_Models/CAPACITORS/CAPV2121H22.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 53W57H | Изд. 2014 | 19 | 5,9 × 5,3 × 5,7 | размах L₁, ширина основания и H в пределах таблицы, зазор и ширина контактов в допусках |
| CAPV2626H17 | [.sc](RC_Models/CAPACITORS/CAPV2626H17.sc) | [.step](RC_Models/CAPACITORS/CAPV2626H17.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 66W44H | Изд. 2014 | 19 | 7,2 × 6,6 × 4,4 | размах L₁, ширина основания и H в пределах таблицы, зазор и ширина контактов в допусках |
| CAPV2626H20 | [.sc](RC_Models/CAPACITORS/CAPV2626H20.sc) | [.step](RC_Models/CAPACITORS/CAPV2626H20.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 66W52H | Изд. 2014 | 19 | 7,2 × 6,6 × 5,2 | размах L₁, ширина основания и H в пределах таблицы, зазор и ширина контактов в допусках |
| CAPV2626H22 | [.sc](RC_Models/CAPACITORS/CAPV2626H22.sc) | [.step](RC_Models/CAPACITORS/CAPV2626H22.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 66W57H | Изд. 2014 | 19 | 7,2 × 6,6 × 5,7 | размах L₁, ширина основания и H в пределах таблицы, зазор и ширина контактов в допусках |
| CAPV3333H26 | [.sc](RC_Models/CAPACITORS/CAPV3333H26.sc) | [.step](RC_Models/CAPACITORS/CAPV3333H26.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 83W65H | Изд. 2014 | 19 | 8,9 × 8,3 × 6,5 | размах L₁, ширина основания и H в пределах таблицы, зазор и ширина контактов в допусках |
| CAPV3333H40 | [.sc](RC_Models/CAPACITORS/CAPV3333H40.sc) | [.step](RC_Models/CAPACITORS/CAPV3333H40.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 83W102H | Изд. 2014 | 19 | 8,9 × 8,3 × 10,2 | размах L₁, ширина основания и H в пределах таблицы, зазор и ширина контактов в допусках |
| CAPV4141H40 | [.sc](RC_Models/CAPACITORS/CAPV4141H40.sc) | [.step](RC_Models/CAPACITORS/CAPV4141H40.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 103W102H | Изд. 2014 | 19 | 10,9 × 10,3 × 10,2 | размах L₁, ширина основания и H в пределах таблицы, зазор и ширина контактов в допусках |

## Индуктивности

| Модель | SolidCraft | STEP | Даташит или стандарт | Ревизия или дата | Стр. | X × Y × Z, мм | Сверка |
| --- | --- | --- | --- | --- | --- | --- | --- |
| IND0402 | [.sc](RC_Models/INDUCTORS/IND0402.sc) | [.step](RC_Models/INDUCTORS/IND0402.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 1005 | Изд. 2014 | 32 | 1,025 × 0,525 × 0,65 | L, W и H в пределах таблицы, S 0,575 мм, T 0,225 мм |
| IND0603 | [.sc](RC_Models/INDUCTORS/IND0603.sc) | [.step](RC_Models/INDUCTORS/IND0603.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 1608 | Изд. 2014 | 32 | 1,6 × 0,8 × 0,95 | L, W и H в пределах таблицы, S 0,9 мм, T 0,35 мм |
| IND0805 | [.sc](RC_Models/INDUCTORS/IND0805.sc) | [.step](RC_Models/INDUCTORS/IND0805.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 2012 | Изд. 2014 | 32 | 2,05 × 1,25 × 1,55 | L, W и H в пределах таблицы, S 1,15 мм, T 0,45 мм |
| IND1008 | [.sc](RC_Models/INDUCTORS/IND1008.sc) | [.step](RC_Models/INDUCTORS/IND1008.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 2520 | Изд. 2014 | 32 | 2,55 × 2 × 2,3 | L, W и H в пределах таблицы, S 1,75 мм, T 0,4 мм |
| IND1206 | [.sc](RC_Models/INDUCTORS/IND1206.sc) | [.step](RC_Models/INDUCTORS/IND1206.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 3216 | Изд. 2014 | 32 | 3,2 × 1,6 × 2,2 | L, W и H в пределах таблицы, S 2,1 мм, T 0,55 мм |
| IND1210 | [.sc](RC_Models/INDUCTORS/IND1210.sc) | [.step](RC_Models/INDUCTORS/IND1210.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 3225 | Изд. 2014 | 32 | 3,25 × 2,5 × 2,4 | L, W и H в пределах таблицы, S 2,25 мм, T 0,5 мм |
| IND1812 | [.sc](RC_Models/INDUCTORS/IND1812.sc) | [.step](RC_Models/INDUCTORS/IND1812.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 4532 | Изд. 2014 | 32 | 4,5 × 3,2 × 3,4 | L, W и H в пределах таблицы, S 3,5 мм, T 0,5 мм |
| IND2220 | [.sc](RC_Models/INDUCTORS/IND2220.sc) | [.step](RC_Models/INDUCTORS/IND2220.step) | [ГОСТ IEC 61188-5-2-2013](https://protect.gost.ru/gost/details/77e83f93-7208-4f89-a6c6-849f44646c9d), 5650 | Изд. 2014 | 32 | 5,6 × 5 × 5,3 | L, W и H в пределах таблицы, S 4,6 мм, T 0,5 мм |

## Транзисторы

| Модель | SolidCraft | STEP | Даташит или стандарт | Ревизия или дата | Стр. | X × Y × Z, мм | Сверка |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SC70-5 | [.sc](RC_Models/TRANSISTORS/SC70-5.sc) | [.step](RC_Models/TRANSISTORS/SC70-5.step) | [onsemi 98ASB42984B](https://www.onsemi.com/pub/Collateral/419A-02.PDF) | Issue M | 1 | 2,1 × 2 × 0,95 | корпус 2,00 × 1,25 мм, размах 2,10 мм, шаг 0,65 мм |
| SC82AB | [.sc](RC_Models/TRANSISTORS/SC82AB.sc) | [.step](RC_Models/TRANSISTORS/SC82AB.step) | [onsemi 98ARB18939C](https://www.onsemi.com/pub/Collateral/419C-02.PDF) | Issue F | 1 | 2,1 × 2 × 0,95 | корпус 2,00 × 1,25 мм, шаг пары 1,30 мм |
| SC88 | [.sc](RC_Models/TRANSISTORS/SC88.sc) | [.step](RC_Models/TRANSISTORS/SC88.step) | [onsemi 98ASB42985B](https://www.onsemi.com/pub/Collateral/419B-02.PDF) | Issue Z | 1 | 2,1 × 2 × 0,95 | корпус 2,00 × 1,25 мм, размах 2,10 мм, шаг 0,65 мм |
| SOT223 | [.sc](RC_Models/TRANSISTORS/SOT223.sc) | [.step](RC_Models/TRANSISTORS/SOT223.step) | [Diodes Incorporated SOT223](https://www.diodes.com/assets/Package-Files/SOT223.pdf) | 2017-03-06, номер не указан | 1 | 6,5 × 7 × 1,6 | корпус 6,50 × 3,50 мм, размах 7,00 мм, шаг 2,30 мм |
| SOT23-3 | [.sc](RC_Models/TRANSISTORS/SOT23-3.sc) | [.step](RC_Models/TRANSISTORS/SOT23-3.step) | CTK MMBTA06, [копия у дистрибьютора](https://static.chipdip.ru/lib/786/DOC025786677.pdf). Официальный URL не подтверждён | Не указана | 3 | 2,9 × 2,4 × 1,025 | корпус 2,90 × 1,30 мм, размах 2,40 мм, шаг сетки 0,95 мм |
| SOT23-5 | [.sc](RC_Models/TRANSISTORS/SOT23-5.sc) | [.step](RC_Models/TRANSISTORS/SOT23-5.step) | [Bourns SOT23-5](https://www.bourns.com/docs/product-datasheets/sot23-5.pdf) | Июнь 2008, номер не указан | 1 | 2,9 × 2,8 × 1,245 | корпус 2,90 × 1,60 мм, размах 2,80 мм, шаг 0,95 мм |
| SOT23-6 | [.sc](RC_Models/TRANSISTORS/SOT23-6.sc) | [.step](RC_Models/TRANSISTORS/SOT23-6.step) | [TECH PUBLIC TPM6321S6](https://www.techpublic.com/storage/pdf/20250808/qRdOUOieaioKggGc.pdf), архивная версия на сайте не подтверждена | Не указана | 3 | 2,92 × 2,8 × 1,15 | корпус 2,92 × 1,60 мм, размах 2,80 мм, шаг 0,95 мм. На проверенной странице размеры совпадают с архивом |
| SOT323 | [.sc](RC_Models/TRANSISTORS/SOT323.sc) | [.step](RC_Models/TRANSISTORS/SOT323.step) | [onsemi 98ASB42819B](https://www.onsemi.com/pub/Collateral/419.PDF) | Issue R | 1 | 2,1 × 2 × 0,9 | корпус 2,00 × 1,24 мм, размах 2,10 мм, шаг сетки 0,65 мм |
| SOT89 | [.sc](RC_Models/TRANSISTORS/SOT89.sc) | [.step](RC_Models/TRANSISTORS/SOT89.step) | [Diodes Incorporated SOT89](https://www.diodes.com/assets/Package-Files/SOT89.pdf) | 2026-01-16, номер не указан | 1 | 4,5 × 4,1 × 1,5 | корпус 4,50 × 2,50 мм, размах 4,10 мм, шаг 1,50 мм |
| TO220-3 | [.sc](RC_Models/TRANSISTORS/TO220-3.sc) | [.step](RC_Models/TRANSISTORS/TO220-3.step) | [onsemi 98ASB42148B](https://www.onsemi.com/pub/Collateral/221A.PDF) | Issue AL | 1 | 10,1 × 4,45 × 28,61 | D 10,10, A 4,45, E 15,12 и L 13,49 мм, шаг 2,54 мм |
| TO252-DPAK | [.sc](RC_Models/TRANSISTORS/TO252-DPAK.sc) | [.step](RC_Models/TRANSISTORS/TO252-DPAK.step) | [Diodes Incorporated TO252 (DPAK)](https://www.diodes.com/assets/Package-Files/TO252-DPAK.pdf) | 2022-05-10, номер не указан | 1 | 6,58 × 9,91 × 2,29 | E 6,58, H 9,91 и A 2,29 мм, шаг сетки 2,286 мм |
| TO263AB | [.sc](RC_Models/TRANSISTORS/TO263AB.sc) | [.step](RC_Models/TRANSISTORS/TO263AB.step) | [Diodes Incorporated TO263AB (D2PAK)](https://www.diodes.com/assets/Package-Files/TO263AB-Standard.pdf) | 2018-10-30, номер не указан | 1 | 10,16 × 15,24 × 4,445 | E 10,16, H 15,24 и A 4,445 мм, шаг сетки 2,54 мм |
| TO92 | [.sc](RC_Models/TRANSISTORS/TO92.sc) | [.step](RC_Models/TRANSISTORS/TO92.step) | [onsemi 98ASB42022B](https://www.onsemi.com/pub/Collateral/29-11.PDF) | Issue AM | 1 | 4,8 × 3,7 × 17,55 | корпус 4,80 × 3,70 × 4,85 мм, длина выводов 12,70 мм, шаг 1,27 мм |

## Микросхемы

| Модель | SolidCraft | STEP | Даташит или стандарт | Ревизия или дата | Стр. | X × Y × Z, мм | Сверка |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MICRO8 | [.sc](RC_Models/IC/MICRO8.sc) | [.step](RC_Models/IC/MICRO8.step) | [onsemi 98ASB14087C](https://www.onsemi.com/pub/Collateral/846A-02.PDF) | Issue K | 1 | 4,9 × 3 × 1,05 | корпус 3,00 × 3,00 мм, размах 4,90 мм, шаг 0,65 мм |
| PDIP14 | [.sc](RC_Models/IC/PDIP14.sc) | [.step](RC_Models/IC/PDIP14.step) | [onsemi 98ASB42428B](https://www.onsemi.com/pub/Collateral/646-06.PDF) | Issue S | 1 | 7,9 × 19,18 × 7,5 | корпус 19,18 × 6,60 мм, шаг 2,54 мм |
| PDIP16 | [.sc](RC_Models/IC/PDIP16.sc) | [.step](RC_Models/IC/PDIP16.step) | [onsemi 98ASB42431B](https://www.onsemi.com/pub/Collateral/648-08.PDF) | Issue V | 1 | 7,9 × 19,6 × 7,5 | корпус 19,60 × 6,60 мм, шаг 2,54 мм |
| PDIP20 | [.sc](RC_Models/IC/PDIP20.sc) | [.step](RC_Models/IC/PDIP20.step) | [onsemi 98ASB42469B](https://www.onsemi.com/pub/Collateral/738-03.PDF) | Issue E | 1 | 7,9 × 26,41 × 7,5 | корпус 26,41 × 6,35 мм, высота над плоскостью 4,20 мм, шаг 2,54 мм |
| PDIP8 | [.sc](RC_Models/IC/PDIP8.sc) | [.step](RC_Models/IC/PDIP8.step) | [onsemi 98ASB42420B](https://www.onsemi.com/pub/Collateral/626-05.PDF) | Issue P | 1 | 7,9 × 9,59 × 7,5 | корпус 9,59 × 6,60 мм, шаг 2,54 мм |
| SOIC14-LESS13 | [.sc](RC_Models/IC/SOIC14-LESS13.sc) | [.step](RC_Models/IC/SOIC14-LESS13.step) | [onsemi 98AON25752D](https://www.onsemi.com/pub/Collateral/751AN.PDF) | Issue A | 1 | 8,655 × 6 × 1,55 | корпус 8,655 × 3,90 мм, шаг 1,27 мм, вывод 13 отсутствует |
| SOIC16WB | [.sc](RC_Models/IC/SOIC16WB.sc) | [.step](RC_Models/IC/SOIC16WB.step) | [onsemi 98ASB42567B](https://www.onsemi.com/pub/Collateral/751G.PDF) | Issue E | 1 | 10,3 × 10,3 × 2,5 | корпус 10,30 × 7,50 мм, размах 10,30 мм, шаг 1,27 мм |
| SOIC20WB | [.sc](RC_Models/IC/SOIC20WB.sc) | [.step](RC_Models/IC/SOIC20WB.step) | [onsemi 98ASB42343B](https://www.onsemi.com/pub/Collateral/751D-05.PDF) | Issue H | 1 | 10,3 × 12,8 × 2,5 | корпус 12,80 × 7,50 мм, размах 10,30 мм, шаг 1,27 мм |
| SOIC24WB | [.sc](RC_Models/IC/SOIC24WB.sc) | [.step](RC_Models/IC/SOIC24WB.step) | [onsemi 98ASB42344B](https://www.onsemi.com/pub/Collateral/751E-04.PDF) | Issue F | 1 | 10,3 × 15,4 × 2,5 | корпус 15,40 × 7,50 мм, размах 10,30 мм, шаг 1,27 мм |
| SOIC28WB | [.sc](RC_Models/IC/SOIC28WB.sc) | [.step](RC_Models/IC/SOIC28WB.step) | [onsemi 98ASB42345B](https://www.onsemi.com/pub/Collateral/751F.PDF) | Issue J | 1 | 10,3 × 17,93 × 2,5 | корпус 17,925 × 7,50 мм, размах 10,30 мм, шаг 1,27 мм |
| SOIC8 | [.sc](RC_Models/IC/SOIC8.sc) | [.step](RC_Models/IC/SOIC8.step) | [onsemi 98AON34918E](https://www.onsemi.com/pub/Collateral/751AZ.PDF) | Issue B | 1 | 4,9 × 6 × 1,75 | корпус 4,90 × 3,90 мм, размах 6,00 мм, шаг 1,27 мм |
| TSSOP14 | [.sc](RC_Models/IC/TSSOP14.sc) | [.step](RC_Models/IC/TSSOP14.step) | [onsemi 98ASH70246A](https://www.onsemi.com/pub/Collateral/948G.PDF) | Issue D | 1 | 6,4 × 5 × 1,05 | корпус 5,00 × 4,40 мм, размах 6,40 мм, шаг 0,65 мм |
| TSSOP16WB | [.sc](RC_Models/IC/TSSOP16WB.sc) | [.step](RC_Models/IC/TSSOP16WB.step) | [onsemi 98ASH70247A](https://www.onsemi.com/pub/Collateral/948F.PDF) | Issue B | 1 | 6,4 × 5 × 1,05 | корпус 5,00 × 4,40 мм, размах 6,40 мм, шаг 0,65 мм |
| TSSOP24 | [.sc](RC_Models/IC/TSSOP24.sc) | [.step](RC_Models/IC/TSSOP24.step) | [onsemi 98ASH70248A](https://www.onsemi.com/pub/Collateral/948H-01.PDF) | Issue B | 1 | 6,4 × 7,8 × 1,05 | корпус 7,80 × 4,40 мм, размах 6,40 мм, шаг 0,65 мм |
| TSSOP8 | [.sc](RC_Models/IC/TSSOP8.sc) | [.step](RC_Models/IC/TSSOP8.step) | [onsemi 98AON00697D](https://www.onsemi.com/pub/Collateral/948S.PDF) | Issue D | 1 | 6,4 × 3 × 1 | корпус 3,00 × 4,40 мм, размах 6,40 мм, шаг 0,65 мм |

## Разъёмы

| Модель | SolidCraft | STEP | Даташит или стандарт | Ревизия или дата | Стр. | X × Y × Z, мм | Сверка |
| --- | --- | --- | --- | --- | --- | --- | --- |
| USB_C_SMD | [.sc](RC_Models/CONNECTORS/USB_C_SMD.sc) | [.step](RC_Models/CONNECTORS/USB_C_SMD.step) | [Чертёж RUICHI USB3.1 TYPE-C 16PF-026](https://ruichi.ru/media/feed/drawings/d9/d9ca8b986a49956b0d344e28d71058d0.webp), артикул 107841 | Номер и дата не указаны | 1 | 11,70 × 7,70 × 3,93 | Корпус 8,94 × 7,35 × 3,23 мм. 16 сопрягаемых контактов, 12 выводов на плату. Шаг сетки контактов 0,50 мм, шаг установочных штифтов 5,75 мм |

Для `USB_C_SMD` высота 3,93 мм включает выступ штифтов на 0,70 мм ниже плоскости платы. Высота 3,23 мм взята с габаритного чертежа. В текстовой карточке RUICHI отдельно указано 2,76 мм без пояснения точки измерения. [Карточка RUICHI](https://ruichi.ru/product/usb3-1-type-c-16pf-026/)

Выводы по возрастанию X: `A1/B12`, `A4/B9`, `B8`, `A5`, `B7`, `A6`, `A7`, `B6`, `A8`, `B5`, `B4/A9`, `B1/A12`. Внутренняя разводка опущена. Изгибы выводов и мелкие элементы корпуса упрощены. Диаметр штифтов 0,50 мм принят для отверстий платы Ø0,65 мм.

## Диоды

| Модель | SolidCraft | STEP | Даташит или стандарт | Ревизия или дата | Стр. | X × Y × Z, мм | Сверка |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DO214AA | [.sc](RC_Models/DIODS/DO214AA.sc) | [.step](RC_Models/DIODS/DO214AA.step) | [onsemi 98ASB42669B](https://www.onsemi.com/pub/Collateral/403A-03.PDF) | Issue J | 1 | 5,44 × 3,56 × 2,303 | HE 5,44, D 3,56 и A 2,303 мм в допусках |
| DO214AB | [.sc](RC_Models/DIODS/DO214AB.sc) | [.step](RC_Models/DIODS/DO214AB.step) | [onsemi 98ASB42668B](https://www.onsemi.com/pub/Collateral/403-03.PDF) | Issue F | 1 | 7,94 × 5,84 × 2,133 | HE 7,94, D 5,84 и A 2,133 мм в допусках |
| DO41 | [.sc](RC_Models/DIODS/DO41.sc) | [.step](RC_Models/DIODS/DO41.step) | [onsemi 98ASB42045B](https://www.onsemi.com/pub/Collateral/59-10.PDF) | Issue U | 1 | 55,45 × 2,356 × 2,356 | корпус 4,65 × Ø2,35 мм, осевые выводы по 25,40 мм |
| SOD123 | [.sc](RC_Models/DIODS/SOD123.sc) | [.step](RC_Models/DIODS/SOD123.step) | [onsemi 98ASB42927B](https://www.onsemi.com/pub/Collateral/425-04.PDF) | Issue H | 1 | 3,68 × 1,6 × 1,173 | корпус 2,69 × 1,60 мм, размах 3,68 мм |
| SOD323 | [.sc](RC_Models/DIODS/SOD323.sc) | [.step](RC_Models/DIODS/SOD323.step) | [onsemi 98ASB17533C](https://www.onsemi.com/pub/Collateral/477.PDF) | Issue L | 1 | 2,5 × 1,25 × 0,903 | корпус 1,70 × 1,25 мм, размах 2,50 мм |
| SOD523 | [.sc](RC_Models/DIODS/SOD523.sc) | [.step](RC_Models/DIODS/SOD523.step) | [onsemi 98AON11524D](https://www.onsemi.com/pub/Collateral/502.PDF) | Issue G | 1 | 1,6 × 0,8 × 0,603 | корпус 1,20 × 0,80 мм, размах 1,60 мм |

## Светодиоды

| Модель | SolidCraft | STEP | Даташит или стандарт | Ревизия или дата | Стр. | X × Y × Z, мм | Сверка |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LED0201 | [.sc](RC_Models/LEDS/LED0201.sc) | [.step](RC_Models/LEDS/LED0201.step) | [Kingbright APG0603VBC-A1-5MAV](https://www.kingbrightusa.com/images/catalog/spec/APG0603VBC-A1-5MAV.pdf) | V.3B | 1 | 0,65 × 0,35 × 0,2 | габариты в пределах чертежа |
| LED0402 | [.sc](RC_Models/LEDS/LED0402.sc) | [.step](RC_Models/LEDS/LED0402.step) | [Kingbright APG1005SYC-T](https://www.kingbrightusa.com/images/catalog/spec/APG1005SYC-T.pdf) | V.11B | 1 | 1 × 0,5 × 0,2 | габариты в пределах чертежа |
| LED0603 | [.sc](RC_Models/LEDS/LED0603.sc) | [.step](RC_Models/LEDS/LED0603.step) | [Kingbright APT1608SRCPRV](https://www.kingbrightusa.com/images/catalog/spec/APT1608SRCPRV.pdf) | V.19A | 1 | 1,6 × 0,8 × 0,75 | габариты в пределах чертежа |
| LED0805 | [.sc](RC_Models/LEDS/LED0805.sc) | [.step](RC_Models/LEDS/LED0805.step) | [Kingbright APT2012SRCPRV](https://www.kingbrightusa.com/images/catalog/spec/APT2012SRCPRV.pdf) | V.19A | 1 | 2 × 1,25 × 0,75 | габариты в пределах чертежа |
| LED1206 | [.sc](RC_Models/LEDS/LED1206.sc) | [.step](RC_Models/LEDS/LED1206.step) | [Kingbright APT3216SRCPRV](https://www.kingbrightusa.com/images/catalog/SPEC/APT3216SRCPRV.pdf) | V.13A | 1 | 3,2 × 1,6 × 0,75 | габариты в пределах чертежа |
| LED1411 | [.sc](RC_Models/LEDS/LED1411.sc) | [.step](RC_Models/LEDS/LED1411.step) | [Kingbright AA3528SECT-J4-AMT](https://www.kingbrightusa.com/images/catalog/SPEC/AA3528SECT-J4-AMT.pdf) | V.1A | 1 | 3,5 × 2,8 × 1,9 | габариты в пределах чертежа |
| LEDBI1208 | [.sc](RC_Models/LEDS/LEDBI1208.sc) | [.step](RC_Models/LEDS/LEDBI1208.step) | [Kingbright APBDA3020SURKCGKC-GX](https://www.kingbrightusa.com/images/catalog/spec/APBDA3020SURKCGKC-GX.pdf) | V.14A | 1 | 3 × 2 × 2,8 | габариты в пределах чертежа |
| LEDP0606-XQE | [.sc](RC_Models/LEDS/LEDP0606-XQE.sc) | [.step](RC_Models/LEDS/LEDP0606-XQE.step) | [Cree LED CLD-DS83](https://assets.cree-led.com/a/ds/x/XLamp-XQE.pdf) | Rev 22B | 113 | 1,6 × 1,6 × 1,6 | габариты в пределах чертежа, High Density 1,60 мм |
| LEDP1114 | [.sc](RC_Models/LEDS/LEDP1114.sc) | [.step](RC_Models/LEDS/LEDP1114.step) | [Cree LED CLJ-DS8](https://assets.cree-led.com/a/ds/j/JSeries-2835.pdf) | Rev 4 | 23 | 3,5 × 2,8 × 0,7 | габариты в пределах чертежа |
| LEDP1212 | [.sc](RC_Models/LEDS/LEDP1212.sc) | [.step](RC_Models/LEDS/LEDP1212.step) | [Cree LED CLJ-DS7](https://assets.cree-led.com/a/ds/j/JSeries-3030.pdf) | Rev 7B | 32 | 3 × 3 × 0,52 | габариты в пределах чертежа |
| LEDP1414-XHP352 | [.sc](RC_Models/LEDS/LEDP1414-XHP352.sc) | [.step](RC_Models/LEDS/LEDP1414-XHP352.step) | [Cree LED CLD-DS199](https://downloads.cree-led.com/files/ds/x/XLamp-XHP35.2.pdf) | Rev 14 | 41 | 3,45 × 3,45 × 2,65 | габариты в пределах чертежа, High Density |
| LEDP1414-XPE2 | [.sc](RC_Models/LEDS/LEDP1414-XPE2.sc) | [.step](RC_Models/LEDS/LEDP1414-XPE2.step) | [Cree LED CLD-DS56](https://assets.cree-led.com/a/ds/x/XLamp-XPE2.pdf) | Rev 25B | 38 | 3,45 × 3,45 × 2,26 | габариты в пределах чертежа, базовый вариант высотой 2,26 мм |
| LEDP1414-XPG2 | [.sc](RC_Models/LEDS/LEDP1414-XPG2.sc) | [.step](RC_Models/LEDS/LEDP1414-XPG2.step) | [Cree LED CLD-DS51](https://downloads.cree-led.com/files/ds/x/XLamp-XPG2.pdf) | Rev 24B | 35 | 3,45 × 3,45 × 2,26 | габариты в пределах чертежа, H 2,26 при 2,30 ± 0,13 мм |
| LEDP1414-XPG3 | [.sc](RC_Models/LEDS/LEDP1414-XPG3.sc) | [.step](RC_Models/LEDS/LEDP1414-XPG3.step) | [Cree LED CLD-DS139](https://assets.cree-led.com/a/ds/x/XLamp-XPG3.pdf) | Rev 21B | 44 | 3,45 × 3,45 × 2,26 | габариты в пределах чертежа |
| LEDP1414-XPL | [.sc](RC_Models/LEDS/LEDP1414-XPL.sc) | [.step](RC_Models/LEDS/LEDP1414-XPL.step) | [Cree LED CLD-DS97](https://assets.cree-led.com/a/ds/x/XLamp-XPL.pdf) | Rev 14C | 28 | 3,45 × 3,45 × 2,68 | габариты в пределах чертежа, High Density |
| LEDP2020 | [.sc](RC_Models/LEDS/LEDP2020.sc) | [.step](RC_Models/LEDS/LEDP2020.step) | [Cree LED CLJ-DS24](https://assets.cree-led.com/a/ds/j/J-Series-5050.pdf) | Rev 10 | 81 | 5 × 5,18 × 0,7 | габариты в пределах чертежа, Round LES |
| LEDP2020-XHP503 | [.sc](RC_Models/LEDS/LEDP2020-XHP503.sc) | [.step](RC_Models/LEDS/LEDP2020-XHP503.step) | [Cree LED CLD-DS265](https://assets.cree-led.com/a/ds/x/XLamp-XHP50.3.pdf) | Rev 9 | 43 | 5 × 5 × 3,59 | габариты в пределах чертежа, High Density |
| LEDP2020-XML2 | [.sc](RC_Models/LEDS/LEDP2020-XML2.sc) | [.step](RC_Models/LEDS/LEDP2020-XML2.step) | [Cree LED CLD-DS93](https://assets.cree-led.com/a/ds/x/XLamp-XML2-EZW.pdf) | Rev 8A | 21 | 5 × 5 × 3,02 | габариты в пределах чертежа, EasyWhite, CLD-DS93 |
| LEDP2212 | [.sc](RC_Models/LEDS/LEDP2212.sc) | [.step](RC_Models/LEDS/LEDP2212.step) | [Cree LED CLJ-DS30](https://assets.cree-led.com/a/ds/j/JSeries-5630.pdf) | Rev 5B | 27 | 5,6 × 3 × 0,65 | габариты в пределах чертежа |
| LEDP2828 | [.sc](RC_Models/LEDS/LEDP2828.sc) | [.step](RC_Models/LEDS/LEDP2828.step) | [Cree LED CLJ-DS72](https://downloads.cree-led.com/files/ds/j/J-Series-JU7070B.pdf) | Rev 4A | 27 | 7 × 7 × 0,8 | габариты в пределах чертежа |
| LEDP2828-XHP703 | [.sc](RC_Models/LEDS/LEDP2828-XHP703.sc) | [.step](RC_Models/LEDS/LEDP2828-XHP703.step) | [Cree LED CLD-DS266](https://assets.cree-led.com/a/ds/x/XLamp-XHP70.3.pdf) | Rev 11A | 38 | 7 × 7 × 4,49 | габариты в пределах чертежа, High Density |
| LEDRGB1206 | [.sc](RC_Models/LEDS/LEDRGB1206.sc) | [.step](RC_Models/LEDS/LEDRGB1206.step) | [Kingbright APTF3216QBDZGSURKC](https://www.kingbrightusa.com/images/catalog/spec/APTF3216QBDZGSURKC.pdf) | V.3 | 1 | 3,2 × 1,6 × 0,75 | габариты в пределах чертежа |
| LEDRGB1411 | [.sc](RC_Models/LEDS/LEDRGB1411.sc) | [.step](RC_Models/LEDS/LEDRGB1411.step) | [Kingbright AAA3528RGBS-K11-C8CC](https://www.kingbrightusa.com/images/catalog/spec/AAA3528RGBS-K11-C8CC.pdf) | V.5B | 1 | 3,5 × 2,8 × 1,9 | габариты в пределах чертежа |
| LEDRGB2020 | [.sc](RC_Models/LEDS/LEDRGB2020.sc) | [.step](RC_Models/LEDS/LEDRGB2020.step) | [Kingbright AAAF5050-MC-K12](https://www.kingbrightusa.com/images/catalog/spec/AAAF5050-MC-K12.pdf) | V.4B | 1 | 5,4 × 5 × 1,6 | габариты в пределах чертежа, 5,40 мм по внешнему контуру, 5,00 мм по корпусу |
| LEDS1204 | [.sc](RC_Models/LEDS/LEDS1204.sc) | [.step](RC_Models/LEDS/LEDS1204.step) | [Kingbright APBA3210SURKCGKC-F01](https://www.kingbrightusa.com/images/catalog/spec/APBA3210SURKCGKC-F01.pdf) | V.4 | 1 | 3,2 × 1 × 1,5 | габариты в пределах чертежа |
