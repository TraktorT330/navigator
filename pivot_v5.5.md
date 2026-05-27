# getdatamodel_v2

Упрощенный контракт `dashboard/getDataModel` для сводной таблицы Navigator.

Главная идея `getdatamodel_v2`: frontend всегда отправляет полный `pivot` state, а backend возвращает готовую pivot-модель текущей страницы: `schema + axes + cells + limits`. Frontend не строит totals, не пересчитывает неаддитивные меры и не пересортировывает pivot сам.

## 1. Поля примера

Пример сводной:

```text
rows:    city -> ggroup
columns: month_ru -> good -> measure

                                  мар / Basketball Jersey            Total мар
city    ggroup      sales   plan   plan_fact_non_additive_metric     sales   plan   plan_fact_non_additive_metric
------  ---------   -----   ----   -----------------------------     -----   ----   -----------------------------
+ Zagreb             203    258                            0.79       570    700                            0.81
- Berlin              90    100                            0.90       210    240                            0.88
  Apparel              50     60                            0.83       120    140                            0.86
  Footwear             40     40                            1.00        90    100                            0.90
Total                 293    358                            0.82       780    940                            0.83
```

Поля:

| Роль | field | fieldId string |
| --- | --- | ---: |
| row[0] | `city` | `"3000015804"` |
| row[1] | `ggroup` | `"3000015799"` |
| column[0] | `month_ru` | `"3000015800"` |
| column[1] | `good` | `"3000015796"` |
| measure | `sales` | `"3000015797"` |
| measure | `plan` | `"3000015806"` |
| measure | `plan_fact_non_additive_metric` | `"3000016080"` |
| hidden CF-measure | `sales_gt_3300` | `"3000016090"` |
| sortOnly | `month_num` | `"3000015803"` |
| sortOnly | `good_priority` | `"3000015802"` |
| sortOnly | `city_priority` | `"3000015805"` |

Правило ссылок на поля:

```text
В request:
  fieldId = источник истины для backend;
  field   = читаемость/debug в HAR/logs.

В response:
  backend возвращает field только как читаемое имя/debug;
  lookup по dictionaries идет через строковый fieldId;
  axes.*.fields содержит строковые fieldId уровней оси в правильном порядке;
  dictionaries использует fieldId как ключ object.
  fieldId в контракте всегда строка, поэтому frontend ищет dictionaries[fieldId].
```

## 2. Request

Frontend отправляет один и тот же shape request для загрузки, pagination, expand/collapse, сортировок и conditional formatting. Backend не должен восстанавливать недостающие части `pivot` из сессии, cache или предыдущего request.

```jsonc
POST dashboard/getDataModel
{
  // id DataModel/виджета Navigator.
  "dataModelId": "3000000737",

  "query": {
    // Новый формат. Старый records[] не возвращается.
    "resultFormat": "getdatamodel_v2",

    "pivot": {
      // Row axis: city -> ggroup.
      "rows": [
        {"fieldId": "3000015804", "field": "city"},
        {"fieldId": "3000015799", "field": "ggroup"}
      ],

      // Column axis: month_ru -> good.
      "columns": [
        {"fieldId": "3000015800", "field": "month_ru"},
        {"fieldId": "3000015796", "field": "good"}
      ],

      // Measures.
      // visible=true или отсутствие visible означает: мера отображается в pivot.
      // visible=false означает: мера нужна backend-у только как hidden CF-measure,
      // например для conditional formatting, но не должна создавать visual column/row item.
    
      "measures": [
        {"fieldId": "3000015797", "field": "sales", "aggregateFunc": "sum", "visible": true},
        {"fieldId": "3000015806", "field": "plan", "aggregateFunc": "sum", "visible": true},
        {
          "fieldId": "3000016080",
          "field": "plan_fact_non_additive_metric",
          "aggregateFunc": "formula",
          "formula": "SUM(sales) / NULLIF(SUM(plan), 0)",
          "nonAdditive": true,
          "visible": true
        },
        {
          "fieldId": "3000016090",
          "field": "sales_gt_3300",
          "aggregateFunc": "formula",
          "formula": "IF SUM([sales]) > 33 THEN 1 ELSE NULL END",
          "nonAdditive": true,
          "visible": false,
          "usage": "conditionalFormatting"
        }
      ],

      // Где визуально вставить служебный уровень __measure__.
      // axis может быть "columns" или "rows".
      "measurePlacement": {
        // В этом примере меры находятся на column axis.
        // Тогда __measure__ появится в response в axes.columns.fields после fieldId уровней измерений.
        "axis": "columns",  
        "position": 2  // позиция 2 означает- вставить __measure__ после двух полей в списке columns
      },

      // Member sort: сортировка значений измерений.
      // fieldId = поле, members которого сортируем.
      // sortByFieldId = поле, по значениям которого сортируем members из fieldId.
      // direction относится к sortByFieldId.
      // Если sortByFieldId равен fieldId, сортируем поле fieldId по самому себе.
      // Пример: month_ru сортируется не по тексту, а по month_num.
      // При direction="asc":  янв(1), фев(2), мар(3).
      // При direction="desc": мар(3), фев(2), янв(1).
      "memberSort": [
        // здесь поле month_ru сортируется по внешнему полю month_num
        {
          "axis": "columns",
          "fieldId": "3000015800",
          "field": "month_ru",
          "sortByFieldId": "3000015803",
          "sortByField": "month_num",
          "direction": "asc"
        },    
        // здесь поле ggroup сортируется по самому себе, а не по внешнему полю
        {
          "axis": "rows",
          "fieldId": "3000015799",
          "field": "ggroup",
          "sortByFieldId": "3000015799",
          "sortByField": "ggroup",
          "direction": "asc"
        }
      ],


      "totals": {
        "rows": [
          {"level": 0, "position": "bottom"},
          {"level": 1, "position": "bottom"}
        ],
       "columns": [
          {"level": 0, "position": "right"},
          {"level": 1, "position": "right"}
        ]
      },

      // rowMode="tree" — иерархический вид строк с expand/collapse.
      // rowMode="flat" — плоский вид строк: все row fields сразу показаны отдельными колонками, раскрытия нет.
      "rowMode": "tree",

      "expand": {
        "openPaths": [],
        "collapsedPaths": [],
        "defaultRowLevels": 1,
        "defaultColumnLevels": 2
      },
      
      // Если пагинация выключена, frontend не отправляет блок pagination.
      // Тогда backend применяет default maxRowsTotal=100000.
      "pagination": {
        "enabled": true,
        "pageIndex": 0,
        // Размер страницы выбирается в UI. Разрешены только 20, 50, 100, 200, 500.
        "pageSize": 500
      },

      // Optional. По умолчанию missingPolicy не отправляется, и frontend использует renderAs="".
      // Если нужен свой placeholder для отсутствующих ячеек, frontend отправляет renderAs.
      "missingPolicy": {
        "renderAs": "--"
      },

      // Опционально: conditional formatting ячеек.
      // target = какую меру красим.
      // condition.measureFieldId = по какой мере проверяем условие.
      // condition measure может быть visible measure или hidden CF-measure.
      // В этом примере sales красится по диапазонам hidden CF-measure sales_gt_3300.
      "formatting": {
        "rules": [
          {
            "target": {"measureFieldId": "3000015797"},
            "condition": {
              "measureFieldId": "3000016090",
              "operator": "range",
              "gte": 0,
              "lt": 1
            },
            "style": {"backgroundColor": "red"}
          },
          {
            "target": {"measureFieldId": "3000015797"},
            "condition": {
              "measureFieldId": "3000016090",
              "operator": "range",
              "gte": 1,
              "lt": 2
            },
            "style": {"backgroundColor": "green"}
          },
          {
            "target": {"measureFieldId": "3000015797"},
            "condition": {
              "measureFieldId": "3000016090",
              "operator": "gte",
              "value": 2
            },
            "style": {"backgroundColor": "blue"}
          }
        ]
      }
    }
  }
}
```

### 2.1 Что означают блоки request

| Блок | Что это | Зачем нужен frontend/backend | Где используется/пример |
| --- | --- | --- | --- |
| `pivot.rows` | Список полей, которые пользователь положил в строки pivot. Порядок массива задает иерархию строк. В примере `city -> ggroup`: сначала группируем строки по городу, внутри города по группе товара. | Frontend берет этот список из настроек виджета и отправляет backend-у полный state pivot. Backend использует `fieldId` как основной идентификатор поля DataModel, строит row-axis, группировки, итоги по строкам и visible rows с учетом expand/collapse/sort/pagination. `field` нужен только как читаемое имя поля/debug. | Пример строки: `{"fieldId": "3000015804", "field": "city"}`. `fieldId="3000015804"` говорит backend-у, какое поле DataModel использовать в группировке. В response этот же `fieldId` будет использован в `axes.rows.fields:["3000015804","3000015799"]` и как ключ словаря `dictionaries["3000015804"]`. Если backend вернет row item `memberPath:[2]`, frontend читает его так: `axes.rows.fields[0]="3000015804"`, `dictionaries["3000015804"][2]="Berlin"`, значит строка относится к городу Berlin. |
| `pivot.measures` | Список мер, которые backend должен посчитать. `visible:true` или отсутствие `visible` означает, что мера отображается в pivot. `visible:false` означает hidden measure: она считается для служебной логики, но не рисуется как колонка/строка. | Backend строит агрегаты и formula-меры. Frontend получает в response видимые меры через `measureCatalog` и `measureFieldId`: в `axes.columns.items[]`, если меры в колонках, или в `axes.rows.items[]`, если меры в строках. Hidden CF-measure нужна backend-у для conditional formatting, но ее значение не возвращается как обычная ячейка. | Пример visible-меры: `{"fieldId":"3000015797","field":"sales","aggregateFunc":"sum","visible":true}`. Пример hidden CF-measure: `sales_gt_3300` с `visible:false` и `usage:"conditionalFormatting"`; она может красить `sales`, но сама в pivot не отображается. |
| `pivot.measurePlacement` | Описание, где на оси находится служебный уровень `__measure__`: в строках или колонках, и на какой позиции. | Frontend берет это из настроек виджета, где пользователь расположил `Measure Names`. Backend по этому блоку понимает, куда вставить `__measure__` в фактические `axes.rows.fields` или `axes.columns.fields`. | Пример: `{"axis":"columns","position":2}` при `columns=[month_ru, good]` означает вставить `__measure__` после двух column-полей. В response будет `axes.columns.fields:["3000015800","3000015796","__measure__"]`. |
| `pivot.memberSort` | Правила сортировки значений измерений. `fieldId` говорит, members какого поля сортируем; `sortByFieldId` говорит, по какому полю сортируем; `direction` задает направление. | Frontend передает сортировки из настроек виджета. Backend применяет их до формирования `axes.rows.items` и `axes.columns.items`, чтобы response уже пришел в правильном порядке. | Пример: `fieldId="3000015800"` (`month_ru`) и `sortByFieldId="3000015803"` (`month_num`) с `direction:"asc"` дает порядок `янв, фев, мар`. Если `sortByFieldId` равен `fieldId`, поле сортируется по самому себе, как `ggroup` по `ggroup`. |
| `pivot.totals` | Настройки итогов по rows/columns. `level` показывает, сколько верхних уровней выбранной оси остается в группировке total/subtotal. | Backend понимает, какие итоги надо посчитать и куда их поставить. Для rows в Power BI-like режиме итог группы кладется в subtotal-строку этой группы, а не в отдельную total-строку. | Правило: `level=0` означает grand total по всей оси, без group by по этой оси; `level=1` означает итог с группировкой по `fields[0]`; `level=2` означает итог с группировкой по `fields[0], fields[1]`. Для `rows=[city,ggroup]`: `level=0` -> общий `Total`, `level=1` -> значения в subtotal-строках city. Для `columns=[month_ru,good]`: `level=0` -> общий `Total` справа, `level=1` -> `Total янв`, `Total фев`, `Total мар`. |
| `pivot.rowMode` | Режим отображения row-axis: `tree` или `flat`. | Frontend явно говорит backend-у, строить иерархические строки с раскрытием или плоские строки без раскрытия. Backend по этому ключу выбирает shape `axes.rows.items`. | `tree` -> строки типа `subtotal/detail`, есть `isCollapsed` и используется `expand`. `flat` -> все row fields показаны сразу, `isCollapsed` нет, `expand` не нужен. |
| `pivot.expand` | Состояние раскрытия/сворачивания row/column axis. Используется только при `rowMode:"tree"`. | Frontend отправляет текущий UI-state раскрытия. Backend по нему строит visible rows/columns, выбирает нужные уровни агрегации и возвращает правильные `axes.rows.items` + `cells.items`. При `rowMode:"flat"` блок можно не отправлять. | Пример: если `axes.rows.fields[0]="3000015804"` и `dictionaries["3000015804"][2]="Berlin"`, то `collapsedPaths:[[2]]` означает, что Berlin свернут вручную. `defaultRowLevels:1` означает по умолчанию показывать только city. |
| `pivot.pagination` | Optional-блок постраничной загрузки строк. Если блока нет, это режим без пагинации. | Frontend отправляет `pageIndex/pageSize`, когда таблица работает постранично. Backend возвращает только текущую страницу `axes.rows.items` и признак `axes.rows.page.hasNextPage`. | Пример: `{"enabled":true,"pageIndex":0,"pageSize":500}`. Разрешенные `pageSize`: `20`, `50`, `100`, `200`, `500`. Если `pagination` не отправлен, backend возвращает все visible rows до default `maxRowsTotal=100000`. |
| `pivot.missingPolicy` | Optional-правило, чем frontend должен отображать отсутствующие координаты в `cells`. По умолчанию блок не отправляется. | Позволяет не передавать пустые ячейки в `cells.items`. Frontend сам подставляет placeholder, если координаты нет в sparse-списке. | Пример: `{"renderAs":"--"}`. Если для `[rowIndex,columnIndex]` нет значения в `cells.items`, frontend рисует `--`. Если `missingPolicy` не пришел, frontend использует `renderAs:""`. |
| `pivot.formatting` | Optional-правила визуального форматирования ячеек: background/font color и похожие стили. Это не числовой формат. | Frontend отправляет правила из настроек виджета. Backend проверяет условия, в том числе по hidden CF-measures, и возвращает уже готовый результат: `cellFormatIndex` в нужных координатах и стили в `cells.cellFormats`. | Пример правила: `{"target":{"measureFieldId":"3000015797"},"condition":{"measureFieldId":"3000016090","operator":"range","gte":0,"lt":1},"style":{"backgroundColor":"red"}}`. Это значит: красить ячейки меры `sales`; условие проверять по hidden measure `sales_gt_3300`; если значение `sales_gt_3300` попало в диапазон `[0,1)`, backend назначает target-ячейке `sales` стиль `backgroundColor:"red"`. |


## 3. Response

Backend возвращает не плоские `records[]`, а готовую модель pivot: каталоги, оси, ячейки, стили ячеек и ограничения response.

### 3.1 Response: меры в колонках

Сценарий: `measurePlacement.axis="columns"`. Служебный уровень `__measure__` находится в `axes.columns.fields`.

```jsonc
{
  "data": {
    "dataModelId": "3000000737",
    // fieldCatalog в текущем контракте не нужен для отрисовки заголовков строк/колонок:
    // frontend рисует подписи из headers внутри axes.rows.items / axes.columns.items.
    // Этот блок оставлен для дебага и читаемости response: fieldId -> понятное имя field.
    // Вес небольшой: для 10 измерений это примерно 0.6-1.2 KB JSON.
    "fieldCatalog": [
      {"fieldId": "3000015804", "field": "city"},
      {"fieldId": "3000015799", "field": "ggroup"},
      {"fieldId": "3000015800", "field": "month_ru"},
      {"fieldId": "3000015796", "field": "good"}
    ],

    // measureCatalog не содержит числовой format.
    // Числовой формат frontend берет из настроек виджета по measureFieldId.
    // Conditional formatting ячейки: background/font color приходит отдельно через cells.cellFormats.
    "measureCatalog": [
      {"fieldId": "3000015797", "field": "sales"},
      {"fieldId": "3000015806", "field": "plan"},
      {"fieldId": "3000016080", "field": "plan_fact_non_additive_metric"}
    ],

    "dictionaries": {
      "3000015804": ["Zagreb", "Durham", "Berlin"],
      "3000015799": ["Apparel", "Footwear"],
      "3000015800": ["мар", "фев", "янв"],
      "3000015796": ["Basketball Jersey", "Running Shoes", "Yoga Mat"]
    },

    "axes": {
      "rows": {
        "fields": ["3000015804", "3000015799"],
        "page": {
          // true значит backend нашел следующую страницу через pageSize + 1.
          "hasNextPage": true
        },
        // Порядок элементов в items = порядок строк на экране.
        // Первое число в координате cells.items указывает на номер элемента в axes.rows.items.
        // memberPath нужен для следующего request при expand/collapse.
        // Пользователь кликнул + Zagreb, frontend отправляет openPaths:[[0]].
        // Без memberPath frontend должен был бы восстанавливать путь из текста headers.
        // kind нужен frontend-у не для поиска значения ячейки, а для UI-поведения строки.
        // По kind frontend понимает, как рисовать строку:
        // kind="subtotal" — строка подытога группы; в tree mode это строка с +/- и итогом группы.
        // kind="detail" — нижняя строка данных без дочерних строк.
        // isCollapsed есть только у subtotal-строк, которые можно раскрывать/сворачивать:
        //   true  -> показываем плюс, дети скрыты;
        //   false -> показываем минус, дети уже показаны ниже.
        // Если isCollapsed отсутствует, иконку раскрытия не показываем.
        // level показывает глубину строки в row axis: level=1 это city, level=2 это city + ggroup.
        // Пример:
        // + Zagreb      свернут   level=1 kind=subtotal  isCollapsed=true
        // - Berlin      раскрыт   level=1 kind=subtotal  isCollapsed=false
        //   Apparel               level=2 kind=detail
        //   Footwear              level=2 kind=detail
        "items": [
          {"memberPath": [0], "kind": "subtotal", "isCollapsed": true, "level": 1, "headers": ["Zagreb", null]},
          {"memberPath": [1], "kind": "subtotal", "isCollapsed": true, "level": 1, "headers": ["Durham", null]},

          // Пример раскрытого Berlin: parent/subtotal row + дочерние detail-строки.
          // Отдельной total-строки нет: сама строка Berlin содержит итог по Berlin.
          {"memberPath": [2], "kind": "subtotal", "isCollapsed": false, "level": 1, "headers": ["Berlin", null]},
          {"memberPath": [2, 0], "kind": "detail", "level": 2, "headers": ["Berlin", "Apparel"]},
          {"memberPath": [2, 1], "kind": "detail", "level": 2, "headers": ["Berlin", "Footwear"]}
        ],
        "totalRows": {
          "position": "bottom",
          // В этом сценарии measurePlacement.axis="columns", поэтому здесь одна строка grand total: Total.
          "items": [
            {"kind": "grandTotal", "level": 0, "headers": ["Total", null]}
          ]
        }
      },

      "columns": {
       "fields": ["3000015800", "3000015796", "__measure__"],
        "items": [
          // Ниже сокращенный пример columns.items.
          // Порядок элементов в массиве = порядок колонок в таблице.
          // Второе число в координате cells.items указывает на номер элемента в axes.columns.items.
          // headers frontend просто рисует как заголовок колонки.
          // measureFieldId говорит, какая мера лежит в колонке.
          // kind нужен frontend-у, чтобы отличить обычную колонку от subtotal/grandTotal колонки.
          // level нужен для итоговых колонок:
          //   level=1 -> subtotal по первому column field, например Total мар внутри month_ru=мар;
          //   level=0 -> grand total по всем column fields.
          // memberPath в текущем MVP не нужен для отрисовки колонок.
          // Он понадобится, если появится expand/collapse по колонкам.
          // axes.columns.items[0]
          {"memberPath": [0, 0], "kind": "detail", "measureFieldId": "3000015797", "headers": ["мар", "Basketball Jersey", "sales"]},
          // axes.columns.items[1]
          {"memberPath": [0, 0], "kind": "detail", "measureFieldId": "3000015806", "headers": ["мар", "Basketball Jersey", "plan"]},
          // axes.columns.items[2]
          {"memberPath": [0, 0], "kind": "detail", "measureFieldId": "3000016080", "headers": ["мар", "Basketball Jersey", "plan_fact_non_additive_metric"]},

          // axes.columns.items[3]..[8] пропущены в этом сокращенном примере.

          // axes.columns.items[9]
          {"memberPath": [0], "kind": "subtotal", "level": 1, "measureFieldId": "3000015797", "headers": ["мар", "Total мар", "sales"]},
          // axes.columns.items[10]
          {"memberPath": [0], "kind": "subtotal", "level": 1, "measureFieldId": "3000015806", "headers": ["мар", "Total мар", "plan"]},
          // axes.columns.items[11]
          {"memberPath": [0], "kind": "subtotal", "level": 1, "measureFieldId": "3000016080", "headers": ["мар", "Total мар", "plan_fact_non_additive_metric"]},

          // axes.columns.items[12]..[35] пропущены в этом сокращенном примере.

          // axes.columns.items[36]
          {"memberPath": [], "kind": "grandTotal", "level": 0, "measureFieldId": "3000015797", "headers": ["Total", null, "sales"]},
          // axes.columns.items[37]
          {"memberPath": [], "kind": "grandTotal", "level": 0, "measureFieldId": "3000015806", "headers": ["Total", null, "plan"]},
          // axes.columns.items[38]
          {"memberPath": [], "kind": "grandTotal", "level": 0, "measureFieldId": "3000016080", "headers": ["Total", null, "plan_fact_non_additive_metric"]}
        ]
      }
    },

    "cells": {
      "encoding": "coordinateList",
      // Числовой формат frontend берет из настроек виджета по measureFieldId колонки.
      // cellFormatIndex касается только визуального стиля ячейки: background/font/etc.
      // Если у ячейки нет cellFormatIndex, frontend применяет стандартный стиль таблицы.
      "valueFormat": "rowIndex,columnIndex,value,cellFormatIndex?",
      "totalRowValueFormat": "totalRowIndex,columnIndex,value,cellFormatIndex?",
      // Типы слотов tuple:
      // rowIndex / totalRowIndex / columnIndex / cellFormatIndex = integer.
      // value = JSON number. В TypeScript это number, в Swift это Double.
      // Lookup строится только по первым двум слотам: rowIndex:columnIndex или totalRowIndex:columnIndex.
      "cellFormats": [
        {"backgroundColor": "red"},
        {"backgroundColor": "green"},
        {"backgroundColor": "blue"}
      ],
      // items = обычные ячейки.
      // [0, 9, 83, 1] означает:
      //   0  -> номер строки в axes.rows.items;
      //   9  -> номер колонки в axes.columns.items;
      //   83 -> значение ячейки;
      //   1  -> optional индекс визуального стиля: cells.cellFormats[1].
      // Если четвертого элемента нет, ячейка рисуется стандартным стилем.
      "items": [
        [0, 9, 83, 1],
        [0, 10, 108],
        [0, 11, 0.7685185185]
      ],
      "totalRowItems": [
        [0, 36, 10318, 2],
        [0, 37, 12381],
        [0, 38, 0.8333737178]
      ]
    },

    "missingPolicy": {"renderAs": "--"},

    // limits находится в основном response на уровне data, рядом с missingPolicy.
    // Обычный случай: данные не обрезаны, тогда блока limits нет.
    // Если query.pivot.pagination отсутствует и visible rows больше default maxRowsTotal=100000,
    // backend возвращает:
    // "limits": {
    //   "truncated": true,
    //   "reason": "too_many_visible_rows",
    //   "maxRowsTotal": 100000
    // }
  }
}
```

### 3.2 Response: меры в строках

Сценарий: `measurePlacement.axis="rows"`. Служебный уровень `__measure__` находится в `axes.rows.fields`, а в `axes.columns.fields` его нет.

```jsonc
{
  "data": {
    "dataModelId": "3000000737",
    // fieldCatalog в текущем контракте не нужен для отрисовки заголовков строк/колонок:
    // frontend рисует подписи из headers внутри axes.rows.items / axes.columns.items.
    // Этот блок оставлен для дебага и читаемости response: fieldId -> понятное имя field.
    // Вес небольшой: для 10 измерений это примерно 0.6-1.2 KB JSON.
    "fieldCatalog": [
      {"fieldId": "3000015804", "field": "city"},
      {"fieldId": "3000015799", "field": "ggroup"},
      {"fieldId": "3000015800", "field": "month_ru"},
      {"fieldId": "3000015796", "field": "good"}
    ],

    "measureCatalog": [
      {"fieldId": "3000015797", "field": "sales"},
      {"fieldId": "3000015806", "field": "plan"},
      {"fieldId": "3000016080", "field": "plan_fact_non_additive_metric"}
    ],

    "dictionaries": {
      "3000015804": ["Zagreb", "Durham", "Berlin"],
      "3000015799": ["Apparel", "Footwear"],
      "3000015800": ["мар", "фев", "янв"],
      "3000015796": ["Basketball Jersey", "Running Shoes", "Yoga Mat"]
    },

    "axes": {
      "rows": {
        "fields": ["3000015804", "3000015799", "__measure__"],
        "page": {
          "hasNextPage": true
        },
        // Порядок items = порядок строк на экране.
        // В этом режиме одна строка = реальные row-измерения + конкретная мера.
        // memberPath содержит только реальные row-измерения: city и ggroup.
        // __measure__ не входит в memberPath; конкретная мера лежит в measureFieldId.
        // Пример A: city раскрыт до ggroup, поэтому строки идут как city + ggroup + measure.
        "items": [
          {"memberPath": [2, 0], "kind": "detail", "level": 2, "measureFieldId": "3000015797", "headers": ["Berlin", "Apparel", "sales"]},
          {"memberPath": [2, 0], "kind": "detail", "level": 2, "measureFieldId": "3000015806", "headers": ["Berlin", "Apparel", "plan"]},
          {"memberPath": [2, 0], "kind": "detail", "level": 2, "measureFieldId": "3000016080", "headers": ["Berlin", "Apparel", "plan_fact_non_additive_metric"]},

          {"memberPath": [2, 1], "kind": "detail", "level": 2, "measureFieldId": "3000015797", "headers": ["Berlin", "Footwear", "sales"]},
          {"memberPath": [2, 1], "kind": "detail", "level": 2, "measureFieldId": "3000015806", "headers": ["Berlin", "Footwear", "plan"]},
          {"memberPath": [2, 1], "kind": "detail", "level": 2, "measureFieldId": "3000016080", "headers": ["Berlin", "Footwear", "plan_fact_non_additive_metric"]}
        ],

        // Пример B: city свернут, ggroup не детализируется.
        // У каждого city идут строки по мерам, агрегированные по всем ggroup внутри этого city.
        // memberPath содержит только city, поэтому level=1.
        // Эти строки можно вернуть вместо items выше, если в текущем response city-level свернут.
        // "items": [
        //   {"memberPath": [2], "kind": "subtotal", "isCollapsed": true, "level": 1, "measureFieldId": "3000015797", "headers": ["Berlin", null, "sales"]},
        //   {"memberPath": [2], "kind": "subtotal", "level": 1, "measureFieldId": "3000015806", "headers": ["Berlin", null, "plan"]},
        //   {"memberPath": [2], "kind": "subtotal", "level": 1, "measureFieldId": "3000016080", "headers": ["Berlin", null, "plan_fact_non_additive_metric"]}
        // ],
        "totalRows": {
          "position": "bottom",
          // В этом сценарии measurePlacement.axis="rows", поэтому total rows столько же, сколько видимых мер.
          "items": [
            {"kind": "grandTotal", "level": 0, "measureFieldId": "3000015797", "headers": ["Total", null, "sales"]},
            {"kind": "grandTotal", "level": 0, "measureFieldId": "3000015806", "headers": ["Total", null, "plan"]},
            {"kind": "grandTotal", "level": 0, "measureFieldId": "3000016080", "headers": ["Total", null, "plan_fact_non_additive_metric"]}
          ]
        }
      },

      "columns": {
        "fields": ["3000015800", "3000015796"],
        "items": [
          // В колонках больше нет measureFieldId, потому что мера находится в rows.items[].measureFieldId.
          {"memberPath": [0, 0], "kind": "detail", "headers": ["мар", "Basketball Jersey"]},
          {"memberPath": [0, 1], "kind": "detail", "headers": ["мар", "Running Shoes"]},
          {"memberPath": [0, 2], "kind": "detail", "headers": ["мар", "Yoga Mat"]},
          {"memberPath": [0], "kind": "subtotal", "level": 1, "headers": ["мар", "Total мар"]},

          // columns.items[4]..[11] пропущены в этом сокращенном примере.

          {"memberPath": [], "kind": "grandTotal", "level": 0, "headers": ["Total", null]}
        ]
      }
    },

    "cells": {
      "encoding": "coordinateList",
      // Числовой формат frontend берет из настроек виджета по measureFieldId строки.
      "valueFormat": "rowIndex,columnIndex,value,cellFormatIndex?",
      "totalRowValueFormat": "totalRowIndex,columnIndex,value,cellFormatIndex?",
      // Типы слотов tuple:
      // rowIndex / totalRowIndex / columnIndex / cellFormatIndex = integer.
      // value = JSON number. В TypeScript это number, в Swift это Double.
      // Lookup строится только по первым двум слотам: rowIndex:columnIndex или totalRowIndex:columnIndex.
      "cellFormats": [
        {"backgroundColor": "red"},
        {"backgroundColor": "green"},
        {"backgroundColor": "blue"}
      ],
      "items": [
        [0, 0, 146, 0],
        [1, 0, 189],
        [2, 0, 0.77],
        [3, 0, 84, 1],
        [4, 0, 132],
        [5, 0, 0.64]
      ],
      "totalRowItems": [
        [0, 0, 1008, 2],
        [1, 0, 1153],
        [2, 0, 0.87]
      ]
    },

    "missingPolicy": {"renderAs": "--"}
  }
}
```

Главное отличие от `3.1`: при мерах в строках `measureFieldId` находится в `axes.rows.items[]` и `axes.rows.totalRows.items[]`. В `axes.columns.items[]` меры нет.

### 3.3 Что означают блоки response

| Блок | Что это | Зачем нужен frontend/backend | Где используется / пример |
| --- | --- | --- | --- |
| `data.dataModelId` | id модели/виджета, для которого построен response. | Нужен для диагностики: frontend/backend могут проверить, что ответ относится к нужному request. | Логи, HAR, отладка кеша и ошибок. |
| `fieldCatalog` | Легкий справочник измерений: `fieldId -> field`. | Для отрисовки заголовков не нужен: frontend берет тексты из `headers`. Блок нужен для читаемости response и дебага. | `{"fieldId":"3000015804","field":"city"}` означает: `3000015804` это поле `city`. |
| `measureCatalog` | Легкий справочник видимых мер: `measureFieldId -> field`. | Для вычислений frontend-у не нужен. Помогает читать response и понять, что `measureFieldId:"3000015797"` это `sales`. Формулы, агрегаты и числовые форматы сюда не кладем. | Если меры в колонках, `measureFieldId` лежит в `axes.columns.items[]`. Если меры в строках, `measureFieldId` лежит в `axes.rows.items[]`. |
| `dictionaries` | Словари значений измерений. Ключ словаря = строковый `fieldId`. | Нужны, чтобы `memberPath` хранил короткие индексы, а не повторял строки `Berlin`, `Footwear` и т.д. | `dictionaries["3000015804"][2] = "Berlin"`. |
| `axes` | Описание строк и колонок таблицы без значений ячеек. | Backend возвращает уже готовый порядок строк и колонок. Frontend не пересортировывает их сам, а рисует в этом порядке. | Внутри лежат `axes.rows` и `axes.columns`. |
| `axes.rows.fields` | Порядок полей в row axis. Если меры находятся в строках, здесь также есть `__measure__`. | Нужен, чтобы понимать структуру row header и как читать `memberPath`. `__measure__` не входит в `memberPath`, мера лежит отдельно в `measureFieldId`. | `["3000015804","3000015799"]` значит `city -> ggroup`; `["3000015804","3000015799","__measure__"]` значит `city -> ggroup -> Measure Names`. |
| `axes.rows.page.hasNextPage` | Признак, есть ли следующая страница строк. | Нужен только при включенной пагинации строк. | `hasNextPage:true` -> frontend может запросить следующую страницу. |
| `axes.rows.items` | Массив обычных строк текущего response в порядке отрисовки. | Frontend рисует строки сверху вниз ровно в порядке массива. Первое число в `cells.items` = позиция строки в этом массиве. | `[2,0,90]` значит: взять `axes.rows.items[2]`, `axes.columns.items[0]`, нарисовать значение `90`. |
| `axes.rows.items[].headers` | Готовые подписи строки. | Frontend просто рисует эти тексты в row header, без восстановления через словари. | Меры в колонках: `["Berlin","Footwear"]`. Меры в строках: `["Berlin","Footwear","sales"]`. |
| `axes.rows.items[].memberPath` | Машинный путь строки по реальным row-измерениям. | В `rowMode:"tree"` нужен для следующего expand/collapse request. В `rowMode:"flat"` раскрытия нет, но путь остается техническим адресом строки по измерениям. | Для `city -> ggroup`: `[2,1]` означает `Berlin / Footwear`. Клик по `+ Zagreb` отправляет `openPaths:[[0]]`. |
| `axes.rows.items[].kind` | Тип строки внутри `axes.rows.items`. | Нужен фронту для оформления строки и логики раскрытия: обычная строка, строка подытога или итоговая строка отличаются визуально и поведением. | `detail` -> обычная строка. `subtotal` -> строка подытога, например город в tree mode. `grandTotal` обычно лежит в `axes.rows.totalRows.items`. |
| `axes.rows.items[].isCollapsed` | Состояние раскрытия строки `kind:"subtotal"` в `rowMode:"tree"`. | `true` -> показать плюс, дочерних строк ниже нет. `false` -> показать минус, дочерние строки уже пришли ниже в `items`. Если ключа нет, плюс/минус не показываем. | `{"kind":"subtotal","isCollapsed":true}` -> свернутый город. |
| `axes.rows.items[].level` | Глубина строки по реальным row-измерениям. | Нужен для визуальной иерархии row header. Сам по себе не определяет тип строки, поэтому рядом нужен `kind`. `__measure__` не увеличивает `level`. | `Berlin` -> `level=1`; `Berlin / Apparel` -> `level=2`; строка `Berlin / Apparel / sales` тоже `level=2`. |
| `axes.rows.items[].measureFieldId` | Какая мера находится в этой строке. | Используется только когда `measurePlacement.axis="rows"`. Тогда мера не в колонке, а в row item. | `headers:["Berlin","Apparel","sales"]` + `measureFieldId:"3000015797"`. |
| `axes.rows.totalRows` | Отдельный блок закрепленных итоговых строк. | Итоговые строки не входят в `axes.rows.items`, поэтому их значения лежат отдельно в `cells.totalRowItems`. | Если меры в колонках, обычно одна строка `Total`. Если меры в строках, total rows будет по одной строке на видимую меру. |
| `axes.rows.totalRows.position` | Где рисовать итоговые строки. | Frontend не вычисляет расположение сам. | `position:"bottom"` -> закрепленные итоги снизу. |
| `axes.rows.totalRows.items` | Описание итоговых строк. | `totalRowIndex` из `cells.totalRowItems` указывает на позицию в этом массиве. | `[0,36,10318]` значит: первая строка из `totalRows.items`, колонка `36`, значение `10318`. |
| `axes.columns.fields` | Порядок полей в column axis. Если меры находятся в колонках, здесь также есть `__measure__`. | Нужен, чтобы понимать структуру column header. | Меры в колонках: `["3000015800","3000015796","__measure__"]` = `month_ru -> good -> Measure Names`. Меры в строках: `["3000015800","3000015796"]`. |
| `axes.columns.items` | Массив конечных колонок в порядке отрисовки. | Frontend рисует колонки слева направо ровно в порядке массива. Второе число в `cells.items` = позиция колонки в этом массиве. | `[0,9,83]` значит: строка `0`, `axes.columns.items[9]`, значение `83`. |
| `axes.columns.items[].headers` | Готовые подписи колонки. | Frontend просто рисует эти тексты в column header. | Меры в колонках: `["мар","Basketball Jersey","sales"]`. Меры в строках: `["мар","Basketball Jersey"]`. |
| `axes.columns.items[].measureFieldId` | Какая мера находится в этой колонке. | Используется только когда `measurePlacement.axis="columns"`. Нужен frontend-у, чтобы понять, какая мера отображается в колонке, применить числовой формат из настроек виджета и связать колонку с `measureCatalog` для читаемости. | `measureFieldId:"3000015797"` -> колонка относится к `sales`. Если меры в строках, этого ключа в column item нет. |
| `axes.columns.items[].kind` | Тип колонки. | Нужен, чтобы отличать обычную колонку от subtotal/grand total колонки и по-разному оформить заголовок. | `detail` -> обычная колонка; `subtotal` -> колонка подытога; `grandTotal` -> общий итог по колонкам. |
| `axes.columns.items[].level` | Уровень subtotal/grand total колонки. | Нужен только для итоговых колонок, чтобы понимать, на каком уровне построен итог. | `level=1` для итога по месяцу, `level=0` для общего итога. У обычной `detail` колонки может отсутствовать. |
| `axes.columns.items[].memberPath` | Машинный путь колонки по реальным column-измерениям. | В текущем MVP не нужен для отрисовки колонок. Оставлен на случай будущего expand/collapse по колонкам и для технической адресации. | Для `month_ru -> good`: `[0,0]` означает `мар / Basketball Jersey`. |
| `cells` | Блок значений ячеек и визуальных стилей. | Отделяет каркас таблицы (`axes`) от значений. Это сокращает response: пустые ячейки не передаются. | Внутри `items`, `totalRowItems`, `cellFormats`. |
| `cells.items` | Значения обычных ячеек. Формат: `[rowIndex,columnIndex,value,cellFormatIndex?]`. | Frontend строит lookup по первым двум числам: `rowIndex:columnIndex`. `value` рисуется в найденной строке и колонке. | `[0,9,83,1]`: строка `axes.rows.items[0]`, колонка `axes.columns.items[9]`, значение `83`, стиль `cellFormats[1]`. |
| `cells.totalRowItems` | Значения ячеек для `axes.rows.totalRows.items`. Формат: `[totalRowIndex,columnIndex,value,cellFormatIndex?]`. | Нужен отдельно, потому что total rows не входят в `axes.rows.items` и не занимают обычный `rowIndex`. | `[0,36,10318,2]`: первая total row, колонка `36`, значение `10318`, стиль `cellFormats[2]`. |
| `cells.cellFormats` | Массив визуальных стилей ячеек. | Позволяет не повторять один и тот же стиль в каждой ячейке. Это только визуальный стиль, не числовой формат. | `cellFormatIndex=1` означает применить `cells.cellFormats[1]`. |
| `missingPolicy` | Что рисовать, если координаты ячейки нет в `cells.items` или `cells.totalRowItems`. | Позволяет не передавать пустые/null ячейки. | Если `renderAs:"--"`, frontend рисует `--`. Если блока нет, frontend использует `""`. |
| `limits` | Optional-блок об усечении результата. В обычном случае блока нет. | Нужен только если backend обрезал результат, например без пагинации и при превышении `maxRowsTotal`. | `truncated:true` -> frontend может показать предупреждение, что показаны не все строки. |

## 4. Как frontend читает response справочно

Этот раздел не задает обязательную внутреннюю реализацию frontend. Он описывает простой порядок чтения response, чтобы из `axes` и `cells` получить таблицу.

Главный принцип: backend уже вернул готовую модель pivot. Frontend не строит pivot заново из плоских records, а рисует строки и колонки в том порядке, в котором они пришли в response.

### 4.1 Где брать строки, колонки и подписи

| Что нужно нарисовать | Откуда брать |
| --- | --- |
| Порядок обычных строк | `axes.rows.items` |
| Порядок итоговых строк | `axes.rows.totalRows.items` |
| Порядок колонок | `axes.columns.items` |
| Подписи строк | `axes.rows.items[].headers` / `axes.rows.totalRows.items[].headers` |
| Подписи колонок | `axes.columns.items[].headers` |

`headers` уже содержит готовый текст для UI. Frontend не должен собирать подписи из `dictionaries` для обычной отрисовки.

`dictionaries` и `memberPath` нужны не для текста заголовков, а для технических действий: expand/collapse, отладка, будущие расширения.

### 4.2 Где находится мера

Мера находится на той оси, где в `fields` стоит служебный уровень `__measure__`.

Если меры в колонках:

```jsonc
"axes": {
  "rows": {"fields": ["3000015804", "3000015799"]},
  "columns": {"fields": ["3000015800", "3000015796", "__measure__"]}
}
```

Тогда конкретная мера лежит в `axes.columns.items[].measureFieldId`.

Если меры в строках:

```jsonc
"axes": {
  "rows": {"fields": ["3000015804", "3000015799", "__measure__"]},
  "columns": {"fields": ["3000015800", "3000015796"]}
}
```

Тогда конкретная мера лежит в `axes.rows.items[].measureFieldId` или в `axes.rows.totalRows.items[].measureFieldId`.

`__measure__` не является полем датасета. Это только визуальный уровень, который показывает, где в таблице расположены Measure Names.

### 4.3 Как читать значения ячеек

`cells.items` содержит значения обычных строк:

```text
[rowIndex, columnIndex, value, cellFormatIndex?]
```

Расшифровка:

```text
rowIndex        -> позиция строки в axes.rows.items
columnIndex     -> позиция колонки в axes.columns.items
value           -> значение ячейки
cellFormatIndex -> optional индекс визуального стиля в cells.cellFormats
```

Пример:

```text
[0, 9, 83, 1]
```

Означает:

```text
строка  = axes.rows.items[0]
колонка = axes.columns.items[9]
значение = 83
стиль = cells.cellFormats[1]
```

`cells.totalRowItems` читается так же, но первый индекс указывает не на `axes.rows.items`, а на `axes.rows.totalRows.items`:

```text
[totalRowIndex, columnIndex, value, cellFormatIndex?]
```

Пример:

```text
[0, 36, 10318]
```

Означает:

```text
итоговая строка = axes.rows.totalRows.items[0]
колонка = axes.columns.items[36]
значение = 10318
```

### 4.4 Типовой порядок отрисовки

1. Взять `axes.columns.items` и нарисовать заголовки колонок из `headers`.
2. Взять `axes.rows.items` и нарисовать обычные строки в порядке массива.
3. Для каждой пары `rowIndex + columnIndex` найти значение в `cells.items`.
4. Если значения нет, нарисовать `missingPolicy.renderAs`; если `missingPolicy` не пришел, использовать пустую строку.
5. Отдельно нарисовать `axes.rows.totalRows.items` в позиции `axes.rows.totalRows.position`.
6. Для итоговых строк брать значения из `cells.totalRowItems`.

Для быстрого доступа frontend может один раз построить внутренний lookup:

```text
regularCells["rowIndex:columnIndex"] = {value, cellFormatIndex?}
totalRowCells["totalRowIndex:columnIndex"] = {value, cellFormatIndex?}
```

Это внутренняя оптимизация frontend, а не отдельная часть контракта.

### 4.5 Формат числа и стиль ячейки

Числовой формат значения frontend берет из настроек виджета по `measureFieldId`.

Где взять `measureFieldId`:

```text
если меры в колонках -> axes.columns.items[columnIndex].measureFieldId
если меры в строках  -> axes.rows.items[rowIndex].measureFieldId
если это total row при мерах в строках -> axes.rows.totalRows.items[totalRowIndex].measureFieldId
```

`cells.cellFormats` отвечает только за визуальный стиль ячейки: цвет фона, цвет текста и похожие UI-свойства. Он не меняет precision, scale, type и другие параметры числового формата.

### 4.6 Что не использовать как стабильный адрес данных

`rowIndex`, `totalRowIndex` и `columnIndex` из `cells` действуют только внутри текущего response. Это позиции элементов в текущих массивах `axes.rows.items`, `axes.rows.totalRows.items` и `axes.columns.items`.

После сортировки, пагинации, expand/collapse или изменения структуры pivot порядок массивов может стать другим. Поэтому для следующего request frontend не отправляет `rowIndex` или `columnIndex` как адрес строки/колонки.

Пример: до сортировки backend вернул строки в таком порядке:

```jsonc
"axes": {
  "rows": {
    "items": [
      {"memberPath": [0], "headers": ["Zagreb"]},
      {"memberPath": [1], "headers": ["Durham"]},
      {"memberPath": [2], "headers": ["Berlin"]}
    ]
  }
}
```

В этом response `Berlin` находится в `axes.rows.items[2]`, то есть его текущий `rowIndex=2`.

После сортировки backend может вернуть тот же `Berlin` уже первым:

```jsonc
"axes": {
  "rows": {
    "items": [
      {"memberPath": [2], "headers": ["Berlin"]},
      {"memberPath": [0], "headers": ["Zagreb"]},
      {"memberPath": [1], "headers": ["Durham"]}
    ]
  }
}
```

Теперь `Berlin` находится в `axes.rows.items[0]`, то есть его текущий `rowIndex=0`.

`rowIndex` изменился, а `memberPath` остался тем же: `[2]`. Поэтому при expand/collapse frontend отправляет не `rowIndex`, а `memberPath` строки, по которой кликнул пользователь:

```jsonc
"expand": {
  "openPaths": [[2]]
}
```

Это означает: раскрыть строку с `memberPath:[2]`, а не раскрыть третью строку на экране.

## 5. Pagination и UI-действия

В MVP нет отдельных коротких action-request и нет delta response. Любое UI-действие отправляется тем же полным shape request: frontend меняет нужный блок внутри `query.pivot`, а backend возвращает полный response текущего состояния pivot.

### 5.1 Что меняется в request

| UI-действие | Что меняется в `query.pivot` | Что возвращает backend |
| --- | --- | --- |
| Переход на страницу | `pagination.pageIndex` | Полный response для выбранной страницы строк. |
| Изменение размера страницы | `pagination.pageSize` | Полный response с новым размером страницы строк. |
| Отключение пагинации | Удалить блок `pagination` | Все visible rows до защитного лимита `maxRowsTotal`. |
| Expand/collapse строки | `expand.openPaths` / `expand.collapsedPaths` | Полный response с новым набором visible rows. |
| Member sort | `memberSort` | Полный response с новым порядком members в строках/колонках. |
| Conditional formatting | `formatting.rules` | Полный response с `cellFormatIndex` у подходящих ячеек. |
| Изменение структуры pivot | `rows`, `columns`, `measures`, `measurePlacement`, `totals`, `rowMode` | Полный response с новым `axes` и `cells`. |

### 5.2 Pagination

Если пагинация включена, frontend отправляет блок `pagination`:

```jsonc
"pagination": {
  "enabled": true,
  "pageIndex": 0,
  "pageSize": 500
}
```

Допустимые значения `pageSize`: `20`, `50`, `100`, `200`, `500`.

Backend возвращает одну страницу строк и только один pagination-признак в response:

```jsonc
"page": {
  "hasNextPage": false
}
```

`pageIndex`, `pageSize` и `enabled` frontend уже знает из request. Количество пришедших строк frontend считает сам как `axes.rows.items.length`.

Если пагинация не нужна, frontend не отправляет блок `pagination` вообще:

```jsonc
// query.pivot.pagination отсутствует
```

В этом случае backend возвращает все visible rows до default защитного лимита `maxRowsTotal=100000`. Если строк больше лимита, backend возвращает первые `100000` строк и добавляет `limits`:

```jsonc
"limits": {
  "truncated": true,
  "reason": "too_many_visible_rows",
  "maxRowsTotal": 100000
}
```

Scroll внутри уже загруженной страницы остается локальным scroll-ом frontend. Новый backend-запрос нужен только при переходе на другую страницу или изменении `pageSize`.

### 5.3 Expand/collapse

Expand/collapse используется только при `rowMode:"tree"`.

Frontend не отправляет `rowIndex`. Для раскрытия или сворачивания он берет `memberPath` из той строки, по которой кликнул пользователь.

Пример: backend вернул строку Berlin:

```jsonc
{"memberPath": [2], "kind": "subtotal", "isCollapsed": true, "level": 1, "headers": ["Berlin", null]}
```

Пользователь нажал `+ Berlin`. Frontend отправляет:

```jsonc
"expand": {
  "openPaths": [[2]],
  "collapsedPaths": [],
  "defaultRowLevels": 1,
  "defaultColumnLevels": 2
}
```

`[2]` здесь означает не номер строки на экране, а `memberPath` строки Berlin.

Если строки раскрыты по умолчанию до уровня `city`, но один город нужно свернуть вручную, frontend отправляет исключение в `collapsedPaths`:

```jsonc
"expand": {
  "openPaths": [],
  "collapsedPaths": [[42]],
  "defaultRowLevels": 2,
  "defaultColumnLevels": 2
}
```

Здесь `[[42]]` означает: свернуть memberPath `[42]`, например Washington, если `dictionaries["3000015804"][42] = "Washington"`.

При `rowMode:"flat"` раскрытия нет, поэтому блок `expand` можно не отправлять.

## 6. Conditional formatting ячеек

Conditional formatting в этом контракте отвечает только за визуальный стиль ячейки: цвет фона, цвет текста и похожие UI-свойства. Это не числовой формат значения.

Frontend отправляет правила в `query.pivot.formatting.rules`. Backend применяет правила и возвращает уже готовый результат: `cellFormatIndex` в нужных координатах `cells.items` / `cells.totalRowItems` и список стилей в `cells.cellFormats`.

### 6.1 Что означает правило

```jsonc
{
  "target": {"measureFieldId": "3000015797"},
  "condition": {
    "measureFieldId": "3000016090",
    "operator": "range",
    "gte": 1,
    "lt": 2
  },
  "style": {"backgroundColor": "green"}
}
```

Расшифровка:

```text
target.measureFieldId = "3000015797"
  красим ячейки меры sales

condition.measureFieldId = "3000016090"
  условие проверяем по мере sales_gt_3300

operator/range/gte/lt
  стиль применяется, если значение sales_gt_3300 в той же pivot-координате попало в диапазон [1, 2)

style
  визуальный стиль, который backend положит в cells.cellFormats
```

`condition.measureFieldId` может указывать на видимую меру или на hidden CF-measure.

Hidden CF-measure передается в `measures`, но не отображается в pivot:

```jsonc
{
  "fieldId": "3000016090",
  "field": "sales_gt_3300",
  "aggregateFunc": "formula",
  "formula": "IF SUM([sales]) > 33 THEN 1 ELSE NULL END",
  "visible": false,
  "usage": "conditionalFormatting"
}
```

Такая мера нужна backend-у только для проверки условия. Она не создает строку/колонку в `axes` и не возвращается как обычное значение в `cells.items`.

### 6.2 Актуальный пример request

В этом примере frontend красит ячейки `sales` по значениям hidden CF-measure `sales_gt_3300`.

```jsonc
"formatting": {
  "rules": [
    {
      "target": {"measureFieldId": "3000015797"},
      "condition": {
        "measureFieldId": "3000016090",
        "operator": "range",
        "gte": 0,
        "lt": 1
      },
      "style": {"backgroundColor": "red"}
    },
    {
      "target": {"measureFieldId": "3000015797"},
      "condition": {
        "measureFieldId": "3000016090",
        "operator": "range",
        "gte": 1,
        "lt": 2
      },
      "style": {"backgroundColor": "green"}
    },
    {
      "target": {"measureFieldId": "3000015797"},
      "condition": {
        "measureFieldId": "3000016090",
        "operator": "gte",
        "value": 2
      },
      "style": {"backgroundColor": "blue"}
    }
  ]
}
```

Правила проверяются сверху вниз. Если подошло несколько правил, backend применяет первое подходящее правило.

Если значение `condition.measureFieldId` равно `NULL` или не попало ни в одно правило, `cellFormatIndex` для target-ячейки не ставится.

### 6.3 Как backend применяет правила

Для каждой ячейки целевой меры backend делает одно и то же:

```text
1. Берет target-ячейку, например sales в координате rowIndex=0, columnIndex=9.
2. В той же pivot-координате считает condition-меру, например sales_gt_3300.
3. Проверяет formatting.rules сверху вниз.
4. Если правило подошло, кладет style в cells.cellFormats.
5. В target-ячейку добавляет четвертый элемент: cellFormatIndex.
```

Важно: `cellFormatIndex` ставится именно на target-ячейку. Значение hidden CF-measure в response не возвращается.

### 6.4 Как выглядит response

```jsonc
"cells": {
  "encoding": "coordinateList",
  "valueFormat": "rowIndex,columnIndex,value,cellFormatIndex?",
  "cellFormats": [
    {"backgroundColor": "red"},
    {"backgroundColor": "green"},
    {"backgroundColor": "blue"}
  ],
  "items": [
    [0, 9, 83, 1]
  ]
}
```

Расшифровка `[0, 9, 83, 1]`:

```text
0  -> rowIndex, строка axes.rows.items[0]
9  -> columnIndex, колонка axes.columns.items[9]
83 -> значение target-меры sales
1  -> cellFormatIndex, применить cells.cellFormats[1] = {"backgroundColor":"green"}
```

Backend не возвращает рядом значение `sales_gt_3300`. Он уже использовал его для выбора стиля.

Если conditional formatting сработал на итоговой строке, формат указывается так же четвертым элементом, но в `cells.totalRowItems`:

```jsonc
"totalRowItems": [
  [0, 36, 10318, 2]
]
```

Здесь `2` означает применить `cells.cellFormats[2]` к ячейке итоговой строки.

## 7. Backend guarantees

Этот раздел фиксирует обязательства backend по response. Детали cache и внутреннего способа расчета описываются отдельно.

### 7.1 Общий shape response

- Backend всегда возвращает полный response текущего состояния pivot: `fieldCatalog`, `measureCatalog`, `dictionaries`, `axes`, `cells`, optional `missingPolicy` и optional `limits`.
- Delta/patch response в MVP нет.
- Все `fieldId` / `measureFieldId` в response возвращаются строками.
- `fieldCatalog` и `measureCatalog` остаются легкими справочниками для читаемости/debug, без формул, агрегатов и числовых форматов.

### 7.2 Порядок строк, колонок и cells

- `axes.rows.items` возвращается в финальном порядке отрисовки: уже с учетом `rowMode`, expand/collapse, сортировок и pagination.
- `axes.rows.totalRows.items` возвращается отдельно от обычных строк.
- `axes.columns.items` возвращается в финальном порядке отрисовки колонок.
- `cells.items[*][0]` указывает на позицию в `axes.rows.items` текущего response.
- `cells.items[*][1]` указывает на позицию в `axes.columns.items` текущего response.
- `cells.totalRowItems[*][0]` указывает на позицию в `axes.rows.totalRows.items` текущего response.
- `cells.totalRowItems[*][1]` указывает на позицию в `axes.columns.items` текущего response.
- Если в ячейке есть `cellFormatIndex`, он должен указывать на существующий элемент `cells.cellFormats`.
- Пустые ячейки не передаются; frontend отображает их через `missingPolicy`.

### 7.3 Pagination и limits

- Если `query.pivot.pagination` передан, backend возвращает только строки запрошенной страницы.
- В response при pagination backend возвращает `axes.rows.page.hasNextPage`.
- Backend не обязан возвращать точный `totalVisibleRows`.
- Допустимые `pageSize`: `20`, `50`, `100`, `200`, `500`. Другие значения backend должен отклонить или нормализовать по правилу продукта.
- Если `query.pivot.pagination` отсутствует, backend возвращает visible rows до default лимита `maxRowsTotal=100000`.
- Если visible rows больше лимита, backend возвращает `limits.truncated:true`.

### 7.4 Итоги и меры

- Row grand total `level=0` возвращается в `axes.rows.totalRows.items`, а значения — в `cells.totalRowItems`.
- Row subtotals возвращаются как строки `kind:"subtotal"` внутри `axes.rows.items`.
- В Power BI-like tree режиме backend не создает отдельную дублирующую total-строку для раскрытой группы: subtotal-строка самой группы содержит ее итоговые значения.
- Column subtotals и column grand total возвращаются как элементы `axes.columns.items` с `kind:"subtotal"` или `kind:"grandTotal"`.
- Пересечения row totals x column totals считаются backend-ом и возвращаются в `cells.totalRowItems`.
- Неаддитивные меры backend считает заново на каждом уровне агрегации, а не суммирует из дочерних строк.
- `__measure__` не участвует в агрегации как поле датасета; это только визуальный уровень для Measure Names.

### 7.5 Conditional formatting

- Backend применяет `formatting.rules` сам и возвращает результат через `cellFormatIndex`.
- Hidden CF-measures с `visible:false` используются для проверки условий, но не создают visual row/column item и не возвращаются как обычные значения в `cells.items`.
- `cells.cellFormats` описывает только визуальный стиль ячейки и не меняет числовой формат значения.

## 8. Backend aggregation cache справочно

Cache агрегатов — внутренняя backend-оптимизация. Она не меняет request/response contract.

Frontend:

- не передает cache key;
- не получает cache hit/miss в response;
- не должен зависеть от того, был cache использован или нет.

Backend сам решает, что кешировать. Рекомендуемый принцип: кешировать не готовый JSON response, а посчитанные агрегаты, которые можно переиспользовать при pagination, expand/collapse, totals/subtotals и сортировках.

Минимально полезные агрегаты для cache:

| Что кешировать | Для чего используется |
| --- | --- |
| Grand total по строкам | `axes.rows.totalRows.items` и `cells.totalRowItems`. |
| Subtotal по верхнему row level, например `city` | Строки `kind:"subtotal"`: `+ Berlin`, `- Berlin`, `Zagreb` и т.д. |
| Detail-агрегаты раскрытых веток, например `city + ggroup` | Дочерние строки раскрытого города: `Berlin / Apparel`, `Berlin / Footwear`. |
| Column totals/subtotals | Колонки `kind:"subtotal"` и `kind:"grandTotal"`. |

Cache key backend строит сам из данных, которые влияют на результат: источник данных, revision датасета, фильтры, rows/columns, measures, totals, сортировки и параметры pivot.

В `getDataModel` response cache-диагностику не возвращаем. Для отладки backend может писать cache hit/miss в логи или trace, но frontend этот trace не использует для отрисовки.

## 9. MVP и отложенные расширения

### 9.1 Что входит в MVP

В MVP фиксируем один простой принцип: frontend всегда отправляет полный `query.pivot`, backend всегда возвращает полный response текущего состояния pivot.

Входит в MVP:

- `resultFormat:"getdatamodel_v2"`;
- один request shape для первой загрузки, pagination, expand/collapse, сортировок и conditional formatting;
- один response shape: `fieldCatalog`, `measureCatalog`, `dictionaries`, `axes`, `cells`, optional `missingPolicy`, optional `limits`;
- `rowMode:"tree"` и `rowMode:"flat"`;
- pagination через `pagination.pageIndex/pageSize`;
- режим без пагинации: блок `pagination` отсутствует, backend применяет default `maxRowsTotal=100000`;
- row/column axes через `axes.rows.items`, `axes.rows.totalRows.items`, `axes.columns.items`;
- sparse cells через `cells.items` и `cells.totalRowItems`;
- визуальные стили ячеек через `cells.cellFormats` и `cellFormatIndex`;
- row totals, column totals и пересечения row totals x column totals;
- member sort через `memberSort.sortByFieldId`;
- non-additive formula measures;
- hidden CF-measures через `measures[].visible:false`;
- conditional formatting через `formatting.rules`;
- backend aggregation cache как внутренняя оптимизация.

### 9.2 Что откладываем

Откладываем:

- `delta response`;
- настройку положения row subtotals сверху/снизу для `level>0`.

Настройка положения row subtotals нужна, чтобы поддержать Power BI-like режимы:

```text
Сверху:
  Cambridge subtotal
    Apparel
    Footwear

Снизу:
    Apparel
    Footwear
  Cambridge subtotal
```

В MVP эту настройку не добавляем в request. Положение подытогов остается фиксированным текущим поведением контракта.

`delta response` — это режим, где backend возвращает не полный response текущего состояния pivot, а patch относительно предыдущего response.

Пример смысла:

```text
Пользователь раскрыл Berlin.

MVP:
  backend возвращает полный новый response с новым axes.rows.items и cells.items.

Delta response:
  backend вернул бы только изменения: заменить строку Berlin, вставить дочерние строки,
  добавить/заменить ячейки для этих строк.
```

Почему откладываем:

- frontend должен хранить предыдущий response как base state;
- backend должен выдавать `baseResponseId` и patch operations;
- frontend должен применять patch строго в правильном порядке;
- легко получить рассинхронизацию между `axes.rows.items` и `cells.items`;
- сложнее отлаживать HAR/logs, потому что один response уже не содержит всю таблицу текущего состояния.

Для MVP это лишнее усложнение. Каждый page/sort/expand request возвращает полный response текущего состояния pivot.
