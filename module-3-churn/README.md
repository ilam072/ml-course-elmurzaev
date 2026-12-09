# Модуль 3 — Customer Churn: ансамблевые методы

**Автор:** Ельмурзаев Ислам Хаважевич, АСОиУбз-23-2  
**Преподаватель:** Спирин Игорь Сергеевич  
**Дата:** 09.12.2026

## Результаты

Метрики получены на 1409 отложенных клиентах.

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC | Время обучения, с |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Random Forest | 0,7722 | 0,5567 | 0,6952 | 0,6183 | 0,8387 | 0,277 |
| XGBoost | 0,7551 | 0,5294 | 0,6979 | 0,6021 | 0,8281 | 0,110 |
| LightGBM | 0,7573 | 0,5305 | 0,7433 | 0,6192 | 0,8366 | 0,197 |
| CatBoost | 0,7601 | 0,5338 | 0,7594 | 0,6269 | 0,8399 | 0,283 |
| LightGBM (Optuna) | 0,7438 | 0,5110 | 0,8048 | 0,6251 | 0,8486 | 0,133 |

Оптимизация LightGBM заняла 35,83 с и включила 30 испытаний. ROC-AUC на отложенной части вырос с 0,8366 до 0,8486. [Метрики и параметры](models/metrics.json) · [Скриншот метрик из раздела 7](examples/metrics_screenshot.png)

## Быстрый старт

Откройте [ноутбук с сохранёнными результатами](notebook.ipynb). Для повторного запуска используйте Python 3.12. На macOS для LightGBM установите OpenMP через `brew install libomp`, затем запустите команды из папки модуля. [Документация LightGBM](https://lightgbm.readthedocs.io/en/stable/Installation-Guide.html)

```bash
python -m pip install -r requirements.txt
CHURN_LOCAL_ONLY=1 python -m notebook notebook.ipynb
```

После публикации можно запустить без `CHURN_LOCAL_ONLY=1`, чтобы раздел 12 проверил загрузку из `main`.

```python
from io import BytesIO

import joblib
import requests

base_url = "https://raw.githubusercontent.com/ilam072/ml-course-elmurzaev/main/module-3-churn"
response = requests.get(f"{base_url}/models/best_model.pkl", timeout=20)
response.raise_for_status()
model = joblib.load(BytesIO(response.content))
```

Для прогнозов по исходным полям используйте функцию `prepare` из раздела 5 и метаданные из раздела 12.

## Структура

- [notebook.ipynb](notebook.ipynb) — отчёт из 14 разделов.
- [data/](data/) — исходный CSV Telco Customer Churn и описание.
- [models/](models/) — четыре базовые модели, LightGBM после Optuna, scaler, кодировщики, признаки и метрики.
- [examples/](examples/) — EDA, матрица ошибок, ROC-кривые, Feature Importance, графики SHAP и скриншот метрик.
- [requirements.txt](requirements.txt) — версии зависимостей.
