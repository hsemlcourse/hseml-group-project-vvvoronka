[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/kOqwghv0)
# ML Project — [Название проекта]

**Студент:** [ФИО / Student ID]

**Группа:** [Группа]


## Оглавление

1. [Описание задачи](#описание-задачи)
2. [Структура репозитория](#структура-репозитория)
3. [Запуски](#быстрый-старт)
4. [Данные](#данные)
5. [Результаты](#результаты)
7. [Отчёт](#отчёт)


## Описание задачи

**Задача:** Регрессия - Предсказание итоговой стоимости госпитализации пациента

**Датасет:** Healthcare Dataset (Synthetic) - Kaggle
- Размер: 55,500 записей × 15 признаков
- Источник: Синтетические данные, созданные с помощью Faker для обучения
- Содержит: Демографические данные пациентов, диагнозы, информацию о страховании, данные о госпитализации

**Целевая переменная:** Billing Amount (стоимость госпитализации в $)

**Целевые метрики:** 
- Основная: MAE (Mean Absolute Error) - интерпретируемость ошибки в долларах
- Дополнительные: RMSE, R² Score


## Структура репозитория
```
.
├── data
│   ├── processed               # Очищенные и обработанные данные
│   └── raw                     # Исходные файлы
├── models                      # Сохранённые модели 
├── notebooks
│   ├── 01_eda_preprocessing.ipynb  # EDA и предобработка
│   ├── 02_baseline.ipynb           # Baseline-модель
│   └── 03_experiments.ipynb        # Эксперименты и ablation study
├── presentation                # Презентация для защиты
│   └── README.md
├── report
│   ├── images                  # Изображения для отчёта
│   └── report.md               # Финальный отчёт
├── src
│   ├── __init__.py
│   ├── preprocessing.py        # Предобработка данных
│   └── modeling.py             # Обучение и оценка моделей
├── tests
│   └── test.py                 # Тесты пайплайна
├── healthcare_dataset.csv      # Исходный датасет
├── requirements.txt            # Зависимости
└── README.md                   # Этот файл
```
├── requirements.txt
└── README.md
```

## Запуск

Этот блок замените способом запуска вашего сервиса.
```bash
# 1. Клонировать репозиторий
git clone <url>
cd <repo-name>

# 2. Создать виртуальное окружение
python -m venv .venv
source .venv/bin/activate   # Linux/macOS
# .venv\Scripts\activate    # Windows

# 3. Установить зависимости
pip install -r requirements.txt
```

## Данные
- `data/raw/` — исходные файлы
- `data/processed/` — предобработанные данные


## Результаты
Здесь коротко выпишите результаты.
| Модель | [Метрика 1] | [Метрика 2] | Примечание |
|--------|-------------|-------------|------------|
| Baseline | — | — | |
| Лучшая модель | — | — | |


## Отчёт

Финальный отчёт: [`report/report.md`](report/report.md)
