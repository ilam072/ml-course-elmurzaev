# Telco Customer Churn

Выборка IBM Telco Customer Churn содержит 7043 наблюдения и 21 столбец. Исходный CSV скачан из [Telco Customer Churn на Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) и сохранён как `telco_churn.csv`. Все строки и значения совпали с [учебной копией IBM](https://github.com/IBM/telco-customer-churn-on-icp4d/blob/master/data/Telco-Customer-Churn.csv).

SHA-256 файла: `88be4b93fbe0cc83421af1c503794c97c342eca914c1576db7c276e61d61358a`.

| Поле | Исходный тип | Описание |
| --- | --- | --- |
| customerID | строка | Идентификатор записи, исключён из модели |
| gender | категория | Пол |
| SeniorCitizen | 0/1 | Признак пожилого клиента |
| Partner, Dependents | категории | Наличие партнёра и иждивенцев |
| tenure | целое | Стаж обслуживания в месяцах |
| PhoneService, MultipleLines | категории | Телефонная связь и дополнительные линии |
| InternetService | категория | DSL, Fiber optic или отсутствие интернета |
| OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies | категории | Подключение соответствующих услуг |
| Contract | категория | Помесячный, годовой или двухлетний контракт |
| PaperlessBilling, PaymentMethod | категории | Электронный счёт и способ оплаты |
| MonthlyCharges | число | Ежемесячный платёж, доллары |
| TotalCharges | строка в CSV | Суммарная оплата, доллары. В 11 строках пробелы, которые при числовом чтении становятся NaN |
| Churn | категория | Цель. Yes означает уход, No — сохранение клиента |

В исходных данных 5174 клиента класса No (73,46%) и 1869 класса Yes (26,54%). Все 11 пустых суммарных платежей относятся к клиентам с нулевым стажем. В отчёте медиана для заполнения берётся из обучающей части, а преобразования для отложенных наблюдений используют сохранённые значения.
