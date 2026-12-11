# AMML Pricing Competition 2026

Итоговое решение прогнозирует границы цены `price_p05` и `price_p95` для каждой пары товар × день. Весь пайплайн обучения и инференса находится в `solution.ipynb`. [Страница соревнования](https://www.kaggle.com/competitions/amml-pricing-competition-2026/overview)

## Локальный запуск

Распакуйте `train.csv`, `test.csv` и `sample_submission.csv` в папку `data` рядом с ноутбуком. Другой каталог можно указать в переменной окружения `AMML_DATA_DIR`. Откройте PowerShell в корне репозитория и выполните команды.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name amml-pricing-local
$env:OPENBLAS_NUM_THREADS = '2'
$env:MKL_NUM_THREADS = '2'
$env:OMP_NUM_THREADS = '8'
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute solution.ipynb --output executed.ipynb --ExecutePreprocessor.kernel_name=amml-pricing-local --ExecutePreprocessor.timeout=3600
```

Результат — `submission.csv` в корне репозитория. Ноутбук сверяет все 28 050 строк с порядком `row_id` в образце и проверяет допустимость ценовых границ.

## Метод и результат

Для знакомых товаров модель объединяет прогноз CatBoost с историей собственных цен и поведением похожих товаров во время акций. Для новых товаров она оценивает ценовые интервалы по ассортиментной иерархии, охвату магазинов и частоте акций. Скрытая марковская модель выделяет пять ценовых состояний. Для построения профилей используются PCA, кластеризация k-means и признаки аномальных наблюдений.

При выборе границ сравнивались прогноз центра и ширины, интервалы из истории товара и максимизация ожидаемого IoU. На локальной проверке с горизонтом 22 дня и заранее выбранными весами итоговый взвешенный IoU составил **0,285158**. Полный прогон на Windows с Python 3.12.10 занял **14 мин 19 с**, seed — `322`.
