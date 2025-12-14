# Optiver Realized Volatility Prediction

## Описание проекта

Датасет с соревнования Kaggle [Optiver Realized Volatility Prediction](https://www.kaggle.com/competitions/optiver-realized-volatility-prediction), выполняется в рамках практического задания курса Light Auto ML.

### Цель
Предсказание реализованной волатильности акций на основе данных книги заявок и торговых данных с использованием:
- Базового решения на LightAutoML (2 конфигурации)
- Кастомного ансамбля моделей машинного обучения

## Установка и запуск

### Установка с помощью uv
```bash
# Установка uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Создание виртуального окружения и установка зависимостей
uv venv
source .venv/bin/activate

# Установка всех зависимостей из pyproject.toml
uv pip install -e .

# установка libomp для XGBoost (опционально)
brew install libomp

# Или установка без XGBoost
uv pip install -e . --no-deps
uv pip install pandas numpy matplotlib seaborn plotly scikit-learn scipy pyarrow lightautoml lightgbm catboost jupyter ipykernel
```

### Подготовка данных
1. Скачайте данные с [Kaggle](https://www.kaggle.com/competitions/optiver-realized-volatility-prediction/data)
2. Разместите файлы в папке `data/`
3. Запустите notebook `optiver_solution.ipynb`


### Важное замечание о данных

Было использовано только 50 акций из 112, т.к. с большим количеством не хватало мощностей (ОЗУ) для обучения некоторых видов моделей. Кажется, что в качестве демонстрационного решения по сравнению подходов LAMA с кастомными, этого должно хватить.

