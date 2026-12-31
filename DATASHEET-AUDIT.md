# Проверка права на публикацию даташитов

Проверены 122 локальных PDF из `Obsolete/` и `RC_Models/datasheet/`. По SHA-256 это 61 уникальный документ, каждый в двух одинаковых копиях. В `Verification/` PDF не обнаружены. Для каждого документа проверены текст, сведения об издателе и доступные условия распространения. Чертежи без извлекаемого текста просмотрены отдельно.

**Разрешение на выкладывание полной копии в публичный GitHub-репозиторий не подтверждено ни для одного PDF.** В Git остаются ссылки на источники и сведения о документах. PDF остаются в локальном архиве. CC0 проекта относится к моделям.

## Условия издателей

- **onsemi.** Условия сайта ограничивают копирование и передачу материалов. Публичная копия даташита в проекте в указанные исключения не входит. [Terms of Use](https://www.onsemi.com/terms-of-use)
- **Diodes Incorporated.** Условия, прямо относящиеся к даташитам, требуют предварительного письменного разрешения на распространение за пределами организации. Для учебных заведений предусмотрено исключение для использования на занятиях. Общие условия сайта дают ограниченные разрешения для отдельных сценариев. Для публикации этих даташитов проекту следует опираться на специальное правило. [Copyright](https://www.diodes.com/about/company/terms-and-conditions/copyright) · [Website Terms of Use](https://www.diodes.com/about/company/terms-and-conditions/website-terms-of-use)
- **Kingbright.** В девяти локальных PDF прямо указано требование разрешения на воспроизведение или передачу. Для двух оставшихся открытая лицензия не обнаружена. [Пример условий в даташите Kingbright](https://www.kingbright.com/attachments/file/psearch/000/00/00/KPL-3015CGCK%28Ver.20B%29.pdf#page=4)
- **Cree LED.** В документах указано авторское право Cree LED. Публично доступное разрешение на размещение полных копий не подтверждено. [Cree LED](https://www.cree-led.com/)
- **Bourns, Dongguan Tongke, TECH PUBLIC и RUI CHI.** В проверенных PDF и доступных материалах издателей разрешение на размещение копии в проекте не подтверждено. [Bourns](https://www.bourns.com/legal/disclaimers-terms-and-policies) · [Dongguan Tongke](https://www.ctksemi.com/) · [Даташит TECH PUBLIC](https://www.techpublic.com/storage/pdf/20250808/qRdOUOieaioKggGc.pdf)
- **ГОСТ IEC 61188-5-2-2013.** На странице 3 PDF есть уведомление Стандартинформа о воспроизведении и распространении в качестве официального издания. Порядок официального издания и распространения регулируется отдельно. Разрешение на размещение этой копии в репозитории не подтверждено. [Статья 30 закона № 162-ФЗ](https://www.consultant.ru/document/cons_doc_LAW_181810/2d2c2e8cd2e20c143e7d19a991dba5b3328c1f2a/) · [Условия IEC](https://webstore.iec.ch/en/copyright)

## Реестр PDF

Названия и ревизии в таблице относятся к архивным PDF. Для каталога моделей связь между конкретным PDF и геометрией следует подтвердить отдельно.

| Файл в архиве | Издатель | Документ | Основание для решения |
| --- | --- | --- | --- |
| `DO214AA.pdf` | onsemi | 98ASB42669B, Issue J | Ограничения в условиях onsemi |
| `DO214AB.pdf` | onsemi | 98ASB42668B, Issue F | Ограничения в условиях onsemi |
| `DO41.pdf` | onsemi | 98ASB42045B, Issue U | Ограничения в условиях onsemi |
| `LED0201.pdf` | Kingbright | APG0603VBC-A1-5MAV(Ver.3B) | Требуется разрешение, стр. 5 |
| `LED0402.pdf` | Kingbright | APG1005SYC-T(Ver.11B) | Требуется разрешение, стр. 4 |
| `LED0603.pdf` | Kingbright | APT1608SRCPRV(Ver.19A) | Требуется разрешение, стр. 4 |
| `LED0805.pdf` | Kingbright | APT2012SRCPRV(Ver.19A) | Требуется разрешение, стр. 4 |
| `LED1206.pdf` | Kingbright | APT3216SRCPRV(Ver.13A) | Требуется разрешение, стр. 4 |
| `LED1411.pdf` | Kingbright | AA3528SECT-J4-AMT(Ver.1A) | Требуется разрешение, стр. 5 |
| `LEDBI1208.pdf` | Kingbright | APBDA3020SURKCGKC-GX(Ver.14A) | Требуется разрешение, стр. 4 |
| `LEDP0606-XQE.pdf` | Cree LED | XLamp XQ-E LED Data sheet, CLD-DS83 Rev 22B | Уведомление ©, разрешение не подтверждено |
| `LEDP1114.pdf` | Cree LED | Cree Venture J Series 2835 LED Data Sheet | Уведомление ©, разрешение не подтверждено |
| `LEDP1212.pdf` | Cree LED | J Series 3030 LED Data Sheet | Уведомление ©, разрешение не подтверждено |
| `LEDP1414-XHP352.pdf` | Cree LED | XLamp XHP35.2 LED Data Sheet, CLD-DS199 Rev 14 | Уведомление ©, разрешение не подтверждено |
| `LEDP1414-XPE2.pdf` | Cree LED | XLamp XP-E2 LED Data sheet, CLD-DS56 Rev 25B | Уведомление ©, разрешение не подтверждено |
| `LEDP1414-XPG2.pdf` | Cree LED | XLamp XP-G2 LED Data Sheet, CLD-DS51 Rev 24B | Уведомление ©, разрешение не подтверждено |
| `LEDP1414-XPG3.pdf` | Cree LED | XLamp XP-G3 LED Data Sheet, CLD-DS139 Rev 21B | Уведомление ©, разрешение не подтверждено |
| `LEDP1414-XPL.pdf` | Cree LED | XLamp XP-L LED Data Sheet, CLD-DS97 Rev 14C | Уведомление ©, разрешение не подтверждено |
| `LEDP2020-XHP503.pdf` | Cree LED | XLamp XHP50.3 LED Data Sheet, CLD-DS265 Rev 9 | Уведомление ©, разрешение не подтверждено |
| `LEDP2020-XML2.pdf` | Cree LED | XLamp XM-L2 EasyWhite LED Data Sheet, CLD-DS93 Rev 8A | Уведомление ©, разрешение не подтверждено |
| `LEDP2020.pdf` | Cree LED | J Series 5050 6-V, 9-V, 24‑V, 30-V & 36‑V LEDs Data Sheet | Уведомление ©, разрешение не подтверждено |
| `LEDP2212.pdf` | Cree LED | J Series 5630 LED Data Sheet | Уведомление ©, разрешение не подтверждено |
| `LEDP2828-XHP703.pdf` | Cree LED | XLamp XHP70.3 LED Data Sheet, CLD-DS266 Rev 11A | Уведомление ©, разрешение не подтверждено |
| `LEDP2828.pdf` | Cree LED | J Series 7070B K Class LEDs Data Sheet | Уведомление ©, разрешение не подтверждено |
| `LEDRGB1206.pdf` | Kingbright | APTF3216QBDZGSURKC(Ver.3) | Открытая лицензия не обнаружена |
| `LEDRGB1411.pdf` | Kingbright | AAA3528RGBS-K11-C8CC(Ver.5B) | Требуется разрешение, стр. 5 |
| `LEDRGB2020.pdf` | Kingbright | AAAF5050-MC-K12(Ver.4B) | Требуется разрешение, стр. 5 |
| `LEDS1204.pdf` | Kingbright | APBA3210SURKCGKC-F01(Ver.4) | Открытая лицензия не обнаружена |
| `MICRO8.pdf` | onsemi | 98ASB14087C, Issue K | Ограничения в условиях onsemi |
| `PDIP14.pdf` | onsemi | 98ASB42428B, Issue S | Ограничения в условиях onsemi |
| `PDIP16.pdf` | onsemi | 98ASB42431B, Issue V | Ограничения в условиях onsemi |
| `PDIP20.pdf` | onsemi | 98ASB42469B, Issue E | Ограничения в условиях onsemi |
| `PDIP8.pdf` | onsemi | 98ASB42420B, Issue P | Ограничения в условиях onsemi |
| `SC70-5.pdf` | onsemi | 98ASB42984B, Issue M | Ограничения в условиях onsemi |
| `SC82AB.pdf` | onsemi | 98ARB18939C, Issue F | Ограничения в условиях onsemi |
| `SC88.pdf` | onsemi | 98ASB42985B, Issue Z | Ограничения в условиях onsemi |
| `SOD123.pdf` | onsemi | 98ASB42927B, Issue H | Ограничения в условиях onsemi |
| `SOD323.pdf` | onsemi | 98ASB17533C, Issue L | Ограничения в условиях onsemi |
| `SOD523.pdf` | onsemi | 98AON11524D, Issue G | Ограничения в условиях onsemi |
| `SOIC14.PDF` | onsemi | 98AON25752D, Issue A | Ограничения в условиях onsemi |
| `SOIC16WB.pdf` | onsemi | 98ASB42567B, Issue E | Ограничения в условиях onsemi |
| `SOIC20WB.pdf` | onsemi | 98ASB42343B, Issue H | Ограничения в условиях onsemi |
| `SOIC24WB.pdf` | onsemi | 98ASB42344B, Issue F | Ограничения в условиях onsemi |
| `SOIC28WB.pdf` | onsemi | 98ASB42345B, Issue J | Ограничения в условиях onsemi |
| `SOIC8.PDF` | onsemi | 98AON34918E, Issue B | Ограничения в условиях onsemi |
| `SOT223.pdf` | Diodes Incorporated | SOT223 | Требуется письменное разрешение |
| `SOT323.pdf` | onsemi | 98ASB42819B, Issue R | Ограничения в условиях onsemi |
| `SOT89.pdf` | Diodes Incorporated | SOT89 | Требуется письменное разрешение |
| `SOT_23_3.pdf` | Dongguan Tongke | MMBTA06 | Разрешение не подтверждено |
| `SOT_23_5.pdf` | Bourns | [SOT23-5, June 2008](https://www.bourns.com/docs/product-datasheets/sot23-5.pdf) | Разрешение не подтверждено |
| `SOT_23_6.pdf` | TECH PUBLIC | TPM6321S6 | Разрешение не подтверждено |
| `TO220-3.pdf` | onsemi | 98ASB42148B, Issue AL | Ограничения в условиях onsemi |
| `TO252-DPAK.pdf` | Diodes Incorporated | TO252 (DPAK) | Требуется письменное разрешение |
| `TO263AB-Standard.pdf` | Diodes Incorporated | TO263AB (D2PAK) | Требуется письменное разрешение |
| `TO92.pdf` | onsemi | 98ASB42022B, Issue AM | Ограничения в условиях onsemi |
| `TSSOP14.pdf` | onsemi | 98ASH70246A, Issue D | Ограничения в условиях onsemi |
| `TSSOP16WB.pdf` | onsemi | 98ASH70247A, Issue B | Ограничения в условиях onsemi |
| `TSSOP24.pdf` | onsemi | 98ASH70248A, Issue B | Ограничения в условиях onsemi |
| `TSSOP8.pdf` | onsemi | 98AON00697D, Issue D | Ограничения в условиях onsemi |
| `type_c.pdf` | RUI CHI | ALT-16p type-cF-069, A/0, 2016-04-06 | Разрешение не подтверждено |
| `ГОСТ IЕС 61188-5-2-2013.pdf` | Стандартинформ | ГОСТ IEC 61188-5-2-2013, издание 2014 г. | Уведомление издателя, стр. 3 |

## Чертёж USB Type-C

Архивный чертёж RUI CHI ALT-16p type-cF-069, ревизия A/0, от 2016-04-06, указывает общую ширину 11,44 мм. Эта ширина использовалась в предыдущей версии модели. В чертеже, который сейчас доступен на сайте RUICHI для того же артикула, указано 11,70 ± 0,20 мм. Текущая модель обновлена по опубликованному чертежу. Ссылка на архивную ревизию A/0 пока не подтверждена. [Чертёж на сайте RUICHI](https://ruichi.ru/media/feed/drawings/d9/d9ca8b986a49956b0d344e28d71058d0.webp)
