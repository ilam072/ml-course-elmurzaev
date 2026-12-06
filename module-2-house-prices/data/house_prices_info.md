# House Prices — Advanced Regression Techniques

Данные описывают продажи жилых домов в Эймсе, штат Айова. Источник постановки задачи и словаря признаков — соревнование Kaggle. Основа датасета описана в статье Дина Де Кока. [Kaggle Data](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data) · [De Cock, 2011](https://jse.amstat.org/v19n3/decock.pdf)

## Файлы

| Файл | Строк | Столбцов | SHA-256 |
| --- | ---: | ---: | --- |
| train.csv | 1460 | 81 | `1e18addf81e5e4d347cc17ee6075bbe4a42b7fa26b9e5b063e8f692a5f929d41` |
| test.csv | 1459 | 80 | `8fdd3d829d4d986b58f845c9553b225e67dd8383624d90fb6ca1d4bed5798c1e` |

Использованы неизменённые конкурсные CSV из открытой копии на GitHub. Содержимое обоих файлов побайтно совпало с файлами сопровождающего датасета учебника Dive into Deep Learning. [Копия CSV и словаря](https://github.com/Rswcf/houseprices_kaggle) · [Учебник D2L](https://d2l.ai/chapter_multilayer-perceptrons/kaggle-house-price.html)

## Ключевые столбцы

| Поле | Роль и единицы |
| --- | --- |
| Id | Идентификатор сделки. Исключается из входов моделей |
| SalePrice | Цена продажи в долларах. Доступна в train |
| OverallQual | Общее качество материала и отделки, балл от 1 до 10 |
| GrLivArea | Жилая площадь над землёй, кв. футы |
| TotalBsmtSF, 1stFlrSF, 2ndFlrSF | Площади подвала, первого и второго этажей, кв. футы |
| GarageCars, GarageArea | Вместимость гаража и его площадь |
| YearBuilt, YearRemodAdd, YrSold | Годы постройки, модернизации и продажи |
| LotFrontage | Длина участка вдоль улицы, футы |
| Neighborhood, MSZoning | Район и зонирование |
| ExterQual, BsmtQual | Порядковые оценки наружных материалов и подвала |
| PoolQC, GarageType | Характеристики бассейна и гаража. NA может обозначать отсутствие объекта |

Цена в train меняется от 34 900 до 755 000 долларов, её медиана равна 163 000. Из 79 исходных признаков строятся дополнительные признаки, описанные в ноутбуке. Метрики получены на отложенной части размеченного train, выбранной до предобработки.
