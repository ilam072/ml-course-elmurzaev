# Модуль 2 — House Prices: предобработка и регрессия

**Автор:** Ельмурзаев Ислам Хаважевич, АСОиУбз-23-2  
**Преподаватель:** Спирин Игорь Сергеевич  
**Дата обучения и сдачи:** 06.12.2026

## Результаты

Метрики четырёх обязательных моделей рассчитаны на 292 отложенных строках.

| Модель | RMSE (log) | MAE (log) | R² (log) | RMSE ($) | Обучение, с |
| --- | ---: | ---: | ---: | ---: | ---: |
| Linear Regression | 0,1247 | 0,0878 | 0,9167 | 22 522 | 0,057 |
| Ridge | 0,1350 | 0,0886 | 0,9023 | 22 306 | 0,051 |
| Lasso | 0,1328 | 0,0854 | 0,9056 | 22 079 | 0,081 |
| ElasticNet | 0,1327 | 0,0854 | 0,9056 | 22 013 | 0,095 |

По кросс-валидации выбрана ElasticNet (RMSE log 0,1109). На отложенной выборке по R² log лидирует Linear Regression. Метрики с полной точностью и параметры в [metrics.json](models/metrics.json). [Скриншот метрик из раздела 7](examples/metrics_screenshot.png)

## Быстрый старт

Откройте [ноутбук с сохранёнными результатами](notebook.ipynb). Для полного запуска из папки модуля используйте Python 3.12:

```bash
python -m pip install -r requirements.txt
python -m notebook notebook.ipynb
```

Для запуска до публикации добавьте к последней команде префикс `HOUSE_PRICES_LOCAL_ONLY=1`. При доступной ветке `main` раздел 11 проверяет загрузку моделей, scaler и метаданных по raw-ссылкам.

```python
from io import BytesIO

import joblib
import requests

base_url = "https://raw.githubusercontent.com/ilam072/ml-course-elmurzaev/main/module-2-house-prices"
response = requests.get(f"{base_url}/models/best_model.pkl", timeout=20)
response.raise_for_status()
model = joblib.load(BytesIO(response.content))
```

Для прогноза по исходным полям выполните функции предобработки и `predict_price` из разделов 5 и 9.

## Структура

- [notebook.ipynb](notebook.ipynb) — отчёт из 14 разделов.
- [data/](data/) — исходные CSV и описание датасета.
- [models/](models/) — четыре регрессора, лучший регрессор, scaler, параметры предобработки, порядок признаков и метрики.
- [examples/](examples/) — EDA, график прогнозов, остатки и скриншот метрик.
- [requirements.txt](requirements.txt) — версии зависимостей.
